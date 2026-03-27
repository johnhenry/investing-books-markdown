‘Pent = cate SA Tie —- = _ aia cea ae ih ae ray , ; oi) ‘ co " ry i! . iy ky " J y a 4 ¥] % 7" i [Ae th. ~ wat il ‘ ™ "Ul. ois BT “a Semmes) ho!) eS ee & “* eee ve " me | = ‘ : A, SYN nthry VRS: AR} ’ Mti se ‘ -- .! ae yim ‘ . ¢ = _ > we , - — v * t. ne 

GEOFFREY GRIMMETT and DAVID STIRZAKER 

**==> picture [449 x 169] intentionally omitted <==**

**----- Start of picture text -----**<br>
ai a ~ , : is be ee i “ ts ' A af , oo. .<br>< DY east ak ee ea we ot Pay AP ;<br>: ae = vert h “8 : : " , 3 Seng i ah<br>edLa : ants oo hom iea 5: _" wide a -<br>—- — — an PA etRatswen |7 eerag "BseYm Fea Ld : ae4  FSc.<br>‘ 7 . =. “ . j #<br>**----- End of picture text -----**<br>


## One Thousand Exercises in Probability 

GEOFFREY R. GRIMMETT Statistical Laboratory, University of Cambridge and 

DAVID R. STIRZAKER Mathematical Institute, University of Oxford 

OXFORD UNIVERSITY PRESS 

## UNIVERSITY PRESS 

Great Clarendon Street, Oxford ox2 6ne 

Oxford University Press is a department of the University of Oxford. it furthers the University’s objective of excellence in research, scholarship, and education by publishing worldwide in 

## Oxford New York 

Athens Auckland Bangkok Bogoté Buenos Aires Cape Town Chennai Dar es Salaam Delhi Florence Hong Kong Istanbul Karachi Kolkata Kuala Lumpur Madrid Melbourne Mexico City Mumbai Nairobi Paris 540 Paulo Shanghai Singapore Taipei Tokyo Toronto Warsaw 

with associated companies in Berlin Ibadan 

Oxford is a registered trade mark of Oxford University Press in the UK and in certain other countries 

## Published in the United States 

by Oxford University Press Inc., New York 

© Geoffrey R. Grimmett and David R. Stirzaker 2001 

The moral rights of the author have been asserted 

Database right Oxford University Press (maker) 

## First published 2001 

All rights reserved. No part of this publication may be reproduced, stored in a retrieval system, or transmitted, in any form or by any means, without the prior permission in writing of Oxford University Press, or as expressly permitted by law, or under terms agreed with the appropriate reprographics rights organization. Enquiries concerning reproduction outside the scope of the above should be sent ta the Rights Department, Oxford University Press, at the address above 

You must not circulate this book in any other binding or cover and you must impose this same condition on any acquirer 

A catalogue record for this title is available from the British Library 

Library of Congress Cataloging in Publication Data Data available 

ISBN 0 19 857221 2 

10987654321 

Typeset by the authors Printed in Great Britain on acid-free paper by Biddles Ltd, Guildford & King’s Lynn 

## Preface 

This book contains more than 1000 exercises in probability and random processes, together with their solutions. Apart from being a volume of worked exercises in its own right, it is also a solutions manual for exercises and problems appearing in our textbook Probability and Random Processes (3rd edn), Oxford University Press, 2001, henceforth referred to as PRP. These exercises are not merely for drill, but complement and illustrate the text of PRP, or are entertaining, or both, The current volume extends our earlier book Probability and Random Processes: Problems and Solutions, and includes in addition around 400 new problems. Since Many exercises have multiple parts, the total number of interrogatives exceeds 3000. Despite being intended in part as a companion to PRP, the present volume is as selfcontained as reasonably possible. Where knowledge of a substantial chunk of bookwork is unavoidable, the reader is provided with a reference to the relevant passage in PRP. Expressions such as ‘clearly’ appear frequently in the solutions. Although we do not use such terms in their Laplacian sense to mean ‘with difficulty’, to call something ‘clear’ is not to imply that explicit verification is necessarily free of tedium, 

The table of contents reproduces that of PRP; the section and exercise numbers correspond to those of PRP; there are occasional references to examples and equations in PRP. The covered range of topics is broad, beginning with the clementary theory of probability and random variables, and continuing, via chapters on Markov chains and convergence, to extensive sections devoted to stationarity and ergodic theory, renewals, queues, martingales, and diffusions, including an introduction to the pricing of options. Generally speaking, exercises are questions which test knowledge of particular pieces of theory, while problems are less specific in their requirements. There are questions of all standards, the preat majority being elementary or of intermediate difficulty. We ourselves have found some of the later ones to be rather tricky, but have refrained from magnifying any difficulty by adding astcrisks or equivalent devices. If you are using this book for self-study, our advice would be not to attempt more than a respectable fraction of these at a first read. 

We pay tribute to all those anonymous pedagogucs whose examination papers, work assignments, and textbooks have been so influential in the shaping of this collection. To them and to their successors we wish, in turn, much happy plundering. If you find errors, try to keep them secret, except from us. If you know a better solution to any exercise, we will be happy to substitute it in a later edition, 

We acknowledge the expertise of Sarah Shea-Simonds in preparing the TEXscript of this volume, and of Andy Burbanks in advising on the front cover design, which depicts a favourite confluence of the authors. 

Cambridge and Oxford April 2001 

G.R. G. D.R. S. 

¥ 

Life is good for only two things, discovering mathematics and teaching it. Siméon Poisson In mathematics you don’t understand things, you just get used to them. John von Neumann Probability is the bane of the age. Anthony Powell Casanova’s Chinese Restaurant The traditional professor writes a, says b, and means c; but it should be d, George Pélya 

## Contents 

||||Questions|Solutions|
|---|---|---|---|---|
|1|Events|and their probabilities|||
||1]|Introduction|||
||1.2|Events as scts|i|135|
||1.3|Probability|l|135|
||1.4|Conditional probability|2|137|
||1.5|Independence|3|139|
||1.6|Completeness and product spaces|||
||1.7|Worked examples|4|140|
||1.8|Problems|4|141|
|2|Random variables and their distributions||||
||2.1|Random variables|10|151|
||2.2|The law ofaverages|10|152|
||2.3|Discrete and continuous variables|11|152|
||2.4|Worked examples|Il|152|
||2.5|Random vectors|12|153|
||2.6|Monte Carlo simulation|||
||2.7|Problems|12|154|
|3|Discrete random variables||||
||3.1|Probability mass functions|16|158|
||3.2|Independence|16|158|
||3.3|Expectation|17|161|
||3.4|Indicators and matching|18|162|
||3.5|Examples ofdiscrete variables|19|165|
||3.6|Dependence|19|165|
||3.7|Conditional distributions and conditional expectation|20|167|
||3.8|Sums ofrandom variables|21|169|
||3.9|Simplerandom walk|22|170|
||3.10|Random walk: counting sarnple paths|23|171|
||3.11|Problems|23|172|



vil 

Contents 

|4|Continuous random variables|Continuous random variables||||
|---|---|---|---|---|---|
||4.1|Probability density functions||29|187|
||4,2|Independence||29|188|
||4.3|Expectation||30|189|
||4.4|Examples ofcontinuous variables||30|190|
||45|Dependence|.|31|191|
||4.6|Conditional distributions and conditional expectation||32|193|
||4.7|Functions ofrandom variables||33|195|
||48|Sums ofrandom variables||34|199|
||49|Multivariate normal distribution||35|201|
||4.10 — Distributions arisingfrom the normal distribution|||36|202|
||4.11|Sampling from a distribution||36|204|
||4.12|Coupling and Poisson approximation||37|205|
||4.13|Geometrical probability||38|206|
||4.14|— Problems||39|209|
|5|Generating functionsand their applications|||||
||5.1|Generatingfunctions||48|230|
||5,2|Some applications||49|232|
||5.3|Random walk||50|234|
||5.4|Branchingprocesses||31|238|
||5.5|Age-dependentbranching processes||52|239|
||3.6|Expectation revisited||52|241|
||5.7|Characteristic functions||53|241|
||3.8|Examples ofcharacteristic functions||54|244|
||5.9|Inversionand continuity theorems||55|247|
||5.10|Two limittheorems||56|249|
||$5.11|Large deviations||S7|253|
||5.12|Problems||57|254|
|6|Markov chains|||||
||6.1]|Markov processes||64|272|
||6.2|Classification of states||65|275|
||6.3|Classification of chains||66|276|
||6.4|Stationary distributions and the limit theorem||67|281|
||6.5|Reversibility||68|286|
||6.6|Chains with finitely many states||69|287|
||6.7|Branching processes revisited||70|289|
||6.8|Birth processes and the Poisson process||7]|290|
||6.9|Continuous-time Markov chains||72|293|
||6.10|Uniform semigroups||||
||6.11|Birth-death processes and imbedding||73|297|
||6.12|Special processes||74|299|
||6.13|Spatial Poisson processes||74|301|
||6.14|Markov chainMonte Carlo||he)|303|
||6.15|Problems||76|304|



## 6 Markov chains 

vili 

|Contents|Contents||||
|---|---|---|---|---|
|7|Convergence ofrandom variables||||
||7.1|Introduction|85|323|
||7.2|Modes ofconvergence|85|323|
||73|Some ancillary results|86|326|
||74|Laws oflargenumbers|88|330|
||75|The strong law|88|331|
||7.6|The law ofthe iterated logarithm|89|331|
||V7|Martingales|89|331|
||78|Martingaleconvergencetheorem|90|332|
||7,9|Prediction and conditional expectation|90|333|
||7.10|Uniform integrability|91|334|
||7.11|Problems|91|336|
|8|Random processes||||
||8.1|Introduction|||
||8.2|Stationary processes|97|349|
||8.3|Renewal processes|97|350|
||8.4|Queues|98|35]|
||&.5|TheWienerprocess|99|352|
||8.6|Existence ofprocesses|||
||8.7|Problems|99|353|
|9|Stationary processes||||
||9.1|Introduction|101|355|
||9.2|Linear prediction|10]|356|
||9.3|Autocovariances and spectra|102|357|
||9.4|Stochastic integration and the spectral representation|102|359|
||9.5|The ergodicthearem|103|359|
||9.6|Gaussian processes|103|360|
||9.7|Problems|104|361|
|10|Renewals||||
||10.1|The renewal equation|107|370|
||10.2.|Limit theorems|107|371|
||10.3.|Excess life|108|373|
||10.4|= Applications|108|375|
||10.5|Renewal—reward processes|109|375|
||10,6|Problems|109|376|
|11|Queues||||
||11.1|Single-server queues|||
||11.2|M/M/l|112|382|
||11.3|M/G/)|113|384|
||114|G/ML|113|384|
||11.5|GiGi|113|385|
||11.6|Heavy traffic|114|386|
||11.7|Networks ofqucues|114|386|
||11.8|Problems|115|387|



IX 

Contents 

## 12 Martingales 

|12.1|Introduction|118|396|
|---|---|---|---|
|12.2|Martingale differences and Hoeffding’s inequality|119|398|
|12.3.|Crossings and convergence|119|398|
|12.4|Stopping times|120|399|
|12.5|Optional stopping|120|400|
|12.6|The maximal inequality|||
|12.7.|Backwardmartingales and continuous-timemartingales|121|403|
|12.8|Some examples|||
|12.9|Problems|12]|403|
|13 Diffusion processes||||
|13.1|Tntreduction|||
|13.2.|Brownian motion|||
|13.3.|Diffusion processes|126|411|
|13.4|‘First passage times|127|413|
|13.5|Barriers|127|413|
|13.6|Excursions and the Brownian bridge|127|413|
|13.7|Stochastic calculus|127|415|
|13.8|The [td integral|128|416|
|13,9|[té’s formula|129|417|
|13,19|Option pricing|129|418|
|13.11|Passage probabilities and potentials|136|420|
|13.12|Problems|130|420|
|Bibliography||429||
|Index||430||



x 

. 

## ® probabilitieseye,e 

## Events and their® 

## 1.2 Exercises. Events as sets 

1. Let {A; :i € 7} be acollection of sets. Prove ‘De Morgan’s Laws’: (Ua)i c =)i 4), (Nas)i c = (Jaf.i 

2. Let A and & belong to some o-field ¥. Show that ¥ contains the sets AM B,A\ B, and AA B, 3. Aconventional knock-out tournament (such as that at Wimbledon) begins with 2” competitors and has x rounds. There are no play-offs for the positions 2, 3,..., 2" — 1, and the initial table of draws is specified. Give a concise description of the sample space of all possible outcomes. 4. Let Fbeac-field of subsets of Q and suppose that 8 € F. Show that¢ = {AN B:AeE Fhisa o-field of subsets of B. 

5. Which of the following are identically true? For those that are not, say when they are true. (a) AULB NC) =(AU BYN(AUC); (b) AN(BNC)=(AN BNC; (c) (AUB) NC =AU(BNC); (d) A\ (BNC) =(A\ BYU{A\C). 

## 1.3 Exercises. Probability 

1. Let Aand B be events with probabilities P(A) = 7 andP(#) = 4. Show that 7, < P(ANB) < 3, and give examples to show that both extremes are possible. Find corresponding bounds for P(A U B). 

2, A fair coin is tossed repeatedly. Show that, with probability one, a head turns up sooner or later. Show similarly that any given finite sequence of heads and tails occurs eventually with probability one. Explain the connection with Murphy’s Law. 

3. Six cups and saucers come in pairs: there are two cups and saucers which are red, two white, and two with stars on. If the cups are placed randemly onto the saucers (one cach), find the probability that no cup is upon a saucer of the same pattern. tAugustus De Morgan is well known for having given the first clear statement of the principle of mathematical induction, He applauded probability theory with the words: “The tendency of our study is to substitute the satisfaction of mental exercise for the pernicious enjoyment of an immoral stimulus”. 

1 

[1.3.4]-[1.4.5] Exercises 

Events and their probabilities 

4. Let A,, Ag...., A, be events where # > 2, and prove that 

P(Un Ai) = S> P(A) — So PAREN AZ) + SS PAE AZ Ag) i=l i ix} ic jak =e (-1)4 BAY AD Ap). In each packet of Corn Flakes may be found a plastic bust of one of the last five Vice-Chancellors of Cambridge University, the probability that any given packet contains any specific Vice-Chancellor being 5 independently of all other packets. Show that the probability that each of the last three Vice-Chancellors is obtained in a bulk purchase of six packets is 1] — 3(3)° + 3¢2)° — 2. 5. Let A;,r > 1, be events such that P(A,) = | for all r. Show that P((Y%, Ar) = 1. 6. You are given that at least one of the events Ay, 1 = r = n, 18 certain to occur, but certainly no more than two occur. If P(A;) = p, and P(A; M As) = q.r 4 8, show that p > 1/na andg < 2/n. 7. You are given that at least one, but no more than three, of the events Ay, 1 <r <= ”, occur, where no = 3. The probability of at least two occurring is 7 IWP(A;) = p, P(A; M Ag} = g,7 4 5, and P(Ar Ag ND Ap) = 3,r <5 < it, show that p = 3/(n), and g = 4/n. 

## 1.4 Exercises. Conditional probability 

1. Prove that F(A | 8) = P(8 | A)P(A)/PCB) whenever P(A) PCS) 3 0. Show that, if F(A | B) > P(A), then PCH | A) > PCB). 2. Forevents A), Az,..., A, satisfying P(A] 7 Ag M-+-MAp_}) = 9, prove that P(A, MN AZM-->-M An) = PCALYP(A2 | AL JPCAg | Ay AQ)-- PEAg | Ap Ag M---MV AQ-1). 

3. A man possesses five coins, fvo of which are double-headed, one is double-tailed, and two are normal. He shuts his eyes, picks a coin at random, and tosses it. What is the probability that the lower face of the coin is a head? He opens his eyes and sees that the coin is showing heads; what is the probability that the lower face is a head? He shuts his eyes again, and tosses the coin again. What is the probability that the lower face is a head? He opens his cyes and secs that the coin is showing heads; what is the probability that the lower face is a head? He discards this coin, picks another at random, and tosses it. What is the probability that it shows heads? 4. What do you think of the following ‘proof’ by Lewis Carroll that an urn cannot contain two balls of the same colour? Suppose that the urn contains two balls, each of which is either black or white; thus, in the obvious notation, F(BB) = P(BW) = PCOWB) = PCWW) = 1 We add a black ball, so that F(BBB) = FXBBW) = F(BWB) = P(BWW)} = I Next we pick a ball at random; the chance that the ball is black is (using conditional probabilities) 1 - + - : 4 + ; ; , + 3 : — }. However, if there is probability 5 that a ball, chosen randomly from three, is black, then there must be two black and one white, which is to say that originally there was one black and one white ball in the urn. 5. The Monty Hall problem: goats and cars. (a) Cruel fate has made you a contestant in a game show, you have to choose one of three doors. One conceals a new car, two conceal old goats. You 

2 

Independence 

Exercises [1.4.6]-[1.5.7] 

choose, but your chosen door is not opened immediately. Instead, the presenter opens another door to reveal a goat, and he offers you the opportunity to change your choice to the third door (unopened and so far unchosen). Let p be the (conditional) probability that the third door conceals the car. The value of p depends on the presenter’s protocal. Devise protocols to yield the values p = i, p= i. Show that, fora € 5; 3], there exists a protocol! such that p = &. Are you well advised to change your choice to the third door? {b) In a variant of this question, the presenter is permitted to open the first door chosen, and to reward you with whatever lies behind. If he chooses to open another door, then this door invariably conceals a goat. Let p be the probability that the unopened door conceals the car, conditional on the presenter having chosen to open a second door. Devise protocols to yield the values p = 0, p = 1, and deduce that, for any a € {0, L], there exists a protocol with p =a. 

6 The prosecutor’s fallacy{. Let G be the cvent that an accused is puilty, and 7 the event that some testimony is true. Some lawyers have argued on the assumption that F(G | 7) = P(T | G). Show that this holds if and only if P(G) = PCT}. 

7. Urns. There are # urns of which the rth contains r — 1 red balls and nm — 7 magenta balls. You pick an urn at random and remove two balls at random without replacement. Find the probability that. 

(a) the second ball is magenta; 

{b}) the second ball is magenta, given that the first is magenta. 

## 1.5 Exercises. Independence 

1. Let A and B be independent events; show that A*, B are independent, and deduce that A°, B* are independent. 

2. Weroll adie # times. Let A;; be the event that the ‘th and /th rolls produce the same number. Show that the events {Ajj : | <i < j < } are pairwise independent but not independent. 

3. A fair coin is tossed repeatedly. Show that the following two statements are equivalent: 

- (a) the outcomes of different tosses are independent, 

- (b) for any given finite sequence of heads and tails, the chance of this sequence occurring in the first m tosses is 27, where mm is the length of the sequence. 

4, LetQ={1,2,..., p} where p is prime, ¥ be the set of all subsets of 2, and P(A} = |A|/p for all A € ¥ Show that, if A and 4 are independent events, then at least one of A and B is either @ or 2. 5. Show that the conditional independence of A and 8 given C neither implies, nor is implied by, the independence of A and 8, For which events C is it the case that, for all A and 8, the events A and 8 are independent if and only if they are conditionally independent given C? 6. Safe or sorry? Some form of prophylaxis is said to be 90 per cent effective at prevention during one year’s treatment. If the degrees of effectiveness in different years are independent, show that the treatment is more likely than not to fail within 7 years. 

7. Families, Jane has three children, each of which is equally likely to be a boy ora girl independently of the others. Define the events: 

A = {all the children arc of the same sex}, 8 = {there is at most one boy}, C = {the family includes a boy and a girl}. 

- +The prosecution made this error in the famous Dreyfus case of 1894. 

3 

[1.5.8]-[1.8.3] Exercises 

Events and their probabitities 

{a} Show that A is independent of &, and that B is independent of C. 

- (b) Is A independent of C? 

- (c) Do these results hold if boys and girls are not equally likely? 

- (d} Do these results hold if Jane has four children? 

- 8 Galton’s paradox. You flip three fair coins. At least two are alike, and it is an cvens chance that the third is a head ora tail. Therefore Pfall alike} = }. Do you agree? 

9. Two fair dice are rolled. Show that the event that their sum 1s 7 is independent of the score shown by the first die. 

## 1.7 Exercises. Worked examples 

1. There are two roads from A to B and two roads from B to C. Each of the four roads is blocked by snow with probability p, independently of the others. Find the probability that there is an open road from A to B given that there is no open route from A to C. If, in addition, there is a direct road from A to C, this road being blocked with probability p independently of the others, find the required conditional probability. 2, Calculate the probability that a hand of 13 cards dealt from a normal shuffled pack of 52 contains exactly two kings and one ace. What is the probability that it contains exactly one ace given that it contains exactly two kings? 

3, Asymmeiric random walk takes place on the integers 0, 1, 2,..., 4’ with absorbing barriers at0 and N, starting at &. Show that the probability that the walk is never absorbed is zero. 

4. The so-called ‘sure thing principle’ asserts that if you prefer x to y given C, and also prefer x to y given C°, then you surely prefer x to y, Agreed? 

5. A pack contains m cards, labelled 1,2,...,#. The cards are dealt out in a random order, one by one. Given that the label of the Ath card dealt is the largest of the first & cards dealt, what is the probability that it is also the largest in the pack? 

## 1.8 Problems 

1. A traditional fair die is thrown twice. What is the probability that: 

- (a) a six turns up exactly once? 

- (b) both numbers are odd? 

- (c) the sum of the scores is 47 

- (d) the sum of the scores is divisible by 3? 

2. A fair coin is thrown repeatedly. What is the probability that on the nth throw: 

- (a) ahead appears for the first time’ 

- (b) the numbers of heads and tails to date are equal? 

- {c) exactly two heads have appeared altogether to date? 

- {d} at least two heads have appeared to date? 

3. Let Fand g be o-fields of subsets of 2. 

- (a) Use elementary set operations to show that Fis closed under countable intersections; that is, if Aj, Ag,... are in F, then so is [); Aj. 

- (b) Let 2@ = #7 § be the collection of subsets of€2 lying in both F’and 9. Show that #7 is a e-field. (c) Show that ¥'U §, the collection of subsets of © lying in either For G, is not necessarily a o-field. 

4 

Problems 

Exercises [1.8.4]-[1.8.14] 

4. Describe the underlying probability spaces for the following experiments: 

- {a) a biased coin is tossed three times; 

- (b) two balls are drawn without replacement from an ur which originally contained two ultramarine and two vermilion balls; 

- {c) a biased coin is tossed repeatedly until a head tums up. 

5. Show that the probability that exactfy one of the events A and B occurs is 

P(A) + PCB) — 2P(A 2 8). 

6. Prove that P(AU BUC) = 1— PAS | BSN CUPCBS | CIORC). 7. (ajlf A is independent of itself, show that P(A) is Qor 1. (b} [f PCA) is O or 1, show that A is independent of all events B. 8. Let #bea o-field of subsets of Q, and suppose P : F— [0, 1] satisfies: (3) P(&2) = 1, and (1) P is additive, in that P(A U B) = P(A} + PCB) whenever AM 8 = &. Show that POS) = 0. 9. Suppose (€2, FP) is a probability space and B € F satisfies FCB) > 0. Let Q@: F > (0, 1] be defined by Q(A) = P(A | 8). Show that (, F, () is a probability space. If C € Fand Q(C) > 0, show that Q(A | C) = P(A | 8 C); discuss. 

10. Let By, #2,... be a partition of the sample space ©, each 8; having positive probability, and show that 

**==> picture [106 x 29] intentionally omitted <==**

11. Prove Boole’s inequalities: 

**==> picture [368 x 268] intentionally omitted <==**

5 

[1.8.15]-[1.8.22] Exercises 

Events and their probabilities 

15. A random number W of dice is thrown. Let A; be the event that N = i, and assume that P{A;) = 27?,é = 1. The sum of the scores is $. Find the probability that: {a} N =? given S = 4, (b) 5 = 4 given NV is even; {c) N = 2, given that § = 4 and the first die showed 1; (d} the largest number shown by any die is r, where § is unknown. 16. Let Aj, Ag,... be a sequence of events. Define 

Oo oo Bn = |) Am, Ca= [) Amii aH Clearly Cy C An © By. The sequences {By} and (C,»} are decreasing and increasing respectively with limits lim Bx = B=(|Bu=(| Uj Am. limp =C=LJOn=|J [) Am i AomSA ics om The events B and C are denoted lim sup, _,.,, An and lim infy +50 An respectively, Show that (a) B= {we &+:a € A, for infinitely many values of #}, {b} C = {wm € 2: € Ay for all but finitely many values of +}. We say that the sequence {A,,} conyerges toa limit A = lim A, if # and C are the same set A. Suppose that A, — A and show that {c) Ais an event, in that A € F, (d} P(An} > P(A). 

17. In Problem (1.8.16) above, show that 8 and C are independent whenever 8, and Cy are independent for all 2. Deduce that if this holds and furthermore A, — A, then P(A) equals cither zero or one. 

18. Show that the assumption that P is coumably additive is equivalent to the assumption that P is continuous. That is to say, show that if a function P : #F — [0, 1) satisfies P(@) = 0, P(&2) = 1, and P(A U B) = P(A) + PCS) whenever A, 8 € Fand AM #& = o, then F is countably additive (in the sense of satisfying Definition (1.3.1h)) if and only if P is continuous (in the sense of Lemma (1.3.5). 19. Ame, Betty, Chloé, and Daisy were all friends at school. Subsequently each of the (3) =6 subpairs meet up; at each of the six meetings the pair involved quarrel with some fixed probability p, or become firm friends with probability 1 — p. Quarrels take place independently of each other. In future, if any of the four hears a rumour, then she tells it to her firm friends only, If Anne hears a rumour, what is the probability that: 

- (a) Daisy hears it? 

- (b) Daisy hears it if Anne and Betty have quarrelled? (c) Daisy hears it if Betty and Chloé have quarrelled? (d) Daisy hears it if she has quarrelled with Anne? 

20. A biased coin is tossed repeatedly. Each time there is a probability p of ahead tuning up. Let py be the probability that an even number of heads has occurred after # tosses {zero is an cven number). Show that pp = 1 and that pp = p(\ — pp_1) 4+ (1 —p)p,_) ifn = 1. Solve this difference equation. 21. A biased coin is tossed repeatedly. Find the probability that there is a run of r heads in a row before there is a run of s tails, where ¢ and s are positive integers. 22, A bow! contains twenty cherries, exactly fifteen of which have had their stones removed. A ercedy pig cats five whole cherries, picked at random, without remarking on the prescnce or absence of stones. Subsequently, a cherry is picked randomly from the remaining fifteen. 

6 

Exercises [1.8.23]-[1.8.31] 

## Problems 

- {a) What is the probability that this cherry contains a stone? (b) Given that this cherry contains a stone, what is the probability that the pig consumed at Icast one stone? 

23. The ‘ménages’ problem poses the following question. Some consider it to be desirable that men and women alternate when seated at a circular table. If » couples are seated randomly according to this rule, show that the probability that nobody sits next to his or her partner is le , Qn f2n—k — —1)* —— —k)!} =p k=0 Dian mail k Je You may find it useful to show first that the number of ways of selecting & non-overlapping pairs of adjacent seats is Cn"on (Qn—k)7). 

24, Anum contains } blue balls andr red balls. They are removed at random and not replaced. Show that the probability that the first red ball drawn is the (k + 1)th ball drawn equals (”*®—*—1) / (ty, Find the probability that the last ball drawn is red. 

25. Anum contains a azure balls and c carmine balls, where ac # 0. Balls are removed at random and discarded until the first time that a ball (8, say) is removed having a different colour from its predecessor. The ball B is now replaced and the procedure restarted. This process continues until the last ball is drawn from the urn. Show that this last ball is equally likely to be azure or carmine. 

26. Protocols. A pack of four cards contains one spade, one club, and the two red aces. You deal two cards faces downwards at random in front of a truthful friend. She inspects them and tells you that one of them is the ace of hearts. What is the chance that the other card is the ace of diamonds? Perhaps. 37?1: 

Suppose that your friend’s protocol was: 

(a) with no red ace, say “no red ace”, 

(b) with the ace of hearts, say “ace of hearts”, 

- (c) with the ace of diamonds but not the ace of hearts, say “ace of diamonds”. 

- Show that the probability in question is 5. 

Devise a possible protocol for your friend such that the probability in question is zero, 

27. Eddington’s controversy. Four witnesses, A, B, C, and D, at a trial each speak the truth with probability 5 independently of cach other. In their testimonies, A claimed that B denied that C declared that D lied. What is the (conditional) probability that D told the truth? [This problem seems to have appeared first as a parody in a university magazine of the ‘typical’ Cambridge Philosophy Tripos question.j 

28. The probabilistic method. 10 per cent of the surface of a sphere is coloured blue, the rest is red. Show that, irrespective of the manner in which the colours are distributed, it is possible to inscribe a cube in S with all its vertices red. 

29, Repulsion, The event A is said to be repelled by the event B if F(A | B) < P(A), and to be attracted by B if P(A | B) > P(A). Show that if B atiracts A, then A attracts B, and B° repels A. If A attracts B, and B attracts C, does A attract C? 30. Birthdays. If m students born on independent days in 199] are attending a lecture, show that the probability that at least two of them share a birthday is p = | — (365)!1/{(365 — m)!365"}. Show that p > 5 when m = 23. 

31. Lottery. You chooser of the first # positive integers, and a lottery chooses a random subset Z of the same size. What is the probability that: (a) ZL includes no consecutive integers? 

7 

[1.8.32]-[1.8.36] Exercises 

Events and their probabilities 

- (b) Z includes exactly one pair of consecutive integers? 

{c) the numbers in Z are drawn in increasing order? 

- (d) your choice of numbers is the same as L? 

- (e) there are exactly & of your numbers matching members of L? 

32. Bridge. During a game of bridge, you are dealt at random a hand of thirteen cards. With an obvious notation, show that F(4S, 3H, 3D, 3C) ~ 0.026 and P(4S, 4H, 3D, 2C) ~ 0.018. However if suits are not specified, so numbers denote the shape of your hand, show that P(4, 3, 3,3) ~ 0.11 and P(4, 4, 3, 2) ~ 0.22. 

33. Poker. During a game of poker, you are dealt a five-card hand at random. With the convention that aces may count high or low, show that: 

P(1 pair) ~ 0.423, P(2 pairs) ~ 0.0475, P(3 of a kind) ~ 0.021, P{straight) ~ 0.0039, P(flush) ~ 0.0020, P(full house) ~ 0.0014, P(4 of a kind) ~ 0.00024, P(straight flush) ~ 0.000015. 

34. Poker dice. There are five dice each displaying 9, 10, 3, Q, K, A. Show that, when rolled: 

P( pair) ~ 0.46, P(2 pairs) ~ 0.23, P@G ofa kind) ~ 0.15, (ne 2 alike) ~ 0.093, P(full house) ~ 0.039, F(4 ofa kind) ~ 0.019, P(5 of a kind) ~ 0.0008. 

35. You are lost in the National Park of Bandrikat. Tourists comprise two-thirds of the visitors to the park, and give a correct answer to requests for directions with probability ff (Answers to repeated questions are independent, even if the question and the person are the same.) If you ask a Bandrikan for directions, the answer is always false. 

- {a} You ask a passer-by whether the exit from the Park is East or West. The answer is East. What is the probability this is correct? 

- (b) You ask the same person again, and receive the same reply. Show the probability that it is correct 

- (c) You ask the same person again, and receive the same reply. What is the probability that it is correct? 

- (d) You ask for the fourth time, and receive the answer East. Show that the probability it is correct 

- (e) Show that, had the fourth answer been West instead, the probability that East is neverthcless correct is a 

36. Mr Bayes goes to Bandrika. Tom is in the same position as you were in the previous problem, but he has reason to believe that, with probability ¢, East is the correct answer. Show that: 

- (a) whatever answer first received, Tom continues to believe that East is correct with probability ¢, (b) if the first two replies are the same (that is, either WW or EE), Tom continues to believe that East is correct with probability e, 

- (c) after three like answers, Tom will calculate as follows, in the obvious notation: 

P(Rast correct | ERE) = —"“ P (Bast correct | WWW) = —€ . ~ 1-2" eerwone’ ~ 9426! 

Evaluate these when « = 5 

TA fictional country made famous in the Hitchcock film ‘The Lady Vanishes’, 

8 

Problems 

Exercises [1.8.37]-[1.8.39] 

37. Bonferroni’s inequality. Show that 

**==> picture [205 x 98] intentionally omitted <==**

38. Kounias’s inequality. Show that 

39, The vn passengers for a Bell-Air flight in an airplane with n seats have been told their seat numbers, They get on the plane one by one. The first person sits in the wrong seat. Subsequent passengers sit in their assigned seats whenever they find them available, or otherwise in a randomly chosen empty seat. What is the probability that the last passenger finds his seat free’? 

9 

## Random variables* and theirLJ distributions* LJ . 

## 2.1 Exercises. Random variables 

1. Let X be a random variable on a given probability space, and leta < BR. Show that (1) aX is arandom variable, di) X — X = 0, the random variable taking the valuc 0 always, and X + X = 2X. 

2. Arandom variable X has distribution function #, What is the distribution function of ¥ = aX+8, where @ and & are real constants? 

3. A fair coin is tossed # times. Show that, under reasonable assumptions, the probability of exactly k heads is (;) (4), What is the corresponding quantity when heads appears with probability p on cach toss? 4, Show thatif F and G are distribution functions andO < 4 < | thenaAP+(1—AjG isa distribution function. Is the product FG a distribution function? 

5. Let # be a distribution function and r a positive integer. Show that the following are distribution functions: (a) Fay’, tb) 1—{1- FO}, (c) F(x) + (1 — F(x)} log{] — FG). (d) (F(x) — lje + exp{] — F(x)}. 

## 2.2 Exercises. The law of averages 

1. You wish to ask each of a large number of people a question to which the answer “yes” is embarrassing. The following procedure is proposed in order to determine the embarrassed fraction of the population. As the question 1s asked, a coin is tossed out of sight of the questioner. If the answer would have been “no” and the coin shows heads, then the answer “yes” is given. Otherwise people respond truthfully. What do you think of this procedure? 2. Acoinis tossed repeatedly and heads turns up on each toss with probability p. Let A, and T, be the numbers of heads and tails in # tosses. Show that, fore > 0, P(2p- 1-6 < iy1(Fe — Ta) <2p— 146) I as — 90. 

3. Let {X, : ¢ > 1} be observations which are independent and identically distributed with unknown distribution function #’. Describe and justify a method for estimating F (xr). 

10 

Worked examples 

Exercises [2.3.1]-[2.4.2] 

## 2.3 Exercises. Discrete and continuous variables 

1. Let X be a random variable with distribution function fF, and let a = (am : —oo < m < oc) be a strictly increasing sequence of real numbers satisfying a_»,, — —oo and ag, — © asim — OX. Define G(x) = P(X < am) when a,,-1 <x < @m, 80 that G is the distribution function of a discrete random variable. How does the function G behave as the sequence @ is chosen in such a way that SUP,,, [am — @y—1| becomes smaller and smaller? 

2. Let X be a random variable and let ¢ : R > K be continuous and strictly increasing. Show that Y¥ = g(X) is arandom variable. 

3. Let X be a random variable with distribution function 

**==> picture [63 x 34] intentionally omitted <==**

**----- Start of picture text -----**<br>
011 ifx>1.ifxfO<x<0, <1,<br>**----- End of picture text -----**<br>


**==> picture [64 x 33] intentionally omitted <==**

**----- Start of picture text -----**<br>
rx en=4a011<br>**----- End of picture text -----**<br>


Let F be a distribution function which is continuous and strictly increasing. Show that ¥ = F -lex) is arandom variable having distribution function F’. Is itnecessary that F be continuous and/or strictly increasing? 

4. Show that, if f and g are density functions, and 0 < 2 < 1, thenaf + (1 —A)g is a density. Is the product fg a density function? 

§. Which of the following are density functions? Find c and the corresponding distribution function F for those that are. cx —d x>l, a x)= f) Fe) { 0 otherwise. (b) fix) =ce*(1+e*)-*,xER. 

## 2.4 Exercises. Worked examples 

1. Let X bea random variable with a continuous distibution function /. Find expressions for the distribution functions of the following random variables: (a) X?, (b) VX, (c) sinX, (d) G-1(X), () F(X), (9 G7'EFOO), where G is a continuous and strictly increasing function. 

2. Truncation. Let X be a random variable with distribution function F, and let @ < b. Sketch the distribution functions of the ‘truncated’ random variables Y and Z given by 

**==> picture [203 x 36] intentionally omitted <==**

**----- Start of picture text -----**<br>
a ifX <a, .<br>;<br>Y=<¢ X if |X| <6,<br>X ifa<X <b, Z= :<br>.<br>b ifX >b, 0 if |X|> ob.<br>**----- End of picture text -----**<br>


Indicate how these distribution functions behave as a > —9ov, b > ov. 

11 

[2.5.1]-[2.7.4] Exercises 

Random variables and their distributions 

## 2.5 Exercises. Random vectors 

1. A fair coin is tossed twice. Let X be the number of heads, and let W be the indicator function of the event {X = 2}. Find P(X = x, W = w) for all appropriate values ofx and w. 2. Let X bea Bernoulli random variable, so that P(>X = 0} = 1—p,P(X =1)= p. Let Y = 1-X and Z= XY. Find P(X =4, ¥ = yhand PX = x, 4 = 2) forx, yz € (0, I}. 

3. Phe random variables X and ¥ have joint distribution function 

**==> picture [215 x 35] intentionally omitted <==**

**----- Start of picture text -----**<br>
0 ifx < 0,<br>F y= 1 1 .<br>KYO WF oxy (52 +S4 tar'y) ifx>0.<br>**----- End of picture text -----**<br>


Show that X and ¥ are Gointly) continuously distributed. 

4. Let X and ¥ have joint distribution function F. Show that 

Ra <X<b,c< ¥ <d) = Ftb,d) — F(a,d)— F(b,c)4+ Fla,e) 

whenevera < bande < d, 

5. Let X, ¥ be discrete random variables taking values in the integers, with joint mass function f. Show that, for integers x, y, FQ yy=PXSx, YS y)-PUX> xt+l, ¥ Sy) —P(X=x,¥ sy-I4P(X¥ >x4+1, ¥ cy]. 

Hence find the joint mass function of the smallest and largest numbers shown in r rolls of a fair die. 6. Is the function F(x, y) = | — e777, 0 < x, y < 00, the joint distribution function of some pair of random variables? 

## 2.7 Problems 

1. Each toss of a coin results in a head with probability p. The coin is tossed until the first head appears. Let X be the total number of tosses, What is P(X > m)? Find the distribution function of the random variable X. 

2. (a) Show that any discrete random vanable may be written as a linear combination of indicator variables. 

- (b) Show that any random variable may be expressed as the limit of an increasing sequence of discrete random variables. 

- (c) Show that the limit of any increasing convergent sequence of random variables is a random variable. 

3. (a) Show that, if X and ¥ are random variables on a probability space (Q@, F, P), then so are X+Y¥,XY,and min{X, ¥}. 

{b) Show that the set of all random variables on a given probability space (S2, ¥, 7) constitutes a vector space over the reals. If & is finite, write down a basis for this space. 

4. Let X have distribution function 

0 ifx <0, Fixh=q px if0<x <2, | ifx > 2, 

12 

Problems 

Exercises [2.7.5]-[2.7.13] 

and let ¥ = X?7. Find @eP(t<x<3), mPi<Xx <2), (c) P(Y < X), {d) P(X < 2Y¥), (e)P(X+¥ <3), — (f) the distribution function of Z = JX. 

5. Let X have distribution function 

0 ifx < —l, F(x) = l-—p LL if. -lex <0, l—p+ xp fO<ax <2, 1 ifx > 2. 

Sketch this function, and find: (a) FOXX = —-1), (by POY =O), (c) PX = 1). 6. Buses arrive at ten minute intervals starting at noon. A man arrives at the bus stop a random number X minutes after noon, where X has distribution function 

0 ifx < 0, MX <xjp= */60 if0<x < 60, 1 ifx > 60. 

What is the probability that he waits less than five minutes for a bus? 

7. Ajrlines find that each passenger who reserves a seat fails to turn up with probability b independently of the other passengers. So Teeny Weeny Airlines always sell] 10 tickets for their 9 seat aeroplane while Blockbuster Airways always sell 20 tickets for their 18 seat aeroplane. Which is more often over-booked? 

8 A fairground performer claims the power of telekinesis. The crowd throws coins and he wills them to fall heads up. He succeeds five times out of six. What chance would he have of doing at least as well if he had no supernatural powers? 9. Express the distribution functions of 

xX” =max(0,X}, X”~ =—min(O,X}, |X|=Xt4+xX7, —-X, 

in terms of the distribution function F of the random variable X. 

16. Show that Fy (x) is continuous at x = xp if and only if F(X = xp} = 0. 11. The real number m is called a median of the distribution function F whenever limypm F(¥) = M <= Fim). Show that every distribution function F has at least one median, and that the sct of medians of F is a closed interval of E. 12, Show that it is not possible to weight two dice in such a way that the sum of the two numbers shown by these loaded dice is equally likely to take any value between 2 and 12 (inclusive). 

13. A function d : 5 x S > Kis called a metric on S if: Gi) d(s,t) =dtt,s) = Oforalls,te¢ S, (ii) d(s, 0) = Oif and only ifs = 14, and (iii) d(s,t}) < d(s,a) + d(u.f) forall s,i,u € S. (a} Lévy metric. Let F and G be distribution functions and define the Lévy metric 

a(F,G) = inf {¢ >0:G@—6)—¢ < FQ) < Gute te forall x}. Show that ¢, is indeed a metric on the space of distribution functions. 

13 

[2.7.14]-[2.7.18] 

Exercises 

Random variables and their distributions 

(b) Total variation distance. Let X and Y be integer-yalued random variables, and let 

## dyy(X,¥) = 5° P(X =k) - PUY S&)]. 

k 

Show that ¢py satisfies (4) and (111) with § the space of integer-valued random variables, and that dyy(X, ¥) = 0 if and only if P(X = ¥) = 1. Thus dyy is a metric on the space of equivalence classes of § with equivalence relation given by X¥ ~ Y if PCY = ¥) = 1. We call dry the total variation distance. 

Show that 

## dpy(X, ¥) = 2 sup|PXXY € A)-P(Fe A)|. ACE 

**==> picture [369 x 105] intentionally omitted <==**

**----- Start of picture text -----**<br>
14. Ascertain in the following cases whether or not £ is the joint distribution function of some pair<br>(X, ¥) of random variables. If your conclusion is affirmative, find the distribution functions of X and<br>¥ separately.<br>a Tix, y=<br>(a) Fir. , y) fo0 ifotherwise. x,y = 0,<br>(b} Fan | 0l-e*—-xe?aera otherwise.fOsx<y,f#Osy<cx,<br>**----- End of picture text -----**<br>


15. It is required to place in order n books B,, Bz,..., Ba ona library shelf in such a way that readers searching from left to right waste as little time as possible on average. Assuming that each reader Tequires book 8; with probability p;, find the ordering of the books which minimizes P(T' = &) for all k, where T is the (random) number of titles examined by a reader before discovery of the required book. 

16. Transitive coins. Three coins each show heads with probability 2 and tails otherwise. The first counts 10 points for a head and 2 for a tail, the second counts 4 points for both head and tail, and the third counts 3 points for a head and 20 for a tail. 

You and your opponent each choose a coin; you cannot choose the same coin. Each of you tosses your coin and the person with the larger score wins £10!9, Would you prefer to be the first to pick a coin or the second? 

17. Before the development of radar and inertial navigation, flying to isolated islands (for example, from Los Angeles to Hawaii} was somewhat ‘hit or miss’. In heavy cloud or at night it was necessary to fly by dead reckoning, and then to search the surface. With the aid of a radio, the pilot had a good idea of the correct great circle along which to search, but could not be sure which of the two directions along this great circle was correct (since a strong tailwind could have carried the plane over its target). When you are the pilot, you calculate that you can make # searches before your plane will run out of fue]. On each search you will discover the island with probability p (if it is indecd in the direction of the search) independently of the results of other searches; you estimate initially that there is probability x that the island is ahead of you. What policy should you adopt in deciding the directions of your various searches in order to maximize the probability of locating the island? 

18. Eight pawns are placed randomly on a chessboard, no more than one to a square. What is the probability that: 

(a) they are in a straight line (do not forget the diagonals)? (b) no two are in the same row or column? 

14 

Problems 

Exercises {2,7.19]-[2.7.20] 

19, Which of the following are distribution functions? For those that are, give the corresponding density function f. 

_ ox? ( Fay=y he 42% 0 otherwise. 4 —I/x 0 b)b) Fx) = x >Q, F@) { 0 otherwise. (c) F(x) = e*/(e* +e-*), x ER. @) FQ) =e" 4 et te), e ER. 

20. (a) lf U and V are jointly continuous, show that P(U = V) = 0. (b) Let X be uniformly distributed on (0, 1), and let Y = X. Then X and ¥ are continuous, and P(X = ¥Y) = 1. Is there a contradiction here? 

15 

## Discrete random variables 

## 3.1 Exercises. Probability mass functions 

1. For what values of the constant C do the following define mass functions on the positive integers 1,2,...? 

- {a) Geometric: f(x) = C27-*. 

- (b) Logarithmic: f(x) = C27*/x. 

- (c} Inverse square: f(x) = Cx —2. (d) ‘Modified’ Poisson: f(x) = C2*/x!. 

2. For arandom variable X having (in turn) each of the four mass functions of Exercise (1), find: G) MX > 1), 

(ii) the most probable value of X, 

(iii) the probability that X is even. 

3. We toss # coins, and cach one shows heads with probability p, independently of each of the others. Each coin which shows heads is tossed again. What is the mass function of the number of heads resulting from the second round of tosses? 4. Let S, be the set of positive integers whose base-10 expansion contains exactly & elements (so that, for example, 1024 € $4). A fair coin is tossed until the first head appears, and we write 7 for the number of tosses required, We pick a random element, N say, from S;, each such element having equal probability. What is the mass function of N? 5. Log-convexity. (a) Show that, if X is a binomial or Poisson random variable, then the mass function f(k) = P(X = &) has the property that f(k — Df(k + D < f(k)?. (b) Show that, if f(k) = 90/(rk)*, k > 1, then fk —N fk +1) > f(e*. (c) Find a mass function f such that f(k)? = f(k -Df(KK +), k= L. 

## 3.2 Exercises, Independence 

- 1, Let X and Y be independent random variables, cach taking the values —1 or 1 with probability 5, and let Z = XY, Show that X, ¥, and Z are pairwise independent. Are they independent? 2. (et X and ¥ be independent random variables taking values in the positive integers and having the same mass function f(x) = 27~* for x = 1,2,.... Find: (a) P(min{X, Y} < x), (b) PUY > X), (c) P(X = FY), (d) P(X > kY), for a given positive integer &, (e) P(X divides ¥), (f) P(X = rY), for a given positive rational r. 

16 

Expectation 

Exercises [3.2,3]-[3,3.5] 

3, Let X1, Xa, 3 be independent random variables taking values in the positive integers and having mass functions given by P(X; = 21) = (1 — pape! forx = 1,2,...,andé~=1,2,3. {a) Show that P(X, <X) < X= Sf l—— PI ppd = — PUP2P35 (1 — prp3)(l — pi p2p3) 

- (b) Find P(X, = X2 = X3). 

- 4, Three players, A, B, and C, take turns to roll a die; they do this in the order ABCABCA.... (a) Show that the probability that, of the three players, A is the first to throw a 6, B the second, and C the third, is 216/1001. 

- (b) Show that the probability that the first 6 to appear is thrown by A, the second 6 to appear is thrown by B, and the third 6 to appear is thrown by C, is 46656/753571. 

- 5, Let X,, 1 < r < a”, be independent random variables which are symmetric about 0; that is, X, and —X, have the same distributions. Show that, for all x, F(S, = x) = P(S, < —x} where Sn = Ypat Xr. Is the conclusion necessarily true without the assumption of independence? 

## 3.3 Exercises. Expectation 

1. Is it generally true that E(L/X) = 1/E(X)?7 Is it ever true that E(1/X) = 1/E(X)? 

2. Coupons. Every package of some intrinsically dull commodity includes a small and exciting plastic object. There are c different types of object, and cach package is equally likely to contain any given type. You buy one package each day. (a} Find the mean number of days which clapse between the acquisitions of the jth new type of object and the (7 + lth new type. 

- {b) Find the mean number of days which elapse before you have a full set of objects. 

3. Each member of a group of nv players rolls a die. 

- {a} For any pair of players who throw the same number, the group scores | point. Find the mean and variance of the total score of the group. 

- {b) Find the mean and variance of the total score if any pair of players who throw the same number scores that number, 

4. St Petersburg paradox}. A fair coin is tossed repeatedly. Let T be the number of tosses until the first head. You are offered the following prospect, which you may accept on payment of a fee. If T = k, say, then you will receive £2*. What would be a ‘fair’ fee to ask of you? 5, Let X have mass function sta) = 4 0(xxt+D}! otherwise,if =1,2,...,| 

and Iet a € BR. Por what values of @ is it the caset that E(X%} < co? 

TThis problem was mentioned by Nicholas Bernoulli in 1713, and Daniel Bernoulli wrote about the question for the Academy of St Petersburg. ZLf @ is not integral, than E(X%) is called the fractional moment af order o of X. A point concerning notation: for real g and complex x = re, x should be interpreted as r@ gift so that |x| = r°. In particular, EX"|} = E(|X|*). 

17 

(3.3.6]-[3.4.8] Exercises 

Discrete random variables 

6. Show that var(a + X) = var(X) for any random variable X and constant a. 

7. Arbitrage. Suppose you find a warm-hearted bookmaker offering payoff odds of 2 (k) against the kth horse in an r-horse race where Ve {(k) +1}7! < 1. Show that you can distribute your bets in such a way as to ensure you win. 

8. You roll a conventional fair die repeatedly. If it shows 1, you must stop, but you may choose to stop at any prior time. Your score is the number shown by the die on the final roll. What stopping strategy yields the greatest expected score? What strategy would you use if your score were the square of the final roll? 9. Continuing with Excrcise (8), suppose now that you lose c points from your score each time you Toll the die. What sirategy maximizes the expected final score if¢ = 4 What is the best strategy if c= 1? 

## 3.4 Exercises. Indicators and matching 

1. A biased coin is tossed # times, and heads shows with probability p on each toss. A run isa sequence of throws which result in the same outcome, so that, for example, the sequence HHTHTTH contains five runs. Show that the expected number of runs is | + 2(n — 1)p(l — p). Find the variance of the number of runs. 

2, Anurmmcontains # balls numbered 1, 2,..., #2. Weremove & balls atrandom (without replacement) and add up their numbers. Find the mean and variance of the total. 

3. Of the 2” people in a given collection of n couples, exactly m die. Assuming that the m have been picked at random, find the mean number of surviving couples. This problem was formulated by Daniel Bernoulli in 1768. 4. Um R contains n red balls and urn B contains 7 blue balls. At each stage, a ball is selected at random from each urn, and they are swapped. Show that the mean number of red balls in um R alter stage k is 5nfl +0 - 2/n)*}. This ‘diffusion model’ was described by Daniel Bernoulli in 1769. 

5. Consider a square with diagonals, with distinct source and sink. Each edge represents a component which is working correctly with probability p, independently of all other components. Write down an expression for the Boolean function which equals 1 if and only if there is a working path from source to sink, in terms of the indicator functions X; of the events {edge i is working} as i runs over the set of edges. Hence calculate the reliability of the network. 

6. A system is called a *k out of nx’ system if it contains A components and it works whenever k or more of these components are working. Suppose that each component is working with probability p. independently of the other components, and let X- be the indicator function of the event that component c is working. Find, in terms of the X,., the indicator function of the event that the system works, and deduce the reliability of the system. 

7. The probabilistic method. Let G = (V, £) bea finite graph. For any set W of vertices and any edge e € E, detine the indicator function 

**==> picture [150 x 21] intentionally omitted <==**

Set Ny = Spee Jw(e). Show that there exists WC V such that Nw > 4B]. 

8. A total of n bar magnets are placed end to end in a line with random independent orientations. Adjacent like poles repel, ends with opposite polarities join to form blocks, Let X be the number of blocks of joined magnets. Find E(X) and var(X). 

18 

Dependence 

Exercises [3.4.9]-3.6.5] 

9. Matching. (a) Use the inclusion-exclusion formula (3.4.2) to derive the result of Example (3.4.3), namely: in a random permutation of the first n integers, the probability that exactly r retain their original positions is 

**==> picture [124 x 22] intentionally omitted <==**

(b) Let d, be the number of derangements of the first a integers (that is, rearrangements with no integers in their original positions). Show that d,..) = ad, + ad,—1 for a > 2. Deduce the result of part (a). 

## 3.5 Exercises. Examples of discrete variables 

1, De Moivre trials. Each trial may result in any of ¢ given outcomes, the ith outcome having probability p;. Let Nj; be the number of occurrences of the ith outcome in # independent trials. Show that 

## P(N; =a; forl si <t)=- an; Pil py? pr nyingt-.-m;! 

for any collection n,,#9,...,%,; of non-negative integers with sum ”. The vector A’ is said to have the multinomial distribution. 

2. In your pocket is a random number W of coins, where NV has the Poisson distribution with parameter A. You toss cach coin once, with heads showing with probability p each time. Show that the total number of heads has the Poisson distribution with parameter Ap. 3. Let X be Poisson distributed where P(X = #) = pai) = A?e4+/n' fora > 0. Show that F(X zny=1—- fe Pa(xydx. 

4. Capture-recapture. A population of 6 animals has had a number ¢ of its members captured, marked, and released. Let X be the number of animals it is necessary to recapture (without re-release) in order to obtain # marked animals. Show that afa-—l b-—a b—] Bye —ls\a—m | 

and find EX. This distribution has been called aegative fypergeometric. 

## 3.6 Exercises, Dependence 

1. Show that the collection of random variables on a given probability space and having finite variance forms a yector space over the reals. 

2, Find the marginal mass functions of the multinomial distribution of Exercise (3.5.1). 

3. Let X and Y be discrete random variables with joint mass function 

**==> picture [250 x 22] intentionally omitted <==**

Find the marginal mass functions of X and Y, calculate C, and also the covariance of X and ¥. 4.B(max(X?,Let X and¥7})Y be< discrete14 9/1random— p?. variables with mean 0, variance |, and covariance o. Show that §. Mutual information. Let X and ¥ be discrete random variables with joint mass function /. 

19 

[3.6.6]-[3.7,.2] Exercises 

Discrete random variables 

(a) Show that Edlog fx(X)) > E(log fy (X49). {b) Show that the mutual information 

> I=E Cc {_FOY)Fx(OFreX,¥ hy satisfies / > O, with equality if and only if ¥ and Y are independent. 6. Voter paradox. Let X, ¥, 2 be discrete random variables with the property that their valucs are distinct with probability 1. Leta = P(X > Y)P=P(¥ > Zc = PZ > X). (a) Show that minfa, b,c} = g, and give an example where this bound is attained. (b) Show that, if X, ¥, Z are independent and identically distributed, then a = h = c = 3. (c} Find min{a, 6, ¢} and SUP, min{a, &,c} when PLX = Q) = 1, and Y, Z are independent with PZ = 1) = WY = -1l) = p, MZ = —2) = PLY = 2) = 1 — p. Here, SUP, denotes the supremum as p varies over {{), 1]. {Part (a) is related to the observation that, in an election, it is possible for more than half of the voters to prefer candidate A to candidate B, more than half B to C, and more than half C to A.] 7. Benford’s distribution, or the law of anomalous numbers. If one picks a numerical entry at random from an almanac, or the annual accounts of a corporation, the first two significant digits, X, Y, are found to have approximately the joint mass function fy)sy== lo210 14+ TA.10x !+y/’ lexaes<9,02: =yYR*¥y¥ <9 Find the mass function of X and an approximation to its mean. [A heuristic explanation for this phenomenon may be found in the second of Feller’s volumes {197 1)}.] 

8. Let X and ¥ have joint mass function 

**==> picture [139 x 24] intentionally omitted <==**

where a is a constant. Find c, PCX = j), P(X + ¥ =7r), and E(X),. 

## 3.7 Exercises. Conditional distributions and conditional expectation 

1, Show the following: (a) Ef@¥ +62 | X) =aE(Y | X)4 bE(Z |X) fore, be R, (b) E(Y | X) = Oif¥ > 0, (c) ED | = 1, (d} if X and ¥ are independent then E(Y | X) = E(¥), (e} (‘pull-through property’) E(¥2(X) |X) = g(X)ECY | X) lor any suitable function g, (f) (tower property’) E{E(Y | ¥,Z) |X} = ECY | X) = E{ECyY |X) |X, Z}. 2. Uniqueness of conditional expectation. Suppose that X and Y are discrete random variables, and that @(%) and w(X) are two functions of X satisfying 

## E(P(X)g(X)) = E(W(X)g(X)) = E(¥g(X)) 

for any function g for which all the expectations exist. Show that @(X)} and y(X) are almost surely equal, in that P(@(X) = ¥(X}} = 1. 

20 

Sums of random variables 

Exercises [3.7.3]-[3.8.3} 

3. Suppose that the conditional expectation of Y given X is defined as the {almost surely) unique function ¥(X) such that E(y(X)g(X)) = E(¥g(X)) for all functions g for which the expectations exist. Show (a}(f} of Exercise (1) above (with the occasional addition of the expression ‘with probability 1”). 

4, How should we define var(Y | X), the conditional variance of ¥ given X? Show that var(¥) = Z(var(¥Y | X)) + var(E(¥ | X)). §. The lifetime ofa machine (in days) is a random variable 7 with mass function f. Given that the machine is working after t days, what is the mean subsequent lifetime of the machine when: (a) f(x) = (N 4 1)7! forx € {0,1,...,N}. (b) f(x) =27* forx =1,2,.... {The first part of Problem (3.11.13) may be useful.) 

6. Let X|,X2,... be identically distributed random vanables with mean y, and let N be a random variable taking values in the non-negative integers and independent of the X;. Let § = X; + X2+ --> + Xy. Show that ECS | V) = uN, and deduce that E(S) = wE(y). 7. A factory has produced 7 robots, cach of which is faulty with probability ¢. To cach robot a test is applicd which detects the fault (if present) with probability 6. Let X be the number of faulty robots, and ¥ the number detected as faulty. Assuming the usual independence, show that E(X | ¥) = {n@(t — 8) + 1 -— 6) ¥ }/(1 — 8). 

8. Families, Each child is equally likely to be male or female, independently of all other children, (a) Show that, in a family of predetermined size, the expected number of boys equals the expected number of girls. Was the assumption of independence necessary? (b) A randomly selected child is male; does the expected number of his brothers equal the expected number of his sisters? What happens if you do not require independence? 

9. Let X and ¥ be independent with mean uz. Explain the error in the following equation: 

‘E(X |X +Y¥ =z) = EX |X =z-Y)=E@-Y)=z-p. 

10. A coin shows heads with probability p. Let X, be the number of flips required to obtain a run of n consecutive heads. Show that E(X,) = S77_) pot. 

## 3.8 Exercises. Sums of random variables 

1. Let X and Y be independent variables, X being equally likely to take any value in {0,1,..., mt}, and Y similarly in {0, 1,...,#}. Find the mass function of Z = X + ¥. The random variable Z is said to have the trapezoidal distribution. 

2, Let X and Y have the joint mass function 

Cc f=“y= Gay Det n@tysD—~ x, » y=1,2,3,.... Find the mass functions of UY = X + ¥ and V = X — ¥. 

3. Let X and Y be independent geometric random variables with respective parameters « and f. Show that BOX +¥ =z) = ——{clca4A - p)*"' - (1 -a@)*'}. a6 

21 

F3.8.4]-[3.9.6} Exercises 

Discrete random variables 

4, Let (X,:1 <r < a} be independent geometric random variables with parameter p. Show that Z = 37", X- has a negative binomial distribution. [Hint: No calculations are necessary.] 5. Pepys’s problemt, Sam rolls 6n dice once; he needs at least # sixes. Isaac rolls 6(7 + 1) dice; he needs at least x + 1 sixes. Who is more likely to obtain the number of sixes he needs? 6. Let N be Poisson distributed with parameter 4. Show that, for any function g such that the expectations exist, F(Ne(NV)) = AEg(V +1). More generally, if $ = yn X,, where {X,> i+ > O} are independent identically distributed non-negative integer-valued random variables, show that E(Sg(S)) = AE(g(S + Xg) Xo). 

## 3.9 Exercises. Simple random walk 

1. Let 7 be the time which elapses before a simple random walk is absorbed at cither of the absorbing barricrs at0 and NV, having started atk where 0 < k =< N. Show that F(T < oc) = 1 and ECP) =< 00 for allk > 1. 2. Forsimple random walk S with absorbing barriers at O and NV, let W be the event that the particle is absorbed at 0 rather than at NV, and let pp = F(W | Sg = &}. Show that, if the particle starts at k where 0 < & < WN, the conditional probability that the first step is rightwards, given W, equals PPi+1/ Pe. Deduce that the mean duration J, of the walk, conditional on W, satisfies the equation PPk +1 Fk+1 — Pete + (Pk — PPR 4-1 = —pk, forO<k < N. Show that we may take as boundary condition /g = 0. Find J; in the symmetric case, when p = 7 3. With the notation of Exercise (2}, suppose further that at any step the particle may remain where it is with probability r where p + g¢ +r = 1. Show that J; satisfies PPe4 ites — Ul — vdde + api dk-1 = — Pk and that, when ¢ = g/p # |, Fe = +1 ey1 flo x +p)on, -— Ae2NeMA 0) p-q ra { L— pN 4. Problem of the points. A coin is tossed repeatedly, heads turning up with probability p on cach toss. Player A wins the game if m heads appear before # tails have appeared, and player B wins otherwise. Let poz, be the probability that A wins the game. Set up a difference equation for the pin. What are the boundary conditions? 5. Consider a simple random walk on the set [0,1,2,..., W} in which each step is to the right with probability p or to the left with probability ¢ = 1 — p. Absorbing barviers are placed at 0 and NV. Show that the number X of positive steps of the walk before absorption satisfies 

E(X) = {Dy —k + NU — pd} 

where D, is the mean number of steps until absorption and p;, is the probability of absorption at 0. 

6. (a) “Millionaires should always gamble, poor men never” [J. M. Keynes]. (b) “If I wanted to gamble, I would buy a casino” [P. Getty]. {c) “That the chance of gain is naturally overvalucd, we may learn from the universal success of lotteries” [Adam Smith, 1776]. Discuss. 

+Pepys put a simple version of this problem to Newton in 1693, but was reluctant to accept the correct reply he received. 

22 

Problems 

Exercises [3.10.1}-f3.11.6] 

## 3.10 Exercises, Random walk: counting sample paths 

1. Consider a symmetric simple random walk § with Sg = 0. Let T = min{a = 1: Sy = O} be the time of the first return of the walk to its starting point. Show that 

PP = 2n) = ——_{“"l a ]a-", 2n—l\a and deduce that E(T%} < co if and only ifa@ < 1 You may need Stirling's formula: a! ~ aden,l 

2. For asymmetric simple random walk starting at 0, show that the mass function of the maximum satisfies P{M, = 7) = P(S, =r} + P(S, =r +1) forr > 0. 

3. Fora symmetric simple random walk starting at 0, show that the probability that the first visit to So, takes place at time 24 equals the product P(5Sa, = O)P(S3,2, = 0), forO = k < x. 

## 3.11 Problems 

1. (a) Let ¥ and ¥ be independent discrete random variables, and let g, 4: ER — E. Show that ¢(X) and #{Y) are independent. 

- (b) Show that two discrete random variables X and ¥ are independent if and only if fyy(x, y) = fx (x) fy Oy) forall x, y eR. 

- {c) More generally, show that X and ¥ are independent if and only if fyy(x, y) can be factorized as the product ¢(x)4() of a function ofx alone and a function of y alone. 

- 2. Show chat if var(X) = 0 then ¥ is almost surely constant: that is, there exists a € EK such that P(X = a) = 1. (First show that if E(X*) = 0 then F(X = 0) = 1.) 3. (a) Let X be a discrete random variable and let g : R > 2. Show that, when the sum is absolutely convergent, 

   - E(g(X)) = So g(x) P(X = x). 

      - x 

- (b) If X and ¥ are independent and g,4 : KR — RB, show that E(gQOA(Y) = Ee (XNEACKH whenever these expectations exist. 

4. Let Q = {w|, an, 3}, with P(w)) = Play) = Plw3) = i. Define X, ¥, 7: Q — Eby 

X())=1, X(o2)=2, X(@3) = 3, ¥{aj)=2, Ylay)=3, F(w@=1, Z{aj)=2, 4(a9)=2, Zfla3)=1. 

Show that X and ¥ have the same mass functions. Find the mass functions of X + ¥, X¥¥,and X/¥. Find the conditional mass functions fy)z and fzyy. 

5. For what valucs of& and @ is f a mass function, where: (a) fim = k/la(e + Da = 1.2,..., (b) fla) =kn",n = 1,2,... (zeta or Zipf distribution)? 

6. Let X and ¥ be independent Poisson variables with respective parameters A and jz. Show that: {a} X + ¥ is Poisson, parameter 4 + jz, (6) the conditional distribution of X, given X + ¥ =n, is binomial, and find its parameters. 

23 

[3.11.7]-[3.11.14] Exercises 

Discrete random variables 

7. If X is geometric, show that P(X =n+k |X > mn) = P(X =&) fork,n > 1, Why do you think that this is called the ‘lack of memory’ properly? Does any other distribution on the positive integers have this property? 

8. Show that the sum of two independent binomial variables, bin(#, p) and bin(n, p) respectively, is bin(m + n, p). 

9, Let NV be the numberofheads occurring in n tosses ofa biased coin. Write down the mass function of N in terms of the probability p of heads turning up on each toss. Prove and utilize the identity » n . _3; i (3) “= 5{ ty" +(y—2)"} 

in order to calculate the probability p, that NV is even. Compare with Problem (1.8.20). 10. Anurn contains N balls, 6 of which are blue and r (= N — 6) of which are red, A random sample of # balls is withdrawn without replacement from the urn. Show that the number B of blue balls in this samplc has the mass function 

**==> picture [145 x 21] intentionally omitted <==**

This is called the hypergeometric distribution with parameters N, b, and in, Show further that if N, 6, and ¢ approach oo in such a way that b/N — pandr/N — | — p, then WB=k) n\ ik n-k > (ie (1 — pyt*, 

You have shown that, for small # and large NV, the distribution of B barely depends on whether or not the balls are replaced in the urn immediately after their withdrawal. 

11. Let X and ¥ be independent bin{n, ») variables, and let Z = X + Y. Show that the conditional distribution of X given Z = N is the hypergeometric distribution of Problem (3.11.10). 12. Suppose X and Y take values in {0, 1}, with joint mass function f(x, y). Write f(0,0) = a, f(0, 1) = 6, f(1,9) = c, fC, l) = d, and find necessary and sufficient conditions for X and Y to be: (a) uncorrelated, (b) independent. 

13. (a) If X takes non-negative integer values show that 

**==> picture [86 x 26] intentionally omitted <==**

- (b) An um contains 8 blue and r red balls. Balls are removed at random until the first blue ball is drawn. Show that the expected number drawn is (6 + r + 1)/{b + 1). 

- (c) The balls are replaced and then removed at random until all the remaining balls are of the same colour. Find the expected number remaining in the urn. 

14, Let X), X2,...,Xn be independent random variables, and suppose that X, is Bernoulli with parameter p;. Show that ¥ = X, + X2 +---+ Xn has mean and vanance given by Li it EY) = >> pe, var(¥) = 5 px] — pp). l l 

24 

Problems 

Exercises [3.11.15]-[3.11.21] 

Show that, for E(¥) fixed, var(¥) is a maximum when py) = p2 = --- = py. That is to say, the variation in the sum is greatest when individuals are most alike. Js this contrary to intuition? 15. LetX = (X), X2,..., Xa} bea vector of random variables. The covariance matrix V(X) of X is defined to be the symmetricm by a matrix with entries (vj; ° 1 <i, 7 <a) givenbyo; = cov(X;, Xj}. Show that [VCX}| = 0 if and only if the X; are linearly dependent with probability one, in that Pla)X| +a2X2+-+-+anXn = 6) = | for some a and b. ([V| denotes the determinant of V.) 

16, Let ¥ and ¥ be independent Bernoulli random variables with parameter 5 Show that ¥ + ¥ and |X — ¥| are dependent though uncorrelated. 

17. Asecretary drops # matching pairs of letters and envelopes down the stairs, and then places the letters into the envelopes in a random order. Use indicators to show that the number X of correctly matched pairs has mean and variance | for all x > 2. Show that the mass function of X converges to a Poisson mass function as n + oc. 18. LetX = (X,, X2,...,X,) bea vector of independent random variables each having the Bernoulli distribution with parameter p. Let f : {0, 1)” — RE be increasing, which is to say that f(x) < fq) whenever +; < y; for each:. 

(a} Let e(p} = EC fCX)). Show that e(p,) = e(po) if py < po. (b) FKG inequality}. ict f and g be increasing functions from {0, |}" into R. Show by induction on # that cov( f(X), 2(X)) = 0. 

19. Let R{p) be the reliability function of a network G with a piven source and sink, each edge of which is working with probability p, and let A be the event that there exists a working connection from source to sink. Show that Rip) = > Ta(w)p%© 1 — pyr NO ey 

where q is a typical realization (.e., outcome) of the network, (a) is the number of working edges of , and m is the total number of edges of G. Deduce that R’{p) = cov(i4, N/{p(1 — p)}, and hence that REPU = ROD) piggy , /meR(PMI = REP) pil - p) Vo pd =p) 

20. Let R(p) be the reliability function of a nctwork G, cach edge of which is working with probability p. (a) Show that R(p) p2) = R(p1)R(p2) if0 = py, pz = 1. (b) Show that &(p’) =< R{p)’ for allO < p < land y = 1. 21. DNA fingerprinting. In a certain style of detective fiction, the sleuth is required to declare “the criminal has the unusual characteristics ...; find this person and you have your man”. Assume that any given individual has these unusual characteristics with probability 10—? independently of all other individuals, and that the city in question contains 10” inhabitants. Calculate the expected number of such people in the city. 

(a) Given that the police inspector finds such a person, what is the probability that there is at least one other? (b) If the inspector finds two such people, what is the probability that there is at least one more? (c) How many such people necd be found before the inspector can be reasonably confident that he has found them all? 

- *Named after C. Fortuin, P. Kasteleyn, and J. Ginibre (1971), but due in this form to T. E. Haris (1960). 

25 

[3.11,22]-[3.11.36] Exercises 

Discrete random variables 

(d) Por the given population, how improbable should the characteristics of the criminal be, in order that he (or she) be specified uniquely? 22. In 1710, J. Arbuthnot observed that male births had excceded female births in London for 82 successive years. Arguing that the two sexes are equally likely, and 2-8? is very small, he atunibuted this run of masculinity to Divine Providence. Let us assume that each birth results in a girl with probability p = 0.485, and that the outcomes of different confinements are independent of cach other. Ignoring the possibility of twins (and so on), show that the probability that girls outnumber boys in 21 live births is no greater than CP) pa lai (¢ — p}}, where g = 1 — p. Suppose that 20,000 children are born in each of $2 successive years. Show that the probability that boys outnumber girls every year ig at least 0.99. You may need Stirling’s formula. 23. Consider a symmewic random walk with an absorbing barrier at N and a reflecting barrier at 0 {so that, when the particle is at 0, it moves to 1 at the next step). Let a,( J) be the probability that the particle, having started at &, visits O exactly / times before being absorbed at WY. We make the convention that, if& = 0, then the starling point counts as one visit. Show that QAYw=X = TSFkhNe - NWazyr 5 ij>1,O<k<Na = = 7 24. Problem of the points (3.9.4). A coin is tossed repeatedly, heads turning up with probability p on each toss, Player A wins the game if heads appears at least m times before tails has appeared 1 times; otherwise player B wins the game. Find the probability that A wins the game. 

25. A coin is tossed repeatedly, heads appearing on each toss with probability p. A gambler starts with initial fortune & (where 0 < & < N); he wins one point for each head and loses one point for each tail. If his fortune is ever 0 he is bankrupted, whilst if it ever reaches V he stops gambling to buy a Jaguar. Suppose that p < i. Show that the gambler can increase his chance of winning by doubling the stakes. You may assume that k and N are even. 

What is the corresponding sirategy if p > 5? 26. A compulsive gambler is never satisfied. At each stage he wins £1 with probability p and loses £1 otherwise. Find the probability that he is ultimately bankrupted, having started with an initial fortune of £4. 27. Range of random walk. Let {[X, : > 1} be independent, identically distributed random variables taking integer values. Let Sg = 9, 5, = 397, X;. The range Ry of Sp, S1,-.., Sy is the number of[distinct][ values][taken][ by][the][sequence.][Show][that][ P(R,][=][R,—1][+1)][=][PCS,][ 52][---][5,][4][0),] and deduce that, asm — oo, 

1 —KECRa) > PCS;. # O forall k > 1). nt 

Hence show that, for the simple random walk, n~!E( Ry) > |p — gl asin > oc. 28. Arc sine law for maxima. Consider a symmetric random walk S starting from the origin, and let M4, = max{$;:0 <i < a}. Show that, for: = 24, 2k + 1, the probability that the walk reaches Mz, for the first time at time / cquals SP(S2x = O)P(S2_,_2, = 0). 

29, Let § be a symmetnc random walk with Sg = 0, and let N, be the number of points that have been visited by S exactly once up to time n. Show that E(N,) = 2. 30. Family planning. Consider the following fragment of verse entitled ‘Note for the scientist’. People who have three daughters try for more, And then its fifty-fifty they'll have four, Those with a son or sons will let things be, 

26 

Exercises [3.11.31 ]-[3,.11.37] 

## Problems 

Hence all these surplus women, QED. 

(a) What do you think of the argument? 

(b} Show that the mean number of children of either sex in a family whose fertile parents have followed this policy equals 1. (You should assume that each delivery yields exactly one child whose sex is equally likely to be male or female.) Discuss. 31. Let 8 > 1, let py, po,... denote the prime numbers, and let V(1), V(2),... be independent random variables, V(j) having mass function P(N (i) = &) = (1 -—y»; yf fork > 0, where y; = p;? for all i. Show that M = [772 pre is arandom integer with mass function P(M =m) = Cm—4 for m > 1 (this may be called the Dirichlet distribution), where C is a constant satisfying fora} 1 fora] 1 -1 f B c=T(1-4)-(Si=l Ppt m=] 5)m - 32. N+ 1 plates are laid out around a circular dining table, and a hot cake is passed between them in the manner of a symmetric random walk: each time it arrives on a plate, it is tossed to one of the twa neighbouring plates, each possibility having probability 7 The game stops at the moment when the cake has visited every plate at least once. Show that, with the exception of the plate where the cake began, cach plate has probability 1/4 of being the last plate visited by the cake. 33. Simplex algorithm. There are (/)) points ranked in order of merit with no matches. You seek to reach the best, &. If you are at the /th best, you step to any one of the j — 1 better points, with equal probability of stepping to each. Let r; be the expected number of steps to reach B from the /th best vertex. Show that rj = a k-!, Give an asymptotic expression for the expected time to reach B from the worst vertex, for large m,n. 34. Dimer problem. There arc # unstable molecules in a row, #71, #12,... ,#t,. One of the n — 1 pairs of neighbours, chosen at random, combines to form a stable dimer; this process continues until there remain &/, isolated molecules no two of which are adjacent. Show that the probability that mm, remains isolated is ey yr! —» e7! asm — oo. Deduce that limy+ogn7! EU, = e7?. 35. Poisson approximation. Let {7, : 1 <r < n} be independent Bernoulli random variables with respective parameters {py : 1 <r <n} satisfying py <c < 1 forallr andsomec. Leta = S77_) py and X = 377_, X,. Show that PX skys.akk!@ —h 41 +O[Amaxr py + Pea--A max py . 36. Sampling. The length of the tail of the rth member of a troop of W chimeras is x». A random sample of n chimeras is taken (without replacement) and their tails measured. Let J, be the indicator of the event that the rth chimera is in the sample. Set Xp=ul, — 1 1 * » 1 3 Y= ana = Soar oF = yr — x). ral r=l r=l Show that E(Y) = y, and var(¥) = (N — n)o2/tn(N — 1}. 37. Berkson’s fallacy. Any individual in a group G contracts a certain disease C with probability y¥; such individuals are hospitalized with probability c. Independently of this, anyone in G may be in hospital with probability a, for some other reason. Let X be the number in hospital, and Y the 

27 

[3.11.38]3.11.40] Exercises 

Discrete randum variables 

number in hospital who have C (including those with C admitted for any other reason). Show that the correlation between X and F is 

**==> picture [40 x 20] intentionally omitted <==**

**==> picture [104 x 22] intentionally omitted <==**

**----- Start of picture text -----**<br>
ij vp (L—aj{l—ye)<br>l-ye—-yp aguyenaye”a+ye—aye<br>**----- End of picture text -----**<br>


## where p=a+c—ae. 

It has been stated crroncously that, when a(X, ¥) is near unity, this is evidence for a causal relation between being in G and contracting C. 

38. A telephone sales company attempts repeatedly to sell new kitchens to each of the N families ina village. Pamily ¢ agrees to buy a new kitchen after it has been solicited K,; times, where the Kj are independent identically distributed random variables with mass function f(a) = P(K; =n). The value oo is allowed, so that f{oc) = 0. Let X,, be the number of kitchens sold at the rth round of solicitations, so that X, = we i{x;=n}- Suppose that N is a random variable with the Poisson distnibution with parameter v. (a) Show that the X, are independent random variables, X, having the Poisson distribution with parameter vf(r). {b} The company loses heart after the Tth round of calls, where 7 = inf{az : X, = O}. Let S=X,+X24+---4+ Xp7 be the number of solicitations made up to time 7. Show further that E($) = vECF(T)) where F(A) = fl) 4+ FQ) +--+ + fe). 39. A particle performs a random walk on the non-negative integers as follows. When at the point 2 (> 0) its next position is uniformly distributed on the set {0,1,2,...,0-+ 1}. When it hits 0 for the first time, it is absorbed. Suppose it starts at the point a. 

- {a) Find the probability that its position never exceeds a, and prove that, with probability 1, it is absorbed ultimately. 

- (b) Find the probability that the final step of the walk is from 1 toO when a = 1. {c)} Find the expected number of steps taken before absorption when a = 1. 

40. Let G be a finite graph with neither loops nor multiple edges, and write dy for the degree of the vertex v. An independent set is a set of vertices no pair of which is joined by an cdge. Let a(G) be the size of the largest independent set of G. Use the probabilistic method to show that a(G) > 37, U/(dy + 1). [This conclusion is sometimes referred to as Turin 's theorem.] 

28 

## ContinuousLJ random variablese 

## 4.1 Exercises. Probability density functions 

1, For what values of the parameters are the following functions probability density functions? l (a) f(x) = C(x] —x)} 2, 0 < x < 1, the density function of the ‘arc sine law’. (b) f(x) = C exp(—x — e~*), x € R, the density function of the ‘extreme-value distribution’. (c) fq) = C4 x2)" x eR. 

2. Find the density function of ¥ = aX, where a > O, in terms of the density function of X. Show that the continuous random variables X and — X have the same distribution function if and only if Ix(x) = fx(—x) forallx eR, 3. If f and g are density functions of random yanables X and Y, show that af + (1 —a@)gisa density function for 0 < a < 1, and describe a random variable of which it is the density function. 4. Survival. Let X be a positive random variable with density function f and distribution function F. Define the hazard function H(x) = — log|| — F(x)] and the hazard rate 

**==> picture [183 x 21] intentionally omitted <==**

Show that: 

(a) r(x) = H'(x) = f@)/{1 — F(x)}, 

(b) If r(x) increases with x then H(x)/x increases with x, 

(c) H(x)/x increases with x if and only if [1 — F(x)]* < 1— F{ex) forall0 <a@ < 1, (d) If H(x)/x increases with x, then H(x + y) > H(x) + H(y) forall x, y > 0. 

## 4,2 Exercises. Independence 

1. Tam selling my house, and have decided to accept the first offer exceeding £K. Assuming that offers are independent random variables with common distnbution function #’, find the expected number of offers received before I sell the house. 

2. Let X and ¥ be independent random variables with common distribution function F and density function f. Show that V = max{X, ¥} has distribution function P(V < x) = F(x)* and density function fy (x) = 2f{x)F (x), x € R. Find the density function of UV = min{X, Y}. 3. The annual rainfall figures in Bandrika are independent identically distributed continuous random variables {X; : ¢ > 1}. Find the probability that: 

29 

[4.2.4] [4.4.5] Exercises 

Continuous random variables 

(a) XY < Xo < X4 < X4, (pb) X, > X. < X3 < X4. 4. Let{X, : + = 1} be independent and identically distributed with distribution function F satisfying F(y) < 1 for all y, and let ¥(y) = min{k : X, > y}. Show that 

aH 3 (Yt) <—-= E¥(y)) —|_—l-e-.al 

## 4.3 Exercises. Expectation 

1. Por what values of @ is E{|X |") finite, if the density function of ¥ is: {a} fixj)se* forx > 0, (b) fix) = CO + x7)" forx € R? If @ is not integral, then E{|X|") is called the fractional moment of order a of X, whenever the expectation is well defined; see Exercise (3.3.5). 

2. Let X1,X2,..-,X, be independent identically distributed random variables for which E(Xa) exists. Show that, ifa <n, then E(S,,/5,) = m/n, where Sp, = XN, + Xo +--+ + Xm. 

3. Let X be a non-negative random variable with density function f. Show that 

E(X’) =f0os rx’! P(X > x)dx 

for any r > | for which the expectation is finite. 

4, Show that the mean jz, median m, and variance o* of the continuous random variable X satisfy (u— my <0, 

5. Let X be arandom variable with mean yp and continuous distribution function #, Show that 

**==> picture [137 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
|-ooa Pixjdx = |idoS [1 — F(x)|dx,<br>**----- End of picture text -----**<br>


if and only if a = jp. 

## 4.4 Exercises. Examples of continuous variables 

1. Prove that the gamma function satisfies C(t) = (¢ — 1) — 1) fort > 1, and deduce that Cin) = (a — 1)! form = 1,2,.... Show that (4) = ,/m and deducc a closed form for [im + 5) fora = 0,1,2,.... 2, Show, as claimed in (4.4.8), that the beta function satisfies Bla, B) = Pla) (b)/ O(a + B). 3. Let X have the uniform distribution on [0,1]. For what function g does ¥ = e{X) have the exponential distribution with parameter 1? 4, Find the distribution function of a random variable X with the Cauchy distribution. For what values of a does |X| have a finite (possibly fractional) moment of order «7? 5. Log-normal distribution. Let ¥ = e* where X has the N(O, 1) distribution. Find the density function of ¥. 

30 

Dependence 

Exercises [4.4.6]-[4.5.5] 

6. Let X be N(jt, 07). Show that E{(X — 2)g(X)} = o7E(g’(X)) when both sides cxist. 

7. With the terminclogy of Exercise (4.1.4), find the hazard rate when: (a) X has the Weibull distribution, P(X > x) = exp(—ax8-!), x > 0, (b) X has the exponential distribution with parameter 4, (c) X has density function af + (1 — ag, where O < g < | and f and g are the densities of exponential variables with respective parameters 4 and yz, What happens to this last hazard rate r(x) in the limit asx > oo? 

**==> picture [369 x 41] intentionally omitted <==**

**----- Start of picture text -----**<br>
8. Mills’s ratio. For the standard normal density ¢(x), show that $’(x) + x@(x) = 0. Hence show<br>that<br>1 ] 1—@(x) 1 1 3<br>--x =<ep ——d(x) _¢< --ato:prs += 0.<br>**----- End of picture text -----**<br>


## 4.5 Exercises. Dependence 

1. Let 

FO,X,y)y) ==~Feeli exptexpyltllal **—** px°y"}1,2,,2xe yy, x, **y** eER. Show that f is a continuous joint density function, but that the (first) marginal density function g(x) = fee f{x, y) dy is not continuous. Let @ = {gy : 2 > 1} bea set of real numbers, and define 

**==> picture [127 x 28] intentionally omitted <==**

Show that fo is a continuous joint density function whose first marginal density function is discontinuous at the points in Q, Can you construct a continuous joint density function whose first marginal density function is continuous nowhere? 

2. Buffon’s needle revisited. Two grids of parallel lines are superimposed: the first grid contains lines distance a apart, and the second contains lines distance & apart which are perpendicular to those of the first set. A needle of length r (< min{a, 6}) is dropped at random. Show that the probability it intersects a line equals r{2a + 2b — r)/{2ab). 

3. Buffon’s cross. The plane is ruled by the lines y = n, form = 0, +1,..., and on to this plane we drop a cross formed by welding together two unit necdles perpendicularly at their midpoints. Let Z be the number of intersections of the cross with the grid of parallel lines. Show that E(2/2) = 2/x and that Ji var(Z/2) = 3—-Y2———a — =:544 

If you had the choice of using either a needle of unit length, or the cross, in estimating 2/7, which would you use? 4, [et X and ¥ be independent random variables each having the uniform distribution on |0, 1]. Let U = min{X, ¥} and V = max{X, Y}. Find E(t’), and hence calculate cov(U, V). 

5. Let X and ¥ be independent continuous random variables, Show that 

## E(g(X)AC¥)) = E(e(X))EG(¥)), 

whenever these expectations exist. If X and ¥ have the exponential distribution with parameter 1, find E{exp(5(X + Y))}. 

31 

[4.5.6]-[4.6.9] Exercises 

Continuous random variables 

6. Three points A, B, C are chosen independently at random on the circumference of a circle. Let &(x) be the probability that at least one of the angles of the tiangle ABC exceeds x». Show that 

## bQ)[=] 1-@x-1? iff<x<4, 3(1-x)? ifh<x<l, 

Hence find the density and expectation of the largest angle in the triangle. 

7. Let {X,:1 <r < #} be independent and identically distributed with finite variance, and define X =n! 37"_, X,. Show that cov(X, X, — X) =0. 

8. Let X and ¥ be independent random variables with finite variances, and let U = X + ¥ and V = XY. Under what condition are UV and V uncorrelated? 

9. Let X and ¥ be independent continuous random variables, and let U’ be independent of X and Y taking the values +1 with probability 7 Define § = UX and fT = UY. Show that § and 7 are in general dependent, but S$? and T¢ are independent. 

## 4.6 Exercises. Conditional distributions and conditional expectation 

1. A point is picked uniformly at random on the surface of a unit sphere. Writing © and @ for its longitude and latitude, find the conditional density functions of © given ®, and of ® given G. 

2. Show that the conditional expectation w(X) = E(Y | X) satisfies EQ (X)g(X)) = E(¥2(X)), for any function g for which both expectations exist. 

3. Construct an example of two random variables X and ¥ for which E(Y) = o6 but such that E(Y | X} < co almost surely. 4. Find the conditional density function and expectation of Y given X when they have joint density function: (a) fa. y)=A%e YY ford <x sy < 00, (b) f(x, y) = xeTX UT) forx, y = 0. 

- §, Let Y be distributed as bin(m, ¥), where X is a random variable having a beta distribution on [0, 1| with parameters a and 6. Describe the distribution of ¥, and find its mean and variance. What is the distribution of Y in the special case when X is uniform? 

- 6 Let {X; : + > 1} be independent and uniformly distributed on [0, 1]. LetO < x < 1 and define 

   - N=minfa > 1:X)+X3+---+Xy > x}. 

Show that P(N > a) = x" /#!, and hence find the mean and variance of NV. 

7. Let X and ¥ be random variables with correlation p. Show that E(var(¥ | X)} < (1 — p*) var ¥. 8 Let X, ¥, Z be independent and exponential random variables with respective parameters 4, (2, v. Find P(X < ¥ < 4). 

9. Let X and ¥ have the joint density f(x,y) =exQy —x)Je%, Ox < y < mo. (a) Find c. 

- (b) Show that: fxyy|y=6xQ—xy7, Ox <y, frxQ |= -x)e, OXx Sym. 

32 

Functions of random 

variables 

Exercises [4.6.10]-[4.7.12] 

(c} Deduce that E(X | ¥} = 4¥ and E(¥ | X¥) = X + 2. 10. Let {X; : ¢ = O} be independent and identically distributed random variables with density function f and distribution function F. Let NW = minfa = 1: X, > Xo} and M = min{fa > 1: Xp > Xy Beet = Xp_] < Xn}. Show that X,, has distribution function F + (1 — F)log(] — F), and find F(M = nt). 

## 4.7 Exercises. Functions of random variables 

1. Let X, ¥, and 4 be independent and uniformly distributed on [0, 1]. Find the joint density function of XY and Z?, and show that (XY < Z) = 3. 2. Let X and ¥ be independent exponential random variables with parameter 1. Find the joint density function of 7? = X¥ + ¥ and V = X/(X + ¥), and deduce that VY is uniformly distributed on [0, 1]. 3. Let X be uniformly distributed on [0, 57). Find the density function of ¥ = sin X. 4. Find the density function of ¥ = sin-! X when: (a) X is uniformly distributed on [0, 1], 

- (b) X is uniformly distnbuted on [—1, 1]. 

5. Let X and ¥ have the bivariate normal density function 

**==> picture [348 x 81] intentionally omitted <==**

**----- Start of picture text -----**<br>
y= — _ mn (2 om Dox yt<br>fx. y) Qn/1—1p? exp { a21- p?) gel? = 29 y+<br>Show that X and 4 = (¥ — pX)/v1— p* are independent (0, 1) variables, and deduce that<br>MX > 0, ¥>0)=24+— sin?<br>> 0, ¥ > J=atay sin 2p.<br>**----- End of picture text -----**<br>


6. Let X and Y have the standard bivariate normal density function of Exercise (5), and define Z = max{X, ¥}. Show that E(Z) = ./(1 — o)/7, and E(Z2) = 1. 

7. Let X and ¥ be independent exponential random variables with parameters A and jz, Show that #4 = min{X, F} is independent of the event {¥ < F}. Find: (a) P(X = 2), (b) the distributions of ’ = max{¥ — ¥, 0}, denoted (X — ¥)+, and V = max{X, Y} — min{X, ¥}, fc) P(X <1 < ¥ 4+ ¥) wheret > 0. 

8. A point (XY, ¥) is picked at random uniformly in the unit circle. Find the joint density of R and X, where R? = X? 4 ¥?. 9. Apoint (X, Y, Z) is picked uniformly at random inside the unit ball of R*. Find the joint density of Z and R, where R* = X? 4 ¥? 4 27. 

10, Let X and Y be independent and exponentially distributed with parameters A and jz. Find the joint distribution of S = X + ¥ and R = X/(X + ¥). What is the density of R? 11. Find the density of ¥ = a/(1 + x2), where X has the Cauchy distribution. 12, Let (X, ¥) have the bivariate normal density of Exercise (5} with 0 < p < 1. Show that [1 dL - bad — S{a}][11-P@)[ = PX >a, ¥ > b) <T1—- P@)[[1 — Po) +SNa 

33 

[4.7.13]-[4.8.8] Exercises 

Continuous random variables 

where ¢ = (6 — pa)/+/1 — p*,d = (a— pb)/+/1 — p*, and ¢ and © are the density and distribution function of the (0, 1) distribution. 

13. Let X have the Cauchy distribution. Show that Y = X—! has the Cauchy distribution also. Find another non-trivial distribution with this property of invariance. 

414. Let X and ¥ be independent and gamma distnbuted as (A, a), P(A, 6) respectively. Show that W = X+4+¥ and Z = X/(X+Y) are independent, and that Z has the beta distribution with parameters a, p. 

## 4.8 Exercises. Sums of random variables 

- 1, Let X and ¥ be independent variables having the exponential distribution with parameters A and jt respectively. Find the density function of X + Y. 

2. Let X and Y be independent variables with the Cauchy distribution. Find the density function of aX + BY where af 4 0. (Do you know about contour integration?) 3. Find the density function of Z = X + ¥ when X and Y have joint density function f{x, y) = Set ye OY, x,y 20. 4. Hypoexponential distribution. Let {X, : r = 1} be independent exponential random variables with respective parameters {A, : r > 1} no two of which are equal. Find the density function of Sp = Sh_| X,- [Hint: Use induction.] 

5. (a) Let X, ¥, Z be independent and uniformly distributed on [0, 1]. Find the density function of X+Y+4+2Z. 

- (b) If {X, : r > 1} are independent and uniformly distributed on [0, 1], show that the density of yor Xp at any point x € (0, n) is a polynomial in x of degree n — 1. 

- 6. For independent identically distributed random variables X and Y, show that UV = X + Y and V = X — ¥ are uncorrelated but not necessarily independent. Show that U and V are independent if X and ¥ are N(O, 1). 7. Let X and ¥ have a bivariate normal density with zero means, variances o*, r2, and correlation p. Show that: @) EX | yy = y, T 

- (b) var(X | ¥) = 0?(1 — 2), (a? + pot)z 

- ()c) EXE@ || X+¥=z)=-o24+2par——,+12 d) a*t“(l—2,2 p*)2 

- (@) var(Xvar(X |X| + Y¥ =z) ) = =————_,.t242p01r+ 62 8. Let X and Y be independent (0, 1) random variables, and let Z = X + Y. Find the distribution and density of Z given that X > Qand ¥ > 0. Show that 

E(Z |X >0, ¥ > 0) = 2,/2/z. 

34 

Muftivariate normal distribution 

Exercises (4.9.1]-[4.9.9] 

## 4.9 Exercises. Multivariate normal distribution 

1. Asymmetric matrix is called non-negative (respectively positive) definite if its eigenvalues are non-negative (respectively strictly positive). Show that a non-negative definite symmetric matrix V has a square root, in that there exists a symmetric matrix W satisfying W2 = V. Show further that W is non-singular if and only if V is positive definite. 2. If X is a random vector with the V(t, ¥) distribution where V is non-singular, show that Y = (X — wow! has the V(@, T) distribution, where 1 is the identity matrix and W is a symmetric matrix satisfying W2 = V. The random vector Y is said to have the standard multivariate normal distribution. 3. LetX = (X),X3,...,X,_) have the N(z, ¥) distribution, and show that ¥ = a, X, + a29X2 + +++ + a,X, has the (univariate) VGj2, @*) distribution where n Al = S54) EX), gt = Soa? var(X,) + 2S~ ajajcov(X;, Xj). i=l| i=] i<j 4. Let X and ¥ have the bivariate normal distribution with zero means, unit variances, and correlation @. Find the joint density function of X + F and X -—- Y, and their marginal density functions. 5. Let X have the N(O, 1) distribution and let a > 0. Show that the random variable ¥ given by ¥= , { X—X **i** ff|X|>a |X| <a 

has the W(0, 1) distribution, and find an expression for g(a) = cov(X, ¥) in terms of the density function @ of X. Does the pair (X, ¥) have a bivariate normal distribution? 6. Let {¥, : | <r <n} be independent N(O, 1) random variables, and define X; = ean cyr¥y, 1 <r <a, for constants cj,. Show that ire E(X; | Xz} = (SesDorsit)Ckr Xx. 

What is var(X; | X%)? 7. Letthe vector (X; : 1 <r <n) have a multivariate normal distribution with covariance matrix V = (y;;). Show that, conditional on the event 5°} X, = x, Xj has the N (a, 6) distribution where a= (ps/t)x,6 =s°(1 — p”), and s? = wy, 17 = Soap Yifs O = Ly is/ (St). 8. Let X, ¥, and Z have a standard trivariate normal distribution centred at the origin, with zero means, unit variances, and correlation coefficients 91, 97, and 3. Show that P(X 1 l . _ > 0,¥ >0,Z>0)= 5 + p-fsinm 1 oy +sin | p2 +sin! 3}. 

9. Let X, ¥Y, Z have the standard trivariate normal density of Exercise (8), with 9) = e(X, ¥). Show that B(Z | X.¥)} = {03 — p1pa)X + (on — pr3)¥ }/(l — of), var(Z | X,¥) = {1 — pf — 65 — 03 +21 p203}/(1 — pf). 

35 

[4.10.1)-[4.11.7] Exercises 

Continuous random variables 

. 

## 4.10 Exercises. Distributions arising from the normal distribution 

1. Let Xj and X> be independent variables with the x°Gn) and x7{r) distributions respectively. Show that X; + Xy has the ¥7( + #) distribution. 

2. Show that the mean of the t{r} distribution is 0, and that the mean of the F (r,s) distribution is s/@ — 2) ifs > 2. What happens ifs = 2? 

3. Show that the ¢({1) distribution and the Cauchy disiribution are the same. 4. Let X and ¥ be independent variables having the exponential distribution with parameter 1. Show that X/ ¥ has an F distribution. Which? 5. Use the result of Exercise (4.5.7) to show the independence of the sample mean and sample variance of an independent sample from the N(jt, a*) distribution. 

6. Let {X, : 1 < r < a} be independent N(O, 1) vanables. Let Y € [0,2] be the angle between the vector (X1, %2,...,X,)} and some fixed vector in R”. Show that Y has density fGb) = (sin #284, dn — 4), O < & < x, where B is the beta function. 

## 4.11 Exercises. Sampling from a distribution 

1. Uniform distribution. Jf { is uniformly distributed on 0, |], what is the distribution of X = [nll] +1? 

2. Random permutation. Given the first » integers in any sequence Sg, proceed thus: {a) pick any position Py from {1,2,...,} at random, and swap the integer in that place of Sg with the integer in the ath place of So, yielding $). 

(b) pick any position Py from {1,2,...,#— 1} atrandom, and swap the integer in that place of 5, with the integer in the (# — 1)th place of 5), yielding S>, 

- (c) atthe (¢ — 1th stage the integer in position P._), chosen randomly from {1,2,...,4—-rf+ 1}, is swapped with the integer at the (1 — r + 1th place of the sequence §,_1. 

- Show that 5,,_; is equally likely to be any of the a! permutations of {1,2,..., #4}. 

3. Gamma distribution. Use the rejection method to sample from the gamma density I (4, 1) where #{= 1) may not be assumed integral. [Hint: You might want to start with an exponential random vaniable with parameter | /t.] 

4. Beta distribution. Show how to sample from the beta density O(a, 8) where a, 8 > 1. [Hint Use Exercise {3).} 

5. Describe three distinct methods of sampling from the density f(x) = 6x(1 —x), O<x <1. 6. Aliasing method. A finite real vector is called a probability vector if it has non-negative entries with sum 1. Show that a probability vector p of length m may be written in the form 

1 nn p= — 1 S Yrs r=1 

where each vy; is a probability vector with at most two non-zero entrics. Describe a method, based on this observation, for sampling from p viewed as a probability mass function. 7. Box—Muller normals. Let U7, and U2 be independent and uniformly |distributed on [0, 1], and let 7; = 2; — 1. Show that, conditional on the event that R = Vi? + ee <1, X=_ R 2h—2logR*,~ op? Y= 2tT [210gpp? ; 

36 

Coupling and Poisson approximation 

Exercises [4.11.8]-[4.12.3] 

are independent standard normal random variables. 8 Let U be uniform on 0, 1} and@ < g < 1. Show that ¥ = 1+ |log U /log q} has a geometric distribution, 9, A point (X, Y) is picked uniformly at random in the semicircle xe y =< 1, x = 0. Whatis the distribution of Z = ¥/X7? 

10, Hazard-rate technique. Let X be a non-negative integer-valued random variable with A(r}) = PX =r [|X =r). If (0; : i = O} are independent and uniform on [0, 1], show that 7 = min{a : Uy = A(a)} has the same distribution as X. 

ll. Antithetic variables. Let ¢(1), 13, ... ,%,) be an increasing function in all its variables, and let {L : r > L} be independent and identically distributed random variables having the uniform distribution on [0, 1]. Show that cov{ g(Uy, Uz, ..., Un), @(l — Uy, | — Ua,..., 1 -— Un} <0. [Hint: Use the FKG inequality of Problem (3.10.18)}.] Explain how this can help in the efficient estimation of f = fe g(x)dx, 

12. Importance sampling. We wish to estimate J = f g(x) fy(ajdx = E(g(X)), where either it » is difficult to sample from the density fy, or g(X) has a very large variance. Let fy be equivalent to fy, which is to say that, for all x, fy(x) = 0 if and only if fy(x) = 0. Let {¥) :0 <i < A) be independent random variables with density function fy, and define 

**==> picture [9 x 4] intentionally omitted <==**

Show that: {a) sO) BU) = 1B [LORDfy ; (b) vary) 1 ¥y? feiry = 2 ff SEP) _ pa), a fy(¥) {c) # “5; fasn— 20. (See Chapter 7 for an account of convergence.) The idea hete is that fy should be easy to sample from, and chosen if possible so that var J is much smaller than a—"[E(g(X)") — £7]. The function fy is called the importance density. 13. Construct two distinct methods of sampling from the arc sin density 

**==> picture [123 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
a 5 ee, ee<br>f@) —— O<x<1<br>ml—xé4<br>**----- End of picture text -----**<br>


## 4.12 Exercises. Coupling and Poisson approximation 

1. Show that X is stochastically larger than Y if and only if E((%)) > Ete{P)) for any nondecreasing function « for which the expectations exist. 2. Let ¥ and ¥ be Poisson distributed with respective parameters A and yz. Show that X is stochastically larger than ¥ if A> p. 

3. Show that the total variation distance between two discrete variables X, Y satisfies dyy(X, ¥} = 2 sup |P(X e€Al—-PY e A)|. ACR 

37 

[4.12.4]-[4.13.6] Exercises 

Continuous random variables 

4, Maximal coupling, Show for discrete random variables X, ¥ that P(X = ¥) < 1- sary (X, Y), where dyy denotes total variation distance. 

5. Maximal coupling continued. Show that equality is possible in the inequality of Exercise (4.12.4) in the following sense. For any pair X, Y of discrete random variables, there exists a pair X’, Y’ having the same marginal distributions as X, ¥ such that P(X’ = ¥’4} = 1 - sary (X, ¥). 6. Let X and ¥ be indicator variables with EX = p, EY = g. What is the maximum possible value of P(X = F), as a function of p, g? Explain how X, ¥ need to be distributed in order that P(X = ¥) be: (a) maximized, (b) minimized. 

## 4.13 Exercises. Geometrical probability 

With apologies to those who prefer their exercises better posed . .. 

1. Pick two points A and B independently at random on the circumference of a circle C with centre O and unit radius. Let IT be the length of the perpendicular from © to the line AB, and let © be the angle AB makes with the horizontal. Show that (11, @) has joint density 

i(p.@)PLU) = te: OxsSpeHl,us@«< pal, 0<0<2 en. rel — pe 

2. Let &) and S$; be disjoint convex shapes with boundaries of length &(5)), (52), as illustrated in the figure beneath. Let 6(H) be the length of the boundary of the convex hull of 8, and $3, incorporating their exterior tangents, and 6(.X) the length of the crossing curve using the interior tangents to loop round S$) and $2. Show that the probability that a random line crossing $) also crosses S2 is {6(X} — BCH)) /b(S8,). (See Example (4.13.2) for an explanation of the term ‘random line’.} How is this altered if 5, and Sz are not disjoint? 

**==> picture [192 x 9] intentionally omitted <==**

**----- Start of picture text -----**<br>
: °<br>**----- End of picture text -----**<br>


The circles arc the shapes $) and 5). The shaded regions are denoted A and &, and #(X) is the sum of the perimeter lengths of A and B. 

3. Let Sy and $3 be convex figures such that $5 C $ ,. Show that the probability that two independent random lines A, and Az, crossing $1, meet within 53 is 22 |S2|/b(51)*, where |53| is the area of Sz and &(S,} is the length of the boundary of 4). (See Example (4.13.2) for an explanation of the term ‘random line’.) 4. Let Z be the distance between two points picked independently at random in a disk of radius a. Show that E(Z) = 128a/(45z), and E(Z?) = a?. §. Pick two points A and B independently at random ina ball with centre O. Show that the probability that the angle AOB is obtuse is 2, Compare this with the corresponding result for two points picked at random in a circle. 6. A triangle is formed by A, B, and a point P picked at random ina sect 5 with centre of gravity G. Show that E|ABP| = |ABG|. 

38 

Exercises [.4.13.7]-[4.14.1] 

## Problems 

7. Apoint Dis fixedon the side BC of the triangle ABC. Two points P and Q are picked independently at random in ABD and ADC respectively. Show that E|APQ| = |AG)G2| = }ABCI, where G, and Gp are the centres of gravity of ABD and ADC. 8. From the set of all triangles that are similar to the triangle ABC, similarly oriented, and inside ABC, once is selected uniformly at random. Show that its mean area is a JABC]. 9. Two points X and ¥ are picked independently at random in the interval (0, a). By varying a, show that F(z, a) = P(|X — Y| < z) satisfies OFoFdaaep2 aa2 O<z<4, and hence find F(z, @). Letr > 1, and show that m,(a) = E(|X — ¥ |") satisfies atmd of *r a Y da r+1 

Hence find m,({a@). 

10. Lines are laid down independently at random on the planc, dividing it into polygons. Show that the average number of sides of this set of polygons is 4. [Hint: Consider n random great circles of a sphere of radius &; then let & and # increase.] 

11. A point P is picked at random in the tangle ABC. The lines AP, BP, CP, produced, meet BC, AC, AB respectively at I, M, N. Show that E|LMN| = (10 — ”)|ABC]. 12. Sylvester’s problem. If four points are picked independently at random inside the triangle ABC, show that the probability that no one of them lies inside the tnangle formed by the other three is 2, 13. Ifthrec points P, Q, R are picked independently at random ina disk of radius @, show that E|PQR| = 35a /(482). [You may find it useful that I Io sin? x sin? y sin |x ~ y|dx dy = 357/128] 14. Two points A and B are picked independently at random inside a disk C. Show that the probability that the circle having centre A and radius | AB| lies inside C is 5. 15. Two points A and B are picked independently at random inside a ball $. Show that the probability that the sphere having centre A and radius |AB| lies inside S is ie 

4.14 Problems 1. (a) Show that ihow eo? dx = ./, and deduce that {@) = ‘ : OX on we oO<* avn P 207 < OO is a density function if a > 0. (b) Calculate the mean and yariance of a standard normal variable. (c) Show that the V(0, 1) distribution function ® satisfies {x~* -1_ —x ,-3,,-427je2" <- V2x[1— P{x)] <x -1,-42?te 2°, x > 0. These bounds are of interest because ® has no closed form. ({d) LetX be N(O, 1), and a > 0. Show that P(X > x +a/x|X > x) > e Fasx 5 0. 

39 

[4.14,2]-[4.14,.11] Exercises 

Continuous random variables 

- 2 (Let X be continuous with density function f(a) = C(x — x"), wherea <x < PandC > 0. 

- {a} What are the possible values ofa and 8? (b) What is C? 

3. Let X be arandom variable which takes non-negative values only. Show that 

**==> picture [117 x 28] intentionally omitted <==**

**----- Start of picture text -----**<br>
os ox<br>SoG - Da, < X < SO ia,,<br>i=l i=1<br>**----- End of picture text -----**<br>


where Aj = {i —1 < X < i}. Deducce that 

oo ma SO PUX >) < E(X) < 14+ SOPUX =D. i=l i=l 

4. (a) Let X have a continuous distribution function F. Show that (i) #CX) is uniformly distributed on JO, 1), 

(i) —log F(X) is exponentially distributed. 

- (b) A straight line / touches a circle with unit diameter at the point P which is diametrically opposed on the circle to another point Q. A straight line QR joins Q to some point R on/. If the angle POR between the lines PQ and OR is a random variable with the uniform distribution on [— dn, 57 1, show that the length of PR has the Cauchy distribution (this length is measured positive or negative depending upon which side of P the point R lics). 

5. Let X have an exponential distribution. Show that P(X > s+x |X > s) = P(X > x), for x,s > Q. This is the ‘lack of memory’ properly again. Show that the exponential distribution is the only continuous distribution with this property. You may necd to use the fact that the only non-negative monotonic solutions of the functional equation g(x +7) = g(s)g(t) for s,t > 0, with g(0) = 1, are of the form g{s} = e“*, Can you prove this? 6. Show that X and Y are independent continuous variables if and only if their joint density function J factorizes as the product f(x, y) = g(a)A(y) of functions of the single variables x and y alone. 7. Let X and ¥ have joint density function f(x,y) = 2e°-*77, 0 «< x < y» < oo. Are they independent? Find their marginal density functions and their covanance. 

8. Bertrand’s paradox extended. A chord of the unit circle is picked at random. What is the probability that an equilateral triangle with the chord as base can fit inside the circle if: 

- {a} the chord passes through a point P picked uniformly in the disk, and the angle it makes with a fixed direction is uniformly distributed on [0, 27r), 

- (b) the chord passes through a point P picked uniformly at random on a randomly chosen radius, and the angle it makes with the radius is uniformly distributed on [0, 237). 

9. Monte Carlo. It is required to estimate J = fo e(xjdx where 0 < g(x) < 1 for all x, as in Example (2.6.3). Let X and ¥ be independent random variables with common density function fixy=lifO<x <1, fix) = 0 otherwise. Let U = Iry<g¢ x5}, the indicator function of the event that and that¥ < g(X),var(W) andlet< var(V)¥ = p(X),< var(l/), W =so3{g(X)+e(1—X)}.that, of the three, W Showis the thatmostE(U7)‘efficient’ = E(¥)estimator = ECW)of =/. J, 10. Let X1, X3,..., Xn be independent exponential variables, parameter 4. Show by induction that S= MN, +Xo+---4+ XX, has the [(A, 2) distribution. 11. Let X and Y be independent variables, P(A, mi} and P(A, 2) respectively. (a) Use the result of Problem (4.14.10) to show that % + ¥ is [(A,#-+7) when m and 7 are integral (the same conclusion is actually valid for non-integral m and nr). 

40 

Problems 

Exercises [4.14.12]-[4.14.19] 

- ({b) Find the joint density function of X + Y and X/(X + Y), and deduce that they are independent. {c) If Z is Poisson with parameter Ar, and m is integral, show that P(Z < m) = P(X > 2). (d) If0 < m <7 and B is independent of Y with the beta distribution with parameters m and n — m, show that Y # has the same distribution as X. 

12. Let Xj, X2,..., X» be independent N(0, 1} variables. (a) Show that X? is x?(1). (b) Show that x? + > is x2(2) by expressing its distribution function as an integral and changing to polar coordinates. 

(c) More gencrally, show that xt + x3 5 os x2 is x2(n). 13. Let X and Y have the bivariate normal distribution with means j 1, 22, variances a}, of, and correlation 9. Show that (a) ECX | ¥) = wi + poy(¥ — j42)/02, {b) the variance of the conditional density function fy)y is var(X | Y) = oF (1 - 9”). 14. Let X and Y have joint density function f. Find the density function of Y/X. 15. Let X and Y be independent variables with common density function {. Show that tan~! (Y/X) has the uniform distribution on (—4n, in) if and only if A 1 

[ x) fesenmide=f (xy)lx|dx = ———,sy, ER. 

Verify that this is valid if either f is the N(O, 1) density function or f(x) = a(1 + x4)! for some constant a. 

16. Let X and ¥ be independent NV’ (0, 1) variables, and think of (X, ¥) as arandom point in the planc. Change to polar coordinates (R, ©) given by R? = X74 ¥? tan@= Y/X; show that R? is x7(2), tan © has the Cauchy distribution, and & and © are independent. Find the density of 2. Find E(X2/R?) and 

E{ maxmin **{** }| **X** |,1, |¥|}|¥|} \ J” 

47. If X and Y are independent random variables, show that U = min{X, ¥Y} and V = max{X, Y} have distribution functions 

Fy (4) = 1—{1-—Fx@)H1- Fy@)}, Fy) = Fx@)Fy(v). 

Let X and Y be independent exponential variables, parameter 1. Show that 

(a) U is exponential, parameter 2, {b) V has the same distribution as ¥ + he . Hence find the mean and variance of V. 18. Let X and ¥ be independent variables having the exponential distribution with parameters 4 and jt Tespectively. Let U) = min{X, ¥}, V = max{X, Y},andW=V—-U. {a) Find P(U = X) = P(X < FY). (b) Show that U and W are independent. 

19. Let X and Y be independent non-negative random variables with continuous density functions on (0, 00). ; (a) If, given X + ¥ = uv, X is uniformly distributed on [0, w] whatever the valuc of «, show that X and Y have the exponential distribution. 

4] 

[4.14.20]-{4.14.27] Exercises 

Continuous random variables 

{b) If, given that ¥ + ¥ = u, X/u has a given beta distribution (parameters « and f, say) whatever the value of u, show that ¥ and Y have gamma distributions. You may need the fact that the only non-negative continuous solutions of the functional equation gis +f) = afs)e(t) for s,¢ > O, with g(0) + 1, are of the form g(s) = e*. Remember Problem (4.14.5). 

20. Show that it cannot be the case that L) = X¥ + ¥ where U is uniformly distributed on [0, 1] and ¥ and ¥ are independent and identically distributed. You should not assume that X and ¥ are continuous variables. 21. Order statistics. Let X,, X2,..., Xn be independent identically distributed variables with acommon density function f. Suchacollection is called a random sample. Foreacha € Q, arrange the sample values X1{w),..., Xn(w) in non-decreasing order X(1j{@) = Xa) = +--+ = Xeyle), where (1}, (2), ..., @) is a Gandom) permutation of 1,2,...,a. The new variables X¢1), X(2.--.. Xt) are called the erder statistics. Show, by a symmetry argument, that the joint distribution function of the order statistics satisfies PXay S yes Xen S Ma Sal PX, Soy...Xn S Yn, XM] < Xp <>< Xn) de! flxp)--- flraddxy --- dtp, = [> foefuseyo L(xy,---)4n an =yn 

where F is given by L@) = { 01 otherwisc,ix, <%2 See Xp, and xX = (x1,%2,...,42). Deduce that the joint density function of X(1),.--,X mj is gy) = ALY FOD-- fOr) 

22. Find the marginal density function of the Ath order statistic X¢,) of a sample with size a: 

- (a) by integrating the result of Problem (4.14.21), 

- (b) directly. 

23. Find the joint density function of the order statistics of # independent uniform variables on [0, 7]. 

24. Let X),%o,...,%, be independent and uniformly distributed on [0,1], with order statistics X 1) Xp Xo: (a) Show that, for fixed &, the density function of #X(,) converges as 1 — 90, and find and identify the limit function. 

(b) Show that log <(,, has the same distribution as — are —ly., where the ¥; are independent random variables having the exponential distribution with parameter 1. 

(c) Show that 2), Z3,..., Z», defined by 2; = (Xa Xaeziy* fork <nand Z, = (Xtayy". are independent random variables with the uniform distribution on [0, 1]. 

25, Let X1, X72, X3 be independent vanables with the uniform distnbution on [0, 1}, What is the probability that reds of lengths X|, X27, and X3 may be used to make a triangle? Generalize your answer to # rods used to form a polygon. 

26. Let ¥, and X> be independent variables with the uniform distribution on [0, 1]. A stick of unit length is broken at points distance X, and X from one of the ends. What is the probability that the three picecs may be used to make a triangle? Generalize your answer to a stick broken in # places. 27, Let X, ¥ be a pair of jointly continuous variables. (a) Hélder’s inequality. Show that if p,g > land p~! +7! = 1[then] u|X¥| < {E|x?|}/Pfayeipl, 

42 

Exercises [4,.14.28]-[4.14,34] 

## Problems 

## Set p = g = 2 to deduce the Cauchy—Schwarz incquality E(XY)* < ECX7)R(¥*). (b) Minkowski’s inequality. Show that, if p > 1, then {u(x + ¥|P)}/? < {epxP}/? + (ey ryy/?. 

Note that in both cases your proof need not depend on the continuity of X and ¥; deduce that the same inequalities hold for discrete variables. 

28. Let Z be arandom variable. Choose X and ¥ appropriately in the Cauchy—Schwarz (or Hélder) inequality to show that g{p) = log E|Z?| is a convex function of p on the interval of values of p such that E|Z?| < co. Deduce Lyapunoy’s inequality: (EIZ"|}1/" > {ELZS|p\/5 wheneverr > s > 0. You have shown in particular that, if Z has finite rth moment, then Z has finite sth moment for all positives <r. 

## 29. Show that, using the obvious notation, E{E(X | ¥, Z)| ¥} = E(X | ¥). 

30. Motor cars of unit length park randomly in a street in such a way that the centre of each car, in turn, is positioned uniformly at random in the space available to it. Let m(x) be the expected number of cars which are able to park in a street of length x. Show that mix + ly) = -f1 x {my} t+m(x-y)+ I} dy. It is possible to deduce that m(x) is about as big as 3x when x is large. 

## 31. Buffon’s needle revisited: Buffon’s noodle. 

- (a) A plane is ruled by the lines y = nd (a = 0,41,...). A needle with length L (< d@) is cast randomly onto the plane. Show that the probability that the needle intersects a line is 22./ (rd). 

- (b) Now fix the needle and let C be a circle diameter ¢ centred at the midpoint of the needle. Let 4 be a line whose direction and distance from the centre of C are independent and uniformly distributed on [0, 27] and [0, jd ] respectively. This is equivalent to ‘casting the ruled plane at random’. Show that the probability of an intersection between the needle and 4 is 2h/(7d). 

- {c) Let § be a curve within C having finite length £(4). Use indicators to show that the expected number of intersections between § and A is 2E(9)/ (7rd). 

- This type of result is used in stereology, which seeks knowledge of the contents of a cell by studying its cross sections. 

32. Buffon’s needle ingested. In the excitement of calculating 7, Mr Buffon (no relation) inadvertently swallows the needle and is X-rayed. If the needle exhibits no preference for direction in the gut, what is the distribution of the length of its image on the X-ray plate? If he swallowed Buffon’s eross (see Exercise (4.5.3)} also, what would be the joint distribution of the lengths of the images of the two arms of the cross? 33. Let X1, X2,-...,¥n be independent exponential variables with parameter 4, and let (1) = X zy S++) = Xiqy be their order statistics. Show that Yyp=aXy, Ye = etl —r)(Xo— Xen **)** , learsa are also independent and have the same joint distribution as the X;. 

**==> picture [368 x 50] intentionally omitted <==**

43 

[4.14.35]-[4.14,.42] Exercises 

Continuous random variables 

. 

are independent and uniformly distributed on (0, 1}. This is equivalent to Problem (4.14.33). Why? 

35. Secretary/marriage problem. You are permitted to inspect the # prizes at a féte in a given order, at cach stage cither rejecting or accepting the prize under consideration. There is no recall, in the sense that no rejected prize may be accepted later. lt may be assumed that, given complete information, the prizes may be ranked in a strict order of preference, and that the order of presentation is independent of this ranking. Find the strategy which maximizes the probability of accepting the best prize, and describe its behaviour when # is large. 

36. Fisher’s spherical distribution. Let *— x24 724 22 where X, ¥, Z are independent normal random variables with means A, jé, v, and common variance o2, where (A, 1, v) é (0, 0, 0}. Show that the conditional density of the point (X, ¥, Z) given R = r, when expressed in spherical polar coordinates relative to an axis in the direction e = (A, pt, v), is of the form — _ 4 acos? |: = = fO.0)= FT Shae sinf, O<@<n,O0=¢= 27, where a = rle|. 37. Let ¢@ be the A'(O, 1} density function, and define the functions #,, 2 > 0, by Hy = 1, and (—-1)" H,@ = 6, the nth derivative of @. Show that; (a) Hy (+) is a polynomial of degree « having leading term x", and Hm (x) Hn (x)@ |69me (2) dx = { alo0- **if** mm=n. fn, (0) = i" 1,2 Do An God = exptex — 30°), n=0 : 

38. Lancaster’s theorem. [Let X and Y have a standard bivariate normal distribution with zero means, unit variances, and correlation coefficient ¢, and suppose U = u(X) and V = u(Y) have finite variances, Show that |o(U, V3| < lel. {iint: Use Problem (4.14.37) to expand the functions u and v. You may assume that 4 and v lie in the lincar span of the Ay.] 39, Let X(1y, X(2),+-+ , Xm be the order statistics of n independent random variables, uniform on [0, 1]. Show that: ( **a** )) E(XE(Xey) = —.,nalr _ (bp{b) cov(X,,,cov(X (4, X¢yy)X¢sy) = ——-—_—a@thentDdria—st+]) forr =s. 40. (a) Let X, ¥, Z be independent N(O, 1) variables, and set R = X24¥2 +4 Z2. Show that x24 R* has a beta distribution with parameters } and 1, and is independent of Re, (b) Let X, ¥, Z be independent and uniform on [—1, 1] and set R = /X2+ ¥24 72. Find the density of X*/R7 given that R? < 1, 41, Let @ and ® be the standard normal density and distribution functions, Show that: (a) G(x) = 1 - B(-x), 

- (b) f(x) = 2¢(4) Plax), -oo < x < 00, is the density function of some random variable (denoted by ¥F), and that | ¥| has density function 24. 

- (c) Let X% be astandard normal random variable independent of Y, anddefine 2 = (X-+Al]¥F|)/Jl+2. Write down the joint density of 4 and |¥], and deduce that 7 has density function f. 

- 42, The six coordinates (X;, ¥;), | = i < 3, of three points A, B, C in the plane are independent N (0, 1). Show that the the probability that C lies inside the circle with diameter AB is i 

44 

Problems 

Exercises [.4.14.43]-[4,14.49] 

43. The coordinates (X;, ¥;, Z;), 1 <i <3, of three points A, B, C are independent V(0, 1). Show that 1 3 the probability that C lies inside the sphere with diameter AB is 37 vB.4 44. Skewness. Let X have variance o7 and write mp = E(X*). Define the skewness of X by skw(X) = E[(X — m))*]/a>. Show that: (a) skw(X) = (3 — 3pm + 2m) /o3, (b) skw{S_) = skw(X))/./n, where Sn = 50), X; is a sum of independent identically distributed random variables, {c) skw(X) = (1 — 2p)/./apq, when X is bin(n, p) where p + ¢ = 1, (d) skw{X) = 1/+/2, when X is Poisson with parameter A, (e) skw(X) = 2/4/7, when X is gamma I'(A, £), and ¢ is integral. 45. Kurtosis. Let X have variance a7 and E(X*) = my. Define the kertosis of X by kur(X) = E[(X —2my)*1/o*. Show that: (a) kur(X) = 3, when ¥ is N (ja, a), 

(b) kur(X} = 9, when X is exponential with parameter A, (c) kur(X) = 3+47', when X is Poisson with parameter 4, (d) kur{Sh) = 3 + {kur(X)} — 3}/a, where Sy = rel X, is a sum of independent identically distributed random variables. 

46. Extreme value. Fisher-Gumbel_Tippett distribution. Let X,,1 = r = a, be independent and exponentially distributed with parameter 1. Show that X;,) = max{X, :1 <r < a} satisfies im, P(X(ny — logan < x) = exp(-e *). 

Hence show that fpr tl —exp(—e-*)}[dx][ =][»][where][y][is][Euler’s][constant.] 

47. Squeezing. Let 5 and X have density functions satisfying 6(4) < fs(x) = a(x) and fs(x) = fx(x). Let U be uniformly distributed on [0,1] and independent of X. Given the value X, we implement the following algorithm: 

> if Ufy(X)> alX), — reject X; otherwise: if Ufy(X) < 6(X), — accept X; otherwise: if Ufy(X) < fs(X), accept X; otherwise; reject X, 

Show that, conditional on ultimate acceptance, X is distributed as 8. Explain when you might use this method of sampling. 

48. Let X, ¥, and {U/, :r = 1} be independent random variables, where: 

POX =x) = (e— le _ *, PCY = y) = ————1 forx,¥= 1,2,..., te— ly! 

and the U, are uniform on [0,1]. Let M = max{Uy, Uz,..., Uy}, and show that 7 = X — M is exponentially distributed. 49. Let U/ and V be independent and uniform on [0, 1}. Set X = go! log U and ¥ = — log V where @ > 0). (a) Show that, conditionalor on the event ¥ > 3(X—a@)*,] 2 X has density. function. f(x) = Joine—1,?2 forx > 0. 

45 

[4.14.50]-{4.14.56] Exercises 

Continuous random variables 

- (b} In sampling from the density function f, it is decided to use a rejection method: for givena > 0, we sample Uf and ¥ repeatedly, and we accept X the first time that ¥ > 3(X —«)*. What is the optimal value of a? 

- (c) Describe how to use these facts in sampling from the (0, 1) distribution. 

50. Let § be a semicircle of unit radius on a diameter D. 

- (a) A point P is picked at random on 2. If X is the distance from P to $ along the perpendicular to D, show E(X) = 1/4. 

- {b) A point Q is picked at random on 5. If ¥ is the perpendicular distance from Q to D, show E(¥) = 2/r. 

51, (Set for the Fellowship examination of St John’s College, Cambridge in 1858.) ‘A large quantity of pebbles lies scattered uniformly over a circular field; compare the labour of collecting them one by one: 

- (i) at the centre O of the field, 

- (ii) ata point A on the circumfcrence.’ 

To be precise, if £o and Za are the respective labours per stone, show that E(Lg) = fa and E(£4) = 32a/ (97) for some constant a. 

(iii) Suppose you take each pebble to the nearer of two points A or B at the ends of a diameter, Show in this case that the labour per stone satisfies 

**==> picture [237 x 22] intentionally omitted <==**

**----- Start of picture text -----**<br>
E(Lap)(Lap) = da— ¢ [16— — 17 —V24 ~1 log(1 + V2) } & 1.13 x 2La.<br>={5 a V2+ 5 log + i} x ja<br>**----- End of picture text -----**<br>


div} Finally suppose you take each pebble to the nearest vertex of an equilateral triangle ABC inscribed in the circle. Why is it obvious that the labour per stone now satisfies E(Lagc) < E(Lo)? Enthusiasts are invited to calculate E(L arc). 52. The lines L, Af, and N are parallel, and P lies on Z. A line picked at random through P mects Af at Q. A line picked at random through Q meets AV’ at R. What is the density function of the angle @ that RP makes with £? [Hint: Recall Exercise (4.8.2) and Problem (4.14.4),} 

53. (et A denote the cvent that you can form a triangle with three given parts of a rod &. (a) & is broken at two points chosen independently and umiformly. Show that P(A) = i (b) & is broken in two uniformly at random, the longer part is broken in two uniformly at random. Show that P(A) = log(4/e). 

- (c) R is broken in two uniformly at random, a randomly chosen part is broken into two equal parts. Show that P(A) = 4, 

- (d) In case (c)} show that, given A, the trangle is obtuse with probability 3 — 2/2. 

54, You break a rod at random into two picces. Let & be the ratio of the lengths of the shorter to the longer piece. Find the density function fr, together with the mean and variance of R. 

$5, Let R be the distance between two points picked at random inside a square of side a. Show that E(R*) = za, and that R* /a* has density function 

**==> picture [304 x 27] intentionally omitted <==**

56. Show that a sheet of paper of area A cm? can be placed on the square lattice with pericd 1 cm in such a way that at least [A] points are covered. 

46 

Problems 

Exercises [4.14.57]-|4.14.63] 

57. Show that it is possible to position a convex rock of surface area S in sunlight in such a way that its shadow has area at least 1s . 

§8. Dirichlet distribution. Let {X; : 1 <r < k + 1} be independent ['(A, 8,) random variables (respectively). (a) Show that ¥, = X-/(X,; +---+X,-), 2 <r <& 41, are independent random variables. (b) Show that Z, = X,/(X y+ -«-+Xz41), | <r < k, have the joint Dirichlet density a(By +--++ Beti) _By-1_f)-1 By-1 Aa-l PB) TB)a 2z 128% ‘ (1 — zy —Z2 —+ ++ — 2) k+L . 59, Hotelling’s theorem. [ct X- = (X1,, X2y,..., Xmr), 1 < r <n, be independent multivariate normal random vectors having zero means and the same covariance matrix V = (v;;). Show that the two random variables Sig n 12 n n-1 = 35 Xie Xjr - a Ge ee r= r=1 r=] r=1 are identically distributed. 60. Choose P, Q, and R independently at random in the square S{a@) of side a. Show that E|PQR| = 11a7/144, Deduce that four points picked at random in a parallelogram form a convex quadrilateral with probability (2)?. 

61. Choose P, Q, and R uniformly at random within the convex region C illustrated beneath. By considering the event that four randomly chosen points form a tnangle, or otherwisc, show that the mean area of the shaded region is three times the mean area of the triangle POR. 

62. Multivariate normal sampling. Let V be a positive-definite symmetric m x # matrix, and L a lower-triangular matrix such that V = L’L; this is called the Cholesky decomposition of V. let X= (X,,X2,..., X,) be a vector of independent random variables distributed as N(0, 1). Show that the vector Z = ft + XL has the multivariate normal distribution with mean vector #t and covariance matrix V. 63. Verifying matrix multiplications. We need to decide whether or not AB = C where A, B, C are given # x n matrices, and we adopt the following random algorithm. Let x be a random {0, 1}”-valued vector, each of the 2” possibilities being equally likely. If (AB — C)x = 0, we decide that AB = C, and otherwise we decide that AB + C. Show that AEE P(the decision is correct) { =!> 1:ifAB=C,ifABAC. Describe a similar procedure which results in an error probability which may be made as small as desired, 

47 

## Generating functions and their applications 

## 5.1 Exercises. Generating functions 

1. Find the generating functions of the following mass functions, and state where they converge. Hence calculate their means and variances. (a) fim) = ("4") pt — py, form > 0. (b) fGm) = (n(m + 1))7!, form = 1. (©) fon) = U1 — p)pi/C + p), form =...,-1,0,1,.... The constant p satisfies O-< p <1. 

2. Let X¥ (> 0) have probability generating function G and write t(#) = P(X > a) for the ‘tail’ probabilities of X¥. Show that the generating function of the sequence {[t(#) : a > O}is Tis} = (1 — G(s))/) — s), Show that E(X) = 7(1) and var(X) = 27°(D) 4+ TCL) — TU). 3. Let Gy y(s,¢} be the joint probability generating function of X and ¥. Show that Gy(s} = Gy yits, 1) and Gy(t) = Gy y(1, 4). Show that a2 E(X¥)(X¥) = —Ds ap OXY f) sat=l . 

4. Find the joint generating functions of the following joint mass functions, and state for what values of the yariables the series converge. (a) fU,6) = —«@)(8 — wal B*-s-! for0 < kk < jf, where0 <a < la < B. (b) £4) = Ce — De PH D4 71, for j,k = 0. () £G.0 = Opit#a — pS /[klog(1/( — p)}), for0 <j <k, & > 1,whereO <p <b Deduce the marginal probability generating functions and the covariances. §. Acoin is tossed # times, and heads turns up with probability p on cach toss. Assuming the usual independence, show that the joint probability generating function of the numbers 4 and 7 of heads and tails is Gy r(x, y) = (px + (1 — p)y}". Generalize this conclusion to find the joint probability generating function of the multinomial distribution of Exercise (3.5.1). 

6. Let X have the binomial distribution bin(@#, U/), where U is umform on (0, 1}. Show that X is uniformly distributed on {0,1,2,...,”}. 

7. Show that 

G(4,¥,2,w) = gOxyew taytypztiwige + yu+xz4+ 1) 

48 

Some applications 

Exercises [5.1,8]-[5.2,5] 

is the joint generating function of four variables that are pairwise and triplewise independent, but are nevertheless not independent. 

8 Let p; > Oanda, € Rfor | <r <a. Which of the following is a moment gencrating function, and for what random variable? fh (a) MiQ)=14+ 0 prt", (be) MQ) = SS pre™ r=l r=1 9, Let G, and G2 be probability generating functions, and suppose that 0 < a@ < 1. Show that G Gz, and aG, + (1 — @)Gy are probability generating functions. Is Glos)/G(a@) necessarily a probability gencrating function? 

## 5.2 Exercises. Some applications 

**==> picture [369 x 107] intentionally omitted <==**

**----- Start of picture text -----**<br>
1. Let X be the number of events in the sequence A), A2,..., An which occur. Let 5, = E(*).<br>the mean value of the random binomial coefficient (*) and show that<br>WX >i) = j=iDewA _jf7-) ( Z ')s forl <i<n,<br>where Sm = 3)do (47) pore» for] < m <A.<br>**----- End of picture text -----**<br>


2. Each person in a group of 2 people chooses another at random. Find the probability: (a) that exactly & people are chosen by nobody, (b) that at least & people are chosen by nobody. 

3. Compounding. (a) Let X have the Poisson distribution with parameter ¥, where Y has the Poisson distribution with parameter yt. Show that Gyyy(x) = explu(xe*—! — 1)}. 

fb) Let X,, X2,... be independent identically distributed tandom variables with the fogarithmic mass function py SPY1 — ‘ ga, klog(/p) 

where 0 < p < 1. If N is independent of the X; and has the Poisson distribution with parameter jt, show that ¥Y = 3c“, X; has a negative binomial distribution. 

- 4, ict X have the binomial distribution with parameters n and p, and show that 

x( 1+X/1 \ 0iter@+ Dp Find the limit of this expression as a —* oo and p — 0, the limit being taken in such a way that np > A where0 < 4 < 00. Cormment. 

5. A coin is tossed tepeatedly, and heads turns up with probability p on each toss. Let hk, be the probability of an even number of heads in the first m tosses, with the convention that 0 is an even number. Find a difference equation for the A, and deduce that they have generating function Lf +2ps—sy!+a—s)-}}. 

49 

[5.2.6]-{5.3.6] Exercises 

Generating functions and their applications 

6. An unfair coin is flipped repeatedly, where F(H) = p = 1 — g. Let X be the number of flips until HTH first appears, and ¥ the number of flips until cither HTH or THT appears. Show that E(s*) = (p*gs3)/(l — s + pgs? — pq?s) and find E(s”). 7. Matching again. The pile of (by now dog-eared) letters is dropped again and enveloped at random, yielding X» matches. Show that P(X, = f) = (7 + DP(X,4) = j +1). Deduce that the derivatives of the G,(s) = E(s*") satisfy Ghat = G,, and hence derive the conclusion of Example (3.4.3), namely: P(X, Lfl l (-1)"* (Xn =r) = —(— —-—4---+ +}. =r) a(5 31 + Gaon! 8. Let X have a Poisson distribution with parameter A, where A is exponential with parameter j.. Show that 4 has a geometric distribution. 9. Coupons, Recall from Exercise (3.3.2) that each packet of an overpriced commodity contains a worthless plastic object. There are four types of object, and each packet is equally likely to contain any of the four. let 7 be the number of packets you open until you first have the complete set. Find E(s?) and E(T = k). 

§.3 Exercises. Random walk 1. For a simple random walk $ with 8g = OQ and p = 1— 4g < 7 show that the maximum M = max(S, : 7 = O} satisfies POM > r) = (p/q)" forr > 0. 2. Use generating functions to show that, for a symmetric random walk, (a) 2kfo(2k) = P(S2,_-2 = 0) fork > 1, and (b) P(S)52--- So, 4 0) = PCS, = 0) fora > 1. 3. Aparticle performs arandom walk onthe comers of the square ABCD, At cach step, the probability of moving from comer ¢ to corner d equals ppg. where 

PAB = PBA = PCD = PDC = &, PAD = PDA = PBC = cB = B, 

anda, B > 0,@+ 8 = 1. Let Ga(s) be the generating function of the sequence (paa(m) sa > 0), where pas (it) is the probability that the particle is at A after a steps, having started at A. Show that Ga(s}als} = —aterl ¢——] +4+—— — l a}> >. Hence find the probability generating function of the time of the first return to A. 

4. A particle performs a symmetric random walk in two dimensions starting at the origin: each step is of unit length and has cqual probability ; of being northwards, southwards, eastwards, or westwards, The particle first reaches the line x + y == a at the point (X, ¥) and at the time 7. Find the probability gencrating functions of T and X — Y, and state where they converge. §. Derive the are sine law for sojourn times, Theorem (3.10.21), using gencrating functions. That is to say, let 22, be the length of time spent (up to time 27) by a simple symmetric random walk to the right of its starting point. Show that 

P(La, = 2k) = P{So, = OVE(S2,-24 = 0) for O<k<n. 

6. Let {8 : 2 = 0} be a simple symmetric random walk with Sg = 0, and let 7 = min(n > 0: Sp, = O}. Show that E(rain{?, 2m}) = 2E|S2_| = 4mP(S2_, = 0) for m > 0. 30 

Branching processes 

Exercises [5.3.7]-[5.4.6] 

7 Let Sy, = }_, Xy be a left-continuous random walk on the integers with a retaining barrier at zero. More specifically, we assume that the X, are identically distributed integer- valued random variables with X; = —1, PX) = 0) 4 0, and 

**==> picture [145 x 23] intentionally omitted <==**

Show that the distribution of Sg may be chosen in such a way that E(z5") = Efz50) for all n, if and only if S(X))} =< 0, and in this case 

Say. (= DEX EG*) Ei(z"") = res 7a 1-EQ@*)) 

8. Consider a simple random walk starting at 0 in which each step is to the right with probability p (= 1-—4q). Let 7 be the number of steps until the walk first reaches 6 where 6 > O. Show that 2%, | Th < 00) = b/|p— q|. 

## 5.4 Exercises, Branching processes 

1. Let Z,, be the size of the mth generation in an ordinary branching process with 7g = 1, E(7%,)} = p, and var(Z,} > 0. Show that E(Z,2,,) = pw —™E(Z2) for mi < nm. Hence find the correlation coctficient o(4m. Z,) in terms of ju. 

2, Consider a branching process with generation sizes Zp satisfying Zq = 1 and F(7, = 0) = 0. Pick two individuals at random (with replacement) from the ath generation and let Z be the index of the generation which contains their most recent common ancestor. Show that P(L = r) = E(Z7!) = F(Z,,1) for 0 <r <n. What can be said if P(Z) = 0) > 0? 3. Consider a branching process whose family sizes have the geometric mass function f(t) = ¢p*. k= 0, where p + g = 1, and let 7, be the size of the nth generation. Let 7 = min{n : Z, = 0} be the extinction time, and suppose that 7p = |. Find P(? = #). For what values of p is it the case that E(T) < 90? 4. Let Z, be the size of the wth generation of a branching process, and assume Z 9 = 1. Find an expression for the generating function Gy of Z,, in the cases when 2, has generating function given by: (a) Gis)=1—a(1—s)?, 0< 0,6 <1. ib) GG@)= f -1 {PC f(s))}, where P is a probability generating function, and f is a suitable function satisfying f(1} = 1. (c} Suppose in the latter case that f(x) = x™ and P(s) = s{y—(y — 1)s}7! where y > 1. Calculate the answer explicitly. 

5. Branching with immigration. Each gencration of a branching process (with a single progenitor) is augmented by a random number of immigrants who are indistinguishable from the other members of the population. Suppose that the numbers of immigrants in different generations are independent of each other and of the past history of the branching process, each such number having probability generating function H{s). Show that the probability generating function Gy of the size of the mth generation satisfics Gp4/(s) = Gy(G(s))A (s), where G is the probability generating function of a typical family of offspring. 6. Let 7, be the size of the ath generation in a branching process with E(s7\) = (2 — s)7! and Zy = 1. Let V, be the total number of generations of size r. Show that E(V)) = Zr, and B(2Vq — V3) = 7? — gg x? 

51 

[5.5.1]-[5.6.5] Exercises 

Generating functions and thetr applications 

## 5.5 Exercises. Age-dependent branching processes 

1. Let Z» be the size of the ath generation in an age-dependent branching process Z(z), the lifetime distribution of whichis exponential with parameter 4. [f 7(0) = 1, show thatthe probability generating function G;{s) of Z{r) satisfies 

**==> picture [130 x 22] intentionally omitted <==**

Show in the case of ‘exponential binary fission’, when G(s) = s?, that 

G (= SS ase 5 —s(l — e744) and hence derive the probability mass function of the population size Z(t} at time z. 2. Solve the differential equation of Exercise (1) when A = 1 and G(s} = 5(1 + 7), to obtain 

**==> picture [89 x 22] intentionally omitted <==**

Hence find P( Z(t) = k}, and deduce that 

**==> picture [179 x 13] intentionally omitted <==**

## 5.6 Exercises. Expectation revisited 

1. Jensen’s inequality. A function « : R — KE is called convex if for all real a there exists A, depending ona, such that e(x) > w{a)+A(x-—a) for all.x. (Draw a diagram toillustrate this definition.} Show that, if # is convex and X is a random variable with finite mean, then E(u(X)) > «(ECX)). 2. Let X,,X2,... be random variables satisfying E(37/2, |Xi|) < 00. Show that 

**==> picture [95 x 29] intentionally omitted <==**

3. Let {X,]} be a sequence of random variables satisfying X» <= ¥ as. for some ¥ with E|F¥| < ce. Show that E (iim supNO Xn) > limnooo sup ECX,). 4. Suppose that F| X"| < co wherer > 0. Deduce thatx" P{|X] = x) + Oasx > oo. Conversely, suppose that x/P(|X| = 2) > Oas x > oo where r > 0, and show that E|X*| < oo forQ<s <r, 5. Show that E|X| < oo if and only if the following holds: for all ¢ > 0, there exists 6 > 0, such that E(LX|/4) < € forall A such that P(A) < é. 

52 

Characteristic functions 

Exercises [5,7.1]-[5.7.9] 

## 5.7 Exercises. Characteristic functions 

1. Find two dependent random variables X and Y such that @y+y(t) = bx (ty (¢) for allt. 2. If is a characteristic function, show that Re{1 — @(t)} > iRe{1 — $(2t)}, and deduce that 1 — |@(21}| < 8{l — |P@)I}. 3. The cumulant generating function K y(@) of the random variable X is defined by Ky(@) = log 3(e°*), the logarithm of the moment generating function of X. If the latter is finite in a neighbourhood of the origin, then K y has a convergent Taylor expansion: ca _ _ Kx@)= > —ikn(X)8 n n=1 

and k,{X) is called the nth cumulant (or semi-invariant) of X. 

- (a) Express k] (X), &2(X), and k3(X) in terms of the moments of X. 

- (b) If X and ¥ are independent random variables, show that k,{X + ¥) = k,(X) +k, (FP). 

4. Let X be N(0, 1), and show that the cumulants of X are k2{X) = 1, K(X) = O form £ 2. §. Therandom variable X is said to have a dattice distribution if there exist a and & such that X takes values in the set L(a,b) = {a+ bm: m=0,+1,...}. The span of such a variable X is the maximal value of } for which there exists a such that X takes values in L (a, b). (a) Suppose that X has a lattice distribution with span 6. Show that |¢,(27/)}| = 1, and that lox (t}| < | forO <t < 2n/b. 

- (b) Suppose that |¢x(@)| = 1 for some 6 4 0. Show that X has a lattice distribution with span 2ak/@ for some integer k. 

6. Let X be arandom vanable with density function £. Show that |¢y(t)| ~ Oast— oo. 7.ShowLetX1,that theX2,...,characteristic Xn be independentfunction of ¥variables,is X; being N(4;, 1), andletY¥ = X24+X3+4---4X2. 1 ito or)re = OO1 — dine— CXOPT——= it where @ = ye + ue tees a. The random variables Y is said to have the non-central chi-squared distribution with n degrees of freedom and non-centrality parameter 9, written x7(n; 4). 8. Let X be N(ye, 1) and let Y be x2(n), and suppose that X and Y are independent. The random variable T = X/./¥/n is said to have the non-central t-distribution with n degrees of freedom and non-centrality parameter yz. If UY and V are independent, U being x2 (m: 8) and V being x(n), then F = (U/m)/(V/n) is said to have the non-central F-distribution with m and n degrees of freedom and non-cenirality parameter 0, written F(m7, n; 8). (a) Show that T? is F(1,m5 22). (b) Show that 

> E(F) = aim + é0) ifn > 2. m(n — 2) 

9, Let X be a random vanable with density function f and characteristic function @. Show, subject to an appropriate condition on f, that f.—10 f (x)° 2 dx = =|201 —90Le <) |p (t)|~ 2 dt. 53 

(5.7.10-(5.8.11] Exercises 

Generating functions and their applications 

10. If X and ¥ are continuous random vanables, show that 

/oolars) ox Fyne"?: dy = /—7eferal oy(x —1) fx (x) dx. 11, Tilted distributions, (a) Let X have distribution function F and let + be such that M(t) = E(e**) < oo, Show that F(x) = M(t)! f*_. e®¥d F(y) is a distribution function, called a ‘tilted distribution’ of , and find its moment generating function. (6) Suppose X and ¥ are independent and Ee™*), Efe?) < oo. Find the moment generating function of the tilted distribution of X + ¥ in terms of those of X and F. 

## 5.8 Exercises. Examples of characteristic functions 

1. If ¢@ is a characteristic function, show that 6, 62, |¢|", Re(@) arc characteristic functions. Show that |@| is not necessarily a characteristic function. 

2, Show that 

## P(X > x) < inf {feMy}, *>0 where My is the moment generating function of X. 

3. Let X have the P(A, #1) distribution and let ¥ be independent of X with the beta distribution with parameters 4 and mm — nm, where m and m are non-negative integers satisfying a < m. Show that Z = X¥ has the (A, ») distribution. 

4 Find the characteristic function of ¥2 when X has the N(z, 07) distribution. & Let X|, X9,... be independent (0, 1} variables. Use characteristic functions to find the distribution of: (a) Xi. (by 77 x2, (co) X,f/X2, (0) M1 Xo, (0) Xy Xo + X9X4. 

6. Let X1, X9,..., X, be such that, for all a],a9,...,@, € RB, the linear combination a,X, + agXo+-++++a@,Xy has anonnal distribution, Show that the joint characteristic function of the Xj, is hasexp(ita multivanatege’— xtVe’), fornormal an appropriate vectordensity function so pt andlong matrix V.as V is invertible.Deduce that the vector (X1, X2,..., Xn) 7. Let X and ¥ be independent NV (0, 1) variables, and let U and V be independent of X and ¥Y. Show that Z= (UX 4+ V¥)/\/ U2 + V2 has the A(0, 1) distribution. Formulate an extension of this result to cover the case when X and Y have a bivariate normal distribution with zero means, unit variances, and correlation g. 

8. Let X be exponentially distributed with parameter 4. Show by clementary integration that Efe!*) = af(a — it). 

9, Find the characteristic functions of the following density functions: (a) f@= helt forx € R, (b) f(x) = glale“F! forx eR. 10. Is it possible for X, ¥, and Z to have the same distribution and satisfy X = U(¥ + 2), where U is uniform on [0,1], and ¥, Z are independent of £/ and of one another? (This question arises in modelling energy redistribution among physical particles.) 11, Find the joint characteristic function of two random variables having a bivariate normal distribution with zero means. (No integration is needed.) 

54 

Inversion and continuity theorems 

Exercises [5.9.1]-[5.9.8] 

## 5.9 Exercises. Inversion and continuity theorems 

1. Let X, be a discrete random variable taking values in {1,2,...,}, each possible value having probability n—!. Show that, as > co, Pin!X, < y)—> y,forO< y <1. 

2. Let X, have distribution function 

. 

En(x)=x — sin(2n7xOMT)2nx geet. 

- (a) Show that #, is indeed a distribution function, and that X, has a density function. 

(b) Show that, as n — oo, F,, converges to the uniform distribution function, but that the density function of F;, does not converge to the uniform density function. 3. Acoin is tossed repeatedly, with heads turning up with probability p on each toss. Let N be the minimum number of tosses required to obtain & heads. Show that, as p | 0, the distribution function of 2Np converges to that of a gamma distribution. 

4. If X is an integer-valued random variable with characteristic function @, show that WX =k) = =2n1 |fonf* e#*_; b(t) dt. What is the corresponding result for a random variable whose distribution is arithmetic with span 4 (that is, there is probability one that X is a multiple of A, and A is the largest positive number with this property)? 

5. Use the inversion theorem to show that |00%[ee] sin{ar)[=] t sin(bt[ dt][=][x][ min{a,] . b}. 6. Stirling’s formula. Let f(x) be a differentiable function on R with a a global maximum at a > Q, and such that So” exp{fn(x)}dx < oo. Laplace’s method of steepest descent (related to Watson's lemma and saddlepoint methods) asseris under mild conditions that oo fora) \ 2 on [ exp{ fn(x)} dx ~ | exp{ fn(a) + 5(x — a) fy (@)}dx asn > ow. By setting fy, (x) = nlogx — x, prove Stirling’s formula: a! ~ a"e""V/278K. 7. Let X = (X1, Xo,...,X,) have the multivariate normal distribution with zero means, and covariance matrix V = (v;;} satisfying |V| > Oand vj; > 0 for all:, 7. Show that O° f af ==Ox; OX; tif 44yj, au;4 } aoe192 oe 2 ax? 

and deduce that P(maxz<py, Xz < uw) > [Jy P(X, <u). 

8. Let X,, X> have a bivariate nommal distribution with zero means, unit variances, and correlation p. Use the inversion theorem to show that . é P(X, > 0, X 0) dp | > 0, Xz > 0) = Qn Vlwo:— p2 

Hence find P(X, > 0, Xz > 0). 

55 

(5.10.1]-[5.10.9] Exercises 

Generating functions and their applications 

## 5.10 Exercises. Two limit theorems 

**==> picture [271 x 93] intentionally omitted <==**

**----- Start of picture text -----**<br>
1. Prove that, forx > 0, asn > o,<br>(a) 2 nk ~2 foxf* — [=e] V2n1 712 da,<br>lk 5nlsge/e<br>;by py —~nklk i—xx 201 —e _1,22” du.<br>[k-alsx./n<br>**----- End of picture text -----**<br>


2. It is well known that infants born to mothers who smoke tend to be small and prone to a range of ailments. It is conjectured that also they lock abnormal. Nurses were shown selections of photographs of babies, one half of whom had smokers as mothers; the nurses were asked to judge from a baby’s appearance whether or not the mother smoked, In 1500 trials the correct answer was given 910 times, Is the conjecture plausible? If so, why? 

3, Let X have the ['{1, s) distribution; given that ¥ = x, let ¥ have the Poisson distribution with parameter x. Find the characteristic function of Y, and show that Y-E(¥Y) bp —————af var(¥) > NO,O1)| ass — 90. Explain the connection with the central limit theorem. 

; 

4, Let X),X2,... be independent random variables taking values in the positive integers, whose common distribution is non-arithmetic, in that gcd{” : P(X, = a) > O} = 1. Prove that, for all integers x, there exist non-negative integers r = r(x}, s = s(x}, such that P(X, +e 4+ Xp — Xpay —-++ — Xpgs = x) > 0. 5. Prove the local central limit theorem for sums of random variables taking integer values. You may assume for simplicity that the summands have span 1, in that gcd{|x| DPX =x) > 0} ile 6. Let X),X2,... be imdependent random variables having common density function fix) = L/{2|x| (log |x|}*} for |x| < e—!. Show that the X; have zero mean and finite variance, and that the density function f, of Xj + Xo +---4+ Xy satisfies fa(x) — co asx — 0, Deduce that the X; do not satisfy the local limit theorem. 7. First-passage density. Let X have the density function ffx) = -¥27x-3 exp(—{2x}~!), x > 0. Show that @(is) = E(e7**) = evs Ss > Q, and deduce that ¥ has characteristic function P= expl-(l—-f)vt} ifr = 0, expt-(l + 9j/lel}. ife. <0. {Hint: Use the result of Problem (5.12.18).] & Let {X,; : ¢ > 1} be independent with the distribution of the preceding Exercise (7). Let Un, =a7l ST"_, X,, and Ty = no! Uy. Show that: fa} EXU, < c} > O for any¢ < 20, (b) 7, hag the same distribution as X 1. 

9. A sequence of biased coins is flipped; the chance that the rth coin shows a head is ©,, where ©, is a random vanable taking values in (0, 1}. Let X, be the number of heads after ” flips. Does Xp obey the central limit theorem when: (a) the @, are independent and identically distributed? (b) @, = © for all r, where © is a random variable taking values in (0, 1)? 

56 

Problems 

Exercises [5.11.1]45.12.4] 

## 5.11 Exercises. Large deviations 

1. A fair coin is tossed # times, showing heads H,, times and tails 7, times. Let §, = Hy — Ta. Show that = P(S, > any’? — — ! fO<a<1, Yd +ajlt4d —al-4 

What happens ifa > 1? 

2, Show that 

4 ‘d +a)'t4(1 _ aj!—a 

asin — oo, where 0 < a < 1 and 

wt Ke 3 |k- } al> tan 

**==> picture [236 x 60] intentionally omitted <==**

**----- Start of picture text -----**<br>
Find the asymptotic behaviour of ai ” where<br>at<br>ins py ia’ wherea > 0.<br>k>ntita}<br>**----- End of picture text -----**<br>


3. Show that the moment generating function of X is finite in a neighbourhood of the origin if and only if X has exponentially decaying tails, in the sense that there exist positive constants A and jz such that P(|X| > a) < pe™* fora > 0. [Seen in the light of this observation, the condition of the large deviation theorem (5.11.4) is very natural]. 

4. Let X1,X9,... be independent random variables having the Cauchy distribution, and let 5, = X,4+Xg4+-.-4 X,. Pind P(S, > an). 

## 5.12 Problems 

1. Adie is thrown ten times. What is the probability that the sum of the scores is 277 

2. Acoin is tossed repeatedly, heads appearing with probability p on cach toss. (a) Let X be the number of tosses until the first occasion by which three heads have appeared successively. Write down a difference equation for f(k) = P(X = k) and solve it. Now write down an equation for E(X) using conditional expectation. (Try the same thing for the first occurrence of HTH}. 

(b) Let 4 be the number of heads in # tosses of the coin. Write down Ga;(s}. Hence find the probability that: @) NV is divisible by 2, (ii) MV is divisible by 3. 

3. Acoin is tossed repeatedly, heads occurring on each toss with probability p. Find the probability generating function of the number T of tosses before a run of n heads has appeared for the first time. 

4. Find the generating function of the negative binomial mass function 

**==> picture [204 x 28] intentionally omitted <==**

57 

[5.12.5]-[5.12.13] Exercises 

Generating functions and their applications 

where 0 < p < 1 andr is a positive integer. Deduce the mean and variance. 5. For the simple random walk, show that the probability po(2n) that the particle returns to the ongin al the (2)th step satisties po(2n) ~ (4pq)" /,/1n, and use this to prove that the walk is persistent if and only if p = 4. You will need Stirling's formula: n! ~ a"a]Ze "4/27. 6. A symmetric random walk in two dimensions is defined to be a sequence of points {(Xn, Fn) : n> O} which evolves in the following way: if (Xy, ¥n) = (, y) then (X44), ¥,41) is one of the four points (x = 1, y), @, y = 1), each being picked with equal probability 1. If (Xa, ¥o) = (0, 0}: (a) show that E(X2 + ¥2) =n, (b) find the probability pg (2) that the particle is at the origin after the (2n)th step, and deduce that the probability of ever returning to the origin is |. 7. Consider the one-dimensional random walk {5,} given by 

$=nel { **S** ay +2— 1 **with probability** p,g = 1 — p, where 0 < p < 1. What is the probability of ever reaching the origin starting from Sg = @ where a> 0? 

8. Let X and ¥ be independent variables taking values in the positive integers such that 

**==> picture [114 x 28] intentionally omitted <==**

**----- Start of picture text -----**<br>
PX ny)<br> =k|X+¥=ny= (*)<br>**----- End of picture text -----**<br>


**==> picture [65 x 28] intentionally omitted <==**

**----- Start of picture text -----**<br>
ny) ok n—k<br>(1 — p)<br>**----- End of picture text -----**<br>


for some p and all OQ < & < a”. Show that X and ¥ have Poisson distributions. 9. Inabranching process whose family sizes have mean yz and variance ?, find the variance of Zp, the size of the rth generation, given that Zy = 1. 10. Waldegrave’s problem. A group {A,, Aj,..., Ar} ofr (> 2) people play the following game. A, and Ay wager on the toss of a fair coin. The loser puts £1 in the pocl, the winner goes on to play A3. In the next wager, the loser puts £1 in the pool, the winner goes on to play Aq, and so on. The winner of the (r — 1)ih wager goes on to play A), and the cycle recommences. The first person to beat all the others in sequence takes the pool. (a) Find the probability generating function of the duration of the game. (b) Find an expression for the probability that Ay wins. {c) Find an expression for the expected size of the pacl at the end of the game, piven that Ag wins. {d} Find an expression for the probability that the pool is intact after the ath spin of the coin. This problem was discussed by Montmort, Bernoulli, de Moivre, Laplace, and others. 

11, Show that the generating function 4, of the toral number of individuals in the first # generations of a branching process satisics Ay{s) = sGCA,_)(s)). 

12. Show that the number Z, of individuals in the ath generation of a branching process satisfies P(Zp > N | Zm =0) < Gm (0) forn < m. 

13, (a) A hen lays N egas where W is Poisson with parameter 4. Fhe weight of the ath egg is Wr, where W), W2,... are independent identically distributed variables with commen probability generating function G(s). Show that the generating function Gy of the total weight W = me Wi is given by Gwis) = exp{-A+AG(s)}. W is said to have a compound Poisson distribution. Show further that, for any positive integral value of 2, Gy (s)!/" is the probability generating function of some random variable, W (or its distribution) is said to be infinitely divisible in this regard. 

58 

Exercises [5,.12.14]-[5.12.19] 

## Problems 

(b) Show that if A(s) is the probability generating function of some infinitely divisible distribution on the non-negative integers then H(s) = exp{[—A + AG(s)} for some A (> 0) and some probability generating function G(s). 14, The distribution ofarandom variable X is called infinitely divistble if, for all positive integers n, there exists a sequence yi : yy” bees yf) of independent identically distributed random variables such that X and Ae + yi 2 yi) have the same distribution. (a) Show that the normal, Poisson, and gamma distributions are infinitely divisible. (b) Show that the characteristic function # of an infinitely divisible distribution has no real zeros, in that @(r} 5¢ O for all real ¢. 15. Let ¥1, X2,... be independent variables cach taking the values 0 or | with probabilities 1— p and p, where 0 < p < 1. Let NV be a random variable taking values in the positive integers, independent of the X;, and write S$ = X, + X2+---+Xy. Write down the conditional generating function of V given that 5 = N, in terms of the probability generating function G of N. Show that V has a Poisson distribution if and only if S(¢¥)? = E(x | S = N) forall p and x. 16. If X and ¥ have joint probability generating function Gy y(s,t) =E@*r?)= {1— — "where(1 + pat" py + po <1, {1 — (pis + pathy” find the marginal mass functions of X and Y, and the mass function of X + Y. Find also the conditional probability generating function G y)y(s | y) = Ets* | ¥ = y) ofX given that ¥ = y. The pair ¥, ¥ is said to have the bivariate negative binomial dixtribution. 

17. If X and ¥ have joint probability generating function 

## Gx (5.0) = expfa(s— 1) + BE —1) + ¥Gr- 1} 

find the marginal distributions of X, ¥, and the distribution of X + ¥, showing that X and Y have the Poisson distribution, but that ¥ + ¥ does not unless y = 0. 

18. Define os ila, b) = [0 exp(—a“u? — bu *}du for a, & > 0. Show that (a) Ma, b)=a !1(1, ab), (b) a7 /ab = —2/(1, ad), (c) Ha, b) = we *8°/(2a). (d) If X has density function (d/./x)e c/X—8% forx > O, then 

**==> picture [199 x 21] intentionally omitted <==**

- 1 

- (e) Uf X has density function Qnx3) 2¢ l/l) fory = 0, then X has moment generating function given by E(e—**) = exp{—/2t}, ¢ > 0. [Note that 2(¥") = oo fora > LI 

- 19. Let X, ¥, Z be independent N(O, 1) variables. Use characteristic functions and moment gcnerating functions (Laplace transforms) to find the distributions of fa) UV = X/Y¥, (b) V=X7*, (c) W = XYZ{V/ X27¥2 + ¥2 72 + 72 x2. 

59 

[5.12.20]-[5.12.30] Exercises 

Generating functions and their applications 

20. Let ¥ have density function f and characteristic function @, and suppose that frre [p(t}|dt < co. Deduce that f@)= 21 |f°;oo e *otr)ydt. 21. Conditioned branching process. Consider a branching process whose family sizes have the geometric mass function f(k) = gp*, k > 0, where w = p/g > 1. Let Z,q be the size of the ath generation, and assume Zg = 1. Show that the conditional distribution of #, /;2", given that 4, > 0, converges as 7 — oo to the exponential distribution with parameter | — wl, 22. A random variable X is called symmetric if X and —X are identically distributed, Show that X ig symmetric if and only if the imaginary part of its characteristic function is identically zero. 23. Let X and ¥ be independent identically distributed variables with means 0 and variances 1. Let @() be their common characteristic function, and suppose that ¥ + Y and X — ¥ are independent. Show that @(32) = érrd(—-H, and deduce that X and ¥ are N(O, 1) variables. More generally, suppose that X and ¥ are independent and identically distributed with means 0 and variances 1, and furthermore that E(X — ¥ | X¥ + ¥) =OQand var(X — Y¥ | X¥+ ¥} = 2. Deduce that ds)? = o’(s)* — dts)" (s), and hence that X and ¥ are independent N(O, 1) variables. 24, Show that the average Z = a7! 37.) X% of independent Cauchy variables has the Cauchy distribution too, Why does this not violate the law of large numbers? 

25. Let X and ¥ be independent random variables each having the Cauchy density function f(x) = {el +x?)}7!, andlet Z = 4(X + ¥). 

(a) Show by using characteristic functions that Z has the Cauchy distribution also. (b) Show by the convolution formula that 2 has the Cauchy density function. You may find it helpful to check first that FR)FOfy) = SYftme AyEy—*) gO)be {xf@)fed ++ & Hfxf 0—x -x)} where g(y) = 2/{ry(4 + y*)}. 26, Let X1, X2,..., X~ be independent variables with characteristic functions ¢), 9, ...,@,. Describe random variables which have the following characteristic functions: (a) $1 (8)b2(2) «bal, (0) Ip I’, (c) 30] pj oj @) where p; > Oand S35 p; = 1, (dd) 2-407), (e) fy’ dilute “du. 27. Find the characteristic functions corresponding to the following density functions on (—9<, 90): (a) 1/ cosh(xx), (b) (1 — cos.x)/(rx2), (clexp(-x—e *), (a) je PI. Show that the mean of the ‘extreme-value distribution’ in part (c) is Euler’s constant y. 

28. Which of the following are characteristic functions: (a) 6) = 1 — |e] if |t| = 1, (2) = 0 otherwise, Dey=AtA\ HEP) = exp), (d) (1) = cost, (e) @(t) = 2(l — cose) /t?. 29. Show that the characteristic function @ ofarandom yariable X satisfies |] — @(r)| < E|tX|. 30. Suppose ¥ and ¥ have joint characteristic function @(s, 1). Show that, subject to the appropriate conditions of differentiabiliry, 

gmtngcymyny = Oegata | Bs Or |.19 

60 

Problems 

Exercises £5.12.31]-[5.12.39] 

for any positive integers mi and a. 31, [f X has distribution function F and characteristic function @, show that fort > 0 

fa) ? 3 ff-rclhicly x?dF < !Sf1— Reg]. (b) 1 7 fF PUIAlZz 7] S ; 6 [1 —Repiv}}dv. 32. Let X,, X2,... be independent variables which are uniformly distributed on (0,1). Let My = max{X),Xo,....X»} and show that a(1 — M,) a X where X is exponentially distributed with parameter 1. You need not use characteristic functions. 33. If X is either (a) Poisson with parameter 4, or (b) (1, 4), show that the distribution of ¥, = (X — £.X)/./varX approaches the (0, 1) distribution as 4 3 o9. (c) Show that 

**==> picture [201 x 23] intentionally omitted <==**

34, Coupon collecting. Recall that you regularly buy quantities of some ineffably dull commodity. To attract your attention, the manufacturers add to cach packet a small object which is also dull, and in addition useless, but there are # different types. Assume that each packet is cqually likely to contain any one of the different types, as usual. Let 7, be the number of packets bought before you acquire a complete set of 1 objects. Show that n ler, —nlogan) B. T, where T is a random variable with distribution function F(T < x) = exp(—e™*), —90 < x < 90. 

35. Find a sequence (@,,} of characteristic functions with the property that the limit given by @(f} = limp 300 @n(t) exists for all t, but such that @ is not itself a characteristic function. 

36. Use generating functions to show that it is not possible to load two dice in such a way that the sum of the values which they show is equally likely to take any value between 2 and 12. Compare with your method for Problem (2.7.12). 

37. A biased coin is tossed NV times, where N is a random variable which is Poisson distributed with parameter A. Prove that the total number of heads shown is independent of the total number of tails. Show conversely that if the numbers of heads and tails are independent, then 4’ has the Poisson distribution. 

38. A binary tree is a tree (as in the section on branching processes) in which each node has exactly two descendants. Suppose that each node of the tree is coloured black with probability p, and white otherwise, independently of all other nodes. For any path 7 containing # nodes beginning at the root of the tree, let 8(r) be the number of black nodes in 7, and let X, (k) be the number of such paths + for which Bir) > &. Show that there exists 6, such that 

**==> picture [250 x 77] intentionally omitted <==**

39. Use the continuity theorem (5.9.3) to show that, as 2 > co, (a) if Xp is bin(#, 4/4) then the distribution of X» converges to a Poisson distribution, 

61 

[5.12.40]-[5.12.46] Exercises 

Generating functions and their applications 

- (b) if ¥, is geometric with parameter p = A/x” then the distribution of Y, /7 converges to an exponential distribution. 

- 40. Let X1, X9,... be independent random variables with zero means and such that EX} < 90 for all 7. Show that S, = X%) + Xo+---+ Xp satisfies Sn f/var(Sp) _ AN, Dasa > olf n 3 

- j=lSo FIXP] = oftvar(Sn)}"?). 

- and The following steps may be useful. Let of = var(X;), o(ny = var(Sp), oj = EIX}I, and $; ¥,, be the characteristic functions of X; and Sy /o{m) respectively. 

- (i) Pel.Use Taylor’s theorem to show that | (1) — 1| < 210? and |gj(t) — 1 + 307s?! < [113p; for 

- (i) Show that | log(1 + 2} — z| = Iz/? if |z| = 7 where the logarithm has its principal value. 

- (il) Show that o; = pj, and deduce from the hypothesis that max; <j<n,0;/7{n) > Qas n > 00, implying that max) <j<y |j(t/e(m)) — 1] > 0. 

- (iv) Deduce an upper bound for |log @; (t/a (n)) — 5t?0? /o(n)*}, and sum to obtain that log yp (t} 1,2 

- 41, Let X,, X2,... be independent variables each taking values +1 or —1 with probabilities i and 5. Show that za > — SOX, > NO,1) asa 00. it k=1 

- 42. Normal sample. Let X1, X2,..., Xn be independent Nz, o*) random variables, Define X = n—' 57} X; and Z; = X; — X. Find the joint characteristic function of X, Z,, Z2,..., Zn, and hence prove that X¥ and S* = (nm — 1)! $7?(X; — X)* are independent. 43, Log-normal distribution. Let X¥ be N(O, 1), and let ¥ = e*; ¥ is said to have the log-normal distribution. Show that the density function of ¥ ts f= 4 exp{—1dogx)?}, x= 0. xaf 2a 

- For |a| < 1, define f,(2) = {1 +asin(27 log x)} f(x). Show that f, is a density function with finite moments of all (positive) orders, none of which depends on the value of a. The family {fa : ja] = 1} contains density functions which are not specified by their moments. 

44, Consider a random walk whose steps are independent and identically distributed integer-valued random variables with non-zero mean. Prove that the walk is transient. 45. Recurrent events. Let [X, : r = 1} be the integer-valued identically distributed intervals between the times of a recurrent event process. Let Z be the earliest time by which there has been an interval of length a containing no occurrence time. Show that, for integral a, 28)am = —sa Mras*P(X)opP(X> a) =r) 

46. A biased coin shows heads with probability p (= | — q). [tis flipped repeatedly until the first time W, by which it has shown vm consecutive heads. Let E(s Wey = G(s). Show that G, = 

62 

Exercises [5.12.47]-[5.12,52] 

## Probiems 

psGy_1/C1 — gsG,_1), and deduce that 

## Gy(s), = Larose”{1 — ps}p"s" l—s+qptstt 

47. Inv flips of a biased coin which shows heads with probability p (= | — q), let L, be the length of the longest run of heads. Show that, forr > 1, 

**==> picture [88 x 27] intentionally omitted <==**

**==> picture [77 x 27] intentionally omitted <==**

48. The random process [X, : a = 1} decays geometrically fast in that, in the absence of external input, Xp,1y = 1Xq. However, at any time » the process is also increased by ¥, with probability 7 where {¥, 14 = 1} is a sequence of independent exponential random variables with parameter A. Find the limiting distribution of Xy asin > oo. 49, Let G(s) = E(s*) where X = 0. Show that E{(¥ + pn-y — fo G(s) ds, and evaluate this when X is (a) Poisson with parameter 4, (b) gcometric with parameter p, (c) binomial bin(n, p), {d) loparithmic with parameter p (see Exercise (5.2.3)). Is there a non-trivial choice for the distribution of X such that E{((X + 1)7!} = {BCX 4+ WyT!? 50. Find the density function of Ny X,, where {X, : r > 1} are independent and exponentially distributed with parameter 4, and V is geometric with parameter p and independent of the X,. 

51. Let X have finite non-zero variance and characteristic function ¢(t). Show that 

vOn=-1 .-—d@ E(X?) dt 

is. a characteristic function, and find the corresponding distribution. 

52. Let X and ¥ have joint density function 

foxy) = tft tay? - 99}, Ix} <1, |yl <1. 

Show that @x (7 )y (fF) = x+y (i), and that X and ¥ are dependent. 

63 

## Markov chains 

## 6.1 Exercises. Markov processes 

1. Show that any sequence of independent random variables taking values in the countable set S is a Markov chain. Under what condition is this chain homogeneous? 

2. Adie is rolled repeatedly. Which of the following are Markov chains? For those that are, supply the transition matrix, 

{a} The largest number X, shown up to the ath roll. 

(bp) The number AN, of sixes in # rolls. 

(c) At time r, the time C; since the most recent six. 

- (d) Attime r, the time 4, until the next six. 

3. Let {S, : 2 = 0} be a simple random walk with Sp = 0, and show that X, = |5,| defines a Markey chain; find the transition probabilities of this chain. Let Mf) = max{4; :0< k = nj}, and show that ¥, = 4, — 5, defines a Markov chain. What happens if Sg + 0? 4. Let X be a Markov chain and let {m, : r > 0} be an unbounded increasing sequence of positive integers. Show that ¥. = Xy, constitutes a (possibly inhomogeneous) Markoy chain. Find the transition matrix of ¥ when x» = 2r and X is: {a) simple random walk, and (b) a branching process. 5, Let X be a Markov chain on S, and let 7? : S* — {0,1}. Show that the distribution of Ma, Xaaq,---, conditional on {/(X],....%8) = 1)9{X_ = #}, 18 identical to the distribution of Xa, Xn41.--. conditional on (X_ = i}. 

6. Strong Markov property. Let X be a Markov chain on S, and let T be a random variable taking values in {0, 1, 2,... } with the property that the indicator function /,7—»}. of the event that T = a, is a function of the variables ¥1, X9,..., X,. Such a random variable T is called a stopping time, and the above definition requires that it is decidable whether or not T = m2 with a knowledge only of the past and present, %¥9, X1,...., X,q, and with no further information about the furure. Show that 

P(Xram = i | Xp = 1g forO<k < 1, Xp =i) =P(Xrim =F | Xp =) 

for m > 0, 1, 7 € S, and all sequences (x;) of states. 

7. Let X be a Markov chain with state space S$, and suppose that h : S — 7 is one-one. Show that ¥, = ACX,) defines a Markov chain on 7. Must this be so if A is not one-one? 8. Lei X and ¥ be Markoy chains on the set # of[integers.][Is][the][ sequence][Z,][=][X»][+][¥,][necessarily] a Markov chain? 9, Let X be a Markov chain. Which of the following are Markov chains? 

64 

Classification of states 

Exercises [6.1.10]-[6.2.5] 

(a) Xm4y forr > 0. {b}) Xo, form > 0. (c) The sequence of pairs (Xy, X,41) fora > 0. 10. Let X be a Markov chain. Show that, for | <r < 7, 

P(X, =k |X; =x; for? =1,2,....r —Lrtl....a) =X, =k | Xp) = Xp], Xp = Ar41). 

Il. Let [X, : 2 = 1} be independent identically distributed integer-valued random variables. Let Sn = SOF_) Xp. with Sg = 0, ¥, = Xn + X,-1 with Xp = 0, and Z, = 3°"_, S,. Which of the following constitute Markov chains: {a} S,, (b) ¥,. (¢)Z,, (d) the sequence of pairs (4,, 2,3? 12. Astochastic matrixP is called doubly stochasnie if }°; pj; = | forall j. Itis called sub-stochastic if 7; p;ij = | for all 7. Show that, if P is stochastic (respectively, doubly stochastic, sub-stochastic), then P* is stochastic (respectively, doubly stochastic, sub-stochastic) for all a. 

## 6.2 Exercises. Classification of states 

1. Last exits. Let ij;(a4) = (Xa = J. X_ 4 i for] <k <n | Xg = i), the probability thar the chain passes from: to 7 in # steps without revisiting i. Writing 

**==> picture [84 x 28] intentionally omitted <==**

**----- Start of picture text -----**<br>
ox<br>Lij(s) = $08; @).<br>n=]<br>**----- End of picture text -----**<br>


haveshow thethatsamePij(s)distribution= Pi(s)Li;(9)for any ifMarkovi 4 7.chainDeducefor whichthat thePj;(s)first passage= Pj;(s)timesfor allandi andlastj.exitGivetimesan example of such a chain. 

2. Let X be a Markov chain containing an absorbing state s with which all other states / communicate, in the sense that pj,(n) > O for some m = ni). Show that all states other than » are transient. 

3. Show that a state / is persistent if and only if the mean number of visits of the chain to i, having started at /, 1s infinite. 4. Visits. Let V; = [a = 1: Xn = j}| be the number of visits of the Markov chain X to j, and define nj; = PCV; = 00 | Xp =¢). Show that: (@)a) ae = 1 if? is persistent, mi { O if? is transient, (b) n= { 0F(T;(Tp <colXo=< co| Xy = i)7) ifiH **f** ispersiste77 isis trapersistent, **n** t,sicnt, ce 7 = minin > 1: Xq = jh 5. Symmetry. The distinct pairs, j of states of a Markov chain is called syamerric if 

AG < | Xo =H =P < 7] | Xo =f), 

where 7; = min{a = 1: X_, =i}. Show that, if Xg = i and#, 7 is symmetric, the expected number of visits to ; before the chain revisits i is 1. 

65 

[6.3.1]-[6.3.8] Exercises 

Markov chains 

## 6.3 Exercises. Classification of chains 

1. Let X be a Markov chain on {0, 1,2,...} with transition matrix given by po; = a; for j = 0, Pa rand p;;-1 = |—r fori > 1. Classify the states of the chain, and find their mean recurrence times. 

2. Determine whether or not the random walk on the integers having transition probabilities p; ;4. = P, Piz-1 = | — p, for all é, is persistent. 

3. Classify the states of the Markov chains with transition matrices 

**==> picture [253 x 76] intentionally omitted <==**

**----- Start of picture text -----**<br>
]—2p 2p 0<br>(a) P |-2p pp :<br>0 2p l1—2p<br>0 p 0 l—p<br>(b) l—p 0 Pp 0<br>0 l-—p 0 Pp ,<br>P 0 l—p 0<br>**----- End of picture text -----**<br>


In each case, calculate p;;(n) and the mean recurrence times of the states. 4. A particle performs a random walk on the vertices of a cube. At each step it remains where it is with probability re or moves to one of its neighbouring vertices each having probability A: Let v and w be two diametrically opposite vertices. If the walk starts at v, find: {a} the mean number of steps until its first return to v, {b) the mean number of steps until its first visit to w, {c) the mean number of visits to w before its first return to v. 

- 5, Visits, With the notation of Exercise (6.2.4), show that 

{a) iff — j andi is persistent, then mij = nj = 1, (6) hi = 1 if and only if PCT; <o | Xp =i) = EXT; <o| Xp = f=l. 6. First passages. Let 74 = min{a = 0: X, € A}, where X is a Markov chain and A is a subset of the state space S, and let 7; = EP{T4 < 90| Xg = j). Show that 

1 ifj <€ A, =) So pam iff ¢ A keS 

Show further that ifx = (x; : j © 5) is any non-negative solution of these equations then x; = 9; for all j. 

7. Mean first passage. In the notation of Exercise (6), let o; = E{T4 | Xo = j). Show that i) if7 € A, Pi=VA+S vie iF EA, kes 

and that if x = (a; : 7 € $) is any non-negative solution of these equations then +; > ; for all j. 8 Let X be an irreducible Markov chain and let A be a subset of the state space. Let 5, and T, be the successive times at which the chain enters A and visits A respectively. Are the sequences {Xs of > 1}, {Xz, cr > 1} Markov chains? What can be said about the times at which the chain exits A? 

66 

Stationary distributions and 

the limit theorem 

Exercises [6.3.9]-[6.4.6] 

9. (a) Show that for each pair!, j of states of an irreducible aperiodic chain, there exists N = Ni, j) such that p;;(r) > 0 forall r = N. (b) Show that there exists afunction f such that, if P is the transition matrix of an irreducible aperiodic Markov chain with nv states, then p,;{r) > 0 for all states i, 7, andallr > f(x). (c) Show further that f(4) > 6 and f(n) > (m — 1)(m — 2). [Hint: The postage stamp lemma asserts that, for a, b coprime, the smallest 1 such that all integers strictly exceeding m have the form wa + Bh for some integers a, 8B > Ois (a — 1}(b — 1).) 10. An urn initially contains n green balls and nm + 2 red balls. A ball is picked at random: if it is green then a red ball is also removed and both are discarded; if it is red then it is replaced together with an extra red and an extra green ball. This is repeated until there are no green balls in the umn. Show that the probability the process terminates is 1/(# + 1). Now reverse the rules: if the ball is green, it is replaced together with an extra grecn and an extra red ball; if it is red it is discarded along with a green ball. Show that the expected number of iterations until no green balls remain is j=l (2) + 1) = a(n + 2). [Thus, a minor perturbation of a simple symmetric random walk can be non-null persistent, whereas the original is null persistent.] 

## 6.4 Exercises. Stationary distributions and the limit theorem 

1. The proof copy of a book is read by an infinite sequence of editors checking for mistakes. Each mistake is detected with probability p at each reading; between readings the printer corrects the detected mistakes but introduces a random number of new errors (errors may be introduced even if no mistakes were detected). Assuming as much independence as usual, and that the numbers of new errors after different readings are identically distributed, find an expression for the probability generating function of the stationary distribution of the number X,, of errors after the nth cditor—printer cycle, whenever this exists. Find it explicitly when the printer introduces a Poisson-distributed number of errors at each stage. 

2. Do the appropriate parts of Exercises (6.3.1)—-(6.3.4) again, making use of the new techniques at your disposal. 

3. Dams. Let X,, be the amount of water in a reservoir at noon on day 7. During the 24 hour period beginning at this time, a quantity Y, of watcr flows into the reservoir, and just before noon on each day exactly one unit of water is removed (if this amount can be found). The maximum capacity of the reservoir is K, and excessive inflows are spilled and lost. Assume that the ¥, are independent and identically distributed random variables and that, by rounding off to some laughably small unit of volume, all numbers in this exercise are non-negative integers. Show that (X,,) is a Markov chain, and find its transition matrix and an expression for its stationary distribution in terms of the probability generating function G of the ¥;,. 

Find the stationary distribution when Y has probability gencrating function G(s) = p(1—qs) '!. 

4. Show by example that chains which are not irreducible may have many different stationary distributions. 5. Diagonal selection. Let (x; (7) : i, 2 > 1) be a bounded collection of real numbers. Show that there exists an increasing sequence 71,72, ... of positive integers such that lim,—,99 x; (z,) exists for all i, Use this result to prove that, for an irreducible Markov chain, if it is not the case that p;;(n) > 0 as n —» oc for alli and /, then there cxists a sequence (ny : r > 1) and a vector & (4 0) such that Pij @r) > aj asr — oo for all i and j/. 

6. Random walk ona graph. A particle performs a random walk on the vertex set of a connected graph G, which for simplicity we assume to have neither loops nor multiple edges. At each stage it moves to a neighbour of its current position, each such neighbour being chosen with equal probability. 

67 

[6.4.7]-[6.5.3] Exercises 

Markov chains 

If G has 4 (< oc) edges, show that the stationary distribution is given by my = dy/ (2m), where dy is the degree of vertex v. 

7. Show that a random walk on the infinite binary tree is transient. 

8. At each time a = 0,1,2,... a number ¥, of particles enters a chamber, where [¥, : a > O} are independent and Poisson distributed with parameter 4. Lifetimes of particles are independent and geometrically distributed with parameter p. Let X, be the number of particles in the chamber at lime n. Show that X is a Markov chain, and find its stationary distribution. 9. A random sequence of convex polygons is generated by picking two edges of the current polygon at random, joining their midpoints, and picking one of the two resulting smaller polygons at random to be the next in the sequence. Let X, + 3 be the number of edges of the nth polygon thus constructed. Find E(X,,) in terms of Xg, and find the stationary distribution of the Markov chain X. 10. Let s be a state of an irreducible Markoy chain on the non-negative integers. Show that the chain is persistent if there exists a solution y to the equations y; > aes Pip y;.i A s, satisfying y; > oo. 11. Bow ties. A particle performs a random walk on a bow tie ABCDE drawn beneath on the left, where C is the knot. From any vertex its next step is equally likely to be to any neighbouring vertex. Tnitially it is at A. Find the expected value of; 

{a) the time of first return to A, 

- (b) the number of visits to D before returning to A, 

- (c) the number of visits to C before returning to A, 

(d} the time of first return to A, given no prior visit by the particle to BE, (e) the number of visits to D before returning to A, given no prior visit by the particle to E. 

**==> picture [127 x 7] intentionally omitted <==**

**----- Start of picture text -----**<br>
AD<br>**----- End of picture text -----**<br>


**==> picture [67 x 7] intentionally omitted <==**

**----- Start of picture text -----**<br>
BE<br>**----- End of picture text -----**<br>


**==> picture [37 x 7] intentionally omitted <==**

**----- Start of picture text -----**<br>
A B<br>**----- End of picture text -----**<br>


12, A particle starts at A and executes a symmetric random walk on the graph drawn above on the Tight. Find the expected number of visits to B before it returns to A. 

## 6.5 Exercises. Reversibility 

1.) Atandom walk on the set (0, 1,2,..., 6} has wansition matrix given by pog = 1 — Ag, pap = | — pp, Piigt = Ay and pi4i¢ = weg) for 0 <i < b, where O < Az, 4; < 1 for all i, and A; + yj = 1 for] <7 < & Show that this process is reversible in equilibrium. 2. Kolmogorov’s criterion for reversibility. Let ¥ be an irreducible non-null persistent aperiodic Markoy chain. Show that X is reversible in equilibrium if and only if 

Pi.joPinds °° Pig-vinPindy — PitinPinig-1 °° Phi, 

for all 7 and all finite sequences /|, jo,.... J, of states. 3. Let X be a reversible Markov chain, and let C be a non-empty subset of the state space 5. Define the Markoy chain ¥ on S by the transition matrix Q = (9,;) where 

Gij = . Pij otherwise, 

68 

Chains with finitely many states 

Exercises [6.5.4]-[6.6.3] 

fori + j, and where is a constant satisfying 0 < B < 1. The diagonal terms q;; are arranged so that Q is a stochastic matrix. Show that Y is reversible in equilibrium, and find its stationary distribution. Describe the situation in the limit as 8 | 0. 

- 4, Cana reversible chain be periodic? 

5. Ehrenfest dog—flea model. The dog—fiea model of Example (6.5.5) is a Markoy chain X on the state space {0, 1, ..., m} with transition probabilities 

t i Pitt =l-——, pPii-l=—., for O<i<m, m m Show that, if Xg = i, 

**==> picture [213 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
E(%,->)=(i-5) (1-2)2 Li >O0 anon.<br>**----- End of picture text -----**<br>


6. Which of the following (when stationary) are reversible Markov chains? (a) The chain X = {X,,} having transition matrix P = ( l B e \ “ 5) where @ + B > 0. 0 p \l-p (b) The chain ¥ = {¥,,} having transition matrix P = | 1 — p 0 P where0 < p< 1. p l—p 0 (c) Zn = (Xn, Yn), where X, and Y», are independent and satisfy (a) and (b). 7. Let Xn, ¥, be independent simple random walks. Let Z, be (X», ¥,) truncated to lic in the tegion X, > 0, Yy = 0, Xn + ¥n < @ where a is integral, Find the stationary distribution of Z,,. 8. Show that an irreducible Markov chain with a finite state space and transition matrix P is reversible in equilibrium if and only if P = DS for some symmetric matrix § and diagonal matrix D with strictly positive diagonal entrics. Show further that for reversibility in equilibrium to hold, it is necessary but not sufficient that P has real eigenvalues. 9. Random walk on a graph. [et G be a finite connected graph with neither loops nor multiple edges, and let X be arandom walk on G as in Exercise (6.4.6). Show that X is reversible in equilibrium. 

## 6.6 Exercises. Chains with finitely many states 

The first two exercises provide proofs that a Markov chain with finitely many states has a stationary distribution. 1, The Markov—Kakutani theorem asserts that, for any convex compact subset C of 2” and any linear continuous mapping 7 of C into C, T has a fixed point (in the sense that T(x) = x for some x € C). Use this to prove that a finite stochastic matrix has a non-negative non-zero left eigenvector corresponding to the eigenvalue 1. 2 Let T beam xn matrix and let y € R”. Farkas’s theorem asserts that exactly oncofthe following holds: (i) there exists x € R”™ such that x > 0 and xT =v, (ii) there exists y € R” such that yw’ < 0 and Ty’ > 0. Use this to prove that a finite stochastic matrix has a non-negative non-zero left eigenvector corresponding to the eigenvalue 1. 

3. Arbitrage. Suppose you arc betting on arace with m possible outcomes. There are # bookmakers, and a unit stake with the ith bookmaker yields #;; if the jth outcome of the race occurs. A vector 

69 

[6.6.4]-(6.7.3] Exercises 

Markov chains 

x= (¥],¥9,-.-,4n), where x, € (—90, 00} 18 your stake with the rth bookmaker, is called a betting scheme. Show that exactly one of (a) and (b} holds: (a) there exists a probability mass function p = (p). pz. ... . Pm) such that ysl tij py = 0 for all values of i, 

{b) there exists a betting scheme x for which you surely win, that is, ie] xitjj > Ofor all j. 4. Let X be a Markoy chain with state space § = {1, 2, 3} and transition matrix l-—p p 0 P= 0 l—p P Pp 0 1-p where 0 < p < 1. Prove that Gin 42, 83y PY h = [ a3, ain @2q 42, 43n 41n where @], + waa, + ary = (1 — p+ po)", w being a complex cube root of 1, 

5. Let P be the transition matrix of a Markov chain with finite state space. Let I be the identity matrix, U the |S| x |§| matrix with all entries unity, and 1 the row |$|-vector with all entries unity, Let # be a non-negative vector with }°,; 7; = 1. Show that xP = w if and only ifw(I—P+U)= 1. Deduce that if P is irreducible then e = 107 —P+1)7!. 6. Chess. A chess picce performs a random walk on a chessboard; at each step it is equally likely to make any one of the available moves. What is the mean recurrence time of a corner square if the piece is a: (a) king? (b) quecn? (c) bishop? {d) knight? (e) rook? 7, Chess continued, A rook and a bishop perform independent symmetric random walks with synchronous steps on a 4 x 4 chessboard (16 squares). If they start together at a corner, show that the expected number of steps until they meet again at the same corner is 448/3. 

8. Find the #-step transition probabilities p;;(#) for the chain X having transition matrix 

Ozl 31 P=|[3—{1 qa1 24 ]- 2 1 4] 3 4 12 

6.7 Exercises. Branching processes revisited 1, Let 4» be the size of the th generation ofa branching process with Z) = | and P(Z, = k} = g-k for& > 0. Show directly that, ag a — 00, {Zn < 2yn | Zn > 0) @ 1—e 2, y = 0, in agreement with Theorem (6.7.8). 2, Let 7 be a supercritical branching process with Zy = 1 and family-size generating function G, Assume that the probability 7 of extinction satisfies 0 < 4 < 1. Find a way of describing the process Z, conditioned on its ultimate extinction. 

3. Let Z» be the size of the mth generation of a branching process with Zp = land F(Z) = &) = qp* for & > 0, where p+q = 1 and p > i. Use your answer to Exercise (2} to show that, if we condition on the ultimate extinction of Z, then the process grows in the manner of a branching process with egcncration sizes Z», satisfying Z 9 = 1 and P(7, = k} = pq* fork > 0. 

70 

Birth processes and the Poissan process 

Exercises [6.7.4]-16.8.7] 

- 4, (a) Show that E(¥ | X > 0) = E(X*)/E(X) for any random variable X taking non-negative values. 

- (b) Let 4, be the sive of the mth generation ofa branching process with Zqg = 1 and F(Z) = 4) = gp* fork > 0, where p > 7 Use part (a) to show that E(Z,,/y27 | Z, > 0) = 2p/(p — gq), where = p/q. 

- (c) Show that, in the notation of part (b), E(4a/i" | Zy > 0) = p/lp — @) asa oo. 

## 6.8 Exercises. Birth processes and the Poisson process 

1. Superposition. Flies and wasps land on your dinner plate in the manner of independent Poisson processes with respective intensities A and yt. Show that the arrivals of flying objects form a Poisson process with intensity 4+ pw. 

2. Thinning. Insects land in the soup in the manner of a Poisson process with intensity 4, and cach such insect is preen with probability p, independently of the colours of all other insects. Show that the arrivals of green insects form a Poisson process with intensity Ap. 3. Let 7, be the time of the ath arrival in a Poisson process N with intensity 4, and define the excess lifetime process E(t} = Tyyqij.1 — t, being the time one must wait subsequent to ¢ before the next arrival. Show by conditioning on T, that . Zt P(E(t) > x) =e AEH [0 P(E@ —u) > x)Ae™ du. 

Solve this integral equation in order to find the distribution function of #(¢}). Explain your conclusion. 4. Let 8 be a simple birth process (6.8.11b) with B(O) = /; the birth rates are 4, = nA. Write down the forward system of equations for the process and deduce thai PBE)=k) KOV) Jetat(l-e —atyk—iMh, kel. =f, Show also that E(B(t)) = Ze*! and var(B(t)) = Fe?*(1 — e7*). 5. Let 8 be a process of simple birth with immigration (6.8.11c) with parameters 4 and v, and with &(0) = 0; the birth rates are 4, = 2A + v. Write down the sequence of diflerential-difference equations for p,(f) = P(B(t) = #2). Without solving these equations, usc them to show that w(t) = E(B(2)) satisfies m'(¢) = Am(t) + v, and solve for m(z). 

6. Let MV be a birth process with intensities Ag,4,,..., and let N(0} = 0. Show that p,(1) = P(N() = 7) is given by Pati) Po cua dy Ay = — Soave Ait lI Cou An 750 joo ixt provided that 4; # A; wheneveri # j. 7. Suppose that the general birth process of the previous exercise is such that ~, dn! < 00. Show that A,pa(t) > f(t) as 2 — co where f is the density function of the random variable T =sup{?: V(t) < co}. Deduce that E(N (ft) | N(e) < oo) is finite or infinite depending on the convergence or divergence of 33, naj! Find the Laplace transform of f in closed form for the case when Ay = (# + 5), and deduce an expression for f. 

71 

[6.9,1]-£6.9.8] Exercises 

Markov chains 

## 6.9 Exercises. Continuous-time Markov chains 

1. Let Ay > Oand 

let ¥ be a Markov chain on {1, 2} with generator 

_{ Hh 

- (a) Write down the forward equations and solve them for the transition probabilities p;;(), i, jf = 1,2. 

(b) Calculate G” and hence find $77°.9(r” /#!}G". Compare your answer with that to part (a). (c) Solve the equation #G = 0 in order to find the stationary distribution. Verify that p,;j(.) — 7; asf > co. 2. Asa continuation of the previous exercise, find: (a) PCX(t) = 2 | X(0) = 1, XGr) = 1), (bo) POX Ge) = 2 | X(0) = 1, XG) = 1, X44) = 1). 3. Jobs arrive in a computer queve in the manner of a Poisson process with intensity 4. The central processor handles them onc by one in the order of their arrival, and cach has an exponentially distributed runtime with parameter j1, the runtimes of different jobs being independent of each other and of the arriyal process. Let X (¢) be the number ofjobs in the system (either running or waiting) ai time f, where ¥(Q) = 0. Explain why X is a Markov chain, and write down its generator. Show that a stationary distribution exists if and only if4 < x2, and find it in this case, 

4. Pasta property. Let X¥ = {X(t}: + = 0} be a Markov chain having stationary distribution ze. We may sample X at the times of a Poisson process: let N be a Poisson process with intensity A, independent of X, and define ¥, = X(T,-+), the value taken by X immediately after the epoch Tp of the ath arrival of N. Show that ¥ = [¥, : ” > O} is a discrete-time Markov chain with the same stationary distribution as X. (This exemplifies the ‘Pasta’ property: Poisson arrivals sce time averages.) [The full assumption of the independence of N and X is not necessary for the conclusion. [t suffices that {Ns}: s > f} be independent of [X{s) : 5 < 1}, a property known as ‘lack of anticipation’. It is not cven necessary that X be Markov; the Pasta property holds for many suitable ergodic processes.] 5. Let X be a continuous-time Markov chain with generator G satisfying g; = —g;; > Ofor alli. Let Hag = inf{t > 0: X(z) € A} be the hitting time of the set A of states, and let yj; = P(A, < oc | X(0) = }) be the chance of ever reaching A from j. By using properties of the jump chain, which you may assume to be well behaved, show that 3°, gjxij = Ofor j ¢ A. 6. In continuation of the preceding exercise, let 4; = E(H4 | X(Q) = }). Show that the vector p is the minimal non-negative solution of the equations 

## wp=O0 iffeA, 1450 gu, =O if fgA. kes 

7. Let X be a continuous-time Markev chain with transition probabilities p;;(¢} and define Fy; = inf{f > 7, : X(t} = i} where 7, is the time of the first jump of X. Show that, if g,; + O, then PCF; < oc | X(0) = 12} = 1 ifand only if is persistent. 

8. Let X be the simple symmetric random walk on the integers in continuous time, so that 

## Piit10h) = pii1(h) = 44h + off). 

Show that the walk is persistent, Let T be the time spent visiting : during an excursion from 0. Find the distribution of T. 

72 

Birth-death processes and imbedding 

Exercises 

[6.9.9]-[6.11.4] 

9. Let ¢ be a transient state of a continuous-time Markov chain X with X(O) = +. Show that the total time spent in state ? has an exponential distribution. 

40. Let X be an asymmetric simple random walk in continuous time on the non-negative integers with retention at 0, 50 that 

**==> picture [168 x 24] intentionally omitted <==**

Suppose that X(0) = OQ and A > js. Show that the total time V, spent in state r is exponentially distributed with parameter 4 — jz. Assume now that X(0) has some general distnbution with probability generating function G. Find the expected amount of time spent at 0 in terms of G. 

1k. Let X = {X(1):t = 0} be anon-explosive irreducible Markov chain with generator G and unique stationary distribution #7. The mean recurrence time yy is defined as follows. Suppose X (0) = k, and let / = inf{s : X(s) 4 k}. Thenyt, = Edinf{r > Us X(t) =k}. LetZ = {2Z, : # = O} be the imbedded ‘jump chain’ given by Zq = X(O) and 7, is the value of X just after its wth jump. (a) Show that 7 has stationary distribution # satisfying 

**==> picture [59 x 20] intentionally omitted <==**

**----- Start of picture text -----**<br>
z= TREK<br>x; Ei Bi °<br>**----- End of picture text -----**<br>


- where g; = —g;;, provided 37; ™;g; < co. When is it the case thal # = 2? 

- (b) Show that 2; = 1/ (se; 2;) if wz < co, and that the mean recurrence time fy of the state « in the jump chain Z satisfies fiz = jz, 5°, 2; g, if the last sum is finite. 

12. Let 7 be an irreducible discrete-time Markov chain on a countably infinite state space S, having transition matrix H = {h;;) satisfying hj; = 0 for all states i, and with stationary distribution v, Construct a continuous-time process X on § for which Z is the imbedded chain, such that X has no stationary distribution. 

## 6.11 Exercises. Birth-death processes and imbedding 

1. Describe the jump chain for a birth-death process with rates Ay, and tin. 

2. Consider an immigration-death process X, being a birth-death process with birth rates Ay = 4 and death rates 4, = #u. Find the transition matrix of the jump chain Z, and show that it has as stationary distribution ] n Hy = —— |1+-|p"e? "= 3a) ( 4) ° where 9 = A/y. Explain why this differs from the stationary distribution of X. 

3. Consider the birth-death process X witha, = nA and p, = ny foralln > 0. Suppose X¥(0} = 1 and let #(t} = P(X (t) = 0). Show that y satisfies the differential equation 

## W(t) ++ pyle) = et Antty’. 

Hence find #(f), and calculate POX () = 0| X¥(@) =O) forO <t <4. 

4, For the birth-death process of the previous exercise with 4 < y, show that the distribution of X(t), conditional on the event (X(t) > O}, converges a3 1 — 00 to a geometric distribution. 

73 

[6.11.5]-[6.13.2] Exercises 

Markov chains 

§. Let X be a birth-death process with Ag = #A and uy = ay, and suppose X (0) = 1. Show that the time 7 at which X(t) first takes the value O satisfies 1 — E(F|T log (44) ifA <p, <oo)={ | —— —i log (+)Ap if > py. 

What happens when A = 42? 

6. Let X be the birthleath process of Exercise (5) with A # yt, and let V,(t) be the total amount of time the process has spent in state r > 0, up to time ¢. Find the distribution of V (90) and the generating function >>, s"E(V-(r)). Hence show in two ways that E(V)(oc)) = [max{a, ph}. Show further that E(V,{00)) = 2717! pmaxda, eq IT". 7. Repeat the calculations of Exercise (6) in the case A = je. 

## 6.12 Exercises. Special processes 

1. Customers entering a shop are served in the order of their arrival by the single server. They arrive in the manner of a Poisson process with intensity A, and their service times are independent exponentially distributed random vanables with parameter x. By considering the jump chain, show that the expected duration of a busy period B of the server is (a — al when A < yt. (The busy period runs from the moment a customer arrives to find the server free until the carliest subsequent time when the server is again free.) 

2, Disasters. Immigrants arrive at the instants of a Poisson process of rate v, and cach independently founds a simple birth process of rate 4. At the instants of an independent Poisson process of rate 6, the population is annihilated. Find the probability generating function of the population X (7), given that X(0) = 0. 3. More disasters. In the framework of Exercise (2), suppose that each immigrant gives rise to a simple birth-ieath process of rates 4 and yx. Show that the mean population size stays bounded if and only if& > A — pe. 

4. The queue M/G/oc. (See Section 11.1.) An ftp server receives clients at the times of a Poisson process with parameter A, beginning at time 0. The ith client remains connected for a length 4; of time, where the $; are independent identically distributed random variables, independent of the process of arrivals. Assuming that the server has an infinite capacity, show that the number of clients being serviced at time ¢ has the Poisson distribution with parameter A ik [1 — G{x)}] dx, where G is the common distribution function of the S;. 

## 6.13 Exercises. Spatial Poisson processes 

1, Ina certain town at time ¢ = O there are no bears. Brown bears and grizzly bears amve as independent Poisson processes B and G with respective intensities 8 and y. (a) Show that the first bear is brown with probability 8/{(6 + y). (b}) Find the probability that between two consecutive brown bears, there arrive exactly r grizzly bears. (c) Given that 6(1) = 1, find the expected value of the time at which the first bear arrived. 2, Campbell-Hardy theorem, Let 1 be the points of a non-homogencous Poisson process on R® with intensity function A. Let 5 = 3°, g(x) where g is a smooth function which we assume for 

74 

Markov chain Monte 

Carlo 

Exercises [6.13.3]-|6.14.4] 

convenience to be non-negative. Show that E(S) = Fred g(u)a(u) duand var(S) = Sige g(u)7A(u) du, provided thesc integrals converge. 

3. Let FI bea Poisson process with constant intensity % on the surface of the sphere of R? with radius 1. Let P be the process given by the (X, Y} coordinates of the points projected on a plane passing through the centre of the sphere. Show that P is a Poisson process, and find its intensity function. 4, Repeat Exercise (3), when M1 is a homogeneous Poisson process on the ball {(x), x2, x3) : a + xt + x <I}. 

5. You stick pins in a Mercator projection of the Earth in the manner of a Poisson process with constant intensity 4. What is the intensity function of the corresponding process on the globe? What would be the intensity function on the map if you formed a Poisson process of constant intensity A of meteorite strikes on the surface of the Earth? 6. Shocks. The rth point 7, of a Poisson process N of constant intensity 4 on Ri gives rise to an effect X,e~*¢ 7) at time ¢ > 7, where the X, are independent and identically distributed with finite variance. Find the mean and variance of the total effect S(r) = eat Xpe *%¢-Tr) in terms of the first two moments of the X,, and calculate cov(S(s), S(t)). What is the behaviour of the correlation p(5(s), S(t)) as s — oo with t — 5 fixed? 7. Let N be a non-homogenecus Poisson process on R+ with intensity function 4. Find the joint density of the first two inter-event times, and deduce that they are not in general independent. 

8. Competitionlemma. Let {N,(1) : r = 1} be acollection of independent Poisson processes on Ri with respective constant intensitics {A, : r > 1}, such that S°, Ay = 4 < 00. Set NVQ) = OO, ACH), and let / denote the index of the process supplying the first point in NV’, occurring at time 7. Show that PU =i, T>)=PG=ONMTen= te Mia). A 

## 6.14 Exercises. Markov chain Monte Carlo 

1. Let P be a stochastic matrix on the finite set © with stationary distribution 7. Define the inner product (x, ¥) = yce> eK. and[let] Pir) =[{x] € R® : {x,x) < oc}. Show, in the obvious notation, that P is reversible with respect to w if and only if (x, Py) = (Px, y) forall x,y € P(r). 2, Barker’s algorithm. Show that a possible choice for the acceptance probabilities in Hastings’s gencral algorithm is Wj S bj[=][———] ji MERiy HH; Rzi 

where G = (g;;) is the proposal matrix. 

3. Let § be a countable set. For each j € S, the sets Ajy, k € S, form a partition of the interval fO, 1). Let zg: S x [0,1] > S be given by g(j,u) = k iftu © Ajg. The sequence {X, : n > 0} of random variables is generated recursively by X,41) = g(Xn,Un41), » = 0, where {Uy : 2 > 1} are independent random variables with the uniform distribution on (0, 1]. Show that X is a Markov chain, and find its transition matrix, 4, Dobrushin’s bound. Let U = (u;;) bea finite |$| x |7'| stochastic matrix. Dobrushin’s ergodic coefficient is detinced to be d(U) = 5 sup S> |uiy — 4j1l. JES fey 

(a) Show that, if V is a finite |7'| x |U| stochastic matrix, then d(UV) < d{(D)d{¥). 

75 

[6.15.1]-[6.15.7] Exercises 

Markov chains 

(b) Let X and ¥ be discrete-time Markov chains with the same transition matrix P, and show that 

**==> picture [256 x 22] intentionally omitted <==**

**----- Start of picture text -----**<br>
So |POkn =k) — Bn = &)| < dP)" SO |P(Xo = &) — PLM =).<br>k k<br>**----- End of picture text -----**<br>


## 6.15 Problems 

1. Classify the states of the discrete-time Markov chains with state space § = {1,2,3,4} and transition matrices 

**==> picture [235 x 47] intentionally omitted <==**

**----- Start of picture text -----**<br>
(a) iolooo221 2 0 0 (b) p287l 0 0 Ff.2<br>Z 0 Z 5 1 0 0 90<br>000 1 001 90<br>**----- End of picture text -----**<br>


- In case (a), calculate f34(#), and deduce that the probability of ultimate absorption in state 4, starting from 3, equals 2. Find the mean recurrence times of the states in case (b). 2. A transition matrix is called doubly stochastic if all its column sums equal 1, that is, if }0; pj = | for all j € S. (a) Show that if a finite chain has a doubly stochastic transition matrix, then all its states are non-null persistent, and that if it is, in addition, irreducible and aperiodic then p;;(") > N-lasn > ow, where NV is the number of states. 

- (b) Show that, if an infinite irreducible chain has a doubly stochastic transition matrix, then its states are either all null persistent or all transient. 

- 3, Prove that intercommunicating states of a Markov chain have the same period. 4. (a) Show that for each pair i, 7 of states of an irreducible aperiodic chain, there exists VN = Ni, j) such that p;;(m) > O forall a > N. 

- (b) Let X and Y be independent irreducible aperiodic chains with the same state space S and transition matrix P. Show that the bivariate chain Z, = (Xy, ¥Y,), 2 = 0, is irreducible and aperiodic. 

- {c) Show that the bivariate chain Z may be reducible if X and Y are periodic. 

5. Suppose {X» : 2 = O} is a discrete-time Markov chain with X9 = i. Let N be the total number of visits made subsequently by the chain to the state ;. Show that PIN =n)= 8 1 hijfi 7 ifn =0, fy (Grr td - fi) faz, and deduce that P(N = 90) = | if and only if fj; = fj; =1. 6. Let: and / be two states of a discrete-time Markov chain. Show that if i communicates with /, then there is positive probability of reaching 7 from i without revisiting 7 in the meantime. Deduce that, if the chain is irreducible and persistent, then the probability f;,; of ever reaching j from equals 1 for all i and j, 7. Let {X, : 2 > 0} bea persistent irreducible discrete-time Markov chain on the state space S$ with transition matrix P, and let x be a positive solution of the equation x = xP. (a) Show that 

**==> picture [152 x 20] intentionally omitted <==**

76 

Problems 

Exercises [6.15.8]-[6.15.13] 

defines the n-step transition probabilities of a persistent irreducible Markov chain on $ whose first-passage probabilities are given by Bim) Xj oo = bi),f ifj,n=l, where Jjj(#) = P(X, =i, >a | Xg = spandtT = minfm > 0: X_ = jf}. (b) Show that x is unique up to a multiplicative constant. {c) Letfor all:,Tj = ;minfa€ S. = 1: X_q = j}and define Ajj = PT, = T; | Xqg = 4). Show that x,hi; = xjphy, 8. Renewal sequences. The sequence w = {uy : nx > 0} is called a ‘renewal sequence’ if 

**==> picture [158 x 27] intentionally omitted <==**

**----- Start of picture text -----**<br>
it<br>uo=1, w= >So fiuni  forn > 1,<br>i=l<br>**----- End of picture text -----**<br>


for some collection f = {fx 2 = 1} of non-negative numbers summing to 1. (a) Show that « is a renewal sequence if and only if there exists a Markov chain X on a countable state space S such that vu, = P(X, =s | Xo = 5), for some persistent s € Sandallna > 1. (b) Show that if and v are renewal sequences then $0 is {¥#ava tm = O}. 9. Consider the symmetric random walk in three dimensions on the set of points {{(x, y,z) 2x, ¥.z2 = O, +1, +2,...}; this process is a sequence [X, : » > O} of points such that P(X,4, = By + €) = } fore = (41,0, 0), (0, £1, 0}, (0, 0, £1). Suppose that Xy = (0,0, 0). Show that 1\7" (Qn)! 1\" fon n! 2 6 ia jaken G’pleyAgee 2 ft is jpkan Sat ArhplasGLB! 

and deduce by Stirling’s formula that the origin is a transient state. 10. Consider the three-dimensional version of the cancer model (6.12.16). If « = 1, are the empires of Theorem (6.12.18) inevitable in this case? 11. Let X be a discrete-time Markov chain with state space § = {1, 2}, and transition matrix P= ( l-@Bp 1-8a } : Classify the states of the chain. Suppose that ef > O and af + 1. Find the a-step transition probabilities and show directly that they converge to the unique stationary distribution as nz — oo. Por what values of a and 6 is the chain reversible in equilibrium? 

12. Another diffusion model. N black balls and 4 white balls are placed in two urns so that each contains NV balls. After each unit of time one ball is selected at random from each urn, and the two balls thus selected are interchanged. Let the number of black balls in the first urn denote the state of the system. Write down the transition matrix of this Markov chain and find the unique stationary distribution. Is the chain reversible in equilibrium? 13. Consider a Markov chain on the set § = {0,1,2,...} with transition probabilities p,;j41, = a;, Pio = 1 — a@;,é = O, where (aj : i > 0) is a sequence of constants which satisfy 0 < a; < 1 for all /. Let bp = 1,5; = agay---a; 1 fori > 1. Show that the chain is (a} persistent if and only if 6; — Oasi + ox, (b) non-null persistent if and only if $7; 6; < 03, and write down the stationary distribution if the latter condition holds. 

77 

[6.15.14]}-[6.15.19] Exercises 

Markov chains 

Let A and £ be positive constants and suppose that a; = 1 — Ai~® for all large i. Show that the chain is 

(c) transient if B > 1, (d} non-null persistent if 8 < 1. Finally, if 8 = 1 show that the chain is (2) non-null persistent if A > 1, (f) null persistent if A < 1. 

14. Let X be a continuous-time Markov chain with countable state space S and standard semigroup {P,}. Show that p;;(¢) 1s a continuous function of r. Let g(t) = — log p(t); show that g is a continuous function, ¢(0) = 0, and g(s +2) < g(s)+ g(t). We say that 2 is ‘subadditive’, and a well known theorem gives the result that lim aCt ) =A existsand A= sup 8f =O. i106 ro ft 

Deduce that ¢;; = lim, ig! 1 { pi (2) — 1} exists, but may be —cc. semigroup15. Let X beP; acontinuous-timesatisfies P; = exp(sG).Markov chainShow withthat generatorX 1s irreducibleG = (g;;)if and andonly supposeif for th **a** tny thepair transitioni, j of states there cxists a sequence &),ko,..., &» of states such that Bi ky Sky ky kyfF FO. 16. (a) Let X = (X(f} : -oo < ¢ < oo} be a Markov chain with stationary distribution 7, and suppose that X(0) has distribution w. We call X reversible if X and ¥ have the same joint distributions, where F(t} = X(—?}. (i) [If X(t) has distribution w for all ¢, show that ¥ isa Markov chain with transition probabilities Pi; (£) = (rj /7;) pyy(t), where the pj;(s) are the transition probabilities of the chain X.. 

(ii) (forIf thealltransition¢ and ;) semigroupis a necessary{P;}condition ofX is standard withfor X to be reversible. generator G, show that m2); = 72; 

(ii) If P, = exp(rG), show that ¥(f) has distribution x for all ¢ and that the condition in (ii) 1s sufficient for the chain to be reversible. 

- (b) Show that every irreducible chain X with exactly two states is reversible in equilibrium. (c) Show that every birth-death process ¥ having a stationary distribution is reversible in equilibrium. 

17, Show that not every discrete-time Markov chain can be imbedded in a continuous-time chain. More precisely, let p= ( l-@e 1)oe forsomeQ <a < | be a transition matrix. Show that there exists a uniform semigroup {P;} of transition probabilities in continuous time such that Py = P, if and only if 1 <@ < 1. Inthis case show that (P;] is unique and calculate it in terms of a. 18. Consider an immigration—death process X(f}, being a birth-death process with rates Aw = A, itn = ny. Show that its generating function G(s, 1) = E(s* ) is given by Gis, =f{1l+@6- De Ht! exp{a(s — DU — eAD} where p = A/j and X(0) = 7. Deducc the limiting distribution of X{t} ast > oc. 19, Let V’ be a non-homogeneous Poisson process on R4 = [0), 00} with intensity function A. Write down the forward and backward equations for NV, and solve them. Let N(0) = O, and find the density function of the time T until the first arrival in the process. If Att) = c/(1 +1), show that E(?) < 00 ifand only ife > 1. 

78 

Problems 

Exercises [6.15.20]-[6.15.27] 

20, Successive offers for my house are independent identically distributed random variables X1, Xa,..., having density function f and distribution function F. Let ¥, = X1, let ¥2 be the first offer exceeding Y), and generally let ¥,41 be the first offerexceeding ¥,. Show that ¥|, ¥2,... arethe times of arrivals in a non-homogenecous Poisson process with intensity function ate) = f(/(1 — F(ry). The ¥; are called ‘record values’. Now let 7, be the first offer received which is the second largest to date, and let 42 be the second such offer, and so on. Show that the %; are the arrival times of a non-homogeneous Poisson process with intensity function A. 21, Let NV be a Poisson process with constant intensity 4, and let ¥), ¥2,... be independent random variables with common characteristic function @ and density function f. The process N*{t} = ¥, + Yo +--+--+ Fy) is called a compound Poisson process. Y,, is the change in the value of N* at the vth arrival of the Poisson process NV. Think of it like this. A ‘random alarm clock’ rings at the arrival times of a Poisson process, At the nth ring the process N* accumulates an extra quantity Fp. Write down a forward equation for N* and hence find the characteristic function of N* (1). Can you see directly why it has the form which you have found? 22. If the intensity function A of a non-homegencous Poisson process NV is itself a random process, then is called a doubly stochastic Poisson process (or Cex process). Consider the case when A(t} = A forall ,and A is arandom variable taking either of two values 4, or Az, each being picked with equal probability ; . Find the probability generating function of N{z), and deduce its mean and variance. 

23. Show that a simple birth process ¥ with parameter 4 is a doubly stochastic Poisson process with intensity function A(@?) = AX (1). 24, The Markov chain ¥ = {X(t}: ¢ > O} is a birth process whose intensities a, (t} depend also on the time ¢ and are given by 

## ash 

> P(XG +A HR+1 XD =k) = mane;1 k + off} 1+ yer | 0. Show that the probability generating function G(s, f) = E(s*) satisfies aaG s—] G+ ps aG s—?, Q<s<l. at L + jut as 

Hence find the mean and variance of X (1) when X(0} = J. 

25. (a) Let X be a birth-death process with strictly positive birth rates 4p, 41,... and death rates jt], ft2,.... Let 4; be the probability that X (7) ever takes the value O starting from X (0) = i. Show that 

Agnjay — Ay + eying + eynj—1 =9, j2l, and deduce that y; = 1 for all i so long as 507° ej; = 00 where ej = peypen- ej /(A1A2 ++ Ay)(b) For the discrete-time chain on the non-negative integers with 

MI P 4+ MN PEG ED? find the probability that the chain ever visits 0, starting from 1. 

26. Find a good necessary condition and a good sufficient condition for the birth-death process X of Problem (6.15.25a) to be honest. 

27, Let X bea simple symmetric bizth-death process witha, = uw, = #A, and let T be the time until extinction. Show that ME <x/xO=nH=( 2" a TTS Np pag yd * 

79 

[6.15,28]-[6.15.33} Exercises 

Markov chains 

and deduce that extinction is certain if P(X (0) < oo) = 1. Show that PAT /? <x | X(0) =!) > e WX as 7 + oo. 28. Immigration—death with disasters. let X be an immigration—death—disaster process, that is, a birthaicath process with parameters 4; = A, jt; = iz, and with the additional possibility of ‘disasters’ which reduce the population to 0. Disasters occur at the times of a Poisson process with intensity 4, independently of all previous births and deaths. {a} Show that X has a stationary distribution, and find an expression for the generating function of this distribution. 

(6) Show that, in equilibrium, the mean of X (1) is A/(d 4+ 42). 

29. With any sufficiently nice (Lebesgue measurable, say) subset B of the real linc R is associated a random variable X (8) such that 

(i) X(B) takes values in {0,1,2,...}, (ii) if 8), Bz,..., By are disjoint then X(8)), X (B82), ..., X(B,) are independent, and furthermore X(By U By) = X( Bi} + X(By), (uit) the distribution of X¥ (8) depends only on & through its Lebesgue measure (‘length’) | &#|, and PLX(B)™ ® =— |D > 1 as|B| > 0. POX (By =D 

Show that X is a Poisson process. 

30. Poisson forest. Let V be a Poisson process in R* with constant intensity A, and let Ray < Ray < + be the ordered distances from the ongin of the points of the process. (a} Show that Ris Rix. ... are the points of[a][ Poisson][process][on][ Ri][=][[0,][oc)][with][intensity][Az.] (b) Show that &(z) has density function Qrartanr?)h-[le] Aar 2 

31. Let X be a #-dimensional Poisson process with constant intensity 4. Show that the volume of the largest (x-dimensional) sphere centred at the origin which contains no point of X is exponentially distributed. Deduce the density function of the distance & from the origin to the nearest point of X. Show that F(R} = Pil /nyfla(ac}/*y where c is the volume of the unit ball of R" and T’ is the gamma function. 32. A village of VW + 1 people suffers an epidemic. Let X(t) be the number of ill people at time r, and suppose that X()) = 1 and X is a birth process with rates A; = Ai(N + 1—7). Let T be the length of time required until every member of the population has succumbed to the illness. Show that 

**==> picture [109 x 29] intentionally omitted <==**

and deduce that 

EU?); otlog ogN N +y ) 2 (T) = —--KV =—— TD ++ O(N)O(N where y is Fuler’s constant. [tis staking that (7) decreases with A, for large NV. 33. A particle has velocity Vz) at time 1, where V (1) is assumed to take values in {# + 5 ia = O} Transitions during (2, ¢ + 4} are possible as follows: +) )k+oth) ifw=vtl, PVG+h) =wi/VQ}=v) = 4 1-2vk+o0(A) fw =v, (v— a to(h) ifw=u-1. 

80 

Problems 

Exercises [6.15.34]-[6.15.39] 

Initially V(0) = 4. Let 

oS G(s,t)= $7 s"P(VG) =n + 4). ast {a} Show that aG 30G ; =a =(l-s}( } 35—-(1-s)G( } and deduce that G(s.) = {1+ (1 -s)y7h. (b) Show that the expected length m» (7) of time for which V = a+ 4 during the time interval [0, 7] is given by ty (T) = i0 a B(ViQ)=n45) dt and that, for fixed &, mz,(7') — log fF > — a i-l as T — oo. (c) What is the expected velocity of the particle at time 1? 34, A random sequence of non-negative integers {X» . 2 = O} begins Xg = O,X, = 1, and is produced by x" +1= Xn[Xn +X,—Xn—1|1 withwith. probabilityprobability. 4,4. Show that ¥, = (X, 1, Xn) 18 a transient Markov chain, and find the probability of ever reaching (1, 1) from (1, 2). 

35. Take a regular hexagon and join opposite corners by siraight lines meeting at the point C. A particle performs a symmetric random walk on these 7 vertices, starting at A. Find: {a} the probability of return to A without hitting C, 

- (b} the expected time to return to A, 

- {c) the expected nmber of visits to C before returning to A, 

- ({d) the expected time to return to A, given that there is no prior visit to C. 

36. Diffusion, osmosis. Markov chains are defined by the following procedures at any time n: {aj Bernoulli model. Two adjacent containers A and B each contain m particles; #1 are of type I and ware of type JJ. A particle is selected at randem in each container. Lf they are of opposite types they are exchanged with probability & if the type J is in A, or with probability 8 if the type J is in B. Let X», be the number of type I particles in A at time rn. 

(b) Ehrenfest dog—flea model. Two adjacent containers contain m# particles in all. A particle is sclected at random. If it is in A itis moved to B with probability @, if itis in B it is moved to A with probability 8. Let ¥, be the number of particles in A at time a. 

In each case find the transition matrix and stationary distribution of the chain. 

37. Let X be an irreducible continuous-time Markov chain on the state space S$ with transition probabilities pjy(r) and unique stationary distribution #, and write P(X(?} = f) = aj(r). If ctx) isa concave function, show that d(f) = dojes mj cla; (t)/m;) increases to c(L) as ¢ > ox. 38. With the notation of the preceding problem, let #p(f) = P(X (ft) = & | X (0) = 0), and suppose the chain is reversible in equilibrium (see Problem (6.15.16)). Show that #g(21} = Di (19/7; 4; (r*, and deduce that ug(f) decreases to mg asf —> 20. 3%, Perturbing a Poisson process. Let [ be the set of points in a Poisson process on R@ with constant intensity 4. Each point is displaced, where the displacements are independent and identically distributed. Show that the resulting point process is a Poisson process with intensity a. 

8] 

[6.15.40]-[6.15.46} Exercises 

Markov chains 

40. Perturbations continued. Suppose for convenience in Problem (6.15.39) that the displacements have a continuous distribution function and finite mean, and that d = 1. Suppose also that you are at the origin originally, and you move to a in the perturbed process. Let 1p be the number of points formerly on your left that are now on your right, and Ry, the number of points formerly on your right that are now on your left. Show that E{Lp) = E(R;,) if and only if a = yw where y is the mean displacement of a particle. Deduce that if cars enter the start of a long road at the instants of a Poisson process, having independent identically distributed velocities, then, if you travel at the average speed, in the long run the rate at which you are overtaken by other cars equals the rate at which you overtake other cars. 41, Ants enter a kitchen at the instants of a Poisson process N of rate 4; they each visit the pantry and then the sink, and leave. The rth ant spends time X, in the pantry and Y, in the sink (and X, + ¥, in the kitchen altogether), where the vectors V, = (X,, Y,) and V, are independent for r ~ s. At time t = O the kitchen is free of ants. Find the joint distribution of the numbers A(r) of ants in the pantry and 8&(r) of ants in the sink at time t. Now suppose the ants arrive in puirs at the times of the Poisson process, but then separate to behave independently as above. Find the joint distribution of the numbers of ants in the two locations. 

42. Let {X, : r = 1} be independent exponential random variables with parameter A, and set S,, = Sr Xr. Show that: 

- (a) Yp = §&/Sp, 1 <= k <n — 1, have the same distribution as the order statistics of independent variables {Uy 1 < & < n — 1} which are uniformly distmbuted on (0, 1), 

- (b) Zp = Xz/Sy, 1 < & < x, have the same joint distribution as the coordinates of a point {U,..., U,) chosen uniformly at random on the simplex re uy = 1l,u, > Oforall r. 

- 43, Let X be a discrete-time Markov chain with a finite number of states and transition matrix P = (pj;) where pj; > 0 for all /, 7. Show that there exists 4 € (0, 1) such that |pj;(n) — 2j| < a", where z is the stationary distribution. 

44, Under the conditions of Problem (6.15.43), let V;(#) = ar ?{x,=i) be the number ofvisits of the chain to / before time 2. Show that E (|v, — 2 >0 asa x. Show further that, if f is any bounded function on the state space, then 

E Fi1” witoLes1 ; fiom 2 > 0. r=(0 re$ 45. Conditional entropy. Let A and B = (Bo, Bi,..., Bz) be a discrete random variable and vector, respectively. The conditional entropy of A with respect to B is defined as H(A | B) = E(E{- log f(A | B) | B}) where f(a |b} = P(A = a | B = b). LetX be an apenodic Markov chain on a finite state space. Show that H(Xn+ | Xo. xX) .2 Xn) = A(Xyja1 | Xn), and that H(Xns1 | Xn)> —S om SY pij log pi asin—> OO, i j 

if X is aperiodic with a unique stationary distribution x. 

46. Coupling. Let X and Y be independent persistent birthaicath processes with the same parameters (and no explosions). It is not assumed that Xg = Yq. Show that: 

82 

Exercises [6.15.47]-{6.15.49] 

## Problems 

(a) for any A CR, |P(X; € A) — PU, € A)| @ Oast > ~m, (b) if P(Xg <= ¥o) = 1, then E[g(X;)] < E[g(¥,)] for any increasing function g. 

47, Resources. The number of birds in a wood at time f is a continuous-time Markov process X. Food resources impose the constraint 0 < X(t) < x. Competition entails that the transition probabilities obey 

Pk k+1(h) = Ata — kh + Of), Pk k—-1{h) = kh + off). 

Find E(s* Oy together with the mean and variance of X(t), when X(Q) = r. What happens as t—+ ow? 

48. Parrando’s paradox. A counter performs an irreducible random walk on the vertices 0, 1, 2 of the triangle in the figure beneath, with transition matrix 

**==> picture [75 x 31] intentionally omitted <==**

**----- Start of picture text -----**<br>
0 Po 4<br>P=(|q O py<br>P2920<br>**----- End of picture text -----**<br>


where p; + g; = | for all ?. Show that the stationary distribution w has 

**==> picture [124 x 122] intentionally omitted <==**

**----- Start of picture text -----**<br>
x _= > 1 @2P1<br>3 -4iPo 92P1  qoP2<br>zr, 772.<br>1<br>0 2<br>**----- End of picture text -----**<br>


with corresponding formulae for zr, 772. 

Suppose that you gain one pescta for cach clockwise step of the walk, and you lose one peseta for each anticlockwise step. Show that, in equilibrium, the mcan yield per step is 

32 poP1P2— POP1~ PiP2 P2PO0+ Ppo+ Pit P2-3) y = 0p, - Ox = 3 . ; —41P0 92Pl GP2 

   - Consider now three cases of this process: 

- A. Wehave pj = -aforeach:, where a > 0. Show that the mean yield per step satisfics ys < 0. B. We have that pg = b —a,pjp=Mm= ; — a, where a > 0. Show that yg < 0 for sufficiently small a. 

- C. At each step the counter is equally likely to move according to the transition probabilities of case A or case B, the choice being made independently at every step. Show that, in this case, Po = i -—a,pj=p2= 2 —a. Show that yo > 0 for sufficiently small a. 

- The fact that two systematically unfavourable games may be combined to make a favourable game is called Parrando’s paradox. Such bets are not available in casinos. 

49. Cars arrive at the beginning of a long road in a Poisson stream ofrate 4 from time = 0 onwards. A car has a fixed velocity V > O which is a random variable. The velocities of cars are independent and identically distributed, and independent of the arrival process. Cars can overtake cach other freely. Show that the numberofcars on the first x miles of the road at time ¢ has the Poisson distribution with parameter AZ[V—~! min{x, Vs}). 

83 

|6.15.50]-[6.15.51] Exercises 

Markov chains 

50. Events occur at the times of a Poisson process with intensity 4, and you are offered a bet based on the process. Let tr > 0. You are required to say the word ‘now’ immediately after the event which you think will be the last te occur prior te time ¢. You win if you succeed, otherwise you lose. If no events occur before ¢ you lose. If you have not selected an event before time s you lose. 

Consider the strategy in which you choose the first event to occur after a specified time s, where Ons <8. 

{a} Calculate an expression for the probability that you win using this strategy. 

- (b) Which value of s maximizes this probability? (c) If Ae > 1, show that the probability that you win using this value of s is e7!. 

$1. Anew Oxbridge professor wishes to buy a house, and can afford to spend up to one million pounds. Declining the services of conventional estate agents, she consults her fayounte internet property page on which houses are announced at the times of a Poisson process with intensity 4 per day. House prices may be assumed to be independent random variables which are uniformly distributed over the interval (800,000, 2,000,000). She decides to view every affordable property announced during the next 30 days. The time spent viewing any given properly is uniformly distributed over the range (1, 2) hours. What is the moment generating function of the total time spent viewing houses’ 

84 

## Convergence of random variables 

## 7.1 Exercises. Introduction 

1, Letr > 1, and define ||X||, = {E| xX" |}, Show that: (a) |cXlr = le] - |Xllr fore € B, (b) |X +¥ llr < Xl + IPI. (c) ||X|p = Oif and only if P(¥ = 0) = 1. This amounts to saying that || - ||, ig a norm on the set of equivalence classes of random variables on a given probability space with finite rth moment, the equivalence relation being given by X ~ ¥ if and only if P(X = Y)=1. 

2. Define (X, ¥} = E(XY) for random vanables X and Y having finite variance, and define || || = JX, X}. Show that: (a) (@X +hY, Z} =alX, Z) 4+ bY, Z), (b) |X + YI? + 1X — YI? = 2X? + 1¥|1), the parallelogram property, (c) if (Xj, Xj) =O for alli # j then 

**==> picture [90 x 28] intentionally omitted <==**

**----- Start of picture text -----**<br>
I; A [2 n<br>[| = Sox.<br>‘isl i=l<br>**----- End of picture text -----**<br>


3. Lete > O& Let g,A : [0,1] > KR, and define 4, (2,hk) = ips dx where EF = {uv € [0,1]: |e(u) — ACx)| > ¢}. Show that ¢, does not satisfy the triangle inequality. 4. Lévy metric. For two distribution functions F and G, let d(F, G) = inf {é >O:F(x—6) 8 =< G(x) = Fx +4)+8 forall x eR}. 

Show that d is a metric on the space of distribution functions. §. Find random variables X, X 1, X3,... such that E(|X» — X|*) — Oasn > ov, bt E[X,| = co for all #. 

## 7.2 Exercises. Modes of convergence 

- 1, (a) Suppose X, > X wherer > 1. Show that E|X/,| > =|X"|. {b) Suppose X, BN X. Show that S(X,) > ECX). Is the converse true? (c) Suppose X, > X. Show that var(X,,) > var(X). 

85 

[7.2.2]-[7.3.3] Exercises 

Convergence uf random variables 

## 2. Dominated convergence. Suppose |X,| < Z foralln, where E(Z) < oo. Prove that if X, 4, X then Xy, nN xX. 

3. Give a rigorous proof that 2(X¥) = 2(X)2(Y) for any pair X, ¥ of independent non-negative random variables on (2, ¥,F) with finite means. [Hint: Fork > 0, > 1, define X, = k/na if k/n < X < (k + 1)/n, and similarly for Y,. Show that X, and Y, are independent, and X, < X, and ¥, < ¥. Deduce that EX, — =X and EY, — EY, and also E(X,, ¥,) — E(XY).] 

4, Show that convergence in distribution is equivalent to convergence with respect to the Lévy metric of Exercise (7.1.4). 

- §. (a) Suppose that X», = X and Y, Le c, where c is aconstant. Show that X» ¥p eA eX, and that Xn/Yn > X/cific #0. 

- {b) Suppose that X, 2 0 and ¥,, A Y, and let g: 2 —> I be such that g(x, y) is a continuous function of y for all x, and g{x, y) is continuous at x = 0 for all y. Show that g(Xp, Yn) Ls, (0, Y). 

- [These results are sometimes referred to as ‘Slutsky’s theorem({s)’.] 

6. Let X,,X2,... be random variables on the probability space (Q, ¥,P). Show that the set A ={w € Q: the sequence X,,{) converges} is an event (that is, lies in ¥), and that there exists a random variable X {that is, an #-measurable function X¥ : Q — R) such that X,(w) > X(w) for Wea. 7. Let {X,} be a sequence of random variables, and let {ey} be a sequence of reals converging to the limit c. For convergence almost surely, in rth mean, in probability, and in distribution, show that the convergence of X, to X entails the convergence of c,X, tocX. 

8. Let {X,]} be a sequence of independent random variables which converges in probability to the limit ¥. Show that X is almost surely constant. 

9. Convergence in total variation. The scquence of discrete random variables X,, with mass functions fy, is said to converge in total variation 1o X with mass function f if 

Sol fale) — fQ)| 20 as 2 oo. xX Suppose X, — X in total variation, and u : R — R is bounded. Show that E(u(X,)) > E(e(X)). 10. Let {X, : r = 1} be independent Poisson variables with respective parameters {A, : r > 1}. Show that 5~P°, X, converges or diverges almost surely according as 5“7°; 4, converges or diverges. 

## 7.3 Exercises. Some ancillary results 

1. {a) Suppose that X,, 4 X. Show that {X,,} is Cauchy cunvergent in probability in that, for all e > 0, P(|\X_, — Xm| > €) ~ O0asn,m > co. In what sense is the converse true? 

(b) Let {X,} and {¥,} be sequences of random variables such that the pairs (X;, X;) and (¥;, ¥;) have the same distributions for all i, j. If X, 4 X, show that ¥, converges in probability to some limit ¥ having the same distribution as X. 

2. Show that the probability that infinitely many of the events {A, : 2 > 1} occur satisfies P(A, 1.0.) > lim Supy. 5.49 P(An). 3. Let {S, : #4 > 0} be a simple random walk which moves to the right with probability p at each Step, and suppose that Sg = 0. Write X, = Sy, — S,_}. 

86 

Some ancillary results 

Exercises [7.3.4]-[7.3.10] 

(a) Show that (S» = 0 1.0.} is not a tail event of the sequence {X,)}. (b) Show that P(S, = 01.0.) = Oif p 4 4. (c) Let T, = Sy/./n, and show that 

{liminfLtn X22) 7 < —x}1 {limnoo supT > x} is a tail event of the sequence {X,,}, for all x > 0, and deduce directly that P(S, = Oi.o.) = 1 if p=}. 

4, Hewitt-Savage zero—one law. Let X,, X2,... be independent identically distributed random variables. The event A, defined in terms of the Xp, is called exchangeable if A is invariant under finite permutations of the coordinates, which is 1o say that its indicator function f, satisfies Fa(X1, X2,-0-5 Xn) = FAX, Xing ees Xigs Xnti,---) for all 2 > | and all permutations (ij,i2,...,8,) of (1, 2,...,#). Show that all exchangeable events A are such that cither P(A) = 0 or P(A} = 1. 5. Returning to the simple random walk S of Excrcise (3), show that {5,, = 0 i.o.} is an exchangeable event with respect to the steps of the walk, and deduce from the Hewitt-Savage zero—one law that it has probability either 0 or 1. 6. Weierstrass’s approximation theorem. Let f : [0,1] — R be a continuous function, and let Sn be a random variable having the binomial distribution with parameters nr and x. Using the formula E(Z) = E(ZI4) + E(Zi gc) with Z = f(x) - f(r! Sp) and A = {ln7!S, —x| > 8}, show that lim sup ||f(x)— . ftk/n) ny x*(1—x)""*|ik k =0. 

You have proved Weierstrass’s approximation theorem, which states that every continuous function on {0, 1] may be approximated by a polynomial uniformly over the interval. 7. Complete convergence. A sequence X;, X2,... of random variables is said to be completely convergent to X if S2PUXn— X| >€)< 90 foralle > 0. a 

Show that, for sequences of independent variables, complete convergence is equivalent to a.s. convergence, Find a sequence of (dependent) random yanables which converges a.s. but not completely. 8 Let X1, X2,... be independent identically distributed random variables with common mean jz and finite variance. Show that -l Rr (3) l<icjsnSs XiX;—> w2 as nh > oc. 

9. Let {X,: 2 > 1} be independent and exponentially distnbuted with parameter 1. Show that X » (imnooo sup logn=. = \) =1. 

16. Let (Xm: > 1} be independent N(O, |) random vanables. Show that: @) P{ limsup — = V2} = 1, a) ( pa. JlognIXnl ) 

87 

[7.3.11]{7.5.1] Exercises 

Convergence of random variables 

> (b) P(Xn > an io.). = { 01 ififif Den>, P(XP(X,P(X >> an)an) =m.< oO, 11. Construct an example to show that the convergence in distribution of X, to X does not imply the convergence of the unique medians of the sequence Xn. 12. (i) Let {X> : r = 1} be independent, non-negative and identically distributed with infinite mean. Show that lim sup,_,., X,/r = oo almost surely. (ii) Let {X,} be a stationary Markov chain on the positive integers with transition probabilities 

**==> picture [116 x 41] intentionally omitted <==**

(a) Find the stationary distribution of the chain, and show that it has infinite mean. (b) Show that lim sup,_.... Xr/r < | almost surely. 13, Let {X, : 1 <r < n} be independent and identically distibuted with mean y and finite variance o?. LetX =n7! yor, X-. Show that 

**==> picture [122 x 32] intentionally omitted <==**

**----- Start of picture text -----**<br>
. oo ere<br>yo - w/. do (% - XP<br>r=) r=]<br>**----- End of picture text -----**<br>


converges in distribution to the N{O, 1) distribution as n — ov. 

## 7.4 Exercise. Laws of large numbers 

1. Let X2, X3,... be independent random variables such that 

P(X, =n) = P(X, = —2) = ——.,,1 P(X, = 0) = 1 - ——_.1 2n log n nloga 

Show that this sequence obeys the weak law but not the strong law, in the sense that n—! re. 6 converges to 0 in probability but not almost surely. 2. Construct a sequence (X; : r > 1} of independent random variables with zero mean such that n-' yo" X, + —ow almost surely, as n — oc. 3, Let N be a spatial Poisson process with constant intensity 4 in R®, where d > 2. Let S be the ball of radius r centred at zero. Show that N(5)/|S| — 4 almost surely as r — oo, where |S| is the volume of the ball. 

## 7.5 Exercises. 

## The strong law 

1, Entropy. The interval [0, 1} is partitioned into ” disjoint sub-intervals with lengths p), p2...., Pn, and the entropy of this partition is defined to be 

i A= —S> pj log pj. i=! 

88 

Martingales 

Exercises [7.5.2]-[7.7.4] 

Let X1, X¥o,... be independent random variables having the uniform distribution on [0, 1], and let Zm (i) be the number of the X1, X3,..., Xm which lie in the ith interval of the partition above. Show that 

7 Ry = IJ p;,™Z {i} i=1 satisfies m—! log Ry, > —A almost surely as wt > 20, 2. Recurrent events. Catastrophes occuratthe times 7, , T2,... where 77 = X,+X24+--:+X; and the X; are independent identically distributed positive random variables. Let N(t} = max{z : T, = t} be the number of catastrophes which have occurred by time r. Prove that if E(X|) < oo then N@) > oo and NGtj}/t + 1/E(X)) ast + oo, almost surely. 3. Random walk. Let X¥,, X¥2,... be independent identically distributed random variables taking values in the integers Z and having a finite mean. Show that the Markov chain S = {S,} given by Sn = So} X; is transient if E(X1) 4 0. 

## 7.6 Exercise. Law of the iterated logarithm 

1. A function @(x) is said to belong to the ‘upper class’ if, in the notation of this section, P(S, > $(n)./n io.) = 0. A consequence of the law of the iterated logarithm is that ./o log logx is in the upper class for all w > 2, Use the first Borel-Cantelli lemma to prove the much weaker fact that (+) = «fe log is in the upper class for all a > 2, in the special case when the X; are independent N(O, 1) variables. 

## 7.7 Exercises. Martingales 

1. Let X),X%2,... be random variables such that the partial sums 5, = X) + X2+---4+ Xa determine a martingale. Show that E(X;X;) = Oifi #4 j. 2. Let Z, be the size of the mth generation of a branching process with immigration, in which the family sizes have mean ye (5 L) and the mean number of immigrants in each generation is m. Suppose that E(7%p) < 20, and show that 

**==> picture [25 x 24] intentionally omitted <==**

is a martingale with respect to a suitable sequence of random variables. 

3. Let Xg, X,, X2,... be asequence of random variables with finite means and satisfying E(X,41 | Xo, Xq1,..-,Xn} =aX, + bX,_| fora > 1, whereO < a,b < landa +6 =1. Finda valucofe for which Sy = aX, + X,~-1, 2 = 1, defines a martingale with respect to the sequence X. 4, Let X, be the net profit to the gambler of betting a unit stake on the ath play in a casino; the X, may be dependent, but the game is fair in the sense that E(Xy4) |X), X%2,...., Xa) = 0 for all n. The gambler stakes Y on the first play, and thercafter stakes f,,(X |, Xo....,X9) om the (4 + Ith play, where f|, /2,... are given functions. Show that her profit after » plays is 

**==> picture [142 x 27] intentionally omitted <==**

where fo = ¥. Show further that the sequence 4 = {5,} satisfies the martingale condition X(S,,.1 | X1,X9,....Xn) = Sy. a = 1, 1f ¥ is assumed to be known throughout. 

89 

[7.8.1]-[7.9.5] Exercises 

Convergence of random variables 

## 7.8 Exercises. Martingale convergence theorem 

1. Kolmogorov’s equality. Let X,, X2,... be independent random yanables with zero means and finite variances, and let $4 = 4; + X2+---+X,. Use the Docb-Kolmogorov inequality to show that EF ( max | i>]3; ——<= =z1 #vantXjp fiore > 0. j=l 2, Let X|,X2,... be independent random variables such that >7,, a? var(Xy} < oo. Use Kolmogorov’s inequality to prove that 

Ht . >[SY] x; — E(X?) as, asa > oO, i=l ; for some finite random variable ¥, and deduce that 

**==> picture [152 x 27] intentionally omitted <==**

(You may find Kronecker’s lemma to be useful: if (ay) and (#_) are real sequences with by, f oo and 33, a/b; < ov, then 57! aan a; + Oasa > oo.) 3, Let 5 be a martingale with respect to X, such that 2(S2) < K < cooforsome K € R. Suppose that var(S,}) — Oas a — oc, and prove that 5 = limyoo Sp exists and is constant almost surely. 

## 7.9 Exercises. Prediction and conditional expectation 

1. Let F be uniformly distributed on [—1, 1] and Jet X¥ = ¥?. (a} Find the best predictor of X¥ given Y, and of ¥ given X. (bh) Find the best linear predictor of X given ¥, and of ¥ given X. 2. Let the pair (X, ¥) have a general bivariate normal distribution. Find E(¥ | X). 

3. Let X|, X2,..., Xn be random variables with zero means and covariance matrix V = (u;;), and let ¥ have finite second moment. Find the linear function # of the X; which minimizes the mean squared error ={(¥ — ACX1,..., ¥n))7}. 4. Verify the following properties of conditional expectation. You may assume that the relevant expectations exist. (i) EXE(Y | $)} = ECY). Gi} E(@Y + BZ | $) =e@X(Y | 91+ BE(Z | 9) fora,B € RB. Gi) EY 19) =O" ¥ =0. (iv) ECY | Qj = E{ My | Fe} | g } if9 cH. (v) ECY | 9) = 2(¥) if ¥ is independent of fg for every G € 4. (vi) Jensen’s inequality. g{E(¥ | 43} < E{g(¥) | 4} for all convex functions g. (vi) If ¥, =, ¥ and [¥,| < 4 as. where E(4) < oc, then E(Y, | $) 28, ECY | $). (Statements (i)(v1) are of course to be interpreted ‘almost surely’.) 5, LetX and ¥ have joint mass function f(x, y) = [x( + I}! forx = y = 1,2,.... Show that E(Y | X) = o¢ while S(¥) = ox. 

90 

Exercises [7.9.6]-[7.11.5] 

## Problems 

- 6 Let (2, ¥,P) be a probability space and let % be a sub-o-field of #. Let A be the space of g-measurable random variables with finite second moment. (a) Show that # is closed with respect to the norm || - ||2. (b) Let ¥ he a random variable satislying E(¥“) < oo, and show the equivalence of the following two statements for any Af € A: Gi) ={(¥ — M)Z} = O forall Z € H, 

- Gi) E{( — Aig} = Oforall G € g. 

## 7.10 Exercises. Uniform integrability 

1. Show that the sum (X, + Yn} of two uniformly integrable sequences (X,} and {¥,} gives a uniformly integrable sequence, 2. (a) Suppose that Xy y X where r > 1. Show that {|X,,|" : 2 > 1} is uniformly integrable, and deduce that 2(X},) > E(X") ifr is an integer. {b}) Conversely, suppose that {|X,|" : 4 = 1} is uniformly integrable where r > 1, and show that Xp > Xif Xp > X. 3. Let g : [0, 00) — [0, oo} be an increasing function satisfying g(x)/x + oo asx 3 oo. Show that the sequence {X,, :# > 1} is uniformly integrable if sup, E{g(|Xalj} < 9. 4. Let {Z,_ : ” = O} be the generation sizes of a branching process with Zy = 1, E(7,) = 1, var(Z)) 4 0. Show that {Z, : > O} is not uniformly integrable. 5, Pratt’s lemma, Suppose that Xp < Yq < Zn where X, +> X, ¥, 4» Y, and Z, > Z. If 2(X,) > E(X) and E(Z,) > E(Z), show that 2(¥,) > E(¥). 6 Let (X_ : 4 > 1} he a sequence of variables satisfying E(sup, |Xn|} < 00. Show that (%,} 15 uniformly integrable. 

## 7.11 Problems 

1. Let X, have density function 

Hl fats)x) = —.>, a>. m(] +n2x*) 

With respect to which modes of convergence does X, converge as nm —> 00? 

2. (i) Suppose that X, “5s X and ¥, Ss ¥, and show that Xy + Y_x “3 X + ¥. Show that the corresponding result holds for convergence in rth mean and in probability, but not in distribution. 

- (ii) Show that if X, ~S3 X and ¥, 3 ¥ then X,,¥, ~S+ XY. Does the corresponding result hold for the other modes of convergence? 

- 3. Letg:R — R be continuous. Show that g(X,) —> @(X) if X, 7» X. 4, Let ¥, ¥o,... be independent identically distributed variables, each of which can take any value in {0, 1,..., 9} with equal probability b- Let X, = 3°7_, % 10. Show by the use of characteristic functions that X,, convergesin distribution to the uniform distribution on [0, 1]. Deducethat X, aS y for some ¥ which is uniformly distributed on [0, 1]. 

5, Let V(t) be a Poisson process with constant intensity on R. 

91 

[7.11.6]-[7.11.13] Exercises 

Convergence of random variables 

- (a) Find the covariance of N(s) and V(t). {b) Show that V is continuous in mean square, which is to say that E({N(@ +A) - Nl) > Oas hoo. 

- (c) Prove that V is continuous in probability, which is to say that PING +A)—N(t}| > €) — Jas hk — 0, for alle > 0. 

- (d) Show that V is differentiable in probability but not in mean square. 6. Prove thatn—! yr =‘, 0 whenever the X; are independent identically distributed variables with zero means and such that F(X) <M. 7. Show that X,, 2S, ¥ whenever x, EUXn — XI") < 00 for some r > 0. 8. Show that if X, © X then aX, +6 Dax + & for any real a and 6. 

- 9, If X has zero mean and variance o”, show that 

**==> picture [11 x 10] intentionally omitted <==**

10. Show that x, a 0 if and only if 

=| ——}-—0 asa oo. - ( 1+|Xal[Xn| } 

11. The sequence {X,} is said to be mean-square Cauchy convergent if E{(Xn — Xm)"} > O as ma oo, Show that {X,} converges in mean square to some limit X if and only if it is mean-square Cauchy convergent. Does the corresponding result hold for the other modes of convergence? 12. Suppose that {X,}is a sequence of uncorrelated variables with zero means and uniformly bounded variances. Show that nn! 37%, X; 5 0. 

13. Let X), X2,... be independent identically distributed random variables with the cormmon distribution function F, and suppose that F(x) < 1 for all x. Let My, = max{X), X%2,..., Xp} and suppose that there exists a strictly increasing unbounded positive sequence ay), @3,... such that P(M,/an, <x) — H(x) for some distribution function #. Let us assume that H is continuous with 0 < A(1) < 1; substantially weaker conditions suffice but introduce extra difficulties. {a) Show that a[1 — F(a,x)] ~ —log W(x) as a — 20 and deduce that 

- (b}) Deduce thatifx > 0 

**==> picture [141 x 65] intentionally omitted <==**

(c) Set x = x 1x2 and make the substitution 

**==> picture [67 x 23] intentionally omitted <==**

**==> picture [241 x 41] intentionally omitted <==**

92 

Exercises [£7.11.14]-[7.11.19] 

## Problems 

for some non-negative constants a and f. You have shown that H is the distribution function of ¥~!, where ¥ has a Weibull distribution. 14, Let X), X2,..., Xp be independent and identically distributed random variables with the Cauchy distribution. Show that M@, = max{X,, X2,..., X,} is such that 7 M,,/n converges in distribution, the limiting distribution function being given by H(x) = e~!/* if x > 0. 15. Let X1, X2,... be independent and identically distributed random variables whose common characteristic function @ satisfies @’(0) = i. Show that n—! Vie 1X; A A. 16. Total variation distance. The tetal variation distance dpy(X , Y} between two random variables X and Y is defined by 

dty(X,¥)= sup |E(u(X)) — E(e(¥))| 4: l|elloo=1 where the supremum is over all {measurable) functions « : R — R such that ||x|loo = sup, |u(x)] satisfies ||# loo = L. (a) If X and ¥ are discrete with respective masses f;, and g, at the points x,, show that 

**==> picture [230 x 21] intentionally omitted <==**

**==> picture [322 x 44] intentionally omitted <==**

(c) Show that dpy({X,, X) — 0 implies that X, — X in distribution, but that the converse is false. {d) Maximal coupling. Show that P(X + Y) > sapvi(X, Y), and that there exists a pair X’, ¥’ having the same marginals for which equality holds. (e) If X;, Y; are independent random variables, show that 

**==> picture [155 x 28] intentionally omitted <==**

**----- Start of picture text -----**<br>
dry (>n >"a  r) < Son  drv%, %)-<br>i=l i=l i=1<br>**----- End of picture text -----**<br>


17. Let g : KR — BR be bounded and continuous. Show that % rk atk n : : k=0 ome > ga) asn > ow. 

18. Let X,, and Y,, be independent random variables having the Poisson distribution with parameters n and m, respectively. Show that (Xn —n) — Ym —m) D SS:JAXn + ¥m > N0701)1 asm,nm > oc. 

19. (a) Suppose that X;, X2,... is asequence of random variables, cach having a normal distribution, and such that Xp z X. Show that X has a normal distribution, possibly degenerate. (b) For each » > 1, let (Xn, Ya) bea pair of random variables haying a bivariate normal distribution. Suppose that X» 4, X and Yy 4, Y, and show that the pair (X, Y) has a bivariate normal distribution. 

93 

[7.11.20]-[7.11.26] Exercises 

Convergence of random variables 

2), Let X1,.X%9,... be random variables satisfying var(X,) < c¢ for all # and some constant c. Show that the sequence obeys the weak law, in the sense that a7! SU1(X; — EX;) converges in probability to 0, if the correlation coefficients satisfy either of the following: (i) o(X;, Xj) = Ofor alli ¥ 7, (ii) o{X;, Xj) > Oas |i — j| + 00. 21. Let X), X2,... be independent random variables with common density function 0 if |x| < 2, Pay 6 nya, x* log |x| 

where c is a constant. Show that the X; have no mean, but no! yy x: = Oasn — oo. Show that convergence does not take place almost surely. 

22. Let X,, be the Euclidean distance between two points chosen independently and uniformly from the n-dimensional unit cube. Show that 2(X,)/./n 3 1/6 asin > oo. 23, Let X|,42,... be independent random variables having the uniform distribution on [—1, 1]. Show that n 00. P ([S-x"i=1 > ine] > i as[A] 

24, Let X;, X2,... be independent random variables, each X; having mass function given by 

l P(X,(Xx == &)&) == PUA,PUM, = -k) } = —,aya 1 ! . 

Show that Uf, = 377 X; satisfies U,//n 2» AN(O, 1) but var(U,/./n) + 2 asin — 00, 25, Let X¥|,X2,... be random variables, and let ¥|, No,... be random variables taking values in the positive integers such that Vz an oc as k — oo. Show that: (i) if Xp, Ls X and the X, are independent of the My, then X y, ms X ask > ow, Gi) if Xn © X then Xy, X ask > 00, 26. Stirling’s formula. {a} Let a(k, 2} = nk fk —I}iforl =< & <a+1. Use the fact that ]—x =< e~* ifx > Oto show that an RM) 10M ite > 0. a(at lia) 

(b) Let ¥|, %o,... be independent Poisson variables with parameter 1, and let S$, = X) +:--+ Xp. Define the function g: R > EB by 

**==> picture [237 x 40] intentionally omitted <==**

**==> picture [205 x 43] intentionally omitted <==**

Problems 

Exercises [7.11.27]-[7.11.33] 

where kK = |Mn'/2]. Now use the central limit theorem and (a) above, to deduce Stirling’s formula: nie” —_-= 7 1 ast > oc. n"+2 Jon 

27. A bag contains red and grecn balls. A ball is drawn from the bag, its colour noted, and then it is returned to the hag together with a new hall of the same colour. Initially the bag contained one ball of each colour. If R,, denotes the number of red balls in the bag after n additions, show that Sn = Ry/(n + 2) is a martingale. Deduce that the ratio of red to grecn balls converges almost surely to some limit as nm > %. 

28. Anscombe’s theorem. Let {X; :i > 1} be independent identically distributed random variables with zero mean and finite positive variance o7, and let Sy = Yo} X;. Suppose that the integer-valued random process M(t} satisfies t7 1 Mit) uA € ast — oc, where @ is a positive constant. Show that Smoot Doyo.), and 2¥#O_aJ/M(t) 2 ° 0,1) ast> 0 , 

You should not assume that the process M is independent of the X;. 29. Kolmogorov’s inequality. [et X), X2,... be independent random yariables with zero means, and §, = X);+X2+---+Xp. Let M, = max ,<,<» |S,| and show that E(S2T4,) > c7P(Ag) where Ay = {My_1 <c < My} andc > 0. Deduce Kolmogorov’s inequality: E(S2 P (smnl<k<n sel > ¢) =,c ce>O0. 30. Let X,, X2,... be independent random variables with zcro means, and let S, = X, + X2+ --- + Xp. Using Kolmogorov’s inequality or the martingale convergence theorem, show that: (i) 3222) X; converges almost surely if 772, =(X2) < 00, (ii) if there exists an increasing real sequence (5,) such that b, — ox, and satisfying the inequality S72.) E(XZ)/bz < 00, then by! Po) Xy = Oasn > oo. 31, Estimating the transition matrix. The Markov chain Xg, X,,..., Xp has initial distribution fi = P(Xo = i) and transition matrix P. The leg-likefihood function a(P) is defined as A(P) = log( Fxq PX9.X| PX XQ" PX, -[ Xn ). Show that: {a) ACP) = log fxg + ey Ni; log pjj where N;; is the number of transitions from{ to /, {b) viewed as a function of the pj;, A(P) is maximal when p;; = pjj where p;; = Nij/30y Nik» {c) if X is irreducible and ergodic then Pij 3S pjj ASN NX, 32. Ergodic theorem in discrete time. [et X be an irreducible discrete-time Markoy chain, and let 4; be the mean recurrence time of state i. Let V;(m) = De Tx,=i} be the number of visits to i up ton — 1, and let f be any bounded function on §. Show that: {a} nl¥i(n) a4 uz! asin — oo, (b) if 2; < ov for all i, then 1 n-1 — FX > SIF @O/mi asin > 0. r=0 ieS 

33. Ergodic theorem in continuous time. [-etX be an irreducible persistent continuous-time Markov chain with generator G and finite mean recurrence times p2;. 

95 

(7.11.34]-[7.11.37] Exercises 

Convergence of random variables 

{a} Show that — Tex (sy=jp es —+ —— ast > 90; f Jo Hy 8} (b) deduce that the stationary distribution « satisfies 7; = 1/(j1j gj); ic) show that, if f 1s a bounded function on 5, 

1 f as. . —f f(X))ds = Som Ff) ast > oo. t Jo 7 

34. Tail equivalence. Suppose that the sequences [X, :n > l} and {¥, :” > |} are tail equivalent, which is to say that pean P(X, 4 ¥n) < oc. Show that: (a) S772) Xn and 3OF°| Yq, converge or diverge together, {b) aa (Xn — ¥n) converges almost surely, {c) if there exist arandom variable X and a sequence @, such that ay, ? oo and az! yor Xe ass X, then Ty as, —Soy 3 x, an r=! 

35. Three series theorem. Let {X, : 4 > 1} be independent random variables. Show that en An converges a.s. if, for some a > O, the following three series all converge: 

- (>) 7, var(Xa dx, |say)s (©) don 2 Xn Fx, <a}: [The converse holds also, but is harder to prove.] 

36. Let{X, : 4 > 1} be independent random variables with continuous common distribution function F, We call X; a record value for the sequence if X, > X, forl <r < k, and we write & for the indicator function of the event that X, i$ a record value. (a) Show that the random vanables 4; are independent. (hb) Show that Rm = S77.) fy satisfies Ry /logm “5. 1 asm > 00. 37. Random harmonic series. Let {X, : = 1} be a sequence of independent random variables with P(X, = 1) = P(X, = -I) = 1 Does the series 5°"_| X,-/r converge a.s, as 2 > 00? 

96 

## Random processes 

## 8.2 Exercises. Stationary processes 

1. Flip-flop. Let {X,,} be a Markov chain on the state space 5 = {0, 1} with transition matrix 

**==> picture [91 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
P= (5°l—«@ 175)isd ;<br>**----- End of picture text -----**<br>


where @ + 8 > O. Find: 

(a) the correlation p(Xm, Xm+n), and its limit as m — cc with a remaining fixed, (b) limpy+oo a7! $7") P(X, = 1). Under what condition is the process strongly stationary? 

2. Random telegraph. let {N(t) : ¢ = 0} be a Poisson process of intensity A, and let Ty be an independent random variable such that (7g = +1) = 4. Define T(t) = To(-1)%. Show that {7 (tf) : + = O} is stationary and find: (a) p(T(s),T(s +1)), (b) the mean and variance of X(t) = fh T(s)ds. 

3. Korolyuk—Khinchin theorem. An integer-valued counting process {N(z) : 1 > O} with N(O) = O is called crudely stationary if pg(s,t) = PCN(s +1) — N{s) = k)} depends only on the length r and not on the location s. It is called simpie if, almost surely, it has jump discontinuities of size 1 only. Show that, for a simple crudely stationary process N, lim;|g 11 P(N(t) > 0) = E(N()). 

## 8.3 Exercises. Renewal processes 

1. Let (f, : 2 = 1) bea probability distribution on the positive integers, and define a sequence (un i > 0) by up = 1 and uy, = S7P_) frun—r, n = 1. Explain why such a sequence is called a renewal sequence, and show that u is a renewal sequence if and only if there exists a Markoy chain U anda state s such that uw, = P(U, = s | Up = 5). 

2. Let {X; : ¢ = 1} be the inter-cvent times of a discrete renewal process on the integers. Show that the excess lifetime By, constitutes a Markov chain. Write down the transition probabilities of the sequence {8,} when reversed in equilibrium. Compare these with the transition probabilities of the chain {/ of your solution to Exercise (1). 3. Let (u, ia > 1) satisfy ug = | andu, = an frun—r form > 1, where (fp :7 > lisa non-negative sequence. Show that: {a) vy, = pup is a renewal sequence if p > 0 and ye eo" fh = 1, (b) asa > 00, p"u, converges to some constant c. 

97 

[8.3.4]-[8.4.5] Exercises 

Random processes 

**==> picture [368 x 68] intentionally omitted <==**

**----- Start of picture text -----**<br>
4. Events occur at the times of a discrete-time renewal process N (see Example (5.2.15)). Let uy be<br>the probability of an event at time #, with generating function t/(s), and let #'(s) be the probability<br>generating function of a typical inter-event time. Show that, if |s| < 1:<br>r=0Sewers! = Fixjll(sEO48 and Soz10  ( N@) +k] gf = UisSO"4 fork. > 0.<br>**----- End of picture text -----**<br>


- §. Prove Theorem (8.3.5): Poisson processes are the only renewal processes that are Markov chains. 

## 8.4 Exercises. Queues 

1. The two tellers in a bank each take an exponentially distributed time to deal with any customer; their parameters are A and yi respectively, You arnve to find exactly two customers present, each occupying a teller. 

- {a} You take a fancy toa randomly chosen teller, and queue for that teller to be frec; no later switching is permitted. Assuming any necessary independence, what is the probability p that you are the last of the three customers to leave the bank? 

- (b) If you choose to be served by the quicker teller, find p. 

- (c) Suppose you go to the teller wha becomes free first. Find p. 

2. Customers arrive at a desk according to a Poisson process of intensity 4. There is one clerk, and the service times are independent and exponentially distributed with parameter yz. At time O there is exactly one customer, currently in service. Show that the probability that the next customer arrives before time ¢ and finds the clerk busy is 

Age Hey A+ pe 

3. Vehicles pass a crossing at the instants of a Poisson process of intensity A; you need a gap of length at least 2 in order to cross. Let T be the first time at which you could succeed in crossing to the other side. Show that E(T) = (e@* — 1}/A, and find E(e??). Suppose there are two lanes to cross, carrying independent Poissonian traffic with respective rates 4and wt, Find the expected time to cross in the two cases when: (a) there is an island or refuge between the two lanes, {b} you must cross both in one go. Which is the greater? 

4. Customers arrive at the instants of a Poisson process of intensity 4, and the single server has exponential service times with parameter 4. An arriving customer who sees » customers present {including anyone in service) will join the queue with probability ( + 1)/(a + 2), otherwise leaving for ever. Under what condition is there a stationary distribution? Find the mean of the time spent in the queue {not including service time} by a customer who joins it when the queue is in equilibrium. What is the probability that an arrival joins the queue when in equilibrium? 

5. Customers enter a shop at the instants ofa Poisson process of rate 2. At the door, two representatives separately demonstrate a new corkscrew. This typically occupies the time of a customer and the representative for a period which is exponentially distributed with parameter 1, independently of arivals and other demonstrators. If both representatives are busy, customers pass directly into the shop. No customer passes a free representative without being stopped, and all customers leave by another door. If both representatives are free at time 0, show the probability that both are busy at time tis 52 — 2e77%3 4 is4e-% . 

98 

Problems 

Exercises [8.5.1]-[8.7.4] 

## 8.5 Exercises. The Wiener process 

1. Fora Wiener process W with W(0) = 0, show that 

**==> picture [221 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(W(s) > 0 Wu) >O)=24“4° Qn sin! s/st fors <? ,<br>**----- End of picture text -----**<br>


Calculate P(W(s) > 0, W(t) > 0, W(u) > 0) whens <1 <u. 

2. let W be a Wicner process. Show that, fors < s < u, the conditional distribution of W(t) given W({s) and W(x) is normal 

vy {@=OWO+e-W@)u—s , @-NE—s)u—s , 

Deduce that the conditional correlation between W(t) and W (uz), given W(s) and W(v), where s < t<u<v,is (v — #){t — s) (u —t)(u —s) 

3. For what values of @ and b is aW, + 6W) a standard Wiener process, where W) and W2 are independent standard Wiener processes? 

4. Show that a Wiener process W with variance parameter o” has finite quadratic variation, which is to say that 

**==> picture [219 x 31] intentionally omitted <==**

**----- Start of picture text -----**<br>
n-l<br>So {w(G + De/n) — wt/my OS 02 asa > oe.<br>j=0<br>**----- End of picture text -----**<br>


5, Let W be a Wiener process, Which of the following define Wiener processes? (a) —W@), (b) YFW(D, (ce) W221 — We). 

## 8.7 Problems 

1. Let {Z,} be a sequence of uncorrelated real-valued variables with zero means and unit variances, and define the ‘moving average’ 

, Yn, = S a; Zy—-i, i=0 

for constants ag, #),...,a@,. Show that ¥ is stationary and find its autocovariance function. 

2. Let {Z,} be a sequence of uncorrelated real-valued variables with zero means and unit vanances. Suppose that {¥,,} is an ‘autoregressive’ stationary sequence in that it satisfies ¥y» = @¥,_) + Zn, —oo < a < oo, for some real q@ satisfying |#| < 1. Show that Y has autocovariance function c(m) = all/(L — a). 3. Let {X,,} be a sequence of independent identically distributed Bernoulli variables, each taking values 0 and 1 with probabilities 1 — p and p respectively. Find the mass function of the renewal process N(¢) with intcrarrival times {X »}. 

4, Customers arrive in a shop in the manner of a Poisson process with parameter 4. There are infinitely many servers, and each service time is exponentially distributed with parameter 2. Show that the number Q(t) of waiting customers at time ¢ constitutes a birth-jeath process. Find its stationary distribution. 

99 

[8.7.5]-[8.7.7] Exercises 

Random processes 

5. Let X(t) = ¥ cos(@z) + Z sin(@t) where ¥ and Z are independent N(0, 1) random variables, and let X(t) = Recos{@r + V) where R and ¥ are independent. Find distributions for X and W such that the processes X and X have the same fdds. 

6. Bartleft’s theorem. Customers arrive at the entrance to a queueing system at the instants of an inhomogeneous Poisson process with rate function A(t). Their subsequent service histories are independent of each other, and a customer arriving at time s is in state A at time s +7 with probability p(s,1). Show that the number of customers in state A at time ¢ is Poisson with parameter fig Mu) plu, t —u)du. 

7. Ina Prague teashop (U MySaka), long since bankrupt, customers queue at the entrance for a blank bill. [n the shop there are separate counters for coffee, sweetcakes, pretzels, milk, drinks, and ice cream, and queues form at cach of these, At each service point the customers’ bills are marked appropriatcly, There is a restricted number WN of scats, and departing customers have to queue in order to pay their bills. If interarrival times and service times are exponentially distributed and the process is in equilibrium, find how much longer a greedy customer must wait if he insists on sitting down. Answers on a postcard to the authors, please. 

100 

## Stationary. processes 

## 9.1 Exercises. Introduction 

Ls Let...,2_ 1, Zg, 4], Z2,... be independent real random variables with means 0 and variances 1, and let aw, 8 € 2. Show that there exists a (weakly) stationary sequence {W,} satisfying W, = aW,-; + BWy-» + Za, nm = ...,—1,0,1,..., if the (possibly complex) zeros of the quadratic equation z* — az — 8 = O arc smaller than | in absolute value. 2. Let U be uniformly distributed on [0, 1] with binary expansion U/ = S772) X,2-1. Show that the sequence £0 . Vn= So Xign2?, 2&9, i=1 

is strongly stationary, and calculate its autocovariance function. 

3. Let ({X_ in =...,—1,0,1,...} be a stationary real sequence with mean 0 and autocovariance function c(#). (i) Show that the infinite series 377° Linz[laal][<][08.] 4 an X, converges almost surely, and in mean square, whenever (ii) Let oo Yn = So ayXntk, 8 =...,-1,0,1,... k=0) 

where ras, |@z| < oo. Find an expression for the autocovariance function cy of ¥, and show that 

oo dD leven] < 00. f=— OO 

4. Let X = (X, : 2 > O} bea discrete-time Markov chain with countable state space 5 and stationary distribution 2%, and suppose that Xy has distmbution #. Show that the sequence {f(¥,~) : a = QO} is strongly stationary for any function f «5S > R. 

## 9,2 Exercises. Linear prediction 

Ls Let X be a (weakly) stationary sequence with zero mean and autocovariance function ¢(m). (1) Find the best linear predictor xn+ Of X,41 given Xp. (ii) Find the best linear predictor xnx! Of Xy4) given Xy and X,_1. 

10] 

[9.2.2]-[9.4.2] Exercises 

Stationary processes 

- (iii) Find an expression for D = E{(X,.1 - X,+1)"4 — Ef{(4 ya. — Xpi1)*h and evaluate this expression when: (a) X, = cos(nl/) where ( is uniform on |—2, 7], (b) X is an autoregressive scheme with c(k} = a/*l where Jal < 1. 

2. Suppose |a| < 1. Does there exist a (weakly) stationary sequence {X, : —oc <a < oo} with zcro means and autocovariance function ] ifk = 9, oeaya) —* ite) =1 a2 7" 0 if |k| > 1, 

Assuming that such a sequence exists, find the best linear predictor Xn of X, given Xy_), X,—3,..-, and show that the mean squared error of prediction is (1 + a2)—!. Verify that (¥,} is {weakly stationary. 

## 9.3 Exercises. Autocovariances and spectra 

1. Let X, = Acos{#A) + Bsin(ma) where A and B are uncorrelated random variables with zero means and unit variances. Show that X is stationary with a spectrum containing exactly one point. 2, Let U be uniformly distributed on (—2, 7), and let V be independent of {/ with distribution function F. Show that X, = e/U—VY") defines a stationary (complex) sequence with spectral distribution function F. 

3. Find the autocorrelation function of the stationary process {X(t} : —oo <1 < 00} whose spectral density function is: () NOD, Gi) f@) = 4eFl, wx en. 4. Let X,, X9,... beareal-valued stationary sequence with zero means and autocovariance function c(m). Show that var( ig2 - x; ] = c(0) | @si **n** (n/2)e \? d F(a) ne t—ar] \esin(A/2) where F is the spectral distribution function. Deduce that no! Y= Xj 5, 0 if and only if £(0) — F(O—) = 0, and show that 1 n—1 c(OF(O) — FO-)} = lim. — Y7eJ). j=O 

## 9.4 Exercises. Stochastic integration and the spectral representation 

1. Let S be the spectral process of a stationary process X with zero mean and unit variance. Show that the increments of 5 have zero means. 

2. Moving average representation. Let X be a discrete-time stationary process having zero means, continuous strictly positive speciral density function f, and with spectral process $. Let 

**==> picture [118 x 45] intentionally omitted <==**

Gaussian processes 

Exercises [9.4.3]-[9.6.2] 

Show that ..., ¥_1, ¥o, ¥),... 18 a sequence of uncorrelated random variables with zero means and unit variances. Show that X,, may be represented as a moving average X;, = ype oo 4 ¥n—; where the a; are constants satisfying Vanf= >> ajet* fora e (-m, 7]. i= 

3. Gaussian process. Let X be a discrete-time stationary sequence with zero mean and unit variance, and whose fdds are of the multivariate-normal type. Show that the spectral process of X has independent increments having normal distributions. 

## 9.5 Exercises. The ergodic theorem 

1. Let T = {I,2,...} and let £ be the set of invariant events of (R?,8"), Show that J is a o-field, 2. Assume that ¥1, Xa,... is a stationary sequence with autocovariance function e(#). Show that iZ eae (0) var[ — X; |= -5 ci)—GE) —. i=1 = eufeli=o eos Assuming that j~! ar c(i) > o7 as j > 00, show that 

**==> picture [144 x 28] intentionally omitted <==**

3. Let X|, X%9,... be independent identically distributed random variables with zero mean and unit variance. Let 

**==> picture [110 x 27] intentionally omitted <==**

**----- Start of picture text -----**<br>
tea)<br>Y= Sl a:Xnqi form >|<br>i=0<br>**----- End of picture text -----**<br>


where the a; are constants satisfying -; ot? < 90. Use the martingale convergence theorem to show that the above summation converges almost surely and in mean square. Prove that n—! Sy Fi 2 0 a.s. and in Mean, a8 # — 0. 

## 9.6 Exercises. Gaussian processes 

1. Show that the function c(s, t} = min{s, t} is positive definite. That is, show that 

**==> picture [84 x 28] intentionally omitted <==**

**----- Start of picture text -----**<br>
nn<br>Ss elt, )2j2, > O<br>Fk=1<br>**----- End of picture text -----**<br>


for all O © 4) < t2 < +++ < f, and all complex numbers z), 22,...,Z» at least one of which is non-zero. 2. Let X1, Xo,... be a stationary Gaussian sequence with zero means and unit variances which satisfies the Markov property. Find the spectral density function of the sequence in terms of the constant ¢ = cov(X,, Xa). 

103 

[9.6.3]-[9.7.7] 

Exercises 

Stationary processes 

3. Show that a Gaussian process is strongly stationary if and only if it is weakly stationary. 4. Let X bea stationary Gaussian process with zero mean, unit variance, and autocovariance function c(t}. Find the autocovariance functions of the processes X* = {Xtp?2 : -co <t < oa} and. X3 = {X@)3: 00 <1 < oo}. 

## 9.7 Problems 

1 Let...,¥%_1, Xo, X1,... be uncorrelated random vanables with zero means and unit variances, and define Yn es : = Xn tad” pl Xp; for —co <n <x, i=! where a and #8 are constants satisfying |B] < Ll, |@ — «| < 1. Find the best linear predictor of ¥,.1 given the entire past Fy, ¥,—1,..-. 

2. Let {¥, 2 —oo < k < 00} bea stationary sequence with variance oF, and let 

**==> picture [148 x 28] intentionally omitted <==**

**----- Start of picture text -----**<br>
F<br>Xn = >> oY pk, —oO <M xx,<br>k=0<br>**----- End of picture text -----**<br>


where ag, @j,..., @ are constants. Show that X has spectral density function 

**==> picture [106 x 19] intentionally omitted <==**

where fy is the spectral density function of Y, ag = var{X)), and Gg(z) = yo> age. Calculate this spectral density explicitly in the case of ‘exponential smoothing’, when r = 0, ap = pk — jy), andO< 4 < 1. 

3. Suppose that Vout = @Y, + PY,_| 1s the best linear predictor of ¥Y,.) given the entire past Yn, ¥Yn—1,-.. of the stationary sequence {¥, : —oo < & < oo}. Find the spectral density function of the sequence. 4. Recurrent events (5.2.15). Meteorites fall from the sky at integer times T,, 7,... where 7, = Xi, +Xa+-+-+Xy. We assume that the X; are independent, X72, X3,... are identically distributed, and the distribution of X, is such that the probability that a meteorite falls at time n is constant for all x. Let ¥, be the indicator function of the event that a meteorite falls at time n. Show that [¥,} is stationary and find its spectral density function in terms of the characteristic function of X>. 

5. Let X = {X, i: 4 = 1} be given by X, = cos(al/) where L is uniformly distributed on [—7, 7]. Show that X is stationary but not strongly stationary. Find the autocortelation function of X and its spectral density function. 

6. (a) Let NV be a Poisson process with intensity 4, and leta > 0. Define X(t) = N(t +a) — Ni) for t > 0. Show that X is strongly stationary, and find its spectral density function. 

(b) Let W be a Wiener process and define ¥ = {X(t} :¢ > 1} by X¥@) = Wit) — WG — 1). Show that X is strongly stationary and find its autocovanance function. Find the spectral density function of X. 

7. Let 4), Z3,... be uncorrelated yaniables, each with zero mean and unit variance, (a) Define the moving average process X by X, = Zy + @2Z,_) where & is a constant. Find the spectral density function of X. 

104 

Exercises [9.7.8]-{9.7.16] 

## Problems 

{b) More generally, let ¥, = a0 o;Z,_;, where ag = 1 and a@),...,@, are constants. Find the spectral density function of Y. 8. Show that the complex-valued stationary process X = {X{t} : -—20 < 4 < oo} has a spectral density function which is bounded and uniformly continuous whenever its autocorrelation function g is continuous and satisfies {5° |p(t)ldt < 90. 9, Let X = [Xn :n > I) be stationary with constant mean ~ = E(X,) for all n, and such that cov(Xg, Xn) > Oasn —> 90. Showthat n7! i=l Xx; mare ph. 10. Deduce the strong law of large numbers from an appropnate ergodic theorem. 11. Let Q be a stationary measure on (R! Bl) where 7 = {1,2,...}. Show that Q is ergodic if and only if 

1[t] = > ¥; > EY) a.s. and in mean for all ¥ : RB? —> B for which E(Y) exists, where ¥; : RB? > Ris given by ¥;{x) = ¥ (rt? (x)). As usual, r is the natural shift operator on R! 12. The stationary measure Q on (RE BT) is Called strongly mixing if Q(ANt " B) > Q(A)Q(B) asn — oo, forall A, Be gi. as usual, T = {1,2,...} and t is the shift operator on R?. Show that every strongly mixing measure is ergodic. 13. Ergodic theorem. Let (2, ¥, P) be a probability space, and let T : 2 — Q be measurable and measure preserving (i.e., P(T~1A) = P(A) for all A € ¥). Let X : @ — BK be a random variable, and let X; be given by X;{w) = X(T'—!(w)). Show that {[n] - Sox; — EX | £) a.s. and in mean "ial 

where £ is the o-field of invariant cvents of T. If T is ergodic (in that P(A) cquals 0 or | whenever A is invariant), prove that E(X | £) = E(x) almost surely. 14. Consider the probability space (2, ¥, IP) where $2 = [Q, 1), Fis the set of Borel subsets, and is Lebesgue measure. Show that the shift T : 2 — Q defined by T(x) = 2x (mod 1) is measurable, measure preserving, and ergodic (in that (A) equals O or 1 if A = TT} A). Let X : Q@ — KR be the random variable given by the identity mapping X (w} = w. Show that the proportion of 1s, in the expansion of X to base 2, equals s almost surely. This is sometimes called ‘Borel’s normal number thecrem’. 15, Let g : R — 2 be periodic with period |, and uniformly continuous and integrable over [0, 1]. Define Z, = a(X + (n - Ice), n> 1, where X is uniform on [0, 1] and q is irrational. Show that, ash 3, ne~ig 4 f0 1 gluydu as. j=! 

16. Let X = {X(t}: t => 0} be a non-decreasing random process such that: (a) X(0) = 0, X takes values in the non-negative integers, (b) X has stationary independent increments, (c) the sample paths {X(t, @) : + = O} have only jump discontinuities of unit magnitude. Show that X is a Poisson process. 

105 

[9.7,17]-[9.7.22] Exercises 

Stationary processes 

17. Let X be a continuous-time process. Show that: {a) if X has stationary increments and m(t} = E(X (¢)) is a continuous function of rf, then there exist a and§ such that m(r) = a@ + Bt, 

(b) if X has stationary independent increments and v(t} = var(X (7) —_X (O)) is a continuous function of¢ then there exists o2 such that var(X(s +2) -—X{s)) = ot for alls. 

18. A Wiener process W is called standard if W(O0) = 0 and W(1) has unit variance. Let W be a standard Wiener process, and let « be a positive constant. Show that: (a) ox Wr fa) is a Standard Wiener process, {b} WG +o) — W(a)} is a standard Wiener process, {c} the process V, given by V(t) = «WO /7) forz > 0, V(Q) = 0, is a standard Wiener process, (d} the process W(1} — W(1 — 7} is a standard Wiener process on [Q, 1]. 

19, Let W be a standard Wiener process. Show that the stochastic integrals 

**==> picture [373 x 53] intentionally omitted <==**

**----- Start of picture text -----**<br>
X(z) ={oO t dWin), Y(t) -{o f e 4) aw), t>0,<br>areLeerls-tlwell defined,_ es-tyand proves<tthat X(t} = W(t),and that Y has autocovariance functioncov(¥(3), ¥(f)) =<br>**----- End of picture text -----**<br>


20. Let W be a standard Wiener process. Find the means of the following processes, and the autocovariance functions in cases (b) and (c): (a) X(@) = |W), (b) YG) = eV, (c) Z(t) = fy Wade. Which of these are Gaussian processes? Which of these are Markov processes? 

21. Let W be a standard Wiener process. Find the conditional joint density function of W(¢) and W[(13)][given][that][W(t))] =[W(tq)] =[0,][where:][<] t[<][fg][<][ty.] Show that the conditional correlation of W {t7) and W (ta) is 

**==> picture [94 x 24] intentionally omitted <==**

**----- Start of picture text -----**<br>
_<br>f= ,;/| ttq —ta)ta - ty)<br>V ——_——_—.. [Gq] [—nle] [—n)]<br>**----- End of picture text -----**<br>


22. Empirical distribution function. Let £7), U5,... be independent random variables with the uniform distribution on [0, 1]. Let 7; (x) be the indicator function of the event {U/; = x}, and define 

**==> picture [132 x 28] intentionally omitted <==**

- The function Fy, is called the ‘empirical distribution function’ of the L/;. (a) Find the mean and variance of F(x), and prove that ./7{ Fp) — x) 2 ¥ (x) a8 — 00, where ¥ (x) is normally distributed, 

- {b) What is the (multivariate) limit distribution of a collection of random variables of the form {./n(Fy (yj) — xj). 1 <i < k}), where O< xy c xg ce ey <1? 

- (c) Show that the autocovariance function of the asymptotic finite-dimensional distributions of fn(Fy (x) — 20), in the limit as a > oo, is the same as that of the process Z(t) = Win) -i:W(1), O<+¢ <1, where W is a standard Wiener process. The process Z is called a ‘Brownian budge’ or ‘tied-down Brownian metion’. 

106 

## Renewals 

In the absence of indications to the contrary, {X, 1 > 1} denotes the sequence of interarrival times of either a renewal process N or a delayed renewal process N4_ In either case, F4 and F are the distribution functions of X; and X respectively, though F2 4 F only if the renewal process 18 delayed. We write #2 = ECX2), and shall usually assume that Q < x2 < oo. The functions m# and m4 denote the renewal functions of N and N°. We write Ty, = ea X;, the time of the vth arrival. 10.1 Exercises. The renewal equation 1. Prove that E(e?"¢)) < oo for some strictly positive @ whenever E(X1) > 0. [Hint: Consider the renewal process with interarival times X t = €h x, >e) for some suitable ¢.] 2. Let ¥ be arencwal process and let W be the waiting time until the length of some interarrival time has exceeded s. That is, W = inf{t : C(t) > s}, where C(t) is the time which has elapsed (at time rt) since the last arrival. Show that Mar (X) = Fw)v { 01— F(s) + fg Fw — uj)dF (x) ifxifx <s,> s, where F is the distribution function of an interarrival time. If NV is a Poisson process with intensity A, show that ~ ew, 1.0 Ete" ") = 1 eae[a ford <A, and E(W) = (e** — 1)/A. You may find it useful to rewrite the above integral equation in the form of a renewal-type equation. 

3. Find an expression for the mass function of M(r} in a renewal process whose interarrival times are: (a) Poisson distributed with parameter 4, (b) gamma distributed, (A, ). 4. Let the times between the events of a renewal process N be uniformly distributed on (0, 1). Find the mean and yanance of V(t} forQ <t =< L. 

## 10.2 Exercises. Limit theorems 

1. Planes land at Heathrow airport at the times of arcnewal process with interarrival time distribution function *. Each plane contains a random number of people with a given commen distribution and finite mean. Assuming as much independence as usual, find an expression for the rate of arrival of passengers over a long time period. 2. Let 2), 72,... be independent identically distributed random variables with mean O and finite variance o”, and let T, = SL) Z;- Let M be a finite stepping time with respect to the Z; such that K(M) < 00. Show that var(Tyy) = E(M)o?. 

107 

[10.2.3]-[10.4.1] Exercises 

Renewals 

3. Show that E(Tyy¢j.4) = e(et(1) +4) for all & = 1, but thatitis not generally true that E(Ty¢j) = pemi{i). 

- 4, Show that, using the usual notation, the family {N(t)/t : 0 < t < oo} is uniformly integrable. How might one make use of this observation? 

5. Consider a renewal process N having interarrival times with moment generating fimction M7, and let 1 be a positive random variable which is independent of N. Find E(s%() when: 

- (a) T is exponentially distributed with parameter v, 

- (b} NV is a Poisson process with intensity 4, in terms of the moment generating function of 7. What is the distnbution of A( 1) in this case, if 7 has the gamma distribution '(v, 6)? 

## 10.3 Exercises. Excess life 

1. Suppose that the distribution of the excess lifetime #{s) docs not depend on 4. Show that the renewal process is a Poisson process. 

2. Show that the current and excess lifetime processes, C(t} and E(t), are Markov processes. 

3. Suppose that X; is non-arithmetic with finite mean je. 

- (a) Show that £(r1) converges in distribution as t ++ 00, the limit distribution function being Hi) = f°Oox <1| - Fovidy. 

- (b) Show that the rth moment of this limit distribution is given by i0Oo x’ dHtx) = EQ)Eur x++11) 

assuming that this is finite. 

(c) Show that E(E(t)") = EQ —2)TY) +f0 f Att —x)dm() for some suitable function A to be found, and deduce by the key renewal theorem that E( E(z)" ) > EXT Ane + 1)] ast — oo, assuming this limit is finite. 4. Find an expression for the mean value of the excess lifetime E(t} conditional on the event that the current lifetime C(r) equals x. 5. Let M(t} = N¢t) + 1, and suppose that X, has finite non-zero variance o. (a) Show that var(Tyy(2) — BM (E)) = o*(m(t) + 1). (b) In the non-arithmetic case, show that var(M(N)/t > a? /yo ast 90. 

## 10.4 Exercise. Applications 

1, Find the distribution of the excess lifetime for a renewal process each of whose interarrival times is the sum of two independent exponentially distributed random variables having respective parameters A and yu. Show that the excess lifetime has mean 1 he Ate le ue ACA + 4) 

108 

Problems 

Exercises [10.5.1]-[10.5.6] 

## 10.5 Exercises. Renewal-reward processes 

1. If X(¢) is an irreducible persistent non-null Markov chain, and x«{-) is a bounded function on the integers, show that -f] 7 u(X{s)) ds —>a.s, do mHe,° eS 

**==> picture [362 x 57] intentionally omitted <==**

3. Let C(s) be the current lifetime (or age) of arcnewal process N{t) with a typical interarrival time X. Show that 1 3[w,] -f f? C{s)ds =ws. se,E(X ast[>] Find the corresponding limit for the excess lifetime. 

4. Let j and & be distinct states of an irreducible discrete-time Markov chain X with stationary distribution 7. Show that 

**==> picture [218 x 23] intentionally omitted <==**

where 7; = min{n > | : X, = i} is the first passage time to the statei. [Hint: Consider the times of return to j having made an intermediate visit to k.] 

## 10.5 Problems 

- 1, (a) Show that F{N(t) — so ast > oo) = 1. 

- (b) Show that m{t) < co if yz 40. (c) More generally show that, for all k > 0, E(N(t)*) < oo if #0. 

2. Let u(t) = E(N(t)7). Show that 

+0 f m(t —s)dm(s). 

## v(t) =m) +2 |+0 

Find u(t) when NV is a Poisson process. 

3. Suppose that ot = var(X,) > 0, Show that the renewal process N satisfies 

- N@Nit) —— C/w)(t zt N(O, 1), asi &, Vta*/us 

4, Find the asymptotic distribution of[the][current][life][C(t)][of][ N][ast][—>][co][ when][ X][is][not][ arithmetic.] 5. let N be a Poisson process with intensity A. Show that the total life {r) at time ¢ has distribution function P(D(t) < x) = 1—(1+Amin{t, xe7** forx > 0. Deduce that E(D(t)) = (2—e7*4)/A. 6. A Type 1 counter records the arrivals of radioactive particles. Suppose that the arrival process is Poisson with intensity 4, and that the counter is locked for a dead period of fixed length T after 

199 

[10.5.7]-[10.5.12] Exercises 

Renewals 

each detected arrival. Show that the detection process N is a renewal process with interarrival time distribution F(x) = ] — e*@—-1T) ifx > 7. Find an expression for P(N (1) = 2. 

7. Particles arrive at a Type 1 counter in the manner of a renewal process N; cach detected arrival locks the counter for a dead period of random positive length. Show that 

## x f]— F@— yFroyjdmty) 

## ~ P(X, <x) = [ 

where Fy, is the distribution function of a typical dead period. 

8. {a} Show that a(t) = i At — id — e¢—74f) if the interarrival times have the gamma distribution P(A, 2). (b}) Radioactive particles arrive like a Poisson process, intensity A, at a counter. The counter fails to register the ath arrival whenever a is odd but suffers no dead periods. Find the renewal function m of the detection process NV. 9. Show that Poisson processes are the only renewal processes with non-arithmetic interarrival times having the property that the excess lifetime £(t) and the current lifetime C(#) are independent for each choice of 7. 10. Let 4, be a Poisson process, and let Nz be a renewal process which is independent of 4; with non-arithmetic intetarrival times having finite mean. Show that W(t) = Ny) + N2(z) is a renewal process if and only if No is a Poisson process. 11. Let N be a renewal process, and suppose that F is non-arithmetic and that o* = yar(X1) < 0c. Use the properties of the moment generating function #*(-@) of X; to deduce the formal expansion m(@)=@= got1 -+ ao?~~zo_ pe +0{])toll) ad> 0. 

Invert this Laplace—Stieltjes transform formally to obtain 

**==> picture [164 x 24] intentionally omitted <==**

Prove this rigorously by showing that 

**==> picture [184 x 26] intentionally omitted <==**

where fF is the asymptotic distribution function of the excess lifetime (see Exercise (10.3.3)), and applying the key renewal theorem. Compare the result with the renewal theorems. 12. Show that the renewal function m® of a delayed renewal process satisfies 

**==> picture [147 x 22] intentionally omitted <==**

Show that v4(¢) = E(N9(£)7) satisties 

**==> picture [148 x 23] intentionally omitted <==**

where # is the renewal function of the renewal process with interarrival times X2, X3,.... 

110 

Problems 

Exercises [10.5.13]-[10.5.19] 

33. Let (t) be the mean number of living individuals at time s in an age-dependent branching process with exponential lifetimes, parameter 4, and mean family size v (> 1). Prove that m(t) = 7 ef lAt where / is the number of initial members. 14. Alternating renewal process. The interarrival times of this process are 7g, ¥|, 41, ¥o...-. where the ¥; and 4; are independent with respective common moment generating functions My and Mz. Let p(t} be the probability that the epoch ¢ of time lies in an interval of type Z. Show that the Laplace—Stieltjes transform p* of p satisfies 

p*(@) me ee]— Mz{-8) | — My(—-@)Mz(—6) 15, Type 2 counters. Particles are detected by a Type 2 counter of the following sort. The incoming particles constitute a Poisson process with intensity A. The jth particle locks the counter for a length ¥; of time, and annuls any after-cffect of its predecessors. Suppose that Y|, ¥2, ... are independent of each other and of the Poisson process, each having distribution function G. The counter is unlocked at time 0. Let Z be the (maximal) length of the first interval of time during which the counter is locked. Show that W(t} = FCL > t) satisfies . t Hise “(1 -—Gwit I4) HG —x)[1— Gix)lae™ ax, 

Solve for 4 in terms of G, and evaluate the ensuing expression in the case G(x) = 1 — e-#* where > 0, 16, Thinning. Consider a renewal process N, and suppose that each arrival is ‘overlooked’ with probability g, independently of all other arrivals. Let M (rs) be the number of arrivals which are detected up to time tp where p = | — g. (a) Show that M is a renewal process whose interarrival time distribution function F, is given by Ep(x) = ean pq’ F, (x/p), where F, is the distribution function of the time of the nth arrival in the criginal process NV’. {b) Find the characteristic function of F, in terms of that of F, and use the continuity theorem to show that, as p | 0, p(s) > 1- e*/# for s > 0, so long as the interarrival times in the original process have finite mean jt. Interpret! {c) Suppose that p < 1, and Mf and N are processes with the same fdds. Show that N is a Poisson process. 

17. (a) A PC keyboard has 100 different keys and a monkey is tapping them (uniformly) at random. Assuming no power failure, use the elementary renewal theorem to find the expected number of keys tapped until the first appearance of the sequence of fourteen characters “W. Shakespeare’. Answer the same question for the sequence ‘omo’. 

(b) A coin comes up heads with probability p on each toss. Find the mean number of tosses until the first appearances of the sequences (1) HHII, and (it) HTH. 

18. Let N be a stationary renewal process. Let s be a fixed positive real number, and define X¥ (1) = Nis +t) — N(z) for ¢ > 0. Show that X is a strongly stationary process. 

19. Bears arrive in a village at the instants of a renewal process; they are captured and confined at a cost of Sc per unit time per bear. When a given number & bears have been captured, an expedition (costing $d) is organized to remove and release them a long way away. What is the long-run average cost of this policy? 

111 

## Queues 

## 11.2 Exercises. M/M/1 

3. Consider a random walk on the non-negative integers with a reflecting barrier at 0, and which moves nghtwards or leftwards with respective probabilities o/{1 + e) and 1/(1 + »); when at 0, the particle moves to | at the next step. Show that the walk has a stationary distribution if and only if fe < 1,andin this case the unique such distribution 7 is given by zy = 5 —~p), n= ze — p*)p"-! forn > 1. 2. Suppose now that the random walker of Exercise (1) delays its steps in the following way. When at the point m, it waits a random length of time having the exponential distribution with parameter 0, before moving to its next position; different ‘holding times’ are independent of each other and of further information concerning the steps of the walk. Show that, subject to reasonable assumptions on the 6,, the ensuing continuous-time process settles into an equilibrium distribution v given by Vy = Cry /O, for some appropnate constant C. By applying this result to the case when 6g = 4,6, = 4+ form > 1, deduce that the equilibrium distribution of the M(A)/M(j2)/1 queue is vy, = (1 — p)p", n = 0, where p =A/p < 1. 3. Waiting time, Consider a M(A)/M(j.)/1 queue with o = 4/jz satisfying o < 1, and suppose that the number Q(0) of people in the qucue at time 0 has the stationary distribution 7, = (1 — p)p”, n > 0. Let W be the time spent by a typical new arrival before he begins his service. Show that the distribution ofW is given by P(W < x) = 1—pe-*4™) forx > 0, and note that P(W = 0) = 1-p. 

4. <A box contains / red balls and j lemon balls, and they are drawn at random without replacement. Each time a red (respectively lemon) ball is drawn, a particle doing a walk on (0, 1, 2,...} moves one step to the right (respectively left); the origin is a retaining bartier, so that leftwards steps from the origin are suppressed. Let 7 (n: i, 7) be the probability that the particle ends at position n, having started at the origin. Write down a set of difference equations for the (mn; 7, 7), and deduce that 

(ni, fp) = Atasi,yp)—-Afatlaiy) fori: <jytan 

where A(n; i, j) = (Cy /(EF*). 5. Let QO be a M(A)/M(zz/1 queue with Q(0) = 0. Show that p,(t) = P(O{t) = n) satisfies pat) ~ . . f te (t)4 eH = >ig2d“ mani i) (a=i! ——i! where the m(; i, /) are given in the previous exercise. 6. Let G(r) be the length of an M(A)/M(jz)/1 queue at time r, and Ict Z = {Z,,} be the jump chain of Q. Explain how the stationary distribution of Q may be derived from that of Z, and vice versa. 

112 

GIG/I 

Exercises [11.2.7]-[11.5.2] 

7, Tandem queues. Two queues have one server cach, and all service times are independent and exponentially distributed, with parameter yz; for queue :. Customers arrive at the first queue at the instants of a Poisson process of rate A (< min{yt), 2}), and on completing service immediately enter the second queue. The queues are in equilibrium. Show that: (a) the output of the first queue is a Poisson process with intensity 4, and that the departures before time ¢ are independent of the length of the queue at time ¢, (b) the waiting times of a given customer in the two queues are not independent. 

## 11.3 Exercises. M/G/1 

1, Consider M(AVD(d¥1 where p = 4d < 1. Show that the mean queue length at moments of departure in equilibrium is 502 — pf/{l— p). 2. Consider M(AVM(2¥1, and show that the moment generating function of a typical busy period is given by 

**==> picture [181 x 22] intentionally omitted <==**

**----- Start of picture text -----**<br>
Ma(s)= oo(A+ e—s)—-VA+u—s)*—4hpnee — ea<br>2A<br>**----- End of picture text -----**<br>


for all sufficiently small but positive values of 5. 

3. Show that, for a M/G/1 queue, the sequence of times at which the server passes from being busy to being free constitutes a renewal process. 

## 11.4 Exercises. 

## G/M/t 

1. Consider G/M(y¥1, and let aj = E(GtX 4 e— #X 71) where X is a typical interarrival time. Suppose the traffic intensity p is less than 1. Show that the equilibrium distribution zw of the imbedded chain at moments of arrivals satisfics Oo Ty = So ait psi-l forma > 1, i=0 Look for a solution of the form 7, = 6” for some @, and deduce that the unique stationary distribution is given by x; = (1 — nyy! for j > 0, where is the smallest positive root of the equation s = MyGets — 1). 2. Consider a G/M(j.)/1 queue in equilibrium. Let 4 be the smallest positive root of the equation x = My(j(x — 1) where Ady is the moment generating function of an intcrarrival time. Show that the mean number of customers ahead of a new arrival is 7{1 — 4)—', and the mean waiting time is mal — Ajo). 

3. Consider DULVM(43/1 where 2 > 1. Show that the continuous-time queuc length @(z) docs not converge in distribution as £ —* oo, even though the imbedded chain at the times of arrivals is ergodic. 

## 11.5 Exercises. G/G/1 

1. Show that, for a G/G/1 queue, the starting times of the busy periods of the server constitute a renewal process. 2. Consider a G/M(y}/1 queue in equilibrium, together with the dual (unstable} M(pjG/1 queue. Show that the idle periods of the latter queue are exponentially distributed. Use the theory of duality 

113 

[11.5.3]+-f11.7.5] Exercises 

Queues 

of queues to deduce for the former queue that: (a) the waiting-time distribution is a mixture of an exponential distribution and an atom at zcro, and (b) the equilibrium queue length is geometric. 

3. Consider G/M(je}/1, and let G be the distribution function of § — X where $ and X are typical (independent) service and interarrival times. Show that the Wiener—Hopf equation x Fay= ff—o9 Pa-ydoy), «20, 

for the limiting waiting-time distribution F is satisfied by F(x) = 1 — neHU-s yx > 0. Here, 7 is the smallest positive root of the equation x = My (u(x — 1)), where My is the moment generating function of X. 

## 11.6 Exercise. Heavy traffic 

1, Consider the M(A/M(u)/1 queue with o = A/a < 1. Let G,» be a random variable with the equilibrium qucue distribution, and show that (1 — »)@, converges in distribution as a f 1, the limit distribution being exponential with parameter 1. 

## 11.7 Exercises. Networks of queues 

1, Consider an open migration process with ¢ stations, in which individuals arrive at station j at tate v;, individuals move [rom i to j atrate A,;@; (2;), and individuals depart from / at rate 423; (7;), where n; denotes the number of individuals currently at station ?. Show when $;(4;) = nt; for all i that the system behaves as though the customers move independently through the network. Identify the explicit form of the stationary distribution, subject to an assumption of irreducibility, and explain a connection with the Bartlett theorem of Problem (8.7.6). 2 Let @ be an M(AMiyi/s queue where 4 < sy, and assume Q is in equilibnum. Show that the process of departures is a Poisson process with intensity 4, and that departures up to time 7 are independent of the value of @(f). 

3. Customers arrive in the manner of a Poisson process with intensity 4 in a shop having two servers. The service times of these servers are independent and exponentially distributed with respective parameters j4; and je. Arriving customers form a single queue, and the person at the head of the queue moves to the first free server. When both servers are free, the next arrival is allocated a server chosen according to one of the following rules: (a) each server is equally likely to be chosen, (b) the server who has been free longer is chosen. Assume that A < je) + g¢2, and the process is in equilibrium. Show in each case that the process of departures from the shop is a Poisson process, and that departures prior to time z are independent of the number of people in the shop at time ¢. 

4. Difficult customers. Consider an M(A}/M(j2/1 queue modified so that on completion of service the customer leaves with probability 4, or rejoins the queue with probability 1— 4. Find the distribution of the total time a customer spends being served. Hence show that equilibrium is possible if A < 342, and find the stationary distribution. Show that, in equilibrium, the departure process is Poisson, but if the rejoining customer goes to the end of the queue, the composite arrival process is not Poisson. §. Consider an open migration process in equilibrium. If there is no path by which an individual at station & can reach station }, show that the stream of individuals moving directly from station j to station & forms a Poisson process. 

114 

Problems 

Exercises [11.8.1]-[11.8.7] 

## 11.8 Problems 

1. Finite waiting room. Consider M(A)/M(yu)/k with the constraint that arriving customers who see N customers in the line ahead of them leave and never return. Find the stationary distribution of queue length for the cases k = | and& = 2. 2. Baulking. Consider M(A)/M(j2)/1 with the constraint that if an arriving customer sees n customers in the line ahead of him, he joins the queue with probability p{2)} and otherwise leaves in disgust. (a) Find the stationary distribution of queue length if p(m) = (a + 17), 

- (b) Find the stationary distribution 2 of queue length if p(#) = 2~", and show that the probability that an arriving customer joins the queue (in equilibrium) is j2{] — 79)/A. 

3. Series. Jn a Moscow supermarket customers queue at the cash desk to pay for the goods they want; then they proceed to a second line where they wait for the goods in question. If customers arrive in the shop like a Poisson process with parameter A and all service times are independent and exponentially distributed, parameter j4) at the first desk and jz2 at the second, find the stationary distributions of queue lengths, when they exist, and show that, at any given time, the two queue lengths are independent in equilibrium. 

4. Batch (or bulk) service. Consider M/G/1, with the modification that the server may serve up to m customers simultaneously. Jf the queue length is less than m at the beginning of a service period then she serves everybody waiting at that time. Find a formula which is satisfied by the probability generating function of the stationary distribution of qucue length at the times of departures, and cvaluate this generating function explicitly in the case when mt = 2 and service times are exponentially distributed. 

5. Consider M(AVM(u)/1 where A < ys. Find the moment generating function of the length B of a typical busy period, and show that E(B) = (ye — 4)7! and var(B) = (A+ j£}/(2 — A)>. Show that the density function of B is 

**==> picture [190 x 21] intentionally omitted <==**

**----- Start of picture text -----**<br>
fax) = vuIKfintrx eOMI_c;  (2x/kp) forx > 0<br>**----- End of picture text -----**<br>


where /; is a modified Bessel function. 

6. Consider M(/)/G/1 in equilibrium. Obtain an expression for the mean queue length at departure times. Show that the mean waiting time in equilibrium of an arriving customer is SAE(S?)/(1 — p) where S is a typical service time and p = AE(S). Amongst all possible service-time distributions with given mean, find the one for which the mean waiting time is a minimum. 

7. Let W, be the time which acustomer would have to wait in a M{A)/G/1 queue if he were to arrive at time t. Show that the distribution function F(x; 7) = P(W; < x) satisfies 

aF aF art Ox where S is a typical service time, independent of W;. Suppose that f(x, 1) > H(x) for all x as t + oo, where H is a distribution function satisfying O=h-AH+ABP(U +S < x) for x > 0, where U is independent of S with distribution function H, and / is the density function of H on (0, 90). Show that the moment generating function My of U satisfies a 6 MyuO)(8) == ————_—_—FT 5 —aAMs(@)—P where p is the traffic intensity. You may assume that P(S = 0) = 0. 

115 

(11.8.8]-[11.8.14] Exercises 

Queues 

8. Consider a G/G/1 queue in which the service times arc constantly equal to 2, whilst the interarnival times take either of the values 1 and 4 with equal probability i Find the limiting waiting time distnbution. 

9. Consider an extremely idealized model of a telephone exchange having infinitely many channels available. Calls arrive in the manner of a Poisson process with intensity A, and each requires one channel for a length of time having the exponential distribution with parameter w, independently of the arrival process and of the duration of other calls. Let Q(t) be the number of calls being handled at time ¢, and suppose that (0) = /. Determine the probability generating function of Q(t), and deduce E(Q(1)), PCQ(t) = 0), and the limiting distribution of G(i} ast > o«. 

Assuming the queue is in equilibrium, find the proportion of time that no channels are occupied, and the mean length of an idle period. Deduce that the mean length of a busy period is ter!H_d fa, 10. Customers arrive in a shop in the manner of a Poisson process with intensity 4, where 0 < 4 < 1. They are served one by one in the order of their arrival, and each requires a service time of unit length, Let @(z) be the number in the queue at time 7. By comparing Q(1) with Q(t + 1), determine the limiting distribution of G(f} as ¢ + oo (you may assume that the quantities in question converge). Hence show that the mean queue length in equilibrium is 4(1 ~ 42)f(l—-A). Let W be the waiting time of a newly arrived customer when the queue is in equilibrium. Deduce from the results above that E(W) = $4/(1 — A). 

11. Consider M(AVD(1¥1, and suppose that the queue is empty at time OQ. Let 7 be the earliest time at which a customer departs leaving the queue cmpty. Show that the moment generating function Mp of T satisties log (i - =)5 + log Mr(s) = (s — AU — My(s)), and deduce the mean value of 7, disunguishing between the cases A < LandA > 1. 

12. Suppose A < jt, and consider a M(AVM(y)/1 queue @ in equilibrium. (a) Show that @ is a reversible Markov chain. 

- (b) Deduce the equilibrium distributions of queuc length and waiting time. (c) Show that the times of departures of customers form a Poisson process, and that @(¢) is independent of the times of departures prior to 7. 

- (d) Consider a sequence of K single-server queues such that customers arrive at the first in the manner of a Poisson process, and (for each 7} on completing service in the jth queue each customer moves to the (7 + 1th. Service times in the jth queue are exponentially distributed with parameter j4;, with as much independence as usual. Determine the Goint) equilibrium distribution of the queue lengths, when A < je; for all j. 

13. Consider the queue M(A/M(uyk, where & = 1. Show that a stationary distribution wz exists if and only if < £u, and calculate it in this case. Suppose that the cost of operating this system in equilibrium is 

**==> picture [101 x 28] intentionally omitted <==**

the positive constants A and B representing respectively the costs of employing a server and of the dissatisfaction of delayed customers. 

Show that, for fixed jz, there is a unique value 4* in the interval (0, j2} such that it is cheaper to have & = | thank = 2 if and only ifA < A*, 14. Customers arrive in a shop in the manner of a Poisson process with intensity 4. They form a single queue. There are two servers, labelled ] and 2, server i requiring an exponentially distributed 

116 

Problems 

Exercises {11.8.15]-[11.8.19] 

time with parameter jz; to serve any given customer. The customer at the head of the queue is served by the first idle server; when both are idle, an arriving customer is equally likely to choose either. 

- (a) Show that the queue length settles into equilibrium if and only if A < jy + 2. 

- (b) Show that, when in equilibrium, the qucuc length is a time-reversible Markov chain. 

- (c) Deduce the equilibrium distribution of queue length. 

- (d) Generalize your conclusions to queucs with many servers. 

15. Consider the D(1)/M(jz)/1 queue where x > 1, and let Q» be the number of people in the queue just before the nth arrival. Let Q, be a random variable having as distribution the stationary distribution of the Markov chain {Q,,}. Show that (1 — wo )On converges in distribution as 4 | 1, the limit distribution being exponential with parameter 2. 

16. Taxis arrive at a stand in the manner of a Poisson process with intensity t, and passengers arrive in the manner of an (independent) Poisson process with intensity #- If there are no waiting passengers, the taxis wait until passengers arrive, and then move off with the passengers, onc to each taxi. If there is no taxi, passengers wait until they arrive. Suppose that initially there are neither taxis nor passengers at the stand. Show that the probability that » passengers are waiting at time r is (n/t)2"e—\ 4 Oe fart), where I,(x) is the modified Bessel function, i.e., the coefficient of z” in the power serics expansion of exp{ 5x (2 +27). 

17. Machines arrive for repair as a Poisson process with intensity 4. Each repair involves two stages, the ith machine to arrive being under repair for a time X; + ¥;, where the pairs (X;, ¥;),i = 1,2,..., are independent with a common joint distribution. Let U(t} and V(t) be the numbers of machines in the X-stage and Y-stage of repair at time #. Show that U(r) and V(t) are independent Poisson random variables. 

18. Ruin. An insurance company pays independent and identically distributed claims {Ky :n > 1} at the instants of a Poisson process with intensity 4, where AE(K,) < 1. Premiums are received at constant rate 1. Show that the maximum deficit M the company will ever accumulate has moment generating function E(e?) = ———1 — p)é A+0-—AE(eP?*) 

19. (a) Erlanp’s loss formula. Consider M(AV/M(js)/s with baulking, in which a customer departs immediately if, on arrival, he sees all the servers occupied ahead of him. Show that, in equilibrium, the probability that all servers are occupied is 

**==> picture [154 x 24] intentionally omitted <==**

(b) Consider an M(A)/M(jz)/oo qucuc with channels (servers) numbered 1,2,.,.. On arrival, a customer will choose the lowest numbered channel that is free, and be served by that channcl. Show in the notation of part (a) that the fraction p, of time that channel c is busy is pe = p(%-_1 — Xe) for ec > 2,andpy = 7. 

117 

## Martingales 

## 12.1 Exercises. Introduction 

1. ti) If CY, ¥) is a martingale, show that E(¥,,) = E(¥o) for all #. 

- (ii) WY, ¥) is a submartingale (respectively supermartingale) with finite means, show that E(¥,) > E(¥o) (respectively E(¥,) =< E(¥9)). 

2. Let (¥, ¥) be a martingale, and show that E(¥;4m | Fn} = ¥p forall a, et > 0. 

3. Let Z» be the sive of the nth generation of a branching process with Zy = 1, having mean family size 44 and extinction probability 4. Show that Z,j2—" and y7* define martingales. 

4. Let (4, : 4 = 0} be a simple symmetric random walk on the integers with Sy = &. Show that S, and oe —nare marlingales. Making assumptions similar to those of de Moivre (see Example (12.1.4)), find the probability of ruin and the expected duration of the game for the gambler’s ruin problem. § Let (Y, ¥) be a martingale with the property that E(Y2) < oc for alla. Show that, fori < 7 < 4, EUCK, — ¥j)¥;} = 0, and E((h, — ¥;)? | Fj} = EY? | Fi) - u(y? | #;}. Suppose there exists K such that E(¥2) = K for all. Show that the sequence {¥,} converges in mean square as nh —> 20. 6. Let ¥ be a martingale and Ict 4 be a convex function mapping RB to B. Show that {«(¥,) : 2 = O} is a submartingale provided that E(u{¥,)1} < oo for all n. Show that |¥; |. ¥2, and ¥,° constitute submartingales whenever the appropriate moment conditions are satisfied. 

7. Let ¥ be a submartingale and let u be a convex non-decreasing function mapping BR to BR. Show that {u(¥,): 4 = 0} is a submartingale provided that F(#(¥,)+) < 00 for all n. Show that (subject to a moment condition) ¥,+ constitutes a submartingale, but that | ¥,| and y? need not constitute submartingales. 8 Let X be a discrete-time Markov chain with countable state space § and transition matrix P. Suppose that yr : § > BR is bounded and satisfies xyes Pip Vs) = Ay) for some A > O and all i € S. Show that A~"y(X,,) constitutes a supermartingalc. 9, Let G(s) be the probability generating function of the size Z,, of the ath generation ofa branching process, where “jp = | and var(7,) > 0. Let H, be the inverse function of the function Gp, viewed as a function on the interval [0, 1], and show that M, = {H,(s)} j4a defines a martingale with respect to the sequence 7%. 

118 

Crossings and convergence 

Exercises [12.2.1]-£12.3.4] 

## 12.2 Exercises. Martingale differences and Hoeffding’s inequality 

1, Knapsack problem, It is required to pack a knapsack to maximum benefit, Suppose you have n objects, the ith object having volume ¥; and worth W,;, where V|, V2..... Ve. Wy. Wo,..., Wp, are independent non-negative random variables with finite means, and W; < M for all i and some fixed M. Your knapsack has volume ¢, and you wish to maximize the total worth of the objects packed in it. That is, you wish to find the vector z),22,..., 2, of O's and 1’s such that }>7 2; V; < c and which maximizes 577 2; W;. Let Z be the maximal possible worth of the knapsack’s contents, and show that P(|Z — EZ| > x) < 2exp{—x2/(2aM*)} forx > 0. 2. Graph colouring. Given rv vertices v),v2,.... Un, for cach | < i < 7 < m we place an edge between v; and v, with probability p; different pairs are joined independently of each other. We call vu; and vu; neighbours if they are joined by an edge. The chromatic number x of the ensuing graph is the minimal number of pencils of different colours which are required in order that each vertex may be coloured differently from cach of its neighbours. Show that P{|x — Ex| = x) < 2exp{— 5x? in} forx > 0. 

## 12.3 Exercises. Crossings and convergence 

1. Give a reasonable definition of a dowacrossing of the interval [a, 4] by the random sequence Yo. ¥i,.... {a) Show that the number of downcrossings differs from the number of upcrossings by at most 1. 

- (b) If (Y, ¥) is a submartingale, show that the number D, (a, b; FY) of downcrossings of [a, 6] by ¥ up to time n satisties 

**==> picture [118 x 22] intentionally omitted <==**

**----- Start of picture text -----**<br>
EDyta,by ¥) < HnEl(¥, —  ayt+By<br>b-a<br>**----- End of picture text -----**<br>


2. Let (¥, ¥) be a supermurtingale with finite means, and let U,(a, b; ¥) be the number of upcrossings of the interval [a, 6] up to time n. Show that 

EU, (a, 6; ¥) < EinE((¥n —— ayya@)7 b- a 

Deduce that EU, (a, &; ¥}) < a/(é — a) uf ¥ is non-negative and a = 0. 

3. Let X be a Markov chain with countable state space 5 and transition matnx P. Suppose that ¥ is irreducible and persistent, andthat yw : § — Sis abounded function satisfying 5~je Pij PG) < el) for i € $. Show that % is a constant function. 

4 

Let Z|, 29,... be independent random variables such that: 

an with: probabilityay. ,27~,1.-2 n= 4 0 with probability 1 — 27, —ay with probability 4n-?, 

where aj] = 2 and ay = ay aj. Show that Y» = $77_, Z; defines a martingale. Show that Y = lim ¥, exists almost surely, but that there exists no Af such that E|¥n| < Mf for all nm. 

119 

[12.4.1]-f12.5.5] Exercises 

Martingales 

## 12.4 Exercises. Stopping times 

1. If 7, and 7+ are stopping times with respect to a filtration ¥, show that T; + Ts, max{7), Ts}. and min{?,, 79} are stopping times also. 

2. Let X|,X3,... be a sequence of non-negative independent random variables and let N(s) = max{n#: X);+X¢4+---4+ Xy <1}. Show that A(t) + 1 is a stopping time with respect to a suitable filtration to be specified. 

3. Let (Y, ¥) be asubmartingale and x > 0. Show that 

(O=am<nmax Yin >x) <= —E(Y,*).xt 

4. Let (Y, ¥) be a non-negative supermartingale andx > 0. Show that P(O<xm<nmax Fy, > x) = —E({¥).x| 

5. Let (¥, ¥) be a submartingale and let S$ and 7 be stopping times satisfying 0 < § < 7 = N for some deterministic VW. Show that E¥g < E¥s < EY; < E¥y. 

6 Let {$,} be a simple random walk with Sg = 0 such that 0 < p = P(S; = 1) < 1 Use de Moivre's martingale to show that E(sup,, Sm) < p/(1 — 2p). Show further that this inequality may be replaced by an equality. 7. Let ¥ bea filtration. For any stopping time 7 with respect to ¥, denote by #7 the collection of all events A such that, for alla, AN{? <n} € Fy. Let § and 7 be stopping times. (a) Show that #7 is a o-field, and that T is measurable with respect to this o-field. (b) IfA € ¥%, show that AN (5S < TT] © Fr. (c) Let § and T satisfy § = T. Show that 5 C Fry. 

## 12.5 Exercises. Optional stopping 

1. Let (¥, ¥) be a martingale and T a stopping time such that P(T < 00) = 1. Show that E(¥y) = E(¥q) if either of the following holds: (a) E(sup, |¥ran|) < 0c, (b) E(¥ra,|!+4) < c for some c, 8 > O and all n. 2. Let (Y, ¥) be a martingale. Show that (Fan, Fy) is a uniformly integrable martingale for any finite stopping time T such that either: fa) E[¥y| < co and EC Yn l?franj}) + 0asn > 00, or (6) {¥n} is uniformly integrable. 

3. Let (¥, #) be a uniformly integrable martingale, and let S and 7 be finite stopping times satisfying $< 7, Prove that ¥p = E(¥oo | Fy) and that ¥y = EC; | Fs), where Yo, 1s the almost sure limit asn > ooof ¥p. 4. Let {S, : 4 > 0} be a simple symmetric random walk with 0 < Sy < N and with absorbing barriers at 0 and V. Use the optional stopping theorem to show that the mean time until absorption is E{So(¥ — So}}- 

5. Let (5, : 4 = O} be a simple symmetric random walk with Sg = 0. Show that 

y, = cosAlSn = 4b -a)}t 1 {cos A}? 

120 

Problems 

Exercises (12.5.6]-[12.9.2] 

constitutes a martingale if cos 4 + 0. Let a and & be positive integers. Show that the time 7° until absorption at one of two absorbing barriers at —a and & satisfies 

- cos{sAlhi — a cos{,A(b + a}} b+a 

6. Let {S, :” > 0} be a simple symmetric random walk on the positive and negative integers, with Sy = 0. For each of the three following random variables, determine whether or not it is a stopping time and find its mean: U=minfa>5:5,=S,5+5}, Vel —-5, W=minfa:8, = 1}. 

7. Let S, =a+57%_, X, beasimple symmetric random walk. The walk stops at the earliest time T when itreaches cither of the two positions Qor K whereO < a < K. Show that My = 3774 S-— 5? is a martingale and deduce that E( hg Sp) = 4(K? —a ata. 8 Gambler’s ruin, Let X; be independent random variables each cqually likely to take the values +1, and let T = min{n : 5S, € {-a@, 6}}. Verify the conditions of the optional stopping theorem (12.5.1) for the martingale 2 — rand the stopping time 7. 

## 12.7 Exercises. Backward martingales and continuous-time martingales 

1. Let X be a continuous-time Markov chain with finite state space S and generator G. Let 7 = {y(é) : i © S$} be a root of the equation Gy’ = 0. Show that 7{X(t}) constitutes a martingale with respect to Fp = ao ({X(u) ow =< ry). 

2. Let N be a Poisson process with intensity ~ and N(O} = 0, and let 7, = min{t : Nit} = a}, where @ 18 a positive integer. Assuming that E{exp(y 7,)} < co for sufficiently small positive yy, use the optional stopping theorem to show that var(7,) = aa, 3. Let Sq = $07, X;, mt < a, where the X; are independent and identicaily distributed with finite mean. Denote by U), U3,... , U, the order statistics of a independent variables which arc uniformly distributed on (0, rt), and set U,4,) = ¢. Show that Ra = Sm/Um+1. 0 = m = a, is a backward Martingale with respect to a suitable sequence of a-fields, and deduce that P(Rm = | for some m <n | Sa = y) < min{y/t, 1}. 

## 12.9 Problems 

L. Let Zp, be the size of the mth generation of a branching process with immigration in which the mean family size is 4 (5 1) and the mean number of immigrants per gencration is m. Show that 

**==> picture [25 x 23] intentionally omitted <==**

defines a martingale. 

2. In an age-dependent branching process, cach individual gives birth to a random number of offspring atrandom times. Attime 0, there exists a single propenitor who has N children at the subsequent 

121 

f12.9,3]-[12.9.8] Exercises 

Martingales 

times By < Bz <--- <= By: his family may be descnbed by the vector (NV, 8), Bo,..., By). Bach subsequent member x of the population has a family described similarly by a vector (N(x), 8) (x),..., By(.)(*)) having the same distribution as (NV, B,,..., By’) and independent of all other individuals’ families. The number N(x) is the number of his offspring, and 2, (x) is the time between the births of the parent and the ith offspring. Let {8,,: r > 1} be the times of births of individuals in the nth generation. Let M,(#} = 3°, e?8n,7| and show that ¥, = M,(8)/ECM (6))" defines a martingale with respect to Fy =a Bm iat om, ¢ > 1}), for any value of6 such that EM) (@) < co. 3, Let (Y, F) be a martingale with EY, = 0 and E(¥?2) < oe for all n. Show that E ( maxl<ken Yy > x) aeEY)my? Ci) +x x > 0. 4. Let (Y, #) bea non-negative submartingale with ¥y = 0, and let {c, } be a non-increasing sequence of positive numbers. Show that P ( meslsk<a oY > +) 32x1 felfnDake Yea) x>0O. Such an inequality is sometimes named after subsets of Hajek, Rényi, and Chow. Deduce Kolmogerov’s inequality for the sum of independent random variables. [Hint: Work with the martingale Zn = Cn¥n — Dopny CKECK | Fe—-1) + Spey e-1 — cx) ¥e—1 where Xz = Ye — F-1-1 §. Suppose that the sequence {X, :” = 1} ofrandom variables satisfies E(X, | X1,X2,-..,Xn—1) = 0 for all #, and also \77°.) E(|Xg|")/k" < 00 for some r € [1,2]. Let S, = 5°", Z; where 2; = X;/i, and show that P( Lekenmax |[Spigan. — Smlti) =x <=+E(|sFER - Sxl")a0 : x>O Deduce that S$, converges a.s. as 7 — 90, and hence that no! yi Xe 25 9, [Hint: In the case 1 <r < 2, prove anduse the fact that (uz) = |u|" satisfies kA(v)—Ata) < (v—w)A'(a) +24 ((e—4)/2). Kronecker’s lemma is useful for the last part.] 6. Let X,, Xz, ... be independent random variables with 1 with probability 2a)—!, Xa=¢ 0 — with probability 1—n7!, —1 with probability (20)7!. LetFj = X; and fora > 2 Y= { AY,-1|Xn|Xn **if** . **¥** x_-,- **1** =# **9** ,. Show that ¥, 18 a martingale with respect to F, = o (Y|, ¥o,..., Yn). Show that ¥Y,, does not converge almost surely, Does ¥, converge in any way? Why docs the martingale convergence theorem not apply? 

7. Let X,, X9,... be independent identically distributed random vanables and suppose that M(r) = E(e!*1) satisfies M(t} = 1 for some ¢ > 0. Show that P(S, > x for some &) < e7** forx > O and such a valucof ¢, where §, =X] + Xo+---+ Xx. 

8. Let Z, be the size of the ath generation of a branching process with family-size probability generating function G(s), and assume Zy = 1. Let & be the smallest positive root of Gis) = s. 

122 

Problems 

Exercises [12.9.9]-[12.9.14] 

Use the martingale convergence theorem to show that, if 0 < € < 1, then P(Z, + 0) = & and PZ,> wo} = 1. 9, Let (¥, ¥) be a non-negative martingale, and let ¥,* = max{¥, :0 = k <n}. Show that Es)* < e {1+ B(¥a(log ¥n)*) +}. 

[Hint: alog* b < alogt a4 b/e if a,b > 0, where log~ x = max{O, log x}.) 10. Let X = {X(t) : ¢ = O} be a birth-death process with parameters 4;, j24;, where A; = 0 if and only ifi= 0. Define #(0) = 0, AC 1) = |, and 

**==> picture [154 x 30] intentionally omitted <==**

Show that A(X (t}} constitutes a martingale with respect to the filtration Fy =o ({X@):O< 4 < t}), whenever FA(X (1)) < 90 for all t. (You may assume that the forward equations are satisfied.) Fix n, and let» <4; let a¢() be the probability that the process is absorbed at 0 before it reaches size a, having started at size m. Show that v(m) = 1 — {A(ea)/ a(n}. 

11. Let (Y, ¥) be a submartingale such that E(¥,) < M for some M and all x. (a) Show that My = limm—soo EY am | Fy) exists (almost surely) and defines a martingale with respect to ¥: 

- (b) Show that Y, may be expressed in the form ¥, = X, — 2, where (X, ¥) is a non-negative martingale, and (2, F) is a non-negative supermartingale. This representation of ¥ is sometimes termed the ‘Krickeberg decomposition’. 

- {c} Let (Y, ©) be a martingale such that E|¥,| < © for some M and all a. Show that ¥ may be expressed as the difference of two non-negative martingales. 

12. Let £¥, be the assets of an insurance company after n years of trading. During each year it receives a total (fixed) income of £ P in premiums. During the ath year it pays out a total of £C, in claims. Thus ¥,.1) = ¥) + P— Cy. Suppose that Cy, Co,... are independent N(x, o*) variables and show that the probability of ultimate bankruptcy satisfies P{¥n 20P — py < 0 for some n) < expeoG | . 

13. Pélya’s urn, A bag contains red and blue balls, with inidially + red and b blue where rb > 0. A ball is drawn from the bag, its colour noted, and then it is returned to the bag together with a new ball of the same colour. Let 2, be the number of red balls after a such operations. (a) Show that ¥, = &y/(a +7 + 4) is a martingale which converges almost surely and in mean. (b) Let 7 be the number of balls drawn until the first blue ball appears, and suppose thatr = b = 1, Show that E{(7 + 2)~!} = . 

(c) Suppose r = & = |, and show that PCY, = ; for some mn) = 2. 14. Here is a modification of the last problem. Let {A, :# > 1} be a sequence of random variables, each being a non-negative integer. We are provided with the bag of Problem (12.9.13), and we add balls according to the following rules. At each stage a ball is drawn from the bag, and its colour noted; we assume that the distribution of this colour depends only on the current contents of the bag and not on any further information concerning the A,. We return this ball together with A, new balls of the same colour. Write &, and &, for the numbers of red and blue balls in the urn after » operations, and 

123 

[12.9,.15]-[12.9,19] Exercises 

Martingales 

let Fy = o({ Ry, By tO Sk S mj). Show that ¥y = Ra/(Ry + By) defines a martingale. Suppose Ro = 8 = |, let T be the number of balls drawn until the first blue ball appears, and show that 

**==> picture [96 x 19] intentionally omitted <==**

**----- Start of picture text -----**<br>
E terl+A ——1<br>**----- End of picture text -----**<br>


## so long as 7°, (2+ 30%, Ai)" = owas. 

15. Labouchere system. Here is a gambling system for playing a fair game. Choose a sequence X1,49,...,4, Of positive numbers. Wager the sumofthe first and last numbers on an evens bet. [f you win, delete those two numbers; if you lose, append their sum as an extra term x,,4) (= *) + x») at the right-hand end of the sequence. You play iteratively according to the above rule. If the sequence ever contains one term only, you wager that amount on an evens bet. If you win, you delete the term, and if you lose you append it to the sequence to obtain two terms. 

Show that, with probability 1, the game terminates with a profit of 577 x;, and that the time until termination has finite mean. This looks like another clever strategy. Show that the mean size of your largest stake before winning 1s infinite. (When Henry Labouchere was sent down from Trinity College, Cambridge, in 1852, his gambling debts excceded £6000.) 16, Here is a marlingale approach to the question of determining the mean number of tosses of a coin before the first appearance of the sequence HHH. A large casino contains infinitely many gamblers G |, Go,..., each with an initial fortune of $1. A croupier tosses a coin repeatedly. For each x, gambler G, bets as follows. Just before the nth toss he stakes his $1 on the event that the vith toss shows heads. The game is assumed fair, so that he receives a total of $p—! if he wins, where p is the probability of heads. If he wins this gamble, then he repeatedly stakes his entire current fortune on heads, at the same odds as his first gamble. At the first subsequent tail he loses his fortune and leaves the casino, penniless. Let 5, be the casino's profit (losses count negative) after the ath toss. Show that 5, is a martingale. Let N be the number of tosses before the first appearance of HHH; show that MN is a stopping time and hence find E(4V). 

Now adapt this scheme to calculate the mean time to the first appearance of the sequence HTH. VR. Let ((X_, ¥) ok > 1} be a sequence of independent identically distributed random vectors such that cach X, and ¥; takes values in the set {-1,0,1,2,...}. Suppose that E(X,) = E(¥)} = 0 and E(¥)¥)) = ec, and furthermore X, and Y, have finite non-zero variances. Let Ug and Vp be positive integers, and define (U4), Vaca) = (Un, Va) + (Xna1, Yanai) for each > 0. Let T =min{a: U,V, = 9} be the first hitting time by the random walk (U,,, V,) of the axes of Rk. Show that E(7} < oo if and only ife < 0, and that E(T) = —E(Uy Vg)/e in this case. [Hint: You might show that U,V, — cm is a martingale.| 18. The game ‘Red Now’ may be played by a single player with a well shuffled conyentional pack of 32 playing cards. At times a = 1,2,...,52 the player turns over a new card and observes its colour. Just once in the game he must say, just before exposing a card, “Red Now”. He wins the game if the next exposed card is red. Let R, be the number of red cards remaining face down after the mth card has been turned over. Show that X, = R,/{52 —n)j,0 <n < 52, defines a martingale. Show that there is no strategy for the player which results in a probability of winning different from . 19. A businessman has a redundant piece of equipment which he advertises for sale, inviting “offers over £1000". He anticipates that, each week for the foreseeable future, he will be approached by one prospective purchaser, the offers made in week 0,1,... being £1000%9, £10001, ..., where Ag, X1,.+. are independent random variables with a common density function f and finite mean. Storage of the equipment costs £1000c per week and the prevailing rate of interest is @ (> 0) per 

124 

Exercises [12.9,20]-[12.9,24] 

## Problems 

week. Explain why a sensible strategy for the businessman is to sell in the week 7, where T is a stopping time chosen so as to maximize 

T u(T) = {a +a) 7 Xp—- SOUn=l + arch, Show that this problem is equivalent to maximizing E{(1 + a)! Zr} where Z, = X, + c/a. Show that there exists a unique positive real number y with the property that 

ays f¥Oo P(Zy > y)dy, 

and that, for this value of y, the sequence Vy = {1 +@)~" max{Z,, y} constitutes a supermartingale. Deduce that the optimal strategy for the businessman is to set a target price rt (which you should specify in terms of y) and sell the first time he is offered at least this price. numberIn theof case wecks whenhe willf(x}have= 2x73to waitforxbefore= ljandeselling. =a = a,, find his target price and the expected 20. Let Z be a branching process satisfying 7) = 1, E(Z,) < Ll, and F(Z, > 2) > 0. Show that E(sup, Zn) < 4/0} — 1), where 7 is the largest root of the equation x = G(x) and G is the probability generating function of 2). 21. Matching, In a cloakroom there are K coats belonging to K people who make an attempt to leave by picking a coat at random. Those who pick their own coat leave, the rest return the coats and try again at random. Let 4 be the number of rounds of attempts until cveryone has left. Show that EN = K and var(N) = K. 22. Let W be astandard Wiener process, and define M(t) = f0 Zt W(u)du —4Wa)?. Show that M(t) is a martingale, and deduce that the expected area under the path of W until it first reaches one of the levels a (> 0) or b (< 0) is —4ab(a + d). 

23. Let Wo= (W,, Wo,..., Wa) be a d-dimensional Wiener process, the W; being independent one-dimensional Wiener processes with W; (OQ) = 0 and variance parameter a? =d7!. Let R(t)? — Ww (n? + Wo (1)? feet Witt), and show that Rit)? — tis a martingale. Deduce that the mean time to hit the sphere of Ie? with radius a is a?. 24, Let W be a standard one-dimensional Wicner process, and let 4,6 > 0, Let T be the carliest time at which W visits either of the two points -a, 6. Show that P(W(T) = 6) = a/(a + 5) and E(F) = ab, In the case a = &, find E(e*") for s > 0. 

125 

## Diffusion processes 

## 13.3 Exercises. Diffusion processes 

1. Let X = {X(t}: ¢ = O} be asimple birth-death process with parameters 4, = #4 and py» = aye. Suggest a diffusion approximation to X. 

2. Bartlett’s equation. Let 9 be a diffusion with instantaneous mean and yariance a(t, x} and bit, x), and let MU, @) = E28 PH), the moment generating function cf D(t). Use the forward diffusion equation to derive Burtlert’s equation: —aM ~falt,—|)mM+—0%b(1,—a ] a | M at a( = +3 (: = where we interpret 3 aM 8g t,— |M= t) — ( =) 2, Yat ) an 

if g(t,x) = 7% 4 yale)2”. 

3. Write down Bartlett’s equation in the case of the Wiener process having drift m and instantaneous vanance |, and solve it subject to the boundary condition D(0) = 0. 

4. Write down Bartlett's equation in the case of an Ormstein—Uhlenbeck process D having instantaneous mean a(t, x) = —x and variance b(t, x) = 1, and solve it subject to the boundary condition D0) = 0. 5. Bessel process. If W)(t), We(t), W3{t) are independent Wiener processes, then &(r) defined as R= we + w + w? is the three-dimensional Bessel process. Show that & is a Markov process. Is this result true in a general number # of dimensions? 

**==> picture [325 x 71] intentionally omitted <==**

7. If W is a Wiener process and the function g : R — BE is continuous and strictly monotone, show that g(W) is a continuous Markov process. 8. Let W bea Wiener process. Which of the following define martingales? (a) ee *¥O, by eWhr/e*), (EW - fy WO)as. 

126 

Stochastic calculus 

Exercises [13.3.9]-[13.7.1] 

9. Exponential martingale, geometric Brownian motion, Let W be a standard Wicner process and define S(t) = e#+>¥), Show that: 

(a) Sis a Markov process, 

- (b) Sis a martingale Gwith respect to the filtration gencrated by W) if and only if @ + iB = 0, and in this case E(${t}} = 1. 

10. Find the transition density for the Markov process of Exercise (9a). 

## 13.4 Exercises. First passage times 

1. Let W be astandard Wiener process and let X (¢) = exp{i0 W(t) + 5671} wherei = /—T. Show that X is a martingale with respect to the filtration given by ¥; =o ({W (uw) iw = th. 2. Let T be the (random) time at which a standard Wicner process W hits the ‘barrier’ in space-time givenby y = att+bwherea < 0, b > 0; thatis, 7 = inf(t: W(t) = at+b}. Use the resultof Exercise (1)to showthat the moment generating function of T is given by E(e¥?) = exp{—b(V a? — 2 +a)} for yr < har. You may assume that the conditions of the optional stopping theorem arc satisfied. 3, Let W be a standard Wiener process, and let 7 be the time of the last zero of W prior to timer. Show that P(Y <u) = Q/m)sin7! fuft, O<u <2. 

## 13.5 Exercise. Barriers 

1. Let D be a standard Wiener process with drift # starting from D(O0} = d > 0, and suppose that there is a reflecting barrier at the origin. Show that the density function f"(t. y) of D(t} satisfies ft, ¥) > Oast > 00 ifm > 0, whereas f(t, y) > 2|mle72!"I? for y > 0, ast > co ifm <0. 

## 13.6 Exercises. Excursions and the Brownian bridge 

1. Let W bea standard Wiener process. Show that the conditional density function of W{7), given that W(u) > Ofor 0 <u <t.is g(r) = (r/te® /29, » > 0. 

2. Show that the autocovariance function of the Brownian bridge is c(s,f) = min{s,#} —s1,0 < stl. 3. Let W beastandardWicner process, and let W(t) = Wtj—?1W (1). Show that { W (1) :O0<7< 1} is a Brownian bridge. 4. If W isa Wiener process with W (0) = 0, show that Wa) =f{1l-—nWwe/(l—s)for0 <1 <1, W(1) = 0, defines a Brownian bridge. 5. LetO <s < +t < 1. Show that the probability that the Brownian bridge has no zeros in the interval (s,t) is (2/7) cos! tt —shf/lrd —s)I. 

## 13.7 Exercises. Stochastic calculus 

1. Doob’s L2 inequality. Let W be a standard Wiener process, and show that 

Ba (maxm: Ve) < 4E(w?).2 

127 

(13.7.2]-[13.8.6] Exercises 

Diffusion processes 

2. Let W be a standard Wiener process. Fixr > O, a > 1, and let 6 = t/a. Show that 2, = a, (Wo4ia — Wis)? satisfics Z,, — ! in Mean square as n — 00. 3. Let W be a standard Wiener process. Fix t > 0,2 = 1, andlet§ = 7/n. Let Vj = Wys and Ay = Vj41 — Vj. Evaluate the limits of the following as a — oo: (a) Fi(m) = D0, ViAy, (b) f(a) = D0, Var Aj, (c) y(n) = Dy a Vpn + VpA;. (d) fafa) = DF WosdeSe 4, Let W be a standard Wiener process. Show that U(r) = e—8* w(e2"*) defines a stationary Omstein—Uhlenbeck process. 5. Let W be a standard Wiener process. Show that UV; = W; —- bss e Bey, ds defines an Ornstein-Uhlenbeck process, 

## 13.8 Exercises. The Ito integral 

In the absence of any contrary indication, W denotes a standard Wiener process, and ¥; is the smallest o-field containing all null events with respect to which every member of {[W, : 0 < u < ¢t} is measurable. 

t I 1. (a) Verify directly that f0 sdW, =1W, - i0 W, ds. (b) Verify directly that [0 t We dW, = fw? - +0| t We ds. (c) Show trae | fff)f Ws aws| 2} = 40 f mW) ds. 2. Let X; = i W, ds. Show that X is a Gaussian process, and find its autocovariance and autocortelation function. 3, Let (&, ¥, P) be a probability space, and suppose that Xp, SSX asn — oo. If GC F, show that E(Xn | 9) 3 ECX 1g). 4. Let y) and y2 be predictable step functions, and show that ma E{F ni Gh2)} = n{ vi (vat) ar), 

whenever beth sides exist. 

5. Assuming that Gaussian white noise G, = dW,/dt exists in sufficiently many senses to appear as an integrand, show by integrating the stochastic differential equation dX, = —$X; di + dW; that 

- X,=W,- Bf0 eFUWy, ds, if Xq = 0. 6. Let y be an adapted process with ||¥]| < co. Show that |//(v)|l2 = [hell 

128 

Option pricing 

Exercises [13.9.1]-[13.10.1] 

## 13.9 Exercises. It6’s formula 

In the absence of any contrary indication, W denotes a standard Wiener process, and ¥; is the smallest o-field containing all null events with respect to which every member of {W, : 0 < « < t} is measurable. 

I. Let X and ¥ be independent standard Wiener processes. Show that, with R? =Xrs + ¥7, Z=‘ f| dx‘xXRs fy| ' —Rsy, dy,* is a Wiener process. [Hint; Use Theorem (13.8.13}.] Hence show that R? satisfies R? =2fa t R, dW, +22. 

Generalize this conclusion to a dimensions. 

2. Write down the SDE obtained via Ité’s formula for the process ¥; = w; , and deduce that E(WA) = 317. 

3. Show that ¥,; = tW; is an Ité process, and write down the corresponding SDF, 4, Wiener process ona circle, Let ¥,; = e!%, Show that Y = X, + iX2 is a process on the unit circle satisfying dX, = —4X,di—X2dW, dX, =—-4X2d1+ Xi dw. 

5. Find the SDEs satisfied by the processes: (a) X; = W,/(1 +4), 

(c) [Wiener process on an ellipse] X; = acos W,;, ¥; = bsin W;, where ab # 0. 

## 13.10 Exercises. Option pricing 

In the absence of any contrary indication, W denotes a standard Wiener process, and F¥; is the smallest o-field containing all null events with respect to which every member of {W, : 0 < u < fr} is measurable. Fhe process 5; = exp((je — da?) +oaW,) is a geometric Brownian motion, and r > 0 is the interest rate. 1, {a)Let Z have the N{y, 1”) distribution. Show that E((ae* 4 a1,2 ] K I K — K)*) =ae¥*2* Gaerieast 4 ") _K® Gaeenet where ® is the N(O, |) distribution function. (b) Let Q be a probability measure under which o W is a Wicner process with drift r — y and instantaneous variance «2, Show for 0 <1 < T that Eg((Sp — K)~ | Fi) = Sie"? OO (t, $2) — KOU, 5y)) 

where 

Gy log(x/K) + & + 402)(T —2) itt, {t, 0) ee ee, 2) Pp 

g(t.x) = dy (t,x) — ONT —1. rt. x) = dy (t,x) - 0 

129 

[13.10.2]-[13.12.2] Exercises 

Diffusion processes 

2. Consider a portfolio which, at time t, holds &(1, §) units of stock and w(r, S) units of bond, and assume these quantities depend only on the values of S, for 0 < u < rt. Find the function ¥ such that the portfolio is self-financing in the three cases: 

(a) E(t, S$) = 1 for allt, S, 

{b) &(t, S) = S;, (c) &(t, S)= [0 t Sy dv. 

3. Suppose the stock price S; is itself a Wiener process and the interest rate r equals 0, so that a unit of bond has unit value for all time. In the notation of Exercise (2), which of the following define self-financing portfolios? 

- (a) tt, 8S) = Cr, S) = 1 forall ¢, S, (b) €(t, S) = 258;, wet, S) = —S? -1, (c) €(t,$) = -2, w(t, S) = fj Ss ds, (d) EG, S) = 5 Ssds. wt. 8) = — fg S2ds. 

4, An ‘Amencan call option’ differs from a European call option in that it may be exercised by the buyer at any time up to the expiry date. Show that the value of the American call option is the same as that of the corresponding European cail option, and that there is no advantage to the holder of such an option to exercise it strictly before its expiry date. 5. Show that the Black-Scholes value at time 0 of the European call option is an increasing function of the initial stock price, the exercise date, the interest rate, and the volatility, and is a decreasing function of the strike price. 

## 13.11 Exercises. Passage probabilities and potentials 

1, Let G be the closed sphere with radius € and centre at the origin of R¢ where d > 3. Let W bea d-dimensional Wiener process starting from W(0) = w ¢ G. Show that the probability that W visits G is (e/r)*—2, where r = | wl. 

2. Let G be an infinite connected graph with finite vertex degrees, Let A, be the set of vertices x which are distance ” from 0 (that is, the shortest path from x to 0 contains » edges), and let Ny, be the total number of edges joining pairs x, y of vertices with x € An, y € Ay+1. Show that a random walk on G is persistent if }°, N;! = oo. 3. Let G be aconnected graph with finite vertex degrees, and let H be a connected subgraph of G. Show that a random walk on # is persistent if a random walk on G is persistent, but that the converse is not generally true. 

## 13.12 Problems 

1. Let W beastandard Wiener process, that is, a process with independent increments and continuous sample paths such that W(s + 6) — W(s) is N(Q, ¢) for: > 0. Let & be a positive constant. Show that: 

- (a) aW (t/a) is a standard Wiener process, (b) Witt + a) — Wa) is a standard Wiener process, (c) the process Y, given by V(t) = 2W({1/t) fort > 0, V(O) = 0, is a standard Wiener process. 

2. Let X = {X(t) : ¢ > 0} be a Gaussian process with continuous sample paths, zero means, and autocovariance function c(s, f) = u(s)u(t) fors < ¢ where # and v are continuous functions. Suppose 

130 

Problems 

Exercises [13.12.3]-[13.12.9] 

that the ratio r(f) = #(z}/u(t) is continucus and strictly increasing with inverse function rt, Show that W(t) = Xoo! nivent (¢)) is a standard Wiener process on a suitable interval of time. Ife(s,t} =s(1—s) fors <¢ < 1, express X in terms of W. 3. Let B > 0, and show that Ut} = efw (e278! — 1) is an Ornstein-Uhlenbeck ptocess if W isa standard Wiener process. 4. Let V = {V(r}: ¢ = 0} be an Ornstein—-Uhlenbeck process with instantaneous mean a(t, x} = —fx where f > 0, with instantaneous variance b(f, x) = a7, and with U(0) = u. Show that V(t) is N(ue—Pt, 521 — 78") /(28)), Deduce that V (2) is asymptotically N(O, 07/8) ast > 00, and show that V is strongly stationary if V(0) is N(O, 407/8). Show that such a process is the only stationary Gaussian Markov process with continucus autocovariance function, and find its spectral density function, 

§. Let D = {P(t}: t = O} be a diffusion process with instantaneous mean a(t, x} = ax and instantaneous variance P(t, x) = Bx where a and f are positive constants. Let /9(0) = d. Show that the moment generating function of D(r) is 

M(t,0) = exp, ——“"""Jadbe% Be — e®) + 20 Find the mean and variance of P(t}, and show that P(D(t) = 0) > e7242/8 as: — oo. 6. Let 2 be an Ornstein-Uhlenbeck process with {0} = 0, and place reflecting barmiers at —c and d where c, d > 0. Find the limiting distribution of D ast > o. 7. Let Xg,X1,... be independent (0, |) variables, and show that Wi)= = Fekot—t 4 ye=2 » ——sin(kt)ykXx defines a standard Wiener process on [0, 7]. 8 Let W be a standard Wiener process with W (0) = 0. Place absorbing barriers at —6 and b, where & > 0, and let W? be W absorbed at these barriers. Show that W4{t) has density function a li <= (y — 2kB)? fy(v4) = —mS >~— Tx (-1}" k expP ¢ —-—___—_},¥ 7 -bayasb,y 

which may also be expressed as 

**==> picture [39 x 22] intentionally omitted <==**

**==> picture [189 x 27] intentionally omitted <==**

where a, = 67! sin(dam) and Ay = n*s7/ (87). Hence calculate P(supg<.<, |W(s)| > 6) for the unrestricted process W. 9. Let D be a Wiener process with drift #, and suppose that D(0) = 0. Place absorbing barriers at the points x = —a and x = 4 where a and # are positive real numbers. Show that the probability pz that the process is absorbed at —a is given by etme —1 Pa _= (im(atb) — |" 

131 

[13.12.10]-[13.12.18] Exercises 

Diffusion processes 

10. jet W be a standard Wiener process and let #(u, v) be the event that W has no zero in the interval (u,v). (a) If ab > 0, show that P(F(O, 1) | W(0) =a, Wa) = b) = 1 - 78°!" {b) If W(0) = O and 0 < ¢g = ft, = fp, show that PU( **F** ig.(fg, #2)t2)||Fg,4 Fo, 21:))41) = —————.ssin! **i** nn-! Jin;i570to,fa (c) Deduce that, if W(0) = Q@and 0 <4 < tg, then POF(0, 12) | FO.) = Jt /t. 

11. Let W be a standard Wiener process. Show that 

**==> picture [244 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
2t<br>Pi sup |W(s)| = w | = 2PQ(Wi)| = w) = = for [w] [>] [0.]<br>O<s<r w<br>**----- End of picture text -----**<br>


Set: = 2" and w = 2748/3 and use the Borel-Cantelli lemma to show that :—~) Wr) + Oa.s. as t + oo. 12. Let W be a two-dimensional Wiener process with W(0} = w, and let F be the unit circle. What is the probability that W visits the upper semicircle G of F before it visits the lower semicircle 7 

13. Let W) and Ws be independent standard Wiener processes; the pair W(t) = (Wy (1), Wott) represents the position of a particle which i experiencing Brownian motion in the plane. Jet J be some straight line in R, and let P be the point on/ which is closest to the origin O. Draw a diagram. Show that (a) the particle visits Z, with probability one, 

(b) if the particle hits / for the first time at the point R, then the distance PR (measured as positive or negative as appropriate) has the Cauchy density function f(x) = d/{r(d2+x7)}, -co < x < &, where d is the distance OP, (c) the angle POR is uniformly distributed on [— im, 5x]. 4, Let p(x + iy) = uv, y) + ius, y) be an analytic function on the complex plane with real part u(x, y) and imaginary part v(x, y), and assume that 

**==> picture [89 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
—} +{—]} =1.<br>(>ax y (>ay y<br>**----- End of picture text -----**<br>


Let (W), W2) be the planar Wicner process of Problem (13) above. Show that the pair a(W, 3), v(W,, W2) is also a planar Wiener process. 15. Let M(t) = maxg.,<; W(s), where W is a standard Wiener process. Show that M(t) — W(r) has the same distribution as M(t}. 

16. Let W be a standard Wiener process, # € BR, and let Z = {2 : W(t) = a}. Show that Z is a null set (Le., has Lebesgue measure zero) with probability one. 

EV. Let M(t) = maxocy<, W{s), where W is a standard Wiener process. Show that M(r) is attained at exactly one point in [0, ¢], with probability one. 

18. Sparre Andersen theorem. Let sy = 0 and s., = ye xj, where (xj: | = j Sn) isa given sequence of real numbers, Of the 4! permutations of (x; : 1 < 7 <n), let Ay be the number of permutations in which exactly r values of (3, : 0 < m < n) are strictly positive, and let 8, be the number of permutations in which the maximum of {(s,, : 0 < # < a) first occurs at the rth place. Show that Ap = B, forO <r <a”. [Hint: Use induction ona.j] 

132 

Exercises (13.12.19]-[13.12,24} 

## Problems 

19. Are sine laws, For the standard Wiener process W, let A be the amount of time uw during the time interval [0,7] for which W(u) > Q; let L be the time of the last visit to the origin before f; and let 2 be the time when W attains its maximum in [0,7]. Show that A, £, and R have the same distribution function F(x) = (2/7) sin! /x/t for 0 < x < +t. |Hint: Use the results of Problems (13.12.15}4{13.12.18).] 20. Let W be a standard Wiener process, and let U, be the amount of time spent below the level x {> 0) during the time interval (0, 1), thatis, UV, = fo Tw @)<x} dt. Show that U, has density function fu,UN (#)4) = ————aul =u) eex \ |pxQu 0 <u<il.1 Show also that V.onl= { sup{t <1: W, =x} ifotherwise, this set is; non-empty, has the same distribution as U/;. 21. Letsign(x) = 1 ifx > Oand sign(x) = —1 otherwise. Show that V; = to sign(W;)d Ws defines a Standard Wiener process if W is itself such a process. 22. After the level of an industrial process has been set at its desired value, it wanders in a random fashion. To counteract this the process is periodically reset to this desired value, at times 0, 7, 27,.... If W; is the deviation from the desired level, ¢ units of time after a reset, then {[W, :0 <2 < T} can be modelled by a standard Wiener process. The behaviour of the process after a reset is independent of its behaviour before the reset. While W; is outside the range (—a, a) the output from the process is unsatisfactory and a cost is incurred at rate C per unit time, The cost of each reset is R. Show that the period T which minimises the long-run average cost per unit time is T*, where 

i 2 R=C f ———Jan?a exp |( -—a21 | dt. 23. An economy is governed by the Black-Scholes model in which the stock price behaves as a geometric Brownian motion with volatility a, and there is a constant interest rate r, An investor likes to have a constant proportion y (€ (0, 1)) of the current value of her self-financing portfolio in stock and the remainder in the bond. Show that the value function of her portfolio has the form V; = f (t)S} where f(f) = cexp{(1 — yhye? + r)t} for some constant c depending on her initial wealth, 24. Let u(t, x) be twice continuously differentiable in x and once in?, for x € Randt € |0, 7]. Let W be the standard Wiener process. Show that # is a solution of the heat equation 

**==> picture [47 x 23] intentionally omitted <==**

if and only if the process U; = u(f —t, W,), O<t < T, has zero drift. 

133 

## Events and their. probabilitiesyf a 

## 1.2 Solutions. Events as sets 

1. (a) Leta € (J A;)°. Then a ¢ LJ Aj, so that a € AF for all §. Hence (U)A,)° © f) Af. Conversely,first De Morganifa ¢law()follows. Af. then a ¢ A; for every i. Hence a ¢ [J A;, and sof} AF © (U) A;)°. The (b) Applying part (a) to the family {AS : i © /}, we obtain that (UJ, AS)" = ,(A9* = 1), Ai. Taking the complement of each side yields the second law. 

2. Clearly G} ANB = (acu By, (i) ALB=ANB =(ATU BY, Gi) AAB=(A\ BUCH) A= (ASU BY U(AU BY. Now ¥ is closed under the operations of countable unions and complements, and therefore cach of these sets lies in F. 3. Letus number the players 1, 2,..., 2” inthe orderinwhich they appear in the initial table of draws. The set of victors in the first round is a point in the space V, = {1,2} x [3,4] x--- x {2" — 1, 2"}. Renumbering these victors in the same way as done for the initial draw, the set of second-round victors can be thought of as a point in the space V,_1, and so on. The sample space of all possible outcomes of the tournament may therefore be taken to be Vy x V,_1 x --- x Vj, a Set containing genn-1 22an° ghee gela points.. Should we be interested in the ultimate winner only, we may take as sample space the set {1,2,...,2”} of all possible winners. 

4. We must check that % satisfies the definition ofa o-field: (a) @ € ¥, and therefore 9 = O71 A e€ G, (b) if Ay, Az,... € F, then Uj(Ai 1 B) = (Uj As) Be G, (c) if A € F,then A° € F so that B\ (AM B) = AT NB e[GF.] Note that 3 is ao-field of subsets ofB but not ac-field of subsets of Q, since C € % does not imply thatC® = OC € G. 5. (a), (b), and (d) are identically true; (c) is true if and only if A ¢ C. 

## 1.3 Solutions. 

## Probability 

1. (1) We have (using the fact that P is a non-decreasing set function) that PAN B) = P(A) +78) -— PAU B) = P(A) + POR) - 1 = ie 

135 

[1,3.2]-[1.3.4] Solutions 

Events and their probabilities 

Also, since AN BC Aand ANB C B, PLAN &) = min{PCA), PER) = 7 These bounds are attainedin the following example. Pick a numbeat randomf **r** om{1, 2,..., 12}. Taking A = {1,2,...,9}) and B = {9, 10,11, 12}, we find that AM 8 = {9}, and so P(A) = 3, P(B) = ¥,P(AM B) = jy. To attain the upper bound for P(A M B), take A = {1,2,...,9} and 8 = {1, 2,3, 4}. {ii} Likewise we have in this case P(A U B) < minf{P(A) + P(B),1} = 1, and P(A U B) = max{P(4), P(B)} = 2. These bounds are attained in the examples above. 2. {i} We have (using the continuity property of P) that 

Pino head ever) = lim (no head in first tosses) = lim 2" = 0, nO wo 

so that F(some head turns up} = 1 — P(no head ever) = 1. (ii) Given a fixed sequence s of beads and tails of length &, we consider the sequence of tosses arranged in disjoint groups of consecutive outcomes, cach group being of length k. There is probability 2—* that any given one of these is s, independently of the others. The event {one of the first a such groups is x} is a subset of the event {s oecurs in the first ak tosses}. Hence (using the general properties of probability measures) we have that 

P(s turns up eventually) = im, P(s occurs in the first nk tosses) > lim P{s occurs as one of the first m groups) i oo =I- ,lim, P(none of the first a groups is 5) =1lim (—274)"=1. Ao 

3. Lay out the saucers in order, say as RRWWSS. The cups may be arranged in 6! ways, but since each pair of a given colour may be switched without changing the appearance, there are 6! (2!)7 = 90 distinct arrangements. By assumption these are equally likely. In how many such arrangements is no cup on a saucer of the same colour? The only acceptable arrangements in which cups of the same colour are paired off are WWSSRR and SSRRWW;, by inspection, there are a further eight alrangements in which the first pair of cups is either SW or WS, the second pair is either RS or SR, and the third cither RW or WR. Hence the required probability is 10/90 = i. 4. We prove this by induction on”, considering first the case n = 2. Certainly B = (AN B)UCBSA} is aunion of disjoint sets, so that P(B) = P(AM &)+ PCB A). Similarly AU B = AU(8\ A), and so P(A U B) = P(A) + (BY A) = P(A) + (PCB) — (AN AY}. Hence the result is true forn = 2. Let m > 2 and suppose that the result is true form < m. Then it is true for pairs of events, so that ( UUm+]1 A) 7 >(Ua31 4) + P(Am+1) — >{ (Ua)mM1 n Ans} = »(Ui’l ai) +P(Ami1) — »{ Uaiitl al Ama}. Using the induction hypothesis, we may expand the two relevant terms on the right-hand side to obtain the result. 

136 

Conditional probability 

Solutions —[1.3.5]-[1.4.1] 

Let Ay, Az, and A3 be the respective events that you fail to obtain the ultimate, penultimate, and ante-penultimate Vice-Chancellors. Then the required probability is, by symmetry, 

**==> picture [368 x 283] intentionally omitted <==**

Since at least two of the events occur with probability 3, 

**==> picture [326 x 37] intentionally omitted <==**

By a careful consideration of the first three terms in the latter series, we find that 

**==> picture [315 x 50] intentionally omitted <==**

## 1.4 Solutions. Conditional probability 

1. By the definition of conditional probability, 

**==> picture [221 x 42] intentionally omitted <==**

[1.4.2]-[1.4.5] Solutions 

Events and their probabilities 

if F(AYP(B) 4 0. Hence 

P(A|B) PCB| A) P(A) PCB) 

whence the last part is immediate. 2. Set Ag = % for notational convenience. Expand each term on the right-hand side to obtain nt rol fa Fr n r=lT1?(4-|k=17 44) = ralTI PIVPOoeAg)Ae) = (an).1 3. Let M be the event that the first coin is double-headed, & the event that it is double-tailed,and N the event that it is normal. Let H/ be the event that the lower face is a head on the ith toss, Tj the event that the upper face is a tail on the ith toss, and so on. Then, using conditional probability ad nauseam, we find: 

**==> picture [347 x 117] intentionally omitted <==**

(v) From (iv), the probability that he discards a double-headed coin is q, the probability that he discards a normal coin is i (There is of course no chance of it being double-tailed.) Hence, by conditioning on the discard, PHS) = 4SMH IM) + !PU IN) = 4$04 +33) +40wal 43-9) = 21 4. The final calculation of 3 tefers not to a single draw of onc ball from an um containing three, but rather to a composite experiment comprising more than one stage (in this case, two stages). While it is true that {two black, one white} is the only fixed collection of balls for which a random choice is black with probability a the composition of the um is ner determined prior to the final draw. After all, if Carroll’s argument were correct then it would apply also in the situation when the um originally contains just one ball, either black or white. The final probability is now 3, implying that the original ball was one half black and one half white! Carroll was himself aware of the fallacy in this argument. 5. (a) One cannot compute probabilities without knowing the rules governing the conditional probabilities. If the first door chosen conceals a goat, then the presenter has no choice in the door to be opened, since exactly one of the remaining doors conceals a goat. If the first door conceals the car, then a choice is necessary, and this is governed by the protocol of the presenter. Consider two ‘extremal’ protocols for this latter situation. () The presenter opens a door chosen at random from the two available. (ii) There is some ordering of the doors (left to right, perhaps) and the presenter opens the earlier door in this ordering which conceals a goat. Analysis of the two situations yields p = ; under {i}, and p = i under (ii). 

138 

Independence 

Solutions [1.4.6]-[1.5.3] 

Leta e 5, 21, and suppose the presenter possesses a coin which falls with heads upwards with probability 8 = 6a — 3. He flips the coin before the show, and adopts strategy (i) if and only if the coin shows heads. The probability in question is now 38 + 3{1 — B) =a. You never lose by swapping, but whether you gain depends on the presenter’s protocol. {b) Let D denote the first door chosen, and consider the following protocols: 

   - (iii) [f D conceals a goat, open it. Otherwise open one of the other two doors at random. In this case p = 0. 

   - (iv) If D conceals the car, open it. Otherwise open the unique remaining door which conceals a goat. In this case p = 1. 

- As in part (a), a randomized algorithm provides the protocol necessary for the last part. 

6. This is immediate by the definition of conditional probability. 

7. Let C; be the colour of the ith ball picked, and use the obvious notation. (a) Since each urn contains the same number n — | of balls, the second ball picked is equally likely to be any of the n(n — 1) available. One half of these balls are magenta, whence P(Cz = M) = i. (b) By conditioning on the choice of urn, 

**==> picture [296 x 28] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(Cz P(C],C2=M)  GQi-r)m—-r-1) fl 2<br>(C2 = M/C)l= = M)M)= = ———eM » orenian—lin—-2) OY/ 2EG:3<br>**----- End of picture text -----**<br>


## 1.5 Solutions. Independence 

lL. Clearly 

P(AS NM B) = P(B\ {AN B}) = P(B) — P(AN B) = P(B) — P(A)P(B) = P(AS)P(B). 

For the final part, apply the first part to the pair B, A°. rolls,2. Supposeand are thereforei < j andmindependent.<n. Ifj <For m,the thencaseAj;j =andm Am,we haveare determinedthat by distinct independent 

P(Aj; 1 Ajq) = PCith, 7th, and nth rolls show same number) 6 = 5° £2(jth and nth rolls both showr | ith shows r) = 4, = P(Ajj)P(Ajn), r=1 

as required. However, if: 4 7 # k, 

## P(A OM Ajk Aik) = ag F aig = PAY )PCAIP(AiK)- 

3. That (a) implies (b) is trivial. Suppose then that (b) holds. Consider the cutcomes numbered i1,42,---,ém, and let uj © {H, FT} for 1] < j < m. Let S; be the set of all sequences of length M = max{ij : 1 < j < m} showing u; in the i;th position. Clearly |5;| = 2~ and if}; S;| = 2”. Therefore, MS)= oM-1Sw = >1 (Ns) = “oi3M —m = 5m?I 

139 

[1.5.4]-{1.7.2] 

Solutions 

Events and their probabilities 

## so that P (1); 5;) = []j P(S)). 

4, Suppose |A| = a, |B] = 6, |AM &| = c, and A and & are independent. Then P(A M 8) = P(A)F(8), which is to say that e/p = (a/p)- (b/p), and hence ab = pc. If ab # O then p | ab ti.e., p divides ab). However, p is prime, and hence either p | a or p | &. Therefore, either A = 2 or 8 = % (or both), 

5. (a) Flip two coins; Ict A be the cvent that the first shows H, let B be the event that the second shows H, and let C be the event that they show the same. Then A and 2 are independent, but not conditionally independent given C. (b) Roll two dice; let A be the event that the smaller is 3, let B be the event that the larger is 6, and let C be the event that the smaller score is no more than 3, and the larger is 4 or more. Then A and 8 are conditionally independent given C, but not independent. (c) The definitions are equivalent if F(C)} = 1. 

6 (fm)? <4. 7 @)PANB) = g=4-4= PAP(B), and (BNC) = 3 = 4-9 = PBC). (oO) P(ANC)=04 PLAIRC). (c) Only in the trivial cases when children are either almost surely boys or almost surely girls. {dj No. 

8 No, Pfall alike) = 4. 9, P(lst shows r and sum is 7) = 5 é : i = P(Ist shows r}P(sum is 7). 

## 1.7 Solutions. Worked examples 

1. Write EF for the event that there is an open road from E to K, and EF* for the complement of this event; wnte E < F if there is an open route from E to FE, and E + F if there is none. Now {A + C} = ABM BC, so that 

**==> picture [195 x 25] intentionally omitted <==**

By a similar calculation (or otherwise) in the second case, one obtains the same answer: 

**==> picture [244 x 24] intentionally omitted <==**

2. Let A be the event of exactly one ace, and KK be the event of exactly two kings. Then P(A | KK) = P(A M KK}/P(KK)}. Now, by counting acceptable combinations, 

**==> picture [277 x 15] intentionally omitted <==**

so the required probability is 

**==> picture [187 x 20] intentionally omitted <==**

140 

Solutions [1.7.3]-1.8.2] 

## Problems 

3. First method: Suppose that the coin is being tossed by a special machine which is not switched off when the walker is absorbed. If the machine ever produces N heads in succession, then either the game finishes at this point or it is already over. From Exercise (1.3.2), such a sequence of NV heads must (with probability one) occur sconer or later. Alternative method: Write down the difference equations for pz, the probability the game finishes at 0 having started at k, and for pz, the corresponding probability that the game finishes at N; actually these two difference equations are the same, but the respective boundary conditions are different. Solve these equations and add their solutions to obtain the total 1. 

4, [tis aticky question. One of the present authors is in agreement, since if P(A | C) > P(B | C) and P(A | CS) > P(B | C%) then 

P(A) = P(A | C)P(C) + P(A | C*)P(C*) > PB | CYP(C) + PCB | CPCS) = P(B). The other author is more suspicious of the question, and points out that there is a difficulty arising from the use of the word ‘you’. In Example (1.7.10), Simpson’s paradox, whilst drug I is preferable to drug U for both males and females, it is drug IT that wins overall. 

5. Let Ly be the label of the &th card, Then, using symmetry, 

P(Lg (Le =m=m | LeLb Lb 

P(Lg =m) 1 fl | LeLb > L,Lr forfor 1 <sr kK)<k) = P(Ly—-. >L,forl<r<k)so eeem/efs akin.7 */™ 

## 1.8 Solutions to problems 

1, (a) Method I: There are 36 equally likely outcomes, and just 10 of these contain exactly one six. The answer is therefore 2 = Ae Method I: Since the throws have independent outcomes, 

P(first is 6, second is not 6) = F(first is 6)P(second is not 6) = é . , = ae 

There is an equal probability of the event {first is not 6, second is 6}. (b) A die shows an odd number with probability i by independence, P(both odd) = ; . 5 = i. (c) Write S for the sum, and {i, /} for the event that the first is i and the second j. Then P(S = 4) = P(1, 3) + P(2, 2) + PG, 1) = +. {d) Similarly 

P(S divisible by 3) = P(S = 3) + P(S = 6) + P(S = 9) + P(S = 12) = {PC1, 2) + P(2, 1)} + {P(1, 5) + P(2, 4) + P(3, 3) + P(4, 2) + P(S, 1)} + {P(3, 6) + P(4, 5) + PCS, 4) + P6, 3)} + P(6, 6) —_~2_! ~ 36 ~ 3° 

2. (a) By independence, P(a — 1 tails, followed by a head) = 2™. (b) If x is odd, P(# heads = # tails) = 0; #A denotes the cardinality of the sct A. If 1 is even, there are (n72) sequences of outcomes with ja heads and In tails. Any given sequence of heads and tails has probability 2—"; therefore P(# heads = # tails) = 27” (n/a): 

141 

[1.8.3]-[1.8.9] Solutions 

Events and their probabilities 

(c) There are () sequences containing 2 heads and nm — 2 tails. Hach sequence has probability 2—, and therefore P(exactly two heads) = (5)2-". (d)} Clearly P(at least 2 heads) + 1 — P{ne heads) ~ Ftexactly one head} = 1 — 27" — (") 277. 3. {a) Recall De Morgan's Law (Exercise (1.2.1): fy Ai = (U; Ag), which lies in F since it is the complement of a countable union of complements of sets in F. tb) #f is a o-field because: (i) @ € Fand 2 é G; therefore @ € HE. (ii) If Ay, Ag, ... isa sequence of sets belonging to both Fand 4, then their union lies in both Fand 4, which is to say that #f is closed under the operation of taking countable unions. (iii) Likewise A* is in Af if A is in both and §. {c) We display an example. Let Q=f{ab,ch, F= {fab {bch 22}, § = {la, db} {cl a Qh. Then Jf = FUG is given by # = {{a}, {c}. {a, b}. {b,c}. 2, 2}. Note that {a} ¢ H and {c} < #, but the union fa, c} is not in #f, which is therefore not a o-field. 4. In each case ? may be taken to be the set of all subsets of 82, and the probability of any member of ¥ is the sum of the probabilities of the elements therein. (a) & = {H, TR, the set of all criples of heads (H) and tails (T). With the usual assumption of independence, the probability of any given triple containing A heads andt = 3 — A tails is ph (l— py, where p is the probability of heads on each throw, (b) In the obvious notation, @ = {U, V}* = {UU, VV, UV, VU}. Also P(UU) = P(VV) = 3- } and PUY) = P(VU) = 3 °F. {c) & is the set of finite sequences oftails followed by a head, {T"H : # > O}, together with the infinite sequence T™ of tails. Now, P(T"H) = (1 — p)" p, and P(T™) = limgoeo(] — py" = Oif p £0. 5. As usual, P(A A B) = P((AU B)\ PAN B)) = PAU B)- PAN B). 

6. Clearly, by Exercise (1.4.2), 

P(AU BUC) = P((AST BEN CS) = 1 - PLAT BE NCS) =1-— PLAS | BEC P(E | CPCS). 7. (a) If A is independent of itself, then P(A) = P(A TN A) = P(A)", so that P(A) = Oor 1. (b) If F(A) = 0 then 0 = PCAN B) = F{A)P(S) for all 8. If P(A} = 1 then P(A M B) = P(B), so that P(A M 8B) = PCAP(B). & QUG= QandONe = @, and therefore 1 = PKQU a) = PK) + PS) = 1 + PS), implying that F(@)} = 0. % () O(2) = P(e | B) =0. Also Q(2) = PCS | B) = PCB) /P(B) = 1. (ii) Let A), Ao,... be disjoint members of F. Then [Aj MB : i = 1} are disjoint members of F, _ implying that O° O° real oa O° A; | =P A;| B |) = ———_=P(UP (AL 9 8)) = P(AiaOB) As). 

142 

Problems 

Solutions [1.8.10]-[1.8.13] 

Finally, since Q 1s a probability measure, 

CaNA| OQ) = ANC)>ac) = SEFAN)PIC | B)BR RANBNC)PBMC) _ BA(| BO), The order of the conditioning (C befote B, or vice versa) is thus irrelevant. 10. As usual, F(A) = P(Ukal n B;)) = SOP(AN1 Bj) = SO1 P(A | By) P(B;). 11, The first inequality is trivially true ifa = L. Let = | and assume that the inequality holds for n<m. Then ( UJm+]1 Ai) = P(Uml A) + PUAm41) — e(Ueasm1 n Ams1)) itt mtl < »(U1 ai) +P(Amii) < SO PAD.1 

**==> picture [359 x 348] intentionally omitted <==**

143 

[1.8.14]-[1.8.16] Solutions 

Events and their probabilities 

by Exercise (1.3.4). Hence 

**==> picture [328 x 29] intentionally omitted <==**

where a typical summation is over all subsets $ of {1, 2,...,#} having the required cardinality. Let A; be the event that a copy of the ith bust is obtained. Then, by symmetry, 

**==> picture [146 x 15] intentionally omitted <==**

**==> picture [368 x 161] intentionally omitted <==**

(b) Secondly, 

**==> picture [242 x 57] intentionally omitted <==**

(c) Writing D for the number shown by the first die, 

P(N PIN =2,S=4,D=1 RRG =2|S=4,D=1)= aee =7-p 7 84 “ues 6°6°476°36'8+ G16 (d) Writing M for the maximum number shown, if | < r < 6, PM(M <r)<r)=S°P(Mparead (Msr|<r [|N=f24dD . = Yeori(g=) =a«12| r (1-s)12r\-l ———I2—rr j=l f=l Finally, P(M =r) = P(M <r)— P(M <r — 1). 16. (a) w € B if and only if, forall n, » € US, A;, which is to say thatw belongs to infinitely many of the Ay. (b) w € C if and only if, for some n, w € ()%,, Ai, which is to say that « belongs to all but a finite number of the An. 

144 

Problems 

Solutions = [1.8.17]-[1.8.20] 

(c) It suffices to note that B is a countable intersection of countable unions of events, and is therefore an event. (d) We have that 

**==> picture [368 x 54] intentionally omitted <==**

**==> picture [172 x 12] intentionally omitted <==**

17. If 8, and C, are independent for all 4 then, using the fact that C, C Bp. 

P(Bn)P(Ca) = PCBn 1 Cy) = P(Cp) @ BIC) asH > co, | 

and also P(B,)P(Cy) > PCBJEF(C) as a > oo, so that P(C) = P(B3P(C), whence either F(C) = 0 or F(8) = 1 ot both. In any case P(B NC) = PLBIP(C). If An ~ Athen A = B = C 380 that P(A) equals 0 or 1. 

18. Itis standard (Lemma (1.3.5)) that P is continuous if itis countably additive. Suppose then thatP is finitely additive and continuous. Let Ay, A2,... be disjoint events. Then U7? A; = lima-+00 UT AG. so that, by continuity and finite-additivity, e(Uts, a) Ai) = lim, e(Un A) = lim, 2.f P(A?) = »oa P(A;). 

19, The network of friendship is best represented as a square with diagonals, with the corners labelled A, B, C, and D. Draw a diagram. Each link of the network is absent with probability p. We write EF for the event that a typical link EF is present, and EF“ for its complement. We write A « D for the event that A is connected to } by present links. 

**==> picture [334 x 117] intentionally omitted <==**

20. We condition on the result of the first toss. If this is a head, then we require an odd number of heads in the next x — | tosses. Similarly, if the first toss is a tail, we require an even number of heads in the next n — 1 tosses. Hence Pa = PU pe-1) + — Pipp-1 = (1 — 2p) pp-1 + P with po = 1. As an alternative to induction, we may seck a solution of the form py = A+ 82". Substitute this into the above equation to obtain A+ BA" = (1 —2p)A+ (1 — 2p) Ba"! + p 

145 

[1.8.21]-[1.8.23] 

Solutions 

Events and their probabilities 

andA+ 8 = 1. HenceA = 5, B= Las | — 2p. 21. Let A = {run ofr heads precedes run of s tails}, 8 = {first toss is a head}, and C' = {first » tosses are tails}. Then P(A | BS) =PCA | Bo CPC | BS) + P(A | BNC PICS | BS} =O 4 P(A | BVA — g® 7}, where p = 1 — gq is the probability of heads on any single toss. Similarly P(A | 2) = pro! + F(A | BC — pr). We solve for P(A | Bj and P(A | B*), and use the fact that P(A) = P(A | B)p+POA | Bq, to obtain PEAY = ap r—loo.— s pr * + qs" — pr'¢s 22. (a) Since every cherry has the same chance to be this cherry, notwithstanding the fact that five are now in the pig, the probability that the cherry in question contains a stone is a — i {b} Think about it the other way round. First a random stone is removed, and ten the pig chooses his fruit. This does not change the relevant probabilities. Let C be the event that the removed cherry contains a stone, and Ict P be the event that the pig gets at least one stone. Then P(P | C) is the probability that out of 19 cherries, 15 of which are stoned, the pig gets a stone. Therefore BYP | Cy=1- P{pig chooses only stoned cherries | C) =1- iB : i : 8 : # : tH. 23, Label the seats 1,2,..., 29 clockwise. For the sake of definiteness, we dictate that seat 1 be occupicd by a woman; this determines the scx of the occupant of every other seat. For 1 = & = 2n, let Ay be the event that seats 4, & + 1 are occupied by one of the couples (we identify scat 2n + 1 with seat 1}. The required probability is »(far)an =|- P(Uas)2n =1—S° P(A) + SOPCAN Aj) — 1 1 i i<j Now, P{Aj) = afta — 12 fale, since there are 7 couples who may occupy seats i andi +1, (1— 1}! ways of distributing the remaining » — 1 women, and (7 — 1)! ways of[distributing][the][ remaining] » — | men. Similarly, if1 <i <j; < 2a, then @-DP P(A; Aj) = n(n — Da iu li-jf| #1 0 if’—7l=1, subject to P(A, O Ag,) = 0. In general, , Pan ni (n-kY (n—B)} MAR OA) = OT ae al ifiy < ig < +) < fy andijgi — ij = 2forl = j < k, and probability[is][0.][Hence] 2n + i, — ig > 2; otherwise this B 2A n (n —k)! a1 42) =So(-1£=0 Sin. where Sy,, 18 the number of ways of choosing & non-overlapping pairs of adjacent seats. Finally, we calculate & ,. Consider first the number N;.,,, of ways of picking & non-overlapping pairs of adjacent seats froma line (rather than a circle) of m seats labelled 1, 2,..., 2. There is aone— one correspondence between the set of such arrangements and the set of ( — &)-vectors containing 

146 

Problems 

Solutions [1.8.24]-[1.8.27] 

k l’s and Gn — 2k} 0's. To see this, take such an arrangement of seats, and count 0 for an unchosen seat and | for a chosen pair of seats; the result ig such a vector. Conversely take such a vector, read its elements in order, and construct the arrangement of seats in which each 0 corresponds to an unchosen seat and each | corresponds to a chosen pair. It follows that Nein = (7%). Tuming to S;,, cither the pair 2”, 1 is chosen or it is not. If it is chosen, we require another & —1 pairs out of a line of 2m — 2 seats. If it is not chosen, we require & pairs out of a line of 2n seats. Therefore 

**==> picture [303 x 21] intentionally omitted <==**

**----- Start of picture text -----**<br>
S&Skia =N, LN _ fan—-k—-} nN an—k\  fin—k 2n<br>= VE-1,3n—2 kan = k-1 k = k nk!<br>**----- End of picture text -----**<br>


24, Think about the expernnment as laying down the b + r balls from left to right in a random order. The number of possible orderings equals the number of ways of placing the bluc balls, namely Cr). The number of ways of placing the balls so that the first & are bluc, and the next red, is the number of ways of placing the red balls so that the first is in position & + 1 and the remainder are amongst the r+6—k—1 places to the right, namely (anenmer The required result follows. The probability that the last ball is red is r/( + 6), the same as the chance of being red for the ball in any other given position in the ordering. 25, We argue by induction on the total number of balls in the urn. Let pg, be the probability that the last ball is azure, and suppose that pac = 5 whenever d,¢ > l,a@+e¢< k. Let and o be such that ao 2 latea=k+ 1. Let A; be the event thati azure balls are drawn before the first carmine ball, and let C; be the event that j carmine balls are drawn before the first azure ball. We have, by taking conditional probabilities and using the induction hypothesis, that 

**==> picture [238 x 64] intentionally omitted <==**

**==> picture [301 x 93] intentionally omitted <==**

26. (a) If she says the ace of hearts is present, then this imparts no information about the other card, which is equally likely to be any of the three other possibilities. (b} In the given protocol, interchange hearts and diamonds. 27. Writing Aif A tells the truth, and A° otherwise, etc., the only outcomes consistent with D telling the truth are ABCD, AB*C®D, AS BC*D, and A°B*CD, with a total probability of le Likewise, the only outcomes consistent with D lying are ASBSC°D*, ASBCD®, ABSCD*, and ABC‘D*, with a total probability of #. Writing S for the given statement, we have that MPIS)= PDMS) it 13 song(NS) +PDN+ RD **S** ) **B** ieB 4 

147 

[1.8.28]-[1.8.33] Solutions 

Events and their probabilities 

Eddington himself thought the answer to be 3 hence the ‘controversy’. He argued that a truthful denial leaves things unresolved, so that if, for example, B truthfully denies that C contradicts D, then we cannot deduce that C supports D. He deduced that the only sequences which are inconsistent with the given statement are ABSCD and ABSC°D*, and therefore 

**==> picture [103 x 28] intentionally omitted <==**

Which side are you on? 28. Let B, be the event that the rth yertex of a randomly selected cube is blue, and note that P(B,) = sy. By Boole’s inequality, »(Ur=8 B, ) <> P(B,)r=18 = <1, so at least 20 per cent of such cubes have only red vertices. 29. (a) P(B | A) = P(A B)/P(A) = P(A | B)P(B)/P(A) > PCB). (b) P(A | BS) = P(AN B°)/P(B*) = (P(A) — F(A N B)}/P(BS) < PCA). {c) No. Consider the case ANC = 2. 

30. The number of possible combinations of birthdays of m people is 365”; the number of combinations of different birthdays is 365!/(365 — m)!. Use your calculator for the final part. — ] r r 31. (a) ( rt )/(). n—-r+l] n r—1 r 1 r @1 / (") ; r\in-r n e . 

32. In the obvious notation, P(wS, xH, yD, zC) = (2) (3) (y) (3) / G3) . Now use your calculator. Turning to the ‘shape vector’ (w,x, y,z) with w > x > y > z, Pw, x, YZ) = 4P(wS,xH, yD,zC) ifw¢x=y=z,. 12P(wS,xH, yD,zC) ifw=x+¢yz, on counting the disjoint ways of obtaining the shapes in question. 33, Use your calculator, and divide each of the following by (*?). 

**==> picture [291 x 114] intentionally omitted <==**

**----- Start of picture text -----**<br>
13\ f4\ f12\ f4 3 13\ {4 2 1l\ /4 13\ {4\ f12\ f4 2<br>] 37 \3 1}? 24 \2 1 1}? L}/\3;\2 1}?<br>10 4 5 —10f*4). 4 EN 13\ f4\ f12 a<br>1 1 1 5 1/\3 1} \2<br>13\ /4 12\ {4 4<br>, 10 .<br>148<br>**----- End of picture text -----**<br>


Problems 

Solutions [1.8.34)]-{1.8.36] 

34. Divide each of the following by 6. 

|615!|615!|615!|
|---|---|---|
|31(2)2"|31(293"|2! GN?’|
|6!<br>,|615!<br>413121"|6! 5!<br>(42?|
|615!|||
|(5!)7|||



35. Let S, denote the event that you receive r similar answers, and 7° the event that they are correct. Denote the event that your interlocutor is a tourist by V. Then 7 1 V° = ©, and 

Sea!PITNVP(S;)NS,POSPITA P(S,)Sp || VPCVVR) Hence: (a) POT | Si) = 3 x 3/1 = 4. (b) PCT | Sa) = (3)*- $/[{GQ)?+ Gr?} 5 + 35 = 4. (c) ECT | 83) = GY #/[{Gr+ (7349 4 4] =F. (@) EXT | Ss) = GY*- 3/[{(G)*+ G4} 5 + 3] = %- (e) If the last answer differs, then the speaker is surely a tourist, so the required probability is 

**==> picture [98 x 28] intentionally omitted <==**

36. Let E (respectively W) denote the event that the answer East (respectively West) is given. (a) Using conditional probability, 

**==> picture [282 x 52] intentionally omitted <==**

(b) Likewise, one obtains for the answer EE, 

and for the answer WW, 

**==> picture [142 x 77] intentionally omitted <==**

{c) Similarly for EEE, 

**==> picture [215 x 20] intentionally omitted <==**

149 

[1.8.37]-[1.8.39] Solutions 

Events and their probabilities 

and for WWW, 

**==> picture [165 x 28] intentionally omitted <==**

**==> picture [368 x 69] intentionally omitted <==**

38, We propose to prove by induction that 

**==> picture [175 x 29] intentionally omitted <==**

There is nothing special about the choice of A, in this inequality, which will therefore hold with any suffix k playing the role of the suffix 1. Kounias’s inequality is then implied. The above inequality holds trivially when a = 1. Assume that it holds for some value of # (> 1). We have that 

**==> picture [303 x 96] intentionally omitted <==**

since P(An41 9 A1) < P(Ang1 OUPL Ar): 

39. We take n > 2. We may assume without loss of generality that the seats are labelled 1, 2,..., 2, and that the passengers are labelled by their seat assignments. Write # for the event that the last passenger finds his assigned seat to be free. et K (> 2) be the seat taken by passenger |, so that P(F) = (n— 1)7! ee? ay where a, = PF | K =k). Note thata, = 0. Passengers 2, 3,..., K—1 occupy their correct seats, Passenger K cither occupies scat |, in which case all subsequent passengers take their correct seats, or he occupies some seat F satisfying 2 > K. In the latter case, passengers K+1,K+2,...,2— 1 are correctly seated. We obtain thus that 

**==> picture [304 x 40] intentionally omitted <==**

150 

## Random variablesLa and theirLd distributionsLJ s *. 

## 2.1 Solutions. Random variables 

l. @Ifa > Ox € RB, then fw: aX(w) =< x} = fw: X(w) < x/a} © F since X is a random variable. Ifa < 0, x ] Y {@:aX{w) <x} = fo: X(e) > x/ap= J o:X{w)<—-—-——Aaz=l aon which lies in ¥ since it is the complement of a countable union of members of ¥. If a = 0, 

> fw: aX(w) <x} = { @Q ‘ifxifx ><0,0; 

in either case, the event lies in F. (ii) For w € 2, Xf) — X(w) = 0, so that Y — X is the zero random variable (that this és a random variable follows from part (i) with 2 = Q). Similarly X(w) + X(t} = 2X (w). 

2. Set ¥ = aX + 6. We have that 

**==> picture [368 x 80] intentionally omitted <==**

Tf heads occurs with probability p then, assuming the independence of outcomes, the probability of any given sequence of& heads and n—& tailsis p* (1—p)"—*. The answeris therefore (4) pe(d—pyt-*. 

4. Write H =aF 4+ (1 —a)G. Then limy-—oo A fx) = 0, limysog A(x) = 1, and clearly A is non-decreasing and right-continuous. Therefore # is a distribution function. 5. The function g(F (x)) is a distribution function whenever g is continuous and non-decreasing on 10, 1], with g(0) = 0, g(1) = 1. This is easy to check in each special case. 

151 

[2.2.1]-[2.4.1] Solutions 

Random variables and their distributions 

## 2.2 Solutions. The law of averages 

1. Let p be the potentially embarrassed fraction of the population, and suppose that each sampled individual would truthfully answer “yes” with probability p independently of all other individuals, In the modified procedure, the chance that someone says yes is p + zl —-p= xa + p). If the proportion of yes’s is now ¢, then 2 — | is a decent estimate of p. The advantage of the given procedure is that it allows individuals to answer “yes” without their being identified with certainty as haying the embarrassing property. 2, Clearly Hy + Ty =, so that (Hy — Th)f/m = (24m /n) — 1. Therefore 1 1 € Pl2p—-—l—e<-th, —T,) <2p—lt+e] =F{|-8,-—pl<-]-1 3 n 2 asm — oc, by the law of large numbers (2.2.1). 3. Let J, (x) be the indicator function of the event {X, < x}. By the law of averages, nv! ret i.(x) converges in the sense of (2.2.1) and (2.2.6) to P(X, < x) = F(x). 

## 2.3 Solutions. Discrete and continuous variables 

1. With = sup,, lam — a,_,— 11. we have that |F(x) — GO)| = | Flam) — Flam—1)| < |FG + 6) — FG — 8) for x € [@,—].4m). Hence G(x) approaches F(x) for any x at which F is continuous. 2. For y lying in the range of g, {¥ < y}={X < gD] EF 3. Certainly Y is arandom variable, using the result of the previous exercise (2). Also PY <y)=P(F (xX) <y) = P(X < FQ) = FQ) as required. If F is discontinuous then F —l@.) is not defined for all x, so that ¥ is not well defined. If F is non-decreasing and continuous, but not strictly increasing, then F—! (x) is not always defined uniquely. Such difficulties may be circumvented by defining Fl) = infly : FG) = x}. 4. The function 4f+(1—A)y is non-negative and integrable overR to 1. Finally, fg is not necessarily a density, though it may be: e.g..if f= eg =1,0<* <1 then fixdeg@) =1,0<% <1. 5. (a)Ifd > 1, then fP° cx—4 dx = c/(d — 1). Therefore f is a density function if¢ = d — I, and F(x) = |—x—@-D when this holds. Ifd < 1, then f has infinite integral and cannot therefore be a density function. ; {b) By differentiating F(x) = e* /{1 + e*), we see that F is the distribution function, and c = 1. 

## 2.4 Solutions. Worked examples 

lL fajIfy>9, 

P(X? < y) = B(X < J¥) — P(X < —¥9) = FYI) — F9). (b) We must assume that X > 0. If y > 0, 

PWV < y)=PO< X <y*) = F(y?). 

152 

Random vectors 

Solutions [2.4,2]-[2.5.6] 

(c)lf-l1<y<1, 

**==> picture [296 x 59] intentionally omitted <==**

(a) POG "(X) < y) = WX < GQ) = FIG). fo ird < y < 1, then POF (X) <= vy) = POX = F-l(y)) — F(F-'oy = y. There is a small difficulty if F is not strictly increasing, but this is overcome by defining F—!(y) = sup{x : F(x) = y}. ) (G7! (F(X) < y) = PF(X) < GQ) = GLY). 2. It is the case that, forx € RB, Fy (x) and Fz(x) approach F(x) as a + —oo, b > oo. 

## 2.5 Solutions. Random vectors 

1. Write fru = POX =x, W = w). Then fog = fo) = i fio= 5, and fy», == 0 for other pairs X,w. 

2. {a} We have that 

(b) Secondly, 

P if; (x, y} = (1, 0}, fxyQ.y)=4 1-p if(x,»)= 0, )), 0 othernvise. l—p if tr,z} = (0,0), Fx z(%,2) = Pp if (x, 2) = (1, 0), 0) otherwise. 

3. Differentiating gives fyyx, y) =e" /fr( + ye =O, y eR. 4 LetA={X <b,e< Yd) B={a<X <6, ¥ < d}. Clearly P(A) = F(b,d)— Fb}, PCB) = F(6,d)—- Fla,d), PAU B= Fi, d)— Fla, c); 

now P{AM B) = P(A) + P(B) — P(A U B), which gives the answer. Draw a map of R? and plot the Tegions of values of (X, ¥} involved. 5. The given expression equals BX =x, Y¥<y)-PX¥=x, ¥ Sy-—1= P(X =x, ¥ = y). Secondly, for] <x < y < 6, _ rv’ _ r —-x-1\" fa, y) = NG 

6. No, because # is twice differentiable with a°F /axdy <0. 

153 

[2.7,1]-[2.7.6] Solutions 

Random variables and their distributions 

## 2.7 Solutions to problems 

1. By the independence of the tosses, 

**==> picture [192 x 57] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(X > m) = P(firstm tosses are tails} = (1 — py”.<br>PX 1-Q-py*!eh ifx20<br>sx)={ 0 Cope ifxtee’<0.<br>**----- End of picture text -----**<br>


## Hence 

Remember that Lx] denotes the integer part of x. 2. (a) Tf X takes values {x; :¢ = 1} then ¥ = ppaa aia, where A; = {X = xj}. (b) Partition the real line into intervals of the form [k27", (A + 127), —oo < k =< oo, and define Xj, = VR 26 A2~™ fy jg Where ff,» is the indicator function of the event {k27" < x < (k + 1327}. Clearly Xj, is a random variable, and X»,(@} + X{w) asm — oo for all w. {c} Suppose {Xm} is a sequence of random variables such that X»(@)} ¢ X (a) for all w. Then {X <x}=[,,(X%m <x}, which is a countable intersection of events and therefore lies in F- 3. (a) We have that Oo (X+¥<x}=f] U UX <r}nty<x—-rta7')) a=l ret where Q7 Q7 is the set of of positive rationals. In the second case, if X ¥ is a positive function, then X¥ = expf{log X + log F}; now use Excreise {2.3.2} and the above. For the general case, note first that |#| is a random variable whenever # is arandom variable, since {[7| < a} = [2 = a} \ {4% < —a} fora > O. Now, ifa = O, then {X¥ <a} = [XY < OJ Ul[|XY| < a} and {XY <0} = ({X <O}N{¥ > OF) U({X > O}N{Y <O}). 

3. (a) We have that 

where Q7 Q7 is the set of of positive rationals. 

Similar relations are valid ifa < 0. 

Finally {min[X, ¥} > x}= {XX => x}O{¥ > y}, the intersection of events. (b} It is enough to check thata X + BY is arandom variable whenever a, 8 € R and X, ¥ are random variables. This follows from the argument above. If {2 is finite, we may take as basis the set {74 : A € ¥} of all indicator functions of events. 

4, (a) F3)— FG) = 5. (b) FQ) — FC) = f. (0) P(X? < X)= P(X <1) = 5. (d) P(X < 2X7) = P(X > 4) = 3. (©) P(X +X? <P) = P(X <3) $j. ()PWX<2) =P(X <27)= 327 if0<2<V2. & PX =-l=1l—p, (RX =0=0, R(X =)= 5P. 6. There are 6 intervals of 5 minutes, preceding the arrival times of buses. Each such interval has probability a — ix> so the answer is 6 - 7 — 5: 

154 

Solutions = [2.7.7 ]—|2.7.12] 

## Problems 

7. Let 7 and B be the numbers of people on given typical flights of TWA and BA. From Exercise (2.1.3), PT =k) = — — , PR=H= = a ( ) (2) (@) (a) ( ) k (=) (ss) Now P(TWA overbooked) = P(T = 10) = (;4)'°, P(BA overbooked) = P(B = 19) = 20(4)94) + ye, 

Now 

of which the latter is the larger. 8. Assuming the coins are fair, the chance of getting at least five heads is ( 5° + 6¢ 5 yo — a: 9, (a) We have that pct <xy~{ Fix) nes,ifx>0. (b}) Secondly, _ PX” <x) = 0 . ifx. <0, 1—limy¢-x F(y} fx = 0. (c) P(|X| <x) = P(-x < X <x) ifx > 0. Therefore PX) <x) = 0 . ifx. <0, P(x}—Ilimyt_x FY) if 2 0. 

(d) P(-X <x) = 1 — limy;_y F(y). 10. By the continuity of probability measures (1.3.5), 

P(X = xp) = lim P(y < X < x9) = Fao) — lim F(y) = Ftxa) — F(xo-), ¥tag ytxo 

using general properties of fF. The result follows. 

1l. Define#: = sup[x : F(x) < 4}. Then F(y) < 4 fory < m, and Fim) > 5 Gf Fon) < 5 then Fun’) < 4 for some m’ > m, by the nght-continuity of F, a contradiction). Hence m is a median, and is smallest with this property. A similar argument may be used to show that 44 = sup{x : F(x) =< 3} is a median, and is largest with this property. The set of medians is then the closed interval [m, M|. 12. Let the dice show X and ¥. Write S = X+ ¥Y and f; = F(X = 7), gj = PCY =1). Assume that BS = 2) = PS = 7) = P(S = 12) = fy. Now 

MS $2 = PX =YKY =1) = fign P(S = 12) = PUY = 6)P(Y = 6) = fege. PS =7) > P(X = PY = 6) + P(X = OY = 1) = figs + feat. Tt follows that fj 21 = jgge, and also —=P(si . => =_—g6 , —|=—f6 I -I rr ( > ns (+4 nets 155 

[2.7.13]-[2.7.14] Solutions 

Random variables and their distributions 

where x = 26/91. However x + x7) > 1 forall.x > 0, a contradiction. 13. (a) Clearly dj, satisfies (i). As for (ii), suppose that dp (F, G) = 0. Then 

**==> picture [133 x 16] intentionally omitted <==**

and 

F(y) = lim{G(y —«) —e} = G-). e Ld Now G(y—) = G(x) if y > x; taking the limit as y | x we obtain 

F(x) > lim G(y—-) = G), VEE 

implying that F(x} = G(x) for all x. Finally, if f(a} = Gi +6) +€ and G(x) = Atx + 8) 44 for all x and some ¢, 6 > 90, then F(x) = A(x +6+6€)+e€44 for all x. A similar lower bound for F(x) is valid, implying that dL (F, H) = a(F, G) +d to, ). (b) Clearly dy satisfies (1), and dpy(X, ¥) = 0 if and only if PLX = ¥} = 1. By the usual triangle inequality, P(X =) -B(Z =) < [PX =k) - PY =! + [PO HK) - PZ =), and (iii} follows by summing over k. We have that 2|P(X € A)— PY € A)j = | (P(X © A) — PCY © A)) — (PX € AS) — PLY € A)}| = paceok =k — PY =b) Jat where J4(k) equals 1 if & € A and equals —1 if k € A*. Therefore, 2|P(X € AY- P(Y € A)| < So |PX =k) - PY =4)|-lJa@| < rv (X.¥). k 

Equality holds if A= {k : F(X =) > P(Y = &4)}. 14, (a} Note that 

**==> picture [307 x 127] intentionally omitted <==**

FyQ) = yolimoo F(x,y)=1—e7%, x= 0, Fy(y)= lim FQ@,y)=1—-e ye", y>2 0. 

156 

Problems 

Solutions [2.7.15]-[2.7.20] 

15. Suppose that, for some? # j, we have p; < pj; and 8; is to the left of 4;. Write m for the position of Bj and r for the position of 8;, and consider the effect of interchanging 8; and &;. For kK <mandk > r, F(T = &) is unchanged by the move. Form < & <r, F(T > &) is decreased by an amount p; — p;, since this is the increased probability that the search is successful at the mth position. Therefore the interchange of A; and 8; is desirable. It follows that the only ordering in which P(T > &) can be reduced for no & is that ordering in which the books appear in decreasing order of probability. In the event of ties, it is of no importance how the tied books are placed. 16. Intuitively, it may scem better to go first since the first person has greater choice. This conclusion is in fact false. Denote the coins by C), Cz, C3 in order, and suppose you go second. If your opponent chooses C, then you choose C3, because F(C3 beats C)} = 2 + 2 : 3 — 58 > oe Likewise F(C, beats C2) = P(C2 beats C3) = 3 > 5 Whichever coin your opponent picks, you can arrange to have a better than evens chance of winning. 

17. Various difficultics arise in sequential decision theory, even in simple problems such as this one. The following simple argument yields the optimal policy. Suppose that you have made « unsuccessful searches “ahead” and / unsuccessful searches “behind” (if any of these searches were successful, then there is no further problem). Let A be the event that the correct direction is ahead. Then 

P(A | current knowledge) = P(ecurGst **re** ntn’ knoSno **wle** cssdge || tee) A)P(A P(current knowledge} _~ C= pita(t—(1 pia,— peta)’ which exceeds ; if and only if (1 — p)*a > (1 — pyr —««). The optimal policy is to compare (1 — p)*e with (1 - pyr ~— «). You search ahead if the former is larger and behind otherwise; in the event of a tie, do either. 18. (a) There arc ) possible layouts, of which 8+8+2 are linear. The answer is 18/ (8). (b} Each row and column must contain exactly one pawn. There are 8 possible positions in the first row, Having chosen which of these is occupied, there are 7 positions in the second row which are admissible, 6 in the third, and so one. The answer is 8!/ (@). 19. (a) The density function is f(x) = F’(x) = 2xe7*", x > 0. (b) The density function is f(x) = F’(x) = x%e7'/*, x > 0. (c) The density function is f(x} = F'(x) = 2(e* + e7)7*, x ER. (d) This is not a distribution function because F’(1} < 0. 

20. We have that rU =v) = f{ta vw =vy fu.v (4, vdudv =0. 

The random variables X, ¥ are continucus but not jointly continuous: there exists no integrable function f : [0, iz —> R such that 

## ax<x,¥sy= | 

“=Ox |Jv=0y fiavjdudv, Ox x,y <1. 

137 

## Discrete random variables 

## 3.1 Solutions. Probability mass functions 

Lo @cTl=sP2* =1, (b) C7! = 32 2 #k = Jog 2. (c) C7} = WH ko? = 2/8, (d) C7} = oP 2k kt =e? = 1. 2. (i) 3; 1 — (log 2)—}; 1 — 69 ~*: (e? — 3)/fe* — 1). (ii) 1; 1; 1; 1 and 2. (iii) It is the case that P(X even) = 377", P(X = 2k), and the answers are therefore (a) $, (b) 1 — (log 3)/(tog 4), (c) 4. (d) We have that 

eeMO 242k ai2 eer—2 i h(e? + e7*) — L, (kt 201 

> so the answer isaa3(1 —e =I “). 3. The number X of heads on the second round is the same ag if we toss all the coins twice and count the number which show heads on both occasions. Each coin shows heads twice with probability p’, so P(X = k) = (T) pc — p2yt*. 

4, Let Dy be the number of digits (to base 10) in the integer &. Then 

PY Sk) Ss P(N k|T = DIT = Dl —_2-1 Px, ISp,| 

5. (a) The assertion follows for the binemial distribution because k(a -— 4) < (mn —k + 1)(k + 1). The Poisson case is mrivial. (b) This follows from the fact that £8 > (42 — 154. (c) The geometric mass function f(k} = gp*, k>0. 

## 3.2 Solutions. Independence 

1. We have that 

> WX=1 ZS) SPX HLFHD) =Z=KX = YZ =). 

158 

independence 

Solutions [3.2.2]-[3.2.3] 

This, together with three similar equations, shows that X and 4 are independent. Likewise, Y and 7 are independent. However 

PX =1,¥ =1,Z=-1)=0¥# j = P(X= )P¥= DMZ =, so that ¥, Y, and 7 are not independent. 2 falf« > 1, 

**==> picture [265 x 24] intentionally omitted <==**

(By PCY > 4) = BEY < X) by symmetry. Also 

PCY > A)+ PCY < X}4+ POY = XJ = 1. Since PY = X)=S°PY=X =x) =) 027.2% = 5, x a we have that P(¥ >» X} = }. (c) % by part (b). 

**==> picture [307 x 171] intentionally omitted <==**

**==> picture [317 x 183] intentionally omitted <==**

159 

[3.2.4]-[3.2.5] Solutions 

Discrete random variables 

**==> picture [314 x 50] intentionally omitted <==**

4. (a) Either substitute p) = pp = p3 = 3 in the result of Exercise (3b}, or argue as follows, with the obvious notation. The event {A < B < C} occurs only if one of the following occurs on the first round: 

(i) A and B both rolled 6, 

Gi) A relled 6, B and C did not, (i) none rolled 6. Hence, using conditional probabilitics, 

## P(A < B <C)= (1)? 4 3(3)?Pcw < €) 4+ (2)°P(A < B << C), 

In calculating F(B < C) we may ignore A’s rolls, and an argument similar to the above tells us that 

PB <C)== (5)(5\?E(B <C)+&.i Hence P(# < Ch== 7p6 yieldingyielding F(A<B<C)=— fagr-216 (b) One may argue as above. Alternatively, let V be the total number of rolls before the first 6 appears. The probability that A rolls the first 6 is P(N3 €{1,.4,7....} —_= > (2)°"h§,k-1l1 _= #8.36 k=1,4,7,... 

Once A has thrown the first 6, the game restarts with the players rolling in order BCABCA..,. Hence the probability that B rolls the next 6 is 28 also, and similarly for the probability that C throws the third 6. The answer is therefore (38)*, 5. The vector (—X;,: 1 <r 5 #) has the same joint distribution as (X; : 1 <r < #), and the claim follows. Let X +2 and ¥ + 2 have joint mass function f, where f;; 1s the (/, /)th entry in the matrix 

**==> picture [125 x 40] intentionally omitted <==**

**----- Start of picture text -----**<br>
11i<br>6TZ 13<br>0 2 ¢ |, Isiys3.<br>1d 1<br>6 12 12<br>**----- End of picture text -----**<br>


Then 

BX +¥=-D=L4p= PK Y=2). 

160 

Expectation 

Solutions [3,3.1]-[3.3.3] 

## 3.3 Solutions. Expectation 

I. {a)No! (bh) Let X have mass function: f(-1) = $, f(4) = $, #2) = §. Then E(X)=-$+$+$8=1=-$4+843 =E1/X). 

2. (a) If you have already 7 distinct types of object, the probability that the next packet contains a different type is (c — j)}/c, and the probability that it does not is j/c. Hence the number of days required has the geometric distribution with parameter (c — j)/c; this distribution has mean ¢/(e — j). (b) The time required to collect all the types is the sum of the successive times to collect cach new type. The mean is therefore 

**==> picture [81 x 31] intentionally omitted <==**

**==> picture [369 x 98] intentionally omitted <==**

We claiin that the family {4;; : i <j} is pairwise independent. The crucial calculation for this is as follows: iff < 7 < k then 6 E(4i; jx) = PG, j, andk throw same number) = S~ (4)? = 4 = EU )ECe)r=1 Hence . var(S) fi = yar (xt<] 1;) = dot<f vari) = (;) var(Z12)} by symmetry. But var(/,}2) = g(t — 3). (b) Let X;; be the common score of players i and j, so that X;; = if their scores are different. This time the total score is S = $0; . ; Xij, and 2 n a\1l 7 7 fn (°) (12) (5) 62 12 (;) The X;; are not pairwise independent, and you have to slog it out thus: var(S) = E (x xy) 2 — 4(S)* i<j 2 2 ~= (" \acx?(7 Je xi X23)+ ¢ |" ™) _ f\ vec (2) (* hg JOMBRe™ Veg JOO 12023 2 2 3 0 127 \2 315 fn 35 fn 144 \2 432 \3 

161 

[3.3.4]-{3.4.1] Solutions 

Discrete random variables 

4, Theexpected reward is 77° 2-* .2% — 90, If your utility function is #, then your ‘fair’ entrance fee is ye 2-*y(2*), For example, if w(k) = c(1 — k~*) fork = 1, where c, a > O, then the fair fee is ey5k_ ak, k _ _ l k=1 2k -2°-%) = (1 = =i) This fee is certainly not ‘fair’ for the person offering the wager, unless possibly he is a noted philanthropist. 

5. We have that E(X%) = S792.) 2% /{x(e + 1], which is finite if and only if < 1. 

6. Clearly 

## vara + X) = E({(a +X) -E@ + X)}*) = B({X — E(X)P) = var(X). 

7. Foreach r, bet {1 + (r)}~! on horse r. If the rth horse wins, your payotf is [7(r) + 1}{1 + m(r)}"! = 1, which is in excess of your total stake 37,{a (&) + UT! 8 We may assume that: (a) after any given roll of the dic, your decision whether or not to stop depends only on the value V of the current roll; (b) if it is optimal to stop for V = r, then it is also optimal to stop when V > r. 

Consider the strategy: stop the first time that the die shows r or greater. Let §(r) be the expected score achieved by following this stategy. By elementary calculations, 

S(6) = 6- F(6 appears before 1) + 1- P(1 appears before 6) = Z, 

and similarly $(5) = 4, 5(4) = 4, S(3) = 12, S(2) = 4. The optimal strategy is therefore to stop at the first throw showing 4, 5, or 6. Similar arguments may be used to show that ‘stop at 5 or 6’ is the rule to maximize the expected squared score. 

9, Proceeding as in Exercise (8), we find the expected returns for the same strategics to be: 

## S@)=$-3e, SS)=4-2, S44 =4-Fe, SH=P-$e, SM=aF Re. We= }. it is best to stop when the score is at least 4; if ¢ = 1, you should stop when the score is at least 3. The respective expected scores are Z and iB. 

3.4 Solutions. Indicators and matching 1, Let £; be the indicator function of the event that the outcome of the (j + 1)th toss is different from the outcome of the jth toss. The number & of distinct runs is given by R = 1+ am 1 ij. Hence 

E(R) = 14+ (2 — DEG@)) = 14 ( — 1)2pg, 

**==> picture [340 x 69] intentionally omitted <==**

162 

indicators and matching 

Solutions [3.4.2]-[3.4,5] 

Now E(i)) = 2pg and E(?, i) = pq + pa = pq, and therefore 

var(R) = var(R — 1) = (a ~ EU) + 2(n -— DEC) - {(n - 1) + 2 — DEC)? = 2pq(2a — 3 — 2pg@Gn — 5)). 

**==> picture [369 x 173] intentionally omitted <==**

## Hence 

**==> picture [334 x 121] intentionally omitted <==**

**----- Start of picture text -----**<br>
var(T) = k(n + D{EOn 4+} + pyth — 1I)Gn +2) - Gk(n + )} = qx(n + Lk(n - &).<br>Each couple survives with probability<br>{2n —m  2/@)2n ( =)m ( 7)m<br> required mean is mean is is nt m<br>n( 1—- —\{,-—__}.an) ( on — :)<br>**----- End of picture text -----**<br>


3. Each couple survives with probability 

## so the required mean is mean is is 

4. Any given red ball is in urn & after stage & if and only if it has been selected an even number of times. The probability of this is = KTPk\ NBlym Rl\k-m 1 n1, a1 aly a17 maven ()are-p=3{[0-D-y [0-2-3 =31 {b+ (1-5).25% and the mean number of such red balls is # times this probability. 5. Label the edges and vertices as in Figure 3.1, The structure function is fQ)= Xs +0 - xo {a — X1)X4[X3 + (1 — X3}X2Xo] +X, [Xo + (1 = X2)(X3(Xo + Xatl - Xo)))| \ 

163 

[3.4.6]-[3.4.9] Solutions 

Discrete random variables 

**==> picture [166 x 121] intentionally omitted <==**

**----- Start of picture text -----**<br>
2 t<br>|xX |<br>5 4<br>Figure 3.1. The network with source s and sink f.<br>**----- End of picture text -----**<br>


Por the reliability, see Problem (1.8.19a). 6. ‘The structure function is ffs), the indicator function of {$ > &} where $ = el Xe. The reliability is therefore 377, (7) p'(1 - py. 

7. Independently colour each vertex livid or bronze with probability 5 each, and let £ be the random set of livid vertices. Then EN; = AIB|. There must exist one or more possible values of Np which are at least as large as its mean. 8. Let J, be the indicator function that the rth pair have opposite polarity, so that X¥ = 1+ 3°"7 I fy. Wedia.have that PU, = 1) = 4 and PZ, = 1,4) = 1) = 4, whence £X = 4(m 4+ 1) and varX = 9. (a) Let A; be the event that the integeri remains in the ith position. Then P(U Ar) = DUP(Ar) — DU P(Ar 9 As) to + cpr te(()4, r=1 Fr Pag Fr =n] fi rrl re oe Oe ee l fn (5) ata — 1) CD al . Therefore the number M7 of matches satisfies P(M(M=0)== 0)Fate= 1)"HDS. Now r PM =ry= (") P (r given numbers match, and the remaining » — r are deranged) eerin—ry!al ee n—r)!a! ——-—4+.---4(-1)"2!fl 3!1 a):_ (a -r)!1 

(b) n+l day. = S #{derangements with | in the rth place} rF=2 = n{#{derangements which swap 1 with 2} + #{derangements in which | is in the 2nd place and 2 is not in the |st place} } = Ady} + ndy, 

164 

Solutions [3.5.1]-[3.6.2] 

## Dependence 

where #A denotes the cardinality of the set A, By rearrangement, d,4.1 — (a+ dn = —(dn —nd,_1). Sct u, = dy, — nd,_) and note that 42 = 1, to obtain u, = (—1)", 2 > 2, and hence 

**==> picture [97 x 10] intentionally omitted <==**

**----- Start of picture text -----**<br>
ata! nf!<br>**----- End of picture text -----**<br>


Now divide by #! to obtain the results above. 

## 3.5 Solutions. Examples of discrete variables 

1. There are n!/(m)!n2!---a,!) Sequences of outcomes in which the ith possible outcome occurs n; times for cach i. The probability of any such sequence is pj! p57 --- pj, and the result follows. 2. The total number # of heads satisfies PH(H == x) — n=xdP~ ° — x|N=aP(N— ° a =n)= = n=XS70fn{ [pt71 — pypy * —_ateA _ a QGpyte™*? > {A — p)}r*%e Alp) (n — x)! The last summation equals 1, since it is the sum of the values of the Poisson mass function with parameter A(] — p). 3. dpyfdd = pa — pn where p_; = 0. Hence (2/daj)P(X <n) = pafa). 4, The probability of a marked animal in the nth place is a/b. Conditional on this event, the chance of n — 1 preceding places containing m — 1 marked and n — m unmarked animals is a—1 b-a b-1 m—-l}\n—m a-1p 

as required. Now let X; be the number of unmarked animals between the j — Ith and jth marked animals, if all were caught. By symmetry, EX; = (6 — a)/(a + 1), whence EX = m{EX) +1) = m(b + 1)/(a + 1). 

## 3.6 Solutions. Dependence 

1. Remembering Problem (2.7.3b), it suffices to show that var(aX + bY) < oo if a,b € R and var(X), var(Y} < oo, Now, 

**==> picture [234 x 71] intentionally omitted <==**

where we have used the Cauchy—Schwarz inequality (3.6.9) applied to X — E(X), ¥ — 4(Y). 2. Let N; be the number of times the ith outcome occurs. Then N; has the binomial distribution with parameters 2 and p;. 

165 

[3.6.3]-[3.6.8] Solutions 

Discrete random variables 

3. Forx = 1,2,..., 

**==> picture [375 x 201] intentionally omitted <==**

where we have used the Cauchy—Schwarz inequality. 5. (a) logy < y — | with equality if and only if y = |. Therefore, x x E (log fxialQQ)7 <2Lxi | 0, 

with equality if and only if fy = fr. (b) This holds likewise, with equality if and only if f(x. ¥) = fx (x) f(y) for all x, y, which is to say that X and ¥ are independent. 

**==> picture [369 x 229] intentionally omitted <==**

166 

Conditional distributions and conditional expectation 

Solutions [3.7.1]~[3.7.4] 

Git) BK $Y = 1) = Le><) LEVENor(r — 1)(2a)" Lag, Now 3(X) = BY), and therefore E(X) =a + 4. r=] Ft 

## 3.7 Solutions. Conditional distributions and conditional expectation 

1. (a) We have that 

**==> picture [344 x 73] intentionally omitted <==**

Parts (b}-(e) are verified by similar trivial calculations. Turning to (6, 

**==> picture [344 x 109] intentionally omitted <==**

2. If d and w are two such functions then Z(O(X) — w(X))g(X)) = 0 for any suitable g. Setting a{X) = Nx=x; for any x € R such that P(X = x) > O, we obtain d(x) = yx). Therefore P(X) = ¥(X) = 1. 3. We do not seriously expect you to want to do this one. However, if you insist, the method is to check in each case that both sides satisfy the appropriate definition, and then to appcal to uniqueness, deducing that the sides are almost surely equal (see Williams 1991, p. 88). 

4. The natural definition is given by 

var(¥ |X =x) =2({¥ —2(Y | X =x)}"|X =). 

Now, 

. 

var(Y) = EY — ZY}2) =E E({¥ —E(Y | X)+2(¥ | X)—EY}*| x)] = E(var(Y | X)) + var (E(¥ | X)) . since the mean of E{Y | X) is EY, and the cross product is, by Exercise (le), 

ae[a({¥ - BY | X)} {EW |X) - EY}| x)| = 23|{EY | X) — EY}E{¥ — BY | X)| x}] =0 167 

[3.7.5]-[3.7.10] Solutions 

Discrete random variables 

**==> picture [310 x 131] intentionally omitted <==**

6. Clearly 2(S |N =a) = e(52%:)i=]fn = jn, and hence E(S | ¥) = wN. It follows that 205} = E{E(§ | Nj} = EQN). 7. A robot passed is in fact faulty with probability 7 = {@(1 — 4)}/(1 — ¢4). Thus the number of faulty passed robots, given Y, is bin(a — ¥, 3), with mean (nm — PGC — 4)}/C1 — 68). Hence 

**==> picture [131 x 17] intentionally omitted <==**

8. (a) Let # be the family size, #, the indicator that the rth child is female, and jz, the indicator of a male. The numbers G, 8 of girls and boys satisfy Ht a G= Soe, B= So ur, E(G)= Am = F(A). ral r=] 

{It will be shown later that the result remains true for random m under reasonable conditions.) We have not used the property of independence. (b) With M the event that the selected child is male, 

**==> picture [176 x 29] intentionally omitted <==**

## The independence is necessary for this argument. 

9. Conditional expectation is defined in terms of the conditional distribution, so the first step is not justified. Even if this step were accepted, the second equality is generally false. 10. By conditioning on X,_1, 

EXn = E[3(Xp | Xp—1)] = E[p(Xq_1 + 1) + (1 — p)(Xy-1 + + Xn) where X,, has the same distribution as X,. Hence EX, = (1 + EX,—1)/p. Solve this subject to EX, =p lh. 

168 

Sums of random variables 

Solutions [3.8.1]-[3.8.5] 

## 3.8 Solutions. Sums of random variables 

**==> picture [298 x 109] intentionally omitted <==**

**==> picture [316 x 243] intentionally omitted <==**

4, Repeatedly flip a coin that shows heads with probability p. Let X, be the number of flips after the r — 1th head up to, and including, the rth. Then X; is geometnc with parameter p. The number of flips 4 to obtain x heads is negative binomial, and Z = any X, by construction. 5. Sam. Let X, be the number of sixes shown by 6a dice, 30 that X,41 = Xn + ¥ where ¥ has the same distribution as X, and is independent of X,. Then, 

6 P(Xngi zatl= So PX, entl-RY =r) r=0 6 . =P(Xn=n) + So [P(Xn 2 tl 1) — Pin = IBY =r). r=0) We set g{k) = P(X, = &) and use the fact, easily proved, that g(a) > g(a — 1) > --- > g(a — 3) to find that the last sum is no bigger than 

**==> picture [168 x 29] intentionally omitted <==**

169 

13.8.6]-[3.9.2] Solutions 

Discrete random variables 

**==> picture [379 x 134] intentionally omitted <==**

**----- Start of picture text -----**<br>
The claim follows since E(Y¥) = 1,<br>—<br>6 1 Ayah t 4 ~ ginje 4 ~n-l<br>(i) LHS = So nginje*a" fal =a > @op = RHS.<br>n=0 n=l<br>(ii) Conditioning on NV and Xy,<br>LHS = E(2(Sg(S) | N)) = E{NE(Xyg(S)|N)}<br>—AsvaA a-l ‘<br>= s-nh wo!evr> foele(dral Xp +x)) dF(x)<br>— a [xB (es +x)) dF (x) = RHS.<br>**----- End of picture text -----**<br>


## 3.9 Solutions. Simple random walk 

1, (a) Consider an infinite sequence of tosses of a coin, any one of which tums up heads with probability p. With probability one there will appear a run of NV heads sooner or later. If the coin tosses are ‘driving’ the random walk, then absorption occurs no later than this run, so that ultimate absorption is (almost surely} certain. [et 5 be the number of tosses before the first run of A’ heads. Certainly PCS > Nr} < U1 - py, since Nr tosses may be divided into r blocks of NV tosses, cach of which is such a run with probability p“. Hence P(S = 8) < (1 ~ p% 4/1) and in particular E(S*) < 00 forall & > UL. By the above argument, E(T*) < 90 also. 2 If Sg = & then the first step X1 satisfies POX) = 1) wy = 2POX, = DPECWDROW I |X) =D)= 1 Pet KW) Pk 

Let T be the duration of the walk. Then 

**==> picture [257 x 89] intentionally omitted <==**

as required. Certainly Jp = 0. If p = i then py = 1 — (k/ iN), so the difference equation becomes (N —k — VN) deg — 20N — Wg HIN —k FDA = 2k — NY) forl =k <= N — 1. Setting ay = (N ~ &)Jy, we obtain Wey] — 2a, tug | = KN), with gcneral solution z, = A+ Bk — (N — k)* for constants A and B. Now up = «y = 0, and therefore A = 4N?, B = —4N?, implying that Jp = 4{N? —(N ~k)?},0<k <N. 

170 

counting sample paths 

Solutions [3,9.3]-[3.10.3] 

## Random walk: 

3. The recurrence relation may be established as in Exercise (2). Set a, = (pk — p®)4, and use the fact that py = (p* — p%)/d — p™) where p = q/p, to obtain pug — (1 — rug + qur—1 = p% — pk. The solution is uy = A+ Bok + PtPk(p*s A + Ny P-@ for constants A and B. The boundary conditions, ug = “x = 0, yield the answer. 4, Conditioning in the obvious way on the result of the first toss, we obtain Pmn = PPm-1,n +0 — P)Pmn-1s ifm,n > 1. The boundary conditions are p,q = 0, po, = lo ifm,a = 1. 5. Let ¥ be the number of negative steps of the walk up to absorption. Then E(X + Y) = Dy and x-r=~ {| N—k_-k ifif the the walk walk is is absorbed absorbed atat WV, 0. Hence W(X — ¥) =(N —k){1 — pz) — kpg, and solving for EX gives the result. 

## 3.10 Solutions. Random walk: counting sample paths on the first step X1, P(T = 2n) = S(T = 2n |X); =1)+ SET = 2n |X, =—1) = 5 f-1@n—1)+ 5fi@n—1) 

1. Conditioning on the first step X1, 

where f},(m) is the probability that the first passage to b of a symmetric walk, starting from 0, takes place at time m. From the hitting time theorem (3.10.14), 

**==> picture [369 x 90] intentionally omitted <==**

2. By equation (3.10.13) of PRP, for r > 0, 

P(Mn =r) = P(Mn > r) ~ P(Mn =r +1) = 2P(Sa =r +1) +F(S, =r) - 2P(Sa > +2) - P(Snh =r t+ 1) = P(S, =r) + P(S, =r +1) = max{P(S, =r), (Sn =r + 1)} since only one of these two terms is non-zero. 

3. By considering the random walk reversed, we see that the probability of a first visit to 52, at time 2k is the same as the probability of a last visit to So at time 2m — 2k. The result is then immediate from the arc sine law (3.10.19) for the last visit to the origin. 

171 

[3.11.1]-[3.11.4] Solutions 

Discrete random variables 

## 3.11 Solutions to problems 

1. {a) Clearly, for all a, b € R, 

**==> picture [239 x 102] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(g(X) =a, h(¥) = b) = S> P(X =x,Y=y9)<br>ex)-ashy)=b<br>= So P(X = x)P(Y = y)<br>gixaahyy)=b<br>= S PWx=x) YO w=»)<br>x:g(x)=a yih(y)=h<br>= P(g(X) = a)PC(A(Y) = 5).<br>**----- End of picture text -----**<br>


(b) See the definition (3.2.1) of independence. (c) The only remaining part which requires proof is that X and ¥ are independent if fy y(x, y) = g(x)aCy) for all x, y € R. Suppose then that this holds. Then 

fx) = S30 fev. 9) = 8G) 0h), frO)0 = SO fxr Gy) =O)2 eG). ¥ ¥ x x Now 1= >> fx) = So g@) SOA). x x ¥ so that fx @)Fv 0) = BOA) D> 86) $7 a(y) = g@)AW) = fx, y)x ¥ 2. If 2(X7) = 30, x7P(X = x) = O then P(X = x) = O forx # 0. Hence (X = 0) = J. Therefore, if var(X) = 0, it follows that P(X — EX = 0) = 1. 3. {a) 

**==> picture [332 x 134] intentionally omitted <==**

4, (a)Clearly fy (i) = fy) = 3 fori = 1,2,3. (b) (X+¥)(w)) = 3, (X+Y¥)(w2) = 5,(X+¥)(w3) = 4, and therefore fyy (i) = 3 fori = 3,4,5. (c) (X ¥} (wy) = 2, (X Y)(w2) = 6, (X ¥Y)(w3) = 3, and therefore fyy(@)} = ; fori = 2, 3,6. 

172 

Problems 

Solutions [3.11.5]-[3.11.8] 

(d) Similarly fyx;y@) = 4 fori = 5, $.3. (e) friz@.|2) = MY = 2,2= = 2)  _"F(a) 1 F(Z = 2) Pio, Ue) 2 and similarly fy)z(3 | 2) = 7 fy|z( | 1) = 1, and other values are 0. (6) Likewise fzjy(2 | 2) = fzjy(213) = fay | D=1. 5. (a Sk—— =k Sf— — ——1 p =k, and[therefore] & = 1. (b) 37. An = kE(—a} where ¢ is the Riemann zeta function, and we require @ < —| for the sum to converge. In this case k = ¢(—a)7!. 6. (a) We have that n RTA Ak pk ay WX +¥ =n)= k=O> P(X =n-WPY =k) = Goerk=0 e*A ef éeSntTe (Hnk) _ eTHAn! + ieHO” 

**==> picture [313 x 51] intentionally omitted <==**

Hence the conditional distribution is binfa, 4/(A + 44)). 7. (1) We have that 

**==> picture [82 x 51] intentionally omitted <==**

(ii) Many random variables of interest are ‘waiting times’, i.¢., the time one must wait before the occurrence of some cvent A of interest. If such a time is geometric, the lack-of-memory property states that, given that A has not occurred by time #, the time to wait for A starting from # has the same distribution as it did to start with. With sufficient imagination this can be interpreted as a failure of memory by the process giving rise to A. (ii) No. This is because, by the above, any such process satisfies G(k + 2) = G(A)G() where Gin) = P(X > n). Hence G(k + 1) = G(1)*+! and X is geometric. 

8, Clearly, 

**==> picture [261 x 121] intentionally omitted <==**

[3.11.9]-[3.11.13] Solutions 

Discrete random variables 

**==> picture [333 x 138] intentionally omitted <==**

in agrecment with Problem (1.8.20). 10. There are (?) ways of choosing & blue balls, and (N7P) ways of choosing n — k red balls. The total number of ways of choosing n balls is (¥), and the claim follows. Finally, 

**==> picture [293 x 114] intentionally omitted <==**

11. Using the result of Problem (3.11.8), 

P(X =k | X+ Y= N) = **P** COX =)P(¥SHEE =N—kCis) P(X + ¥ =N) _~ fra Ci)Z (wig) ogpY_ Rg Nw")_ i)2 . 12. (a) 3{X) = c+d,E(Y) = 6+ da, and E(X¥Y) = d,so cov(X, ¥) = d —(c + d)(b + d), and X and Y are uncorrelated if and only if this equals 0. (b) For independence, we require f(i, 7) = P(X = i)P(Y = j) for all i, 7, which is to say that a@={at+d)\(at+e) b=(a+b)(b4+d), cH{c+a)ate), d=(b+d\et+d). Now 4 +6+c¢+d = 1, and with a little work one sces that any one of these relations implies the other three. Therefore X and Y are independent if and only if d = (b+ ¢)(c +d}, the same condition as for uncorrelatedness. 13. (a) We have that 

**==> picture [340 x 52] intentionally omitted <==**

## Problems Solutions [3.11.14]-[3.11.14] 

(b} First method. Let N be the number of balls drawn. Then, by (a), 

r Yr Z(N) = $~ P(N > n) = S~ P(firstn balls are red) n=0 az ~L4 -S r r-l ro-ntl => rt! (6+r-—a)! a=0 berbtr—1 b4+r—-n+l n=0 —(64+r)! (r—n)! _=7—, = —___, G4rte! 3G\ ("7")6 b+rtlb+1 where we have used the combinatorial identity $77_, ("5") = (Gee). To see this, either use the simple identity (,*,) + (7) = (**") repeatedly, or argue as follows. Changing the order of summation, we find that oO r n+b 1 oO a+b r=06— so n=0 b 1-2 n=0 b _ OO b+r+l = a(] — x) Ot) 2 mT r pay r=0 by the (negative) binomial theorem. Equating coefficients of x’, we obtain the required identity. Second method. Writing m(é, r) for the mean in question, and conditioning on the colour of the first ball, we find that m(b.r)b,r) = ——barb th I +m@,rb,r — 1}}——.Direi With appropriate boundary conditions anda little effort, one may obtain the result. Third method. Withdraw all the balls, and let N; be the number of red balls drawn between the ith and (@ + 1)th blue ball (No = NV’, and Np is defined analogously). Think of a possible ‘colour sequence’ as comprising r reds, split by 6 blucs into & + 1 red sequences. There is a one-one correspondence between the set of such sequences with No = i, Ny = j (for given i, j, #1) and the set of such sequences with No = f, Nm = i; just interchange the ‘Oth’ red run with the mth red run. In particular E(No) = E(Nm) for all m. Now No + Ny +-+-+ Np =r, so that E(Ny,) = 7/{b + 1), whence the claim is immediate. (c) We use the notation just introduced. In addition, let By be the number of blue balls remaining after the removal of the last red bal). The length of the last ‘colour run’ is Wy, + &,, only one of which is non-zero. The answer is therefore r/(6 + 1) + 5/(@ + 1), by the argument of the third solution to part (b). 

14. (a) We have that E(X,) = px and var(X,) = pz(l — pz), and the claims follow in the usual way, the first by the linearity of E and the second by the independence of the X;; see Theorems (3.3.8) and (3.3.11). (b) Let s = $°; py, and let Z be a random variable taking each of the values p), p2,..-. Pn with equal probability n—!. Now E(Z2) — E(Z)* = var(Z) > 0, so that Yora jet= (Oia)7 =nt with equality if and only if Z is (almost surely) constant, which is to say that py = p2 =-+-- = pn. Hence Ss 5 var(¥) = }° pe ~ D> pg s8 - ~- k k n 

175 

[3.11.15]-[3.11.18] Solutions 

Discrete randam variables 

with equality if and only if p) = po =--- = PaEssentially the same route may be followed using a Lagrange multiplier. (c) This conclusion is not contrary to informed intuition, but experience shows it to be contrary to much uninformed intuition. 15. A matrix V has zero determinant if and only if it is singular, that is to say if and only if there is a non-zero vector x such that x¥x' = 0. However, 

**==> picture [157 x 27] intentionally omitted <==**

Hence, by the result of Problem (3.11.2), 37, xg (X% — EX,)} is constant with probability one, and the result follows. 

16. The random variables ¥ + ¥ and |X — ¥| are uncorrelated since cov(X + ¥,[X — ¥]) =E{(X + Y)|X — ¥|} —E(X + PEUX - ¥)) a=_tqg-1-5=0.| 1 1T_ 

## However, 

**==> picture [367 x 245] intentionally omitted <==**

which tends to el prt as i > 00. 

18. (a}Let ¥), Yo,..., Y, be Bernoulli with parameter pz, and Z|, 29,..., Z, Bernoulli with parameter p) / pz, and suppose the usual independence. Define A; = Y; Z;,a Bernoulli random variable that has parameter P(A; = 1) = PC¥; = IQP(2; = 1) = py. Now (Aq, Ao,...,An) = (F1, ¥o,...,¥n} so that f(A) < f(¥). Hence e(py) = ECF(A)) < ECF(X)) = e(p2). {b) Suppose first that h = 1, and let X and X' be independent Bernoulli variables with parameter p. We claim that {£(X) — F(X} {a(X) — g(X')} = 9; 

176 

Problems 

Solutions [3.11.19]-[3.11.19] 

to sec this consider the three cases ¥ = X', X < X',X > X’ separately, using the fact that f and g are increasing. Taking expectations, we obtain 

E(1F(X) — FOX Ha — g(X))) = 9, 

which may be expanded to find that 

0 < E(f(X)g(X)) ~ SCF X9g(X)) — E(FOD (XD) FEL) 8(X’)) = 2B (F(X) a(X)) — ELFXE(RED)} by the properties of X and X’. Suppose that the result is valid for all # satisfying a < k where k > 2. Now (x) 2(f(X)g(X)) = E {E(f(X)g(X)! X41, Xa... Xe)} here, the conditional expectation given X1, Xz, ..., X;—1 is defined in very much the same way as in Definition (3.7.3), with broadly similar properties, in parlicular Theorem (3.7.4); see also Exercises (3.7.1, 3). If X,,X9,..., 4,1 are given, then fCX) and g(X) may be thought of as increasing functions of the single remaining variable X,, and therefore EC FOOD | Xi, MOyeees Xx) = E(f(X) | X1.X4,..-5 X,—-1)E(g(¥) |X, X, peog Xz_4) by the induction hypothesis. Furthermore £'OS) = SCF00 1X1, Xo... Xe), 9 (K) = E(g(X) | X1, X2,-.-, Xe-1), are increasing functions of thek—1 variables X|, X9,..., X,_1, implying by the induction hypothesis that E( f’(X)2’(K)) > ECP CXVE(e(X)). We substitute this into («) to obtain Ef Rg) = ESCO) IE(B'(X)) = ECF CMOE(R(X)) by the definition of f’ and g’. 19, Certainly R(p) = EU4) = 37, fa(@)P(w) and Pie) = pN@)g@-N@) where p+ q = 1. Differentiating, we obtain Rip) = Sola) a pNOgr NO (~eB oe4me) 1 = — $5 I4{@)Pw) (N(@) ~ mp) Pa G ! t t = —E(I4(NPq — mp)) = Pq— {E(I4N) — EU ,)E(N)} = —cov(I,,Pg N). Applying the Cauchy—Schwarz inequality (3.6.9) to the latter covariance, we find that R’(p) < (pq)! ./vartfa) var(¥). However i4 is Bernoulli with parameter R(p), so that var(Z4) = R(p)(U1 — R(p)), and finally N is bin(m, p) so that var(N) = mp(1 — p), whence the upper bound for 2’(p) follows. As for the lower bound,use the general fact thatcov(¥+Y, Z) = cov(X, Z)+cov(¥, 2) to deduce that cov(l4, N) = cov(l,, Ta) t+ covila4, MW — 24). Now I4 and M — I, are increasing functions of é, in the sense of Problem (3.11.18); you should check this. Hence cov(/4, NM) = var(/4}4+ 0 by the result of that problem. The lower bound for &'{p) follows. 

i77 

[3.11.20]-[3.11.21] Solutions 

Discrete random variables 

20. (a) Let each edge be bine with probability p, and yelfow with probability pa; assume these two events are independent of each other and of the colourings of all other edges. Call an edge green if it is both blue and yellow, so that each edge is green with probability p) po. If there is a working green connection from source to sink, then there is also a blue connection and a yellow connection. Thus Pi(green connection) < P(blue connection, and yellow connection} = Pi(blue connection}F(yellow connection) 

so that R(py p2) < R(p1)R(p2). (b} This is somewhat harder, and may be proved by induction on the number n of edges of C. Ifa = | then a consideration of the two possible cases yields that either R(p) = 1 for all p, or R(p) = p for all p. In either case the required inequality holds. Suppose then that the inequality is valid whenever nm < & where & > 2, and consider the case when G has & edges. Let e be an cdee ofG and write w(e) for the state of 2; o(e) = 1 if e is working, and w(¢) = 0 otherwise. Writing A for the event that there is a working connection from source to sink, we have that R(p") = Ppy(A | w(e) = 1p” + Byy(A | we) = 000. — ph) < Fp(A | wfe) = 1)?p? + P(A | wle) = OC — pY) where P, is the appropriate probability measure when each edge is working with probability a. The inequality here is valid since, if w{e) is given, then the network G is effectively reduced in size by one edge; the induction hypothesis is then utilized for the case» = & — 1. It isa minor chore to check that x¥p¥ +y"(1— py” < fxp+yl—p)yY — ifxzy 20; to sce this, check that equality holds when x = y > O and that the derivative of the left-hand side with Tespect to x is at most the corresponding derivative of the right-hand side when x, y > 0. Apply the latter inequality with« = P,(A | @(e) = 1) and y = P,(A | (e) = 0) to obtain Rp’) < {Pp(A | ote) = p+ Pp(A | w(e) = 0)(1 — p)}” = R(p)”. 21. (a) The number X of such extraordinary individuals has the bin{10? : 1077) distribution. Hence EX = | and 

**==> picture [264 x 79] intentionally omitted <==**

(Shades of (3.5.4) here: X is approximately Poisson distributed with parameter 1.) (b) Likewise 

**==> picture [66 x 24] intentionally omitted <==**

(c) Provided m < N = 107, 

**==> picture [167 x 44] intentionally omitted <==**

Problems 

Solutions [3.11.22]1{3.11.23] 

the Poisson distribution. Assume that “reasonably confident that » is all" means that P(X > # | X > n) < r for some suitable small numberr. Assuming the Poisson approximation, P(X > #) < rF(X = n) if and only if 

**==> picture [111 x 21] intentionally omitted <==**

For any given r, the smallest acceptable value of n may be determined numerically. If ¢ is small, then very roughly n = L/r will do (e.g., if r = 0.05 then a & 20). (d) No level p of improbability is sufficiently small for one to be sure that the person is specified uniquely, If p = 10—7e, then X is bin(10?, 10-7), which is approximately Poisson with parameter a. Therefore, in this case, 

WX e1| Xa dee1 _— aa _ —w¥ ap say. ]l-e An acceptable value of p for a very petty offence might be ¢ ~ 0.05, in which case a ~ 0.1 and so p= 19-8 might be an acceptable level of improbability. For a capital offence, onc would normally require a much smaller value of o, We note that the rules of evidence do not allow an overt discussion along these lines in a court of law in the United Kingdom. 22. The number G of girls has the binomial distribution bin(2n, »}. Hence MG >m-G)=KGzn=>>f="an ( Ink \aers 2n\ 2 _ < 2n g (?") Sek=n pkg? * = (27) oat 4—?P , where we have used the fact that Cr) = on for all &. With p = 0.485 and a = 10*, we have using Stirling's formula (Exercise (3.10.1) that an\ nn 1 7 O.515 —._ = {| (1 — 0.031 + 0.03) }"”—_ (mat = el M 003 —- fps0.515 g y 10" < 1.23 3./m 104+ x 1079, 

It follows that the probability that boys outnumber girls for 82 successive years is at least (1 — 1.23 x 10-48? > 0.99899. 

**==> picture [369 x 163] intentionally omitted <==**

(3.11.24]-[3.11.27{ Solutions 

Discrete random variables 

24, Either read the solution to Exercise (3.9.4), or the following two related solutions neither of which uses difference equations. First method. Let 7, be the event that A wins and exactly & tails appear. Then & =< a so that F(A wins) = ar P{T;). However P(7;,) is the probability that mm + & tosses yield m heads, & tails, and the last toss is heads. Hence P(T) m+k—1 m—1 = ( Jone 

whence the result follows. 

Second method, Supposc the coin is tossed #1 + # — 1 times. If the number of heads is wt or more, then A must have won; conversely if the number of heads is # — 1 or less, then the number of tails is nt or more, so that B has won. The number of heads is bin@# + 2 — 1, p) so that m+Aa—1 PIA(Awins)=. _ m+A-l k m+n—]—l—-k . k=m5° ( L Pq 25, The chance of winning, having started from k, is 1~ (ip) 1- ip)? 1+ ip)2* i=./ if jw Which may be written as —_yowe; 41P 1—(@/p)2" 1+ @/p)? see Example (3.9.6). If k and ¥ are even, doubling the stake is equivalent to playing the original game with initial fortune 4k and the price of the Jaguar set at 5N . The probability of winning is now 

**==> picture [15 x 22] intentionally omitted <==**

**==> picture [49 x 13] intentionally omitted <==**

which is larger than before, since the final term in the above display is greater than 1] (when p < 3} If p= 7 doubling the stake makes no difference to the chance of winning. If p > a it is better to decrease the stake. 26. This is equivalent to taking the limit as 4 — cc in the previous Problem (3.11.25). In the limit when p 3 7 the probability of ultimate bankruptcy is im P= tale” _ [ap if p> 5, Nooo 1 — (Gg /py 1 ifp< 5, where p+qg=1.Ifp= i. the corresponding limit is imy_.(1 —&/N) = 1. 27, Using the technique of reversal, we have that 

PCRa = Ry-y +1) = PCSy-1 F Sa, Spa F Sa ---,So Sn) = P(Xy40, X,-) + Xn #0,...,X,+--+ Xp FO) = FAX, €0,X¥74K, #9,...,X,+---+X) $0 = P(S, £0, Sp 40,..., Sp 6 O} = PCS] S2--- Sy HO}. It follows that E(R_) = E(Rp_1) + PCS, S2--- Sn 4 0) for ne > 1, whence 1 1 = —E(Rn) = — C1 + S° P(S| S++ Sm #0} > > PCS # O for all k > 1) nt 4 mol 

180 

Solutions 

[3.11.28]-[3.11.29] 

## Problems 

since P(S1So--- Sm #0) | P(S, 4 O for all k > 1) asm — 00. There are various ways of showing that the last probability equals |p — gl, and here is one. Suppose p > q. If X; = 1, the probability of never subsequently hitting the origin equals 1 — (¢/p), by the calculation in the solution to Problem (3.11.26) above. If X; = —~1, the probability of staying away from the origin subsequently is 0. Hence the answer is p(l — (¢/p))+q-0= p-—q. Ifg > p, the same argument yields g — p, and if p= q = 5 the answer is 0. 28. Consider first the event that Af2, is first attained at time 2k. This event occurs if and only if: (2) the walk makes a first passage to $3, (> 0) at time 2k, and (ii) the walk thereafter does not cxcecd Soz. These two events are independent. The chance of (1) is, by reversal and symmetry, P(S2n-1 < Sag, Sax—2 < Sox. +++,Sa < Soe) = P(Xay > 0, X91 + XQ > 0,2...XK) +--++ Xap > 0) =P(X,; > 0,X)+Xo>0,...,X)+---+Xy > = PS; > Oforl <i < 2k) = PCS; #Ofor] <i < 2k) = ZP(Sx% = 0) by equation (3.10.23). 

As for the second event, we may translate $2; to the origin to obtain the probability of (ii): 

P(S2p41 Sag. .--, San = Sag) = PUMay—2¢ = 0) = PCSop_2y = 0}, 

where we have used the result of Exercise (3.10.2). The answer is therefore as given. The probabilitics of (1) and (ii) are unchanged in the case i = 2k + 1, the basic reason for this is that 43, is even, and $3,41 odd, for all r. 

29, Leta, = P(S; = 0), fp = POS; = 0,5; 4 Ofor 1 </ < 4), and use conditional probability (or recall from equation (3.10.25)) to obtain 

fn (*) Wan = >> Wop24 f2kk=l Now Ny, = 2, and therefore it suffices to prove that E(N,) = E(N,-1) fora > 2. Let Nit be the number of points visited by the walk $1, 52. ..., 5, exactly once (we have removed Sq). Then 

**==> picture [244 x 41] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nit +1 £5, 4 S8pforl<k <n,<br>Na= § Ni_,—1 if Sy = So for exactly one & in {1,2,..., 1},<br>Ni otherwise.<br>**----- End of picture text -----**<br>


Hence, writing a, = P(S; 4 Oforl < k < a), 

E(Na) = E(N,_1) + an — PCS = Sy exactly once) = E(Np-1) + On — { f2dn—2 + fattna to + fainj2)} where |x] is the integer part ofx. Now o9,, = @2,_,4) = 42, by equation (3.10.23). Ifa = 2k is even, then 

E(N2¢) — E\W2g—-1) = 42x — (fouag—2 t+ + fax} =O by CH). If 7 = 2k + 1 is odd, then E(N 2441) — EQNog) = tag — { faeae-a to + fox} =O by 

18] 

[3.11.30]-[3.11.34] Solutions 

Discrete random variables 

In either case the claim is proved. 

30. (a) Not much. (b) The rhyme may be interpreted in any of several ways. Interpreting it as meaning that families stop at their first son, we may represent the sample space of a typical family as {B, GB, GB, ... }, with exactlyE(G"B)one= 2-“"+).boy. The mean number of girls is 1°°| nE(G"B) = S72. n2- FY = 1; there is The empirical sex ratio for large populations will be near to 1:1, by the law of large numbers. However the variance of the number of girls in a typical family is var(#girls) = 2, whilst var(#boys) = 0; #A denotes the cardinality of A. Considerable variation from 1:1 is therefore possible in smaller populations, but in either direction. In a large number of small populations, the number of large predominantly female families would be balanced by a large number of male singletons. 31. Any positive integer # has a unique factorization in the form m = TT, pr) for non-negative integers m(1)}, m(2),.... Hence, eM **=m** ))== []p(vai) == mi))ma) == Tf (1-4)3 hnEmtiy ee([Jorm)= p; == STR where C = [];(1 — p,’). Now 3, P(M =m) = 1, sothatC7! = ¥>, mF, 32. Number the plates 0, 1,2,..., WM where 0 is the starting plate, fix & satisfying 0 < k < N, and let Ay be the event that plate number & is the last to be visited. In order to calculate P(A;), we cut the table open at k, and bend its outside edge into a line segment, along which the plate numbers read k,k+1,...,N,0,1,...,& in order. Jt is convenient to relabel the plates as —(N + 1 — &), —(N — k),...,-1,0,1,...,&. Now A, occurs if and only if a symmetric random walk, starting from 0, visits both —(V — k) andk ~ 1 before it visits either —(N + 1 —&) or k. Suppose it visits —(N — k) before it visits k — 1. The (conditional) probability that it subsequently visits k — 1 before visiting —(N + 1 — &) is the same as the probability that a symmetric random walk, starting from 1, hits N before it hits 0, a probability of N7! by (1.7.7). The same argument applies if the cake visits & — 1 before it visits —(N — &). Therefore P(A,) = N7!. 33. With f denoting the jth best vertex, the walk has transition probabilities pj, = (j — 1)~! for 1<k < j. By conditional expectation, 

r=l+ ——1 So r) = 0. Induction now supplies the result. Since r; ~ log j for large j, the worst-case expectation is about log (7). 34. Let p, denote the required probability. If (t,,i,;+1) is first pair to make a dimer, then my is ultimately uncombined with probability p,_;. By conditioning on the first pair, we find that Pn = (Py + pP2 t-+> + Pn—2)/(@ — 1), giving 2(Pp41 — Pr) = —(Pn — Py—1). Therefore, A'(Da41— Pr) = (-1)"-!(p9 — p)) = (-1)", and the claim follows by summing. Finally, n EUn = >— P(r is uncombined) = pp + Pp) Pn—1 +++ + Pn-1 PL + Pa r= 

since the rth molecule may be thought of as an end molecule of two sequences of length r anda —r+1. Now py, > e7! asn > 00, and it is an easy exercise of analysis to obtain that n- EU, > e7?. 

182 

Problems 

Solutions § [3.11.35]-{3.11.36] 

35. First, 

**==> picture [276 x 30] intentionally omitted <==**

where the last summation is over all subsets {r),... . rg} of & distinct elements of {1,2,... , n}. Secondly, 

**==> picture [367 x 167] intentionally omitted <==**

**==> picture [306 x 165] intentionally omitted <==**

Finally, 

The claim follows from (*) and (ax), 36. Jt is elementary that 

We write ¥ — E(Y) as the mixture of indicator variables thus: 

It follows from the fact 

**==> picture [128 x 97] intentionally omitted <==**

(3.11.37]-[3.11.38] Solutions 

Discrete random variables 

**==> picture [334 x 194] intentionally omitted <==**

**----- Start of picture text -----**<br>
Hnc a<br>c<br>yp<br>a<br>y l-e _ANC<br>l-a _ANC<br>l-y a .<br>Cc<br>14 “SHAE<br>**----- End of picture text -----**<br>


Figure 3.2. The tree of possibility and probability in Problem (3.11.37). The presence of the disease is denoted by C, and hospitalization by H; their negations are denoted by C and H. 

that 

**==> picture [271 x 173] intentionally omitted <==**

37. The tree in Figure 3.2 illustrates the possibilities and probabilities. If G contains n individuals, X is bin(n, yp + (1 — y)a) and F is bin(n, yp). It is not difficult to see that cov(X, ¥) = nyp{1—v) where v = yp+(1—y)a. Also, var(¥Y) = nyp(1 — yp) and var(X)} = nk(1— v). The result follows from the definition of correlation. 38. (a) This is an extension of Exercise (3.5.2). With FP, denoting the probability measure conditional on N =n, we have that 

**==> picture [307 x 41] intentionally omitted <==**

Problems 

Solutions [3.11.39]-£3.11.39] 

where ¢ = 4 — we r;. Therefore, 

**==> picture [319 x 61] intentionally omitted <==**

**==> picture [370 x 148] intentionally omitted <==**

39. (a) Place an absorbing barrier at a + 1, and let pg be the probability that the particle is absorbed at 0, By conditioning on the first step, we obtain that 1 Pu = 9 {Po + Pi + Pato + Pati): lsa<a. The boundary conditions are pg = 1, pg4) = 0. It follows that py) — pa = (nh + 1) Pa - Pa} for2 <n < a. We have also thatp> — py = py — 1, and 

**==> picture [321 x 78] intentionally omitted <==**

and we eliminate p; to conclude that 

Pa_ aagsgalt--{a+ 1}! +@ty! Tt is now easy to see that, for given +, py = pr(a) — 1 as @ — oo, so that ultimate absorption at 0 is (almost) certain, irrespective of the starting point. (b) Let A, be the probability that the last step is from 1 to 0, having started at 7. Then 

**==> picture [271 x 27] intentionally omitted <==**

185 

(3.11.40)-[3.11.40] Solutions 

Discrete random variables 

It follows that 

1 Ar — Ap-1 = pe ort _ Ar), r > 3, whence 1 43-433—A2 = ————45. @ dortfr — Ar),r) r > 3. Letting r > oo, we deduce that A3 = Az sothatAy = Ag forr > 2. From (#*) with r = 2, A2 = 5A1, and from (*#) A, = g, (c) Let yz, be the mean duration of the walk starting from r. As above, zg = 0, and 

= kr =1+ La + Mate + ) r>1 r+? Hy + B2 Mr+ 1), 2 i, whenice jép 4) — per = (r + 1){ety — Wy—y) — 1 forr > 2. Therefore, up41 = (rp — wr) /(r +1)! satisfies u,4) — vy = —1/(r + 1)! forr > 2, and some further algebra yields the value of «1. 40. We label the vertices 1, 2,..., , and we Ict 7 be a random permutation of this set, Let K be the set of vertices v with the property that 7(w) > 2{v) for all neighbours w of v. It is not difficult to see that K is an independent set, whence a(G) > |K|, Therefore, a(G) > E|K| = >>, P(v € K). For any vertex v, a random permutation z is equally likely to assign any given ordering to the set comprising v and its neighbours. Also, vy € K if and only if v is the carliest element in this ordering, whence P(y € K) = 1/(dy + 1). The result follows, 

186 

## ContinuousLd random variablesa 

## 4.1 Solutions. Probability density functions 

1 1. (@) {x1 —x)}7 is the derivative of sin~! (2x — 1), and therefore C = 27! {b) C = 1, since —x— x= lim |exp(—e =l1. [.oa exp(—x —€ *\dx = PeesJim xP[exp(-e7*)]*,ae = 1 (c) Substitute v = (1 + x2)~! to obtain /- **oo** ae4+a 4°)" = [0 v3l 3 — uv)1 2du= BG, m—3}) 

where B{-, -} is a beta function; see paragraph (4.4.8) and Exercise (4.4.2), Hence, ifm > } 

**==> picture [151 x 25] intentionally omitted <==**

2. (i) The distribution function Fy of Y is 

fy(y) = MY < y) = PX = y) = P(X < yfa) = Fx (y/a). 

So, differentiating, fy (vy) = a7} fy (y/a). (ii) Certainly 

F_y{x) = P(-N <x) = PUY > —xy) = 1-—POX = -x) since P(X = —x}) = 0. Hence f_y(x) = fx(—x). IfX and —X have the same distribution function then fy(x} = fx(x), whence the claim follows. Conversely, if fy(—x) = fx (x) for all x, then, by substituting « = —x, 

**==> picture [360 x 28] intentionally omitted <==**

whence X and —X have the same distribution function. 3. Since a > 0, f > O, and g > 0, it follows thatef + {1—a)g = 0. Also [tapR +a -arg}as =a fR fdx+(l—a) fR gdx=ati—a= 1. 187 

[4.1.4]-f4.2.4] Solutions 

Continuous random variables 

IfX is arandom variable withdensity f, and ¥ arandom variable withdensity g, thena f+(l—a@}g is the density of a random variable 2 which takes the value X with probability @ and ¥ otherwise. Some minor technicalities are necessary in order to find an appropriate probability space for such a Z. If X and Y are defined on the probability space (@, ¥; F), it is necessary to define the product space (2, F,P) x (2, $,Q) where © = {0,1}, 9 is the set of all subsets of H, and Q(0) = a, Q(1) = 1—a. Forw x o € @ « L, we define zw xa) ={ xFie}(@) ile **i** tf **o** == 0,1. 4, (a) By definition, r(x) = lim —1FF+W)h)-— 7 Fn)F fe) Loh 1-— F&) 1 — F{x) (b) We have that Hix) d fl f* r(x) 1 yf 1 —x = dx {sf(x Jo ronay} =—-x =ix? fo rQydy = =fx* Jo ir(a)— rey, which is non-negative if r is non-increasing. (c) A(x)f/x is non-decreasing if and only if, for O < a =< 1, 1 1 ---ax Hix) < —H(x}x for allx = 0, which is to say that -a7! logi1 — F(ax)}) = -—log[] — F(x}). We exponentiate to obtain the claim. (d} Likewise, if A (x)/x is non-decreasing then H(at} < a(t) forQ <a@ < | ands > 0, whence A(at) + A(t — et} < A(t) as required. 

4,2 Solutions. Independence 1. Let ¥ be the required number. Then POV = #) = Fixy-l [1-—#(K)] fora = 1, the geometric distribution with mean [1 — FiKy), 2. (i) Max[{X, ¥} = vit and only if X = v and ¥ < v. Hence, by independence, P(max{X, ¥}< v) =P(X <u ¥ < vy) = PX <vP(Y <y= F(vy*. Differentiate to obtain the density function of V = max{X, Y}. (ii) Similarly min{X, ¥} > « if and only if X > wand ¥ > w. Hence RU <a) =1-PU > 4) =1-P(X > PY > uw) = 1—-[1—- FOP, giving fy (4) = 2f (1 — F(w)). 3. The 24 permutations of the order statistics are equally likely by symmetry, and thus have equal probability. Hence P(X, < Xo < X3 < X4) = 4° and P(X, > Xz < X3 < X4) = ae by enumerating the possibilities. 4 PYG) > &) = Fty)* fork = 1. Hence F¥({y) = FOyi/[] — Fy] ~ co as y > oo. Therefore, P(¥(y) > EF())) = {1-01 - FOEFoyifll-F Fol ~ exp { 1-1 - Fon. | 1 —F(y)APTN Fy) oe -1 as ¥ > oc. 

188 

Expectation 

Solutions § [4.3.1]-[4.3.5] 

## 4.3 Solutions. Expectation 

lL. (a) E(X%) = foo x%e* dx < 00 if and only ifa@ > —. (b) In this case © E(\x|*) = oe amClx|* Ak < 00 —oo (1+x*)" if and onlyif -1 <@ < 2m — 1. 2. We have that Ch 1=E( (——>»raXi }= > EC(X;/Sp).(Xi/Sn). By symmetry, E(X;/Sy) = E(X,/S,) for all i, and hence 1 = nE(X)/S»). Therefore mh E(Sm/Sn) =} E(Xi/Sn) = MEX /Sn) = m/n. i=l 3. Either integrate by parts or use Fubini’s theorem: rfit]xOxBX > x) dx =r f0oO xr {fy=xDO sonay} dx = [sorty=0oo x=0y foreach' ay= [Py0 fora] soray. An alternative proof is as follows. Let /, be the indicator of the event that X > x, so that fo i, dx = X. Taking expectations, and taking a minor liberty with the integral which may be made ngorous, we obtain EX = fo” E(/,) dx. A similar argument may be used for the more general case. 4. We may suppose without loss of generality that 44£ = 0 ando ~ 1. Assume further that m > 1. In this case, at least half the probability mass lies to the right of 1, whence E(Xf{x>m}) = 5: Now O= E(X) = E{X[fp xem} + Tx <m}]}, implying that ECX iy my) < -}. Likewise, E(X7Up x>m}) > 5. E(X?7 xem) < 3. By the definition of the median, and the fact that X¥ is continuous, E(X |X <m)<-1, E(X?|X <m) <1. It follows that var(X¥ | X < m) <0, which implies in turn that, conditional on {X < m}, X is almost surely concentrated at a single valuc. This contradicts the continuity of X, and we deduce that m < 1. The possibility # < —1 may be ruled out similarly, or by considering the random variable —X, 5, [tis a standard to write X = X+ — X~ where X*+ = max{X, 0} and X¥~ = — min{X, 0}. Now Xt and X~ are non-negative, and so, by Lemma (4.3.4), b= E(X) = E(Xt)—E(X7) = #0| x P(X > x) dx — +0| ke. @)P(X < —x)dx ~f0[ea= Faas ~ f0oO F(-xydx = +0f001 Fiids— f-—o0 F(x)dx. [t is a triviality that fe et dx i“ =|0 Fads + f0 {1 -— F(x] and the equation follows with a = j. It is casy to see that it cannot hold with any other value of a, since both sides are monotonic functions of a. 

189 

[4.4.1]-[4.4.6] Sotutions 

Continuous random variables 

## 4.4 Solutions. Examples of continuous variables 

**==> picture [369 x 296] intentionally omitted <==**

3. If g is strictly decreasing then P(g{X) =< ¥) = P(X = a toy = 1— g—'ty) so long as 0 < g—!ty) < 1. Therefore Pig(X} < y) = 1 —e7’, y = O, if and only if g—!(y) = e7Y, which is to say that g(x) = —logx forO<x <1. 4, We have that PY x 1 1 ty <x) = — 5, du => + —tan Xx. —oo WH1 + H*) 2 4°45 Also, et = ———— dx (|X [*) foo xlLT+ x7) xd is finite if and only if |a| < 1. 5. Writing & for the N(O, 1} distribution function, P(Y < y} = P(X < log y) = Pilog y}. Hence fy (9) = = fx (log ¥ y)= e208"ya Or Oy < 00. 6. Integrating by parts, LHS oS 1 xo = |=g(x) { ~n)—¢o (==*)}gdx _20 fon _ =— leoo (—*)|o 90 +foo e(xjog (—*)or dx = RHS. 190 

Dependence 

Solutions [4,4,7]-[4.5,3] 

**==> picture [355 x 123] intentionally omitted <==**

**----- Start of picture text -----**<br>
7. (a)r(x) = afx8-!,<br>(by r(x) =A.<br>Vwr(ixjys : ,» whic TI 5 5 > 5<br>(6)c r(x) = MAEwe® +4 (1UL Seen = aeee ichich approachesa p roaches  mimin(A. jt} i as [x] 00<br>8. Clearly ¢’ = —x@. Using this identity and integrating by parts repeatedly,<br>OO oO yf oO af<br>1-0) = |x ow du=— Jyf oOi iy = OO,x dxf OW)ou ty<br>_ bx) OX) © 3p'(u) G(x) OX) 36x) © 15¢{u)<br>a x nsx i x 5u de= —-x - Hyx tax x —aeu<br>**----- End of picture text -----**<br>


## 4.5 Solutions. Dependence 

1, (i) As the product of non-negative continuous functions, f is non- negative and continuous. Also 50 1 _1,2,2 g(x) — 7Le-lal 5x“ =1,-rl = xe Joo| V2nx-4 e dy = 2 5e if x 4 0, since the integrand is the (0, x7) density function. It is easily seen that g(0) = 0, so that g is discontinuous, while oO tee] | g(x) dx = | ze dx = 1. (ii) Clearly fg = 0 and #—|20 |poo folx, y)dxdy = 0fea] (3)A -1=1. OO 4-30 n=l Also fg is the uniform limit of continuous functions on any subset of R? of the form [—M, M] x R; hence fg is continuous. Hence fg is a continuous density function. On the other hand |oO es Wy" aoe fa(%, y)dy = >n=! (3) a(x — Gn), 

where g is discontinuous at 0. (iii) Take Q to be the set of the rationals, in some order. 2, Wemay assume that the centre of the rod is uniformly positioned in a square of size a x b, while the acute angle between the rod and a line of the first grid is uniform on [0, 57]. Tf the latter angle is 6 then, with the aid of a diagram, one finds that there is no intersection if and only if the centre of the rod lies within a certain inner rectangle of size (a — r cos@) x (6 — r sin@). Hence the probability of an intersection is 

**==> picture [260 x 24] intentionally omitted <==**

3. (i) Let / be the indicator of the event that the first needle intersects a line, and let J be the indicator that the second needle intersects a line. By the result of Exercise (4.5.2), E(Z7) = E(J)} = 2/7; hence Z=1+ J satisfies E(4Z) =2/x. 

191 

[4.5.4]-[4.5.6] Solutions 

Continuous random variables 

(i) We have that 

**==> picture [369 x 227] intentionally omitted <==**

4. (i) Fy (a) = 1-(1—w)(1—u) if0 < w < LandsoK(U) = fy 2u(1—u) du = 4. (Alternatively, place three points independently at random on the circumference of a circle of circumference 1. Measure the distances X and ¥ from the first point to the other two, along the circumference clockwise. Clearly X and Y are independent and uniform on [0,1]. Hence by circular symmetry, E() = E(V —U}=E(1- V) = 4.) Gi) Clearly UV = XY, 30 that ECU V} = ECX}YECY) = i Hence cov(U, V) = E(UV) -E(UJE(V) = 4-40 -9) = 3, since E(V) = | — ECL) by ‘symmetry’. 5. (i If X and F are independent then, by (4.5.6) and independence, E(g()a(¥}) = [f sonortxree.» dx dy = [ ecotrerds [ korfrordy = E@ONEGY, ai) By independence EfezLeX4Y))=E(et*ey 4X2 y= i)me etely “dee2 = 4, 

6. [f O is the centre of the circle, take the radius OA as origin of coordinates, That is, A = (1, 0), B = (1,9), C = (1, ®), in polar coordinates, where we choose the labels in such a way that 0 < @ < ®, The pair ©, has joint density function f(@,6) = Qn*)~' for0 < 6 < @ < 2x. of pairsThe three(?, 6} anglessuch that of ABC0 < @ are< +9,@ < iC27 and —-O7/,07-such that5.at JeastYouone shouldof the plotthrec in theangles 0/@ planeexcceds thex7. set 

192 

Conditional distributions and conditional expectation 

Solutions [4.5.7]-[4.6.3] 

Then integrate f over this region to obtain the result. The shape of the region depends on whether or notx. < d. The density function g of the largest angle is given by diffcrentiation: 2 gx)= 63x-1)6(l1—x) if}<x<},ifs; <4 <1. The expectation is found to be Tat: 7. We have that E(X) = y, and therefore E(X, — X) = 0. Furthermore, E{X(X,— —X)}— = (SE1 s XrXs) —E(X")7) = aio?] + nye”) — (var(X)~ + E(X)*)— 1 a” = n-fo? + ny} — (<n + H?) =0. 8. The condition is that E(Y) var(X) + E(X) var(Y) = 0. 9, If X and ¥ are positive, then S positive entails f positive, which displays the dependence. Finally, S? = X and T? = Y. 

## 4.6 Solutions. Conditional distributions and conditional expectation 

1. The point is picked according to the uniform distribution on the surface of the unit sphere, which is to say that, for any suitable subset C of the surface, the probability the point lies in C is the surface integral fe (4x)! dS. Changing to polar coordinates, x = cos@cos¢@, y = sin@ cos¢, z = sing, subject to xe y? +22 = 1, this surface integral becomes (471)! Ic | cos f| dé dg, whence the joint density function of © and ® is (6,9) = =—|cosg|,] | S 37, OS 4 < 2x. Ar The marginals are then fe(?) = Qr)7}, fold) = I cos @|, and the conditional density functions are fojo@|b)= 5,1 — faja(e 16) = 5| cos 4, for appropriate 6 and @. Thus © and are independent. The fact that the conditional density functions are different from each other is sometimes referred to as ‘Borel’s paradox’. 

**==> picture [309 x 101] intentionally omitted <==**

3. Take ¥ to be arandom vanable with mean oo, say fy{y) = y~? for 1 < y < oo, andlet X = Y. Then Ec¥ | X) = X which is (almost surely) finite. 

193 

[4.6.4]-[4.6.6] Solutions 

Continuous random variables 

4. (a) We have that 

**==> picture [353 x 299] intentionally omitted <==**

In the special case a = b = 1, this yields 

whence ¥ is uniformly distributed. We have in general that 

and, by a similar computation of E(Y~), 

**==> picture [118 x 22] intentionally omitted <==**

6. By conditioning on X, 

**==> picture [237 x 23] intentionally omitted <==**

Now Gov) = | for all v € (0, 1), and the result follows by induction. Now, 

**==> picture [323 x 110] intentionally omitted <==**

More generally, 

194 

Functions of random variables 

Solutions [4.6.7]-[4.7.1] 

7. We may assume without loss of generality that EX = EY = 0, By the Cauchy—Schwarz inequality, E(XY)* = E(XE(Y | Xj) < R(X2)E(EYY | X)*). Hence, E(var(¥ | X)) = E(¥?) - E(E(Y | X)?) < EY? — xtE(X¥)}? = (1 — p*) var(¥). 

Hence, 

8. One way is to evaluate 

**==> picture [156 x 23] intentionally omitted <==**

Another way is to observe that min{¥, 7} is exponentially distributed with parameter 4 + v, whence P(X < min{¥, Z}) =a/fA+ wt v). Similarly, POY < Z) = w/( + v), and the product of these two terms is the required answer. 9. By integration, for x, y > 0, fr) = [ y forydx= doyle,13 fre) = |aoO fle, y)dy = exe, whence c = 1. It is simple to check the values of fyjy(x | y) = fx. y)/fy ly) and fyyx(y | x) and then deduce by integration that E(X | ¥ = y} = 3x¥ and E(Y | X = x)= 2442. 19. We have that N > » if and only if Xq is largest of [Xg, Xy,..., Xn}, an event having probability 1/(@ + 1). Therefore, POV = 9) = I/{n(e + 1} fora = 1. Next, on the event [NV = nm}, Xy is the largest, whence P(Xy oy.F(xytt 1 oy.Fax) atl DO Px)ye a+] (Xw Sx)<x) = t=]G **e** se A=]SB ——n a=leB —--—a+] **+** F(x),FO) 

as required. Finally, 

P(M =m)= P(Xg > X12 ++ = Xm_1)— P(X = X1 = = Xm)= =| - DF.H m! (i + 1h! 

## 4.7 Solutions. Functions of random variables 

1. We observe that, if 0 = # <1, 

P(XY <u) =PUXY <u, ¥ <u) +P(XY <u, ¥ >a) =P <u)+ P(X <u/¥, ¥> a) — ut |u 1 #¥ dy =utll — log x). the independence of X¥ X¥ and Z, P(XY <u, 2? <v)=P(XY <wP(Z < Jv) =a/o(l —loga), O<u,u <1. 

By the independence of X¥ X¥ and Z, 

195 

[4.7.2]-[4.7,.5] Solutions 

Continuous random variables 

Differentiate to obtain the joint density function 

**==> picture [269 x 144] intentionally omitted <==**

**==> picture [93 x 23] intentionally omitted <==**

Hence {J| = |u|, and therefore fz; y(u, v} = ue“, forO <u < 00,0< v < 1. Hence L and V are independent, and fy (v) = 1 on [0, 1] as required. 3. Arguing directly, 

**==> picture [234 x 20] intentionally omitted <==**

so that fy (y) = 2/ (24/1 — y?), forO < y < 1. Alternatively, make a one-dimensional change of variables. 4. (a) Posing! X < y) = BEX < siny) = siny, foro < y < Arr. Hence fy(y) = cos y, for Qe ys hr. (6) Similarly, P(sin7'! xX < y= 4a + sin y), for —4n zys 4m, so that f(y) = 4 cas y, for —5n Sy< jn. 5. Consider the mapping w = x, z= (y—px)/4/1 — 2 with inversex = w, y = pwteyl — p* and Jacobian J= | p1 Vi=p0 | =+/1--./ ° 2 The mapping is one-one, and therefore W (= X) and Z satisfy fw,z(un 2) = 2nv/1v1-TP— 92 exp {tt2(1 —1 p*) = p AyMw Pan +27} p= areQnL —dew24e?)ETE, implying that W and Z are independent (0, 1} variables. Now (X>0¥>0}={w>0Z>—-wo / fio}. and therefore, moving to polar coordinates, 

**==> picture [245 x 46] intentionally omitted <==**

Functions 

of random variables 

Solutions [4.7.6]-[4.7.9] 

where w = —tan7! (o//1 — 2) = -sin—! p. 6. We confine ourselves to the more interesting case when o # 1. Writing X = U, ¥ = pt} + V1 — e*V. we have that {/ and V are independent N(0, 1) variables. It is easy to check that ¥ > X if and only if (1 — p)U < ./1 — e2¥. Turning te polar coordinates, B(maxtX,¥}) = foon rena“If2m dyyr {prcose +ry/1— p? sina}. ao+ fwory re0s0 a8] dr where tan = 4/(1 — p}/(1 + ¢). Some algebra yields the result. For the second part, E(max{X, ¥}*) = ECX* yey) + EPhy ex) = EXyy y)) + EG hy <xy), by the symmetry of the marginals of X and ¥. Adding, we obtain 2E(max[X, ¥}7} = F(X?) + E(¥*) = 2, 7. We have that WX <¥, Zeg=Pr< X <= ¥)s ——ea Ste ~ yy < YyetZ = 2). Atp (a)F P(X == Z) == P(X =<< Y) = ——.,A A+ Ut (6) By conditioning on Y, P((X (¢ —¥)*+) =0)J=PX= POXs¥)== ¥) = ——,,_A P(CX ((~Y)*) > w)eran= ——e*”it ; forw> 0. By conditioning on X, POY > vy = PX —¥| > v) =|0os P(Y > vt xp fyte)adx + |ay oo POY <x -—wfy(s)dx pe? + he HY = -—_____—_.,, v> 0. A+ pb 

**==> picture [368 x 140] intentionally omitted <==**

**==> picture [267 x 61] intentionally omitted <==**

[4.7.10]-[4.7.14] Solutions 

Continuous random variables 

**==> picture [369 x 180] intentionally omitted <==**

**==> picture [355 x 93] intentionally omitted <==**

a O0)b |Ge |= a, 1—@(a) (a) [ta Vlasb— px VLp pf which yields the upper bound after an integration. 13. The random variable ¥ is symmetric and, fora > 0, 

**==> picture [317 x 79] intentionally omitted <==**

14, The transformation w = x + y,z = x/(x + y) has inverse x = wz, y = (1 — z)w, and Jacobian J = w, whence fe,2) = we | Awe—Ae482 —3?— ACL — z)w)Bole AC 2m Pa) P(A) = AAwyetB-le-Aw 2-1— 28-1 a oe w>O, O<z< 1. Mice + B) Bia, B) Henee W and Z are independent, and Z is beta distributed with parameters @ and £. 

198 

Sums of random variables 

Solutions [4.8.1]-[4.8.4] 

## 4.8 Solutions. Sums of random variables 

1. By the convolution formula (4.8.2), 2 = X + ¥ has density function Fz(j= f0 2 apeTAX**e ,—pelz—X)* dx=—"easAw _{e hz ~eHZHt), z>, ifA ~ uw. What happens if A = j2? (Z has a gamma distribution in this case.) 2, Using the convolution formula (4.8.2), W = @X + fY has density function fwht) im—oo wee(1 + (xfo)?) mB (1+ {(wl — x) /B}) d which equals the limit of a complex integral: R-sooJplim | saeapa? ce+at1 eB(2—w)*l + f 

**==> picture [368 x 77] intentionally omitted <==**

**==> picture [269 x 55] intentionally omitted <==**

4, Let f, be the density function of 5,. By convolution, 

**==> picture [331 x 100] intentionally omitted <==**

**==> picture [317 x 97] intentionally omitted <==**

199 

[4.8.5]-[4.8.8] Solutions 

Continuous random variables 

for some constant A. We integrate over x to find that 

**==> picture [117 x 37] intentionally omitted <==**

**----- Start of picture text -----**<br>
l= N N+l As A<br>> Ul —As — Ay +—.ANI<br>sofF<br>**----- End of picture text -----**<br>


and (*) follows with a = N + 1 on solving for A. 5. The density function of ¥ + FY is, by convolution, fol)2 xX) { xQ-x ifl<xn#o<x **<** 2.1, Therefore, for 1 =< x =< 2, 1 1 x—1 fa) 3 49 ~[ fale - y)dy =|Fesa — yay | Q—xty)dy=3-@— 3%. Likewise, HY= 5x? if0<x <1, 4 | >, sG—x)° if2ex53. A simple induction yields the last part. 6 The covariance satisfies cov(l/, V} = E(x? _ y?) = 0, as required. If X and ¥ are symmetric random variables taking values +1, then PU =2,VS2)=0 bt PU = BP(V = 2) > 0. If ¥ and ¥ are independent (0, 1) variables, fz y(u, v) = (4r)Tle1 24y2arte ) which factorizes as a function of » multiplied by a function of v. 7, From the representation X = op + o./1— p?2V, ¥ = rl’, where U and V are independent (0, 13, we learn that E(X| ¥ = y) = Hap | U = y/t) = opy——. Similarly, E(X? | ¥ = y) = E((opU)? +.0° — pV" |U = y/t) = (=)opy,2 +07( — 2) whenee var(X | ¥) = o(1 _ p"). For parts (c) and (d}, simply calculate that cov(X, ¥ + ¥F) = oe + pot, var(X + Yj) = ary Zoot +77, and l— pt p(X, X+yyme) =~a? t(1—+2 2gatp*) +122 

8. First recall that P(JX| < y) = 2@(y) — 1. We shall use the fact that U = (X¥ + ¥)/./2, V = (X — Y)//2 are independent and N(0, 1) distributed. Let A be the triangle of R* with vertices (0, 0), (0, 2}, (2,0). Then PZ <z|X > 0, ¥ > 0) =4P((X, ¥) € A) =P(\U| = z/V2,1V| = z/2) _ by symmetry = 2{20(z//2) — 1}, 

200 

Multivariate normal distribution 

Solutions [£4.9.1]-[4.9.5] 

whence the conditional density function is 

**==> picture [151 x 13] intentionally omitted <==**

Finally, 

**==> picture [309 x 36] intentionally omitted <==**

**----- Start of picture text -----**<br>
E(Z|X> 0, ¥ > 0) = 2E(X |X > 0, ¥ > 0)<br>IE(X >= = ae x,<br>= | X > 0) = 4E(XIy~0))BeOS" afIo SixXe?<br>**----- End of picture text -----**<br>


## 4.9 Solutions. Multivariate normal distribution 

1. Since V is symmetric, there exists a non-singular matrix M such that M’ = M7! and V = MAM! . where A is the diagonal matrix with diagonal entries the eigenvalues A], 42,...,An of ¥. 1 1 Let A? be the diagonal matrix with diagonal entries ./41, V/Az,--..4An} AZ is well defined since 1 V is non-negative definite. Writing W = MA2M", we have that W = W’ and also We2 = (MA2Mae! “)(MA?2M'Lal °) = MAM -1 °=¥V 

1 as required. Clearly W is non-singular if and only if A? is non-singular. This happens if and only if A; > O for all i, which is to say that V is positive definite. 2. By Theorem (4.9.6), ¥ has the multivariate normal distribution with mean vector 0 and covariance matrix 

**==> picture [135 x 12] intentionally omitted <==**

3. Clearly ¥ = CX — ya’ + yaa’ where a = (a1, 43,..., ay). Using Theorem (4.9.6) as in the previous solution, (KX — jsja’ is univariate normal with mean @ and variance aVa’. Hence Y is normal with mean jta‘ and variance a¥a’. 4, Make the transformation « = x + ¥,v = x — y, with inverse x = su +u,¥= AG — v), so that | 7} = z: The exponent of the bivariate normal density function is ta? ~exyt+ y= + 2a ~p)+uat py}, (1 — p?) 4(1 — p?) and therefore = X + ¥, V = X — ¥ have joint density f(uu **,** v)») = ———an Jip) **—** —_ exp |¢ — ——_4 +p) —- ————_4(01-p) >, 

whence U and V are independent with respective distributions V'(0, 2(1 + o)) and N(O, 2(1 — p)}. 5. That ¥ is N(0, 1) follows by showing that P(Y < y) = P(X = y) for each of the cases y < —a, ly|<a, y>a. Secondly, p(a) = E(XY) = |iaa x’ @(x)dx — fl30—a x’ @(x)dx — |faOoxo(xdx = 1-4 |va oo xptardx. 

201 

[4.9.6]-[4.10.1] Solutions 

Continuous random variables 

The answer to the final partis ze; X and Y are N(0, 1) variables, but the pair (X, Y) is not bivariate normal, One way of seeing this is as follows, There exists a root 2 of the equation p(a) = Q. With this value of a, if the pair X, ¥ is bivanate nomnal, then X and ¥ are independent. This conclusion is manifestly false: in particular, we have that P(X > a, ¥ > a) 4 P(X > ave(y > a). 6. Recall from Exercise (4.8.7) that for any pair of centred normal random variables 

**==> picture [329 x 87] intentionally omitted <==**

7, Asin the above exercise, we calculate a = E(X, | 377 X-) and 6 = var(X, | 2°} Xy) using the facts that var Xj = uy), var(S0f Xi) = Dy; vj, and cov(Xy, ST X+) = Ly Uye& Letp=P(X> 0, ¥ > 0, Z2>0)=P(X <0, ¥ <0, Z <0). Then 1-p=P({X> O}U{Y > OF U{Z > 0}) =P(X > O+P(¥ > O4+P(2Z >0)4+p —P(X >0,¥>0)-P(Y > 0,Z>0)-P(X>0, Z>0) — 34 3 int +sin7! py +sin7! } a) P 4 on Al 2 O3s|- 

9. Let U, V, W be independent (0, 1) variables, and represent X, ¥, Z as X¥ =U,¥Y = pyU+ fl 2 1—pr¥, Zs py + ————£2fi— PIPS p V + | —1 — p? — p3(l—— p$ep)+ 2p p23 We have that) = X¥,V =(¥ — gp, X)f/y/l- pe and E¢Z | X, ¥) follows immediately, as does the conditional variance. 

## 4.10 Solutions. Distributions arising from the normal distribution 

1. First method. We have from (4.4.6) that the x 2m) density function is 

f(x) = 9-229 a ” T(m/2) , -~ The density function of Z = X; + Xo is, by the convolution formula, 

**==> picture [197 x 69] intentionally omitted <==**

Dustributions arising from the normal distribution 

Solutions [4.10.2)-(4.10.6) 

by the substitution w = x«/z, where c is a constant. Hence g(z) = c’z pimtn)—]1 1-321 for z > 0, for an appropriate constant ¢’, as required. Second method, If m and n are integral, the following argument is neat. Let Z,, Z2,..., Zm4n be independent N(O, 1) variables. Then X has the same distribution as ze + “3 feeb ze, and Xa the same distribution as Za + Zr, shee Zn {see Problem (4.14.12}}. Hence X) + Xy has the same distribution as Zf 4 -.-+ 25. ,, ie, the x°(m +n) distribution. 2, (7) The ¢{r) distribution is symmetric with finite mean, and hence this mean is 0. (ii) Here is one way. Let L’ and V be independent x7(r) and x7(s) variables (respectively). Then Ei ( 7——Ur=) ] = -EQE(5 (E **V** -|) by independence. Now U is ven 5) and V is rs, 53), so that E(YV’) = r and coy g-s/2 yo P(js—}) po 2-76-)1 ] 40 UPCss) 2P(ss) #0 PCss— 1) s—2 

if s > 2, since the integrand is a density function. Hence 

**==> picture [123 x 23] intentionally omitted <==**

Gii) If s < 2 then E(V—!) = oo. 

3. Substitute r = | into the t(r} density function. 

4. First method. Find the density function of X/¥, using a change of variables. The answer is F(2, 2). Second method. X and ¥ are independent x7{2) variables (just check the density functions), and hence X/¥ is F (2, 2). 5. The vector (¥, X; —¥,X¥2.—¥,...,Xa— X) has, by Theorem (4.9.6), a multivariate normal distribution. We have as in Exercise (4.5.7) that cov(X, ¥, — X} = Q for all r, which implies that X is independent of each X,. Using the form of the multivariate normal density function, it follows that X is independent of the family {X,» — X : 1 <r <n}, and hence of any function of these variables. Now S? = (2 — 1071 OX, — X¥)? is such a function. §. The choice of fixed vector is immaterial, since the joint distribution of the X; is spherically symmetric, and we therefore take this vector to be (0, 0,... ,Q, 1). We make the change of variables U? = Q? 4 x2, tan = Q/Xq, where Q? = S0"7) X? and Q > O. Since Q has the x2(m — 1) distribution, and is independent of X,, the pair @, Xp has joint density function af(q,x) = eurae 1(lgyx-B-3%AE sec ee Rg >. fin T(z —1)) ; The theory is now slightly casier than the practice. We solve for U, W, find the Jacobian, and deduce the joint density function fr; u, ¥) of U, Y. We now integrate over #, and choose the constant so that the total integral is 1. 

203 

{4.11.1}-[4.11.7] Solutions 

Continuvus random variables 

## 4.11 Solutions. Sampling from a distribution 

1. Uniform on the set {1,2,... , a}. 2. The result holds trivially when m = 2, and more generally by induction on 7. 3. We may assume without loss of generality that = | (since Z/Ais TO, pif ZisT(L, 9). Let Uy, ¥ be independent random variables which are uniformly distributed on [0, 1]. We set X = —flog V and note that X has the exponential distribution with parameter 1/t. It is easy to check that a ~<cfy(x) for ra) x > 0, where c = fe—'+1/T(4). Also, conditional on the event A that u XEt-l,-trit) eH Xh, X has the required gamma distribution. This observation may be used as a basis for sampling using the rejection method. We note that A = {log U < (t — 1)(log(X/n) — (X/n) + 1)}. We have that P(A) = 1/c, and therefore there is a mean number c of attempts before a sample of size | is obtained. 4. Use your answer to Exercise (4.11.3) to sample X from (1, @) and Y from ['(1, 8). By Exercise (4.7.14), Z = X/(X + ¥) has the required distribution. 3. (a) This is the beta distribution with parameters 2, 2. Use the result of Exercise (4). (b) The required T' (1, 2) variables may be more casily obtained and used by forming X = — log(U/, Uz) and ¥ — log(l/3 t/q) where {U; : | < ¢ < 4} are independent and uniform on [0, 1}. {c) Let U1, U2, Uy be as in (b) above, and let Z be the second order statistic Uo). That is, 2 is the middle of the three values taken by the U;; see Problem (4.14.21). The random variable Z has the required distribution. (d) As a slight variant, take 2 = max{t/;, U2} conditional on the event {Z = Ly}. (e) Finally, let X = SOS OU, +09), ¥ = /0) + 04. The distribution of X, conditional on the event {¥ < 1}, is as required. 6. We use induction. The result is obvious when” = 2. Let > Zand let p = (p1, po,.... Pn) be a probability vector, Since p sums to |, its minimum entry p;1) and maximum entry p(,) must satisfy ] | 1- Pay T+ n- 2Pa) 1 OSso aea Pay + Py == Put an—l n— | ~A-ee1] We relabel the entries of[the][ vector] p such that py = py and pz = py, andset¥) = (( -Dpi.l(nt — 1) p1,0,..., 0). Then 1 n-2 n-—l 1 p= ——¥al + n—l——Ppp-) Where: Py—-p = —n—?5 (0, p1 + pn — al———, PR. Bn |. 

is a probability vector with at most # — 1 non-zero entries. The induction step is complete. It is a consequence that sampling from a discrete distribution may be achieved by sampling from a collection of Bernoulli random variables. 7. Itisanelementary exercise to show that PLR? <)= 47 and that, conditional on this event, the vector (T,, To) is uniformly distributed on the unit disk. Assume henceforth that R* < 1, and write (R, @) for the point (71, 72) expressed in polar coordinates. We have that R and © gre independent with joint density function frg(r, @) = r/x, 0 <r < 1,0 < @ < 2m. Let (Q, ¥) be the polar 

204 

Coupling and Poisson approximation 

Solutions [4.1£.8]-[4.12.1] 

: coordinates of (X, ¥), and note that ’ = © and e 22°192 = R2, The random variables @ and W arc 12 independent, and, by a change of variables, @ has density function fg(q) = ge 27 , g > 0. We recognize the distribution of (@, ¥) as that of the polar coordinates of (X, ¥} where X and Y are independent 4 (OQ, 1} variables. [Alternatively, the last step may be achieved by a two-dimensional change of variables.| . 

**==> picture [342 x 42] intentionally omitted <==**

9. The polar coordinates (R, ©) of (X, ¥) have joint density function 

**==> picture [26 x 16] intentionally omitted <==**

**----- Start of picture text -----**<br>
fret<br>**----- End of picture text -----**<br>


**==> picture [161 x 20] intentionally omitted <==**

Make a change of variables to find that ¥/¥ = tan © has the Cauchy distribution. 10. By the definition of Z, 

**==> picture [311 x 43] intentionally omitted <==**

£1, Suppose g is increasing, so that A(x) = —g(1 — x) is increasing also. By the FKG inequality of Problem (3.11.18b), « = cov(e(U), —2(] — U)) = 9, yielding the result. Estimating J by the average (2n)—! yen g(U;-) of 2a random vectors U, requires a sample of size 2n and yields an estimate having some variance 2nc7. If we estimate 7 by the average (2n)—! {ry g(U,) + gl — Ur}. we require a sample of size only #, and we obtain an estimate with the smaller variance 2n(e* — «), 12. (a) By the law of the unconscious statistician, 

**==> picture [181 x 24] intentionally omitted <==**

(b) This is immediate from the fact that the variance of a sum of independent variables is the sum of their variances; sce Theorem (3.3.11b). {c) This is an application of the strong law of large numbers, Theorem (7.3.1). 13. (a) If is uniform on [0, 1], then X¥ = sin(5 7 £/) has the required distribution. Thisis an example of the inverse transform method, (6) If U is uniform on [0, 1], then | — u? has density function g@) = {2/1 _ x}, O<x <1. Now g(x) = (7/4) f(x), which fact may be used as a basis for the rejection method. 

## 4.12 Solutions. Coupling and Poisson approximation 

1, Suppose that E(a(X)) > E(u(¥)) for all increasing functions x. Letc € EB and set u = /, where ic(x)ay = to| ifxifx<c,>e, 

205 

[4.12.2]-[4.13.1] Solutions 

Continuous random variables 

to find that P(X > ¢) = EG (X)) = EUe(¥)) = PUY > ). Conversely, suppose that ¥ >. ¥. We may assume by Theorem (4.12.3) that X and ¥ are defined on the same sample space, and that P(X > ¥) = 1. Let u be an increasing function. Then P(a(X) > a(¥)) > P(X = ¥) = 1, whence E(u(X) — a(¥)) = 0 whenever this expectation exists. 2. Leta = p/A, and let {f, : r > 1} be independent Bernoulli random variables with parameter a. Then Z = aan ) 7, has the Poisson distribution with parameter Aw = jz, and Z =< X. 3. Use the argument in the solution to Problem (2.7.13). 

4. Forany ACR, P(X #¥)>P(X€ A, Y © A°) = POX € A)— P(X © A, ¥ € A) = P(X € A) -EUY € A}, 

and similarly with X and ¥ interchanged. Hence, 

P(X # ¥) = sup |P(X © A) — PCY € A)| = ydrv(X, ¥). ACR 

5. For any positive x and y, we have that (y — x)t+xA¥ = y, where x Ay = min{x, y}. It follows that SOUR — frat = SOLA@ — fr@t =1-S° ROA fy, 

k & k 

and by the definition of dpy(X, ¥) that the common value in this display equals yary (X, F) = 8. Let U be a Bernoulli variable with parameter 1 — 6, and let ¥, W, Z be independent integer-valued variables with PV =) = {fx — AW)"/6, PCW = &) = (fy) — fro}/8, PZ = ky = fx lk) A fr — 8). Then X’ = UZ+(1—U)V and ¥’ = UZ + (1 — UW have the required marginals, and P(X’ = Y’}=P(U = 1) = 1 — 8. See also Problem (7.11.16d). 6 Evidently épy(X, ¥) = |p — g|, and we may assume without loss of generality that p > g. We have from Exercise (4.12.4) that P(X = Y) = 1 — (p— gq). Let U and Z be independent Bernoulli variables with respective parameters 1—p+g andg/(1—p+q). The pair X’ = U(Z-1)41,¥' = UZ has the same marginal distributions as the pair X, ¥, and P(X’ = YD =E(U = 1) =1—p+qas required. To achieve the minimum, we set X" = 1— X’ and ¥” = F’, so that P(X” = ¥") = 1 — P(X’ = Y=p-q. 4.13 Solutions. Geometrical probability 

1, The angular coordinates YW and © of A and B have joint density f(y, o) = (On)~*. We make the change of variables from (p,0) HH (y,a) by p = cos{3 (a —wW}é= dr +o +), with inverse ywod— 50 —cos~! p, a=éd- 52 +cos! p, and Jacobian |#| = 2/y/1 — p?. 

206 

Geometrical probability 

Solutions [4.13.2]-[4.13.6] 

2. Let A be the left shaded region and B the right shaded region in the figure. Writing 4 for the random line, by Example (4.13.2), 

P(A meets both §; and $3} = P(A meets both A and B} = P(A meets A) + P(A meets B) — P(A meets cither A or B) o b(A) + b(B) — b(A) = b(X) - b(4), 

whence P(A meets 2 | A meets 5)) = [6(X) — C43] /(57). The case when 52 © 8 is treated in Example (4.13.2). When 5; 7 53 4 @ and S; A Sp 4 2, the argument above shows the answer to be [(S)) + &CS2) — 6(H))/8(S)). 3. With |/{ the length of the intercept J of A, with Sz, we have that P(A. meets 7) = 2|7|/8(5)), by the Buffon needle calculation (4.13.2). The required probability is 

**==> picture [368 x 107] intentionally omitted <==**

**==> picture [327 x 112] intentionally omitted <==**

5. (i) We may assume without loss of generality that the sphere has radius 1. The length X¥ = |AO| has density function f(x) = 3x? for 0 <x < |. The triangle includes an obtuse angle if B lies cither in the hemisphere opposite to A, or in the sphere with centre 3X and radius 3X, or in the segment cut off by the plane through A perpendicular to AO. Hence, 1 Ptobtuse) = 5 +E((ZXP) + Gx) lE IX| n(1 — y?) dy =ai tig1 t GY4,-lp;2Eg —X+ 3X")1 y3 = 3.5 (ii) In the case of the circle, X has density function 2x forO < x < 1, and similar calculations yicld 

**==> picture [291 x 66] intentionally omitted <==**

207 

[4.13.7]-[4.13.11] Solutions 

Continuous random variables 

7. Weuse Exercise (4.13.6). First fix P, and then Q, to find that 

E|APQ| = E[E(|APQ| | P}] = E|APG2] = JAG;G3|. With 6 = |AB| and A the height of the triangle ABC on the base AB, we have that |G,G3| = 3b and the height of the triangle AG]G2 is 2h. Hence, E|APQ| = 5° 40- h = Z|ABCI. 8. Let the scale factor for the random triangle be X, where X € (0, 1). For a triangle with scale factor x, any given vertex can lic anywhere in a certain triangle having area (1 — x)*|ABC|. Picking one at random from all possible such triangles amounts to supposing that X has density function f@jy=30 - xy*, 0 <x <1. Hence the mean area is |ABC| E(X*) = |ABC| [#0 1 3x°(1 —x)° dx = yJABC. 9. We have by conditioning that, forO < z < a, F(z,a+da)za a)== F(F(z,a)(|a+da———) + Por => a —z)-——y. (a28+day*_, ++ oldaoda) 2d 2d = F(z, a) ( - 7a +2."a 4 4 o(da), and the equation follows by taking the limit as da | 0. The boundary condition may be taken to be F{a,a) = 1, and we deduce that F(z,a)==-(=),2a a 2 O<z<a. Likewise, by use of conditional expectation, m;,(a 2da 2da +da) =m,{a} (: = =m)a +E((a — X)") . —a +o(da). Now, E((a— 4X)" = a? fr +1), yielding the required equation, The boundary condition is #1, (0) = 0, and therefore 

**==> picture [94 x 22] intentionally omitted <==**

10. If a great circles meet each other, not more than two at any given point, then there are 2(5) intersections. It follows that there are 4(3) segments between vertices, and Enuler’s formula gives the number of regions a3 nf — 1) + 2. We may think of the plane as obtained by taking the limit as R — oo and ‘stretching out’ the sphere. Each segment is a side of two polygons, so the average number of sides satisfies 4n(n — 1) ——— > 4 asin > OO. 2+n{n — 1) 11. By making an affine transformation, we may without loss of generality assume the triangle has vertices A = (0,15, B = (0,0), C = (1,0). With P = (X, Y), we have that 

**==> picture [259 x 43] intentionally omitted <==**

Problems 

Solutions [4.13.12}-[4.14.1} 

Hence, 

a = xdy= —x-— ogx | dx = —-—-, E|BLN| 2fapc —*"21 — Ey)_axg f(do —_ytx \a m362 and likewise E|CLM| = E|ANM| = 4x? — 3. It follows that EILMN| = (10 — 22) = (10 — 77) |ABC]. 

12. Let the points be P, Q, R, S. By Example (4.13.6), 

## P (one lies inside the triangle formed by the other three) = 4P(S € POR) = 4- by. 

13. We use Crofton's method. Let m{a) be the mean area, and condition on whether points do or do not fall in the annulus with internal and external radii a, a + h. Then m(a +h) a 6 6h a = m{a) (—ath + |—a +0(h)| m(a), 

**==> picture [368 x 128] intentionally omitted <==**

## whence m(a) = (35a”)/(48z). 

14. Let @ be the radius of C, and let R be the distance of A from the centre. Conditional on R, the required probability is (a — R)*/a?, whence the answer is E((a — R)*/a*) = fy (1 —r)?2r dr = }. 15. Leta be the radius of C, and let 2 be the distance of A from the cenire. As in Exercise (4.13.14), the answer is E((a — R)?/a) = fea —1)33r? dr = sh. 

## 4.14 Solutions to problems 

1. (a) We have that 

JIfSp eH)24,2 dy dy = Ifx e2rdrd@=n. Secondly, f > 0, and it is easily seen that feo f(x)dx = 1 using the substitution y = (* —- w)/(ov2). (b} The mean is hoon x(2n) Ze1 2”_1,2 dx, which equals 0 since xe” 2*1,2 is an odd integrable function. The variance is f°,. x?(27) 1Ze” 2*1.2 dx, easily integrated by parts to obtain 1. 

209 

(4.14.2}-[4.14.5] Solutions 

Continuous random variables 

(c} Note that 

d _1,2 _y _1,2 dy< {ye 2) } = -(1ty%e7?™, dyd {or — yer292 \ = -(1-3y He _1,22”, and also] —3y74 < 1 < 14 yo. Multiply throughout these inequalities by e— 2”1,2 /./27, and integrate Over |x, ©), to obtain the required inequalities. More extensive inequalities may be found in Exercise (4.4.8). (d) The required probability is e(x) = [1 — (x + a/x}]/[1 — ®(x)]. By (c), 

**==> picture [368 x 164] intentionally omitted <==**

4, (a) (i) Let Foy = sup{x : # {x} = y}, so that PUF(X) Sy) SPX SFU) SFE TO) ay, | OK ¥ KL (ii) Plog F(X) = y) = PUR (X) =e) = 1l—eVify=0 (b}) Draw a picture. With D = PR, P(D < d) = P(tan -——POR < d) = P(POR-_—~ < tan=! d) = —bia1 (F +tanta), 

Differentiate to obtain the result. 

5. Clearly PU > s4x|X>5)o PXhasty oO—A(s+a} PUX > 5) e7As if x,s > 0, where 4 is the parameter of the distribution. Suppose that the non-negative random variable ¥ has the lack-of-memory property. Then G(x) = P(X > x) is monotone and satisfies G(0) = 1 and G(s + x) = G(s)G(x) fors,x > 0. Hence G(s) = e~“* for some A; certainly 4 > O since Gfx) < 1 forall s. Let us prove the hint. Suppose that g is monctone with g(0} = 1 and gis +4} = g(s)g(t) for s,t > Q. Poran integer m, g(m) = g(l)g(m —-—1) = --- = gC)". For rational x = m/n, a(x)" = gim) = g(1)" 80 that g(x} = g(1)}*; all such powers are interpreted as exp{x log g(1)}Finally, if x is irrational, and g is monotone non-increasing (say), then g(w@) < g(x) = gfv) for all 

210 

Problems 

Solutions [4.14.6|-[4.14.9] 

rationals « and v satisfying »v < x < u. Hence g({1)* < g(x) < g(1)”. Take the limits asu | x and v ¢ x through the rationals to obtain g(x) = e4* where ys = log g(1). 6. If X and Y are independent, we may take g = fy and A = fy. Suppose conversely that S(%, y) = g()a(y). Then fx) = acs) f—oXbes) kQy)dy, fyO)= ny f—oXoO B(x)dx and l= F—OO| OO fyQ}dy = F—] ODOO gia dx -—oOte.) h(y)dy. Hence fy(x)fy (y) = gQ)ak(y) = f(x, y), so that X and ¥ are independent. 7. They arenotindependentsince P(Y <1, X > 1) = OwhereasP(Y < 1) > Oand P(X > 1) > 0. As for the marginals, x(x) OO ¥ .[=2e][%(1-e][ ”),] =|x 2e*% dy = 2e*%, fy = [0 2e-*[VY][ dx] for x, y > 0, Finally, XO OO E(XY) = fx=0|Jy=x xy2e “%dxdy=1 and E(X) = 5, E(¥) = 5, implying that cov(X, ¥) = 4. 8 Asin Example (4.13.1), the desired property holds if and only if the length X of the chord satisfies X < J3. Writing R forthe distance from P to the centre O, and © for the acute angle between the chord and the line OP, we have that X = 2/1 — R? sin? @, and therefore P(X < J/3) =P(Rsin® > 4). The answer is therefore I 1 r(r=——2sinQ --/x2 Jo f3% p(r>——)2sind1 ae, which equals 5 — Jf3/ (2s) in case (a) and § +x7! log tan(zr /12) in case (b). 9, Evidently, 

Secondly, 

**==> picture [256 x 217] intentionally omitted <==**

211 

[4.14.10]-[4.14.11] Solutions 

Continuous random variables 

Hence var(W) < var(V) < var(/}, 

10. Clearly the claim is true form = 1, since the ['(A, 1) distribution is the exponential distribution. Suppose it is tue forn < & where & > |, and consider the casen = & +1, Writing f, for the density function of S,, we have by the convolution formula (4.8.2) that Feti(e) x a4 ak yktl pax x 1 , = [0 FROG —y) dy = fo ———Th yhNegAEP) dy = ——rk |Jo yay, which is easily seen to be the P(A, & + 1} density function. 11. (a) Let 2), Z5,..., 2m+, be independent exponential variables with parameter 4. Then, by Problem (4.14.10), X = Z) +--+ + Zm is TA.m), ¥! = Zyyy +--+ + Zagy is P(A, 9), and X'+ ¥’ is [(a,m-+ 9). The pair (X, ¥) has the same joint distribution as the pair (X’, ¥"}, and therefore X -+ ¥ has the same distribution as X’ + ¥",ie., [(A, a+ 4). (b} Using the transformation « = x + y,v = x/(x + y), with inverse x = wv, y = (1 — v), and Jacobian j= | ]-yu -xit | — we find that U = X + ¥, V = X/(X + ¥) have joint density function fu,v(4,v) = fx,y (uv, a ~ v))lat = Toraypita wy tw ~ vyte My _ ata ytttnal yoke prol a - vy! Tom +n) Bim, 7) forw > 0,0 < v =< 1. Hence U and V V are independent, U being [(A, m+), m+), and V having the beta beta distribution with parameters m m and a. (c) Integrating by parts, PDX >= [2 —(m—lI)!p48 ty = f-—NON pel nae oo a A ne im — DIym € ly +f m2(m— 2)" é ke x dat m—1 = eo GE + PK >t) (m— 1)! 

forw > 0,0 < v =< 1. Hence U and V V are independent, U being [(A, m+), m+), and V having the beta beta distribution with parameters m m and a. (c) Integrating by parts, 

where X’ is [(A, m — 1). Hence, by induction, 

**==> picture [157 x 25] intentionally omitted <==**

(d) This may be achieved by the usual change of variables technique. Alternatively, reflect that, using the notation and result of part (b), the invertible mapping wu = x + y¥, v = x/(x + ¥) maps a pair X, ¥ of independent (7(4, 1) and T'(A, »)) variables to a pair U, V of independent (T'(A, m +.) and Bm, nj) variables. Now UV = X, so that (figuratively) 

“PQ.m +n) x Bima} = TCA, my”. 

Replace n by a — m to obtain the required conclusion. 

212 

Problems 

Solutions (4.14,12}-[4.14.15] 

12. (a) Z = X? satisfies 

**==> picture [347 x 67] intentionally omitted <==**

PZ Dre Fd 4) a ay <2) = PX + XZ Sz = e 2 dxdy . x@pylez 20 -|r=0ve ]Ja=ople —2%p13oP rdrdo =1—e72%,1 the x72) distribution function, (c) One way is to work in n-dimensional polar coordinates! Alternatively use induction. It suffices to show that if X and ¥ are independent, X being x7) and ¥ being x72) where a > | , then Z=X4+Y¥ is x7 (Kn + 2). However, by the convolution formula (4.8.2), fz@= zfo-e/2 1)3" "ge 4 1 1, 1 Jof —_|T@/2) a* {he> dent dx = ce2*z3", z=, 

for some constant c. This is the x2(n + 2) density function as required. 13, Concentrate on where x occurs in fx)y(x | ¥); any multiplicative constant can be sorted out later: 

Jxjy&| | y) = ffxyG,2 -—— y) =e (y) exp ¢ —-— | ss | x?SS - Qxpy>— 2ox(y — j12) fro) PY 20 —p) lar? 0109 by Example (4.5.9), where cj (y) depends on ¥ only. Hence | 21 — p2)o? , for some co(¥}. This is the normal density function with mean jy + po oF (1 - p?). See also Exercise (4.8.7). (y — j29)/o9 and variance 14. Setuw = y/x,u = x, with inversex = v, y = uv, and |/| = |v]. Hence the pair U = ¥/X, V = X has joint density fy y(u,v) = fy yw, uv)|u| for —co < u,v < oo. Therefore fy (uz) = fe Flu, uvjlvl| dv. 15. By the result of Problem (4.14.14), Y = ¥/X has density function 

fo =foOoO fOdFeyWvlay, and therefore it suffices to show that & has the Cauchy distribution if and only if Z = tan—! U is uniferm on (— 4, 51). Clearly F(Z <@) = FU < tané), —ty <fi< dir, 

213 

[4.14.16]-[4.14.17] Solutions 

Continuous random variables 

whence {7 (@) = fy (tan@) sec?6. Therefore fz@)=nx 1 (for |6| < 57) if and only if fulw)Uwe’ == —5 +—— 2)> -O <i < OO. When f is the (0, 1) density, feosomiaide=2 fe cas, Joc[a 0|2x 1 2cpyy2 which is easily integrated directly to obtain the Cauchy density. In the second case, we have the following integral: doo| °° (L +7)rra? |x|+ xttot 9%) dx. In this case, make the substitution z = x* and expand as partial fractions. 16. The transformation x = rcos@, y =rsin@ has Jacobian / = r, so that Frio(r, 1 _1,2 0) = sre 2, r>0, O0<6 <2n. Therefore R and @ are independent, © being uniform on [0, 277), and R? having distribution function P(R? < a) =|0Va re-2"19 dr = 1-7 2%;1 this is the exponential distribution with parameter , (otherwise known as ven 1) or x7(2)). The 1,2 density function of R is fy(r) = re 72” forr > 0. Now, by symmetry, 

**==> picture [369 x 90] intentionally omitted <==**

17. (i) Using independence, 

PU <u) =1-P(X > a, ¥ > uw) =1-(1- Fx@))(1 - Fy). 

## Similarly 

**==> picture [340 x 112] intentionally omitted <==**

Problems 

Solutions [4.14.18]-[4.14.19] 

**==> picture [356 x 61] intentionally omitted <==**

(b) Clearly, for w > 0, 

PU <4, W> w= PU su,W>w,X = YO+PU <u, W > w,X> ¥). 

Now 

**==> picture [333 x 136] intentionally omitted <==**

an expression which factorizes into the product of a function of » with a function of w. Hence L’ and W are independent. 

19, Y =X+Y,V = XN have joint density function fy(u — v) fy (v}, 0 < vu < uw. Hence fvywlo= fuy@,») _ fru ~wfx@) | fulw) fy fru —y) Fx) dy (a} We are given that fyjy(v | #) = wu! forO < v <u: then felu=vfeon = 12 [frait —fxovay 

is a function of # alone, implying that 

**==> picture [201 x 23] intentionally omitted <==**

In particular fy (4) and fy («) differ only by a multiplicative constant; they are both density functions, implying that this constant is 1, and fy = jy. Substituting this throughout the above display, we find that g(x) = fxGr)/fy (0) satisfies ¢(0) = 1, 2 is continuous, and giv — vye(v) = g(u) for 0<v <a. From the hint, g(x) = e—** forx > 0 for some A > 0 (remember that g is integrable), (b) Arguing similarly, we find that fy(u—v)fx@) Cc g-l p-1 f" = yayi (a — uD #Q fylu —y) fxn dy 215 

[4.14.20]-[4.14.22] Solutions 

Continuous random variables 

for 0 < uv < uw and some constant c. Setting fx(v) = x@yve—!, fyQ) = acyye-], we obtain atu —v)x(v) = Adu) for 0 < v < uw, and for some function A. Areuing as before, we find that 7 and X are proportional to negative exponential functions, so that X and Y have gamma distributions. 20. We are given that U is uniform on [0, 1], so thatOQ < X,Y < 5 almost surely. ForO <€ < i €=PX4¥<6) < PX <6,¥ <Q)= P(X <6)’, and similarly e=RWX+¥>1-¢€) <PMX>4-4¥> 4-E) = RX > 5-6)" implying that P(X <)> fe and P(X > 5 —€) > Jé. Now de =P(4-e < X4+¥<« L+e)>P(X>5-€,¥ <e)+P(X <e,¥> 5-6) = 2P(X > 4 —e)P(X <€) > Ve)’. Therefore all the above inequalities are in fact equalities, implying that PLOY < €) = P(X > ; -e= Jjeif0<e < i. Hence a contradiction: b=PB(X+¥ <h)=P(X,¥ <2)-P(X,¥<}h, X4¢ V2 bh <PX<p. ¥<P=t. 21, Evidently 

**==> picture [317 x 21] intentionally omitted <==**

where the sum is over ul] permutations # = (71, 79,...,%,) of (1,2,...,2). By symmetry, each term in the sum is equal, whence the sum equals 

AlPCX, <y,,-..,X_ = Va.Xp < XQ <--+ < Xq). 

The integral form is then immediate. The joint density function is, by its definition, the integrand. 22, (a) In the notation of Problem (4.14.21), the joint density function of X (2), ....X (yj is galyav--s90) = |oO¥2 B(V1.---. Yn ay = ni L(ya,.-- YF OWS FO) FO) where F is the common distribution function of the X;. Similarly X(3),.-., X¢q) have joint density 3093, -+-5¥n) = AnlLG3,..., yn) F (93)? £3) --- FOn)s 

**==> picture [310 x 112] intentionally omitted <==**

Problems 

Solutions [4.14.23]-[4.14.25] 

(b) It is neater to argue directly. Fix x, and let 7, be the indicator function of the event {X, < x}, and let § = 2, +19 +--- + d,. Then S is distributed as bin(n, F(x)), and P(X) <x) =P(S>k)= >>i=k"fn (7) Foote — F(x). Differentiate to obtain, with F = F(x), "ifn _ FX i1 n-l i n-I-] yO) = > (i) 109 {era — ryt — a — Fa — Fy} =k () fo Fela — py-k by successive cancellation of the terms in the series. 23. Using the result of Problem (4.14.21), the joint density function is g(y) = n!L(y)F—" for O<y <T,1 <i <n, where y = (91, y2,.--,yn). 24, (a) We make use of Problems (4.14.22)-(4.14.23). The density function of Xj) is fx(x) = k(p)xk-} (1 — x)"-* for 0 < x < 1, so that the density function of nXgy is fate] ln) =BmKn(n—1)---(a—-k41) yy (1)x\n-k ale1 k-1,—x 

as n — og. The limit is the [(1, &) density function. (b) For an increasing sequence x(1), X(2), .--. X(n) in [0, 1], we define the sequence u, = —n log x(n), uy = —klog(x(y/*(K41)) for | < k < n. This mapping has inverse X(n) = e n/n X(k) = xa iye “elt = exp{ - Sointaixckist with Jacobian J = (—1)"e"“1~42~~"""“" X(n)[we][obtain][a][family][U;,][U2,...,][Uy,][of] /n}.[ random] Applying[variables] the mapping[with][joint] to the[density] sequence[g(u,,42,...,4n)] X (1), X(2),---;= e 4I~¥2— "Hn for u; > 0,1 <i <n, yielding that the UV; are independent and exponentially distributed, with parameter 1. Finally log Xqj) = — S77; i ly, {c) In the notation of part (b), Z, = exp(—U,) for 1 < k <n, a collection of independent variables. Finally, UV, is exponential with parameter 1, and therefore P(Z, <2) =U, > —logz) =e =z, =O <<. 

25, (i) (X1, X2, X3) is uniformly distributed over the unit cube of R?, and the answer is therefore the volume of that set of points (x), x2, x3) of the cube which allowa triangle to be formed. A triangle is impossible if xj > x2 + x3, Or x2 > xX) + 2X3, Or x3 > X] +X. This defines three regions of the cube which overlap only at the origin. Each of these regions is a tetrahedron; for example, the region x3 > xy + x2 is an isosceles tetrahedron with vertices (0, 0, 0), (1,0, 1), (0, 1, 1), (0, 0, 1), with volume é Hence the required probubility is 1 — 3 - i — 7 (ii) The rods of length x1, +2, ..., Xn fail to form a polygon if eitherx) > x2 ++%3+---+x, or any of the other x — 1 corresponding inequulities hold. We therefore require the volume of the n-dimensional hypercube with x corners removed, The inequality x, > x2 +23+---+ 2, corresponds to the convex hull of the points (0,0,..., 0), (1,0,...,0), 1, 1,0,...,0), 1,0, 1,0,...,0),...,1,0,...,0, 1. 

217 

[4.14.26]-[4.14.27] Solutions 

Continuous random variables 

Mapping x) +> 1 — x;, we see that this has the same volume V» as has the convex hull of the origin 0 together with the n unit vectors €;,€2,...,@n. Clearly V2 = 4, and we claim that Vz = 1/nl. Suppose this holds for x < &, and consider the case nh = k. Then 

**==> picture [114 x 23] intentionally omitted <==**

Ve = f dxy Vy_1(0, xe2,..., x14) where V,_1 (0, x, e9, ..., xe;) is the (k — 1)-dimensional volume of[the][ convex][hull][of][0,][x;][ e3,][...,] xje,. Now Vg—1 ‘ xk} 7-10,(0, x e2x1e2,.-.,x7e,)xye@x) == xp 281)Ven] = &—1!<b _, so that VE =|o 11 (&-1)!yted dx = —,x!1 The required probability is therefore 1 — #/(a!) = 1—- {[(# -— py, 26. (i} The lengths of the pieces are / = min{X,, Xo}, ¥ = |X, — X2|,W = 1—-U — V,[and][we] require that 7 < V + W, etc, as in the solution to Problem (4.14.25). In terms of the %; we require either: =X) <5, IX)-Xol< 43, 1-X2 <4, or: Xe < 5s |X, — X>| <4, 1-X,< 5. 

Plot the corresponding region of R*. One then sees that the area of the region is i which is therefore the probability in question. 

(ii) The pieces may form a polygon if no piece is as long as the sum of the lengths of the others. Since the total length is 1, this requires that each piece has length less than 5: Neglecting certain null events, this fails to occur if and only if the disjoint union of events Ag U A; U--> U Ay occurs, where Ag = {no break in (0, 5], Ay = {no break in (X,, Xz + an forl <k <n; remember that there is a permanent break at 1. Now P(Ag) = 4)", and fork > 1, l 2 PAR 1yn-l Lyn = [PUR | Xe= aide = [uy lar = G0 Hence P(Ap U Ay U-+- U Ap) = Gt + 1927" whence the required probability is 1 — (2 + 1)}27". 27, (a) The function g(t) = (t? /p}+ (t—? /g), fort > 0, has a unique minimum att = 1, and hence g(t) = g(1) = 1 forr > 0. Substitute t = x!/%y~1/? where ee {E|XP}1/P {E| ya} 1/4" 

(we may as well suppose that P(X¥ = 0) 4 1) to find that 

**==> picture [272 x 45] intentionally omitted <==**

218 

Problems 

Solutions [4.14.28]-[4.14.31] 

(b) We have, with Z = |X + Y|, 

**==> picture [221 x 32] intentionally omitted <==**

by Hilder’s inequality, where p~! + g—! = 1. Divide by {E(Z?)}!/¢ to get the result. 28. Apply the Cauchy—Schwarz inequality to |Z| 20-4)1 and |Z|2°**,i where 0 < a < 8, to obtain {E|Z°|}? < E|Z°-9| E|Z°+*|, Now take logarithms: 2g(b) < g(b — a) + g(6 +4) forO <a <b. Also g(p) > g{0) = 1 as p | 0 (by dominated convergence), These two properties of g imply that g is convex on intervals of the form (0, M) if it is finite on this interval. The reference to dominated convergence may be avoided by using Holder instead of Cauchy—Schwarz. By convexity, g(x)/x is non-decreasing in x, and therefore g(r)/r > g(s)/s if0 <s <r. 29, Assume that X, ¥, Z are jointly continuously distributed with joint density function f. Then 

**==> picture [260 x 24] intentionally omitted <==**

Hence 

**==> picture [252 x 73] intentionally omitted <==**

Alternatively, use the general properties of conditional expectation as laid down in Section 4.6. 30. The first car to arrive in a car park of length x + 1 effectively divides it into two disjoint parks of length ¥ and x — Y, where ¥ is the position of the car’s leftmost point. Now Y is uniform on [0, x], and the formula follows by conditioning on Y. Laplace transforms are the key to exploring the asymptotic behaviour of m(x)/x as x —> 00. 

31. (a) Ifthe needle were of length d, the answer would be 2/2 as before. Think about the new needle as being obtained from a needle of length d by dividing it into two parts, an ‘active’ part of length L, and a ‘passive’ part of length d — Z, and then counting only intersections involving the active part. The chance of an ‘active intersection’ is now (2/7){L/d) = 2L/{(za@). (b) As in part (a), the angle between the line and the needle is independent of the distance between the line and the needle’s centre, each having the same distribution as before. The answer is therefore unchanged. 

(c) The following argument lacks a little rigour, which may be supplied as a consequence of the statement that S has finite length. Fore > 0, let xj, x2, ..., x, be points on S, taken in order along S, such that x9 and x, are the endpoints of S, and |xj4,; — x;| < € forO <i <n; |x — y| denotes the Euclidean distance from x to y. Let J; be the straight line segment joining x; to x;41, and let 7; be the indicator function of {4; 1 4 4 2}. If € is sufficiently small, the total number of intersections between Jp U J) U---U J,_) and S has mean 

**==> picture [119 x 29] intentionally omitted <==**

**----- Start of picture text -----**<br>
n-] 2 n—-l<br>DEW) = =o Db — |<br>ix0 i=0<br>**----- End of picture text -----**<br>


219 

[4.14.32]-[4.14.34] Solutions 

Continuous random variables 

by part (b). In the limit as « | 0, we have that 5°; E(/;) approaches the required mean, while 

**==> picture [115 x 29] intentionally omitted <==**

32. (i} Fix Cartesian axes within the gut in question. Taking one end of the needle us the origin, the other end is uniformly distributed on the unit sphere of R°. With the X-ray plate parallel to the (x, y)-plane, the projected length V of the needie satisfies V > v if and only if |Z| < 1/1 — v2, where #, is the (random) z-ccordinate of the ‘loose’ end of the needle. Hence, for 0 < v < 1, PV 4/1 — v2 >v) =P(-V1—v < Z< V1 02) = —_8 = V1», since 47 4/1 — v2 is the surface area of that part of the unit sphere satisfying |z| < 1/1 — v* (use Archimedes’s theorem of the circumscribing cylinder, or calculus}. Therefore V has density function fe@= u/v l—vforO<v<1, (ii) Draw a picture, if you can. The lengths of the projections are determined by the angle @ between the plane of the cross and the X-ray plate, together with the angle Y of rotation of the cross about an axis normal to its arms. Assume that © and W are independent and uniform on [0, 57). If the axis system has been chosen with enough care, we find that the lengths A, B of the projections of the arms are given by A = cos? W + sin* W cos? ©, B = \/ sin? W + cos? W cos? ©, with inverse © =cos-! + A2 + B2-1 W = tan! leas , 1— 82 

Some slog is now required to calculate the Jacobian J of this mapping, and the answer will be fa.pla, 6) = 4|J|n—* for 0 < a,b < 1a*4 67 > 1. 33. The order statistics of the X; have joint density function A(x), 49.0.0. 4n) =A a! exp(— x)i=]n 

on the set / of increasing sequences of positive reuls. Define the one-one mapping from / onto (0, oo)" by JI = Rx, ye = (+1 —r)G@, —4,-1} forl<ra, with inverse x; = S"h.-) Ye/(# —& +1) fory = 1. The Jacobian is (# 1)! whence the joint density fonction of ¥], ¥o,..., ¥p_ is ohn!] exp(- yx)fi =i" exp(- >n »). 34. Recall Problem (4.14.4). First, 2; = F(X;), 1 < i <n, is a sequence of independent variables with the uniform distribution on [0, 1]. Secondly, a variable U/ has the latter distribution if and only if — log Y has the exponential distribution with parameter 1. 

220 

Solutions [4.14.35]-[4.14.37] 

## Problems 

Itfollows that L; = — log F(X;), 1 <f <n, isasequence of independent variables with the exponential distribution. The order statistics £(1),..., £(») are in order — log F(X (ny), -.., — log F(X ay), since the function —log F(-) is non-increasing. Applying the result of Problem (4.14.33), Ey = —n log F(X ,)) and 

Ep = —(v+1— r){log F(X (n41-r) — log F(X@i2-r)}, l<r<n, ate independent with the exponential distribution. Therefore exp(—£,), 1 < 7 <n, are independent with the uniform distribution, 

35. One may be said to be in state j if the first j — 1 prizes have been rejected and the th prize has just been viewed. There are two possible decisions at this stage: accept the /th prize if it is the best so far (there is no point in accepting it if it is not), or reject it and continue. The mean return of the first decision equals the probability j/ that the jth prize is the best so far, and the mean retum of the second is the maximal probability f(j) that one may obtain the best prize having rejected the first /. Thus the maximal mean return V(;) in state j satisfies 

V(j) = max{j/n, f(/)I- 

Now j/n increases with j, and f(/) decreases with j (since a possible stategy is to reject the (j + L)th prize also). Therefore there exists / such that j/n < f()) if and only if 7 < J. This confirms the optimal stategy as having the following form: reject the first J prizes out of hand, and accept the subsequent prize which is the best of those viewed so far. If there is no such prize, we pick the last prize presented. Let Ils be the probability of achieving the best prize by following the above strategy. Let Ay be the event that you pick the &th prize, and & the event that the prize picked is the best. Then, nh a My= k=J41>> PB| APA = kJS> +1 (5)k (4J i)1 =)‘i xeYoo J+l 1 and we choose the integer / which maximizes this expresion. When 1 is large, we have the asymptotic relation ly ~ (J/n) log(n/J). The maximum of the function Ay (x) = (x/n) log(n/x) occurs at x = n/e, and we deduce that J ~ n/e. [A version of this problem was posed by Cayley in 1875, Our solution is due to Lindley (1961).] 36. The joint density function of (X, Y, Z) is 

XY, 2) = mary1 OX 5 17,2(rr? — 2Ax— 2yey — 20 M+24,2442p+ where r* = x? + y? + 2”. The conditional density of X, ¥, Z given R = r is therefore proportional] to exp{Ax + jzy + vz}. Now choosing spherical polar coordinates with axis in the direction (A, 2, v), we obtain a density function proportional to exp(a cos @) sin@, where a = r\/A2 + wp? +2. The constant is chosen in such a way that the total probability is unity, 37. (a) ¢’(x) = —xo(x), so Hi (x) = x. Differentiate the equation for H, to obtain H,44(x) = xH,(x) — H/(x), and use induction to deduce that H, is a polynomial of degree » as required. Integrating by parts gives, when m <n, [Amer—oooo HntxdoG)de = 19" fH90te 4) xox) dx =cort [--00oe Hi (xp (x) dx Sea (oy |--00oo Hy”(x)(x) dx, 

221 

[4.14.38]-[4.14.39] Solutions 

Continuous random variables 

and the claim follows by the fact that AY” (x) = ml. (b) By Taylor’s theorem and the first part, 

whence 

**==> picture [225 x 73] intentionally omitted <==**

38. The polynomials of Problem (4.14.37) are orthogonal, and there are unique expansions (subject to mild conditions) of the form w(x} = ‘ean, a, H,(x) and v(x} = pean, 5, H, (x). Without loss of penerality, we may assume that E(t/} = E(V) = 0, whence, by Problem (4.14.374), ag = bo = 0. By (4.14.37a) again, 

**==> picture [332 x 243] intentionally omitted <==**

39. (a) Let ¥, = XQ) — X¢-—1y with the convention that X(q) = 0 and X~,41) = 1. By Problem (4.14.21) and a change of variables, we may see that Y;, Fo,..., ¥,41 have the distribution of a point chosen uniformly at random in the simplex of non-negative vectors ¥y = (y), ¥2,-.-. ¥n41) with sum 1. [This may also be derived using a Poisson process representation and Theorem (6.12,7).] Consequently, the Y; are identically distributed, and their joint distribution is invariant under permutations of the indices of the ¥;. Now ean ¥, = 1 and, by taking expectations, (a + DE(Y¥,) = 1, whence (b) We have that E(¥f}oD2 = a)x ntl — x)"nel dx = ———___.-_.-,2 if ann (n+ lin + 2) l= e|(S>atlr=l r,) 2| = (n + 1YE(Y2) + n(n + E(Y ¥2), 

222 

Problems 

Solutions 

[4.14.40]-[4.14.42] 

implying that 

] E(¥1¥2)(1%) == Cape———_-., sd and also E(( **X** (r)X(s))(7) X(5)) == rE)rE(Y? + r(s =— 1)E(¥,IE(Y] ¥2)¥2) = ——-_..@+D@+2)r(s(+1) 

The required covariance follows. 

40. (a) By paragraph (4.4.6), X7 is 1(5, 5) and Y? + Z? is (4, 1). Now use the results of Exercise (4.7.14). (b) Since the distribution of X2/R* is independent of the value of R* = X* + ¥? + Z2, it is valid also if the three points are picked independently und uniformly within the sphere. 41. (a) immediate, because the (0, 1) distribution is symmetric. (b) We have that 

[~90x remeonds =f90oO {6@o0x) + Goll - o-an)]}de = [-00oO e@are [-00oO o@oan—oaniax =, because the second integrand is odd. Using the symmetry of ¢, the density function of |¥| is b(x) + P(x) {PAx) — D(—-Ax)} + P(—x) + P(—x){ B(—Ax) — OAAx)} = 2G6(x). (c) Finally, make the change of variables W= I¥|,Z = (X +Aal¥P/v/1 F 42, with inverse |y| = w, x =zvV1+4 22 — Aw, and Jacobian \/1 + 22. Then fw,zw.z) = V14+A2 fxyy(zV 1 + a2 — Aw, w) =V1+i2 b(eV14+22-Aw) 26), = w > 0, rER. 

**==> picture [272 x 44] intentionally omitted <==**

**----- Start of picture text -----**<br>
The result follows by integrating over w and using the fact that<br>[0a (V1nas +22 — Aw) p(w) dw = LLEO2V¥1+2z)P(Az )<br>**----- End of picture text -----**<br>


42. The required probability equals 

**==> picture [347 x 33] intentionally omitted <==**

where U/,, Uz are N(O, 3), V), Vo are NCO, ds and U/;, 2, V;, V2 are independent. The answer is therefore = P32 + 2) < lr? a 2 a, p=P(5(Njp + Nz) < 5(NZ +Ng)) where the M; are independent N(0, 1) = P(K; < 4K) where the K; are independent chi-squared x*(2) GrenKy 1 Bsp=41 ] 223 

[4.14.43]-[4.14.48] Solutions 

Continuous random variabies 

where we have used the result of Exercise (4.7.14), and & is a beta-distributed random variable with parameters 1, 1. 

43, The argument of Problem (4.14.42) leads to the expression 

**==> picture [302 x 39] intentionally omitted <==**

where B is beta-distnbuted with parameters ;, 3, 44. (a) Simply expand thus: E[(X — 4)°] = E[X? — 3X74 + 3X? — 3] where w = E(X). (b) var(Sp) = no® and E[(Sy, — nyy?] = nE[(X1 — 2)3] plus terms which equal zero because (c) If ¥ is Bernoulli with parameter p, then skw(¥) = (1 — 2:~)/,/pq, and the claim follows by (b). (d) m, =A,mg =A+A?, my = A3 + 3A2 4 A, and the claim follows by (a). (ce) Since AX is(1, 0, we may as well assume thatA = 1. Itisimmediate thatE(X"} = Tittn)/T(), whence 3 skw(X) = t+rit + WtDG **+** 2)2) **—** 3r-#3rt **@** 4++ D+1)4 **2** 7 -—.2 pr Jt 

45, We find as above that kur(X) = Ging — 4mamy + 6momt — amt) {ot where mz = E(X*). (a) m4 = 30° for the N(O, 0) distribution, whence kur(X) = 304/o%. (b) m,; = r!/4", and the result follows. (c) In this case,mq = 24+ 623 4 742 4+, m3 = a3 4302 4A, mg =)? +A, andmy =A. (d) (var Sp)? = n2o4 and E[(S, — am))*)] = nE[(X) — m1)4] + 3ntn — Dot. 

46. We have asm —> oo that 

**==> picture [261 x 78] intentionally omitted <==**

By the lack-of-memory property, 

whence, by Lemma (4.3.4), 

**==> picture [340 x 23] intentionally omitted <==**

47. By the argument presented in Section 4.11, conditional on acceptance, X has density function fs. You might use this method when js is itself particularly tiresome or expensive to calculate. If a(x) and &(x) are easy to calculate and are close to fy, much computational effort may be saved. 48, M = max{U/), Uo,..., Uy} satisfies 

**==> picture [111 x 22] intentionally omitted <==**

224 

Problems 

Solutions [4.14.49]-[4.14.51] 

Thus, 

P(Z > z) = P(X > [ze] +2)4+ P(X =Le}4 1, ¥ < le} 41-2) — [je lzJ-2 lejtl—-z _ _ (e — lye 2! $e Derk. ele | _ ot 1—e! e—| 49. (a) ¥Y has density function e~¥ for y > 0, and X has density function fy (x) = ae~®%* for x > 0. Now ¥ > 3(X — a)? if and only if 12 Vae *%* <4ae 2 <i 2 ae a nt 5a which is to say that aVfy(X) < f(X), where a = ae?”te? /2/x. Recalling; the argument of Example (4.11.5), we conclude that, conditional on this event occurring, X has density function f. (b) The number of rejections is geometrically distributed with mean a~!, so the optimal value of a is 1,2 that which minimizes we~2° ./x/2, that is, « = 1. (c) Setting Z= { es—X withwith Pe)probability 5¢ \ conditional on ¥ > d(x —a)*, we obtain a random variuble Z with the N(0, 1) distribution. 

50. (a) E(X) = Ii) ] Vl-u2du=xn/4, Ey) 2 oF. ==x fJo sin@ dé = 2/zx. §1. You are asked to calculate the mean distance of a randomly chosen pebble from the nearest collection point. Running through the cases, where we suppose the circle has radius a and we write P for the position of the pebble, 

**==> picture [341 x 261] intentionally omitted <==**

[4.14.52]-{4.14.55] Solutions 

Continuous random variables 

52. By Problem (4.14.4), the displacement of R relative to P is the sum of two independent Cauchy random variables. By Exercise (4.8.2), this sum has also a Cauchy distribution, and inverting the transformation shows that © is uniformly distributed. 

53. We may assume without loss of generality that R has length 1. Note that A occurs if and only if the sum of any two parts exceeds the length of the third part. (a) If the breaks are at X, Y, where 0 < X < Y < 1, then A occurs if and only if 2Y > 1, and 2(¥ — X) <1 and2X < 1. These inequalities are satisfied with probability i. (b) The length X of the shorter piece has density function fy(x) = 2for0d <x < 7 The other pieces are of length (1 — X)¥ and (1 — X)(1 — Y), where Y is uniform on (0, 1). The event A occurs if and only if2¥ <2X¥+landXi¥Y—-XY> i, and this has probability 

**==> picture [176 x 27] intentionally omitted <==**

(c) The three lengths are X, $1 — X), (1 — X), where X is uniform on (0, 1). The event A occurs if and only ifX < (d} This tnangle is obtuse if and only if 

**==> picture [64 x 28] intentionally omitted <==**

which is to say that X > /2 — 1. Hence, 

**==> picture [287 x 59] intentionally omitted <==**

**==> picture [302 x 147] intentionally omitted <==**

K(R*) = E[(Xy — X2)"] + E[(, — ¥2)°] = 4E(X}) — 4{E(X))}? =4- fa? — 4(5a)* = 4a’. 

By a natural re-scaling, we may assume thata = 1. Now, X; — Xo and ¥; — Yo have the same triangular density symmetric on (—1, 1), whence (X; — X3)* and (¥; - ¥2)* have distribution 

226 

Problems 

Solutions [4.14.56]-[4.14.59] 

1 function F(z) = 2,/z — z and density function fz(z) =z 2 —1,for0 <z < 1. Therefore R* has the density f given by eG 1) ( I) a if@<r<l firs o We) \Vrae [, (z—-ley ) (5-1)Mt 2 dz ifl<r <2. The claim follows since [>1—fe ~r—Zz——1 dz =2 (sin-! yf?rb — sin [8ar forO<a<b<~ 1. 56. We use an argument similar to that used for Buffon’s needle. Dropping the paper at random amounts to dropping the lattice at random on the paper. The mean number of points of the lattice in a small element of area dA is dA. By the additivity of expectations, the mean number of points on the paper is A. There must therefore exist a position for the paper in which it covers at least [ A] points. 57. Consider a smull element of surface d§. Positioning the rock at random amounts to shining light at this element from a randomly chosen direction. On averaging over all possible directions, we see that the mean area of the shadow cast by dS is proportional to the area of dS. We now integrate over the surface of the rock, and use the additivity of expectation, to deduce that the area A of the random shadow satisfies E(A) = cS for some constant ¢ which is independent of the shape of the rock. By considering the special case of the sphere, we find c = i. It follows that at least one orientation of the rock gives a shadow of area at leust 15 . 

58. (a) We have from Problem (4.14.11b) that ¥, = X,/(X, +---4+ X;) is independent of X; + +++ X,, and therefore ofthe[variables] X41,[X+42.-°°°.Xe4i,¥1] +-+-- + Xei1. Therefore ¥, is independent of [¥,+5 : 5 = 1}, and the claim follows. (b) Let § = X, +--+. + Xy44. The inverse transformation xj = 218, x2 = 225, ..., X = Us, Xp] =F —zZps — Z9s — +--+ — zes has Jacobian 

**==> picture [326 x 152] intentionally omitted <==**

where j is a function of the given variables. The result follows by integrating over s. 59. Let C = (e,;s) be an orthogonal n x # matrix with ¢,; = 1/,/n for 1] <i <n. Let ¥, = an XiyCrs, and note that the vectors ¥; = (¥],, Yo;,.--; Yar), | < r <n, are multivariate normal. Clearly E¥;, = 0, and E(¥i, ¥js) = So ereesuEE(X ip Xju) = SO cpresud:u;j = SS crresrvjj = bps Ui; aed tu t 

227 

[4.14.60]-{4.14.60] Solutions 

Continuous random variables 

where 6;, is the Kronecker delta, since C is orthogonal. It follows that the set of vectors ¥, has the same joint distribution as the set of X,. Since C is orthogonal, X;, = > °S_j Csr ¥js, and therefore 

**==> picture [325 x 59] intentionally omitted <==**

**----- Start of picture text -----**<br>
5ij = Ss Csr Ctr Vis Fj _ PA]  s> iy > Xjr = So 851 Vis Ye _ in1 > Xin Te1 S Xjr<br>rae Fr r Sf r r<br>nal<br>= S> Vis Yjs ~ Yin Yin = s- Vis ¥js-<br>5 s=l<br>**----- End of picture text -----**<br>


This has the same distribution as 7;; because the Y, and the X, are identically distributed, 60. We sketch this. Let E[PQR| = m(a), and use Crofton's method. A point randomly dropped in S(a@ + da) lies in S(a@) with probability a G 2da —~\ + oda)6 a+da | =1—-——-40a . 

Hence 

dim 6m Gmip re de a en da a a where 7i,(a) is the conditional mean of |PQR| given that P is constrained to lie on the boundary of S(a). Let b¢x) be the conditional mean of |PQOR| given that P lies a distance x down one vertical edge. . BA P i By conditioning on whether Q and R lie above or beneath P we find, in an obvions notation, that ned( ) (2)x2A ma, Ry + (SSE)a-xip 2 may Ry + 2x(aae— x} Ry ay By Exercise (4.13.6) (see also Exercise (4.13.7)), mr, x, = 5(4a)(5a) = ga?. In order to find mp,, we condition on whether Q and R lie in the triangles 7; or 72, and use an obvious notation. Recalling Example (4.13.6), we have that m7, = wiz, = m . jax. Next, arguing as we did in that example, MT,Ty = 5 ; 5 {ax = fax = jax = hax}. Hence, by conditional expectation, MR, =4-d-doxty--daxt+5-§ + gax = qgper. We replace x by a — x to find mp,, whence in total b(n) w\213ax fa-—x\*13a(a—x) 2x(a@—x) a2 13 5 12ax 12x? (x) = (;(=) 4108 +((*)a ) 4108 Se8 — 108° —- 108 * 108 228 

Problems 

Solutions [4.14.61]-[4.14.63] 

Since the height of P is uniformly distributed on (0, a], we have that 

1 f¢ 11a? mp(a) =— b(xjdx = —. a [ (x) 108 

We substitute this into the differential equation to obtain the solution m(a) = pba?. Turning to the last part, by making an affine transformation, we may without loss of generality take the parallelogram to be a square. The points form a convex quadrilateral when no point lies inside the triangle formed by the other three, and the required probability is therefore 1 — 4rm(c) jae — 44 25 

61. Choose four points P, Q, R, § uniformly at random inside C, and let 7 be the event that their convex hull is a triangle. By considering which of the four points lies in the interior of the convex hull of the other three, we see that P(T) = 4P(S € POR) = 4E|PQR|/|C|. Having chosen PQ, R, the four points form a thangle if and only if S lies in either the miungle PQR or the shaded region A, Thus, P(T) = {|A| + E/PQR]}/|C], and the claim follows on solving for P(T). 62, Since X has zero means and covariance matrix I, we have that E(Z) = + ECX)L = 4, and the covariance matnx ofZ is E(L’X’KL) = LIL = V. 63. LetD = (d;;) = AB — C. The claim is trivial ifD = 0, and so we assume the converse. Choose i, & such that dj, 4 0, and write y; = ya djjxj = 8 + digxy. Now PCy, = 0) = E(Pig = —S/ dix | Sy). For any given 5, there is probability at least I that 14, 4 —S/dj,, and the second claim follows. Let %|,X0,...,X%_ be independent random vectors with the given distribution. If D 4 0, the probability that Dx, = 0 for 1 <s < m is at most chy, which may be made as small as required by choosing m sufficiently large. 

229 

## Generating functions and their applications 

## §.1 Solutions. Generating functions 

**==> picture [368 x 269] intentionally omitted <==**

(ii) It follows that 

**==> picture [209 x 115] intentionally omitted <==**

by L’Hipital’s rule. Also, 

Generating functions 

Solutions [5.1.3]-[5.1.5] 

whence the clair is immediate. 3, (i) We have thatGy y(s, t) = E(s*”), whence Gy y(s, 1) = Gx(s) and Gy yl, 1) = Gy). (ii) IFE|XY| < co then ~ . E(XY) =E(x¥s*-UF1) | sutel ~*¢as at x¥5.0)t ‘ s=t=1 

4. We write G(s, 7) for the joint generating function. 

**==> picture [313 x 115] intentionally omitted <==**

(the condition @|sz| < 1 is implied by the other two conditions on s and 1). The marginal generating functions are 66, = 9EW8(1SO7—as)(6— es} | gay = tot,l-at7 and the covariance is easily calculated by the conclusion of Exercise (5.1.3) us a(1 — a). (b) Arguing similarly, we obtain G(s, t) = (e — 1)/{e(] — te’~*)} if |t{e"~? < 1, with marginals 

**==> picture [305 x 267] intentionally omitted <==**

The marginal generating functions are 

[5.1.6]-[5.2.1] Solutions 

Generating functions and their applications 

where p+¢ = 1. (ii) More generally, if each toss results in one of f possible outcomes, the ith of which has probability p;, then the corresponding quuntity is a function of ¢ variables, x;,x2,..., x, and is found to be (pix, + paxe ++++ + pear)", 

6. We have that 

**==> picture [108 x 24] intentionally omitted <==**

**==> picture [160 x 24] intentionally omitted <==**

the probability generating function of the uniform distribution. See also Exercise (4.6.5). 

7. We have that 

**==> picture [320 x 30] intentionally omitted <==**

whence X, ¥, Z are independent. The same conclusion holds for any other set of exactly three random variables. However, G(x, y,z,w) # Gy()Gy(WGz(z)Gyw). 8. (a) We have by differentiating that E(X 2n) — 0, whence F(X = 0) = 1. This is not a moment generating function. (b) This is a moment generating function if and only if 3°, py = 1, in which case it is that of arandom variable X with P(X = a;) = pr. 9. The coefficients of s” in both combinations of G1, G2 are non-negative and sum to 1. They are therefore probability generating functions, as is G(as)}/G(a) for the same reasons. 

## 5.2 Solutions. Some applications 

**==> picture [344 x 133] intentionally omitted <==**

Now, 

so that 

**==> picture [256 x 49] intentionally omitted <==**

Equating coefficients of s'!, we obtain as required that 

**==> picture [199 x 51] intentionally omitted <==**

Some applications 

Solutions (5.2.2]-[5.2.4] 

Similarly, 

**==> picture [136 x 21] intentionally omitted <==**

whence the second formula follows. 

2. Let A; be the event that the ith person is chosen by nobody, and let X be the number of events Ay, Ag,.+-, An which occur, Clearly 

PAI fa-i\i fn-g-1yr Ai VAG) = (5) (4) andifi) eachAig of#---the #othersij, sinceto choosethis eventfrom requiresa set of eachsiveofn i,,...,— jf — i;1. toUsing chooseWaring’sfrom a setTheorem ofm — j(Problem people, (1.8.13) or equation (3.2.14)}, 

**==> picture [14 x 9] intentionally omitted <==**

## where 

**==> picture [201 x 89] intentionally omitted <==**

Using the result of Exercise (5.2.1), 

while P(X > 0) = 1. 3. (a) 

EG*+Y) = EfE@*t" | yy} = Ela PeK OD — wf(re®|)" 4h = explu(ee*| — 1}. {b) The probability generating function of X, is 

**==> picture [175 x 27] intentionally omitted <==**

Using the ‘compounding theorem’ (5.1.25), 

**==> picture [331 x 159] intentionally omitted <==**

[5.2.5]-[5.3.1] Solutions 

Generating functions and their applications 

the corresponding moment of the Poisson distribution with parameter A. 

§. Conditioning on the outcome of the first toss, we obtain Ay, = gf,; + pt] — Ay—,) fora = 1, where g = 1 — p and Ag = 1. Multiply throughout by s” and sum to find that H(s} = 372, s" Ay satisfies W(s) — 1 = (q¢ — pos A(s) + ps/(1 — 5), and so H() l-@gs l 1 1 = (l—s){1-(q—p)s}7— = fe}.2\1l-s 1-~-p)s 6. By considering the event that HTH does not appear in n tosses and then appears in the next three, we find that P(X > n)p2g = P(X =n + lpg + P(X =n +3). We multiply by "+3 and sum over # 10 obtain 1- Efs*)x a Pas? = pas*Bts*) + Ets), which may be solved as required. Let Z be the time at which THT first appears, so ¥ = minf{X, Z}. By a similar argument, P(Y > n)p?g =P(X = ¥ =nt+ lpg t+ P(X = ¥ =n +3) + P(Z=¥ =n4+2p, PUY > alg?p =P(Z =¥ =n4 lpg t+P(Z = ¥ =n4+3)+P(X =¥ =n4+ De. We multipy by s+] sum over n, and use the fact that P(Y =n) =P(X = ¥ =n} + P(Z =¥ =n). 7. Suppose there are » + | matching letter/envelope pairs, numbered accordingly. Imagine the envelopes lined up in order, and the letters dropped at random onto these envelopes. Assume that exacily j + 1 letters land on their correct envelopes. The removal of any one of these j + 1 letters, together with the corresponding envelope, results after re-ordering in a sequence of length n in which exactly j letters are correctly placed. [tis not difficult to see that, for each resulting sequence of length n, there are exactly j + | originating sequences of length x + 1. The first result follows. We multiply by s/ and sum over j to obtain the second. It is evident that G,(s) = s. Either use induction, or integrate repeatedly, to find thal Ga(s) = SP_g(s — D/r!t. 

8. We have for |s| < j2 + 1 that 

**==> picture [352 x 114] intentionally omitted <==**

9. Since the waiting times for new objects are geometric and independent, 

## 5.3 Solutions. Random walk 

**==> picture [357 x 51] intentionally omitted <==**

234 

Randam watk 

Solutions § [5.3.2]-[5.3.4] 

since P(Az4; | Ag) = PCA] | 49) = p/q for & > 0 by Corollary (5.3.6). 2. (a) We have by Theorem (5.3.1c) that 

**==> picture [271 x 31] intentionally omitted <==**

**----- Start of picture text -----**<br>
2a Py x<br>Sskk fy(2k) = 5 Fy(s) = ———— = 57 Pols) = > 5* po(2k — 2),<br>k=l v1 —s? k=l<br>**----- End of picture text -----**<br>


and the claim follows by equating the coefficients of s**. (b) It is the case that a, = P(5)42--- So, 4 0) satisfies 

**==> picture [75 x 35] intentionally omitted <==**

**==> picture [367 x 132] intentionally omitted <==**

Now equate the coefficients of 5°", (Aliernalively, use Exercise (5.1.2) 10 obtain the generating function of the a, directly.) 

3. Draw a diagram of the square with the letters ABCD in clockwise order. Clearly paaGn) = 0 if mis odd. The walk is at A after 2n steps if and only if the numbers of leftward and nghtward steps are equal and the numbers of upward and downward steps are equal. The number of ways of choosing 2k horizontal steps out of 2n is Cz). Hence Paa(2n) ="k=0"(Qn (3) art gon 2k 3a + py" + (a — py} = 3{1+C@—)""} with generating function Gals) = S78"a=,= paa(2n) = &2(1l-s1 {a1 + rm}1—{s(e—1 p}} Writing Fa(s) for the probability generating function of the time T of first return, we use the argument which leads to Theorem (5.3.1la) to find that Ga(s) = 1 + Fa(s)Ga(s), and therefore Fa(s) =1~Ga(s)7}. 

4. Write (X»,, ¥,) for the position of the particle at time n. It is an elementary calculation to show that the relations U,) = X,_, + ¥n, Va = Xn — ¥, define independent simple symmetric random walks U and ¥. Now T = min{x : Up, = m}, and therefore Gy(s} = {s~'(1 — ¥1—s?)}” for |s| <1 by Theorem (5.3.5). 

235 

[5.3.5 {5.3.6} Solutions 

Generating functions and their applications 

Now X — ¥ = Vy,so that $s1\7 Gx-y(s) s+s _ = E(E(s "7 | T)} =E (3 -) = Gr(3(s+s~')) where we have used the independence of {/ and V. This converges if and only if | iG + sy <1, which is to say that s = +1. Note that G7(s) converges in a non-trivial region of the complex plane. 5. Let T be the time of the first return of the walk S to its starting point 0. During the time-interval (0, 7), the walk is equally likely to be to the left or to the right of 0, and therefore 

L2n = TRL’ iff <2n, 2nR ifA T > 2n, where R is Bernoulli with parameter i, L’ has the distribution of 17,7, and R and L’ are independent. It follows that G2,(s) = Es L2n) satisfies i Gan(s) = D> 31 + 5**)G ogre (3) f 2k) + S* 5 +57") 2K) k=1 k>n where f(2k) = P(T = 2k), (Remember that £3, and T are even numbers.) Let H(s,t) = reo 12"G>,(s). Multiply through the above equation by 12 and sum over n, to find that H(s,t) = 4s, {FO + Fosn} + 4 (J) + 160) where F(x) = 37?°9 x7* (2k) and (x)= ~ 1 Soa" SV £0 = Fe <1, n= k>n l—x by the calculation in the solution to Exercise (5.3.2). Using the fact that F(x) = 1 — V1 — x2, we deduce that H(s,?) = 1/\/(. — t2)(1 — 5242). The coefficient of s2*t2” is P(L2, -3 «(-2) y (Lon = 2k) = —1y"-*. -1 = (Jen C}cn _ [2k\ [an —2k\ 1 onG one -0) =|, n—k 5) =PSx = 2n—2k= ¥). 6. We show that all three terms have the same generating function, using various results established for simple symmetric random walk. First, in the usual notation, es 2s? m=OS$ 4mP( Som =_ 0)5°" 2m _= 25 Po(s)‘ =_— das? 

Secondly, by Exercise (5.3.2a, b), 

**==> picture [317 x 48] intentionally omitted <==**

Random watk 

Solutions [5.3.7]-[5.3.8] 

Hence, oo 2 2 Qn _ s° Pols) bey 2s m0 SECT A 2m) = [+ SPO) = Tap Finally, using the hitting time theorem (3.10.14), (5.3.7), and some algebra at the last stage, Ox Ha IH oo th So 2" 2E| Sm] = 4 52 57" 2kP(Sa_ = 2K) = 4 S* 9? S$ Im fry (2m) m=0 m=0 k=1 m=0 k=1 d = 3 m d Fy fsy? 2s2 Si m=O28" k=1DL fxm) = 487 et = Waa 7. Let £, be the indicator of the event {5,, = 0}, so that $,4) = Sy + Xp41 + f,. In equilibrium, (Sg) = E(Sp) + E(X1) + E(dg), which implies that P(Sp = 0) = E(ig}) = —E(X}) and entails E{X,) < 0. Furthermore, it is impossible that P(Sg = 0} = O since this entails P{Sg = a2) = 0 for all a< oo. Hence E(X1) < Qif § is in equilibrium. Next, in equilibrium, 

**==> picture [209 x 13] intentionally omitted <==**

Now, 

w{zetXnti tee] — Fy} = E(c™ | Sy > OVE(Z™1 PCS, > 0) BgAnt the J) = 2E(2*1)P(S_ = 0). Hence E(z°0) = E(z*!) [{E(@%0) — P(Sp = 0)} + zP(Sp = 0) which yields the appropriate choice for E(z°°), 8. The hitting time theorem (3.10.14), (5.3.7), states that P(7o, = 2) = (|b|/n)P(S, = 6), whence E(Tpp(Top|| Tr Top < 90} = Php--_—..&< 50). 2 SS,(Sp =).= 6) The walk is transient if and only if p # i, and therefore E(7o, | Tp) < 00} < 00 if and only if pF 5. Suppose henceforth that p i. The required conditional mean may be found by conditioning on the first step, or alternatively as follows. Assume first that p < g, so that P(7Tp, < oc} = (piay® by Corollary (5.3.6). Phen 37, P(Sn = &) is the mean of the number A of visits of the walk to b. Now 

> P(N =r) = (2)p b pe” 1 -p), r=, where o = P(Sy = O for some n > 1) = 1 — |p ~ g|. Therefore E(V) = (p/ay’/|p — q| and E(Toe | Top < 00)= —_|G6 - ———..(iq)? (e/qy’ |p—4 We have when p > g that P(7g, < oc) = 1, and E(¥) = (p — gy. The result follows from the fact that E(Th,) = bE(T 91). 

237 

[5.4.1]-[5.4.4] Solutions 

Generating functions and their applications 

## 5.4 Solutions. Branching processes 

1. Clearly E(Z, | Zm) = Zmp"—™ since, given Zm_, Z, is the sum of the numbers of (n — m)th generation descendants of Z progenitors, Hence E(Zm Zn | Zm) = ze p—™ and E(ZmZn) = E{E(ZmZn | Zm)} = E(Z2,)"—™. Hence 

**==> picture [282 x 71] intentionally omitted <==**

and, by Lemma (5.4.2), 

2. Suppose 0 <r <n, and that everything is known about the process up to time r. Conditional on this information, and using a symmetry argument, a randomly chosen individual in the nth generation has probability 1/Z, of having as rth generation ancestor any given member of the rth generation. The chance that two individuals from the nth generation, chosen randomly and independently of each other, have the same rth generation ancestor is therefore 1/Z,. Therefore 

PIL <r) =E{P( <7 |Z,)} =Ed - Zz!) and so P(L=r)=P(L<r+l)—-PUL <r) =K(Z,!)-E(Zj,), 9 Osr <a. If0 < P(Z; = 0) < 1, then almost the same argument proves that P(XL = r | Z, > 0) = Nr — 1,4) forO <r <n, where n, =K(z;! | Zy, > 0). 3. The number Z, of mth generation decendants satisfies —n if p =a, P(Zn(Zn **= 0** )) **=** GaGy (0)= ntlg(p" -— 4") os putt — ntl PF whence, fora > 1, 

**==> picture [142 x 49] intentionally omitted <==**

It follows that E(7)} < 00 if and only if p < q. 4, (a) As usual, 

Gas) = G(G(s)) = 1 —afa(] — s)F}F = 1 — a! ta — 5)”,2 This suggests that G,(s) = 1 — @ltbt+-+p"— dl - 5)" for nz > 1; this formula may be proved easily by induction, using the fact that G,(s) = G(Gp_ (s)). (b) As in the above part (a), 

## Gals) = f-'(PFF (PUD) = FPP) = FU) 

238 

Age-dependent branching 

processes 

Solutions [5.4.5}-[5.5.1] 

where Pa(s) = P(P(s)). Similarly G(s} = f 7! (Px Cf (s))) forn = 1, where Py(s) = P(P,-165)). (c) With P(s) = as /{1 -—(1 —a@)s] where a = yo , itis an easy exercise to prove, by induction, that Prats) =a"s/{1 — (1 —a")s} fora > 1, implying that nom ljm Ga(s)n(s) == Py(s™)Pa(s™im= 2dena 

5. Let Z, be the number of members of the ath generation. The (# + 1)th generation has size Cai + f441 where Cy, is the number of natural offspring of the previous generation, und J,4) is the number of immigrants. Therefore by the independence, 

E(s?0+1 | Zp) = E(sr+! | Zn)H 6s) = GO)" His), 

**==> picture [344 x 242] intentionally omitted <==**

## 5.5 Solutions. Age-dependent branching processes 

1. {i} The usual renewal argument shows as in Theorem (5.5.1) that 

**==> picture [316 x 113] intentionally omitted <==**

239 

[§.5.2}-[5.5.2} Solutions 

Generating functions and their applications 

**==> picture [367 x 119] intentionally omitted <==**

(ii) Substitute G(s) = s2 into the last equation to obtain 

**==> picture [74 x 21] intentionally omitted <==**

with boundary condition Gg(s} = s. Integrate to obtain Ar + e(s) = log{1 — Gy} for some function e(s). Using the boundary condition atr = 0), we find that e(s) = log{1 — Go} = fog{] — s—!}, and hence G,(s) = se~*4/{1 — s(1 — e~*5}, Expand in powers of s to find that Z(t) has the geometric distribution P(Z(t} = & = (1 — e 49% -le*! fork = 1. 2. The equation becomes YFa7 =10464-63(1+G;) t 

with boundary condition Go(s) = s. This differential equation is easily solved with the result 

**==> picture [179 x 25] intentionally omitted <==**

We pick out the coefficient of s* to obtain 

**==> picture [170 x 23] intentionally omitted <==**

and therefore 

**==> picture [254 x 31] intentionally omitted <==**

**==> picture [352 x 48] intentionally omitted <==**

240 

Characteristic functions 

Solutions [5.6.1]-[5.7.2] 

## 5.6 Solutions. Expectation revisited 

1. Seta = E(X) to find that #(X) > wu (EX) + A(X — EX) for some fixed 4. Take expectations to obtain the result. 2. Certainly Z, = S77_, X; and Z = 77%, |X;| are such that |Z,| < Z, and the result follows by dominated convergence, 

3. Apply Fatou’s lemma to the sequence {—Xy :.n = 1} to find that E (lim sup Xn) — —E(lim inf — Xn) > — limint 2(— Xn) — fim sup E(Xn). 4. Suppose that E|X"| < oc where r > 0. We have that, if x > 0, 30 asx Pxi20) < f[x,00} uw[dF(u)] > os, 

where F is the distnbution function of |X|. Conversely suppose that x”P(|X]! > x) > O where r > 0, and letO <5 < ry. Now E|X5| = limag—sce fu a’ dF (u) and, by integration by parts, I0if “i dF(u) = [-#' ( = Fw)|,Mf +foOM swt] — F(u)) du. The first term on the right-hand side is negative. The integrand in the second term sutisfies su*~ 1 P(|X| > u) < su’! 4? for all large u. Therefore the integral is bounded uniformly in Af, as required. 5. Suppose first that, for alle > 0, there exists 8 = é(e) > 0, such that E(|X|f4) < € for all A satisfying P(A) < 8. Fixe > 0, and find x (> 0) such that P(|X| > x} < d(e). Then, fory > x, [widey sfa widrx@) +e (Xuron) sf x luldFxw) +e. -}¥ —x a Hence fy |u| dF y (4) converges as y > oc, whence E|X| < 0. Conversely suppose that E|X| < oc. It follows thatE (IX aay yy) > Qasy > co. Lete = 0, andHence findy such that E ([X|fqjxj>y}) < te. For any event A, Fa < Langs tig where B = {|X| > y}. E(|X|fa) © E(/X|fangc) + B (Xp) < yP(A) + $e. Writing é = e/(2y), we have that E(|X|/4}) < ¢€ if P(A) < 4. 

## §.7 Solutions. Characteristic functions 

1. Let X have the Cauchy distribution, with characteristic function @(s) = eI. Setting ¥ = X, we have that ys y(t) = @(2t) = e77l = by (tidy (1). However, X and ¥ are certainly dependent. 2. (ij) Itis the case that Re{¢@()} = E(cosX), so that, in the obvious notation, oS OK Refl — o(21)} = fl—o {1 —cos(2tx)} dF (x) = 2foo {1 — cos(t<)}{1 + cos(tx)} dF (x) < a/—ooS {1 — cos(tx}} dF (x) = 4Re{1 — A}. 

241 

[5.7.3]-{5.7.6] Solutions 

Generating functions and their applications 

Gi} Note first that, if X and ¥ are independent with common characteristic function @, then ¥ — Y has characteristic function 

wie) = Ee * BE) = o(d(—2) = 66H = OI. Apply the result of part (i) to the function y to obtain that 1 — le (2r)|? =< 4(1—- ratalae However |@(z}| = 1, so that 1 — |b (2e)| = 1 — |p (22)? = 4(1 — |p)|?) = 8 — [6 @))). 

3. (a) With my = E(X*), we have that 

**==> picture [149 x 28] intentionally omitted <==**

say, and therefore, for sufficiently small values of 6, 

**==> picture [111 x 29] intentionally omitted <==**

Expand S$(8)" in powers of #, and equate the coefficients of 8, a, a, in tum, to find thatk) (X) = #71, ko (X) = mg — mit, k3(X) = m3 — 3mymg + 2m}. (b) If X and ¥ are independent, Ky,y(@) = log{E(e9* )E(e9%)} = Ky(8) + Ky(@), whence the claim is immediate. 4. The (0, 1) variable X has moment generating function Ete?*) = 3?ip , 80 that Ky(@) = 507. 5. (a) Suppose X takes values in L(a, 6). Then lex (2m /b}| = » enti B(X = | = |e*riaiP ps ermEx =at bm =1 Xx fil since only numbers of the form x = a + bm make non-zero contributions to the sum. Suppose in addition that X has span , and that |@x(7)| = | for some 7 € (0, 2x/b). Then ox (T) = e'° for somec ¢ R. Now E(cos(TX —c)) = SE(e!P Xe ye HPX Hie) = 1, 

using the fact that E(e?*) — @x(T) =e! However cosx < 1 for all x, with equality if and only if x is a multiple of 27. It follows that FX — cis a multiple of 27, with probability 1, and hence that X takes values in the set £(e/T, 27/7). However 20 /T > b, which contradicts the maximuality of the span &. We deduce that no such T exists. (b) This follows by the argument above. 

6. Thisisa form of the ‘Riemann—Lebesgue lemma’, [tis a standardresult of analysis that, fore > 0, there exists a step function g, such that fo [f(x)— ge(x)| dx < €. Lethe) = fe eo (x) dx. Then oo ' faa] lx (0) — de(0)| = if—o et*(F(x) — ge(x)) dx| < |—o Ife) - geal[dx][ <e.] If we can prove that, for each €, |@_e (| -> GQasi —> +oo, then it will follow that |@y (t}| < 2e for all large t, and the claim then follows. 

242 

Characteristic functions 

Solutions § [(5.7.7]-{5.7.9] 

Now g-(x) is a finite linear combination of functions of the form cf, (x) for reals c and intervals A, that is ge(x) = ah cla, (x); elementary integration yields 

**==> picture [152 x 92] intentionally omitted <==**

where ax and 5, are the endpoints of Az. Therefore 

7. Vf X is NGz, 1), then the moment generating function of X2 is 

**==> picture [336 x 95] intentionally omitted <==**

It is tempting to substitute s = it to obtain the answer. This procedure may be justified in this case using the theory of analytic continuation. 8. (a) T? = X7/(¥/n), where X? is x2(1; 22) by Exercise (5.7.7), and Y is x2(n). Hence T? is F(1,n; 2). (b) F has the same distribution function as 

**==> picture [369 x 222] intentionally omitted <==**

243 

[5.7,10}[5.8.2] Solutions 

Generating functions and their applications 

10. By definition, . oO 1 eaxo= fe?oO feerat. Now multiply by fy (y), integrate over y € BR, and change the order of integration with an appeal to Fubini’s theorem. 

11. (a) We adopt the usual convention that integrals of the form f? ety) d Fy) include any atom of the distnbution function # at the upper endpoint y but not at the lower endpoint u. It is a consequence that F, is right-continuous, and it is immediate that F; increases from 0 to 1. Therefore F, is a distribution function. The corresponding moment generating function is x(t) [oeoe 1 (x) MO1 too!oo (x) M(it+t)MD (b) The required moment generating function is Mysy@+1) Mxy@+t)My@+17) Mx+y(t) Mx(t)My(t) ° the product of the moment generating functions of the individual tilted distributions. 

## 5.8 Solutions. Examples of characteristic functions 

1. (i) We have that G(r) = Ee#*) = E(e“#*) = @ yx). (ii) If X, and Xs are independent random variables with common characieristic function @, then Ox; 4520) = bx, Odx, 0) = 90". (iii) Similarly, $x ,—x,@) = ¢x, OG-x, ©) = E/E = le~/?. {iv) Let X have characteristic function @, and let 2 be equal to X with probability 5 and to —X otherwise. The characteristic function of Z is given by z(t) = 4 (Ete*) + Ele !*)) = 5 (60) + OH) = Ree), 

where we have used the argument of part (i) above. (v) If X is Bernoulli with parameter i then its characteristic function is @{f} = ; + felt Suppose ¥ is a random variable with characteristic function w(t) = |@(r}|, Then w(t)? = d@)¢(—0. Written in terms of random variables this asserts that Y, + ¥, has the same distribution as X; — Xz, where the Y; are independent with characteristic function y, and the X; are independent with characteristic function @. Now X; € {0, 1}, so that X) — X_ € {-1,0, 1}, and therefore ¥j € {—4, 5]. Write a = P(Y; = 4). Then 

PY) +h =) se? = MX) -X2=) = 5. POY, + ¥o = —1) = (1 —@)? = P(X) — Xp = —1) = j, implying that a? = (1 — a)? so that @ = 4, contradicting the fact that a? = §. We deduce that no such variable ¥ exists. 

2. Fort > Q, P(X > x) = Pee!*® > e!) < e Eel). 

Now minimize overt > 0. 

244 

Examples 

of characteristic functions 

Solutions ([5.8.3]-[5.8.5] 

3. The moment generating function of Z is 

**==> picture [367 x 270] intentionally omitted <==**

**----- Start of picture text -----**<br>
Mz() r aT<br> = E {m(e*” | yy) = E{MyG¥)} =E { (y)A—tY }<br>=fo I (2p)\A-—tya  emh ytlaSin, _im y—n) y e aol<br>Substitute v = 1/y and integrate by parts to obtain thai<br>o —1 m—n—l<br>1 (Au — fy<br>satisfies<br>lan 1 @-prr! oo m—a-—|]<br>mn = | -——— ———— —— Ty tg = CO, Ag<br>| Mm —1) Qu—HeT |, + So ay ben = Cm ind<br>for some c(m,n, A). We iterate this to obtain<br>Innma =e'd= C Unshn == |Fo a peeGy opeldy nac  eeeae1<br>for some c' depending onm, 2, A. Therefore Mz(t) = c"(A — t)—" for somec” depending on m,n, A.<br>However 4@z(0) = 1, and hence c” = 4", giving that Z is T(A,7). Throughout these calculations<br>we have assumed that f is sufficiently small and positive. Alternatively, we could have set = is and<br>used characteristic functions. See also Problem (4.14.12).<br>**----- End of picture text -----**<br>


4, We have that 

B(el*X”) = f.“00 git Vina?— exp _& aH)"20? dx — 0 | [x — wd = 2;,y~1]720781)7] itp? ————e —_ + I. Joan .—_.——_202(1 — 2021-1 fF exp Pl] |———_——2etie ]| 2. _~ Vi l202i ex 1 ite?207% The integral is evaluated by using Cauchy’s theorem when integrating around a sector in the complex plane. It is highly suggestive to observe that the integrand differs only by a multiplicative constant from a hypothetical normal density function with (complex} mean (1 — 207it)—! and (complex) variance o(l — 277), 1 5. (a) Use the result of Exercise (5.8.4) with 2 = 0 and a* = 1: o,2(t)1 = (1 — 232i2, the characteristic function of the a) distribution. 1 (b) From (a), the sum S has characteristic function @s(r) = (1 — 2if)7 2”, the characteristic function of the x(n) distribution. (c) We have that 

E(el!*1/%2) — Bf E(elfX1/X2 | Xo)} = (py, ¢/X2)) = E(exp{—417/XJ}). 

245 

[5.8.6]-[5.8.6] Solutions 

Generating functions and their applications 

Now 

Elexpy—st/X — —— exp |-—5 2x? 2 terp{-20°/¥2))[Loam] - — | ax. There are various ways of evaluuling this integral, Using the result of Problem (5.12.18), we find that the answer is e—!"l, whence X1/X has the Cauchy distribution. (d) We have that Eel!. *1%2) — wfE(e%1%2: | ¥2)} = E(y, @X2)) = Ele”2°1 2y2*2) ={-oo Vin1 exp{ Pt?10d 4P)}dx = Are! i on observing that the integrand differs from the N(O, (1 + #7)”2) density function only by a multiplicative constant. Now, examination of a standard work of reference, such as Abramowitz and Stegun (1965, Section 9.6.21), reveals that f© —¥l¢rcos(xt)——— dt = Kp{x), where Xg(x)} is the second kind of modified Besse] function. Hence the required density, by the inversion theorem, is f(x) = Ko({|x|}/m. Note that, for small x, Xo(x) ~ — logx, and for large positive x, Kor) ~ e *./nx/2. As a matter of interest, note that we may also invert the more general characteristic function é(t) = (1 —it) "1 +: it)~4, Setting | — it = —z/x in the integral gives 1 rove) e7itx eux y@ ll pextixca edz fo=52n fJoo an(1 — if + ity? tt = 2B2ni /J—x-ixoo TLR(—2)® 1 +2/(2x))F e* (2x) a(B—a)I = a) hep), daa? where W is a confluent hypergeometric function. When o = § this becomes 1 $0)x) = ——_K(x/2)""2 = Fae Ke¥ where K is a Bessel function of the second kind. (e) Using (d}, we find that the required characteristic function is dy, x, MOx4Xx4 @=d+ 17)71, In order to invert this, either use the inversion theorem for the Cauchy distribution to find the required density to be f(x} = dec for —oo < x < ox, or alternatively express (1 + 17)! as partial fractions, (1 + #2)~! = 3{(1 —i#)7! +. +i2)74}, and recall that (1 — it)7? is the characteristic function of an exponential distribution. 6. The joint characteristic function of X = (X1, Xz,..., Xq) satisties ¢y(t) — E(e"™’) = Ee!¥) where t = (f|, fo,...,4n) € R” and ¥ = tX’ = 1) X¥,4+--- 4 t%X,. Now ¥ is normal with mean and variance A it E(Y) = 5 HE(X))=tw’, —-var(¥) = S$ ytecov(Xy, Xx) = tt, j=l k=l where jz is the mean vector of X, and V is the covariance matrix of X. Therefore dy (t} = dy (1) = exp(itye’ — 4£Vt') by (5.8.5). 

246 

inversion and continuity theerems 

Solutions = [5.8.7]-[5.9.2] 

Let Z = X — yp. Itis easy to check that the vector Z has joint characteristic function ¢7(t) = eal1 f , which we recognize by (5.8.6) as being that of the V(8, V) distribution. 7. We have that E(Z) = 0, E(Z?) = 1, and E(e'@) — E{E(e'% | U, V)} = E(e2?")1.2 = e2".1,2 If X and ¥ have the bivariate norma] distribution with comelution », then the random variable Z = (UX + VY) {U2 +20UV + V2 is N(O, 1). 8. By definition, E(e**) = E(cos(#X)) + iE(sin(rX)). By integrating by parts, [0oo cos(tx)Ae** dx = =,24aa 2 i0fora) sin(tx)Ae~** dx = =,2 +PAE and arriar od n2422 0 5d 9, (a) We have that e~! = e—* Loo) + e* fx <0}, whence the required characteristic function is 

**==> picture [152 x 22] intentionally omitted <==**

(b) By a similar argument applied 10 the (1, 2) distribution, we have in this case that so =2d id?1,ety)= 1-3?+2)? 

**==> picture [309 x 46] intentionally omitted <==**

Differentiate to obtain tM’ + M = M2, with solution M(t) = 4/(A +1). Thus the exponential distribution has the stated property. 

11. We have that 

x.y (st) = ETH)a = bey gey(D). Now sX¥ + ¢¥ is VCO, sto? 4 2sto to+ Tr) where «2? — var(X), t= yvar(¥), o = corm(Xx, ¥), and therefore éxyls.t) = exp{—4(s20? +%statp + 1777)}, The fact that @y y» may be expressed in terms of the characteristic function of a single normal variable is sometimes referred to as the CramérWold device. 

§.9 Solutions. Inversion and continuity theorems 1, Clearly, forO < y < 1, P(X, = ny) =n7!|ny| > y asm — oO. 2. (a) The derivative of F, is fate} = 1 — cos(2nax}, forO <x < 1, It is easy to see that f, is non-negative and fo fn(x) dx = 1. Therefore F, is a distribution function with density function fy. (b) Asn — 00, sin(2nzx); | < a 0, 2nm | 2n 

247 

[5.9.3]-[5.9.6] Solutions 

Generating functions and their applications 

and so F(x) > x forOQ < x < 1. On the other hand, cos(2n7x) does not converge unless x € {0, 1}, and therefore f,(x)} does not converge on (0, 1). 3. We may express NV as the sum N = 7) + 7>+---+ 7; of independent variables each having the geometric distribution P(7; =r) = pq’ | forr > 1, where p+ g = 1, Therefore ; k én(t) _ k pei? = G7, (t) = {eo , 

implying that Z = 2p has characteristic function 

**==> picture [367 x 186] intentionally omitted <==**

**==> picture [244 x 44] intentionally omitted <==**

5. Let X be uniformly distributed on [—a, a], ¥ be uniformly distributed on [—d, b], and let X and Y be independent. Then X has characteristic function sin(at)/(az), and Y has characteristic function sin(br)/(bt). We apply the inversion theorem (5.9.1) to the characteristic function of X + Y to find that i oS 1 ® sin(at) sin(6r) aaAb —_ jdr= — —j,— ‘d= 0)=-.—. on | exsr@ on [. abi x+y (0) nab 6. It is elementary that [if]oe exp{ fn(x)} dx -{0oo x"e* dx =VF(ntl)=a!l. In addition, a =n, f/’(a) = —n7! and "J 277, [0oe exp{ fn (a) + x(x1 ~a)* 2 fh,it (a)} dx = nen 0* exp >(x —n)? dx ~n"e and Stirling’s formula follows. 

248 

Two timit thearems 

Solutions [5.9.7]-{5.10,1] 

**==> picture [369 x 357] intentionally omitted <==**

We integrate with respect to ¢ to find that, in agreement with Exercise (4.7.5), 

**==> picture [151 x 22] intentionally omitted <==**

## 5.18 Solutions. Two limit theorems 

1. (a) Let {X, : i > 1} beacollection of independent Bernoulli random variables with parameter ; Then Sp = i X; is binomially distributed as bin(, 3): Hence, by the central] limit theorem, _ H [Sn- — 3Hi * J] _lye a4 = = (j-(SEPF | ——+*— <x + o4)- 0-0) = [ e I” dy, |k-SnlxtaJn where is the V(O0, 1} distribution function. 

249 

[5.10.2]-[5.10.4] Solutions 

Generating functions and their applications 

(b) Let {X; : § = 1} be a collection of independent Poisson random variables, each with parameter 1. Then S, = 37} X; is Poisson with parameter 7, and by the central limit theorem 

**==> picture [370 x 168] intentionally omitted <==**

**----- Start of picture text -----**<br>
e _" 2 nkhe P (ao[Sn — nl  < x) > P(x) — P(—x), as above.<br>kalsx Jn<br>2. A superficially plausible argument asserts that, if all babies look the same, then the number X of<br>correct answers in # tials is a random variable with the bin(n, ») distribution, Then, for large n,<br>SS vI- ~ Tan<br>(Aeavn ») 1-03) ~ 77<br>by the central limit theorem. For the given values of » and X,<br>X— 3nl _ er<br>5/n 5/15<br>**----- End of picture text -----**<br>


Now we might say that the event {X -- 3n > aVn[}][is][sufficiently][unlikely][that][its][occurrence][casts] doubt on the original supposition that babies look the same. A Statistician would level a good many objections at drawing sucha clear cut decision from such murky data, but this is beyond our scope to elaborate. 3. Clearly éy()t) = E{E(e™" | ¥)} = Efexp(X te"— 1))} = |[——~—_]] =[———] . = E{B(e" | 10} = Efexp(Xte" —))} = (Tay) = (ame It follows that EY) ' = 7b) =s, E(¥*) = —Py (0) = s* +28, whence var(¥} = 2s. Therefore the characteristic function of the normalized variable 7 = (¥ — EY)/./var(Y) is z(t) =e BVPby (t//2s). 

Now, 

log{dy (t/2s)} = —s log(2 — eit/v2s) =s§ (eit/v2s —1)+ 38 feit/W2s = 1) + o(1) =ity ds = ir? a 1,2 +01), where the o(1) terms are as s > oo. Hence log{@z{t)} + — 5t? ass —> oo, and the result follows by the continuity theorem (5.9.5). 

Let P|, P2,... be an infinite sequence of independent Poisson variables with parameter 1. Then Sno = P, + Po +--+ + Pp, is Poisson with parameter x. Now Y has the Poisson distribution with patameter X, and so ¥ is distributed as Sy. Also, X has the same distribution as the sum of s independent exponential variables, implying that X¥ —» oo as s —> oc, with probability 1. This suggests by the central limit theorem that Sy (and hence Y also) is approximately normal in the limit as § — oo. We have neglected the facts that s and X are not generally integer valued. 4. Since X, is non-arithmetic, there exist integers m,,n2,...,#,; with greatest common divisor | and such that P(X, = ;} > Ofor] <i < &. There exists N such that, for ail > A, there exist nonnegative integers a), of, ..., a; such that = oj) n,+---+eagny. Ifx is anon-negative integer, write 

250 

Two limit theorems 

Solutions [5.10.5]-[5.10.5] 

N= Bray t---+fyrg, N+x = yyy +---+yeny for non-negative integers 81,..., 84, ¥1 ---. VR: Now 4, = 41, +---+X,, is such that 

k P(Sp = N) > P(X; =m;for B_) < j < By 1 <i <k) = [] PX: =n)* > 0 i=] where Bg = 0, By = 8 + Bo +--+ 8, B = By. Similarly PSG = N +x) > O where G=y,+pyo+--:+.. Therefore PiSg — Se,at+g =*) > P(S¢ =N+a)P(Sg = N) > 0 where Sg.. p+G =_ dop-GitBIG Xi-oy. Also, P(Sp ~ Sp.pig; _= —x) > 0 as required.. 5. Let X1, X2,... be independent integer-valued random variables with mean 0, variance |, span 1, 1.2 and common characteristic function @. We are required to prove that ./nP(U, =x) — @ 2" /./2m as mH — oo where U.c **=** 1s — Apt Katet Xn Jn a= It and x is any namber of the form k/./n for integral k. The case of general j and «7 is easily derived from this. By the result of Exercise (5.9.4), for any such x, ru,(U, =x) = ——>I a e itx yd, = x) ital ep ou, since U/, is arithmetic. Arguing as in the proof of the local limit theorem (6), Qn |/aP(Up = x) — f()| <In + Jn 

where f is the N(0, 1) density function, and 

in = |aine (br )—e 1,22 Ndi, In = | Jee142 | de, —a/n ltl>ma/a Now Jn = 2/2 (1 — ®(2./n}) > Oasn — oo, where ® is the N(O, 1) distribution function. As for fn, pick 6 € (0, 7}. Then bn 12 1,2 In <f~é8 fn|pce//ny® — e 2" | dt +f&/n<|tl<en/n { b(t/Vny"| +e7[2"][}] de. 1,2 The fina] term involving e 3" is dealt with as was Jy. By Exercise (5.7.45a), there exists A € (0, 1} such that |@()| < Aif6 < || <2. This implies that [b.f/n<|t)<n/n |o(t//a)" dt < Ge — 8)"Jn > 0, and it remains only to show that a(t//ny" — e 2" |\dt> 0 asn— |ifnala i2 x, . 

251 

[5.10.6]-[5.10.7] Solutions 

Generating functions and their applications 

The proof of this is considerably simpler if we make the extra (though unnecessary) assumption that m3 = E|X il < 00, and we assume this henceforth. It is a consequence of Taylor’s theorem {see Theorem (5.7.4) that @(t) = 1— 44? — dirty +o(t7) ast > 0. I follows that p(t) =e 2121.41 FO for some finite 6(¢). Now |e* — 1| < |xle!, and therefore |p (t//ny" — 7 21,2 =e 2"1,2 lexp(ren2a! Gn 2))1 —1| 3otnW 3 Satin 2 =< ——.—[eta 2)| |-Attm” 2)| 14 fn _ exp |————_fn - =F2 |. 

Let Ks = sup{|@(w)| : |4| < 6}, noting that Ks < oo, and pick 4 sufficientiy smail that0 <6 <7 and 6Ks < 4. For |t| < 8,/n, 1,2 3 3 |o(e/J/n)" —e 2" |< Kyet exp(1?5Ks — 31°) < Kyaf _1,2ae and therefore |o(t/vn)" |8bya —e7 2"12 | dt < =K, |piven ItPe[4°] 12[ dt] 0 asn— oo /n Vn Jo8Ja as required. 6. The second moment of the X; is et xe 1 pak [aceQ 2xGogx)}* —oo [onu 

(substitute x = e”), a finite integral. Therefore the X’s have finite mean and variance. The density function is symmetric about 0, and so the mean is 0. By the convolution formula, ifO0 <x < et, pw=f-eeo! fore-yay> x [rose -yay> seofo“a foray, since f(x — y)}, viewed as a function of y, is increasing on [0, x]. Hence 

hae 2logj=Ff)|x| — 4/x|{log] |x|) forO<x <e7!, Continuing this procedure, we obtain 

**==> picture [156 x 17] intentionally omitted <==**

for some positive constant &». Therefore f,(x) > oo asx — 0, and in particular the density function of (X, +++ + Xn)/./n does not converge to the appropriate normal density at the origin. 7. We have fors > O that @(Uis) = ~zV2n1 |JO oO exPl—(2x)7! —xs **}** x73/2dx ——¥2n [etJo ty? —sy*)2dy _ by substituting x = y~* = exp(—V25), 

252 

Large deviations 

Solutions [5.10.8]-[5.11.3] 

by the result of Problem (5.12.18c), or by consulting a table of integrals. The required conclusion follows by analytic continuation in the upper half-plane. See Moran 1968, p. 271. 8. (a) The sum S, = S0"_, X, has characteristic function E(e!?S») = p(t)" = ¢(tn”), whence Un = Sn/n has characteristic function @(tn) = E(e"*1). Therefore, PS, <c) =P(nX) <c) =P (xX, < n=) +0 asn > oo. (b) Efe'?™) = (1) = E(e**1). 9. (a) Yes, because X, is the sum of independent identically distributed random variables with non-zero variance. (b) It cannot in general obey what we have called the central limmt theorem, because var(X,) = (n2 — n) var(O) + nE(O)(1 — E(@)) and » var(X,) = nE(@)(1 — E(@)) are different whenever var(@) # 0. Indeed the right ‘normalization’ involves dividing by » rather than /n. It may be shown when var(@) + 0 that the distribution of X,,/n converges to that of the random variable ©. 

## §.11 Solutions. Large deviations 

1. Wemay write 5, = i X; where the X; have moment generating function M(t) = z(e +e-t), Applying the large deviation theorem (5.11.4), we obtain that, forO < @ < 1, P(S, > an)'/* > inf;.9{g(t)} where g(t) = e~*! M(r). Now g has a minimum when e’ = ./(1 + @)/(1 — a), where it takes the value 1/\/(1 + a)!+4(1 — a)!—@ as required. Ifa > 1, then P(S, > an) = 0 forall n. 2. (i) Let ¥, have the binomial distribution with parameters n and 7 Then 2¥, — # has the same distribution as the random variable S,, in Exercise (5.11.1). Therefore, if0 < a < 1, 1 P(Yn — bn > dan)!" =P(S_ > an)/h .. soe? . Jd +a)'*4(1— a)i~a and similarly for P(Y¥n — in <- pan), by symmetry. Hence Tyl® = {2"P(|¥q — dn| > 4an)}!/* ———* __. Vd +a)!t4(1 — ayl-a (ii) This time let S, = X|+---+Xn, the sum of independent Poisson variabies with parameter 1. Then Ty = e"F(Sy > n(1 + a)). The moment generating function of X; — 1 is M(t) = exp(e’ — 1-1), and the large deviation theorem gives that Ti" — einf,.ofe(t)} where g(t) = e 7M(t). Now e'(t) = (te — a — 1) expte! — at — t — 1) whence g has a minimum at ¢ = log(a + 1). Therefore Ty!” — eg(log(1 +a) = fe/(a + 1)}44". 3. Suppose that M(t) = E(e*) is finite on the interval [—3, 5]. Now, fora > 0, 4 (8) > ee P(X > a), so that P(X > a) < M(S)e7*4. Similarly, P(X < —a) < M(—d)e~84. Suppose conversely that such A, js exist. Then M(t) < E(el’*ly =[0,00) el'lX aF(x) where F is the distribution function of |X|. Integrate by parts to obtain M(t) <1+4[-el*[1 — Fonl]g? +fG Inlet) — F(x) dx 

253 

(5.11.4]-[5.12.2] 

Solutions 

Generating functions and their applications 

(the term ‘1’ takes care of possible atoms at 0). However 1 — F(x) < ye, so that M(t} < co if |t| is sufficiently smail. 4. The characteristic function of S,/n is {e—'*/*!}* = e—""l, and hence S;,/n is Cauchy. Hence P(S,, > an) -|aoe **w** O+x*)do ] (=2 —tan™! a) . 

## 5.12 Solutions to problems 

1. The probability generating function of the sum is =1 6 F 10 1 10 l-s 6) '° 1 10 6 : -[-— —— =[1-10, +s[CL] 3fL[+105] +105 +---).+--+) ted} (5) (| (5) 4 is?[te] The coefticient of s*’ is 61\2°f f1o\2y\s)7f14 10)aga(20\, (2617} {0 2. (a)The initial sequences T, HT, HHT, HHH induce a partition of the sample space. By conditioning on this initial sequence, we obtain f{k) = gf(k — 134+ peftk — 234 p*af tk — 3) fork > 3, where p+q= 1. Also f(l) = fQ) = 0, fG) = p?. In principle, this difference equation tmay be solved in the usual way (see Appendix J). An alternative is to use generating functions. Set G(s) = S7P2) s* £(&), multiply throughout the difference equation by s* and sum, to find that Gis} = ps/f{l — gs — pqs” _ pqs}. To find the coefficient of s*, factorize the denominator, expand in partial fractions, and use the binomiai series. Another equation for f(x) is obtained by observing that X = & if and only if ¥ > & — 4 and the last four tosses were THHH. Hence f(R) =a (1 - yo),k-4 k > 3. i=l Applying the first argument to the mean, we find that z = E(X) satisfies 4 = g(1+ 4)+ pa(2+ #) + p°gG + #) + 3p? and hence wp = (1 + p+ p*)/p?. As for HTH, consider the event that HTH does not occur in # tosses, and in addition the next three tosses give HTH. The number ¥ until the first occurrence of HTH satisfies IY > n)p*g =P(¥ =n4+ Ipaq th¥ ant+d, n22. Sum overa to obtain E(¥) = (pq + 1)/(p7q). (b) Gy(s) = (¢ + ps)", in the obvious notation. (i) P(2 divides V4) = 5{Gy() + Gy(—1)}, since only the coefficients of the even powers of s contribute to this probability. (ii) Let « be a complex cube root of unity. Then the coefficient of P(X = &) in 7{Gn (1) + Gatwyt+ Gy (w*)} is qilte@l {1 3 ter}=1,fy _ ifk: _=3r, Li+wt+o"}=0, ifk=3r +1, f{lt+e*+o4}=0, ifk=3r +2, 

254 

Problems 

Sotutions [5.12.3]-[5.12.6] 

for integers r. Hence Gnd) + Gy(@) + Gy (w*)} = ay1 P(N = 3r), the probability that V is amultiple of 3. Generalize this conclusion. 

**==> picture [369 x 159] intentionally omitted <==**

## Therefore 

4, The required generating function is 

(y= k=rSosox (Ferk-1 p) _ (2)ps \" where p-+q = 1. The mean is G’(1) = r/p and the variance is G"(1) + G’?(1) —{G' (DP =rq/p?. §. It is standard (5.3.3) that pp(2n) = (2°) (pq)". Using Stirling’s formula, pon) ~ =)Qnynt=ie1 Ir—(pg)" = (pg) fa" tT 2 en /Iq}2 ve The generating function Fp(s) for the first return time is given hy Fo(s) = 1 — Py(s)~! where Pots) = 32, 52" po(2n). Therefore the probability of ultimate return is Fo(1) = 1 — A~! where, by Abel's theorem, ; = =o ifp=q=z, 7 poem] <oo= ifpxq.| Hence Fy(1) = 1 if and only if p = 5. 6& @aRa= x2 + ¥2 satisfies 

**==> picture [266 x 45] intentionally omitted <==**

Hence Ry = nh + Ro =a. {b) The quick way is to argue as in the solution to Exercise (5.3.4), Let Un = Xn+¥n, Ve = Xa — Fn. Then U and ¥ are simple symmetric random walks, and furthermore they are independent. Therefore 

**==> picture [306 x 26] intentionally omitted <==**

235 

[5.12.7}-[5.12.8] Sotiutions 

Generating functions and their applications 

by (5.3.3). Using Stirling’s formula, pp(2n) ~ (nz)—/, and therefore 3°, Po(2n) = oc, implying that the chance of eventual return is 1. A longer method is as follows. The walk is at the origin at time 0 if and only if it has taken equal numbers of leftward and rightward steps, and also equal numbers of upward and downward steps. Therefore 3 poten) 1\" 2 (2n)! 1\* f2n = | 74 m=O» imb2lin(me DA{(n—— meam) 1} 4?2 n . 7. Let ej; be the probability the walk ever reaches j having started from i. Clearly egg = €¢.a—l€a—1,a—2'*'@10, Since a passage to O from a@ requires a passage to a — 1, then a passage to a — 2, and so on. By homogeneity, egg = (€19)*. By conditioning on the value of the first step, we find that eq = pean + Geoo = Pe} py + q. The cubic equation x = px? + q has roots x = 1, c, d, where oe Po ve +4pq et pe +4pa 2p 2p , Now |c| > 1, and |d| > 1 if and only if p? + 4pq > 9p? which is to say that p < 4. It follows that e19 = 1if p < ¥, so thategg = lif p < 3. When p > 7 we have that ¢ < 1, and it is actually the case that ejg = d, and hence re ég0 -[=][|] (=e[—---———] 2pers) ifcplp > 3. In order to prove this, it suffices to prove that egg < 1 for ali large a; this is a minor but necessary chore. Write 7, = 5, — Sg = an X;, where X; is the value of the th step. Then 

€éao0 = PCT, «= —aforsomer >= 1) = P(r — 7, > ayet+a forsomen > 1) oo < So Pu —T > nu +a) nizz] where # = E(X)) = 2p —q > 0. As in the theory of large deviations, fors > 0, 

where X is atypical step. Now Ete-*)) = 1 + off) ast | 0, and therefore we may pickf > 0 such that @(t) = e#E(e’@#-%)) < 1, It follows that egg < 70, e!46(r)" which is less than 1 for ali large a, as required. 

8. We have that 

e(s*eF | X+¥ =ny= So shir k=0 * ( ark = (ps +qty", wher p+@=1. Hence Gyy(s,¢) = G{ps + gr) where G is the probability generating function of X + ¥. Now X and ¥ are independent, so that G(ps + qt) = Gx @Gr®) = Gy v6, Gy y(1.2) = G(ps + gG{p + gt). 

236 

Problems 

Solutions [5.12.9]-[5.12.11] 

Write f@#) = GO +4),x=s-—1,y =: —1,to obtain f(px + gy) = f (px)f (gy), a functional equation valid at least when —2 < x, y < 0. Now f is continuous within its disc of convergence, and also f(0) = 1; the asual argument (see Probiem (4.14.5)) implies that f(x) = e** for some A, and therefore G(s) = f(s — 1) = e*6—!)_ Therefore X + ¥ has the Poisson distribution with parameter 4. Furthermore, Gx(s} = G(ps + q) = e*?~), whence X has the Poisson distribution with parameter Ap. Similarly ¥ has the Poisson distribution with parameter Aq. 9 In the usual notation, Grsi(s) = Gr(Gts)} It follows that Gry) — Grdye' dy)? + G!,(1)G"(1) so that, after some work, var(Zp41) = «* vat(Zn) + "0%. Iterate to obtain var(Zn41) = o7(u™ 4 Pt pe py) = res——e24 1- at] a>0, for the case yz 1. If yz = 1, then var(Z,41) = o*(n +1). 10. {a) Since the coin is unbiased, we may assume that each player, having won a round, continues to back the same face (heads or tails) until losing. The duration 2 of the game equals & if and only if & is the first time ut which there has heen either a run of r — 1 heads or a run of r — 1 tails; the probability of this may be evaluated in a routine way. Alternatively, argue us follows. We record 5 (for ‘same’) each time a coin shows the same face as its predecessor, and we record C (for ‘change’) otherwise; start with a C. It is easy to see that each symbol in the resulting sequence is independent of earlier symbols and is equally likely to be S or C. Now 2 = 4 if and only if the first run of r — 2 S’sis completed at time &. It is immediate from the resuit of Problem (5.12.3) that 

**==> picture [99 x 28] intentionally omitted <==**

(b) The probability chat Az wins is 

. 

**==> picture [137 x 27] intentionally omitted <==**

Let @ be a complex (r — 1}th root of unity, and set 

Wels) = ns) —-~ {Gpls) + = G6 p(w? = - 1 pi) + eal ples) + Die plas) bot Ey1 Ga @r—2oh. Tt may be seen {as for Prohiem (5.12.2}) that the coefficient of stin Wii(s} is P(D = 7) if i is of the form a(r — 1) + (k — 1) for some n, and is 0 otherwise. Therefore P(A, wins) = We(1). {c) The pool contains £.D when it is won. The required mean is therefore 

E(DL f Wid IPCAg wins) WC) (d) Using the result of Exercise (5.1.2), the generating function of the sequence P(D > &), & = 0, is T(s) =(. — Gp(s))/(1 —s). The required probuability is the coefficient of s” in T (s). 11. Let 7, be the total number of people in the first 1 generations. By considering the size 7) of the first generation, we see that 

Z| Tr =14+ 9) T-1@) i=] 

257 

[5.12.12]-[5.12.14] Solutions 

Generating functions and their applications 

where 7,1 (1), T,—) (2), -.. are independent random variables, each being distributed as 7,_,. Using the compounding formula (5.1.25), 4, (s) = sGCA,_1(s)). 12. We have that MZ,(Zn >> NNl| ZenZm === 0) -PiZ;oH.en> N, Zmie= 0} _ 3 P(Zm =0| Ze = N +7 )PZn = N +7) on P(Zm = 0) Z 3 P(Zm—n = O)N*+P(Z, = N +1) rar P(2Z,, = 0) **<** < E(Zm30 = oy¥+l=D LPseS PZ,_ = N +1)<< P(fqP(Zm; == 0)"0)"ry == GyGm(0)(OP.ry 13. (a) We have that G(s) = Gy(Gis)) = GO). Also, Gy(s)'/" = eGO-D/*, the sume probability generating function as Gy but wilh A replaced by A/n. (b) We can suppose that H(0) < 1, since if #(0) = 1 then H(s) = | forall s, and we may take A = 0 and G(s) = 1. We may suppose also that H(0) > 0. To see this, suppose instead that #(0} = 0 so that H(s} = s7 Yj=0 si hjir for some sequence (4,) and some r = | such that ty > 0. Finda positive integer # such that r/n is non-integral; then A (s) 1/7 is not a power series, which contradicts the assumption that # is infinitely divisible. Thuswe take 0 < A(O) < l,andse0 < 1— H{s) < | forO<s < 1. Therefore log H(s) = log(1 — {1 — H{s)}} =A(-1 + Als)) 

where A = — log H(0) and A(s) is a power series with A(O) = 0, A(1}) = 1. Writing A(s) = S721 ajs/, we have that di h {tne =~ jla ton} dsi 7 s=0 asa —> oc. Now H(s}!/" is a probability generating function, so that each such expression is nonnegative. Therefore a; > 0 for all j, implying that A(s) is a probability generating function, as required. 14. [tis clear from the definition of infinite divisibility that a distribution has this property if and only if, for each #, there exists a characteristic function yy, such that @(t} = ¥p_(t)" for ail ¢. (a) The characteristic functions in question are 

N(t, 0°): op) = eltstayed 2p?27"4 Poisson (A); A(t) = ere!1) PaAw: : y=[——}kh i . ¢@ (=a) In these respective cases, the ‘nth root’ ¥, of di is the characteristic function of the N(tt/n, a? in), Poisson (A /m), and (A, 2/1) distributions. 

238 

Problems 

Solutions [5,12,15]-[5.12,16] 

(b) Suppose that @ is the characteristic function of an infinitely divisible distribution, and let y_ bea characteristic function such that 6(f) = Wn (t)". Now |@(¢}| < 1 for all ¢, so that [Wen yH,=_ i lja > 1 if |@te)| #0, (7)| = |o(F)| {5 if |6(t)) = 0. For any value of ¢ such that @(¢) 3 0, it is the case that wa(t) > 1 asm — oc. To see this, suppose instead that there exists @ satisfying 0 < @ < 2 such that y(t) > ef? along some subsequence. Then ¢»(t)" does not converge along this subsequence, a contradiction. It follows that 09)* we)y== limlim, weey=={ 19 ifLee) p@) £0, Now @ is a characteristic function, so that #{2) 4 0 on some neighbourhood of the origin. Hence y(t) = 1 on some neighbourhocd of the origin, so that y is continuous at the origin. Applying the continuity theorem (5.9.5), we deduce that y is itself a characteristic function. In particular, ¥ is continuous, and hence w(t) = 1 for all t, by (43. We dedace that (7) 4 0 for all ¢, 15. We have that 

**==> picture [326 x 59] intentionally omitted <==**

**==> picture [369 x 289] intentionally omitted <==**

239 

[5.12.17}]-[5.12.19] Solutions 

Generating functions and their applications 

Now 

**==> picture [350 x 101] intentionally omitted <==**

17. As in the previous solution, 

**==> picture [316 x 155] intentionally omitted <==**

18. (a) Substitute » = y/a to obtain 

(b) Differentiating through the integral sign, 

**==> picture [301 x 204] intentionally omitted <==**

**==> picture [268 x 64] intentionally omitted <==**

Problems 

Solutions [5.12.20}]-[5.12.22] 

in the notation of Problem (5.12.18). Hence U has the Cauchy distribution. (b) Similarly 

> Ee) -|—00oO et —2 neJ 2nJ] _1,22 dx ays y{2 ord-l (=V2] vi) =e _ fit3 for ¢ > 0. Using the result of Problem (5.12.18¢), V has density function f(x) = ——eVAN xy > 0. V20x3 (c) We have that W~? = X-2 4+ Y—* 4 Z~2. Therefore, using (b), E(et¥~*) = 93V2t — 9VIB _ pe 9V5 fort > 0. It follows that W~* has the same distribution as 9V = 9X~7, and so W? has the same distribution as 5X 2. Therefore, using the fact that both X and W are symmetric random variables, W has the same distribution as 5X, that is V(0, 5). 20. It follows from the inversion theorem that FaF(x +h)—F 1. Nie +h)h — F@) = —2x N00lim /JN aeit -eXb(r) dt. Since |@| is integrable, we may use the dominuted convergence theorem to take the limit as A | 0 within the integral: f(x) = —2m”1 Nooolim /JNLeeg(r) dt. The condition that ¢ be absolutely integrable is stronger than necessary; note that the characteristic function of the exponential distribution fails this condition, in reflection of the fact that its density function has a discontinuity at the origin. 

21. Let G, denote the probability generating function of Z,. The (conditional) characteristic function of Z,,/ 12” is 

**==> picture [175 x 17] intentionally omitted <==**

It is a standard exercise (or see Example (5.4.3)) that 

**==> picture [197 x 78] intentionally omitted <==**

whence by an elementary calculation 

the characteristic function of the exponential distribution with parameter 1 — y—!. 22. The imaginary part of ¢y (rt) satisfies 

**==> picture [283 x 18] intentionally omitted <==**

261 

[5.12.23]-{5.12.24] Solutions 

Generating functions and their applications 

for all ¢, if and only if X and —X have the same characteristic function, or equivalently the same distribution. 23. (a) U = X + ¥ and V = X —F are independent, so that é4y = dy, which is to say that é2x = ¢x+¥bx_y, OF (21) = [60)* Ho)o(—)} = be)? b(n). 

Write y(t) = o(0)/¢(—r). Then 

**==> picture [299 x 108] intentionally omitted <==**

## Therefore 

**==> picture [369 x 263] intentionally omitted <==**

diy —4°? /?) =-l. Hence log @(s) = a + bs — 5s? for constants a, b, whence @(s) = end.1 24. (a) Using characteristic functions, @7(¢) = ¢x(t/n)" = eW!4, (b) E|X;| = co. 

262 

Problems 

Solutions [5.12.25]-[5.12.27] 

25, (a) See the solution to Problem (5.12.24). {b) This is much longer. Having established the hint, the rest follows thus: 

**==> picture [342 x 176] intentionally omitted <==**

26. (a)X] + Xp +--++ Xn. (b) X; — X}, where X; and X{ are independent and identically distributed. (c) Xy, where N is a random variable with P(N = j) = p; for 1 < j < a, independent of X\,%2,....Xn. (d) ye Z; where Z,, 22, ... are independent and distributed as X,, and M is independent of the Z; with PUM = m) = (5)"+! for m = 0. (e} ¥X1, where ¥ is independent of X, with the exponential distribution parameter 1. 27. (a) We require 

oo 2. iftx oO 

First method. Consider the contour integral 

**==> picture [93 x 25] intentionally omitted <==**

**==> picture [369 x 131] intentionally omitted <==**

Multiply by e!* and integrate term by term. 

263 

[5.12.28]-[5.12.30} Solutions 

Generating functions and their applications 

(b) Define A(z) = 1 — |t| for || < 1, and d(t) = 0 otherwise. Then 

**==> picture [368 x 277] intentionally omitted <==**

28. (a) See Problem (5.12.27b). (b) Suppose ¢ is the characteristic function of X. Since ¢’ (0) = ¢”(0) = o’”(0) = 0, we have that E(X) = var(X) = 0, so that PLX = 0) = 1, and hence ¢(t) = 1, a contradiction. Hence ¢ is not a characteristic function. {c) As for (b). {d) We have that cost = 5(el + e7#), whence ¢ is the characteristic function of a random variable taking values +1 each with probability 5. (e) By the same working as in the solution to Problem (5.12.27b), @ is the characteristic function of the density function fQx)= 1— |x| if |x| <1, { 0 otherwise.. 29, We have that [1 — o(r)| s Ell — e!*) = BY (1 — eX) — e-#X) = Ey/2{1— cos(tX)} < Elrx| 

since 2(1 —cosx) < x® for all x. 30. This is a consequence of Taylor’s theorem for functions of two variables: 96. —, sen = m=MDd) = dma0, 0) + Run(s.1) nN 

264 

Problems 

Solutions [5.12.31]-[5.12,33] 

**==> picture [367 x 182] intentionally omitted <==**

(b) Using Fubini’s theorem, 

**==> picture [243 x 76] intentionally omitted <==**

**==> picture [369 x 105] intentionally omitted <==**

33, (a) The characteristic function of ¥, is 

**==> picture [334 x 146] intentionally omitted <==**

as A —> oc. Now use the continuity theorem. (b) In this case, 

So that, as A > oc, 

[5.12.34]-[5.12.36] Solutions 

Generating functions and their applications 

{c) Let Z, be Poisson with parameter n. By part (a), 

> FL, (——ZpJa—nHA <0]) ~ =PM =521 where P is the V(0, 1) distribution function. The left hand side equals P(Z, <1) = Ss re0 ent ki. 34. If you are in possession of r — 1 different types, the waiting time for the acquisition of the next new type is geometric with probability generating function 

**==> picture [351 x 191] intentionally omitted <==**

The denominator satisfies 

a$ # — oo, by expanding the exponential function, and hence 

where we have used Euler’s product for the gamma function: 

**==> picture [132 x 24] intentionally omitted <==**

the convergence being uniform on any region cf the complex plane containing no singularity of T. The claim now follows by the result of Problem (5.12.27c). 

35. Let X, be uniform on [—2, #], with characteristic function 

**==> picture [183 x 31] intentionally omitted <==**

It follows that, as n —> 90, dy (t) — o,;, the Kronecker delta. The limit function is discontinuous at ¢ = 0 and is therefore not itself a characteristic function. 36, Let G;(s)} be the probability generating function of the number shown by the /th die, and suppose that 

**==> picture [152 x 29] intentionally omitted <==**

**==> picture [368 x 71] intentionally omitted <==**

Problems 

Solutions [5.12.37]-{5.12.38] 

where «),®),..., «5, @5 are the ten complex eleventh roots of unity. The «, come in conjugate pairs, and therefore no five of the ten terms in TP {@, ~ §)(@, — 3) have a product which is a real polynonual. This is a contradiction. 37. (a) Let H and T be the numbers of heads and tails. The joint probability generating function of ff and 7 is . Gurts,t) = Bs") = EF _ eN~4) = ELE ((s/)4 2% |W) ; a } SE i C + *) \ 

where p = | — gq is the probability of heads on each throw. Hence Gu,r(s,t) = Gn[(qt][+][ps)][=][exp{a(gi][+][ps][—][1)}.] It follows that Gus) =Gar@=ePO Grit) = Gyr, = OY, so that Gy r{s.t) = Gy (s)Gr(r), whence # and FT are independent. (b} Suppose conversely that 4 and T are independent, and write G for the probability generating function of 4. From the above calculation, Gy 7(s,t) = G(gt + ps), whence Gy (s) = G(g + ps} and Gr(t) = G(gr + p), so that G(gt + ps) = G(g + ps)G(qgt + p) for all appropriate 5,7. Wnite f() = G(l — x) to obtain fix + y) = f(x) f(y), valid at least for all 0 < x, y < min{p, gq). The only continuous solutions to this functional equation which satisfy #(0) = 1 are of the form f(x) =e for some jz, whence it is immediate that G(x) = el) where A = — ys. 38. The number of such paths 7 containing exactly » nodes is 2°—!, and each such z satisfies P( A(z) > k) = PCSy > &) where S, = ¥, + ¥o +--+ + ¥, is the sum of # independent Bernoulli variables having parameter p (= 1 — q). Therefore E{X,(k)} = 2t-l p(s, > &). We set k = np, and need to estimate F(5,, => 28). It is a consequence of the large deviation theorem (5.11.4) that, if pep<1, P(S_ > np)!” —» t=inf {eaten} where M(t) = Efe?) = (g + pet). With the aid of a little calculus, we find that P(S,(Sn == nf) lin_, ¢(P Bryols1-8 yv'-8 , pep.<f< 1. Hence E{Xe(6n)} > 1 0oo iify(f)ify(g)me <1,> <11, where P 1-8 P 1~p\ yey=2(2)'B (222)1-8 is a decreasing function of f. Ifp < s there is a unique f, € [p, 1} such that y(8.}) = 1; if p > 3 then y(8) > 1 for all 8 € [p, 1) so that we may take 8, = 1. Turning to the final part, 

P(Xn(Bn) > 1) < E{Xn(Bn)} > 0 if8 > Be. As for the other case, we shall make use of the inequality 

* (*) 

**==> picture [75 x 24] intentionally omitted <==**

267 

[5.12.38]-[5.12.38] 

Solutions 

Generating functions and their applications 

for any WV taking values in the non-negative integers. This is easily proved: certainly var(N | N £0) =E(N*|N £0)—E(N | N £0)? > 0, whence E(N*) . EWN)? PIN #0) ~— P(N £0)2° We have that E[X,(f7)*} = dome E(/zf,) where the sum is over all such paths 7, ¢, and f, is the indicator function of the event (#(7) > Sn}. Hence E{Xn(Bn)°} = $7 EU) + $2 EU lp) = E{Xn(fn)} + 2") SEG dy) * rep ag. where # is the path which always takes the left fork (there are 2”) choices for x, and by symmetry each provides the same contribution to the sum). We divide up the last sum according to the number of nedes in common to p and £, obtaining a 27 -m—l viz Ing) where M is a path having exactly m nodes in common with £. Now Etiz fag) = Etlog | fp, = IEC) © PCTn-m = Ba — myEUz) 

where 7,—, has the bin(x — mm, p) distribution (the ‘most value’ to fj, of the event {7/7 = 1} is obtained when all m nodes in £7 Mf are black). However 

Eig) = Pl, > fin) > p"P(Tr—m = fin —m) so that E(l, fag) < p~™ E(7, EC gz). It follows that NW = X,(fn) satisfies n-l 1 n-1 1 mm ae Ae 7 n—] n—-m—l * og 7 _—f ly 2 —_ E(N*) s E(N) +2") $* 2 pm BCL YEC) = E(N) + ZEN) > (=) mal m=l whence, by (+), P(N 40) = ——_—___..1 E(N)-! 4b pts) apy If 6 < fe then E(N) ->+ 06 asa — oc. It is immediately evident that P(N 4 0) > lif p< 3. Suppose finally that p > 4 and 6 < f#.. By the above inequality, (#4) P(Xpn(Ba) > 0) > clp) for all a where c(f) is some positive constant. Find « > O such that 6+e < £,. Fix a positive integer m, and let Px be a collection of 2” disjoint paths each of length a» — m starting from depth m in the tree. Now P(Xn(8n) = 0) < P(B(v) < Bn for ally ¢ Py) = P(B(Y) < fn)? where v € P». However P(B(v) < px) < P(B(Y) < (B+ —m)) if fn < (8 + €)(n — m), which is to say that en > (8 + e)m/e. Hence, for all large #, P(Xn(Ba) =0) < {1-e(ptey™ 

268 

Problems 

Solutions [5.12.39]-{5.12.42] 

by (#«); we let — co and m > oc in that order, to obtain P(X, (82) = 0) > Oasn — ov. 39. (a) The characteristic function of X, satisfies 

E(e't%") A OR ay? AG " = ( —-+aA *oon 2) = ( + —Je*Rn — n) — exp (ale? — 1)), the characteristic function of the Poisson distribution. (b} Similarly, E(et?¥a/y _ _pelin — e - 1-d- pyett/m it as n — o«, the limit being the characteristic function of the exponential distribution. 40. If you cannot follow the hints, take a lock at one or more of the following: Moran 1968 (p. 389), Breiman 1968 (p. 186), Loéve 1977 (p. 287}, Laha and Rohatgi 1979 (p. 288). 41. With ¥; = kX,, we have that E(%,) = 0, var(¥,) = &?, E|¥?| = 3. Note that S, = ¥, + ¥p +---+ ¥, is such that 1 ” 3 nt (vary PF 24 EIMEl ~ ep > as # —> oo, where c is a positive constant. Applying the central limit theorem ((5.10.5) or Problem (5.12.40)), we find that Sn b ==4/¥ar $y > N(0,1),OD asa> oo, where var Sy = Sof) k2 ~ 413 asn > ov. 42, We may suppose that 4 = Quand o = 1; if chis is not so, then replace X; by ¥; = (X; — w/o. Let t = (f0,11,2, ---, fn) € RT), and set¢ = n7! 37"_| 1;. The joint characteristic function of the n+] variablesX, Z|, Z2,..., Zn is _ o(H = B{ exp{ ink + doinn z;)} — eT]i exp ( 2fo +h | x;}} j=l fel —_ Il exP 2la1 {0 +1;7 —f ; j=l by independence. Hence e(ph = exp(-51 >x Efo + (ty -9|= G ) — exp{ - 2te —31 Ly: —i)—7 \ j=l fel where we have used the fact that 3°7_) (tj — 7) = 0. Therefore o(t) = E(e*)g2 («xo SoaLu1 - oxi} = E(el40*)E2 Cae SoZ;Z1 }) ; whence X is independent of the collection Z|, Z2,..., Zn. It follows that ¥ is independent of st=a—17! Lyet Z?. Compare with Exercise (4.10.5). 

269 

[5.12.43]-|5,12.47] 

Solutions 

Generating functions and their applications 

43. (i) Clearly, P(Y < y) = P(X < log y) = Ptlog y) for y > 0, where ® is the V(0, 1) distribution function. The density function of ¥ follows by differentiating. (ii) We have that fo(x) > Oif |a] < 1, and [boas a sin(27 log5 x) xVv20——e1 1428" 2 gy = i—ooboard V2——asin(2zy)e1 4 1,22% dy=0; since sine is an odd function. Therefore feo fa(x) dx = |, sothat each such f;, is a density function. For any positive integer k, the kth moment of fg is feo xk F(x) dx + Ig(&) where igi)° = 7-0|in ——aV 2a| sin(2my)e"¥2*7 ky—Ly2 dy» =0 since the integrand is an odd function of y — &. It follows that each fg has the same moments as f. 44. Here is one way of proving this. Let X,, X2,... be the steps of the walk, and let S,, be the position of the walk after the ath step. Suppose 4 = E(X})) satisfies 4 < 0, and let e,, = P(S, = 0 for some n > 1 | Sg = —m) where m > 0. Thene, < ee] P(T, > mt) where T, = X| +X2+ --> +X, = S, — So. Now, for¢ > 0, P(T, > m) = PT, — ny > m —np) < et" Rel Tr—nw)) — etm {el M(t) }" where M(t) = E(e'(%1~#)), Now M(t) = 14+ O(22) ast — 0, and therefore there exists¢ (> 0) such that #(t) = ef M(t) < 1 (remember that » < 0). With this choice of 7, em, < pean e ™O(r)? +0 as m — oo, whence there exists K such that en < 4 form > K. Finally, there exist 6, ¢ > O such that P(X; < —é) > €, implying that P(Sy < —K | Sg =0) > é™ where N = [K /6], and therefore P(SyD # O for alla > 1 | So=0)_ > (1 -exde™ N = ge";LN. therefore the walk is transient. This proof may be shortened by using the Borel~Cantelli lemma. 45. Obviously, ae a { aX,;+kh **if** X,X, ><a,a, where / has the same distribution as L. Therefore, a E(s*) = s@P(X, > a) + > s'E(s*)P(X) = 1). r=] 46. We have that Ww" {( Wr-1Wyer +1+1+ Wr withwith; probabilityprobability. g,p, where Wr is independent of W,,_; and has the same distribution as W,,. Hence G,(s) = psG,_1(s)+ gsGn—1(8S)Gy{s). Now Go(s) = 1, and the recurrence relation may be solved by induction. (Alternatively use Problem (5.12.45) with appropriate X;.) 47. Let W, be the number of flips until you first see r consecutive heads, so that P(L, <r) = P(W, > n). Hence, fore) oo W 1+ n 1—- Ks ry Sos P(Ly; <r) = $2 srw > n) = Y-s” n=l n=0 

270 

Problems 

Solutions [5.12.48]-[5.12.52] 

**==> picture [368 x 278] intentionally omitted <==**

**==> picture [146 x 23] intentionally omitted <==**

whence the sum is exponentially distributed with parameter Ap. 51. Consider the function G(x) = {E(X2)}71 foc y? dF (y). This function is right-continuous and increases from 0 to 1, and is therefore a distribution function. Its characteristic function is izOO 2geifx 2 F(x) = ——_-1 “gn.d2 E(X?) = 5? are 

**==> picture [368 x 62] intentionally omitted <==**

the ‘triangular’ density function on (—2, 2). This is the density function of the sum of two independent random variables uniform on (—1, 1). 

271 

## Markov chainsa 

## 6.1 Solutions. Markov processes 

1, The sequence X1, X2,... of independent random variables sutisfies 

PXny1 =F) Xp =i.Xn = in) =PXng =D: 

whence the sequence is a Markov chain. The chain is homogeneous ifthe X; are identically distributed. 2. (a) With ¥, the outcome of the mth throw, X41) = max{X,, ¥n4i}, so that 

0 ifj<i py =i gi iff=i ho iff >i, for 1 <7, 7 <6. Similarly, 0 if j <i Pi(n=on) iy? ifjp =i. If7 > é, then pjj(m) = P(Z, = 7), where Z_, = max{¥,, Y2,..., ¥,}, and an elementary calculation yields Pip) = (2)oH -(=}Foye » Ex is. (b) N41 — Nn is independent of N,, N2,..., Na, so that NV is Markovian with . iff=it+l, Pig= 4 2 iff =i, 0 otherwise, 

(c} The evolution of C is given by 

**==> picture [256 x 102] intentionally omitted <==**

Markov processes 

Solutions [6,1.3]-[6.1.4] 

(d) This time, Fmri ={yo!Ly, ifif B,B, >= 0,0, where Y; is a geometrically distributed random variable with parameter 2, independent of the sequence Bo, Bo,-++ , By. Hence B is Markovian with I ifyj=i—-l>0, PY | (Dirt! iti so, je. 3 GX, =i, then X,41 € {fi— 1, +1}. Now, fori > 1, (#) P(Xn4) =i 41| Xp, =i, BY =P(Xy4, =i 4+1| Sy =i, BYPCSy=i | Xp =i, B) + P(X n41 =i+l | Se =i, BPS, =-i | An =i, B) where B = {X, =i, for0 <7 < nw} and ig, iy,...,i,—1 are integers. Clearly P(Xn4, =it+1 (8, =i FB) =p, PUXaq1 =i 4+) |S, =—1, B)=q, where p (= | — g) is the chance of a rightward step. Let / be the time of the last visit to 0 pricr to the time n, / = max{r : i, = 0}. During the time-interval (7, 2], the path lies entirely in either the positive integers or the negative integers. If the former, it is required to follow the route prescribed by the event #7 {S, = i}, and if the latter by the event #8 {S, = —i}. The absolute probabilities of these two routes are m= pre1 Fd- gy@1 a)m= pret| dyin: 1 7 | whence ._, , my pi ; ; ; P(S, =i |X, =i,8) = —-~— = —“- = 1-8, =i | X, =i, B). Substitute into (*) to obtain _, ee ai+] i+] ae _, 

Finally P(X,4) = 1 |X, = 0, B) =. (ii) If ¥, > G, then ¥, — ¥,4) equals the (# + 1)th step, a random variable which is independent of the past history of the process. If ¥,, = O then S,, = M,, so that ¥,,4) takes the values 0 and | with respective probabilities p and g, independently of the past history. Therefore Y is a Markov chain with transition probabilities for? > G, p= {?qg neifj=itl,ifjs=i-], po =?g eeifj=l.if; =0 The sequence ¥ is arandom walk with a retaining barrier at 0. 

4. For any sequence ig, iy,... of states, PCY,Yrgi —ti=k|Y¥,¥r —i-forO<-r= ir forO <r =k)< kk) = P(Xn,——P(X,,=is=i,forO=sfor0<s=k<&)+1) _“DelThoI;=0 Pisin4yPis.ish] ey(As41(M541 —— 5)As) = Piz sigget — Me) = Pe = leg | Ke = a), 

273 

[6.1.5]-[6.1.9] Solutions 

Markov chains 

where p;;(#) denotes the appropriate n-step transition probability of X. (a) With the usual notation, the transition matrix of Y is 

**==> picture [107 x 39] intentionally omitted <==**

**----- Start of picture text -----**<br>
po iff=i4+2,<br>Myp= 4 2pq ity =i,<br>gq? if j =i 2.<br>**----- End of picture text -----**<br>


(b) With the usual notation, the transition probability 7;; is the coefficient of s/ in G(G(s))'. 5. Writing X = (X|, X2,..., Xn), we have that 

**==> picture [201 x 27] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(F |i) =1,X_, =i) = P(F,P(F, £0)CX) == |,1,X,Xn  == i )<br>P(X)= 1, Xn =i)<br>**----- End of picture text -----**<br>


where F is any event defined in terms of X,,, X,41,.... Let A be the set of all sequences x = (71,%9,-.-,X,—1, 7) of states such that /(x) = 1. Then P(F,1(X) = 1,X, =!) = $0 PU,X =x) =P(F | X, =1) 5 PX =x) xed xed by the Markov property. Divide through by the final summution to obtain P(F | 7(X) = 1,X,_ = i) =P(F | X, =i). 6. Let A, = {X, = x ford < k <a, X, =}. The required probability may be written as 

**==> picture [202 x 23] intentionally omitted <==**

Now PiXrim =f | 47,7 =2#) = P(Xn+m = J | Gn, TF = 2). Let J be the indicator fanction of the event A, O {7 =n}, an event which depends only upon the values of X;, X2,..., X». Using the result of Exercise (6.1.5), 

Hence 

P(Xntim = J | fn. T =n) = PCXntm = J | Xn = 8) = pin). (XT > 4m il Hy) PCH) Pij (Gn) 

7. Clearly 

PYn41 =3 | ¥ = iy forO Xr 2) = P(X,4) = 0 | Xy = @ ford<r =n) 

where 6 = A~!(j), a = kh (i,); the claim follows by the Markov property of X, It is easy to find an example in which & is not one-one, for which X is a Markov chain but ¥ is not, The first part of Exercise (6.1.3) describes such a case if Sg ¥ 0. 8. Not necessarily! Take as example the chains § and ¥ of Exercise (6.1.3). The sum is 5, + ¥, = M,,, which is not a Markov chain. 

9. All of them, (a) Using the Markov property of X, 

PUXm+, = 6 | Xm = bm, ---) Xmtr—1 = bate) = Pmt = * [ Xnte—1 = bnte-1)- 

274 

Classification of states 

Solutions [6.1.10]-[6.2.1] 

(b) Let {even} = {Xo = io, forO < r < mj and {odd} = [X2,4) = 2-4) for0 <r < m— Jj. Then, PCX(Xam 42 =k || even)even) = S enPXam+2 = k,eSXomtiP(even)= fami,|even, add) _ Se aenic =k, Xomtt =lam+1 | Xam = fam) Pleven, odd) Pteven) =P(Xan+2 = 4 | Xam = tam), 

where the sum is taken over all possible values of is for add s. 

**==> picture [336 x 108] intentionally omitted <==**

11. (a) Since 5,4) = S, + X,41, a 8um of independent random variables, § is a Markov chain. (b) We have that PYn41 =k) ¥ =a tai) fort =i <n) =P) Hk | Xn = Xn) 

by the Markoy property of X. However, conditioning on X, is not generally equivalent to conditioning on ¥, = Xn +X, ..1,50 ¥ does not generally constitute a Markoy chain. (c) Z, = AX) +(n—- 1)Xo+---+X,y, 50 Z,,4) 15 the sum of X,,41 and a certain linear combination of Z,, 29,... , 2n, and so cannot be Markovian. (d) Since S44) = Sn + Xpai, Zn41 = Za + Sn + X41, and X41 is independent of Xy,..., Xa, this is a Markov chain, 12. With 1 arow vector of |'s, a mutrix P is stochastic (respectively, doubly stochastic, sub-stochastic} if P1' = 1 (respectively, 1P = 1, P1’ < 1, with imequalities interpreted coordinatewise), By recursion, P satisfies any of these equations if and only if P” satisfies the same equation. 

## 6.2 Solutions. Classification of states 

1. Let A; be the event that the last visit to i, prior to 7, took place at time 4. Suppose that Xg = 1, so that Ag, Aj,-.-, A,—) forma partition of the sample space. It follows, by conditioning on the A,, that nol pi) = 3° pis Poly (@ — &) k=0 fori 3 7. Multiply by s” and sum over x (> 1) to obtain Pij(s) = Pyls)Lij(s) fori 4 7. Now Pi) = Fy (9) Pjj(s) ifi A J, so that Fyj(s) = Li (s) whenever Pi (s) = Pj;(s). As exumples of chains for which P;;(s) does not depend on i, consider a simple random walk on the integers, or a symmetric random walk on a complete graph. 

275 

[6.2.2]-[6.3.1] Solutions 

Markov chains 

Z. Let (4 s) bea state of the chain, and define n; = min{n: pis (nt) > O}. If Xp = i and X,, =s then, with probability one, X makes no visit to i? during the intervening period [1, 2; — 1]; this follows from the minimality of 2;. Now s is absorbing, and hence 

P(no return toi | Xg =i) > P(Xn, = 5 | Xp =f) > Oz 

3. Let 4, be the indicator function of the event {X; = 7}, so that NV = S7P2, dy is the number of visits to i. Then oO oO EN) = >" EG) = >~ pil) k=0 k=0 

which diverges if and only if ¢ is persistent. There is another argument which we shall encounter in some detail when solving Problem (6.15.5). 

4. We write P:(-) = PC | Xo =i). One way is as follows, another is via the calculation of Problem (6.15.5). Note that P;(V; > 1) = P; (Tj < 00). (a) We have that 

## PV) 2 2 =P 221 = DPM =D =P 2? 

by the strong Markov property (Exercise (6.1.6)) applied at the stopping time 7;. By iteration, F;(V; > nj) = P;(V; > 1)", and allowing mn — oo gives the result. (b) Supposei 4 7. Form = 1, P)(Vj =m) =B,(Vj = m | Tj < o0)P AT, < 00) =P) (Vj = m — DET) < 00) by the strong Markov property. Now let m — oo, and use the result of (a). 5.beforeLet@visiting= (7;7. Then< 7; | Xp = 2) = PCY, < TF | Xp = /), and letN be the number of visits to / PN= 1X9=f =P < T | Xp =i) =O. Likewise, P(N > & | Xo =i) = @C| —6)*"! for & = 1, whence oo EN | Xo =f) = 5 ot —ay t=. k=] 

## 6.3 Solutions. Classification of chains 

1, Ifr = 1, then state i is absorbing for i > 1; also, 0 is transient unless ag = 1. class;Assumethey arer <aperiodic1 and letifr£ => sup{jQO. All othersa; > statesO}. Theare statestransient. 0, 1,...,For # formQ < i < anJ, irreduciblethe recurrence persistenttime T; ofi satisfies P(F; = 1) =r. If ¥; > | then 7; may be expressed as the sum of 7) := time to reach 0), given that the first step is leftwards, 7? <= time spent in excursions from G not reaching /, 7 := time taken to reach / in final excursion. 

276 

Classification of chains 

Solutions [6.3.2]-[6.3.3] 

It is eusy to see that EF?) = 14+ @ — 1)/C1 — r) if¢ > 1, since the waiting time at each intermediate point has mean (1 — r)—!. The number ¥ of such ‘small’ excursions has mass function P(N =n) =0,;(1—a;)", 2 > 0, where a; = pei aj. hence E(N) = (1 —a@;)/a;. Bach such small excursion has mean duration 

**==> picture [198 x 31] intentionally omitted <==**

and therefore 

By a similar argument, 

**==> picture [118 x 79] intentionally omitted <==**

Combining this information, we obtain that 

> ET) =r+1 —re(r? 4 7) 4 7) a1 ( —r + oODia), i=, ay j=0 and a similar argument yields E(7q) = |+5°jiay /(l—r). The apparent simplicity of these formulae suggests the possibility of an easier derivation; see Exercise (6.4.2). Clearly E(7j;} < oc fori < J whenever 5~j Ja) < 90, a condition which certainly holds if J < oo. 2. Assume thatQ < p < 1, The mean jump-size is 3p — 1, whence the chain is persistent if and only if p = 4; see Theorem (5.10.17). 3. (a) All states are absorbing if p = 0. Assume henceforth that p # 0. Diagonalize P to obtain P = BAB"! where 

Therefore 

**==> picture [178 x 130] intentionally omitted <==**

**----- Start of picture text -----**<br>
toe 1 1 I<br>rfi fo A<br>1 -1 1 1 _1 1<br>4 —~2 4<br>1 0 G<br>A=]0 1-2p 0 .<br>0 O 1-4p<br>] G 0<br>[0 (1—2p)* 0 Bo<br>0 0 (1 — 4p)"<br>**----- End of picture text -----**<br>


**==> picture [75 x 12] intentionally omitted <==**

whence p;; (1) is easily found. In particular, 

pin) = 44 50 — 2p) 4 G0 — 4p)", pain) = 5+ 30 - 4p)", and p33(") = pii() by symmetry. 

277 

[6.3.4]-[6.3.5] Solutions 

Markov chains 

## Now F;;(s) = 1 — P;;(s)~!, where 

Piy(s)a s== P33fs)5) = —— + el + aaa ci A(l—s) 2{1—s(1—2p)) | 4{1—s(1 —4p)} P.28) == 5)———| * — slI 4p) After a little work one obtains the mean recurrence times 4; = Fi (1): fy = #3 = 4, peg = 2. (b) The chain has period 2 (if p ~ 0), and all states are non-null and persistent. By symmetry, the mean recurrence times fz; are equal. One way of calculating their common value (we shall encounter un easier way in Section 6.4) is to observe that the sequence of visits to any given state j is a renewal process (see Example (5.2.15)). Suppose for simplicity that p 4 0. The times between successive visits to 7 must be even, and therefore we work on a new time-scale in which one new unit equals two old units. Using the renewal theorem (5.2.24), we obtain 

pij(2n} > — if|j—iliseven, pyjQn+1)— — if|j —i| is odd; Hy My note that the mean recurrence time of / in the new time-scale is 5jt; Now 3°7 Pij(m) = 1 for all m, and so, letting m = 2n > oc, we find that 4/4 = 1 where y is a typical mean recurrence time. There is insufficient space here to calculate p;;(n). One way is to diagonalize the transition matrix. Another is to write down a family of difference equations of the form p)2(n) = p- por(n — 1)}+ C1 — p)- pao(n — 1), and solve them. 

4. (a) By symmetry, all states have the same mean-recurrence time. Using the renewal-process argument of the last solution, the common value equals 8, being the number of vertices of the cube. Hence jz, = 8. Alternatively, let s be a neighbour of v, and let z be a neighbour of s other than v. In the obvious notation, by symmetry, _ 3 _ Hy= 14 qHsv, Hsy = 1+ 4hsu1 + 5Htv,1 fry = 1+ 4 ise + dur + gHwv, Huy = 14+ jHwe + dir, a system of equations which may be solved to obtain jy = 8. (b) Using the above equations, jiyy = o Whence jtyy = 2 by symmetry. (c) The required number X satisfies P(X = n) = g"~-1¢] — 8)? for n > 1, where @ is the probability that the first return of the walk to its starting point precedes its first visit to the diametrically opposed vertex. Therefore 90 E(X) = $° no"11 — 6)? = 1. n=l 5. (a) Let P;(-) = P(| Xg = 7). Since# is persistent, 1=P,(V¥; = 00) =P (V; =0, Vi = 90) + PJ(Vj > 0, Vi = 00) < PV; =0)} + P}(Zj < 00, Vj = 00) < 1—DPi(T} < 00) +P(Tj < 00)P,(V; = 00), Also,by theP;(7j;strong<Markovoo) = 1,properly.andhenceSincej —i>i andj, we; is havepersistent. that P;(V;This=implies0c) > n;;1, which= 1. implies 9); = 1. (b) This is an immediate consequence of Exercise (6.2.4b). 

278 

Classification of chains 

Solutions [6.3.6]-[6.3.9] 

6. Let Pj) = PC | Xo = 2). It is trivial that y; = | for 7 € A. Forj ¢ A, condition on the first step and use the Markov property to obtain 

ny = >> pjeP(Ts < 00| X1 = 1) = D5 pyem. keS k 

Ifx = (x; : J € S) is any non-negative solution of these equations, then xj; = 1 > nj for j € A. For J GA, y= So BjKx = Ss Pik + s- PiRXe = PTs = 14+ s- PjxXk keS keA kgA kgA =P(T, = 1) + s>rd Pri + >> prix} = PT, <2) + > Dijk s- PRiXikeA i€A igA kgAi@A 

We obtain by iteration that, for / ¢ A, 

**==> picture [242 x 16] intentionally omitted <==**

**----- Start of picture text -----**<br>
xj = PTA Sn) + SS? Pik, Pky ky *** Pky jskntkn = UTA < 2),<br>**----- End of picture text -----**<br>


where the sum is over all k,,k2,...,kn ¢ A. We let z > o0 to find that x; > P;(T4 < 00) = nj. 7. The first part follows as in Exercise (6.3.6). Suppose x = (x; : / € S$) is a non-negative solution to the equations. As above, for / ¢ A, xj =1+ Ss Piexe =P Ta = D+ s- Pik ( + S- pus) k k@A igA =Pi(T, >= 1+ Di(Ta = 2D +---+ BTa = 0) + S- dpe, Phyky Phy pen Xn fal > S° PT, =m), m=1 

where the penultimate sum is over all paths of length # that do not visit A. We Ict » — oc to obtain that xp 2 Ej(Ta) = pj8. Yes, because the S, and 7, are stopping times whenever they are finite. Whether or not the exit times are stopping times depends on their exact definition. The times U, = min{k > U,_1 : Xy, € A, Xy,41 ¢ A} are not stopping times, but the times U; + 1 are stopping times. 9. (a) Using the aperiodicity of j, there exist integers r,,r2,..., rs having highest common factor 1 and such that p;;(7~) > Ofor 1] < k < s. There exists a positive integer M such that, if > M, then Y = die) Gere for some scquence a), a2,..., as of non-negative integers. Now, by the Chapman— Kolmogorov equations, s pir) = [ pyran) > 9, k=1 

so that p;;(7) > Oforallr > M. Finally, find m such that pj; (m) > 0. Then 

## Prim) > pylm)pjG)>0 ifreM. 

(b) Since there are only finitely many pairs i, j, the maximum R(P) = max{N(i, 7): 2,7 € Sis finite. Now R(P) depends only on the positions of the non-negative entries in the transition matnx P, 

279 

[6.3.10]-{6.3.10] Solutions 

Markov chains 

Thete are only finitely many subsets of entries of P, and so there exists f(m) such that R(P) < f(n)} for all relevant # x # transition matrices P. (c) Consider the two chains with diagrams in the figure beneath. In the case on the left, we have that pi, (4) = 6, and in the case on the right, we may apply the postage stamp lemma with a = nv and b=n-1. 

**==> picture [152 x 87] intentionally omitted <==**

**----- Start of picture text -----**<br>
3 a:<br>/<br>2 a 5 {f<br>1<br>1 n -—-<br>**----- End of picture text -----**<br>


10, Let X, be the number of green balls after n steps. Let ¢; be the probubility that X;, is ever zero when Xq = j. By conditioning on the first removal, 

**==> picture [368 x 239] intentionally omitted <==**

**==> picture [369 x 107] intentionally omitted <==**

280 

Stationary distributions 

and the limit theorem 

Solutions [6.4.1]-[6.4.2] 

## 6.4 Solutions. Stationary distributions and the limit theorem 

1. Let ¥, be the number of new errors introduced at the mth stage, and let G be the common probability generating function of the ¥,. Now X,,1 = So + ¥,4 1 where S, has the binomial distribution with parameters X,, and g (= 1 — p). Thus the probability ecnerating function G, of X» satisfies 

- Gu4ils) = GEG) = GEs)E{E™ | Xn) = G)E(p + 95)*"} = G(s)Galp + 9s) = Gs)Gn(1 — 91 —5)). 

Therefore, fors < 1, 

**==> picture [369 x 114] intentionally omitted <==**

so that the stationary distribution is Poisson with parameter A/ p. 

2. (6.3.1): Assume for simplicity that sup{j : a; > O} = oc. The chain is irreducible ifr < 1. Look for a stationary distribution 2 with probability gcncrating function G. We have that y= amg + U—r)r), my =arg tra, +1 —r)mj41 fori = 1. 

Hence 

sG(s) = mgs Als) + rs(Gts) — 79) + 1 — 7) (G(s) — 29) 

where A(s) = an ays, and therefore 

**==> picture [243 x 76] intentionally omitted <==**

There exists a stationary distribution if and only ifr < ] and A‘(1) < co, in which case 

**==> picture [85 x 9] intentionally omitted <==**

**----- Start of picture text -----**<br>
(s-— lA 41-r)<br>**----- End of picture text -----**<br>


Hence the chain is non-null persistent if and only ifr < 1 and A‘(1) < 00. The mean recurrence time fa; is found by expanding G and setting 4; = 1/7;. (6.3.2): Assume that 0 < p < 1, and suppose first that p 7 Look for a solution {y; : j # 0) of the equations (*) Vi => piy;. i #0, i#0 

281 

[6.4.3]-[6.4.3] Solutions 

Markoy chains 

as in (6.4.10). Away from the origin, this equation is y; = gy;-1 + Pyi42 where p +g = 1, with auxiliary equation p> — 6 + g =0. Now pé? — 6 + q = p(@ — 1)@ — a)(6 — B) where eae Pa + 40g pa ~Petve t+4pa | 4 2p , 2p : Note that 0 < 6 < lif p > 4, while8 > 1if p < 4. For p > ; set “ . y= { A+BsC+Doe! **ifi** >1,<-t, the constants A, B,C, D being chosen in such a manner as to ‘patch over’ the omission of 0 in the equations (+): 

(##) Y-2=4GY-3, Y-1 =@Y-2+ PY, V1 = PY3. The result is a bounded non-zero solution {y;} to (+), and it follows that the chain is transient. For p < 7 follow the same route with 1_ { 0C4 Dai +Ep **ifi** >1,<-1, the constants being chosen such that y_2 = gy_3, y_1 = ¢y_2.Finally suppose that p = x so that aw= —2 and 8 = 1. The gencral solution to («) is "D4{ A+Bi+Co!kit Fal **ifi** >],<-l, subject to (*«*«). Any bounded solution has B = F = C = 0, and (**) implies that A = D= F = 0. Therefore the only bounded solution to (+) is the zero solution, whence the chain is persistent. The equation x = xP is satisfied by the vector x of 1’s; by an appeal to (6.4.6), the walk is null. (6.3.3): (a) Solve the equation x = xP to find a stationary distribution x = (7, 5, 4) when p # 0. Hence the chain is non-null and persistent, with 4; = xy! = 4, and similarly 42 = 2, x3 = 4. (b) Similarly, x = (7, f. 4, |) isa stationary distribution, and x; = x;' = 4. (6.3.4): (a) The stationary distribution may be found to be 7; = 4 for all i, so that ja, = 8. 3. ‘The quantities X,, X2,..., Xn depend only on the initial contents of the reservoir and the rainfalls Yo, ¥1,..., ¥,—-1. The contents on day n + 1 depend only on the value X,, of the previous contents and the rainfall ¥,. Since ¥, is independent of all earlier rainfalls, the process X is a Markov chain. Its state space is S = (0, 1,2,..., K — 1} and it has transition matrix 

80+81 82 83 + Bk-1 GK 8&0 81 82 °° 8K-2 GK. P= 0 & 81 °° &K-3 Gr-2 0 0 Q .-.: 20 G; where 9; = P(¥Y; =i) and G; = aw gj. The cquation z = w#P is as follows: ™ = Aolgo + 81) + 7180. Hy = NOR. | + Br +--+ + Hp 4180; O<r<K-—Il, eK = MOGK +m) Gx... 4+-:+ +R 1G. 

282 

Stationary distributions and 

the limit theorem 

Solutions [6.4.4]-[6.4.5] 

The final equation is a consequence of the previous ones, since vk G! ay = 1. Suppose then that v= (v1, ¥2,...} 18 an infinite vector satisfying vo = volgo + 81) + ¥180. Yr = vost + vise +++ 4180 forr > 0. Multiply through the equation for v, by s*+!, and sum over r to find (after a little work) that N(s) ee . ee - = dos’, G(s) = Do ais ?=0 i=0 sutisfy sNGs} = N(s}G(s} + vagg(s — 1), and hence 

**==> picture [82 x 22] intentionally omitted <==**

The probability generating function of the a; is therefore a constant multiplied by the coefficients of s?osl | s€—lin gals —1)/(s —G(s)), the constant being chosen in such a way that are n= 1. When G(s) = p(1 — qs)~!, then go = p and gols=s—1 1) _ pas)l—gs _ s— G{s) pqs 1 — (qs/p) The coefficient of s@ is 1, and of s? is q!! : /p' ifi > 1. The stationary distribution is therefore given by #; = gro(g/py for: = 1, where 1+ 0K 'giq/pyk pa +a? (1— @/pyk—) if p # q, and mo =2/(K +1)if p=q=35. 4. The transition matrices 

I oJ P, = (4 ) ' P = 5oe.5 0] 0] Dott 0 0 5 34 have respective stationary distributions 7; = (p, 1 — p) andw2 = (5p, xP sd — p), 71 = p)) foranyO< p< 1. 5. (a) Seti = 1, and find an increasing sequence #,(1),#1(2),... along which xj (2) converges. Now set§ = 2, and find a subsequence of (n,(j) : j = 1) along which xo(m} converges; denote this subsequence by #2(1), #2(2),.... Continue inductively to obtain, for cach i, a sequence nj = (a;(/): f = 1), noting that: (i) nj+) is a subsequence of n;, and Gi} lim;oo xj (nj (r)) exists for all i. Finally, define #2, = n;{k). Foreachi > 1, the sequence m;,mji,,... is a subsequence of n;, and therefore lim,. , 5¢ x; (#ty) exists. (b) Let § be the state space of the irreducible Markoy chain X. There are countably many pairs 7, j of states, and part (a) may be applied to show that there exists a sequence (n,; : > 1} anda family (aj; : é, f © $), not all zero, such that pj; (#-} > aj; asr > oO. 

283 

[6.4.6]-[6.4.10] Solutions 

Markov chains 

Now X is persistent, since otherwise pj;(n) > Ofor alli, 7. The coupling argument in the proof of the ergodic theorem (6.4.17) is valid, so that paj(n) — ppj(n) > Oasn — ov, implying that Gg; = ap; for alla, b, j. 

- 6, Just check that % satisfics 7 = Pando, my =1. 7. Let X, be the Markov chain which takes the value r if the walk is at any of the 2” nodes at level r. Then X» cxecutes a simple random walk with retaining barricr having p = | — g = Z, and it is thus transient by Example (6.4.15). 

8. Assume that X», includes particles present just after the entry of the fresh batch ¥,. We may write Xn 

Xn=) = s- Bin + Yn i=] 

where the 8; , are independent Bernoulli variables with parameter 1 — p. Therefore X is a Markov chain. It follows also that 

## Gr4i(s) = E(s**+1) = Ga(p t qsyeX8—-)), 

In equilibrium, Gy+; = Gp = G, where G(s) = G{p + gsjems ~D. There is a unique stationary distribution, and it is casy to see that G(s) = e{s -D/P must therefore be the solution. The answer is the Poisson distribution with parameter 4 / p. 9. The Markov chain X has a uniform transition distribution pj, = 1/47 +2),0< 4 < f+. Therefore, (Xn) = E(B(Xn | Xn—1)) = $(1 +B Xn-1)) = =1-(5)" + (4)"Xo. The equilibrium probability generating function satisfies —_ gXnt2 G(s) = R(s**) = E(2(s** | X,_1)) = 2 §——_———_ >", (s) = Ris*") = E(2(s** | Xp_1)) {ahi whence F —{(1 - s)G(s)} = —sG(s), ds subject to G(1) = 1. The solution is G(s) = e*—', which is the probability generating function of the Poisson distnbution with parameter 1. 

19, This is the claim of Theorem (6.4.13). Without loss of generality we may take s = Ound the y; to be non-negative (since if the y; solve the equations, then so do y; + ¢ for any constant c). Let T be the toatrix obtained from P by deleting the row and column labelled 0, and write T” = (4;; (2) : i, j # 0). Then T” includes ull the n-step probabilities of paths that never visit zero. We claim first that, for all £, j itis the case that tij(n) > Oasn — oo. The quantity ¢;;(n) may be thought of as the z-step transition probability from: to / in an altered chain in which s has been made absorbing. Since the original chain is assumed irreducible, all states communicate with s, and therefore al] states other than s are transient in the altered chain, implying by the summability of 4;; (7) (Corollary (6.2.4)) that tj; (”) — O as required. Iterating the inequality y > Ty yields y > T”y, which is to say that oo 19 @) wiz Su @)y; = miniyrtst YY jd, i 21. j=l . jortl 

284 

Stationary distributions and the limit thearem 

Solutions (6.4,11]-(6.4,12] 

**==> picture [292 x 88] intentionally omitted <==**

**----- Start of picture text -----**<br>
LetAn = {X;, #O fork <n}. Fori > 1,<br>oO<br>P(Aco | Xo =i) = lim PAn | Xo =i) = Doty)<br>< LblimAns) 2X ti(n)+“ ming>1{yr+s}——"'— ;<br>**----- End of picture text -----**<br>


Let e > 0, and pick R such that 

Ji — re EL mins>1{¥R +s} 

Take r = R and letn > ox, implying that P(Aoo | Xo = !) = O. It follows that 0 is persistent, and by irreducibility that all states are persistent. 11. By Exercise (6.4.6), the stationary distribution is 74 = 73 =a7p =7E= i, c= i. (a) By Theorem (6.4.3), the answer is 4a = 1/7 = 6. (b) By the argument around Lemma (6.4.5), the answer is pp(A) = xp#A = xp/ra = 1. (c) Using the same argument, the answer is pc (A) = 1c /7A4 = 2. (d) Let P;(-) = P¢ | Xo = é), let 7; be the time of the first passage to state j, andletv; = P}(7A < Tg). By conditioning on the first step, 

w=s+5r, vo=gttvet iw. v=typtive w= 4c, with solution va = +. va = i vo = i. vp = ne A[typical][conditional][transition][ probability][t;;] =[P;(X,] =[j] | Ta < Tp) is calculated as follows: Tan == Pa(XPa(X;=B || T,Tx < TE)Te) = Pa(X,— EEEPa(Ta=B)PR@A< Fu) < TE) Duavp 7 3 and similarly, TAC = 2, TBA = 3, TC = e TA = 5 ™CB = 3, tcp = a toc = 1. We now compute the conditional expectations ji; = Ej(74 | 7A < Ty) by conditioning on the first step of the conditioned process. This yields equations of the form iq = 1+ sjip + Ziic, whose solution gives iq = uM . (e) Either use the stationary distribution of the conditional transition matrix t, or condition on the first step as follows. With N the number of visits to D, and 7; = E;(N | T, < 7p), we obtain ma=snp+snc._ 3 2 "B=O+—~o04}gnc, nc=O+gnBt+—~073 gCley +nD), MD=7eE,_ x». whence in particular 74 = lo: 

12, By Exercise (6.4.6), the stationary distribution has 7, = i: mB = 1, Using the argument around Lemma (6.4.5), the answer is og(A) = tyeA = Ay/tA = 2. 

285 

[6.5.1]-[6.5.6] Solutions 

Markov chains 

## 6.5 Solutions. Reversibility 

1. Look for a solution to the equations 2; pj; = 2; pj;. The only non-trivial cases of interest are those with 7 =i + 1, and therefore Ajay = 2; ,1%;,1 forO <i < &, with solution 

**==> picture [146 x 22] intentionally omitted <==**

**----- Start of picture text -----**<br>
mp =mApap |Agit, O<i<h,<br>LH By<br>**----- End of picture text -----**<br>


an empty product being interpreted as 1. The constant zg is chosen in order that the 7; sumo to 1, and the chain is therefore time-reversible. 2. Leta be the stationary distribution of X, and suppose X is reversible. We have that 7; pj; = 327; for alli, 7, and furthermore »; > 0 for all ?. Hence 

TE Pij Pik Phi = Ppily PPR PRE = PPiPRIMA PRE Pi Phi Pints 

as required when x = 3. A similar calculation is valid when A > 3. Suppose conversely that the given display holds for all finite sequences of states. Sum over all valuesJ = Jjn-oftheTake[subsequence] the himit as[f2,...,] 7 — 00[J,] to obtain[.1][to][ deduce] 7; pjj[that] = pjj[pj;(n] ji as—required[1)][ pj;] = for[pij] time-reversibility.[pyi(n] —[1),] wherei = j,, 3. With a the stationary distribution of X, look for a stationary distribution v of ¥ of the form ‘ a { **e** B;n **i** fifiec.gC, 

There are four cases. 

(apie Cy ¢C: vyigy sen Bai = PayPi = Yyiqji. (b) i,J EC: gis = CME PEy = CH) Pj: = VjAji, ()i gC, FEC: yey =ePx;py = eBay Pi = VEq;i: (dd) i,gf fC: wiquy = eBpip = CB;Pj = YF Epi. Hence the modified chain is reversible in equilibrium with stationary distribution v, when 

**==> picture [102 x 27] intentionally omitted <==**

**----- Start of picture text -----**<br>
ofa So mi + Dx} =1.<br>ig’ ieC<br>**----- End of picture text -----**<br>


In the limit as 8 | 0, the chain ¥ never leaves the set C once it has arrived in it. 

4. Only if the period is 2, because of the detailed balance equations. 5. With Ya = Xn — 4m, E(¥n) = EQn_—1)+ BCX%n — Xn—1) =E(¥, 1) +E { ( ——Xn-1a) a) ——Xn}mt a} = E(¥p 2.1) — —E(¥__1)-mn2 

Now iterate. 

6. (a) The distribution 7; = B/(a + 8), 72 = a/(a@ + A) satisfies the detailed balance equations, so this chain is reversibie. (b) By symmetry, the stationary distribution is 7 = (4, 7 3) which satisfies the detailed balance equations if and only if p = 5: (c} This chain is reversible if and only if p = 1. 

286 

Chains with finitely 

many states 

Solutions [6.5.7]-[6.6.2] 

7. A simple random walk which moves nghtwards with probability p has a stationary measure tn = ACp/fqy", in the sense that @ is a vector satisfying # = 2P. It is not necessarily the case that this # has finite sum. It may then be checked that the recipe given in the solution to Exercise (6.5.3) yiclds 7G, jf) = pi pi / >rsjeC ?; 63 as stationary distribution for the given process, where C is the relevant region of the plane, and o; = p;/q; and p; (= 1 — qj) is the chance that the ith walk moves rightwards on any given step. 

8. Since the chain is ineducible with a finite state space, we have that 7; > 0 for alli. Assume the chain is reversible. The balance equations 7; pj; = 7; Pit give Py; = 7; Pyi/ 7. 1.et D be the matrix with entries 1/7; on the diagonal, and & the matrix (7; p;;}, and check that P = DS. Conversely, ifP = DS, then d, | ij — ay! pj, Whence 7; = dy / re d,! satisfies the detailed balance equations. Note that 1 } Ti_. Pijf= Jl—,!/— \ mj PijPit.i If the chain is reversible in equilibrium, the matrix M = (,/7;/7; p;i) is symmetric, and therefore M, and, by the above, P, has real cigenvalues. An cxample of the failure of the converse is the transition matrix gi 1 6 0 

which has real eigenvalues 1, and —5 (twice), and stationary distribution m = G, 3 &). However, rpyH=0F b = 374 p31, 80 that such a chain is not reversible. 9. Simply check the detailed balance equations 7; pi; = 2; Pj. 

## 6.6 Solutions. Chains with finitely many states 

1, LetP = (pj: 1 5 i,j < m) bea stochastic matrix and Iet C be the subset of 2” containing all vectors x = (4,,42,...,n) satisfying x; > O for all i and 577_,x; = 1; forx € C, let ||x|| = max,{x;}. Define the linear mapping T : C — B® by T(x) = xP. Letus check that 7 is a continuous function from C into C. First, \7Go|| = max{ 97i 9:01} < axl where a= euxan Pij \ hence ||F (x) — F(y)|| <= @||x — yl. Secondly, Tx); = O for all j, and SLi 0)= Laeioé =vi Dahi Applying the given theorem, there exists a point # in C such that T(r) = x, whichis to say that x =HP. 

2. Let P bea stochastic m x # matrix and let T be the # * (#2 + 1) matrix with (i, jth entry iey { pi1 — Oy **i** ffffjom4+l, Sm, 287 

[6.6.3]-[6.6.4] Solutions 

Markey chains 

where 4;; is the Kronecker delta. Let ¥ = (0,0,...,0, 1} € m+] If statement (ii) of the question is valid, there exists y = (¥1, ¥2,.-.s ¥m41) such that mt Y¥ma1 <9, Sop — 8ij)97 + Ym > Oforl <i < m; i=l this implics that HY do py) ZV — Img > forall, f=l and hence the impossibility that Dojel Pij¥; > Twax;{y;}. It follows that statement (i) holds, which is to say that there cxists a non-negative vector x = (4),%2,-.., 2%) such that x(P — 1) = 0 and Sefer 7 = 1; such an x is the required cigenvector. 3. Thinking of x,~1 as the amount you may be sure of winning, you seek a betting scheme xX such that x,41 18 Maximized subject to the inequalitics n Xnti = So iti forl <j <m., i=1 Writing aj; = —t;; for 1 <i <n und ayy); = 1, we obtain the linear program: atl Maximive x,.1 subject to SO xia; <Q forl<j<zm. i=1 

The dual linear program is: 

minimize 

**==> picture [229 x 62] intentionally omitted <==**

Re-expressing the a; in terms of the 4; as above, the dual program takes the form: 

**==> picture [249 x 62] intentionally omitted <==**

The vector x = 0 is a feasible solution of the primal program. The dual program has a feasible solution if and only if statement (a) holds. Therefore, if (a) holds, the dual program has minimal value 0, whence by the duality theorem of linear programming, the maximul yalue of the primal program is 0, in contradiction of statement (b). On the other hand, if (a) does not hold, the dual has no feasible solution, and therefore the pnmal program has no optimal solution. That is, the objective function of the primal is unbounded, and therefore (b) holds. [This was proved by De Finetti in 1937.] 

4, Use induction, the claim being evidently true when na = 1. Suppose itis true fora = m, Certainly p+! is of the correct form, and the equation P+!’ — P(P*x') with x = (1, @, w) yields in its first row QL mel + 2Qm198F+ 23m41@2= (1 — p+ poy"ft (Px),fy = (1 — pt po) fil 

288 

Branching processes 

revisited 

Solutions = [6.6.5]-[6.7.2] 

as required. 

§. The first part follows from the fact that 71’ = 1| if and only if #U = 1. The second part follows from the fact that 7; > O for all i if P is finite and irreducible, since this implies the invertibility of T-P+U0. 6 The chessboard corresponds to a graph with 8 x 8 = 64 vertices, pairs of which are connected by edges when the corresponding move is legitimate for the piece in question. By Exercises (6.4.6), (6.5.9), we need only check that the graph is connected, and to calculate the degree of a comer vertex, (a) For the king there are 4 vertices of degree 3, 24 of degrec 5, 36 of degree &. Hence, the number of edges is 210 and the degree ofacomer is 3. Therefore (king) = 420/3 = 140. (b} pu{queen) = (28 x 214 20 x 23412 x 2544 x 27}/21 = 208/3. (c) We restrict ourselves to the set of 32 vertices accessible from a given commer. Then jz(bishop) = (14x74+10x9+6~x 1142 x 13)/7 = 40. (d) xztknight}) = (4x24+8x« 342044 1664 16x 8/2= 168, (e) z(rook) = 64 x 14/14 = 64. 

7. They are walking on a product space of 8 x 16 vertices. Of these, 6 x 16 have degree 6 x 3 and 16 x 2 have degree 6 x 5. Hence 

**==> picture [351 x 81] intentionally omitted <==**

## 6.7 Solutions. Branching processes revisited 

1. We have (using Theorem (5.4.3), or the fact that G,41(s} = G(Gp»(s))) that the probability generating function of Z_ is G,(s)nis) = a—(a—lLs— —- -, a+l—nAs so that MZ, =h= Ht_ K+] _ a-—]wae A— kl SSnko!aay atl atl] a+] (n + 1)EtT fork > 1. Therefore, for y > 0, as — 00, P(Zn 1 lyn kk 1) ~l2s4J 7 (Zn < **2** 9m | ZnZn **>** 0)= = ——_TeDs GET—— =1-{14(1 **+** -5) aol-e*. 

**==> picture [348 x 48] intentionally omitted <==**

where G» is the probability generating function of Z,. 

289 

[6.7.3]-[6.8.1] Solutions 

Markov chains 

3. We have that 7 = G(7). In this case G(s) = g(1 — ps)~}, and therefore 7 = q/p. Hence 

**==> picture [208 x 53] intentionally omitted <==**

**==> picture [343 x 147] intentionally omitted <==**

where o? = yar{Z}) = p/q*. (c) Doing the calculation exactly, 

**==> picture [220 x 24] intentionally omitted <==**

where 7 = P(ultimate extinction) = g/ p. 

## 6.8 Solutions. Birth processes and the Poisson process 

1. Let F and Wbe the incoming Poisson processes, andiet N(t) = F(t1}+ W(t). Certainly N(O} = 0 and N is non-decreasing. Arrivals of flies during [0,5] are independent of arrivals during (s, t], if s < t; similarly for wasps. Therefore the aggregated arrival process during |0, s] is independent of the agercegated process during (s,1]. Now P(NG +hy=n +1|N(t) =n) =PAAB) 

## where 

A = {one fly arcives during (, + k]}, |B = {one wasp arrives during (t, ¢ + h]}. 

We have that 

P(A A B) = P(A) + PCB) — PLAN B) = Ah + ph — AR)(pR) + O(h) = (A + wh + off). 

Finally P(N( +h) >at+1| NG) =n) < PANB)+RKCUD), 

290 

Birth processes and the Poisson process 

Solutions - [6.8.2]-[6.8.4] 

where C = {two or more flies arrive in (t,t + 4]} und D = {two or more wasps arrive in (rf, ¢ + Al}. This probability is no greater than (AA}(24) + (4) = o(4}. 

2. Let 7 be the incoming Poisson process, and let G be the process of arrivals of green insects. Matters of independence are deait with as above. Finally, 

P(G( +A) =n +1| GO) =n) = pP(I( +h) =n +110) =) + 0h) = pak + off), P(G@ +4) > 2 +1|/GQ) =n) < PUG +A) > 241] £0) =n) = off). 

3. Conditioning on 71 and using the time-homogeneity of the process, iffeu <t+x, 

Neo>sin=n={ P(E@1 —H})> x) ifuifu <7,>t +x, 

(draw a diagram to help you sec this). Therefore 

P(E(t) > x) =|0x P(B(t) > x | 7) =ujae™ du t oo . = [0 P(E(t— 4) > x)re dut |dx Le ay, You may solve the integral equation using Laplace transforms. Alternately you may guess the answer and then check that it works. The answer is E(t) < x} = 1—-— e-™, the exponcntial distribution. Actually this answer is obvious since EG) > x if and only if there is no arrival in [t,t +x], an event having probability e—**. 4. The forward equation is Pi; (t) = ACF — Dp; 7-1) — Adi), bs yf, with boundary conditions p;;(0) = 4;;, the Kronecker delta. We write G(s, 1} = ty sf pij (t), the probability generating function of A{z) conditional on (0) = i. Multiply through the differential equation by s/ and sum over j: 

**==> picture [102 x 21] intentionally omitted <==**

**==> picture [368 x 130] intentionally omitted <==**

as required. 

291 

[6.3.5]-[6.8.6] Solutions 

Markov chains 

Alternatively use induction. Set 7 = 7 to obtain Pi; (t) = —Aip;;(t) (@emember p;;_| (4) = 0), and therefore p;;(t) = e7*'. Rewrite the differential equation as 

**==> picture [356 x 131] intentionally omitted <==**

Alternatively, note that B(r) has the negative binomial distribution with parameters e—*’ and J. 5. The forward equations are 

**==> picture [312 x 131] intentionally omitted <==**

**==> picture [368 x 241] intentionally omitted <==**

Continuous-time Markov chains 

Solutions ([6.8.7]-[6.9.1] 

so long as A; # A; whenever? # 

j. The Laplace transform fp may now be inverted as Pat) 1< Ait = —aan Yoairjei=0 

See also Exercise (4.8.4). 

7, Let 7, be the time of the nth arrival, and let 7 = limp... 7, = sup{t : N(t) < co}. Now, as in Exercise (6.8.6), itd . x = #) = —-=EAt —67,us nPn(®) i=(}Gere: (e Fn) since Ty = Xo +X) +--+ +Xn where X, is the (k + 1)th interarnval time, arandom variabic whichis exponentially distributed with parameter A,. Using the continuity theorem, (etn) —» E(e—F! } as n —» 90, whence Ap Pn (8) -> E(e~°?) asm —> 00, which may be inverted to obtain An pa(z) —> f(t) asm — Oo where f is the density function of 7. Now 

**==> picture [142 x 24] intentionally omitted <==**

which converges or diverges according to whether or not 5°, pp(t) converges. However py (t) ~ az | f(t) as n > cc, so that 37, npy(t) < 0c if and only if Ya na,! < 90. When An = (A + 5), we have that Ee?) = Ife) 1+——(n+)9 =} -l =sech(x V6). 

Inverting the Laplace transform (or consulting a table of such transforms) we find that 

**==> picture [114 x 23] intentionally omitted <==**

where @] is the first Jacobj theta function. 

## 6.9 Solutions. Continuous-time Markov chains 

1. (a) We have that 

**==> picture [367 x 131] intentionally omitted <==**

293 

[6.9.2]-[6.9.4] Solutions 

Markov chains 

and use the equation G?+! = G- G" to find that 

Oya) = Han + ftp, Cys] = Ady — ACh. Hence d)41 = —(p/Ajen41 form > 0, and the first difference equation becomes 4,4) = —(A+ jan, na = 1, which, subject to a, = —j, has solution a, = (—1)"we + wyt-!, a > 1, Therefore en = (-1)"4140 + w)""! for # = 1, and one may sce similarly that be» = —a@n, dx = —Cn for n> 1. Using the facts that ag = dp = 1 and bp = cp = 0, we deduce that $772 g(t" /n!)G" = Py where P; is given in part (a). (c) With # = (31), 371g), we have that — uy + Ang = O and jem) — Amo = 0, whence a) = (A/ jaya. In addition, #1 +92 = lif; =A/A+p)=1—a. 

## Z 

(a) The required probability is 

**==> picture [203 x 26] intentionally omitted <==**

using the Markov property and the homogeneity of the process. (b) Likewise, the required probability is Pat) par (22)pi @) piGhpigd) ' 

the same as in part (a). 

3. The interarrival times and runtimes are independent and exponentially distributed. It is the lackof-memory property which guarantees that X has the Markov property. The state space is S = {0, 1,2, ...} and the generator is 

**==> picture [179 x 33] intentionally omitted <==**

**----- Start of picture text -----**<br>
—A A 0 oO...<br>,<br>G=} Bw -Gt+y A 0...<br>0 i” —(Atw) AL]:<br>**----- End of picture text -----**<br>


Solutions of the equation rG = 0 satisfy 

Ary + ay = 0, Amp + ay + ery = Ofor7 > 1, with solution x; = 29(A/ 4). We have in addition that 37; 2) = 1ifA < andy = {1—-(a/a)P!. 4. Onc may usc the strong Markov property. Alternatively, by the Markov property, Png =F 1 Ye =,Te = 1, B) =P =F Yn =ad for any event 8 defined in terms of {X(s): 5 < 7, }. Hence oO[=][0)][fr,][(1)][et] PY,.) = 7 | Ye =0, B} =[ PUA:1 = J | ¥en =i.[Ta] =PYn1 =F 1 %n =), so that ¥ isa Markov chain. Now q;; = P(¥n41 = j | Ya = é) is given by qi} = iia pi (ae -k™ de, 

294 

Continuous-time Markev chains 

Solutions [6.9.5]-[6.9.8] 

**==> picture [368 x 52] intentionally omitted <==**

5. ‘The jump chain Z = {Z, : » > O} has transition probabilities hj; = gij/g;, i # 7. The chance that Z ever reaches A from j is also nj, and n; = 3°, Ajang for j ¢ A, by Exercise (6.3.6). Hence —8jNj = Dp SRK. as required. 6. Let 7, = inf{t : X(t) # X(0)}, and more gencrally Ict 7, be the time of the mth change in valuc of X. Forj ¢ A, Hy = Es (Ti) + Do hjee. kA} where E; denotes expectation conditional on Xy = j. Now Ej (71) = 8fa and the given equations follow. Suppose next that (a, : & € S)} is another non-negative solution of these equations. With U; = T;4) — Tj andR = min{z > 1: Z, € A}, we have for j ¢ A that 1 1 1 8} ke 8) kgA 8k meA = E;(Uo) +E (Urey) + Ey (Ogi pa) +--+ + EjUndireny) + %, where © is a sum of non-negative terms, It follows that 

aj > Ej (Uo) + BU fas) +--+ + Ej Und Ranp =£; (>r=0n U,Ke>n) = E;(min{7, H4)}) > Ej (fa) 

as 2 — oo, by monotone convergence. Therefore, # is the minimal non-negative solution. 7. First note that i is persistent if and only if it is also a persistent state in the jump chain Z. The integrand being positive, we can write [Pe) pi(t)dt = e| fPe) fx (r)=t} at | X() = | = [yonn=={}iad 11 — Tr)¥, =i} | Y= | where {Tp : 2 > 1} are the times of the jumps of X. The nght side equals oo 1 9 SI ET | X00) = DA ln) = — SO hi) n=0 Bi a=0 

where H = (A;;) is the transition matrix of Z. The sum diverges if and only if / is persistent for Z. 8. Since the imbedded jump walk is persistent, so is X. The probability of visiting # during an excursion is a = (2m)~}, since such a visit requires an initial step to the right, followed by a visit to m before 0, cf. Example (3.9.6). Having arrived at m, the chance of returning to 7 before visiting 0 is | — x, by the same argument with 0 and m interchanged. In this way one sees that the number V of visits to m during an excursion from 0 has distribution given by P(N > k) = a (1 — a)k-1, k>1. The ‘total jump rate’ from any state is A, whence 7 may he expressed as ee V; where the V; are exponential with parameter A. Therefore, r A ar E (7)Or =G_ - —|/=(-e —--. v(;"5) (-e)+0 —- 295 

[6.9.9]-[6.9.11] Solutions 

Markov chains 

The distribution of 7 is a mixture of an atom at 0 and the exponential distribution with parameter ci. 9. The number AN of sojourns in? has a geometric distribution P(N = k} = fod -p,k ed, for some f < 1. The iength of cach of these sojourns has the exponential distribution with some parameter g;. By the independence of these lengths, the total time 7 in statei has moment generating function y oO : 2(e®?) = .S* feta= — fy (5)giBi 6) =e~ gG—fy-8gad—/) The distribution of T is exponential with parameter g; (1 — /). 10. The jump chain is the simple random walk with probabilities 4/(A + jz) and yo/(A + ya), and with Po. = 1. By Corollary (5.3.6), the chance of ever hitting 0 having started at | is ye/A, whence the probability of returning to 0 having started there is f = w/a. By the result of Exercise (6.9.9), 

**==> picture [86 x 22] intentionally omitted <==**

**----- Start of picture text -----**<br>
E(e?%6)P = oeA<br>A-g—f<br>**----- End of picture text -----**<br>


as required. Having started at 0, the walk visits the state r > 1 with probability 1. The probability of retuming to ¢ having started there is 

**==> picture [137 x 23] intentionally omitted <==**

and each sojourn is exponentially distributed with parameter gr = A+ jz. Now 27() — fr) =A fe, whence, as above, 

**==> picture [85 x 22] intentionally omitted <==**

The probability of cver reaching O from X (OQ) is (/4)*) and the time spent there subsequently is exponential with parameter 4 — jz. Therefore, the mean total time spent at Gis 

**==> picture [109 x 24] intentionally omitted <==**

11. (a) The imbedded chain has transition probabilities 

= fgg _ f aay/ae RAY, 0 ifk=j,. . where g, = —gg¢. Therefore, for any state /, Site~ Deg THKRE BR) may fk = SEye TER a SEyi FER = hy, where we have used the fact thatG = 0. Also it, > Qand 5°, i, = 1, and therefore # isu stationary distribution of ¥. Clearly #, = sy for all & if and only if g,; = 3°; 2;g; for all &, which is to say that g; = gy for all pairs i, &. This requires that the “holding times’ have the same distribution. {b) Let 7, be the time of the nth change of value of X, with 7g = 0, and let VU, = 7,1 — Tn. Fixa state k, and let H = min{fa = 1: Z, = kj}. Let y;(4) be the mean time spent in statei between two consecutive visits to &, and let ¥;(4) be the mean number of visits to i by the jump chain in between two 

296 

Birth-death processes and imbedding 

Solutions = [6.9.12]}-[6.11.2] 

visits to & (so that, in particular, ¥4(k) = gy ' and RU = 1}. With E, and TP; denoting expectation and probability conditional on X (0) = ;, we have that vi tk) 0)n=Omo Unl Z_mi, ton] = SoatoO Ben lfiz,=ip)Pe(Zn =i, H > 4) a 1 = So —Py(Zn = i, H > an) = — HD). nO &i 8i The vector ¥(A) = (yi (Kk) 2 § € S) satisfies YAH = (kk), by Lemma (6.4.53, where A is the transition matrix of the jump chain Z. That is to say, 

**==> picture [139 x 24] intentionally omitted <==**

whenee 3°, ¥; (K)gi; = Oforall je S. If ug = 32; 4 (4) < 00, the vector (7; (4)/ 44) is a stationary distribution for X, whence 2; = y;(A)/uz forall!. Setting i = & we deduce that zz, = 1/(ggpex). Finally, if 37, mg; < co, then ~ 1 Dui Tigi Be = = = SS = ite Di te ARB ps ”- 

12. Define the generator G by gj; = —v;, gj; = vj Ajj, so that the imbedded chain has transition matrix H. A root of the equation xG = @ satisfies 

0= So migij = — Hp + > (7, AG; F iii whence the vector ¢ = (rjvy : j € S) satisfies € = éH. Therefore £ = av, which is to say that mjv;Therefore= av;,forthe continuous-time some constantchaina. Now X v;with> Oforgenerator allj,Gso thathas 7;no =stationarya, whichdisinbution. implies that }(; 2; 4 1. 

## 6.11 Solutions. Birth—-death processes and imbedding 

1. The jump chain is a walk {Z,} on the set § = {0, 1, 2,...} satisfying, fori > 1, . . Pn i if j=it+l, = Jl Zn == 4 Pl-_p wy=i-1,a where py = A; /(A; + jt7). Also P(Z,4, = 1| Ze =0) = 1. 2. The transition matrix H = (4;;) of Z is given by fff si-|, Abie Abin 

To find the stationary distnbution of Y, either sulve the equation # = #Q, or look for a solution of the detatied balance equations mjAj 74. = =; . 147414. Following the latter route, we have that mi =a;Agihtia-Ai. i=l,. Ayi-t--AaiAio 

297 

[6.11.3}-[6.11.4] Solutions 

Markev chains 

whence x; = ge!(1 +i/p)/i! fori = 1. Choosing sg accordingly, we obtain the result. It is a standard calcuiation that X has stationary distribution v given by v; = ple? /i' fori > 0. The difference between x and v arises from the fact that the holding-times of X have distributions which depend on the current state. 

3. We have, by conditioning on X (f}, that 

att +h) = E{P(X(t +4) =0| X(A)}} =pA-l+(1— AA phn) + ARE) + Off) 

where €(t} = P(XG@) = 0 | X(0) = 2). The process X may be thought of as a collection of particles cach of which dics at rate yz and divides at rate A, different particles enjoying a certain independence; this is a consequence of the lincarity of Aq and ya. Hence &(t} = (£4, since each of the initial pair is required to have no descendants at time f. Therefore 

**==> picture [127 x 11] intentionally omitted <==**

subject to 7 (0) = 0. Rewrite the equation as 

**==> picture [62 x 9] intentionally omitted <==**

and solve using partial fractions to obtain 

**==> picture [142 x 48] intentionally omitted <==**

Finally, if0 < t < x, 

P(X() 0| X(u) = 0) = P(X(u) = 0| X(r) =0).P **(** X)@ **=** 00) = me)t P(X(#) =0) ale) 

4. The random variable X(t) has generating function 

**==> picture [152 x 25] intentionally omitted <==**

**==> picture [300 x 49] intentionally omitted <==**

Substitute for G and take the limit as ¢ -> oc to obtain as limit 

**==> picture [113 x 25] intentionally omitted <==**

where, with @ = A/ jt, we have that pr = prla p)forn > 1. 

298 

Special processes 

Solutions [6.11.5]-[6.12.1] 

**==> picture [367 x 294] intentionally omitted <==**

where 9 = yw — A. We take the limit as f —> 00 and we pick out the coefficient of s’”. 7. VfA= jy then, by Theorem (6.11.10), 

**==> picture [366 x 131] intentionally omitted <==**

and 

## 6.12 Solutions. Special processes 

1. The jump chain is simple random walk with step probabilitics A/(A + 2) and y4/(A + 4). The expected time j2;9 to pass from 1 to O satisfies 

**==> picture [184 x 22] intentionally omitted <==**

299 

[6.12.2]-[6.12.4] Solutions 

Markov chains 

whence #19 = (4 + A}/(u — A). Since each sojourn is exponentially distributed with parameter ju + A, the result follows by an easy calculation. Sec also Theorem (11.3.17). 

2. We apply the method of Theorem (6.12.11) with 

**==> picture [106 x 23] intentionally omitted <==**

the probability gencrating function of the population sive at time w in a simple birth process. In the absence of disasters, the probability generating function of the ensuing population size at time wv is 

A(s,v) = exp (of0 ° [Gn (s,u) — Ids) ={s+( —s)e*"} <w/fdon The individuals alive at time ¢ arose subsequent to the most recent disaster at time r — D, where D has density function 6e—5*, x > 0. Therefore, wrathEs( = 9E(A(s,DY) =_ “f So[ CRPET] Be ** et dx ee a drner[NS] ett STE ) (H(s, DY) [ ( —s-+se Ayre (l—s +se7Atyu/s 3. The mean number of descendants after time ¢ of a single progenitor at time 0 is e¢—#", The expected number due to the arrival of a single individual at a uniformly distributed time in the interval on [0, x] is therefore 

**==> picture [128 x 25] intentionally omitted <==**

The ageregate effect at time x of N earlier arrivals is the same, by Theorem (6.12.7), as that of NV arrivals at independent times which are uniformly distributed on 10, x]. Since ECV) = vx, the mean population size at time x is ve44—#)* — 1]/(4 — 4). The most recent disaster occurred at time ¢ — D, where D has density function be FX, x > 0, and it follows that E(X(t)}= fbxde °*——[e*(A-p)x# — 1] dx + ——evot “fe (ai4 — 1], 0 = ph A This is boanded as ¢ > oo if and only if6 > 4 — pw. 

4, Let N be the number of clients who arrive during the interval [0,7]. Conditional on the event { = nr}, the arrival times have, by Theorem (6.12.7), the same joint distribution as # independent vaniables chosen uniformly from [0,7]. Fhe probability that an arrival at a uniform time in [0, t] is stili in service at time ¢ is # = fol — Gt -— xe! ax, whence, conditional on {V = #}, the total number ‘4 still in service is bin(#, 6). Therefore, Ee?) = E(E(e®™ | Ny) = B((Be® +1 —B)*) = Gy(pe? +1 -— B) = eID, whence M has the Poisson distribution with parameter Agt = a Jo — G(x)] dx. Note that this parameter approaches AZ(S) ast -> 90. 

300 

Spatial Peisson processes 

Solutions [6.13.1]-[6.13.3] 

## 6.13 Solutions. Spatial Poisson processes 

1. It is easy to check from the axioms that the combined process V(r) = Bt) + Gi) is a Poisson process with intensity § + y. (a) The time § (respectively, 7) until the arrival of the first brown (respectively, grizzly) bear is cxponcntially distributed with parameter 8 (respectively, y), and these times are independent. Now, 

**==> picture [293 x 43] intentionally omitted <==**

: 

**==> picture [368 x 171] intentionally omitted <==**

**==> picture [332 x 195] intentionally omitted <==**

whence 

By monotone convergence, 

and the formula for the variance follows. 

3. If 8), 89,..., By are disjoint regions of the disc, then the numbers of projected points therein are Poisson-distributed und independent, since they originate from disjoint regions of the sphere. By 

301 

[6.13.4]-[6.13.8] Solutions 

Markev chains 

elementary coordinate geomeiry, the intensity function in plane polar coordinates is 24/ V1—r, O<r<1,0<6< 27, 

## 4. The same argument is valid with resulting intensity function 2AV1[1~r?,] 

5. The Mercator projection represents the spherical coordinates (@, @) as Cartesian coordinates in the range 0 < @ < 27, 0 < < 9. (Recall that # is the angle made with the axis through the north pole.) Therefore a uniform intensity on the globe corresponds to an intensity function 4 sin @ on the map. Likewise, a uniform intensity on the map corresponds to an intensity 4/ sin @ on the globe. 6. Let the X, have characteristic function ¢@. Conditional on the valuc of NV (z), the comesponding arrival times have the same distribution as N(r) independent variables with the uniform distribution, whence q —ot! i = exp{ar(E(el@Xe"") — 1)} =exp{i. A fp(e~*4) — rau},; where {/ is uniformly distributed on [0, t]. By differentiation, E(S@)) = - fds)Be (O) = PenceleA -e™),—wi FSG) 7 ME(X?) = -65) = BISOY + Sd — 

Now, fors <7, St) = S(spe 8 S(t — 5s) where Sit — s} is independent of S(s) with the same distribution as S(¢ — 5). Hence, fors < ¢, cov(S(s}, S(t}) = var(S(s)je@l— = ME(X?)1 — 9 28g3 ens), AE(X*)ST panoy Se 2a 2a 

uss — oO with vy =? — 5 fixed. Therefore, o(S(s), §(s + vy) — e * ass > oo. 

7. The first two arrival times 7], Tz satisfy 

PY) <x, %—-T, > y) =|0a Awe AM eo AUTY)—“AGOD) ay =)0 ca nae AMY) ay. Differentiate with respect to x and y to obtain the joint density function A(x)JA(x + ye AGtY), x, y = O. Since this does not generaliy factorize as the product of a function of x and a function of ¥, T, and Ts are dependent in general. 

8. Let Xj be the time of[the][first][armval][in][the][process][N;.][Then] 

PU =1, fF =th=BP(e < X, < inf(X2, X3,...}) Oe ALK Ay —At = ' P(inf{X2, X3,...} > x)Ajye *! dx=~e . 

302 

Markov chain Monte Caria 

Solutions [6.14.1]-[6.14.4] 

## 6.14 Solutions. Markov chain Monte Carlo 

**==> picture [362 x 46] intentionally omitted <==**

Suppose conversely that (x, Py} = (Px, y} for all x, y € i? Gr). Choose x, ¥ to be unit vectors with 1 in the ith and jth place respectively, to obtain the detailed balance equations 7; p,; = my Pji2. Just check that 0 < 8; < 1 and that the pj; = gi; 4;; satisfy the detailed balance equations (6.14.3). 

3. It is immediate that pj, = | Aj,|, the Lebesgue measure of Ajz. This is a method for simulating a Markoy chain with a given transition matrix. 4. (a) Note first from equation (4.12.7) that d() = 4 SUP j dyy (u;.,4;.), where u;. is the mass function 4;,, ¢ € T. The required inequality may be hacked out, but instead we will usc the maximal coupling of Exercises (4.12.4, 5}; sec also Problem (7.11.16). Thus requires a little notation. For ij © $, 8 A j, we find a pair (X;, X;) of random variables taking values in 7 according to the marginal mass functions w;., uj. and such that P(X; # X;) = sary (ui., uj.). The existence of such a pair was proved in Exercise (4.12.5). Note that the value of X; depends on j, but this fact has been suppressed from the notation for ease of reading. Having found (X,, X;), we find a pair (¥(X;), ¥(X;)) taking values in U according to the marginal mass functions vx,., UX,» and such that PCY(X;) F ¥(X;) | Xi, Xp) = sy (UX; vx;.). Now, taking a further liberty with the notation, 

**==> picture [236 x 87] intentionally omitted <==**

whence 

d (UV) = supP(Y(X;) # ¥(X;)) < {4 sup dev (vr., us.) } {sup P(X; # X))} ifj res iy and the claim follows. (b) Write § = {1,2,..., m}, and take Ue Xo =D P(Xp=2) -- E(Xg =m) APY =1) PY =2) --Pg amy fo 

The claim follows by repeated application of the result of part (a). It may be shown with the aid of a little matrix theory that the second largest cigenvaluc ofa finite stochastic matrix P is no larger in modulus that @(P), cf. the equation prior to Theorem (6.14.9). 

303 

[6.15.1]-[6.15.6] Solutions 

Markov chains 

## 6.15 Solutions to problems 

1. (a) The state 4 is absorbing. The state 3 communicates with 4, and is therefore transient. The set {1, 2} is finite, closed, and aperiodic, and hence ergodic. We have that /34(4#) = (Ayr! 7 so that fsa = on Faaln) = §. (b) The chain is irreducible with period 2. All states are non-null persistent. Solve the equation w = xP to find the stationary distribution x = (Z. i: *, 4) whence the meun recurrence times are s 1B, eh 8, in order. 2. (a) Let P be the transition matrix, assumed to be doubiy stochastic. Then ii) =D pate ~ Dee; = (DT pate -Y) py f i eok k i whence, by induction, the #-step transition matrix P” is doubly stochastic for all 7 > 1. Ifj isnot non-null persistent, then p;; (1) — QOasa — oc, foralli, implying that 7, pjj (1) > 0, a contradiction. Therefore all states are non-null persistent. If in addition the chain is imeducibic and aperiodic then p;;(1) + x;, where mw is the unique stationary distribution. However, it is easy to check thatw = (N7!,N7!,.... N7) is a stationary distribution if P is doubly stochastic. (b) Suppose the chain is persistent. In this case there cxists a positive root of the cquation x = xP, this root being unique up to a multiplicative constant (sce Theorem (6.4.6) and the forthcoming Problem (7)). Since the transition matrix is doubly stochastic, we may take x = 1, the vector of 1's. By the above uniqueness of x, there can exist no stationary distribation, and therefare the chain is nuil. We deduce that the chain cannot be non-null persistent. \ 3. By the Chapman—Koimogorov equations, \ pitm +r ta)> pyle) py Opi), mryn > 0. Choose two states/ and j, and pick m and # such thata = p,;(@n)pj; (2) > 0. Then POR tr +H) = ap; (r). Set r = Oto find that p;;Gn +”) > 0, and so d(r) | Gn +). fd(i}-r then pj (at+rin) =0,s0 that p;;(r) = 0; therefore d(i) | d(/). Similarly d(/) | ¢(), giving that d@) = d(/). 

4. (a) See the solution to Exercise (6.3.9a). (b) Let 7, j,r,s € 5S, and choose N(i, 7) and N(j, 5) according to part (a). Then P(Zn = (5), 79 = & f)) = Pir) pjs(n) > 0 if > max{N(, r}, NC, 5}}, so that the chain is irreducible and aperiodic. (c) Suppose 3 = {1, 2} and p=(9_fo 1),1 In this case {{1, 1}, {2,2}} and {{1, 2}, {2, 1}} are closed sets of states for the bivariate chain. $. Clearly P(N = 0) = 1 — fj, while, by conditioning on the time of the nth visit to /, we have that (N > a+l | N > n) = fj; form = 1, whence the answer is immediate. Now PON = 00) = 1—- yo P(N = a) which equals 1 if and only if fi; = fy; = 1 6 Fixit 4 jandletm = min{n : pjj(n) > O}. If Xp = i and X», = jf then there can be no intermediate visit to i (with probability one), since such a visit would contradict the minimality of m. 

304 

Problems 

Solutions 

[6.15.7j-{6.15.8] 

: 

Suppose Xo = /, and note that (1 — f;;)pjj (mt) < 1 — fyi, since if the chain visits 7 at time m and subsequently does not return to 7, then no return to i takes place at all. However fj; = 1 if? is persistent, so that fj; = 1. 

7. (a) We may take § = {0, 1, 2, ...}. Note that gj; (2) > 0, and 

**==> picture [368 x 83] intentionally omitted <==**

**==> picture [367 x 64] intentionally omitted <==**

## (x) 

is evident when x = 1 since both sides are gj; (1). Suppose it is truc for n = m where m > 1. Now \ Giim+ Y= So beep. AA, \ RkI so that \ « Shim += S° gy lman), tf #5, *i kikZj 

which cquals g;;(# + 1) as required. (b) Sum (+) over # to obtain that 

(4) 

**==> picture [93 x 20] intentionally omitted <==**

where p;{/) is the mean number of visits to i between two visits to j; we have used the fact that yn gij{n) = 1, since the chain is persistent (sce Problem (6.15.6)). It follows that x; = xgp; (0) for all 7, and therefore x is unique up to a multiplicative constant. (c) The claim is trivial when é = /, and we assume therefore that? # j. Let N;(/) be the number of visits to i before reaching j for the first time, and write P, and E; for probability and expectation conditional on Xg = &. Cleariy, P)(N; (7) =r) = hy 1 — hy)? for r > 1, whence 

**==> picture [175 x 22] intentionally omitted <==**

The claim follows by (+). 

8. (a) If such a Markov chain exists, then 

**==> picture [110 x 27] intentionally omitted <==**

305 

[6.15.9]-[6.15.9] Solutions 

Markov chains 

where f; is the probability that the first return of X to its persistent starting point s takes place at time i. Certainly ug = 1. Conversely, suppose # is a renewal sequence with respect to the collection (fy, 7 m > 1). Let X be a Markov chain on the state space § = {0, 1, 2,...} with transition matrix PYjo {PTLear Ri **ei** 42|T Ta **e** it) ifjiff =O,=F+, where 7 is a random variabic having mass function fy, = 2(7 = m). With Xp = 0, the chance that the first return to 0 takes piace at time 7m is P(X = 0, n—II **l** Xi # 0| Xo = 0) = POlP12°°' Pn.2.n-1Pn-1,0 al A - _f{i- G(n +1) Ul Gui+1) Ga) J G® = Gn) — Gn +1) = fr 

where G(m) = P(T > m) = 3S, fn. Now vn = P(Xn = 0| Xp = 0) satisfies 

**==> picture [166 x 27] intentionally omitted <==**

whence vy, = uy, for ail n. (b) Let X and Y be the two Markoy chains which are associated (respectively) with w and v in the above scnse. We shall assume that X and Y are independent. The product (uty 1 2 > 1) is now the renewal sequence associated with the bivariate Markov chain (Xz, ¥,). 9. Of the first 2a steps, ict there be i rightwards, / upwards, and k inwards. Now X2, = 6 if and only if there are also i leftwards, ; downwards, and k outwards. The number of such possible combinations is (22)!/{(@! j1&!)7}, and each such combination has probability (byrGi-6 — ". The first equality follows, and the second is immediate. Now 

**==> picture [112 x 29] intentionally omitted <==**

**==> picture [368 x 85] intentionally omitted <==**

Furthermore the summation in (*) equals 1, since the summand is the probability that, in allocating 2 bails randomly to three urns, the urns contain respectively i, 7, and & balls. It follows that 

**==> picture [116 x 44] intentionally omitted <==**

Problems 

Solutions [6.15.10J-[6.15.13] 

3 which, by an application of Stirling’s formala, is no bigger than Cn 7 for some constant C. Hence S, P(k2, = 8) < oc, so that the origin is transient. 

19. No. The line of ancestors of any celi-state is a random walk in three dimensions. The difference between two such lines of ancestors is also a type of random walk, which in three dimensions is transient. 

11. There are one or two absorbing states according as whether one or both of & and § equal zero. If af # 0, the chain is irreducible and persistent. It is periodic if and only if a = 6 = 1, in which case it has period 2. If0< a@B < | then (arate)a+p e+ is the stationary distribution. There are various ways of calculating P”; sec Exercise (6.3.3) for example. In this case the answer is piven by (a+ QB)P" =(1—a— NYBy" ( \-e* eGpITMe a) proof by by induction. Henec (a + BP" — Boa usin Ba — OC. 

proof by by induction. Henec 

**==> picture [364 x 116] intentionally omitted <==**

for 0 <7 = N. This process is a birth-death process in discrete time, and by Exercise (6.5.1) is reversible in equilibrium. Its stationary distribution satisfies the detailed balance equation 7; pj; .) = 2 Tj pi~); ford <i < N, whence 7; = mo(") for0 <i <.N, where 

**==> picture [102 x 31] intentionally omitted <==**

13. (a) The chain X is irreducible; all states are therefore of the same type. The state 0 is aperiodic, and so therefore is every other state. Suppose that Xq = Q, and let T be the time of the first return to 0. Then F(T > nj) = aga) --:ay—, = by for2 = 1, so that 0 is persistent if and only if b, -> 0 as Ho-> OO. (b) The mean of 7 is oO oO ET} = $2 MT >a) = So bn. n=? n=O 

307 

[6.15,14]-16.15.14] Solutions 

Markov chains 

The stationary distribution w satisfies 

**==> picture [192 x 27] intentionally omitted <==**

Hence 7, = 7oby and mp — ee, by if this sum is finite. {c) Suppose a; has the stated form fori > 7. Then 

**==> picture [136 x 29] intentionally omitted <==**

**==> picture [368 x 145] intentionally omitted <==**

**==> picture [295 x 64] intentionally omitted <==**

Therefore $7, by) = 90, and the chain is null. 14. Using the Chapman-—-Kolmogorov equations, 

**==> picture [368 x 135] intentionally omitted <==**

asi { 0, since x /log(] — x) -+ —lasx | 0. 

308 

Problems 

Solutions [6.15.15]-[6.15.16] 

15. Leté and j be distinct states, and suppose that p;;() > 0 for some z. Now 

**==> picture [97 x 27] intentionally omitted <==**

implying that (G");; > O for some #, which is to say that 

(*) Bik) Bkyky Sky,f #9 

for some sequence ky, 49,..., k_ of states. 

Suppose conversely that (x) hoids for some sequence of states, and choose the minimal such value ofwn. Then i,k,,&2,...,4,, 7 are distinct states, since otherwise # is not minimal. It follows that (G");; > 0, while (G™");; = 0 for 0 < m <n. Therefore pAQ “1 =" >keni! HG),; 

is strictly positive for all sufficiently small positive values of ¢. Therefore ¢ communicates with /. 16. (a) Suppose X is reversibic, and leti and j be distinct states. Now P(X) =i, X0) = 7) = P(X) =, X(0) = §), which is to say that x; p;;(¢) = 2; pj;(t). Divide by ¢ and take the limit as ¢ | 0 to obtain that Hi Rij = Mj RjiSuppose now that the chain is uniform, and X (0) has distribution x. Ift > 0, then PRO =f) = So mpy( = 7, i 

so that X (rf) has distribution w also. Now iet ¢ < 0, and suppose that X(f) has distribution yz. The distribution of X(s) fors > Ois zPy.., = 2, a polynomial identity in the variable 5 — ¢, valid for all § = 0. Such an identity must be valid for all s, and particularly for s = ¢, implying that zp = x. Suppose in addition that 2; 9;; = =jg;i for alli, j. For amy sequence k, ko, ..., ky of states, 

Ty Si,ky Sky ko Bhp = Sky i Tky &k1 ko Bhp SS Sky i 8k ky “Biky Ty - Sum this expression over all sequences k,, &3,...,k» of length », to obtain mG)y = 2G hy, 2 =O. It follows, by the fact that P; = ef©, that mpyjt)=™ = = >~ =e (Gy =a; >> =e (Ge = 75 Py) mal) m=O for alli, j,¢. Forty <i#9 <--> < fy, 

- P(X 61) = i1, X() = ia, ..-s Xn) = in) = Ry Piyip2 -— 11) + Pig) i Gn — fn-1) = Piz. 2 — Ni Pini 3 — t2) + Pi in Gn — ne - = Piy,i fa — 81) + Bini Ue — te), = P(¥ (1) =, ¥) = in... Yn) = in), 

309 

[6.15.17]-[6.15.19] Solutions 

Markov chains 

giving that the chain is reversible. (b) Let § = {1,2} and 

**==> picture [90 x 71] intentionally omitted <==**

where af > 0. The chain is uniform with stationary distribution 

and therefore 7) 12 = 7271. (c) Let X be a birth-deuth process with birth rates 4; and death rates j4;. The stationary distribution ¥ satisfies 

Wit — Toto =O, Aer Mar — WeAg = RAR — We-1Ag—) fork = 1. Therefore mp414¢41 = weg for k > O, the conditions for reversibility. 17. Consider the continuous-time chain with generator 

**==> picture [75 x 23] intentionally omitted <==**

Tt is a standard calculation (Exercise (6.9.1)) that the associated semigroup satisfies 

ia * +y)P,={ (Mi+ AG)pho BUB+ - yh) i) where h(t) = e647) Now P, = P if and only if py + BA(1l) = 6 + yaC) = af + y), which is to say that 8 = y = — 4 log(2a@ — 1}, a solution which requires that a > 7 18. The forward equations for py (f) = PCX@) = a) are 

Pot) = up — Apo, Pat) =Apn1—Q+nwpn teat Deng, 221. 

In the usual way, 

**==> picture [105 x 20] intentionally omitted <==**

with boundary condition G(s, 0) = s!. The characteristics are given by 

> dt = -°_d = _*dG — Bis- TD AG- HG and therefore G = e?—)) ¢ ((s—1)e 4), for some function f , determined by the boundary condition to satisfy e?SD (gs — 1) = s?. The claim follows. Ast — 00, G(s, ft) > ef &— 1) the gencrating function of the Poisson distribution, parameter ,. 19. (a) The forward equations are 

**==> picture [213 x 44] intentionally omitted <==**

310 

Problems 

Solutions [6.15.20]-[6.15.20] 

Assume 4{s} =f ands < sf. In the usual way, 

**==> picture [264 x 87] intentionally omitted <==**

**==> picture [162 x 23] intentionally omitted <==**

whence p;;(¢} is found to be the probability that A= j; — ¢ where A has the Poisson distribution with parameter fi Au) du. The backward equations are fe ay Pus 1) = As) p41, 76.0 — AG) pis. OF 

using the fact that pj+1,;(t) = p;,;-1(¢), we are led to 

**==> picture [87 x 20] intentionally omitted <==**

**==> picture [272 x 134] intentionally omitted <==**

which is finite if and only ifc¢ > 1. 20. Lets > 0. Each offer has probability 1 — F(s) of exceeding s, and therefore the first offer exceeding s is the Mth offer overall, where P(M = m) = Fesy"— 11 — F(s)], mt > 1. Conditional on {Af = m)}, the value of X yz is independent of the values of X17, X2,..., Xag—1, with P(X1 men> \Maom = mS =-1T_TF)— FM ges5 =" ’ 

and X|,X2,..-,Xag.-1 have shared (conditional) distribution function 

**==> picture [128 x 21] intentionally omitted <==**

311 

(6.15.21]-[6.15.21] Solutions 

Markey chains 

4 

For any event &# defined in terms of ¥), Xz,..., Xag_), we have that 

**==> picture [261 x 105] intentionally omitted <==**

where we have used the fact that F(Xyy > «| Af = #1) is independent of mm. It follows that the first record value exceeding s is independent of all record values not exceeding s. By a similar argument (or an itcration of the above) all record values exceeding s are independent of all record values not execeding s. The chance of a record value in (s,s + 4] is 

Pigs Sil < KyTee< y= =F(s 1—+h}Fis)— Fis) Ft1 SiskFe 1°of}, A very similar argument works for the runners-up. Let X yy,, ag,,.-. be the values, in order, of offers cxcecding s. It may be secn that this sequence is independent of the sequence of offers not exceeding s, whence it follows that the sequence of runners-up is a non-homogencous Poisson process, There is a runner-up in (s, s + 4] if (neglecting terms of order o(/)) the first offer exceeding sis larger than s + 4, and the second is in (s,s + 4]. The probability of this is ( 1—1— F(s+A)F{s) )( Fis 1+h)— Fis) — F(s) + off) 1 fidkFey 7 

21. Let F(x) = PUN* (2) = x), and let A be the event that 4 has a arrival during (f,¢ +4). Then Fyn (4) = AAP(N*@ +h) <x | A) + (1 — AA) FX) + Off) 

where 

**==> picture [278 x 74] intentionally omitted <==**

**==> picture [81 x 20] intentionally omitted <==**

an equation which may be solved subject to @9(@) = | to obtain ¢, (4) = et @@)—1), Alternatively, using conditional expectation, $1 (8) = E{E(e" © | ney)}} = E{9@)%} 

where A(t} is Poisson with parameter Ai. 

312 

Problems 

Solutions [6.15.22]-[6.15.25] 

22. We have that 

whence E(N(z)) = 3 (Ay + A)t and var(N(t)) = 4(Ay + Ag) + FA — Ap)?2?. 23. Conditional on {X(t} = i}, the next arrival in the birth process takes place ut rate Aé. 24. The forward cquations for py (tf) = P(X (t) = n) are 

**==> picture [223 x 22] intentionally omitted <==**

with the convention that p_;(t) = 0. Multiply by s” and sum to deduce that 

**==> picture [164 x 21] intentionally omitted <==**

as required. Differentiate with respect to s and take the limit as s ¢ 1. If E(X (t)*) < 00, then 

**==> picture [104 x 24] intentionally omitted <==**

satisfies (1 + jer}m'(t) = 1 + am(t) subject to m(0) = 7. Solving this in the usual way, we obtain mey=F+04 ple. Differentiate again to find that 

nit) = E(X (t)(X (t) _ 1)) = |eG s==l satisfies (1 + yat)n’(t) = 2(m(t) + um(t) + un(t)) subject to n(0) = / (f — 1). The solution is a) =10 - 1) +20 ede t+ (ted tye t ple’. The variance of X(t) is n(t) + m(t) — m(t)*. 25. (a) Condition on the value of the first step: 

**==> picture [193 x 23] intentionally omitted <==**

as required. Set x; = nj41 — 9; to obtain Ajx; = jejx;~-1 forj > 1, so that 

**==> picture [367 x 108] intentionally omitted <==**

313 

[6.15.26]-[6.15.28] Solutions 

Markov chains 

(b) By conditioning on the first step, the probability n;, of visiting 0 having started from j, satisfies 

> [Denti][t][i?nyj-1] ny =[G+] , P+G+? Hence, (j + 1)7(nj44 — 9) = J? j — ny—1), giving G + 1741 — ny) = 11 — no. Therefore, J—yjyyyn+ =O= ( - ™ deep: —] ~, ~(1l-(l—mgx1_2 as jfj — 90. By Exercise (6.3.6), we seek the minimal non-negative solution, which is achieved when 7, = 1 — (6/n*). 26. We may suppose that ¥(0) = 0. Let 7, = inf{t : X(t) = »}. Suppose 7, = T, and let Y¥ = 7,41 — T. Condition on all possible occurrences during the interval (7, T + 4) to find that E(¥) = Ayh)a + waht + EY’) + (1 — Anh — wah)(A + E(Y) + off), where Y° is the mean time which elapses before reaching n + 1 from — 1. Set #tz = E(T,4) — Tr) to obtain that My = Bah(mty,—1 + My) + my + Afl — (An + Bn) tn} + Off). Divide by 4 and take the limit as # | 0 to find that A,m, = 1+ pyanty—|,n = 1. Therefore 1 itn 1 Ln Mndy--1°*' M1 masa tg el ha | Madnad |) Apdpci AQ since mp = do The process is dishonest if yo fly < 00, since in this casc Tag = lim F, has finite mean, so that P(Jog < 90) = 1. On the other hand, the process grows no faster than a birth process with hirth rates 4;, which is honest if $792.5 1/4n = co. Cun you find a better condition? 27. We know that, conditional on X(@) = J, X(¢} has generating function Gis, = Ars)Ard] — +ss\i ; atd —s)41 so that WT <x| XO =F) =PX@) =0| XQ =) =G0,x) = {—AK i . Ax +] It follows that, in the limit as x — oc, ea i IMT AX AX (f <x)= — | XM =H=G aaa 1. <x) » sn) (XO) =D ro (75) > el!ForastheI +final90.part, the required probability is {xf /(i + DB} = 414 @P| !, which tends to 28. Let ¥ be an immigration—death process without disasters, with ¥ (0) = GO. We have from Problem (6.15.18) that ¥ (2) has gencrating function G(s, t) = exp{a(s — 1). — e~#*}} where p = Af. As scen carlier, and as casily verified by taking the limit as t > oc, ¥ has a stationary distribution, 

314 

Solutions [6.15,29]-[6,15,31] 

## Problems 

From the process ¥ we may generate the process X in the following way. At the epoch of each disaster, we paint every member of the population grey. At any given time, the unpainted individuals constitute X, and the aggregate population constitutes ¥. When constructed in this way, it is the case that Y(t} =< X(f}, so that ¥ is a Markov chain which is dominated by a chain having a stationary distribution. It follows that X has a stationary distribution w (the state 0 is persistent for X, and therefore persistent for ¥ also). Suppose X is in equilibrium. The times of disasters form a Poisson process with intensity 5. At any given time ¢, the elapsed time 7 since the Jast disaster is exponentially distributed with parameter é. Atthe time of this disuster, the value of X (¢) is reduced to 0 whatever its previous value. It follows by averaging over the value of T that the gencrating function H(s) = 37925 5" of X (f) is given by 

**==> picture [338 x 81] intentionally omitted <==**

**----- Start of picture text -----**<br>
His} = [i)avede’ Gis, w}du = a—eP5 & ns—1y|3)fl xyt6/u)-1,-p(6-1Git) “lL e-pls— Dx gy<br>by the substitution x = e #*. The mean of X (¥} is<br>H'(1) -|0Ox be"E(Y (u)) du =9ox sepl —e M4) du = b+PB =,b+px<br>**----- End of picture text -----**<br>


29, Let G{|B|, 5) be the generating function of X(#). If BNC = 2, then X(BUC) = X(B)4+X(C), so that Gia + 8,5) = G(a, s}G(f, s) for |s| = l, a, 8 > 0. The only solutions to this equation which are monotone in @ are of the form Ga, 5) = e**) for |s| < 1, and fer some function A(s}. Now any interval may he divided into # equal sub-intervals, and therefore G(a, s} is the generating function of an infinitely divisible distribution. Using the result of Problem (5.12.13b), A(s) may be written in the form As} = (A(s) — 1A for some A and some probability generating function A{s) = 3 ajs'. We new use (ii): if |B] = &, P(X(B) = 1) _[1a][e**@orD] P(X(B)=1) — adaye**(eo~D asa@ | 0. Therefore ag + aj = 1, and hence A(s) = ag + (1 — ag)s, and X(B) has a Poisson distribution with parameter proportional to | 8]. 30. (a) Let Mz, 5) be the number of[points][of][ the][resulting][process][on] Ry[lying][in][the][interval][(7,][3].] Since disjoint intervals correspond to disjoint annuli of the plane, the process M has independent increments in the sense that M(r,,5,), 4 (ro,52),...,. 44 (ra, sn) arc independent whenever r; < S| <9 <-+-+ < fy < S,. Furthermore,forr <s andé& = 0, P(M(r,s) =k) = P(N has & points in the corresponding annulus) = areRh sore_ pyle tes} {b} We have similarly that ICR) SX) = PCN has least & points in circle of radius x) = s>oo eeeA 2yr Ax? rok r 

and the claim follows by differentiating, and utilizing the successive cancellation. 31. The number X (5) of points within the sphere with volume S and centre at the origin has the Poisson distribution with parameter 4S. Hence P(X (5) = 0) = eS, implying that the volume ¥ of the largest such empty ball has the exponential distribution with parameter 4. 

315 

[6.15,32]-[6.15.33] Solutions 

Markoy chains 

It follows that P(R > r) = P(V > er") = ete?” for yp > 0, where c is the volume of the unit ball inn dimensions. Therefore 

fR(r) =Aner™ ee r>0. Finally, E(R} = Jor e*¢r" dy and we set v = Aer”, 32. The time between the &th and (& + 1)th infection has mean ie whence 

Now 

**==> picture [262 x 120] intentionally omitted <==**

Tt may be shown with more work (as in the solution to Problem (5.12,34)) that the moment generating function of A(N + 1)T — 2log N converges as N — oc, the limit being {T(1 — a)}?. 33. (a) The forward equations for py, (t) = P(V(t) = n+ 4) are Pi(t) = (2 + Dpngi(t) — Qn + Vpalt)+npp-1), 2 = 0, with the convention that p_ (t} = 0. It follows as usual that aGsaG aG 39G — = — —-[2—+G —+sG ar as (2530 + )+( as 56) as required. The general solution is 

**==> picture [328 x 81] intentionally omitted <==**

**==> picture [340 x 139] intentionally omitted <==**

Problems 

Solutions [6.15.34)-[6.15.35] 

if |s| < 1, where a, = $77_1/ “1 as required. {c) The mean velocity at time 7 is l rn ac | aan 1 2° ais 2 (3, 2) neo (2,1) ao (0, 1) zit. (1,1) (1,3) (3, 1) (1, 9) sio7c7 (1,2) 7 (2, 3) “>> 34. It is clear that ¥ is a Markov chain, and its possible transitions are illustrated in the above diagram. Let.x and y be the probabilities of ever reaching (1, 1) from (1, 2} and (2, 1), respectively. By conditioning on the first step and using the translational symmetry, we sec that x = 5 y+ ix? and y = 5 + xy. Hence x3 — 4x” +.4x — 1 =O, an equation with roots x = 1, 4G + 4/5). Since * is 4 probability, it must be that citherx = lorx = 13 — 4/5), with the corresponding values of y= land y= 545 - 1). Starting from any state to the right of (1, 1) in the above diagram, we see by recursion that the chance of ever visiting (1, 1) is of the form x% y” for some non-negative integers a, 8. The minimal non-negative solution is therefore achieved when x = 3G — 4/5) and y= Lis — 1). Since x < 1, the chain is transient. 

35. We write A, 1, 2, 3, 4, 5 for the vertices of the hexagon in clockwise order. Let 7; = min{n > 1: X, =i}and P;() = PC | Xp =7). (a) By symmetry, the probabilities p; = P; (Ta < Tc) satisfy PA=4PL. plL=43ttp2 pr=4Pit4ps. P3s= ¥ZP2 whence pa = +7. (b) By Exercise (6.4.6), the stationary distribution is zc = 7 r= n fori # C, whence pa = m,! = 8. (c) By the argument leading to Lemma (6.4.5), this equals zanc = 2. (d) We condition on the event E = {T, < Te} asin the solution to Exercise (6.2.7). The probabilities 6; = P;(£) satisty b=—1,1a+402, bg =i4b t+ abs,1 by —2= Fb, 

317 

[6.15.36}-[6.15.37] Solutions 

Markov chains 

yielding 6) = “e b2 = , b= 5. The transition probabilitics conditional on E are now found by equations of the form _ 12 = ==Potf)pi2Py(E) 3b)2 I7 and similarly t2] = g, 723 = 2, 32 = i. TA = g. Hence, with the obvious notation, Hon =14 gent Susa, waa=l tera, wa =14 4y2<, givingsas #4)4 —_= 10“7 , and the required: answeris1+pyqa: a _=1+-—7=-.10 _ 17 36. (a) We have that B(m — i)? ai +1)? Piitl = Tee, Pi+li= a Look for a solution to the detailed balance equations B(m —i)? ai + 1)* rr ae oe 

to find the stationary distribution 

m ; “fm ° i. aj = (" (B/a)'no, where m= i=0>> ¢ (Bia) > (b) In this case, B(m — 1) ati + 1) Pitt =~ Pi = m m Look for a solution to the detailed balance equations 

**==> picture [348 x 246] intentionally omitted <==**

318 

Problems 

Solutions [6.15.38]-[6.15.41] 

**==> picture [367 x 126] intentionally omitted <==**

39. This may be donc in a varicty of ways, by breaking up the disinbution of a typical displacement and using the superposition theorem (6.13.5), by the colouring theorem (6.13.14), or by Rényi’s theorem (6.13.17) as follows. Let B be a closed bounded region of R?. We colour a point of [i atx € Re black with probability F(x + X € B), where X is atypical displacement. By the colouring theorem, the number of black points has a Poisson distribution with parameter [me A+ x B)dx= 2 |yer dy |xen? P{X € dy —x) =ayes ay |ver? P(X e dv) =4|B, by the change of variables ¥ = y ~ x. Therefore the probability that no displaced point lies in B is e418! and the claim follows by Rényi’s theorem. 

49, Conditional on the number A(s) of points originally in the interval (0, s), the positions of these peints are jointly distributed as uniform random variables, so the mean number of these points which lie in (ox, @) after the perturbation satisfics as fOoLy 5“PX1 tu <aydu rf0te 4 Fy{a—ujdu = 2(Ri} ass — 09, where X is atypical displacement. Likewise, #(LR} = ASoou — Fy(a + 3|du. Equality is valid if and only if oo a |a Fe — Fxyidv= |oO Fy(vjdu, 

which is equivalent toa = E(X), by Exercise (4.3.5). The last part follows immediately on setting X- = V;t, where V, is the velocity of the rth car. 

41, Conditional on the number 4 (¢) of arrivals by time ¢, the arnval times of these ants are distributed as independent random variables with the uniform distribution, Let U/ be a typical arrival time, so that {/ is uniformly distributed on (0,9, The arriving ant is in the pantry at time f with probubility nw = P(t} +X > 2), or in the sink with probability 6 = P(U) + X <«t < U4 X + Y), or departed with probability 1 — » — 2. Thus, 

=E{(rxt+ py tl—m— pO?) = MO DeMO-D, Thus A(r) and B(f) are independent Poisson-distributed random variables. [f the ants arrive in pairs and then separate, E(x4@ y8O) | N(t}) = (7x? + 2npxy + p*y? +2ynx + 2yey + pO 

319 

[6.15.42]-[6.15.45] Solutions 

Markov chains 

where 

y = 1—24 — p. Hence, 

**==> picture [179 x 13] intentionally omitted <==**

whence Aff) and &{) are nor independent in this case. 

42, The sequence {¥,} gencrates a Poisson process N{#) = max{x : Sy = t}. The statement that Sp =? is equivalent to saying that there aren — 1 arrivals in (0, f), and in addition an arrival at t. By Theorem (6.12.7) or Theorem (6.13.11), the first 2 — 1 arrival times have the required distribution. Part (b) follows similarly, on noting that f,j(w} depends on u = (#4), 43, ..., #,) only through the constraints on the u,. 43. Let ¥ be a Markov chain independent of X, having the same transition matrix and such that Yo has the stationary distribution a. Let T = min{fa > 1: X, = ¥,} and suppose Xg = /. As in the proof of Theorem (6.4.17), lpij (2) — aj| = Smk (pij (A) — pay) < Sok nyP(T > n) = PT > 2). Now, P(T>rt41|PF>r)<l—e* torr =O, where €« = minj;{pj;} > 0. The claim follows with A = 1 — e, 44, Let 2, (nm) be the indicator function of a visit to & at time n, so that EC, (ny) = P(X, = k) = api), say. By Problem (6.15.43), |ag(t) -74| < A”. Now, = (|v14 =n 2 =321 paen—lr=-0 =) 3 1 = = SO SCE(G@) — a Om) — )}ae F cy 

Lets = min{m,r}andt = |m — r|. The last summation equals 

1 ne SoS faj ts) pig(t) — ai (r)ni — a; (mya; + n} } r mm = 1 IY fe) — xp) — a) + 7i(piO) — 8) n F Ht + ri laj(8) — 1) — mAlai(r) — m;) — H:(a;(m) — x} l < ae Fi F weLO aif ais 4ai +a) An s-7n 30 asin —* 00, where 0 < A < oc. For the last pari, use the fact that ar, f(¥r) = Myes FV (4). The result is obtained by Minkowski’s inequality (Problem (4.14.27b)) and the first part. 45. We have by the Markov properiy that f(X,41 | Xn.Xp—-1...+Xo) = f(Xnai | Xa), whence E(log F(Xn41 | Xn, Xp-1,.-. , 49) | Xn. tees Xo) = E(log ftXa+ | Xn) | Xn). 320 

Solutions [6.15.46]-{6.15.48] 

## Problems 

Taking the expectation of each side gives the result. Furthermore, 

## H(Xn41 

| Xn) = — (nis log pig Xn = 2). ij 

Now % has a unique stationary distribution 4, so that P(X, = §) — 7; as a —+ co. The state space is finite, and the claim follows. 46. Let T = inf{¢ : Xy = ¥;}. Since X and ¥ are persistent, and since cach process moves by distance | at continuously distributed times, it is the case that F(T < oo) = 1. We define 

Y, iff >T, 

noting that the processes X and Z have the same distributions. (a) By the above remarks, 

- P(X, = k) — POY: = &)| = IP(Z, = 1) — PLY; = 8) <|P(Z, =k, T<)+P(Z, =k, T>)-PO% =k, TN -MY Hk TH = P(X; =k, Te o+Py =k, T >. 

We sum over & € A, and lett -> 0. tb} We have in this case that 2; < ¥; for all ¢. The claim follows from the fact that X and Z are processes with the same distributions. 

47, We reformulate the problem in the following way. Suppose there are two containers, W and N, containing # particles in all. During the time interval (¢, ¢ + df}, any parlicle in W moves to ¥ with probability jdt + o(dt), and any particle in VW moves to W with probability Adt +o(dt). The particles move independently of one ancther. The number Z (f) of particles in W has the same rules of evolution as the process X in the original problem. Now, Z(t) may be expressed as the sum of two independent random variables U and V, where U is bin(r, 6), V is bin@at — r, yp}, and @; is the probability that a particle starting in W is in W at time ¢, ¥ is the probability that a particle starting in N at 0 is in W att, By considering the two-state Markov chain of Exercise (6.9.1), & = ————_,,_A+ pe tHe # = —_——_,h— je Are AE At it and therefore 2%) — Bys¥ Eis”) = (56; 41 —s¥ Gye FH 1-5". Also, E(X (9) = rf) + (a — r) yy and var(X (1) = 76,1 — 4) + (2 — ry] — ;). In the limit as n — oo, the distribution of X (f} approaches the bin(n, A/(A + 42}} distribution. 

48. Solving the cquations 

## RQ = 4) + pate, %, = 422+ pono. Sox; =1, i 

- gives the first claim. We have that y = 5; (p; — q;);, and the formula for y follows, Considering the three walks in order, we have that: A. = 4 for each?, and ya = —2a < 0. B. Substitution in the férmula for yg gives the numerutor as 3{ —45a +o(a) ih which is negative for small a whereas the denominator is positive. 

321 

[6.15.49]-[6.15.51} Solutions 

Markov chains 

C. The transition probabilities are the averages of those for A and B, namely, po = 35 - a)+ 35 -ajy= i — a, and so on. The numerator in the formula for yc: equals 166 +o(1), which is positive for small a, 49. Callacar green if it satisfics the given condition. The chance that a grecn car arrives on the scence during the time interval (u, 4 +A) is AAP(V < x/(t — u)) foru < t. Therefore, the arrival process of green cars is an inhomogeneous Poisson process with rate function Au) = { 0AP(V <xf(t— u)) **i** tufu>t.<f, Hence the required number has the Poisson distribution with mean 

**==> picture [276 x 48] intentionally omitted <==**

$0. The answer is the probability of exactly onc arrival in the interval (s, #), which equals g(s} = Mt — sje AE), By differentiation, g has its maximum at 5 = max{0,¢ — A7}}, and a(S) = e7} when t > a7! 

51. We measure money in millions and time in hours. The number of available houses has the Poisson distribution with parameter 301, whence the number A of affordable houses has the Poisson distribution with parameter 7 +304 = 5A (cf. Exercise (3.5.2)). Since cach viewing time T has moment generating function E(e®?) — (e28 - e")/6, the answer is Ga (ze?)) = exp{5ace*? — e — @)/@}. 

322 

## Convergence[of][ random][variables] * 

## 7.1 Solutions. Introduction 

1. (a) El(cX)"| = lel’ - {Xl}. (b) This is Minkowski’s inequality. (c) Lete > 0. Certainly |X| = fe where /, is the indicator function of the event {|X| > e€}. Hence E|X"| > EjfZ| = P(|X| > e), implying that P(|X| > €) = 0 for alle > 0. The converse is trivial. 2 (a) E({aX + bY}Z) = a@E(XZ) 4+ bE(¥Z). (b} EQX + ¥}*) + EQX — ¥}*) = 2E(X*) + 2E(¥?). (c) Clearly E {>i=ln xi} 2 = $7i=]a B(x?) +25" i<j EK X;). 3. Let f(a) = ze, a(u) = 0, kw} = —ie, for all. Then de Cf,[2)][ +][d(g,h}][=][O][whereas] de(f,h) = 1. 

4, Either argue directly, or as follows. With any distribution function F, we may associate a graph F obtained by adding to the graph of F vertical line segments connecting the two endpoints at each discontinuity of F. By drawing a picture, you may sce that 2d (F, G) cquals the maximum distance between F and G measured along lines of slope —1. It is now clear that d(F,G} = Oif and only if F = G, and that d(F, G) = dG, F). Finally, by the triangle incquality for real numbers, we have that d(F, H) < d(F,G)+ da(G, H). 

5. Take X to be any random variable satisfying E(X*) = oo, and define X, = X for all a. 

## 7.2 Solutions. Modes of convergence 

1, (a) By Minkowski’s inequality, 

{EIX™|}'" < {EX — XV )E + CXR letn — oc to obtain lim infy—9 E|X/)| = E|X*|. By another application of Minkowski’s inequality, {BIXzI} < {EUXn — XVD} + {EXE whencelim sup,,_,, Z|X}| < E[X"]. 

323 

[7.2.2]-[7.2.4] Solutions 

Convergence of random variables 

{b} We have that 

[E(Xn) — E(X)| = |E(Xn — X)| © E|Xy — X| > 0 as” —> oo. The converse is clearly false. If each Xp takes the values +1, each with probability i, then E(X,} = G, but E|X,, — 0] = 1. (c) By part (a), B(X2) —> E(X7), Now Xn + X by Theorem (7.2.3), and therefore Z(X,)} > E(X)} by part (b). Therefore var(X,,} = E(x?) — E(Xn)? > var(X). 2. Assume that X, ass X. Since |X,| < Z for all nv, it is the case that |X| < 2 as. Therefore Zn = |Xpn — X| satisfics Z, < 2Z a.s. In addition, ife > 0, ElZnl =E (Znt{zq<e}) +E (Znitz,>e}) < €+2R (Zliz,>eh)- 

Asn — oo, P¢|Z,| > €} —» 0, and therefore the last term tends to 0; to see this, use the fact that E(Z) < oc, together with the result of Exercise (5.6.5}. Now let e | 0 to obtain that E|Z,| —> 0 as no oO. 3. We have that ¥ —n—! < X, < X, so that E(X,) -> E(X), and similarly 2{¥n) -> HCY). By the independence of X,, and Fp, 

R(Xn Ya) = ECXn En) > ECE), Finally, (X —a~(¥ —n7!) < Xa¥, < XY, and 2{(xn=|1 (yn“)}1 = E(X¥) — POFFOE(X) n4+ E(¥ 5n1 > E(XY) asa > oo, so that H(X,¥,} — ECXY). 4. Let F,, Fy, ... be distribution functions. As in Section 5.9, we write F, — F if Fy(x) > Fix) for all x at which F is continuous. We are required to prove that 7, + F ifand only ifd( Fy), 7) > 0. Suppose that d(F,, F) -» 0. Then, fore > 0, there exists WM such that 

P(x —€)—€< Fa(s) < Fo +e) +¢ for all x. 

Take the limits as an -—+ oc and ¢ -» 0 in that order, to find that F(x) —» F(x) whenever F is continuous atx. Suppose that F, + F. Leté > 0, and find real numbers a = x1 < 43 <--- < xy = 6, each being points of continuity of F, such that a) F;(a} < € foralli, F{p) > 1 —e, (i) |aj.7 —¥:|< ¢€forl<i<n. In order to pick @ such that F;fa) < ¢ for all i, first choose a’ such that F(a) < 3€ and F is continuous at a’, then find Mf such that |,(a’)— F(a’}| < de form > M, and Jastly find a continuity pointa ofF such thata < a‘ and Fy,(a) < ¢ for | <m < M. Thete are finitely many points x;, and therefore there exists N such that |y,(a;) — F(x) < € for alli andm > N. Now, ifm > N and x; = x < xj41, Fm (*} = Fm tigi) < Foi) +e Fateyt+e, 

and similarly 

F(x) = Fin (Qi) > F(aj)—€ > Fix —€)—€. Similar inequalities hold ifx < @ orx > >, and it follows that d(/®,, F} < ¢ ifm > N. Therefore d( Fim, F) > Oasm — oc. 

324 

Modes of convergence 

Solutions = [7.2.5]-[7.2.7] 

5. {a) Suppose c > 0 and pick @ such that 0 < 4 < c. Find N such that P{|¥, — ¢| > 6) < 4 for n> N. Now, forx > 0, P(Xn¥n <x) <P(Xn¥n < x, [Yn —c] <6) 4+ P(|¥n —cl > 6) <P (x, <-ne5) +6, and similarly x P(Xn¥n > x) <P(Xn¥n > x, |¥n —€] <8) +4 <P (x > =)a +4. Taking the limits as n -> oo and é | 0, we find that F(X,Y, <x} — PX < x/e) if x/e is a point of continuity of the distribution function of X. A similar argument holds if x < 0, and we conclude that XnYn Y. eX ife > 0. Noextra difficulty arises if ¢ < 0, and the case ¢ = Q is similar. For the second part, it suffices to prove that ¥,_ a col af ¥, = ¢ (# 0). This is immediate from the fact that lyr! —e || < €fflel(e] — 2} if [Fe —e| < € (< |el). (b} Let ¢ > 0. There exists A’ such that P(|Xa| > €) < €, P(Yn —F¥|> €) <e, ifn> N, and in addition P(|¥| > NV) < e€. By an elementary argument, g is uniformly continuous at points of the form (0, y} for |y| < 4. Therefore there exists 8 (> 0} sach that Ig y)- gO yl<e — if|x"| <8, ly’ -y] <8. P(lg(Xn, Ya) — 9, ¥)| > €) < PUXal > 6) + P(|¥n — ¥| > 8) + PUY| > N) < 3¢, fort > N. Therefore g(Xp, ¥q) - #(0, ¥) asin — 00. 6. The subsct A of the sample space &2 may be expressed thus: 

oo Og oo A=()U f)tkntm— Xai < 1}, k=Ln=[m=1 a countable sequence of intersections and unions of events. For the last part, define 

. 

**==> picture [145 x 23] intentionally omitted <==**

The function X is #-measurable since A € F. 7. (al If X,la) > X(w) then egXy laa) > cX(w). (b} We have by Minkowski's inequulity that, as 2 3 00, E(lenXn —eX/") len|/E([Xn — x|") + len —e|"E|X"| > 0. 

(c) If c = 0, the claim is nearly obvious. Otherwise ¢ # 0, and we may assume that c > G. For 0 < € < c, there exists N such that |e, — c| < € whenever n > N. By the triangle inequality, lCnXn_ — OX| = |ep(Xn — X)| + [Cen — eX|, 50 that, fora > N, P(\cnXq —eX| > €) <PlepiXa — X| > Je) + P(len — el - |X| > 3) € € =< P| |X, — X| > —— Py [XxX a - ( n—* ea * ( |” Fic a) —> 0 asin —> 00. 

325 

[7.2.8]-[7.3.1] Solutions 

Convergence of random variables 

(d) A neat way is to use the Skorokhod representation (7.2.14). If X, 2» X, find random variables Y,, Y with the same distributions such that Y,, 35, y. Then Cn¥n AS, cY, so that cn ¥p, 5, cy, implying the same conclusion for the X’s, 8. If X isnotas. constant, there exist real numbers¢ and € such that0 < € < 4 and P(X < c) > 2e, P(X > c+¢€) > 2e. Since X, Ln X, there exists NV such that P(Xn <c)>e, P(Xn >ecte)>e, ifn Qn. Also, by the triangle inequality, |¥, — Xs| < |X,» — X|+|Xs5 — X|; therefore there exists M such that P(|X, — Xs| > €) < €? for r,s > M. Assume now that the X, are independent. Then, for r,s > max{M,N},r 4s, e? > P(|X- —Xs| > €) = P(X, <0, Xs >c +e) =X; < P(Xs > +0) > e’, 

a contradiction. 

9. Either use the fact (Exercise (4.12.3)) that convergence in total variation implies convergence in distnbution, together with Theorem (7.2.19), or argue directly thus. Since |u(-)| < K < 00, |B(u(Xn)) — E@U(X)) = »k u(k)(fa (k) — re < KClk fle) — f(| > 0. 

10. The partial sum Sp = $07) Xr is Poisson-distributed with parameter om = )7°"_, Ar. For fixed x, the event {S, < x} is decreasing in n, whence by Lemma (1.3.5), if o, > o < oc and x isa non-negative integer, (32%,~ <x) = lim PSn < +) = *e%g)Dir; ; r=1 j=0 Hence ifa < 20, pian X, converges to a Poisson random variable. On the other hand, if a, — 00, then e% S°*_gag/j! —> 0, giving that P(S772; X- > x) = 1 for all x, and therefore the sum diverges with probability 1, as required. 

## 7.3 Solutions. Some ancillary results 

1. {a) If |Xn — Xm| > € then cither |X, — X| > ze or |X — X| > 5é, so that P(|\Xn — Xml > €) < P(IXn — X| > ye) + P(|\Xm —X| > 3€) 30 

as n,m — oo, fore > 0. Conversely, suppose that {X,} is Cauchy convergent in probability. For each positive integer &, there exists ny such that 

**==> picture [181 x 15] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(|\Xn—Xml =2-*)<2* — forn,m> ng.<br>**----- End of picture text -----**<br>


The sequence (nz) may not be increasing, and we work instead with the sequence defined by N] = 71, Ney = max{Ny + 1, 41}. We have that DPX Nea —Xngl 2 2-*) < 00, k 

326 

Some ancillary results 

Solutions [7.3.2]-[7.3.3] 

whence, by the first Borcl-Cantelli lemma, a.s. only finitely many of the events {|X yj,41 XM) 2-*} occur. Therefore, the expression 

te 4 X=Xn, + Dean — XN) k=1 converecs absolutely on an event C having probability one. Define X(w) accordingly for w € C, and X(w) = 0 for @ ¢ C. We have, by the definition of X, that Xy/, =". X ask — oo. Finally, we ‘fill in the gaps’. As before, fore > 6, P(|Xn —X|>€) < P(|Xn —Xy,| > 5€) +P(IXy, —X| > 5) 30 asn,k — oo, where we arc using the assumption that {X,} is Cauchy convergent in probability. (b) Since Xy Ax , the sequence {X,} is Cauchy convergent in probability. Hence P(l¥n — Ym| > €) =P(|Xn —Xm|>€} 20 usn,m — ov, fore > 0. Therefore {Y,} is Cauchy convergent also, and the sequence converges in probubility to some limit ¥. Finally, X, 2 X and Fy A X, so that X and ¥ have the same distribution. 2. Since Ay C JP°_,, An, we have that be. 4] oO himsupP(A,)oe er) <~ limF A =FP| lim A = PiAp 1.0.3, A= 0e (U n) (im, U n) ae where we have used the continuity of P. Alternatively, apply Fatou’s lemma to the sequence Fag of indicator functions. 

3. (a) Suppose Xz, = 1, X2,2) = —1, form = 1. Then {S, = 01.0.) occurs if X, = —1, and not if X; = 1. The event is therefore not in the tail o-field of the X’s. (b) Here is a way. As usual, PS), = 0) = Z*)\(pd — py", so that DI PS2n =0) < 00 ifp #5, nn 

implying by the first Borel-Cantelli lemma that P(S, = 0 i.0.) = 0. ({c) Changing the values of any finite collection of the steps has no effect on / = liminf 7, and J = lim sup 7, since such changes are cxtinguished in the limit by the denominator ‘,/n’. Hence J and J are tail fanctions, and are measurable with respect to the tai] o-field. In particular, {f < —x}M{/ = x} lies in the o-field. 

Take x = 1, say. Then, PU) = —1) = PQs = 1) by symmetry; using Exercise (7.3.2) and the central limit theorem, 

PU > 1) > PtSp = /ni.0.) > limsupP(S, > Vn) = 1— O11) > 0, noo where P is the V(0, 1) distribution function. Since {/ > 1} is atail event of an independent sequence, it has probability either 0 or 1, and therefore PU =< —1) = PO = 1) = 1, and alsoP(/ < -1,/ = 1) = 1. That is, on an event having probability one, each visit of the walk to the left of —./n is followed by a visit of the walk to the right of /n, and vice versa. It follows that the walk visits 0 infinitely often, with probability one. 

327 

[7.3.4]-[7.3.8] Solutions 

Convergence of random variables 

4, Let A be exchangeable. Since A is defined in terms of the X;, it follows by a standard result of Ineasure theory that, foreach n, there exists anevent A, € o(X 1, X2,..., Xn), such that P(AA An) —> 0 as n —> co. We may express A» and A in the form An ={Kn€ Bn}, A={X€ B}, where X, = (X1, X2,..., X,), and B, and 8 are appropriate subsets of K” and R®. Let A, = {Xi € Bn}, A’ = {X’ € B}, where X), = (Xy41,Xn42,---,Xq_) and X’ = (Xy 41, Xn42,---, Xan. X1, X2,---, Xn, Xon41, X4n:2,...)Now P(An 7 AL} = P(An)P(Aj), by independence. Also, P(An) = P(A},), and therefore (x) P(An 1 AL) = P(An)? —> P(A)? asm > oc. 

By the exchangeability of A, we have that P(A A Aj) = P(A’ A A‘), which in tum equals P(A A Ag), using the fact that the X; are independent and identically distributed. Therefore, |P(An 9 Aj) — P(A)| < P(A A An) +P(AA AL) OO asn > ow. Combining this with (+), we obtain that P(A) = P(A)2, and hence P(A) equals 0 or 1. 

5. The value of S, does not depend on the order of the first steps, but only on their sum. If S, = 0 i.o., then 5, = 01.0. for all walks {S/} obtained from {S,,} by permutations of finitely many steps. 

6. Since f is continuous on a closed interval, it is bounded: | f(y)| < c for all y € (0, 1] for some c. Furthermore f is uniformly continuous on |0, 1), which is to say that, if e > 0, there exists 6 (> 0), such that | f(y) — f{z)| < € if |y — z| < 6. With this choice of €, 5, we have that |E(ZJ,4c)| < €, and |E(Zf,4)| < 2eP(A) < 2¢ - —5—x(1—x)nd 

by Chebyshov’s inequality. Therefore 

**==> picture [71 x 14] intentionally omitted <==**

which is less than 2¢ for values of # exceeding 2c/ (€82). 

7. If {X,} converges completely to X then, by the first Borel-Cantelli lemma, |X, — X| > € only finitely often with probability one, for alle > 0. This implies that X,, =*, X; sce Theorem (7.2.4c). Suppose conversely that {X,} is a sequence of independent variables which converges almost surcly to X. By Exercise (7.2.8), X is almost surely constant, and we may therefore supposc that Xn —> c where c € R. It follows that, fore > 0, only finitely many of the (independent) events {|Xn — | > €} occur, with probability one. Using the second Borel—Cantelli lemma, So P(Xn —cl>e)<o. i 

8. Of the various ways ofdoing this, here is one. We have that 

**==> picture [225 x 30] intentionally omitted <==**

**----- Start of picture text -----**<br>
n\ n fle c 1<br>l<i<jan faz] iI<br>**----- End of picture text -----**<br>


328 

Some ancillary results 

Solutions [7.3.9]-[7.3.12] 

Now x~! Sot Xi; 2, i, by the law of large numbers (5.10.2); hence n~! TX Bis a (use Theorem (7.2.4a)). It follows that ‘ca i X;)? = ur: to sce this, cither argue directly or use Problem (7.11.3). Now use Exercise (7.2.7) to find that (Gr)n l< 2p442 f=1 Arguing similarly, l * 7 P nin — 1) » ' 

and the result follows by the fact (Theorem (7.3.9) that the sum of these two expressions converges in probability to the sum of their limits. 

**==> picture [269 x 32] intentionally omitted <==**

By the Borel-Cantelli lemmas, the events A, = {[X,/logn > 1 +4 €} occur as. infinitely often for —] < ¢ <0, andas. only finitely often fore > 0. 10. (a) Mills’s ratio (Exercise (4.4.8) or Problem (4.14. 1¢)} informs us that 1 — ®(x) ~ x7! ix) as x — oc. Therefore, 

P(|X,|( " = f2loga(1 + €)})) ~ ——_-———____..fan logn(l ]+ ejn(l +6)? The sum over n of these terms converges if and only if ¢ > 0, and the Borel-Cantelli lemmas imply the claim. (b) This is an easy implication of the Borel-Cantelli lemmas. 

11. Let ¥ be uniformly distributed on the interval [—1, 1], and define X_ = Fy <(—1)"/ny. The distribution of X», approaches the Bernoulli distribution which takes the values +1 with equal probability 4. The median of X» is 1 ifm is even and —1 ifn is odd. 12. (i) We have that 

**==> picture [201 x 29] intentionally omitted <==**

for x > 0. The result follows by the second Borel—Cantelli lemma. (ii) (a) The stationary distribution z is found in the usual way to satisfy k-1 2 or = ep SS, k>2. ae kik +1"! Hence x, = {k(k + 1)}7! for& > 1, a distribution with mean 722k + 17! = ow. (b) By construction, P(X, < %9 + 2) = 1 for all x, whence 

**==> picture [232 x 45] intentionally omitted <==**

329 

[7.3.13]-[7.4.3] Solutions 

Convergence of random variables 

13. We divide the numerator and denominator by ,/no. By the central limit theorem, the former converges in distribution to the N(0, 1) distribution. We expand the new denominator, squared, as 

**==> picture [244 x 27] intentionally omitted <==**

**----- Start of picture text -----**<br>
noe yx y- 2 SK y+ Rp)?<br>r=] r fd no2 fd r=] r fog oz uy.<br>**----- End of picture text -----**<br>


By the weak law of large numbers (Fheorem (5.10.2), combined with Theorem (7.2.3)), the first term converges in probability to 1, and the other terms to 0. Their sum converges to 1, by Theorem (7.3.9), and the result follows by Slutsky’s theorem, Exercise (7.2.5). 

## 7.4 Solutions. Laws of large numbers 

1. LetS, = X,+Xo.+---4+Xp. Then 

2 E(s(Sn) — DDA _—logii <~ ——lognn2 i=2 and therefore S,/n ™S. 0. On the other hand, 5°; P(|X;| > é) = 1, so that |X;| > i io, with probability one, by the second Borel—Cantelli lemma. For such a value of i, we have that |§; — §;—)| > i, implying that S,/n docs not converge, with probability onc. 

2. Let the X» satisfy 

**==> picture [199 x 21] intentionally omitted <==**

whence they have zero mean. However, 

Xn 1 p(H4-1)=P dh <oo implying by the first Borel-Cantelli lemma that P(X, / — —1} = 1. It is an elementary result of real analysis that n—! $7"_) xn —> —1 if xn > —1, and the claim follows. 3. The random variable N{S) has mean and variance A|S| = cr@, where ¢ is a constant depending only on d. By Chebyshov’s inequality, P| ( |——N(S)[S| -AlE=e) ) ~= 3=—€7|$|X (=)=1I-)]a\7 —.-ord1 By the first Borel-Cantelli lemma, ||Sz1-2N (3,) — A = € for only finitely many integers &, as., where Sx is the sphere of radius &. It follows that N(S,)/|Sx| =) i.ask — oo. The same conclusion holds as k —> 00 through the reals, since N'(S) is non-decreasing in the radius of S. 

330 

Martingales 

Solutions [7.5.1]-[7.7.1] 

## 7.5 Solutions. The strong law 

1. Let 4;; be the indicator function of the event that X; lies in the ith interval. Then 

**==> picture [209 x 29] intentionally omitted <==**

**----- Start of picture text -----**<br>
n n m m<br>log Rm = i=lS| Zm(G)log pi = DD)i=] j=1 fis logpi = S72}j=l<br>**----- End of picture text -----**<br>


where, for | < j < m, ¥; = yy hij log pj is the sum of independent identically distributed variables with mean Ch E(¥)) = i=1>> pi logp; = —A. 

By the strong law, m~! log Rm “Sy A. 

2. The following two observations are clear: 

- (a) N(t} < nif and only if T, > 2, (b) Tyg) St < Trey 1- If E(X1} < 00, then E(7,) < 00, so that P(7, > t) > OQast — oc. Therefore, by (a), 

PING) <2) =P(T, >t) 30 ast3 Hx, 

implying that V(t) AS. 00 as t > ov. Secondly, by (b), ——Tra)Nit) —< Na)—-t < ——*—_N@Ty()+)+1 - (14G+NG)) Nt -1 . 

Take the limit as f > 00, using the fact that T,/n —*> E(X}) by the strong law, to deduce that t/N(t) "+ E(X}). 

3. By the strong law, S,/n , K(X1} 4 0. In particular, with probability 1, 5, = 0 only finitely often. 

## 7.6 Solution. The law of the iterated logarithm 

- 1, The sum S, is approximately N(0, 7), so that 

— —to P(S,(Sn >> Vanfanlogn)—-logn) = 1— (Valogn)O{./aloga)— << ———n7a 

for all large n, by the tail estimate of Exercise (4.4.8) or Problem (4.14.1c) for the normal distribution. This is summable if @ > 2, and the claim follows by an application of the first Borel—Cantelli lemma. 

## 7.7 Solutions. Martingales 

1. Supposei < j. Then 

**==> picture [220 x 39] intentionally omitted <==**

331 

(7.7.2]-{7.8.2] Solutions 

Convergence of random variables 

by the martingale property. 

2. Clearly E|S,| < 90 for ull. Also, fora > 0, 

**==> picture [290 x 17] intentionally omitted <==**

3. Certainly E|§,| < oo for all x. Secondly, for n > 1, E(Sn41 | Xo, X1,.--,Xn) = @E(Xny1 | Xo.-.-,Xn) + Xn = (aa+ I)Xp, + wbX,_], 

which equals S, ifa = (1 — a) !, 4. Thegambler stakes Z; = f;_1(X,..., X;-1)on the 7th play, ata return of X; per unit. Therefore S; = Sj-, + XZ; for! > 2, with S; = X,Y. Secondly, E(Sp41— Sn | Xy..-..Xn) = Zn41 E(Xng | X1,---, Xn) =9, where we have used the fact that Z,,. depends only on X,, X2,..., Xn. 

## 7.8 Solutions. Martingale convergence theorem 

1. Itis easily checked that 5, defines a martingale with respect to itself, and the claim follows from the Doob-Kolmogorovy inequality, using the fact that 

**==> picture [80 x 29] intentionally omitted <==**

2. It would be easy but somewhat perverse to use the martingale convergence theorem, and so we give a direct proof based on Kolmogorov’s inequality of Exercise (7.8.1). Applying this inequulity to the sequence Zm, Zm41,... where Z; = (X; — EX;)/i, we obtain that Sy = Z] + Zo +---+ Zn satisfies, fore > 0, P (max,~ |Sp — Sm| > <) < 21 n=m-+1s-r var( Zp). ; We take the limit as 7 > ox, using the continuity of P, to obtain 

**==> picture [284 x 78] intentionally omitted <==**

Any real sequence (x,,) satisfying 

lim sup |xn —xXm| < € for alle > 0, MD pom 

332 

Prediction and conditional expectation 

Solutions = [7.8.3]-[7.9.4] 

is Cauchy convergent, and hence convergent. It follows that 8, converges a.s. to some limit Y. The last part is an immediate consequence, using Kronecker’s lemma. 3. By the martingale convergence theorem, S = limyoo Sy exists as., and Sp, mg. Using Exercise (7.2.1c}, var(S,) — var(.S), and therefore var(5) = 0. 

## 7.9 Solutions. Prediction and conditional expectation 

1. (a) Clearly the best predictors are E(X | ¥) = ¥7, E(¥ | ¥) =0. (b) We have, after expansion, that 

E{(X — a¥ — 6)?} = var(¥*) +e E(¥7) + (6 — ELY?)P, since E(Y} — E(y3) — 0. This is a minimum when 6 = E(¥2) = 4. and a = 0. The best linear predictor of X given Y is therefore ;. Note that E{Y | X) = 0 is a linear function of X; it is therefore the best linear predictor of ¥ given X. 

2, By the result of Problem (4.14.13), ECY | ¥) = pa + poo(X — 21} /e1, in the natural notation. 3. Write ft gla) = 0a)X; = aX’, i=! 

and 

v(a) = EL(Y — g(a)?} = E(Y?) — 2aE(YX’) + ava’, Leta be a vector satisfying Va’ = E(YX’). Then v(a) — v(@) = aVa’ — 2aE( YX’) + 2aE(YX") — ava’ =aVa’ — 2aVa' + aVa’ = (a —a)V(a — ay = 0, 

since ¥ is non-negative definite. Hence v(a) is a minimum when a = 4, and the answer is g(a). If V is non-singular, a = E(YX)V~!. 4. Recall that Z = E(¥ | G) is the (‘almost’) unique 4-measurable random variable with finite mean and satisfying E{(Y¥ — Z}/¢} = @ forall G € 4. (i) @ € G, and hence E{E(¥ | 9)/g} = E(Zlg) = E(¥ ig). (ii) U =aE(Y | $)+ SE(Z | G) satisfies E(U Ig) = @E{E(Y | $)lg} + BE{ECZ | $fg} = @E(¥ ig) + BE(Zig) = E{(@¥+ BZ)ig}. G e& §. 

Also, U is §-measurable. (iii) Suppose there exists mt (> O} such that G = {E(¥ | 4} < —m} has strictly positive probubility. Then G € G, and so E(¥/g) = E{E(Y | $)fg}. However Fig > 0, whereas E(Y | Gig < —m. We obtain a contradiction on taking expectations. (iv) Just check the definition of conditional expectation. (v) If ¥ is independent of G, then E(¥ fg} = E(Y)P(G) for G € G. Hence E{(¥ — E(¥))/g} = 0 for G & G, as required. 

333 

[7.9.5]-[7.10.1] Solutions 

Convergence of random variables 

(vi) If g is convex then, for all a € R, there exists A(@) such that 

g(y) = g(a) + Cy — a)Ala); 

furthermore A may be chosen to be a measurable function of a, Set a = E(Y | 9} and y = Y, to obtain g(Y) > s{E(Y | ¥)} + {¥ — E(Y | §)} {EY | §)). Take expectations conditional on 4, and use the fact that E(¥ | 4) is $-measurable. (vit) We have that |E(¥n | $) —E(¥ 19) <E{I¥n—Y| $} < Vn Hencewhere V;V ==limp-—+ocE{supyVp,>, |Ynexists— and¥|| 9}.satisfiesNowV >{Va0. :Also2 > 1} is non-increasing and bounded below. E(V) < E(V,) = z { mensup [Ym — rib, which tends to Gas m — oo, by the dominated convergence theorem. Therefore E(V} = 0, and hence rv = 0} = |. The claim follows. 

5. EY |X)=xX. 6. (a) Let {X, : n > I} be a sequence of members of H which is Cauchy convergent in mean square, that is, E{|X» — Xm|7} > Oas m,n ~> 00. By Chebyshov’s inequality, {X, : 2 > 1} is Cauchy convergent in probability, and therefore converges in probability to some limit X (see Exercise (7.3.1)). It follows that there exists a subsequence {X,, : k = 1} which converges to X ulmost surely. Since each Xp, is %-measurable, we may assume that X is 4-measurable. Now, as n — 00, E{|Xn — X|?}=E {imk> infoo |Xp — Xn, et} < limk> 0 inf E{|X, — Xn,|*}— 0, where we have used Fatou’s lemma and Cauchy convergence in mean square. Therefore X, OSX. That E(X2) < 00 is a consequence of Exercise (7.2.1a). (b) That (i) implies (ii) is obvious, since fg € H. Suppose that (ii) holds. Any Z (€ H) may be written as the limit, as n —» oo, of random variables of the form 

**==> picture [82 x 29] intentionally omitted <==**

for reals a;() and events G;{#) in 4; furthermore we may assume that |Z,| < |Z]. It is easy to see that E{(¥ — M)Z,} = 0 for all n. By dominated convergence, E{(¥ — M)Zn} + E{(¥ — M)Z}, and the claim follows. 7.10 Solutions. Uniform integrability 

1. It is easily checked by considering whether |x| < a or |y| < a@ that, fora > 0, Ix + yUjetyl>2a} S 2 (ll Mjxiza} + |¥lAy1>0}) - 

Now substitute x = X, and y = Y,, and take expectations. 

334 

Uniform integrability 

Solutions — [7.10.2}-[7.10.6} 

2. (a) Leté > 0. There exists N such that E(|X, — X|"} < € ifn > N. Now E|X"| < oc, by Exercise (7.2.14), and therefore there exists 6 (> Q) such that E(\X|"Za}<e, E((Xn|"la}<e€ forl<n<N, for all events A such that P(A} < 6. By Minkowski’s inequality, {E(Xal’ fa}! < {EUXn — XM tay + {BUX ra” <2" ifn N if P(A) < 5. Therefore {|X,,|" : n = 1} is uniformiy integrable. Ifr is an integer then {X/, : n = 1) is uniformly integrable also. Also X?, +, xX" since Xn 4x (use the result of Problem (7.11.3)). Therefore E(X!,) — 2(X") as required. (b) Suppose now that the collection {|X,|" : 2 = 1} is uniformly integrable and X, + X. We show first that E|X"| < 00, as follows. There exists a subsequence {Xp, : k > 1} which converges to X almost surely. By Fatou’s lemma, B|X’|=E (iminek +90 Xn) < limkK 700 inf E|X/,, k | < supE|X}|fn < cc. If € > O, there exists 3 (> G) such that E(\X"|f4)<€, EX} |/4) <€ for all 7, whenever A is such that P(A) < 8. There exists N such that B,{e} = {|Xn — X| > €} satisfies P(Bn(e)) < 6 form > N. Consequently E(\Xn—X|") <€ +2 (|Xn — X\"Taycey) » n>, of which the final term satisfies {EB[(IXn][—][XI"][ tance)] 1[}”][<][{E][ (Xn] lt Bacey) 1 PO” + {E (IXate)) fd” < 201". Therefore, X» “. X. 

3. Fix € > 0, and find a real numbera such that g(x) > x/e ifx >a. Ifb >a, E (iXnl/{Xq|>o}) < €H{a(|Xnl)) < €sapE{g(|Xnl)), wt 

whence the left side approaches 0, uniformly in n, as b — oo. 

4. Hereis a quick way. Extinction is (almost) certain for such a branching process, so that Zn =. 0, and hence Z, 4 0. If {Z, : n > 0} were uniformly integrable, it would follow that E(Z,) -> 0 as n — 00; however E(Z,,) = ! for all n. 5. We may suppose that Xn, Yn, and Z, have finite means, for all x. We have that 0 < ¥, — Xn < Zn — X», where, by Theorem (7.3.9c), Zy — Xn A Z —X. Also E|Z, — Xn| = E(Za — Xn) > E(Z — X) =E|Z — X\, so that {Z, — Xp: > 1} is uniformly integrable, by Theorem (7.10.3). It follows that {¥, — X, : n > 1} is uniformly integrable. Also Yn — Xn 4S y- X, and therefore by Theorem (7.10.3), E|¥n —Xn| > E|¥ —X|, which is to say that E(%),) —E(X») + E(Y)—E(X),; hence E(¥,) > E(¥). It is not necessary to use uniform integrability; try doing it using the ‘more primitive’ Fatou’s lemma. 

6. Forany event A, E(|X,|/4) < E(Z/4) where Z = sup, |X,|. The uniform integrability follows by the assumption that E(Z)} < 90. 

335 

[7.41.1JH7.11.2] Solutions 

Convergence of random variables 

## 7.11 Solutions to problems 

1. E|X/| = 00 for r > 1, so there is no convergence in any mean. However, if € > 0, 2 P(|Xn|> €) = 1-— —tan”cd (me)> 6 usm OC, P so that X, — 0. You have insufficient information to decide whether or not X», converges almost surely: (a) Let X be Cauchy, and let X, = X/a. Then X, has the required density function, and X;, #5. 0, (b) Let the X,, be independent with the specified density functions. For e > 0, 212 x Jl +nre2 ENE so that 5°), P{|X,| > €} = co. By the second Borel-Cantelli lemma, |X,| > € i.o. with probability one, implying that X, does not converge a.x. to 0. 

2. (ij) Assume al] the random variables are defined on the same probability space: otherwise it is meaningless to add them together. (a) Clearly X,(w) + Fylw) > X(w) + ¥(w) whenever X,(w) —» X(w) and ¥y(w) -> F(w). Therefore {Xn +Y¥, 6 X+ y\ c {Xn fk x} U{¥n fk an aunion of events having zero probability. {b} Use Minkowski's inequality to obtain that 

{E(IXn+¥n—-X-—Y¥\)}: ryylfr < {EUXn—XI9}°"ryylir + {EUh — YI}.ry l/r 

(c) ve > 0, we have that 

{|Xn +¥n—X—¥l>e} ¢ {|Xn—X|> se} U (Ih —¥i > Se}, and the probability of the right side tends to 0 as n — oc. (d) If X, —> X and the X,, are symmetric, then —X, —> X. However X, + (—Xq) —> 0, which generally differs from 2X in distribution. {ii} (e} Almost-sure convergence follows as in (a} above. (f} The corresponding statement for convergence in rth mean is false in general. Find a random variable Z such that E|Z"| < oc but E|Z2"| = oc, and define Xp, = Y, = Z for all n. {2) Suppose X, + X and ¥Y, - ¥. Lete > G. Then P(\Xn¥n — XY¥|>€) = P(|%n — X)(¥n — ¥) + (Xn — XO¥ +X (Yn - ¥)| > €) <P(\Xn — X|-|¥,n -—¥|> fe) +P(\Xn — XI-I¥| > je) +P(|X|-|¥n — ¥| > 4e). 

Now, for 6 > 0, 

P{|Xa — X|-|¥| > 3) < P(|X, — X| > €/(38)) + P(IY| > 8), 

336 

Problems 

Solutions = [7,11,3]-[7,11.5] 

which tends to 0 in the limit as n — oo and 6 — oo in that order. Together with two similar facts, we obtain that X,¥n —> XY. (h) The example of (d) above indicates that the corresponding statement is false for convergence in distribution. 

3. Lete > 0. We may pick M such that P(|X| => M) < €. The continuous function g is uniformly continuous on the bounded interval [— 44, M]. There exists 6 > 0 such that 

lex) —g(y)| <€ if|x— yl <dand |x| < M. Tf |g(Xn)} — g{X)| > €, then either |X, — X| > 6 or |X| => M. Therefore P(lg(Xn) — @{X)| > €) < P(|Xn — X| > 6) + P(|X| = M) > P(|X|> M) <e, in the limit as n — oo. It follows that g(X,) *, 2(X). 4. Clearly 

**==> picture [210 x 59] intentionally omitted <==**

asn — oo, The limit is the charactenstic function of the uniform distribution on |0, 1]. Now X, < Xn41 < | for all n, so that Y(w) = limp—+oo Xn (w) exists for all w. Therefore Xn Rare Y; hence Xp + Y, whence Y has the uniform distribution. $. (a) Suppose s < ¢. Then E(N(s)N(t)) = E(N(s)) + E{N(s)(N(t) — N(s))} = E(N(s)?) + E(N(S))E(N(OD) — N(S)), since N has independent increments. Therefore 

cov(N{s), N(t)) = E(N(s)N(t)) — E(N(s))E(N(t)) = (As)? + As + As{A( — 5)} — ASOD) = As. 

In general, cov(N(s), N{t)) = Amin{s, f}. (b) N(t +) — Nt) has the same distribution as N(A), ifA > 0. Hence E ({NG +h) - No}’) = E(N(h)*) = (Ah)? + ah which tends to 0 as A — 0. (c) By Markov’s inequality, P(ING +h) -N@|>€) < GE({Ne] +H —N@}?),2 which tends to 0 as kh — 0, if e > 0. (d) Lete > 0. ForO< hk <eo!, r(/reN kh) -—Ntt > c) = P(N +h) — N(t) = 1) =AR+ Off), 337 

(7.11.6]-[7.11.10] Solutions 

Convergence of random variables 

which tends toO as # — 0. On the other hand, 

**==> picture [181 x 29] intentionally omitted <==**

**==> picture [367 x 346] intentionally omitted <==**

where @,, is the characteristic function of X,,. The result follows by the continuity theorem. 9. For any positive reals c, 7, 

**==> picture [176 x 25] intentionally omitted <==**

**==> picture [333 x 79] intentionally omitted <==**

Problems 

Solutions — [7.11.11]-[7.11.14] 

by Markov’s inequality. If this expectation tends to 0 then Xp 40. Suppose conversely that Xp + 0. Then p{ anel \ 2 © pang)ee) t1-PUXal >> — 1+/X,|/— l+e—_. nls . nee~ ey > ——l+e asa —> oo, fore > QO. Howevere is arbitrary, and hence the expectation has limit 0. 11. @) The argument of the solution to Exercise (7.9.6a)} shows that {X,} converges in mean square if it is mean-square Cauchy convergent. Conversely, suppose that X, DSL YX. By Minkowski’s inequality, {E((Xm — Xn)?)}'?1/2 < (E(Xm — X°)} 1/2 + {E(Xn — XY?)142 > 0 usm, > Oa, so that {X,} is mean-square Cauchy convergent. (ii} The corresponding result is valid for convergence almost surely, in rth mean, and in probability. For a.s. convergence, it is self-evident by the properties of Cauchy-convergent sequences of real numbers. For convergence in probability, see Exercise (7.3.1). For convergence in rth mean (r > 1}, just adapt the argument of (i) above. 12. If var(X;) < M for all i, the variance of x“! S77_, X; is 1S M we vars) < 7 > 0 asn—> mw. 

13. (a) We have that 

PUM, < anX) = Flagxy"’ > Hix) asa ox. Ifx =< Othen Fla,x)" — 0, so that A(x) = 0. Suppose thatx > 0. Then —log A(x) = — lim {mlogil — (1 — F(@nx))]} = lim {Cl — F(@nx))} since —y— Jogi] —y) > lasy | O Settingx = 1, we obtain x(] — Ffa,)) — — log H(1), and the second limit follows. (b) This is immediate from the fact that it is valid for all sequences {ay}. (c) We have that 1— Fre*t*) 1- Fete*t¥) 1 — F(te*) ~~ 5 log H(e”) log H(e*) 1-F(t} 1- Fte*) 1— Fi) log A(1)) log A{1} ast —» oo. Therefore g(x + y) = gix}g(y). Now g is non-increasing with g(0) = 1. Therefore g(x) = e ** for some 8, and hence H(#) = exp(—au—4) fora > 0, where aw = — log H(1). 14. Either use the result of Problem (7.11.13) or do the calculations directly thas. We have that P(M, 1 1 n 1 nt <xn/x)= 132 + £6 tan! ()}x = . — =a tan} (=)}xn if x > 0, by elementary trigonometry. Now tan—! y = y + o(y) as y > O, and therefore PM, 1 n < xn/x) — (: - —+xn ony) ae it asm -> OO. 

339 

[7.11.15]-[7.11.16] Solutions 

Convergence of randam variables 

15. The characteristic function of the average satisfies ottjny” “at ry = ( + aaant +001) — efit as —> 30. By the continuity theorem, the average converges in distribution to the constant jz, and hence in probability also. 16. (a) With wn = w(x), we have that |E@(X)) — E@(Y))| < S$ ual | fa — gel < SOLfa — an ti n 

if ||z\|oo < 1. There is equality if u, equals the sign of f,, — g,. The second equality holds as in Problem (2.7.13) and Exercise (4.12.3). (b) Similarly, if |[%\]oo0 < 1, feu) Bury) < f“OGoS woo|-if6)-ge@dldx sfOGoo fe) gcidx with equality if #(x) is the sign of {(x} — g(x). Secondly, we have that |P(X © A) — PY € A)| = 3] R(u(X) — E@CY))| < darv(X, ¥), where = u(x) { —-l1 **ifx** ; @ga€ **A** ., Equality holds when A = {x ER: f(x) > g(x}. (c) Suppose dpy (Xn, X) > QO. Fix a € E, and let» be the indicator function of the interval (— 00, al. Then |E(@@(Xn)) — E(u(X))| = |P(Xn < a) — P(X < a)|, and the claim follows. On the other hand, if X, = n7! with probability one, then Xn x 0. However, by part (a), apy (X,, 0) = 2 for all x. (d) This is tricky without a knowledge of Radon-Nikodym derivatives, and we therefore restrict ourselves to the case when X and Y are discrete. (The continuous case is analogous.) As in the solution to Exercise (4.12.4), PCY # ¥) = dapy(X ,¥). That equality is possible was proved for Exercise (4.12.5), and we rephrase that solution here. Let u, = min{ f,, gn} and wz = 3”, Hy, and note that dry(X,¥) =" | fa — gal = S tfn + 8n — 2} = 21 — w). Hn tT It is easy to see that I 1 ifp=o ; dry (X,Y) = PX 4 FY) = adry(X, ¥) (X # ¥) fo tect and therefore we may assume that < pp < 1. Let VU, ¥, W be random variables with muss functions FU = x42) = a PV =x) = ™max( fa —— ga,gn.O O} P(W = x) = T— **mi** nt fe —— Baspn, 0 OF ik l-p 1—p and let Z be a Bernoulli variable with parameter jz, independent of (U/, ¥, W). We now choose the pair X’, ¥’ by arya {i(VW) anu,v) ifZ=0.ifZ=1 340 

Problems 

Solutions = [7.11.17}-[7.11.19] 

It may be checked that X’ and ¥’ have the same distributions as X and ¥, and furthermore, P(X’ #4 ¥') =P(Z=0) =1-p = Fdpv(X, ¥). (e) By part (d), we may find independent pairs (X;, ¥/), 1 < i < a, having the same marginals as (X;, ¥j), respectively, and such that P(X) # ¥/) = sary (X;, ¥;). Now, iH AL Ht ua i=1 i=1 f=] ix] < 2P esi=laa xe >>i=laa v1) < 250i=1fl F(X, € ¥) = 25"i=liH dry (Xi, ¥)). 17. If X,, X2,... are independent variabies having the Poisson distribution with parameter 4, then Sp =X, + X24---+ Xp has the Poisson distribution with parameter An. Now a7! S, s 4, 50 that E(g(n7! Sa)} > g(A) for all bounded continuous g. The result follows. 18. The characteristic function yn of U — (Xn — a) — Om — mm) mn fei ta satisfies id n=-n gitiviminoe 4 m evitivmina) fe _ 4 ao—yenit as M1, —> oc, implying by the continuity theorem that Un Dy, N(O, 1). Now Xn + ¥in is Poissondistributed with parameter # + #, and therefore Vian= 4 ———[Xn +¥m >P 1 asm, \ m+n ft > 0c by the law oflarge numbers andProblem (3). It follows by Slutsky’s theorem (7.2.5a) that Una / Vinn LA (0, 1) as required. 19, (a) The characteristic function of Xn is @n(f) = expliuat — har?) where i, and of are 12 the mean and variance of Xn. Now, litt; +00 @n(1) exists. However ¢,(1) has modulus e727, and therefore «2 — limy ag of exists. The remaining component e' of @,(¢) converges as n— 00, SAY el#nt _, 8(f) asin —> oo where 4(r) lies on the unit circle of the complex plane. Now 12,2 Gn (t) > Ate2° ©, which is required to be a characteristic function; therefore @ is a continuous function ofi. Of the various ways of showing that @(t} = e’#' for some yz, here is one. The sequence tin (2) = e'#" is a sequence of characteristic functions whose limit #(r) is continuous at f = 0. Therefore # is a characteristic function. However yr, is the characteristic function of the constant jy, which must converge in distribution as # —> 06; it follows that the real sequence {jz,,} converges to some limit jz, and @(t) = e'#* as required. This proves that ¢, (1) > expfipt — 50717}, and therefore the limit X is A’(je, a). (b} Each linear combination s ¥, +t¥, converges in probability, and hence in distribution, to sX +1¥. Now sX, +1fY, has a normal distribution, implying by part (a) that sX¥ +2¥ is normal. Therefore the joint characteristic function of X and ¥ satisfies éx.v(s,t) = dsxsey(l) = exp{iE(sX +¢¥) — 4 var(sX +1¥)} = exp{ilsax + ty) — 3(s*o% + 2stpyyoyoy + Popy} 

341 

(7.11.20]-[7.11.21] Solutions 

Convergence of random variables 

in the natural notation. Viewed as a function of s and f, this is the joint characteristic function of a bivariate normal distribution. 

When working in such a context, the technique of using linear combinations of X, and ¥, is sometimes calied the “Cramér—Wold device’. 20. (i) Write ¥; = X; — E(X;) and J, = S%_, Yj. It suffices to show that 2~!7, “3 0. Now, as n> OM, pd 1. 2 ne EMn/m pe = 5 doi=1 var(X) + 5 l<i<j<n» cov(Xi,Xj) 5-7 > 0. (ii) Let e > 0. There exists / such that |p(X;, X;)| < € if |i — j| = 7. Now nm S> cov(xy, X= S> cov(xX;,X)+ S> cov(xXj, Xj) < Inte +n’"ec, ‘j=l i—jlad li—jl>F lsi,jsan [st,jsn 

since cov(X;, X;) < |p(X;, X;)|,/var(Xj)- var(X;). Therefore, 

E(T2/n*)[<] 2ic[ae][+éec->][ec] asn— co. n This is valid for ali positive €, and the result follows. 21. The integral 

**==> picture [63 x 22] intentionally omitted <==**

**==> picture [369 x 289] intentionally omitted <==**

342 

Problems 

Solutions [7.11.22]-[7.11.24] 

22. If the two points are U and ¥ then 

**==> picture [177 x 69] intentionally omitted <==**

and therefore 

**==> picture [370 x 289] intentionally omitted <==**

by the substitution x = |r|/¥. Fherefore 

where, integrating by parts, 

asi — oo, whence 27, /7 is asymptotically Cauchy-distributed. In particular, 

**==> picture [212 x 22] intentionally omitted <==**

24. Let m, be a non-decreasing sequence of integers satisfying 1 < m, < 4, im, —> oc, and define 

**==> picture [128 x 24] intentionally omitted <==**

noting that ¥,, takes the value +1 each with probability 5 whenever Hin < k <n. Let Za = sete Yar. Then 

**==> picture [251 x 28] intentionally omitted <==**

343 

(7.11.25}-[7.11.26] Solutions 

Convergence of random variables 

## trom which it follows that Up /./n » N(O, 1) if and only if Z,/./n XR NO, 1). Now 

**==> picture [88 x 28] intentionally omitted <==**

where B,—m,, is the sum of 2 — m, independent summands each of which takes the values +1, each possibility having probability 5. Furthermore 

**==> picture [77 x 28] intentionally omitted <==**

which tends to 0 if my, is chosen to be ty = [nl/5}; with this choice for #t,, we have that 2! Ba—mp eA N(0, 1), and the result follows. Finally, var(Un) = >>= (2 - z)1 k=1 so that " 7 var(Un//n) -2-!y>1 ,, no k2 ‘ 

25, (i) Let @, and ¢ be the characteristic fanctions of X, and X. The characteristic function yy of XN, is x belt) = S° os OPC: =f) j=l whence x Ive(t) — b)| < S- [bj (t) — POPU = J). jel Lete > 0. Wehave that d; (t) + @{t) asj -+ oc, andhence for anyT > 0, there exists ifkIp;[(t)}] >[—] K(7T).[P(t)|] It[<] follows[€][if] f =thatJ (7) and || < 7. Finally, there exists K(7’) such that P(N, J< (7)J(T))such that < € wet) — b(t)| < 2P(Ng < J(T)) + €P(Ny > J(T)) <3 if |t| < T andk => K(T); therefore yy (f) + P(t) as k > ov. (ii) Let Yp = supyy>n [Xm — X|. Fore > 0,n > 1, B(|Xy, —X| > €) < P(NR Sn) +P(|Xy, — X| > €, Ne >a) < P(N, <n)+ P(Yn > €) + P(Fn > €) ask> oo. Now take the limit as # — 0 and use the fact that ¥, 2S. 9, 26. (a) We have that 

**==> picture [177 x 29] intentionally omitted <==**

344 

Problems 

Solutions = [7.11.27 ]-{7.11.28] 

(b) The expectation is 

**==> picture [352 x 252] intentionally omitted <==**

**----- Start of picture text -----**<br>
fn = du ( Jajon\mwe™"™) ji<br>where the sum is over ali j satisfying n — M./n < j <n. For sucha vaiue of j,<br>2) |)Se oT ae<br>(4)fn  nieji gg?vik f pitljt G-D!nl<br>whence #,, has the form given.<br>(c} Now g is continuous on the interval {|— Mf, 0], and it follows by the central limit theorem that<br>En iu 1 12 My 1,2 1—e 74Lag?<br>" [, ax) 2a e2” dx =[QO 27 e2* dysaf 20  -<br>Also,<br>En en en en /Qn)<br>Xx va” +lay<F,+ ya -k,ny< By + ya + 1,7)<br>where k = | M./n|. Take the limits asm + 90 and M — oo in that order to obtain<br>i<br>==1 = :im n't2ena = —.1<br>af2 ROO n! af 2ar<br>**----- End of picture text -----**<br>


27. Clearly 

E(( **R** ati Ro, R1,.-., Rn) = Rn Rn | a, 81 n} ata since a red ball is added with probability Ry /(m + 2}. Hence BSn41 | Ro. Ri,--., Rn) = Sn, and also O < S, < 1. Using the martingale convergence theorem, S = limMp—oo Sp exists almost surely and in mean square. 28. LettQ<e€ =< 7 and let k(t) = |8t], mer) = [0 — ek), nO) = [A + DEC) and let Jn (f} be the indicator function of the event {m(¢}) < MG) < n(t)). Since M(t)/i 4 6, we may find 7 such that E(Fm,{t)) > 1—e¢ for: > T. We may approximate S4¢(,) by the random variable S;,,) as follows. With A; = {8} — Sra > ek)}, P( Ami) < P(Am@), imal) = 1) + P(Am(), Jan) = 9) < P( k(-1lS) 4) +2(atfj—1J 4;) + P(4mn{t) = 0) j=in(t) fHk(t) . {k(t) — m(t) }a? ; {n(t) — k@)}o? ke ~ e*k(t) €7k(t) <e(l+207), iff >T, 

343 

[7.11.29]-[7.11,32] Solutions 

Convergence of random variables 

by Kolmogorov’s inequality (Exercise (7.8.1) and Problem (7.11.29}}. Send ¢ > oo to find that 

Dp,[=][—_——~] Smo) — Sk[>] P[0] ast — oO. Vk(t) Now Sie) / AAC) = N(O, ¢) as ¢ —> 90, by the usual central limit theorem. Therefore Sar) Ski) D 2 a= = DD - GS > N10, 0°), VkK(E) VKit) which implies the first claim, since £(t)/(@t} — 1 (see Exercise (7.2.7}). The second part follows by Siutsky's theorem (7.2.5a). 29. We have that §, = S; + (5, — 5;), and so, form > &, E(SpTA,) = E(SEL4,) + ZE{SK (Sn — Seda,} + B{(Sn — $4)?14, }- Now Ss? Ta, = cfA,i the second term on the night side is 0, by the independence of the 4s, and the third term is non-negative. The first inequality of the question follows. Summing over &, we obtain #(S2) > c?P(My > ©) as required. 30. (i) With Sy = $77; Xi, we have by Kolmogoroy’s inequality that El max |§ — Sf, <a1 nin EX, (,mex., mk — Sil > <) <3 k=m ED for € > G. Take the limit as m,# — co to obtain in the usual way that {S, : ¢ > O} is as. Cauchy convergent, and therefore a.s. convergent, if 377° E(X?) < oo. It is shorter to use the martingale convergence theorem, noting that S,, is a martingale with uniformly bounded second moments. (ii) Apply part (i) to the sequence ¥, = X;/b, to deduce that 3°72, X4/b, converges a.s. The claim now follows by Kronecker’s lemma (see Exercise (7.8.2)). 31. (a) This is immediate by the observation that eX(P) = Ix Il PijNi:uy ij / 

(b) Clearly $*; Pi = ] for each i, and we introduce Lagrange multipliers {yj : i € S} and write V=A(P)+ 3, wy pi. Differentiating V with respect to each p;; yields a stationary (maximum) value when (Mj; /pij) + 4; = 0. Hence 0, Nix = — fez, and = Nij Nij P= SSE: Hi a Nik (c) We have that Nj; = yee ts f, where J, is the indicator function of the event that the rth transition out of i isto j. By the Markov property, the 7, are independent with constant mean p;;. Using the strong law oflarge nambers and the fact that 3°, Nix = 00 asm > 00, Pij * E(1|) = py. 32, (a) If X is transient then Vj(n} < co as., and yu; = 90, whence V;Gi)/n *S0= ay. Tf X is persistent, then without loss of generality we may assume Xq = 7. Let T(r) be the duration of the rth 

346 

Probiems 

Solutions [7.11.33]-[7.11.34] 

**==> picture [369 x 257] intentionally omitted <==**

which approaches 0 a.s., in the limits asn > coand Qf S. 33. (a) Since the chain is persistent, we may assume without loss of generality that Xp = j. Define the times Ry, R2,... of return to j, the sojourn lengths §,, 52,... in j, and the times Vj), V2,... between visits to 7. By the Markov property and the strong iaw of large numbers, 

**==> picture [294 x 90] intentionally omitted <==**

Let » — oc to obtain the result. (b) Note by Theorem (6.9.21) that pj; (t) > x; ast — oc. We take expectations of the integral in part (a), and the claim follows as in Corollary (6.4.22). (c) Use the fact that [0t F(X(s)) ds = > f t Hx s)=;} 45 jes 0 together with the method of solution of Problem (7.11.32b). 34. (a) By the first Borel-Cantelli lemma, X, = Y, for all but finitely many values of n, almost surely, Off an event of probability zero, the sequences are identical for ail large x. (b) This follows immediately from part (a), since X, — Yn = 0 for all large n, almost surely. (c) By the above, ay! 7°, (X, — ¥-) “3 0, which implies the claim. 

347 

(7.11.35]-[7.11.37] Solutions 

Convergence of random variables 

35. Let ¥, = Xnltix,|<a}: Then, 

So PXn #¥q) = SO PUXn| > a) < 00 it fi 

by assumption (a), whence {X,,} and {¥, } are tail-equivalent (see Problem (7.11.34)). By assumption (b) and the martingale convergence theorem (7.8.1) applied to the partial sums yw (¥, — ECYAY, the infinite sum °°", (¥n — E(¥n)) converges almost surely. Finally, 3°72, E(Yn) converges by assumption (c), and therefore 5“02.) Yn, and hence $772, Xn, converges a.s. 36. (a) Let, < ng <--- < ny =a. Since the J; take only two values, it suffices to show that 

**==> picture [163 x 27] intentionally omitted <==**

Since F is continuous, the X; take distinct values with probability 1, and furthermore the ranking of X1,X,..., Xn is equally likely to be any of the a! available. Let x1, x2,..., x, be distinct reals, and write A = [X; = x; forl <i < »}. Now, Pin, = 1 forl <s <r| A) 1 a-—1l 4;-,—1 =-,ne {( is] Je —1 -no'} {( solMs_2 Jeo -1 = ath ot —T}! i 1 1 _ee ee 

and the claim follows on averaging over the x;. (b) We have that K(f.) = P(g = 1) = &7! and var(4,) = &7! 1 —k7'), whence 37, var(fz/logk) < oc. By the independence of the 4; and the martingale convergence theorem (7.8.1), S772) Uk — k-ly log & converges a.s. Therefore, by Kronecker’s lemma (see Exercise (7.8.2)), log n fal tj ” 

## The result follows on recailing that Yel joi ~lognasn — ov. 

37. By an application of the three series theorem of Problem (7.11.35), the series converges almost surely. 

348 

## Random processes 

## 8.2 Solutions. Stationary processes 

1. With a(n) = F(X, = 7), we have that cov(Xm, Xmta) =P Xmin = 1 | Xm = OP(Xm = 1)— PXmen = DPAm = 1) = @) (mi) pj) — a) (may (m + 4), 

and therefore, 

AAms AmmL0 eafay(ma )(l@) (rt) — aypi (rt)Gt)ay Gn— **a** y (ay+ a)C1(im— +ay 1)(en + 2) Now, 4) (i) + a/(a@ + 8) asm > oc, and 

pits) = —atpla+B:oe —_B 1 — a —— By",pH whence o(Xm, Xmin) ~> (1 — @ — §y" as m —> oc. Finally, 1g a im, = 2,PiXs =l= aa The process is strictly stationary if and only if Xq has the stationary distribution. 2, We have that E(7'(t}) = 0 and var(7 (f)) = var(79} = 1. Hence: (a) o(7 (8), Ts +1) =ETG)TG +7)) = E[(-1)8U+9)- (9) =e Pht (b) Evidently, E(X(¢)) = 0, and 

t pt SLX (07) =«( Oo [0 Tw)T)dudv) = 2 |Oeucuct E(TW)T@)) dudy = 2fv=0t iJn =0U eAO) ay dy =;=(' l'-4oe+A?Bey m8yas t> mo. 3. We show first the existence of the limit 4 = lim,9 ¢(#)/t, where g(t) = P(N (t) > 0). Clearly, gix+y) = P(N(x +y¥) > 0) = P(N(x) > 0) + PONG) = 0} {N(x + y) — NG) > 0) sg@)+eG) forx,y > 0. 

349 

[8.3.1]-[8.3.4} Solutions 

Random processes 

Sucha function g is cailed subadditive, and the existence ofA follows by the subadditive limit theorem discussed in Problem (6.15.14). Note that A = co is a possibility. Next, we partition the interval (0, 1] into » equal sub-intervals, and jet Z,(r) be the indicator function of the event that at least one arrival lies in ((r — 1)/n,r/n], 1 <7 <n. Then OP_) Inf) t N(1) as n — ©, with probability 1. By stationarity and monotone convergence, RN () = 2 (ie, »r=!n in(r)) = win, 2(3°7r=1n intr) = lim nan!) = 2. 

## 8.3 Solutions. Renewal processes 

1. See Problem (6.15.8). 

2. With X a certain inter-event time, independent of the chain so far, 

**==> picture [116 x 22] intentionally omitted <==**

Therefore, B is a Markov chain with transition probabilities pj;-; = 1 for? > 0, and po; = fj+1 for j = 0, where fn = P(X =n). The stationary distribution satisfies 7; = 7j41 + xofja1. § = 9, with solution 7; = F(X > j)/E(X), provided E(X) is finite. The transition probabilities of B when reversed in equilibrium are 

**==> picture [369 x 322] intentionally omitted <==**

## Now, 

Queues 

Solutions [8.3.5]-[8.4.4] 

whence, by the negative binomial thecrem, 

SoeMa [(MOr\] tb _ vee(3 = k (1 — sj} — F(s)t ls §. This is an immediate consequence of the fact that the interarrival times of a Poisson process are exponentially distributed, since this specifies the distribution of the process. 

## 8.4 Solutions. Queues 

1. We use the lack-of-memory property repeatedly, together with the fact that, if X and ¥Y are independent exponential variables with respective parameters A and yz, then PLEX < ¥) =A/(A + jz). (a) In this case, 

p=3{oyDlaAtewe1 a weAtM +t}A+pri {et}2lA+thB] Atpx AtyA 121 (Atyp)2h (DV[If] w \2 A < yz, and you pick the quicker server, p = 1 — (4)A+ . (c) And finally, p = ——",.2A (A + ya) 2, The given event occurs if the time X to the next arrival is less than ¢, and also less than the time Y of service of the customer present. Now, BX <t,X<¥)= f0it ne . HF dx = ———(1Atrs ft — @TH),. 

3. By conditioning on the time of passage of the first vehicle, K(T) = [3)ah (x + E(T))ae*+ dx tae, 

and the result follows. If it takes a time 4 to cross the other lane, and so a + & to cross both, then, with an obvious notation, 

eA] eb] (a) 3(Ta) + ETh) = —— +-——,pb (b)b K(7,( ath) = eltthyatw)—____—__.hth _ | The latter must be the greater, by a consideration of the problem, or by turgid calculation. 

4. Look for a solution of the detailed balance equations A(p +1) MIn¢1=— = —> tm ne> 0. tofind thataz, = e"79/(n#+1) isastationary distribution if < 1, in whichcase xg = —p/ log(1—p). Hence 3°, #%_ = Amo/( — A), and by the lack-of-memory property the mean time spent waiting for service is omg/( — A). An arriving customer joins the queue with probability — i, = —,_ - sont pt+log(] — p) fap +2 plog( — a) 

351 

(8.4.5]-[8.5.5] Solutions 

Random pracesses 

5, By considering possible transitions during the interval (¢, f+), the probability p; (¢} that exactly i demonstrators are busy at time 7 satisfies: 

Put +h) = pi @)2h + pol). — 2h) + off), PG + A) = potey2h + pi (4). — A) — 2h) + pa(ty2h + off), Pol +4) = po)Cl — 2h) + pik + afk). 

## Hence, 

Pat) =2p1@) —2palt), pi@) = 2polt) — 3m) + 2p2t), —polt) = —2polt) + 1), and therefore p2(t) = a + be“! + ce—* for some constants a, b,c. By considering the values of po and its derivatives at f = 0, the boundary conditions are found to be a + 6 +c = 0, —2b — Se = 0, 4b 4+ 25¢ = 4, and the claim follows. 

## 8.5 Solutions. The Wiener process 

1. We might as well assume that W is standard, in that o* = 1. Because the joint distribution is multivariate normal, we may use Exercise (4.7.5) for the first part, and Exercise (4.9.8) for the second, giving the answer s+8 4a7 (sin —t + sil —+smu —>.i 2. Writing Wis} = eX, Wi) = PZ, and W(u} = /u¥, we obtain random variables X, Y, Z with the standard trivariate normal distribution, with correlutions p, = ./s/u, 62 = ./t/i, py = ./s/t. By the solution to Exercise (4.9.9), var(Z | X,Y) = APE) tla —s) yielding var( W(r) | W(s), WG:)) as required. Also, E(WEWEs) | WE), WH) = B{ |S“u—ftyWis)4+ —PPOAE@¢ —sjWe KOTO weal wee, woo, which yields the conditional correlation after some algebra. 

3. Whenever a7 + b? = 1. 

**==> picture [355 x 114] intentionally omitted <==**

3. They all have mean zero and variance f, but only (a) has independent normally distnbuted mcrements. 

352 

Problems 

Solutions [8.7.1]-[8.7.3] 

## 8.7 Solutions to problems 

1 E(¥,) = 0, and cov(¥in, Yn+e) = Si-0 O;@,4; for m,n > 0, with the convention that a, = 0 for & > r. The covariance does not depend on m, and therefore the sequence is stationary. 2. We have, by iteration, that ¥, = S,(m}+a’""t!y,_,,1 where S,(m) = SjLo a! Zn j. There are various ways of showing that the sequence {S, (7m) : m = 1} converges in meun square und almost surely, and the shortest is as follows. We have that a+! y,_..) 3 Qin m.s. and as. asm — 00; to see this, use the fucts that var(a™+! ¥,1} = a2") var(¥q), and So Pal Y, m1 as Ss Qa2tmt leenw)py? < OC, é > 0, iid mi € 

It follows that §,(#) = ¥, — attly oy converges in m.s. and a.s. asm — oo. A longer route to the same conclusion is as follows. Forr < s, 

, Ea ; 2 a 2; ar ~ a pert] j=rtl whence {S_(m) : om = 1} is Cauchy convergent in mean square, and therefore converges in mean square. In order to show the almost sure convergence of 5, (7), one may argue as follows. Certainly B(5 1a/Z,-/1) = STB 7=0 f=0 la! Zn—j| > S)i=0 la VEIZn—j| < i=0D7 lal’ < 00, whence ean af Znjisas. absolutely convergent, and therefore a.s. convergent also. We muy express litim +00 Sy (rt) as Lieo af Z,_;. Also, amtly oy —> {in mean square and a.s. as m —> oo, and we may therefore express ¥, as 

**==> picture [98 x 30] intentionally omitted <==**

**----- Start of picture text -----**<br>
ee) -<br>Y= Soa! Zn—j as.<br>j=0<br>**----- End of picture text -----**<br>


It follows that E(¥n) = limy,—+00 E(Sx0)) = 0. Finally, for 7 > 0, the autocovariance function is given by e(7) = cov(¥n, Yn—r) = E{(@¥,—) + Zn)¥n—r } =ae(r—1), 

whence 

**==> picture [202 x 17] intentionally omitted <==**

since c(0) = var(¥,). 

3. Iffisanon-negative integer, V(r) is the number of 0’s and 1's preceding the @ + 1)th 1. Therefore A(z) + 1 has the negative binomial distribution with mass function fk) = ( k-1, laa pl kere. If ¢ is not an integer, then N(t) = N([t]). 

333 

[8.7.4]-[8.7.6] Solutions 

Random processes 

4. We have that 

rlOr+h= 7100) =i) =| ihAkl-QQ+pdht+o®)+ o(h) ifjoi-,ifj=i,iffj=:i+1, 

an immigration—death process with constant birth rate 4 and death rates wz; = ip. Either calculate the stationary distribution in the usual way, or use the fact that birth-death processes are reversible in equilibrium. Hence Ax, = (i + 1)2j+, fori = 0, whence 

**==> picture [127 x 25] intentionally omitted <==**

5. We have that X (1) = Reos(¥) cos(#z) — Rsin(¥) sin(@t), Consider the transformation « = reos tr, u = —r sin, which maps [0, 00) x [0, 277) to R?. The Jacobian is |[auor oyrfu | y+ ar ay | 

whence Uf = Rcos¥, V = —Rsin V have joint density function satisfying 

rfujy(r cos Yr, —rsin yy) = Frowtr, Ww). 

: ~4 uP +7) ; Substitute fi; yte,uj=e 2 / (7), to obtain 

**==> picture [195 x 21] intentionally omitted <==**

Thus & and W are independent, the latter being uniform on [0, 277). 6. A customer arriving ut time u is designated green if he is in state A at time ¢, an event having probubility p(u,¢—u). By the colouring theorem (6.13.14), the arrival times of green customers fonm a non-homogeneous Poisson process with intensity function A(u)p (a, t ~ 4), and the claim follows. 

354 

## Stationary processes 

## 9.1 Solutions. Introduction 

1, We examine sequences W, of the form 

oO 

k=0 

for the real sequence {a, : & = QO}. Substitute, to obtain ag = 1,a, =a@,a, = wa,_) + Ba;_3,7 > 2, with solution (+r)ay ifa? +48 =0, a, = nit _ yrtl “12 otherwise, Al — Ag 

where A, and A> are the (possibly complex) roots of the quadratic x* —ax— B = O (these roots are distinct if and only if a? 4p 4 0). Using the method in the solution to Problem (8.7.2), the sum in (*) converges in mean square and almost surely if |2,| < 1 and |Az| < 1. Assuming this holds, we have from (+) that E( Wy} = 0 and the autocovariance function is 

‘ e(m) = ECW Wem) = acm — 1) + Betm — 2), m>l, 

by the independence of the Z,,. Therefore W is weakly stationary, and the autocovariance function may be expressed in terms of a and 8. 

2. We adopt the convention that, if the binary expansion of U/ is non-unique, then we take the {unique) non-terminating such expansion. It is clear that X; takes values in {O, 1], and 

## P(Xn gt =1| Xj =x; for 1 <i<n)=4 

for all x), x2,...,,; therefore the X’s are independent Bernoulli random variables. For any sequence ky < ky < --- < ky, the joint distribution of V;,, Vy,..... Va, depends only on that of Xg,415 Xk, 42.---- Since this distribution is the same as the distribution of X), X%,..., we have that (Vi. Vig» Vey) has the same distribution as (Vo, Ve,—&,.---. Vk, &,)- Therefore V is strongly stationary. Clearly E(Vn) = E(¥g) = $s and, by the independenceofthe X;, 

## cov(Vo, es A Vn) = > 27-4" var(Xy) = ay lg)". t=1 

355 

[9.1.3]-[9.2.1}] Solutions 

Stationary processes 

3. (i) For mean-square convergence, we show that 5; = 4 an X, is mean-square Cauchy convergent ask —+ oo. We have that, forr < s, 

E{(S;- SY} = >s aajei- fi < «or >>s al} 2 ijartl i=r+l since |c(G}| < (0) for all m, by the Cauchy—Schwarz inequality. The last sum tends to Qasr, s — oc if $7; |a;| < oo, Hence S; converges in mean square as k — 20. Secondly, Hn nt nt 5) lex! e(>k=1 laeXs!) < SOk=l lax| -E|Xel < YER)k=1 which converges as 2 — oo if the |ag| are summuable. It follows that 3“¢_, lagXz| converges absolutely (almost surely), and hence $°7_, a, X4 converges a.s. (ii) Each sum converges a.s. and in mean square, by part (ij. Now 

tea) cy(m) = S$” ajaze(m +k — j) 7,k=0 whence mm 2 S_ ley ()| < 4 9 lajl} < 00, m i=0 4. Clearly X,, has distribution w for all n, so that [f(4,) : 2 > m]) has fdds which do not depend on the value of m. Therefore the sequence is strongly stationary. 

## 9.2 Solutions. Linear prediction 

1. (i) We have that 

## (*) 

E{(Xp41 —@X_)°}24 = (1 +. 24.@*)e(0) — 2ae(1),. 

which is minimized by setting a = c(1}/c(0). Hence Xn4l = c(1Xn/c(O). Gi) Similarly 

(es) E{(Xngn — BXn — yXn—1)} = CL + A? + y73e(0) + 2B(y — Ne(1) — 2ye(2), an expression which is minimized by the choice B= e(1)(c() — e(2)) __ e(O)e(2} — e(1)*_ ~ coreg? ° *~ cor—cay 

Xn+I is given accordingly. (iii) Substitute a, 2, 7 into (+) and (**}, and subtract to obtain, after some manipulation, 

**==> picture [97 x 24] intentionally omitted <==**

356 

Autocovariances and spectra 

Solutions (9.2.2]-[9.3.2] 

(a) In this case c(O) = 5. and ¢(1) = c(2) = 0. Therefore Xn = Xana = 0, and D = 0. (b) In this case D = 0 also. In both (a) and (b), little of substance is gained by using Xntt in place of Xn4t2. Let {Z_ in = ...,—1,0,1,...} be independent random variables with zero means and unit variances, and define the moving-average process (x) Xn= Zén + Gén—1Zn- : V1+a? 

It is easily checked that X has the required autocovariance function. By the projection theorem, X, — Xn is orthogonal to the collection {Xn—-, : r = 1}, so that E{(Xn — Xn)Xn—r} = 0,7 > 1. Set Xp = OOS, bs Xn—s to obtain that 

a=b,+boa, 0=b,_ a+ bs tbsyia fors > 2, 

**==> picture [368 x 104] intentionally omitted <==**

Clearly E(X) = Oand 

**==> picture [207 x 29] intentionally omitted <==**

so that X is weakly stationary. 

## 9.3 Solutions. Autocovariances and spectra 

1, Itis clear that E(X,) = 0 and var(X,) = 1. Also 

cov(Xm, Xm+tn) = cos(maA) cos{(m + nA} + sin(maA) sin{(m + 2)A} = cos(nd), 

so that X is stutionary, and the spectrum of X is the singleton {A}. 2. Certainly dy (t) = (ef — e— #7) /(2rit), so that E(Xn) = dy (1)dy(1) = 0. Also cov(Xm, Xm+n) = E(XmX m+n) = B(el Ve Ue Vemtohy — y(n), whence X is stationary. Finully, the autocovariance function is e(n) = dy (n) = / el" dF (A), 

whence F is the spectral distribution function. 

357 

[9.3.3]-[9.3.4] Solutions 

Stationary processes 

3. The characteristic functions of these distributions are 

**==> picture [336 x 226] intentionally omitted <==**

It is easily seen that | sin @| < |@|, and therefore the integrand is no larger than 

**==> picture [82 x 24] intentionally omitted <==**

As # — oo, the integrand converges to the function which is zero everywhere except ut the origin, where (by continuity) we may assign it the value 1. [t may be seen, using the dominated convergence theorem, that the integral converges to F (0) — F(0—), the size of the discontinuity of F at the origin, and therefore the variance tends to 0 if and only if F(0) — F(Q—) = 0. Using a similar argument, 1 a-l (0 ‘el — Soe = mf oe ot) dF(A)= <o f gn(a)d F(A) n 7x0 n fm] j=0 (—7 77] where l ifiA = 9, ga)=9(A — eMn(efAima **—** 1]1) ity #0, 

is a bounded sequence of functions which converges as before to the Kronecker delta function 8, . Therefore 

1 n—] — Self) + c(0)(F(O)— F@-)) asin > ov. 

358 

The ergodic theorem 

Solutions [9.4.1]-[9.5.2] 

## 9.4 Solutions. Stochastic integration and the spectral representation 

1. Let Hy be the space of all linear combinations of the X;, and let 4 x be the closure of this space, that is, Hy together with the limits of all mean-square Cauchy-convergent sequences in Hy. All members of Hy have zero mean, and therefore all members of Hx also. Now S(A) € Hy for all, whence E(S(4} — S(jz)) = 0 for all A and ye. 2, First, each Yj; lies in the space Hy containing all linear combinations of the X, and all limits of mean-square Cauchy-convergent sequences of the same form. As in the solution to Exercise (9.4.1), all members of Hy have zero mean, and therefore E(¥,,) = 0 for all m. Secondly, _ git g Wind E(YnYn} = ——- —— fa da = ima. (Yn¥n) L.. Ia FD FQ) ma As for the last part, oe mn git , aj%qj = f ( “ae lau | e™* dSQ)= Xn. 

This proves that such a sequence X, may be expressed as a moving average of an orthonormal sequence. 3. Let Hy be the space of all linear combinations of the X,, together with all limits of (meansquare) Cauchy-convergent sequences of such combinations. Using the result of Problem (7.11.19), all elements in Hy are normally distributed. In particular, all increments of the spectral process are normal. Similarly, al! pairs in Hy are jointly normally distributed, and therefore two members of Hy are independent if and only if they are ancorrelated. Increments of the spectral process have zero means (by Exercise (9.4.1)) and are orthogonal. Therefore they are uncorrelated, and hence independent. 

9.5 Solutions. The ergodic theorem 1. With the usual shift operator r, it is obvious that r~!@ = @, so that @ € 2. Secondly, if A € Z, then +!) = (r—!A)® = AS, whence AS € L. Thirdly, suppose Ay, A2,... € £. Then tr! (Uoa a) — ooLJ rfA; — \joOo Aj, 

so that [7° Aj € J. 

2. The left-hand side is the sum of covariances, c(0) appearing n times, and c(i) appearing 2(m — 7) times for OQ <i <n, in agreement with the right-hand side. Lete > 0. [fej = 77! ar cli) > 9? asj > oc, there exists J such that [@(j) — a*| < € when j = J. Now 

**==> picture [236 x 32] intentionally omitted <==**

asa — oc. Arelated lower bound is proved similarly, and the claim follows since ¢€ (> Q) is arbitrary. 

359 

[9.5.3]-[9.6.3] Solutions 

Stationary processes 

3. It is easily seen that Sy, = 3°79 a; Xa4; constitutes a martingale with respect to the X's, and 

it oO E(S2) = 5° a7BX, ) < Sa? i=0 i=0 whence S,, converges a.s. and in mean square asm — 00. Since the X,, are independent and identically distributed, the sequence Y, is strongly stationary; also E(¥n) = 0, and son! 307, ¥: > Za.s. and in mean, for some random variable Z with mean zero. For any fixed m (= 1), the contribution of X,, X2,..., Xm towards an ¥; is, for large 1, no larger than Cm = Steat + my foe +4)-)%)) f=l Now #7!'Cy > Gas — oo, so that Z is defined in terms of the subsequence Xy.41,¥m4a..-for all m, which is to say that Z is a tail function of a sequence of independent random variables. Therefore Z is a.s. constant, and so Z = Oa.s. 

## 9.6 Solutions. Gaussian processes 

1. The quick way is to observe that ¢ is the autocovariance function of a Poisson process with intensity 1. Alternatively, argue as follows, The sam is unchanged by taking complex conjugates, and hence is real. Therefore it equals 

**==> picture [292 x 68] intentionally omitted <==**

**----- Start of picture text -----**<br>
n , Hn irl i ion 2 i oo [2<br>alts Y aty Y al=Vy([Mal -| ow<br>j=l k= j+l k=jt+l j=l kaj k=j+l |<br>= n - 0/4n 2<br>j=l k=Jj<br>**----- End of picture text -----**<br>


## where fo = 0. 

2. Fors,¢ > 0, X(s) and X(s + 7) have a bivariate normal distribution with zero means, unit variances, and covariance c(t). It is standard (see Problem (4.14.13)) that E(¥(s +14) | X(s)) = cio xXts). Now cls +2) = E(X(0)X(s +9) = B{E(X(0)X(s +1)|X(0), x(s))} = E(XOc(t)X(s)) = els)eQ) by the Markov property. Therefore c satisfies e(s +t) = c(s)c(t), (0) = 1, whence e(s) = c(1)hl = pl, Using the inversion formula, the spectral density function is 

**==> picture [228 x 27] intentionally omitted <==**

Note that % has the same autocovariunce function as a certain autoregressive process. Indeed, stationary Gaussian Markov processes have such a representation. 3. If.X is Gaussian and strongly stationary, then it is weakly stationary since it has a finite variance. Conversely suppose X is Gaussian und weakly stationary. Then c(s,t) = cov(4(s), X¥(t)) depends 

360 

Prablems 

Solutions [9.6.4]-[9.7.2] 

ont —s only. The joint distnbution of X(t, ), X(t), ...,X (f) depends only on the common mean and the covariances c({z;, t;). Now c(4;,1;) depends on #; — t; only, whence X(#)), X (42), -.., X (én) have the same joint distribution ax X(s + f,), X(s + 4),...,X(s + t,). Therefore X is strongly stationary. 

4. (a) lfs,t > 0, we have from Problem (4.14.13) that 

**==> picture [177 x 13] intentionally omitted <==**

whence 

**==> picture [292 x 52] intentionally omitted <==**

by an elementary calculation. (b) Likewise cov(X(s)*, X(s + 2)9) = 3G 4 2c(r)* c(t). 

## 9.7 Solutions to problems 

1, It is easily seen that ¥, = X_ + (a — 6)X,_-1) + BY,-1, whence the autocovariance function ¢ of Y is given by 1+? — p? ; aoe1 ifk = 0, a — gf? = [k|—1 a(1 + af — 6?) B 1x iifk + 0. Set Your = at a; Y,,_; and find the a; for which itis the case that E{(¥,41 — Fn ¥n—k} =0 for k > 0. These equations yield 

**==> picture [264 x 22] intentionally omitted <==**

which have solution a; = a(f — ay for) > 0. 2. The autocorrelation functions of X and ¥ satisfy 

Therefore 

**==> picture [259 x 140] intentionally omitted <==**

361 

(9.7.3]-[9.7.5] Solutions 

Stationary processes 

In the case of exponential smoothing, Gafe!*)} = (1 — 8) /41 — jee!*), so that 

fay = SEOe( — #)? fr @) len,, 1—2pcosa+ pe where ¢c = oF fag is a constant chosen to make this a density function. 3. Consider the sequence {X,,} defined by 

Xn = Yn —¥n = ¥n —@¥n-] — BYn_2Now X, is orthogonal to {¥,_, : & = 1}, so that the X,, are uncorrelated random variables with spectral density function fy(A} = (Qn)7!, 4 € (-7, 2). By the result of Problem (9.7.2), ox fx (a) = op|1 — ae — Be? fy), whence POyy =I TaekoZ/ao2.2— fetid * ccm,* 4. Let {X), : » = 1) be the interarrival times of such a process counted from a time at which a meteorite falls. Then X{,X,,... are independent and distributed as Xz. Let ¥,, be the indicator function of the event {Xj,, = 1 for some m]. Fhen E(¥in Yinto) = PU¥m = 1, Yate = 1) =P mtn = 11 ¥e = DP = 1) = PK, = De where a = P(¥m = 1}. The autocovariance function of ¥ is therefore c(z) = a{P(¥, = 1) — a}, n > O, and F is stationary. The spectral density function of ¥ satisfies 

**==> picture [346 x 258] intentionally omitted <==**

Problems 

Solutions [9.7.6]-[9.7.7]} 

forn > 1. Also 

## E(cos(mU) cos(nUl)) = E{ 3 (cos|(m + n)U] + cos|(m — n)U])} = 0 

ifm #~n. Hence X is stationary with autocorrelation function p(k) = 49, and spectral density function f(A} = (2x)7! for |A| < 2. Finally E{cos(ml/) cos(aU) cos(r/}} = suf (cos[(m + 1)i/] + cos[(m — n)t/]) cos(r uy} = q{o(m +n —r)+p(m—n-—r)} which takes different values in the two cases (m,n,r) = (1, 2,3), (2, 3,4). 6. (a) The increments of N during any collection of intervals {(#;, v;) : 1 < 1% < 1} have the same fdds if all the intervals are shifted by the same constant. Therefore X is strongly stationary. Certainly E(X (t)) = Aq for all t, and the autocovariance function is c(t) = cov (x0) : xi) — { 0A(a—t) **i** ftfO<t<e@. > a, 

Therefore the autocorrelation function is 

**==> picture [117 x 23] intentionally omitted <==**

> which we recognizeas the characteristic functionof the spectral density f(A} = {1—cos(a@A)} /(ari?); see Problems (5.12.27b, 28a). (b) We have that E(X(t}) = 0; furthermore, fors < t, the correlation of X(s) and X(t) is 

**==> picture [257 x 58] intentionally omitted <==**

~ , _ { [s-t411 **i** fsft-l<s<t.<t—l, This depends on t — s only, and therefore X is stationary; X is Gaussian and therefore strongly stationary also. The autocorrelation function is = Oem={tLh **if** |A|lhl <1,> 1, which we recognize as the characteristic function of the density function f(A) = (1 — cosa)/(ar 42), 7. We have from Problem (8.7.1) that the general moving-average process of part (b) is stationary with autocovariance function c(k) = ye i=0 x4 j,k = 0, with the convention thata, =Oifs <0 ors >f. (a) In this case, the autocorrelation function is 

1 ifk =0, a oe) =<{ —, if |k|=1, =4 7 if 0 if [k| > 1, 

363 

[9.7.8}19.7.13] 

Solutions 

Stationary processes 

## whence the 

spectral density function is 

fA)Ay[=] = 7=1 (oO +e0 A; 0)o( +eBo(-))=e--f1+——S)., o(-D) = 321 (1+ 2orTo).COs A Al OA <a . (b} We have that FO 4) = —=F1SDL eM -i ues OW hy == Tay1 Liewal fhi Dlaesieptterpa ja —_ LACM?Inc(O) ko—00 i k where c(0) = Di a? and A(z) = Dy ez) See Problem (9.7.2) also. 8. The spectral density function f is given by the inversion theorem (5.9.1) as f= all201 —90fe e*_, p(tydt under the condition fy |p(t)ldt < 00; see Problem (5.12.20). Now ess2m1 [wold90ox and If(x 1 °° ith +h) — fal Ss 52H feos le" — 1] - |o@)|de. The integrand is dominated by the integrable function 2|o(#)|. Using the dominated convergence theorem, we deduce that | f(x +4) — f(x}| + Oas 4 > 0, uniformly in x. 9, By Exercise (9.5.2), var(a7! 77, Xj) > 07 if Cn = a7! DP) cowl(Xo, Xj) > a”. If cov(Xo, Xn} — Othen C, > O, and the result follows. 10. Let X1, X,... be independent identically distributed random variables with mean yz. The sequence X is stationary, and it is a consequence of the ergodic theorem that avi pet Xj; +> Zas. and in mean, where Z is a tail function of X41, X2,... with mean yz. Using the zero—one law, Z isa.s. constant, and therefore P(Z = 2) = 1. 11. We have from the ergodic theorem that a7! 1% > E(Y | £ as. and in mean, where £ is the o-field of invariant events. The condition of the question is therefore (+) E(Y | £) = E(Y) a.s., for all appropriate ¥. Suppose (+) holds, Pick A € £, and set ¥ = #4 to obtain 74 = Q(A) as. Now /4 takes the values 0 and 1, so that @(A) equals 0 or 1, implying that Q is ergodic. Conversely, suppose @ is ergodic. Then E(Y [ £) is measurable on a trivial o-field, and therefore equals E(¥) a.s. 12. Suppose @ is strongly mixing. If A is an invariant event then A = tr"A. Therefore Q{A} = Q(A Nt—"A) — Q(A)* as 2 — 00, implying that QA) equals 0 or 1, and therefore Q is ergodic. 13, The vector X = (X1, Xz, ...) induces a probubility measure Q on (R?, 81). Since 7 is measurepreserving, Q is stationary. Let ¥ : RY — RB be given by ¥(x) = x, for = (x1, x3,...), and define ¥j@) = ¥¢r'7! (x}) where z is the usual shift operator on R?. The vector ¥ = (¥,, Fo, ...) has the same distributions as the vector X. By the ergodic theorem for Y, 7! SOL, ¥; > ECY | J) as. and in mean, where is the invariant -field of r. It follows that the limit 

][n] i 

364 

Problems 

Solutions [9.7.14]-[9.7.15] 

exists a.s. and in mean. Now &/ = limsup,_,., (a7! “Tt X;) is invariant, since lf< 1 h —. S°(Xi(w) — X;(To)) ¢ = ~{X(@)— X(T"w)} +0 as. ”MG=1 implying that U(w) = U(Ta@) a.s. It follows that U/ is £-measurable, and it is the cuse that Z = U a.s. Take conditional expectations of (*), given £, to obtain U = E(X | £) as. If T is ergodic, then £ is trivial, so that ECX | £) is a.s. constant; therefore E(X | £) = E(X) as. 14.Secondly,If(a, b) C [0, 1), then T~!(a, b) = (5a, 5b) U4 + 5a, 4 + 3b),and thereforeT is measurable. P(T~‘(a, by) = 2(3b — 5a) = b —a = P((a, )), so that 7~! preserves the measure of intervals. The intervals generate B, and it is then standard that T~| preserves the measures of all events. Let A be invariant, in that A = T—)A. LetO << 33 itis easily seen that 7(w) = T(w + 3). Therefore @ € A if and only if@ + 5 € A, implying that AM[4, 1) = 3 + {AM [, 3)}; hence PANE) = 5P(A)=P(A(E) — for EF = (0, 5), [5, 1). This proves that A is independent of both [0, » and [5 , 1). Asimilar proof gives that A is independent of any set £ which is, for some 7, the union ofintervals of the form [k2~” , (k+1)27") forO < k < 2". lt is a fundamental result of measure theory that there exists a sequence £1, E>, ... of events such that (a) Ep, is of the above form, for each x, (b} P(A A E,) > Oasn > 20. Choosing the £, accordingly, it follows that 

P(A M Ey) = P(AVP( En) > P(A? by independence, (P(A M En) — P(A)| < P(A A En) > 0. Therefore P(A) = P(A)? so that P(A) equals 0 or 1. For » € Q, expand w in base 2, # = 0.)@.--, and define Y(w) = w. It is easily seen that ¥(T"—1@) = wp_, whence the ergodic theorem (Problem (9.7.13)) yields that nv! re a; > 4 as n —> oo for all w in some event of probability 1. 15. We may as well assume that 0 < a < 1. Let T : [0,1) > [0, 1) be given by T(x) =x+a@ (mod 1). It is easily seen that 7 is invertible and measure-preserving. Furthermore 7(X) is uniform on [0, 1], and it follows that the sequence Z;, Z2,... has the same fdds as 23, Z3,..., which is to say that Z is stationary. It therefore suffices to prove that T is an ergodic shift, since this will imply by the ergodic theorem that =n*1< $7 Z) > E(Z) = fQ 1 g(u) du. j=) We use Fourier analysis. Let A be an invariant subset of [0, 1). The indicator function of A has a Fourier series: oo (*) Ia(e)~ SO anen(x) n=--00 where en,(x) = e2Tinx and 1 | 1 aq,= — La(x)e_p(x)dx = — | e-n(x) dx. 27 Jo Qn JA 

365 

(9.7.16]19.7.18] Solutions 

Stationary processes 

Similarly the indicator function of T~' A has a Fourier series, 

**==> picture [92 x 20] intentionally omitted <==**

**----- Start of picture text -----**<br>
Tp-1,(®) ~ D0 bnen(x)<br>i)<br>**----- End of picture text -----**<br>


where, using the substitution y = T(x), 

> by = ——an1 fJo Tp-1| 4 (4)e—n(x) dx = a2m1 Jo ! Ia(ye-n(T 1 (yw) dy = ane—2n ine , since ép,(¥ — a) = e 2KiIMe eo) Cy). Therefore 7,1 , has Fourier series Fp ge) ~ Yeanen (x). tT 

Now I4 = I,_1, since A is invariant. We compare the previous formula with that of (*}, and deduce that a, — e~2"'"% gq for all x. Since & is irrational, it follows that e, —Oifn # 0, and therefore 4 has Fourier series ag, a constant, Therefore /4 is a.s. constant, which is to say that either P(A} = 0 orP(A) = 1. 

16. Let Gs(z) = E(z*™), the probability generating function of X(r). Since X has stationary independent increments, for any 7 (> 1}, X(¢) may be expressed as the sum 

**==> picture [147 x 28] intentionally omitted <==**

of independent identically distributed variables, Hence X(t) is infinitely divisible. By Problem (5.12.13), we may write 

## (*) 

## Gr(z) =e MON AGY 

for some probability generating function A, and some 4.(f). Similarly, X(s +2) = X(s}+ {Xe +2) —X(s)}, whence Gy4,{z2) = Gs(z}G,(z), implying that Gr(z) = e#(2)t for some j4(z); we have used a little monotonicity here. Combining this with (*), we obtain that G;(z} — e~#U ACH tor some A. Finally, X(t} has yamps of unit magnitude only, whence the probability generating function A is given by A(z) = z. 

17, (a) We have that 

(*) X(t) -— XO) = {X(s}-— XO} +{XM-X(s)}, OKs <t, 

whence, by stationarity, 

{m(t) — m(O)} = {m(s) — m(O)} + {me — 5) — m(O)}. 

Now mi is continuous, so that m(t} — m(O} = St, t > 0, for some J; see Problem (4.14.5). (b) Take variances of (x) to obtain u(t) = v(s) + v(t — 5), 0 <5 <2, whence u(r) — ot for some 2 a. 

18. In the context of this chapter, a process Z is a standard Wiener process if it is Gaussian with Z(Q) = 0, with zero means, and autocovariance function e(s, ¢) = min{s, t}. 

366 

Problems 

Solutions [9.7.19]-[9.7.20] 

(a) Z(t) = eW (t/a) satisfies Z(0) = 0, E(Z(z)) = 0, and 

cov(Z(s), Z(t)) =o? min{s/a”, t/a7} = min{s, £}. 

(b} The only calculation of any interest here is 

cov(W(s + a@)—W(a), W(t + a) — Wea) =c{s ta,t+a)—e(a,t+a)—cls +a@,a)+cla, @) =(sta)—a-—ao+a=s, sir. 

{c) V(0) = 0, and E(V(¢}) = @. Finally, ifs,2 > 0, cov(V(s), V(t) = steov(W(1/s), WC/t}) = st min{I/s, 1/t} = min{e, 5}. 

{d) ZG) = Wd) — WC] — £4) satisfies 2(0) = 0, E(Z(t}} = 0. Also Z is Gaussian, and 

cov(Z(s), Z()) =1-(1—s)—-(1—#)4+ minf{l —s,1-74} = minfs, ¢}, O<s,r<l. 

19, The process W has stationary independent increments, and G(t) = E{| W(1)/7) satisfies G(t) = t -» Gast -> 0; hence to (wu) d W(u) is weil defined for any ¢ satisfying 

**==> picture [301 x 59] intentionally omitted <==**

**==> picture [205 x 30] intentionally omitted <==**

However §,(t) = W(t) for all #, and therefore §,,(f} ms, Wir)asn — oc. Finally, ¥ (sy) is the limit (in mean-square) of a sequence of nonmnal random variables with mean 0, and therefore is Gaussian with mean 0. If s < r, 

**==> picture [251 x 47] intentionally omitted <==**

¥ is an Ornstein-—Uhlenbeck process. 20. (a2) Wor is (0, 7), so that 

**==> picture [192 x 49] intentionally omitted <==**

367 

[9.7.21]}-[9.7.21] Solutions 

Stationary processes 

The process X is never negative, and therefore it is not Gaussian. It is Markoy since, if s < ¢ and B is an event defined in terms of {X (wu) : # < s}, then the conditional distribution function of X (1) satisfies P(X) < y|XGs} =x, B) =P(XG) <y Wo) =x, B)P(W(s) = x | Xs) = x, B) + P(X(t) < y| Wes) = —x, B)P(WOs) = —x | X65) = x, B) = 3{P(X) < y|WO) =x) +P(XO sy Ws) =—2}}, which does not depend on 2. (b) Certainly, E(¥(¥(t))tt) = [oewo meeeBatet 1,22!) gy a et,1 Secondly, W(s} + Wit) = 2W(s) + (Wir) — Wis)} is NCO, 3s +2) ifs < ¢, implying that E(Y(S)¥@) =E (eMOTWO) — er1 Gst0, and therefore cov(¥(s}, ¥(t}) = 2st)' _ erty‘ scr. W (1) is V(0, 1), and therefore ¥ (1) has the log-normal distribution. Theretore Y is not Gaussian. It is Markov since W is Markov, and ¥(¢) is a one—one function of Wf). (c} We shall assume that the random function W is as. continuous, a point to which we return in Chapter 13. Certainly, 

**==> picture [368 x 157] intentionally omitted <==**

each such summation being normal. The limit of normal variables is normal (see Problem (7.11.19)), and therefore 7(7) is normal. The limit in (*) exists a.s., and hence in probability. By an appeal to (7.11.19b), pairs (2s), 2(£)) are bivariate normal, and a similar argument is valid for all n-tuples of the Z(n). The process Z is not Markov. An increment Z(t) — Z(s) depends very much on W(s} = Z'(s), and the collection {Z(z) : a < s} contains much information about 7’(s) in excess of the information contained in the single value Z(s). 21, Let U; = X(t;). The random yariubles A = U,, B = Uz — U,, C = Uy — Ua, D= Uy — U3 are independent and normal with zero means and respective variances ¢), #2 — tf], f3 —t2,%4 — 23. The Jacobian of the transformation is 1, and it follows that |, 0), U3, U4 have joint density function 1 futw)edet (290) 4/11 fz — 81) (tg — 82)(tq — 83) 368 

Solutions [9.7.22]-[9.7.22] 

## Problems 

**==> picture [283 x 107] intentionally omitted <==**

**----- Start of picture text -----**<br>
wales 2 2 2 2<br>ga ulth, M2a  Te",— i  Usuy—uHa)a | haoug  3)"—<br>fy fg — ty fy —% fg — 43<br>Likewise U7, and U4 have joint density function<br>-iR 2 2<br>—- e2 h R uy in {4 — 41)<br>2m ¥ poeti (t4 — t1) «=©6Where = 4*4+—--.4ty<br>Hence the joint density function of (> and U3, given U/) = U4 = 0, is<br>**----- End of picture text -----**<br>


## where 

**==> picture [175 x 73] intentionally omitted <==**

Now g is the density function of a bivariate normal distribution with zero means, marginal variances 

and correlation 

**==> picture [198 x 67] intentionally omitted <==**

See also Exercise (8.5.2). 22. (a} The random variables {7;(x) : 1 < j < m} are independent, so that E(Fatxy) 1 x(1—x) =x, var( Fn(x)) = - var(f) (x)} = a By the central limit theorem, ./a{F,(x) — x} x, ¥(x)}, where ¥ (x) is V(O, x(1 — x)). (b) The limit distribution is multivariate normal. There are general methods for showing this, and here isa sketch. If0 = x] < xg < 1, then the number M3 (= nF(x2)) of the J; not greater than x9 18 approximately N(x, 4x90] — x9)). Conditional on {4f2 = m}, the number 44, = aF(x,} is approximately N(mu, mu(1 — w)) where w = x)/x9. It is now a small exercise to see that the pair (44, Afz) is approximately bivariate normal with means #x/, #.x2, with variances ax){1 — x), nxo(1 — x2), and such that E(M, Mz) = E{ MjE(M, | Mo)} = E( Moxy /22) ~ xi(1 — x2) + 0? x142, whence cov(Af;, M3) ~ ax,(1 — x3). It follows similarly that the limit of the general collection is multivariate normal with mean O, variances x;(1 — x;), and covariances cj; = x;(1 — x;). fc) The autocovuriance function of the limit distribution is c{s,f} = min{s,¢} — st, whereas, for Q<s <1 <1, we have that cov(Z(s), Z()) =s5 —fs — 8+ 51 = min{s, t} — sr. It may be shown that the limit of the process { /a(Fy(x) — x): > 1} exists as — oo, ina certain sense, the limit being a Brownian bridge; such a limit theorem for processes is called a ‘functional limit theorem’. 

369 

## Renewals 

## 10.1 Solutions. The renewal equation 

1. Since E{X,) > 0, there exists « (> 0) such that P(X] > €) > €. Let X} = f(x, >e}, and denote by A’ the related renewal process. Now N(t) < A(t), so that E(e9N®) < Eye?) for 6 > 0. Let Z, be the number of renewals (in V’) between the times at which A’ reaches the values (m — Le and me. The 2’s are independent with E(e0 .7m) = ——_—__.,eet 1if(1—e)e”-—éje <I,<1 1d —ee whence E(e®"’®) < (ee#{1 — (1 —ee9} |)!” for sufficiently small positive 8. 2. Let X be the time of the first arrival. If X) > s, then W = s. On the other hand if X, < s, then the process starts off afresh at the new starting time X,. Therefore, by conditioning on the value of Xi, Fy (x) -{0Oo PCW <x |X) =ajdF (x) -/0 & POW <x -wdFiuy+ fF oe 1. d F(x) -[0Ay P(W <x—n)dF(u) + {1 — Fs} 

**==> picture [369 x 89] intentionally omitted <==**

This renewal-type equation may be solved in the usual way by the method cf Laplace—Stieltjes transforms. We have that Fy, = H* + FQ, F*, whence Fy, — A*/(1 — F*). If N is a Poisson process then F(x} = 1 — e—4*. In this case 

**==> picture [280 x 88] intentionally omitted <==**

Limit theorems 

Solutions [16.1.3]-{10.2.2] 

so that 

FEL)[=][ Ci] A+ De eehres 8 + ae 48) Finally, replace @ with —#, and differentiate to find the mean. 3. We have as usual that P(N (¢) = 2) = PCS, < ¢)} — P(S,41 <1). Inthe respective cases, 

**==> picture [305 x 58] intentionally omitted <==**

. 

4. By conditioning on X), m(t} = E(.N(t)) satisfies t t mo) = [|0 (Q+ma—x)de=4 f0 mix)dx, OQ<re<l. Hence m’ = 1 + m, with solution m(¢} = e' — 1, for < ¢ < 1. (Por larger values of t, mz) = 1+ ih mit — x} dx, and a tiresome iteration is in principle possible.) With v(t) = E(N(1)7), vi) = 0[ t [u(t — x) + Ime — x)4+ 1] dx =t 4 2¢e' —¢-1) + [0 t vixjdx, O<t< 1. Wence v’ = v + 2e' — 1, with solution v(t} = 1 — e” + 2te’ ford xt = 1. 

## 10.2 Solutions. Limit theorems 

1. Let Z; be the number of passengers in the ith plane, and assume that the 2; are independent of each other and of the arrival process. The number of passengers who have arrived by time f is si) = TNO Z;. Now 

**==> picture [152 x 22] intentionally omitted <==**

by the law of the large numbers, since N(z)/t > |/pas.,and Nit) > coas. 

2. We have that ET) oo 2 x = E (S Ziliw>i) = EZ man) +2 DY) E(ZiZMazj) i=l f=! Isic fang since Lagmi fis j} = Ttaeivjy,Where i Vv jf = max{i, 7]. Now E(Z? >a) = E(Z?fsi—1e) = E(Z})P(M > 8), since {Af < ¢ — 1} is defined im terms of 2,, Z3,..., 2;,, and is therefore independent of 2;. Similarly E(Z;Z; fsjj) = E(ZE(Zilqar>j}) = Oifi <j. It follows that 

**==> picture [234 x 28] intentionally omitted <==**

371 

[10.2.3]-[10.2.5] Solutions 

Renewais 

3. (i} The shortest way is to observe that V(t} + £ is a stopping time if k > 1. Alternatively, we have by Wald’s equation that E(Ty (41) = et (t} + 1). Also E(Xvese) =E{E(Xwayse| NOY} =u. k= 2, and therefore, for & > 1, k EtTy (yeh) = ECTrey4i) + s° E(Xwejpj) = we (md) + &). j=2 (ii) Sappose p # 1 and Px ifa =, =a)={ 7l-p **i** fa=2. Thenzt = 2-— p #1. Also E(Tyy) = 1 — PEC [| NC) = 0) + pECh | NC) = 1) = p, whereas (1) = p. Therefore E(Ty iy) % fam (1). 4, Let V(t) = N(t) + 1, and let W,, Wo, ... be defined inductively as follows. Wy = V1), Wo is obtained similarly to W) but relative to the renewal process starling at the V(1)th renewal, i.e. at time Ty (1341, and Wy, is obtained similarly: Wh = NUTx,) + I~ Nix, 41, n>[2,] where X,, = W,+We+---+W,. Foreacha, W, is independent ofthe sequence W,, W2,..., Wat, and therefore the W,, are independent copies of V(1). It is casily seen, by measuring the time-intervals covered, that V(t} < ye W;, and hence 1 ee -Var)<t - > W,; -> ECVE) a.s, and in mcan, asf —* 90, bey It follows that the family fm! EL Weim = 1} is uniformly integrable (sec Theorem (7.10.3)). Now A(t} <= V(t), and so {N(t}/t : 2 = O} is uniformly integrable also. Since N(t)/t a je |, it follows by uniform integrability that there is also convergence in mean. 5. (a) Using the fact that PLN (rt) = &) = POS, < +) — PCSy41 < 2), we find that K(sN@))a — [0 oo(>M=0ee) s*P(N() = ker dt fea] oO = So st {{ [P(S, <4) — PCSgy1 = Pjvev"! ar} . poo a By integration by parts, {¢° P(S; < t)ve dt = M(—v)* for& > 0. Therefore, Es8FyeNO) = DtkotoO him{M —w*vy —— wc—v)Mo}kth == 1 -— M(-v) ; (b) In this case,: E(s¥ 7) =— He?) =— My(a(s—1)}).— When T has the given gamma distist **ribu** tition, Mr (6) = {v/(v —@)}?, and BVM) fa] b — (=va } ( _ ASva ) ; The coefficient of s* may be found by use of the binomial theorem. 

372 

Excess life 

Solutions [10.3.1]-[10.3.3] 

## 10.3 Solutions. Excess life 

1. Letg(y) = P(E) > y), assumed not to depend ont. By the integral equation for the distribution of E(t), 

gy} = 1—- Fa@+y)4+ gy) f ' dF(x). Write A(x) = 1 — F(x) to obtain e(~)A(t) = A(t + y), for y,t > O. With t = 0, we have that &(y)n(0) = Ay), whence e(y) = A(y)/h(O) satisfics g(t + y) = g(f)gy), for y,¢ > 0. Now gis left-continuous, and we deduce as usual that g(t) = e* for some 4. Hence F(t) = 1 — e7*, and the renewal process is a Poisson process. 2. (a) Examine a sample path of £. If E(r) = x, then the sample path decreases (with slope —1) until it reaches the value 0, at which point it jumps to a height X, where X is the next interarrivai time. Since X is independent of all previous interarrival times, the process is Markovian. (b) In contrast, C has sample paths which increase (with slope 1) until a renewal occurs, at which they drop to 0. If C(s) = x and, in addition, we know the entire history of the proccss up to time s, the time of the next renewal depends only on the length of the spent period (i.e., x} of the interarrival time in process, Hence C is Markovian. 

3. (a) We have that 

(x) P(EW) < y)=Fe+y- f f Gt + y — x)dm(x) where G(u}) = | — F(u). Check the conditions of the key renewal theorem (10.2.7): g(t) = G(t+ y) satisfies: (i) git) = Q, Gi) fo° g(t)dt < fool — F(u)]du = F(X) < 00, (iii} g is non-increasing. We conclude, by that theorem, that ie y | [90lim P(E(t) < y) =1~— -{fBR JO a(xjdx = |40 —[l& — Fix) dx. (b) Integrating by parts, [OooO *#yr 11 - F@)ldx = ~uso1 |oo FTrtyrtlary) = Ee(rBOLyrtl+ 1) See Exercise (4.3.3). {c) As in Exercise (4.3.3), we have that E(£(1)"} = for ry’—|P(E(t) > y) dy, implying by (x) that E(E(t)") = E({(X) —1)*)") +fy=02 |a=0ft ry’ P(X, > t+ y — x) dm(x) dy, 

**==> picture [310 x 112] intentionally omitted <==**

373 

(10.3.4]-[10.3.5} Solutions 

Renewals 

4. We have that 

whence 

P(E(t) > y|C) =x) = P(X, > y+x |X, >x)= 171-—Fi(yt+xFO +2) 1 — F(x) E(£(t)|(E)|C@)C(t) =x) = © ———_1— Fly+ x) dy = ——_—__..E{(X1— x)t} = +) [ 1-Fa) 1-F@) 

5. (a) Apply Exercise (10.2.2) to the sequence X; — jz, 1 <i < 00, to obtain var(7ygqty — WM (1) = o*E(M(t)). (b) Clearly Tyg(y) = ¢ + E(t), where £ is excess lifetime, and hence pM(z) = (t+ E(t) — (Tay) — #M(t)), implying in turn that 

## (*) 

u? var(M(t)) = var(E (1) + var(Su7)) — 2cov(E(t), Saqy)s 

where Sua) = Tuy — uM (it). Now 

**==> picture [179 x 25] intentionally omitted <==**

if E(X}) < 00 (sce Exercise (10.3.3c)), implying that 

. 

## (+%) 

1 ; var(£(t)) -+ 0 asi —> oo. 

This is valid under the weaker assumption that E(X 2) < oc, as the following argument shows. By Exercise (10.3.3c), 

**==> picture [148 x 23] intentionally omitted <==**

where a(u) = E({(X, — ut }2). Now use the key renewal theorem together with the fact that a(t) < E(X?2x,24}) > Oast > oo. Using the Cauchy—Schwarz inequality, 

**==> picture [202 x 20] intentionally omitted <==**

as t —> ©, by part (a) and («*). Returning to (*), we have that 

**==> picture [183 x 27] intentionally omitted <==**

374 

Renewal-reward processes 

Solutions [10.4.1]-[10.5.3] 

## 10.4 Solution. Applications 

1. Visualize a renewal as arriving after two stages, type 1 stages being exponential parameter A and type 2 stages being exponential parameter jz. The ‘stage’ process is the flip-flop two-state Markov process of Exercise (6.9.1). With an obvious notation, 

**==> picture [134 x 21] intentionally omitted <==**

Hence the excess lifetime distribution is a mixture of the exponential distribution with parameter ;:, and the distribution of the sum of two exponential random variables, thus, 

## few (x) = pring) t+ = put)pe™, 

where g(x) is the density function of a typical interarrival time. By Wald’s equation, 

**==> picture [322 x 77] intentionally omitted <==**

## 10.5 Solutions. Renewal—reward processes 

1. Suppose, at time s, you are paid a reward at rate u(X(s)). By Theorem (10.5.10), equation (10.5.7), and Exercise (6.9.1 1b), (*) -{11 fy ff IO=s—j;;dS as.—> -—-18}1 8) =%;.J Suppose [z{i)| < K < co for alli € S, and let F be a finite subset of the state space. Then lt ff = . xo. fl fF 7 7 u{X{s)) ds — Soimuti) — ypi u(i) 7 F Lx (s)=i} 48 —'Mi < Ky);ier! 1|YOff Lx (s)=iy2S — Tj| + K ( rnt— TF) + KYO,igF where 7;(F) is the total time spent in F up to time rt. Take the limit as t + 90 using (*), and then as F + S, to obtain the required result. 

2. Suppose you are paid a reward at unit rate during every intcrarrival time of type X, i.c., at all times ¢ at which M(r) is even. By the renewal-reward theorem (1{).5.1}, 

1 ft as, E(reward during interarrival time) EX, — f Itm¢s) iseven} €§ > —=7—— t Jo E(length of interarrival time) EX, + EY; 

3. Suppose, at time ¢, you are paid a reward at rate C(t). The expected reward during an interval (cycle) of length X is ie sds= $x? since the age C is the same at the time s into the interval. The 375 

(10.5.4]-[10.6.3] Solutions 

Renewals 

result follows by the renewal-reward theorem (10.5.1) and equation (10.5.7). The same conclusion is valid for the excess lifetime £(s), the integral in this case being fe (X —sjds = 4x? 4, Suppose Xy = jf. Let V) = minfa = 1: Xy = jf, Xm =k forsome | < m < a}, the first visit to j subsequent to a visit to k, and let V-,, = minfe > Ve: X_ = j, Xm = & for some V+ 1 < m <a}. The V, are the times of a renewal process. Suppose a reward of one ecu is paid at every visit tok. By the renewal-reward theorem and equation (10.5.7), (*) ; W-1 = melmV | Xo= 7) 2 ix ,j=km4) ). By considering the time of the first visit to £, E(¥) | Xo = J) = EC | XQ = JY+ ECR | XQ = &). The latter expectation in (+) is the mean of a random variable N having the geometric distribution P(N =a) = p(l — py"! forn > 1, where p = PCT) < Te | Xp = &). Since E(N) = pl, we deduce as required that Fee DeoE(%, V/P(F)| Xo = <f) Ty+ EGG| Xo |=Xo*) = 4%) 

## 10.6 Solutions to problems 

1, (a) For any #, PIN (ft) < #) = PCT, > 1) > Oast > oe. (b) Hither use Exercise (19.1.1), or argue as follows. Since 2 > 0, there exists € (> 0) such that P(X, > €) > 0. For allan, 

PUT, < ne) = 1 — T(t, > ne} <= 1 — P(X) > €)" < J, 

so that, if¢ > 0, there exists m = n(t} such that P(T, < ¢) < 1. Fix ¢ and let # be chosen accordingly. Any positive integer & may be expressed in the form k=an+ Sf where < 6 <n. Now P(X, <6) < PCT, <1)" foran <k < (2+ 13a, and hence os oo mt) = > PT <t) < Do aPT_ <1)" < c. k=1 os (c) It is easiest to ase Exercise (10.1.1), which implies the stronger conclusion that the moment generating function of N(r) is finite in a ncighbourhood of the origin. 2. (i) Condition on X, to obtain 

u(t) = [o t E{(N(t — 4) + 1)"} , dF tu) =/ff] t {u(t — #) + 2mt — uw) + PP d Fu). Take Laplacc—Sticltjes transforms to find that v* = (v* + 2m* + 1)F*, where m* = F* + m* F* as usual, Therefore v* = m*(1 + 2m), which may be inverted to obtain the required integral equation. (ii) If V is a Poisson process with intensity A, then w(t) = Ar, and therefore u(t) = Qt)? +g. 3. Fixx € RB. Then P N(®)NQ@)-—@Vtot/us = (/) >x/=P (we > (fu) +xy102/4°)>. 4 = PT = 1) 376 

Problems 

Solutions [10.6.4]-[10.6.7] 

**==> picture [279 x 146] intentionally omitted <==**

**----- Start of picture text -----**<br>
where a(t) = | (r/ie) txvfrot fpr. Now,<br>Ta) <f)=— Py oe <x __WH |,<br>F(T, 39) ( Tag)a./a(t) — walt) ~ ot —gaf tt} a )<br>However a{t) ~ 1/y ast —» oo, and therefore<br>f= Halt)<br>———- > t— 90<br>a/fatt) —x ast — 90,<br>implying by the usual central limit theorem that<br>Fr N(t)—(taac) f /p) > xe} —> D(x) asi<br>vitor [fp] —» co<br>**----- End of picture text -----**<br>


where ? is the V(0, 1) distribution function. An alternative proof makes use of Anscombe’s theorem (7.11.28). 

4, We have that, for y =f, 

**==> picture [267 x 42] intentionally omitted <==**

by Exercise (10.3.3a). The current and excess lifetimes have the same asymptotic distributions. 

5. Using the lack-of-memory property of the Poisson process, the current lifetime C (7) is independent of the excess lifetime # (7), the latter being exponentially distributed with parameter A. To derive the density function of C(t) either solve (without difficulty in this case) the relevant integral equation, or argue as follows. Looking backwards in time from ft, the arrival process looks like a Poisson process up to distance ¢ (at the origin) where it stops. Thercfore C(t) may be expressed as min{Z, 1} where Z is exponential with parameter A; hence 

desp ae oeifs <f, y= foo) { 0 ifs > f, and (C(t) = 1) = e*!. Now P(t) = C(t) + E(t), whose distribution is easily found (by the convolution formula) to be as given. 6. The ith interarrival time may be expressed in the form T + Z; where Z; is exponential with parameter 4. In addition, Z|, 22, ... are independent, by the lack-of-memory property. Now 1- Fix) =P(T + Z, > x) =WZ,>x—-T) =e OD), x> Tf. Taking into account the (conventional) dead period beginning at time 0, we have that k . p(Wa) > 8) =P(er + i=l7, <:) = P(NG —&T) =k), t> kT, where N is a Poisson process, 7. We have that ¥; = £ + K(L) where L is the length of the dead period beginning at 0, and E(L) is the excess lifetime at L. Therefore, conditioning on £, P(X) <x) = /0[ x P(EQ) <x -1) dF, Q). 

377 

[10.6.8]-[10.6.10] Solutions 

Renewals 

We have that 

**==> picture [112 x 74] intentionally omitted <==**

**==> picture [114 x 21] intentionally omitted <==**

By the renewal equation, 

**==> picture [331 x 150] intentionally omitted <==**

whence, by subtraction, 

It follows that 

using integration by parts. The term in square brackets cquals 0. 

8. (a} Each interarrival time has the same distribution as the sam of two independentrandom variables with the exponential distribution. Therefore A(t) has the same distribution as LM (t)| where M isa Poisson process with intensity 4. Therefore m(t) = SE(M(t)) — sP(M(s) is odd). Now E(M (1) = At, and 00 Intl pA P(M(A410) (1) isis; odd}odd) = »=(ALTQntye 28L—Aty MEL3 gwOe)_ My, With more work, one may establish the probability generating function of N(t}. (b} Doing part (4) as above, one may see that m(t) = mr). 

9% Clearly C() and £(#) are independent if the process N is a Poisson process. Converscly, suppose that C(t) and £(r) are independent, for each fixed choice of ¢. The event {C(} = y} M(E( = x} occurs if and only if A(t — y) > x + y. Therefore 

## P(CQ) = WP(E@ =x) =P(L@-—y)=xty). 

Take the limit as ¢ -> oo, remembering Excercise (10.3.3) and Problem (10.6.4), to obtain that GUy)Gi) = Gia 4+ y)ifx, y = 0, where Gs) =|wu 22)—[lfh — FQ) dv. 

Now 1 — G is a distribution function, and hence has the lack-of-memory property (Problem (4.14.5), implying that G(u) = e—** for some A. This implies in turn that [1 — F(}]/p = —G’(n) = ae whence g = 1/a and F{u) = 1 — gfe, 

10. Clearly 4 is a renewal process if 2 is Poisson. Suppose that 4’ is a renewal process, and write 4 for the intensity of NV), and 2 for the interarrival time distribution of Nz. By considering the time 4%, to the first arrival of VV, 

(*) 1— F(x) = P(N, (x) = N(x) = 0) =e “7 (1 — Fy(x)). 

378 

Problems 

Solutions [10.6.11]-{10.6.12} 

Writing £, £; for the excess lifetimes of N, Nj, we have that P(E(t) > x) = P(E,@) > x, Ex(t) > x) = e-** P(E x(t) > x). Take the limit as ¢ — 90, using Exercise (10.3.3), to find that flc —|1— F(w)|du =e ** |Jx —[1—22 Fo{u)] du, where 442 Is the mean of F>. Differentiate, and use (+), to obtain eT| —hX = aaaAx fo“dl 1 - Faw )idut 1e** — ye fh x #2 2 which simplifies to give 1 — Fo(x) = cfr n — Fo()|du where c = Au /(2 — jz); this integral equation has solution F2(x) = 1 — e~%. 11. (i) Taking transforms of the renewal equation in the usual way, we find thut 

**==> picture [130 x 23] intentionally omitted <==**

## where 

F*(6) = K(e*1) = 1 — Oy + 507(u? +07) + 067) as @ — 0. Substitute this into the above expression to obtain * ] m*(8) = ——______-____ — Out] — xO( +o°/e) + O(8)} 

and expand to obtain the given expression. A formal inversion yiclds the expression for m. (ii) The transform of the right-hand side of the integral equation is 

**==> picture [368 x 102] intentionally omitted <==**

by Exercise (10.3.3b). Therefore, 

**==> picture [126 x 26] intentionally omitted <==**

12. (i) Conditioning on X1, we obtain 

**==> picture [146 x 42] intentionally omitted <==**

(10.6.13)-[10.6.16] Solutions 

Renewals 

Therefore m@* — Fo 4 m* FO Alsom* — F* +m*#*, so that de F* () =F da 1+—— ]. nt (+75) whence m@* = F4* + m"* F* the transform of the given integral equation. (ii) Arguing as in Problem (10.6.2), yt — FoR og*RO 4 yt FO where p* = F*(142m")/(1—F*) is the corresponding object in the ordinary renewal process. We climinate v* to find that de FO(1 + 2m*) de + 

by («}, Now invert. 

13. Taking into account the structure of the process, it suffices to deal with the case / = 1. Refer to Example (10.4.22) for the basic notation and analysis. It is easily seen that 8 = (v — 1)A. Now F(t) =1—e7'*", Solve the renewal equation (10.4.24) to obtain é a(t) — =h@) +f At — x) dm{x) where m(x} = vAx is the renewal function associated with the interarrival time distribution F. Therefore g(t) = 1, and m(t) = e?!. 14, We have from Lemma (10.4.5) that p* = 1— F3 + p*F*, where F* = FP FF. Solve to obtain 1— FPF 

15. The first locked period begins at the time of arrival of the first particle. Since all future cvents may be timed relative to this arrival time, we may take this time to be 0. We shall therefore assume that a particle arrives at 0; call this the Oth particle, with locking time ¥p, We shail condition on the time X, of the arrival of the next particle. Now Pu F(X t if uw > ¢, >1|Xi=u) ={ Pi¥yODT> wh’ > t—4u) **i** fa <2, 

where L' has the same distribution as £; the second part is a consequence of the fact that the process ‘restarts’ at each arrival. Therefore 

PL > t) = (1— G)) P(X, > 2) +f0 f PUL > t—u}(1— G(u))fy, @) du, the required integral cquation. If G(x) = 1 — e-#*, the solution is P(x > f) = e #*, so that Z has the same distribution as the locking times of individual particles. This striking fact may be attributed to the lack-of-memory property of the exponential distribution. 16. (a) It is clear that A¥(tp) is a renewal process whose interarrival times are distributed as X) + Xyg+-:-+Xp where P(R =r = pg! forr > 1. It follows that M{t) is a renewal process whose first interarrival time X(p) =int{t: Mi = 1} = p inf{t : M(tp) = 1} 

380 

Problems 

Sclutions [10.6.17]-[10.6.19] 

has distribution function 

0 P(X(p) <x) = SOP(R=N)F,(x/p). r=! (b) The characteristic function @, of F, is given by fe] 00 feed éplt)}? = > Pqrol | ev int dF (t/p)= ) pq rol O{pt) r = 7pe(p) 2 —00 2 | — qo(pt) where @ is the characteristic function of fF. Now @(pt) = 1+ ijpt+o(p) as p | O, so that @p(t)[1][=] 1+[ arn,] ippt + o(p)[Ge][FELL:] 1+ of) | —iyt + 001} 1 —ipet as p | 0. The limit is the characteristic function of the exponential distribution with mean y., and the continuity theorem tells us that the process M converges in distribution as p | 0 to a Poisson process with intensity 1/y (in the sense that the interarrival time distribution converges to the appropriate limit). {c} If M and W have the same fdds, then dp(t) = ¢(¢), which implies that#( pt) = A(t) /Cp + (2). Hence y(t} = pty! satisfies (pr) = q+ pit) forr € R. Now }/ is continuous, and it follows as inthe solution to Problem (5.12.15) that y has the form y(t) = 1+8¢, implying that@(z) = +g)! for some f € C. The only characteristic function of this form is that of an cxponcntial distribution, and the claim follows. 17. (a) Let NV (2) be the number of times the sequence hus been typed up to the tth keystroke. Then 4V is arenewal process whose interarrival times have the required mean j2; we have that E(N (t))/t > po ast > oo, Now each epoch of time marks the completion of such a sequence with probability (mo), so Lhal 1 iz 1 \/4 1 \l4 —E(N(G)) = — a —» |—st : SENG) >> (a) (a) ast + n=14 implyinga q[that] =— 10*°.ped The problem with ‘omo’ is ‘omomo’ (i.c., appearances may overlap). Let us call an epoch of time a ‘renewal point’ if ii marks the completion of the word ‘omo’, disjoint from the words completed at previous renewal points. In each appearance of ‘omo’, either the first ‘o’ or the second ‘o’ (but not both) is a renewal point. Therefore the probability w,, that 7 is a renewal point, satisfies (mo) = ity t+ ty —-2(Ty)”- Average this over # to obtain (00)ive = mFig {tates (00)1\?] Aue1 1714? (a) and therefore z — 10° + 107. (b) (i) Arguing as for ‘omo’, we oblain pe = lin t+ Ppp + pr ty_2, whence ps =(it+tpt+ p?)/ it. Gi) Similarly, p?g = up + pqut,—2, so that = (1 + pq)/(p7q). 18. The fdds of {N(a) — Nt): a > ¢} depend on the distributions of #(t} and of the interarrival times. In a stationary renewal process, the distribution of E(t) does not depend on the value of :, whence {V(#) — N(r) : a > 2} has the same fdds as {NG} : 4 > O}, implying that X is strongly stationary. 

19. We use the renewal-reward theorem. The mean time between expeditions is By, and this is the mean length of a cycle of the process. The mean cost of keeping the bears during a cycle is 4 BB — Dey, whence the long-run average cost is {@ + BCR — Dew /2}/( Bp). 

381 

## Queues 

## 11.2 Solutions. M/M/1 

**==> picture [369 x 108] intentionally omitted <==**

2. (i) This continuous-time walk is a Markov chain with generator given by go) = 9%, 8antl = O,0/C1 + p) and gy ,»—-) = O,/(1 + 9) for n > 1, other off-diagonal terms being 0. Such a process is reversible in equilibrium (see Problem (6.15.16)), and its stationary distribution v must satisfy VaSantl = Ya+18n+1.n- These equations may be written as 

v0 =<l+@ po , PalaI+8 _ YatiUnl+pa tl forn > 1. These are identical to the equations labelled () in the previous solution, with z, replaced by vn@,. It follows that v, = Cx, /8, for some positive constant C. (ii) If Pg = A, by = A+ y form > 1, we have that 2 { TuI) +Al- i) \ 2C 

whence C = 2A and the result follows. 

3. Let Q be the number of people ahead of the arriving customer ut the timeofhis arrival. Using the lack-of-memory property of the exponential distribution, the customer in service has residual servicetime with the exponential distribution, parameter 42, whence W may be expressed as S$] + $2+---+SQ, the sum of independent exponential variables, parameter jz. The characteristic function of W is 

**==> picture [221 x 73] intentionally omitted <==**

M/M/! 

Solutions [11.2.4]-(11.2.7] 

This is the characteristic function of the given distribution. The atom at 0 corresponds to the possibility that OQ =0. 4. We prove this by induction on the value ofi+ j. If? + f =Othené = j = 0, and it is casy to check that (0; 0,0) = 1 and A(0; 0,0) = 1, A(#; 0,0) = Oforn > i. Suppose then that K > 1, and that the claim is valid for all pairs (i, 7} satisfying i+ 7 = K. Leti andj sutisfyi+ j = K +1. The last ball picked has probability i/(i + /) of being red; conditioning on the colour of the last ball, we have that . ; n(mii,(31, j)J) = rer— n(n — 1,i -—1, J}7} + ——n(mt1si,7—-1).ra i-\) Now G — 1) 4+ j = K =i+(j — 1). Applying the induction hypothesis, we find that r(ni, ) = {AMi+ 7 —bi- 1) - Ai 1,9} + ——itjf {Ain thi,g-I-AMtai,g- D}. 

Substitate to obtain the required answer, after a little cancellation and collection of terms. Can you sec a More natural way? 

5. Let Aand 8 be independent Poisson process with intensities A and jz respectively. These processes generate a queue-process us follows. At each arrival time of A, a customer arrives in the shop. At each arrival-time of 8, the customer being served completes his service and Icaves; if the queue is cmpty at this moment, then nothing happens. It is not difficult to sce that this qucuc-process is M(a)/M(j)/1. Suppose that AV) = i and Bs) = j. During the timc-interval [0, ¢], the order of arrivals and departures follows the schedule of Exercise (11.2.4), arrivals being marked as red balls und departures as lemon balls. The imbedded chain has the same distributions as the random walk of that exercise, and it follows that P(Q(t) = | A(t) = i, Bt) = fj) = x(n; i, j). Therefore Palt) = 304; asi, PPA®) = OPBO) = /). 6. With p = 4/y, the stationary distribution of the imbedded chain is, us in Exercise (11.2.1), . s(i-p) ifn =0, Ip, = 20 — p*)p""! ifn > 1. In the usual notation of continuous-time Markov chains, gg = A and g, =A + yz fora > i, whence, by Exercise (6.10.11), there exists a constant c such that m=0 ay!co—(l-p),P), m=Tn oa c+ -:(1-py’ p°)p2) ,n~l forn ¢ > |. Now 5°, 2; = 1, and therefore c = 2A and x» = (1 — ¢)p" as required. The working is reversible. 7. (a) Let Q;(t) be the number of people in the ith queuc at time fr, including any currently in service. The process Q_ is reversible in equilibrium, and departures in the onginal process correspond to arrivals in the reversed process. It follows that the departure process of the first queuc is a Poisson process with intensity 4, and that the departure process of @, is independent of the current value of Q1. (b) We have from part {a} thal, for any given 7, the random variables Q(t), @2(t) are independent. Consider an arriving customer when the queues are in equilibrium, and let W; be his waiting time (before service) in the ith queue. With 7 the time of arval, and recalling Exercise (11.2.3), PCW, = 0, Wz = 0) > P(Q;(7) = Ofori — 1,2) = P(Q1 (7) = HP(Q2(7) = 0) = (1 — p1)(1 — p2) = PCW, = O)P(W2 = 0). Therefore W, and W2 are not independent. There is a slight complication arising from the fact that 7 is arandom variable. However, 7’ is independent of everybody who has gone before, and in particular of the earlier values of the queue processes Qj. 

383 

[11.3.1]-[11.4.1] Solutions 

Gueues 

## 11.3 Solutions. M/G/1 

1. In equilibrium, the queue-length @, just ufter the mth departure satisfies 

## (*) 

Ont) = An + Gn — BUGn) 

where A,, is the number of arrivals during the (7 + 1)th service period, and AG} = 1 — 4,39. Now Qn and Q,,4,1 have the same distribution. Take expectations to oblain 

## (##) 

0 = E(An) — P(Qa > 9}, 

where #(A,) = Ad, the mean namber of arrivals in an interval of length d. Next, square (+) and take expectations: 0 = B{AZ) + B(t(Qn)”) + 2{BAn Qn) — B(Ant(Qn)) — F(Qnh(Qn))f- 

Use the facts that Ay is independent of @,, and that O,4(Q0,) = Gp, to find thar 0 = {tad)? + Ad} + P(On > 0) + 2{ (Ad — DE(Qn) — AdP(On > 0)} and therefore, by (4%), E (Qn) =o,2p — p? 21 p) 

and therefore, by (4%), 

2. From the standard theory, Mz salisfics Mr(s} = Ms(s —A + AMpts)), where Ms(6) = it/(a — 2}. Substitute to find that x = Mz (s) is a root of the quadratic hx? — eAt+B-SHt+u=0. For some small positive s, M p(s} 1s smooth and non-decreasing. Therefore Mg(s) is the root given. 3. Let 7, be the instant of time at which the server is freed for the mth time. By the lack-of-memory property of the exponential distribution, the time of the first arrival after 7, is independent of all arrivals prior to 7,, whence 7, is a ‘regeneration point’ of the queue (so Lo say). It follows that the times which elapse between such regeneration points are independent, and it is easily scen that they have the same distribution. 

## 11.4 Solutions. G/M/1 

1. The transition matrix of the imbedded chain obtained by observing queue-iengths just before arrivals is 

**==> picture [369 x 140] intentionally omitted <==**

384 

GiG/] 

Solutions [11.4.2]-[11.5.2] 

The indicated substitution gives 

**==> picture [369 x 153] intentionally omitted <==**

**----- Start of picture text -----**<br>
po = 6"|S”ee) a6"1<br>i=0<br>which is satisfied whenever @ satisfies<br>fea] oo fk<br>_ of (uXB)e7#: = Be eXHA git {Xe _ _<br>9= i=0> aie -reyi=0 5 = Ee M*eE) = My (46 — 1)).<br>Tt is easily seen that A(@) = Mx(u(@ — 1)) is convex and non-decreasing on [0, 1], and satisfies<br>A(0) > 0, A(I} = 1. Now A'(1} = #E(X) = p7! > 1, implying that there is a unique y € (0, 1)<br>such that A(z) = 4. With this value of y, the vector w given by xj = (1 — yn’, fj = O, isa<br>stationary distribution of the imbedded chain. This # is the unique such distribution because the chain<br>is irreducible.<br>**----- End of picture text -----**<br>


2. (i) The equilibrium distribution is x, = (i —@)n” forn > 0, with mean 577°) nay = 4/(1— 9). (ii) Using the lack-of-memory property of the service time in progress at the lime of the arrival, we sec that the waiting time may be expressed as W = 8S) + 52 +---+ SQ where @ has distribution w, given above, and the S, are service times independent of @. Therefore 

## EW) nie = E(S))E(Q) = (1-4) 

3. We have that @@i+) = 14 O(#—) as. for each integer 1, whence limy so, P(@(t) = mt) cannot cxist. Since the traffic intensity is less than 1, the imbedded chain is ergodic with stationary distribution as in Exercise (11.4.1). 

## 11.5 Solutions. G/G/t 

1. Let 7, be the starting time of the ath busy period. Then 7, is an arrival time, and also the beginning of a service period. Conditional on the value of 7,,, the future evolution of the qucue is independent of the past, whence the random variables {7,4, — 7, : 2 = 1} are independent. It is easily seen thut they are identically distributed. 2. If the server is freed at time 7, the time / until the next arrival has the exponential distribution with parameter jt (since arrivals form a Poisson process). By the duality theory of queues, the waiting time in question has moment generating function My (s) = (1 — o)/C1 — ¢.My(s)) where My(s) = 2 /(e — 5) and ¢ = PCW > 0}. Therefore, 

My (s) = ————_cul ~- o) + (1-4), HC —¢)—s the moment gencrating function of a mixture of an atom at 0 and an exponential distnbution with parameter j.(1 — ¢}. If G ts the probability generating function of the equilibnum queue-length, then, using the lackof-memory property of the exponential distribution, we have that My (s} = G(u/(u—s)), since W is the sum of the (residual) service times of the customers already present. Set « = j2/(je — 5) to find thal G(a) = (1 —23/(1 — 4), the generating function of the mass function f (4) = (1 — cje* fork > 0. 

385 

[11.5.3}-[117.2] Solutions 

Queues 

It may of course be shown that ¢ is the smallest positive root of the equation x = My (ux — 1)), where X ts a typical interarrival time. 

3. We have that 1 Gyy=PS-X> y= fQ Oo PS > at y)dFx(u), yeR, where S$ and X are typical (independent) service and interarrival Limes. Hence, formally, dGiy) = -{0 OodP(S > a+ y)dFx(u) = ay f—¥OO pe BOTY) a Fy (ny), since fy(u + y) =e #@+)) if uw > —y, and is 0 otherwise. With F as given, 

[BS F(x — y)dG(y) = i me 

{i- je RUDE)A ye BRUTY) d By (u) dy. —o0< yx —yoHSOS 

First integrate over y, then over # (noting that Fy (#) =O for u < 0), and the double integral collapses to F(x), whenx > 0. 

## 11.6 Solution. Heavy traffic 

**==> picture [368 x 131] intentionally omitted <==**

**----- Start of picture text -----**<br>
1. Q, has characteristic function<br>Golt = Dele"oo —p) sim"1—pog.<br>a=0 | — pe<br>Therefore the characteristic function of (1 — p)Q, p)Q, satisfies<br>Go l-p 1<br> (( — ot) = 7 amara asp fl.<br>The limit characteristic function is that of the exponential distribution, and the result follows by the<br>continuity theorem,<br>**----- End of picture text -----**<br>


Therefore the characteristic function of (1 — p)Q, p)Q, satisfies 

## 11.7 Solutions. Networks of queues 

1. The first observation follows as in Example (11.7.4). The equilibrium distribution is given as in Theorem (1 1.7.14) by 

**==> picture [215 x 27] intentionally omitted <==**

**----- Start of picture text -----**<br>
ct ety<br>x(n) = | [ ate-'-—_,% for n = (nj,no,...,Ac) © BY,<br>: Ay.<br>i=l<br>**----- End of picture text -----**<br>


the product of Poisson distributions. This is related to Bartlett’s theorem (sce Problem (8.7.69) by defining the state A as ‘being in station? at some given timc’. 

2. The number of customers in the queue is a birth-death process, and is therefore reversible in equilibnum. The claims follow in the same manner as was argued in the solution to Exercise (11.2.7). 

386 

Solutions [11.7.3]-[11.8.1] 

## Problems 

3. (a) We may take as state space the set {0, 1’, 1”, 2,3,...}, where é € {0,2,3,...} ts the state of having i people in the system including any currently in service, and 1’ (respectively 1”) is the state of having exactly one person in the system, this person being served by the first (respectively second) server. It is straightforward to check that this process is reversible in equilibrium, whence the departure process is as stated, by the argument used in Exercise (11.2.7). (b) This time, we take as state space the set {0’, 0°, 1', 1”, 2,3, ...} having the same states as in part (a) with the difference that 0’ (respectively 0") is the state in which there are no customers present and the first (respectively second) server has been free for the shorter time. It is easily seen that transition from 0 io 1” has strictly posilive probability whereas transition from |” to 0° has zero probability, implying that the process is not reversible. By drawing a diagram of the state space, or otherwise, iL may be seen that the time-reversal of the process has the same structure as the original, with the unique change that states 0' are 0" are interchanged. Since departures in the original process correspond to arrivals in the time-reversal, the required properties follow in the same manner as in Exercise (11.2.7). 

4. The total time spent by a given customer in service may be expressed as the sum of geometrically distributed number of exponential random variabies, and this is easily shown to be exponential with parameter du. The queue is therefore in effect aM(AVM(éz.)/1 system, and the stationary distibution is the geometric distribution with parameter 9 = A/({éj), provided o < 1. As in Exercise (11.2.7), the process of departures is Poisson. Assume that rejoining customers go to the end of the queue, and note that the number of customers present constitutes a Markov chain, However, the composite process of arrivals is not Poisson, since increments are no longer independent. This may be seen as follows. In equilibrium, the probability of an arrival ofeither kind during the time interval (ft, 2+ 4) isAf&+ ou(1—d)}4 +0(4) = (A/a +0fh}. If there were an arrival of either kind during (¢ — 4,72), then (with conditional probability 1 — O(4)) the queue is non-empty at time ¢, whence the conditional probubility of an arrival of either kind during (t,t th) is AA + yl — 84 + 0(4); this is of a larger order of magnitude than the earlier probability (A/a) + off). 

§. For stations r,s, we write r > s if an individual at r visits s at a later time with a strictly positive probability. Let C comprise the station j together with all stations i such that? + j. The process restricted to C is an open migration process in equilibrium. By Theorem (11.7.19), the restricted process is reversible, whence the process of departures from C via j is a Poisson process with some intensity ¢. Individuals departing C via f proceed directly to & with probability 

Ape; 02;) _ Ayk Mb Opt DrgcdGi ap wet Mrec Apr’ independently of the number n; of individuals currently at 7. Such a thinned Poisson process is a Poisson process also (cf. Exercise (6.8.2)}, and the claim follows. 

## 11.8 Solutions to problems 

1. Although the two cases may be done together, we choose to do them separately. When & = 1, the equilibrium distribution 7 satisfies: 

jut) — Anta = 0, Mtytpt — (A+ poita + Amy] = 0, len <Q, —pay +Any_) = 0, 

**==> picture [314 x 47] intentionally omitted <==**

387 

[11.8.2]-[11.8.3] Solutions 

Gueues 

Now let & = 2. The queue is a birth-death process with rates 

a= A i< N, wh iff=1, O ifi>N,vee ip = 2p iffwes > 2. It is reversible in equilibrium, and its stationary distribution satisfies Ay; = ui) %j21. We deduce that x; = 2p'ng for 1 <i < N, where p = A/ (242) and N a! =i+ S72 29!.. i=1 

2, The answer is obtainable in either case by following the usual method. It is shorter to use the fact that sach processes are reversible in equilibrium. (a) The stationary distribution# satisfies z,Ap(n} = m,.,4forn > 0, whence 7, = mp0" /a! where p=Aaju. Therefore zz = p"e P/al. (b) Similarly, aa] 1 ty = op” II p(m) = nge"Z 1R—) n> 0, m=O where mm-1 i_~< yl Ly gael)_ = doe (x)? ; n=O 

**==> picture [368 x 57] intentionally omitted <==**

3. First method. Let (@|, @2) be the queuc-lengths, and suppose they are in equilibrium. Since Q is a birth-death process, il is reversible, and we wrile @,(f) = @)(—1}. The sample paths of Q| have increasing jumps of size 1 at times of a Poisson process with intensity 4; these jumps mark arrivals at the cash desk. By reversibility, Q) has the same property; such increasing jumps for Qy are decreasing jumps for @|, and therefore the times of departures from the cash desk form a Poisson process with inlensily A. Using the same argument, the quanlity @)(f) together with the departures prior to 7 have the same joint distribution as the quantity @,(—f) together with all arrivals after —r. However Q, (—t) 1s independent of its subsequent arrivals, and therefore @| (1) 1s independent of ils earlier departures. 

It follows that arrivals at the second desk are in the manner of a Poisson process with intensity A, and that Q(t) is independent of Q| (1). Departures from the sccond desk form a Poisson process also. Hence, tn equilibrium, Q; is M(A)/M(z2, /1 and G2 is M(A)/M(ye2)/1, and they are independent al any given time. Therefore their jomt stationary distribution is 

Tmn = P(QO1@) =m, Q2() =n) = (1 — eG — p2)of ef 

where p; = Af py. Second method. The pair (Q,(t), @2(95) is a bivariate Markov chain. A stationary distribution Ctmn im,na > QO) satisfies (A +4 ety + 2) man = Mim-ijat BhlAm=1a-l + #20 tl ma>t, 

: 388 

Problems 

Solutions [11.8.4]-[11.8.5] 

together with other equations when m = O orn = 0. It is easily checked that these equations have the solution given above, when p; < i for? = 1, 2. 

**==> picture [368 x 224] intentionally omitted <==**

whenever it exists. Finally suppose that m = 2 and Ms(@) = 4/(% — @). In this case, 

**==> picture [110 x 22] intentionally omitted <==**

Now G(1) = 1, whence (279 + 7) = 24 — A; this implies in particular that 242 — 2 > 0. Also G(s) converges for |s| < 1. Therefore any zero of the denominator in the interval |—1, 1] is also a zero of the numerator. There exists exactly one such zero, since the denominator is a quadratic which takes the value —A al s = —1 and the value 24: — A at s = 1. The zero in question is al 

**==> picture [90 x 22] intentionally omitted <==**

and it follows that 7 + (29 + 71)s9 = O. Solving for ig and 7,, we obtain 

**==> picture [61 x 20] intentionally omitted <==**

> where@ = 2A/{u + Vu? + 4Ay). 

5. Recalling standard M/G/1 theory, the moment generating function Mg satisfies 

() Mg(s) = Ms(s —A + AMg(s)) = ————>—__—_ u—{s—A+AMB(s)} whence My(s) is one of A+tp—s)+JVA+p—5)*—4ap| oo 2A ‘ 

389 

(11.8.6]-[11.8.7] Solutions 

Queues 

Now M(s) is non-decreasing in s, and therefore it is the value with the minus sign. The density function of # may be found by inverting the moment generating function; see Feller (1971, p. 482), whe has also an alternative derivation of My. 

As for the mean and variance, either differentiate Ma, or differentiate («). Following the latter route, we oblain the following relations involving M (= Mp): 

**==> picture [192 x 27] intentionally omitted <==**

Sets = Oto obtain M'(0) = (4-2)! and M"(0) = 2u(2—A}—4, whence the claims are immediate. 6 (i) This question is closely related to Exercise (11.3.1). With the same notation as in that solution, we have that 

## (*) 

QOyst = An + Qn — (On) 

where A(x) = min{t, x}. Taking expectations, we obtain P(G@, > 0) = E(A,) where E(An) =j xD E(An | S = s)dF5(s) = AEC) = p, and S is atypical service time. Square (+) and take expectations to obtain 

**==> picture [126 x 25] intentionally omitted <==**

where E(A2) is found (as above) Lo equal p + ME(S2). (i) If a customer waits for time W and is served for time §, he leaves behind him a queue-length which is Poisson with parameter ACW + S). In equilibrium, its mean satisfics AE(W +5) = E(Qn), whence E(W) is given as claimed. (iii) ECW) is a minimum when E(S?) is minimized, which occurs when S$ is concentrated at its mean. Deterministic service times minimize mean waiting lime. 

7. Condition on arnvals in (t, ¢+4). If there are no arrivals, then W,4, < xifundonlyif W; < x+A. If there is an arrival, and his service time is $,then W,.; = x if and only if W, =< x-+A—S. Therefore Fixst+hy)= (1 -—ab) Fe thy th +aa [+]x+h Fix +h —sjt}dFs(s) + oft). 

Subtract F(x; 1), divide by #, and take the limit as #& { 0, to obtain the differential equation. We take Laplace—Sticltjes transforms. Integrating by parts, for @ < 0, 

**==> picture [219 x 73] intentionally omitted <==**

**----- Start of picture text -----**<br>
|(0,00) e™ dh(x) = —h(0) — 6{My0} — HO),<br>I(0,00) e** dH(x) = My(@) — HO),<br>[(0,00) e** @P(U + S <x) = My (8M (6),<br>**----- End of picture text -----**<br>


and therefore 

O = —A(O) — 6{ Mi (8) — AOD) + AAO) + AMy (O)(Ms() — 1. 

390 

Problems 

Solutions [11.8.8]-[11.8.10] 

Set 6 = 0 to obtain that A(0) = 44 (0), and therefore 

H(0) I = — 5 Mu O){A(Ms() —1)-6}. Take the limit as @ -> 0, using L’H6pital’s rule, to obtain H(0) = 1 — AE(S) = 1 — p. The moment generating function of Y is given accordingly. Note that Mz; is the same as the moment generating function of the equilibrium distribution of actual wailing time. That is to say, virtue! and actual waiting times have the same equilibrium distributions in this case. 

8. In this case U takes the values 1 and —2 each with probability ; (as usual, Y = S$ — X where S and X are typical (independent) service and interarrival times), The integral equation for the limiting waiting time distribution function F becomes F(0) = 5F(2), F(x) = 5{F(x-1) 4+ F@ 42} forx=1,2,.... The auxiliary equation is 6? — 26 + 1 = 0, with roots | and — ne + 4/5). Only roots lying in [—1, 1] can contribule, whence —1 5 x 2 F(x) =A+8B (*) for some constants A and B. Now F(x} — 1 as x -» oo, since the queue is stable, and therefore A = 1. Using the equation for F(0), we find that B = (1 AY 9. Gis a M(A}/M(yz)/oo queuc, otherwise known as an immigration—death process (see Exercise (6.11.3) and Probiem (6.15.18))}. As found in (6.15.18), Q(t) has probability generating function 

**==> picture [212 x 14] intentionally omitted <==**

where p = 4/4. Hence 

B(O(t)) = fe-# + p(l — eH), P(Q(t) = 0) = (1 — e4)! exp{—p(l — ee}, P(O(t) =n) > —p"e1 as tf > 90. 7. 

If E(/) and %(8) denote the mean jengths of an idle period and a busy period in equilibrium, we have that the proportion of time spent idle is E(Z2)/{E(2) + E(B)}. This equals lim; oo P{O(t) = 0) =e”. Now E(/) = 47!, by the lack-of-memory property of the arrival process, so thal E(B) = {e? ~ 1}/2. 

10. We have in the usual way that 

{*) 

**==> picture [144 x 14] intentionally omitted <==**

where Ay; has the Poisson distribution with parameter 4. When the queue is in equilibrium, #(Q(t}) = E(Q(t + 1)), and hence 

P(Q(t) > 0} = E(min{1, Q()}) = E(Ay) =A. 

We have from («) that the probability generating function G(s) of the equilibriam distribution of Q(t) (= Q) is G(s) = F(s** yE(s 2M.By = oA Df E(s2 1901) + PLO =O}. 

391 

[11.8.14J-[11.8.13] Solutions 

Queues 

Also, 

G(s) = Bs? gat) + (Q =0), and hence ' G(s) = OD {260)5 + (: - -)5 ad an} whence G9) d—syd—a)—sl— = TaD The mean queue length is G’(1} = $A(2 —A)/(1 — A}. Since service times are of unit length, and arrivals form a Poisson process, the mean residual service time of the customer in service at an arrival time is 7 so long as the queuc is non-empty. Hence E(W) = 2(0) — }(@ > 0) = —* oO 2 ~ 2d ay 

11. The length # of a typical busy period has moment generaling function satisfying Mp(s) = exp{s — 4+ AM p(s)}, this fact may be deduced from the standard theory of M/G/1, or alternatively by a random-waik approach. Now T may be expressed as T = J + B where Tf is the length of the first idle period, a random variable with the exponential distribution, parameter 4. It follows that Mr (s) = AMa(s)/{A — s). Therefore, as required, 

(x) (A — s)Mp(s) =Aexp{s —A+ (—s)Myp(s)}. Ifa = 1, the queue-iength al moments of departure is either null persistent or transient, and it follows thal E(7)}) = 90. If A < 1, we differentiate (+) and set s = Oto obtain AE(T) — 1 = »°E(T), whence F(T) = {a(1 —a)}7!. 

12. (a) @ is a birth-death process with parameters 4; = A, #2; = jz, and is therefore reversible in equilibrium; see Problems (6.15.16) and (11.8.3). (b) Fhe equilibrium distribution satisfies Az; = yx;,) fori = 0, whence x; = (1 — pye' where pA. Atypical waiting time W is the sum of @ independent service times, so that Mw(s) = Gg(Ms(s))al ) = l-puffe—s)|~~lp (1ptl—p)—s— p)(u—s) 

{c} See the solution to Problem (11.8.3). (d} Follow the solution to Problem (11.8.3) (either method) to find that, at any time ¢ in equilibrium, the queue lengths are independent, the th having the equilibrium distribution of M(A)/M(u;)/1. The joint mass function is therefore K fx... %K) = [JO - aye;eJ j=l 

## where p; = A/j4;. 

13. The size of the queue is a birth-death process with rales 4; = 4, w; = min{i, k}. Hither solve the equilibrium equations in order to find a stationary distribution aw, or argue as follows, The process is reversible in equilibrium (see Problem (6.15.16)), and therefore aja; = @;) 17% 41 for all 7. These ‘balance equations’ become = An { **B** AIG +Daj.,41 fd<i<&k,ifi. > k. 

392 

Problems 

Solutions [11.8.14]-[11.8.14] 

These are easily solved iteratively to obtain ‘ = . ty { nlaroo"/bikk/k! fO<i<k,ifi =k where a = 4/u. Therefore there exists a stationary distribution if and only ifA < yt, and it is given accordingly, with 

k-1_; bk oS 

The cost of having & servers is 

> Cy = Ak + Bry i=keSSO. -—k+ 1)-(a/aT kyfp k where zg = 7o(k). One finds, after a little computation, that 

> c= = a4 1—«’ Cya*= 24 + 4—2B"a? Therefore O-ceens a3(A — B)+07(2B— A) —4a(A + B) +44 (1 — @}(4 — @?) Viewed as a function of @, the numerator is a cubic taking the value 44 at a9 = 0 and the value —38 at a = J, This cubic has a unique zero at some a* € (0, 1}, and C; < C3 ifandonly if0 < @ < a*, 14. The state of the system is the number Q(t) of customers within it at time ¢. The state 1 may be divided into two sub-stutes, being o, and 02, where o; is the state in which server / is occupied but the other server is not. The state space is therefore § = [0,0 1,49, 2,3,...}The usual way of finding the stationary distribution, when it exists, is 10 solve the equilibnum equations. An alternative is to argue as follows. If there exists a stalicnary distribution, then the process is reversible in equilibnum if and only if 

## (#) 

Si 19 8 i974 ote Big aty = Biz tn Bin ig_y one Big.ty 

for all sequences 7), i2,...,i, of states, where G = (gy )y, yes 18 the generator of the process (this may be shown in very much the same way as was the corresponding claim for discrete-time chains im Exercise (6.5.3); see also Problem (6.15.16)). It is clear that (*) is satisfied by this process for all sequences of states which do not inciade both ay and @3; this holds since the terms gyy are exactly those of a birth-death process in such a case. In order to see that (#) holds for a sequence containing both o, and op, it suffices to perform the following calculation: 

## 80,01 &oy 282,09 80,0 = (AaDApea per = 80,09 809 ,.282,0; Fo, ,0- 

Since the process is reversible in equilibrium, the stationary distribution w satisfies tugue = HySuu for alia, v € §,% 4 v. Therefore Mud = Ty41(ey + 2}, a> 2, SOA = My1 = Hag t2, Toyk =T2H2, Foyh = 21, and hence “1 = =— XO. Noo = => 70, Bu = => | —— ng foru> 2. Ne, Oy,a 72 Bya “Qe2u2 ( \era+ a2 y~ fora e 2 393 

[11.8.15]}-[11.8.17] Solutions 

Queues 

This gives a stationary distribution if and only if A < 2, + j22, under which assumption 7g is easily calculated. 

A similar analysis is valid if there are s servers and an arriving customer is equally likely to go to any free server, otherwise waiting in turn, This process also is reversible in equilibrium, and the stationary distribution is similar to that given above. 15. We have from the standard theory that Q,, has as mass function 7; = (1 — nn’, jf = 0, where 7 is the smallest positive root of the equation x = e#—_ The moment generating function of (po Qy is M,.(8)= E(exp{adl— _ uw! = —____...; —F Writing 4 = 1 + €, we have by expanding eM) as g Taylor serics that 7 = n(€) = | — 2€ + ofe) asé | 0. This gives M,(@) = -~ = a = __ 2 Foe) >. ; 1 — (1 — 2¢)(1 + Be) 4+ ofe) (2 —@)é + ofc) 2-64 

as € | 0, implying the result, by the continuity theorem. 16. The numbers P (of passengers) and 7 (of taxis) up to time ¢ have the Poisson distribution with respective parameters af and rr. The required probabilitics p, = P(P = T +n) have generating function oo oo oo So pnz” = SSOP =m tar =m)z” m=—0O A=—-W m--0 oO = So PT =m)"G plz) m=0 = Gr(z7!)G p(z) _ eo { tM (az t ret) 

in which the coefficient of z” is casily found to be that given. 

17, Let A(t) be the number of machines which have arrived by time ¢. Given that M(t) = n, the Limes 1, 72,-.., Ty of their arrivals may be thought of as the order statistics of a family of independent uniform variables on [0, t], say VU), U2,..., Un; see Theorem (6.12.7). The machine which arrived at time U; is, at time ¢, in the X-stage a(t) inthe Y-stage > with probability ¢ B(r) ; repaired 1— a(t) — Bir) 

where a(t} =P(U + X > thand f(t) =P(U + X <2 < U+X+4+-Y), where Y is uniform on (0, 2], and (X, ¥) is a typical repair pair, independent of U. Therefore 

**==> picture [281 x 94] intentionally omitted <==**

## implying that 

394 

Problems 

Solutions [11.8.18]-[11.8.19] 

18, The maximum deficit M, seen up to and including the time of the nth claim salisfies 

Mn = max{ Mn . SOKnA = xp} = max{0, U),U) + Ug,...,0) + Ug +--+ Un}, j=l where the X; are the inter-ciaim times, and U; = K; — Xj. We have as in the analysis of G/G/I that My has the same distribution as V, = max{0, Un, Gy» + Up_1,.--, Un + Un_| +--+ + U1}, whence M,, has the same distribution as the (2 + 1)th waiting time in a M(4.)/G/1 queue with service times K; and interarrival times X;. The result follows by Theorem (11.3.16). 19. (a) Look for a solution to the detailed balance equations An; = (+ Durj.), 0 <i <5, to find that the stationary distribution is given by 7; = (p'/i)x0. (b) Let p, be the required fraction. We have by Little's theorem (10.5.18) that 

Pe = eeA(%te_| — He) = p(%e.-1 —Me), C= 2, Be 

and p, = 71, where zr is the probability that channels 1, 2,..., 5 are busy in a queue M/M/s having the property that further calls are lost when all s servers are occupied. 

395 

## Martingales* 

## 12.1 Solutions. Introduction 

1. (i) We have that E(¥n)} = E{EQ%nw) | Fn] = Eh 41), and the result follows by induction. (ii) For a submartingale, E(¥%imq) <= E(E(¥% 1 | Fo}} = EC%,_. 1), and the result for supermartingales follows similarly. 

2. We have that 

E(¥n+m | Fn} = E{E(¥n=m | Frim—t} Fn} a EQ nim—! | Fn} ifm > 1, since Fy © F,4.,—1. Iterate to obtain 2(Ynom | Fr} = E(¥n | Fn) = ¥a3. G) Znzy7" has mean 1, and 

E(Zye1e OY) | Fy) = oR (Za | Fa) = Zn, 

where ¥, =a (2,29,..., Zn). (ii) Certainly nen < 1, and therefore it has finite mean. Also, 

**==> picture [181 x 17] intentionally omitted <==**

where the X; are independent family sizes with probability generating function G. Now G(#) = 7, and the claim follows. 

4. (1) With X,, denoting the size of the ath jump, 

Esq] | Fa) = Sn +E(Xn4 1 | Fn} = Sn 

where Fy = o(X1,X9,..., Xn). Also E|S,| < 9, 50 that {S,} 15 a martingale. (i) Similarly E(S2) = var(S,) =n, and 

E(S2,, — (2 +1) | Fn) = S2 + BCX? | 4) + 2SpE(Kng1) — et Y= S22. 

(iii) Suppose the walk starts at k, and there are absorbing barriers at 0 and NV (> &). Let T be the time at which the walk is absorbed, and make the assumptions that E(S7) = So, E(S4 -T)= SB. Then the probability p; of ultimate ruin satisfies 

**==> picture [257 x 35] intentionally omitted <==**

introduction 

Solutions 

[12.1.5]-[12.1.9] 

and therefore py, = 1 — (k/N} and F(T) = k(N — &). 5, (1) By Exercise (12.1.2), torr = £, 

EY, ¥;) = E{EQ, ¥%; | F)} = E{Y EW, | F))} = ECP). an answer which is independent of 7. Therefore E{(% —¥py}=EQRY) -EQ)¥)=0 ifi<j <k. ii) We have that H{(% — ¥))? | Fi} = Ecee | Fp) — EY; | FD) + EC? | FF). Now EY ¥; | Fi) = E{ ERY; | F)) |} = EC? | F)), and the claim follows. (iii) Taking expectations of the jast conclusion, (x) O<E{(%—¥P}=EOPY-EW)), jf Xk. Now {a¥2) [A> 1} is non-decreasing and bounded, and therefore converges. Therefore, by (+), {¥n :n > 1} is Cauchy convergent in mean square, and therefore convergent in mean square, by Problem (7.11.11). 6. (i) Using Jensen's inequality (Exercise (7.9.4)), E(#(¥n41) | Fa) = a(E(%n41 | Fn)} = «(Pn). (ii} It suffices to note that |x|, x*,and x! are convex functions of x; draw pictures if you are in doubt about these functions. 

7. (i) This follows just as in Exercise (12.1.6), using the fact that u{E(¥,.1 | #”)} = #(¥,) in this Case, (ii) The function x~ is convex and non-decreasing. Finaily, let {S_ : 2 = 0} be a simple random walk whose steps are +1 with probability p (= 1 — gq > 3) and —1 otherwise. If 5, < 0, then E(|Sa4il Fa) = pSn|—1) +¢0Snl +1) = [Sel — (2 — 4) < ISnl: note that P(S, <0) > Oifa > 1. The same example suffices in the remaining case. 8. Clearly E|A7"yr (Xn)| < AT" supf{|y (|: f © S$}. Also, E(W(Xn41) Fa) =o px, pW) < avn) fes where F, = o(X|,X2,..., Xn). Divide by 2°+! to obtain that the given sequence is a supermartinpale. 

9, Since var(Z,) > 0, the function G, and hence also Ga, 15 a Strictly increasing function on [0, 1]. Since ] = Gy41 (Anti) = GalG( 4,41 (5)) and GnaCAn(s)) = 1, we have that GA, 416)) = Ants). With F,, = o(Z, :0< k < m), E( Hay 16s)" | F,) = GA1 9))"" = Has). 

397 

(12.2.1]-[12.3.2] Solutions 

Martingales 

12.2 Solutions. Martingale differences and Hoeffding’s inequality lLwithoutLetusingFp=o({¥j,.the th object,Wp: lswe7 have<ijandthat ¥; = EZ | F;). With 2(/) the maximal worth attainable E(Z(/)| Fj) = B(Z) | F-1), Ap e2Z< Z240)4M. Take conditional expectations of the second inequality, given ¥; and given ¥;_1, and deduce thar |¥; — ¥j-1| = Af. Therefore Y is a martingale with bounded differences, and Hoeffding’s inequality yields the result. 2. Let F; be the o-field generated by the (random) edges joining pairs (vg, vp) with | < 4,6 <i, and let x; = E(y | ¥;). We write x (J) for the minimal number of colours required in order Lo colour each vertex in the graph obtained by deleting v;. Fhe argument now follows thal of the last cxercisc, using the fact that x¥(/) < x = xCA +1. 

## 12.3 Solutions. Crossings and convergence 

1.) Let 7) = minfa: ¥y > 6}, 72 = min{a > 7, : ¥y = a}, and define 7, inductively by Toy) = min{n > fop-2: ¥n 2B), Top = rin{n > Fop_| : Yn <a}. 

The number of downcrossings by lime # is Dy, (a, b; ¥} = maxtk : To, < wh. (a) Between each pair of upcrossings of [@, #], there must be a downcrossing, and vice versa. Hence |Da(a, BY) — Unfa,&; ¥}| <1. (b) Let J; be the indicator function of the event thal i € (72,1, T,] for some &, and let n Zn= SOU - Vp, 2 20. i=] 

IL is easily seen that 

Zn = —(b —a)Dy (a,b; ¥) + (Yn — b)*, 

whence 

## (*) {b — aJED_(a, bY} < E{ (Yn — byt} — E(Zy). Now 4; is ¥;.1-meusurabie, since ie ==) tee sé - EN AT Si- 1). k 

Therefore, 

E(Zn — Zn-1) = BLE (In (Yn — Yn-1) | Fan)} = Ef tn (En | Fn-1) — Ya-1)} 2 0 since J, > Oand ¥ is a submartingalc. It follows that E(Z,) > E(Z,_1) > -:- = E{Zp) = 0, and the final inequality follows from (+). 2. If ¥ is a supermartingale, then —Y is a submartingale. Upcrossings of [a, b] by ¥ correspond to downcrossings of [—b, —a} by —Y, so that 

**==> picture [276 x 41] intentionally omitted <==**

Stopping times 

Solutions [12,3.3]-[12.4.5] 

by Exercise (12.3.1). If a, ¥y = O then (¥, — a)7 <a. 

3. The random sequence {y(X,) : 2 > 1} is a bounded supermartingale, which converges a.s. to some limit Y. The chain is irreducible and persistent, so that each state is visited infinitely often a.s.; it follows that limy;—+oo W(X) cunnot exist (4.s.) unless yy is a constant function. 4. Yisamartingale since ¥,, is the sumof independent variables with zero means. Also “PP P(Z, # 0)= sr n-? < oc, implying by the Borel-Cantelli iermma that Z, = 0 except for finitely many values of n (a.s.); therefore the partial sum ¥, converges a.s. as m —> oc to some finite limit. It is easily seen that a, = 5a,,_; and therefore a, = & 52 ifn > 3. It follows that |¥,| > San if and only if |Z,| = a,. Therefore E| ¥n| = 5anP(|¥n| zi 54n) a SanP(\Zn| = 4) = Faia 

which tends to infinity as» —> oo. 

## 12.4 Solutions. Stopping times 

1. We have that 

itd {1+ TM =a= VU (hn =h (mh =2- 4), k=0 { max{7),72} <n} ={7, <a} N{t2 <a), { min{7), 72} <n} = {Tj Sat {T <n}. 

Each event on the right-hand side lics in Fy. 

2. LetFp = o(X), X2,..., Xn) andSp = X) + X24+---+ Xn. Now {N(t} + lL=n} = {S_,_) < t}O dS, > th} © Fr. 

3. (¥~, F) is a submartingule, and ¢ = min{k : ¥, > x} is a stopping time. Now 0 < T An <n, so that E(¥,)) < E(¥7,,) < E(¥j¢), whence 

## E(¥,} = E(¥¢,fir<n}) = xP(T <x). 

4. We may suppose that Z(¥p) < co. With the notation of the previous solution, we have that 

## E(¥o) = E(¥ran) = E(¥rant(7nj) = xP(T <n). 

5. It suffices to prove that E¥y < EY7z, since the other inequalities are of the same form but with different choices of pairs of stopping times. Let Jy be the indicator function of the event {S < m < T}, and define ri Zn =o Imm —Ym1), OSn SN. m=l 

Note that J is ¥,,—,-measurabic, so that 

E(Zy — Zy_1) = E{InE(¥n — Yn—1 | Fn—1)} 2 9, 

399 

[12.4.6]-[12.5.2] 

Solutions 

Martingales 

since ¥ is a submartingale, Therefore E(Z2y)} = E(2y_,) = --- = E(Zq) = 0. On the other hand, Zy = ¥y — ¥s, and therefore E(¥y) = E(¥s). 6. De Moivre’s martingale is ¥, = (g¢/p)°", where g = 1— p. Now ¥, > 0, and E(¥p) = 1, and the maximal inequality gives that P(O<m<nmax Sm > x) = P(Oxm<nmax ¥_ > ca/ ) = (p/qy. Take the limit as x > oo to find that So, = sup,, Si satisfies < (*) B(Soo) = $> (Soo = x) < ——.P x=zl a—P 

We can calculate E(So9) exactly as follows. It is the case that Soo = x if and only if the waik ever visits the point x, an event with probability f* for x > 0, where f = p/q (see Exercise (5.3.1). The inequality of («) may be replaced by equality. 7. (a)First, a0 (7 <n} = @ € F,. Secondly, f AN{T <«} € ¥, then ASOT<a} ={T <a}\ (AN{T <a}) © Fa. Thirdly, if Ay, Ag,... satisfy A; {7 < 2} © F, for each /, then (Uai)i MP saps LJi (A; {7 <n}) € Fy. 

Therefore ¥7 is a o-field. 

Por each integer m, it 1s the case that 

**==> picture [171 x 23] intentionally omitted <==**

an event lying in ¥,. Therefore {7 < m} € Fy for all mt. (b) Let A € #5. Then, for any #, 

nt (AN{S< TAP <aj= J (AMIS< m}} tT =m}, m=O the union of events in ¥),, which therefore lics in ¥,. Hence AN {SY < The Fr. (c} We have [S < 7} = &, and (b) implies that A € #7 whenever A € Fs. 

## 12.5 Solutions. Optional stopping 

1. Under the conditions of (a) or (b), the family {¥7,, : 2 = Of is uniformly integrable. Now TAn— Tasn — co, sothal ¥y~, 2 Fy as. Using uniform integrability, E(¥7,,) > EC’r), and the claim follows by the fact that E(¥7,,_,) = EC¥q). 2. It suffices to prove that {¥y,, : 2 2 O} is uniformly integrable. Recall that {X_» : 2 = O} is uniformly integrable if lit, {supe (XeLivxaze)} => 0 asa oc. 

400 

Optional stopping 

Solutions = [12.5.3]-[12.5.5] 

## (a} Now, 

E (l¥ranliyp,,lea}) == (¥rlfrcn,yp|za}) +E (Ye lliren|¥_>a}) <E(l¥rligqye|a}) +E (¥alftrony) = 3@) + AM), say. We have that g(a} + Oas a — oo, since E|¥yr| < co. Also k(n) + Oasn > ox, so that sup, jy A(z) may be made arbitrarily small by suitable choice of NW. On the other hand, Hi (IYalfiy, |>a}) — Qas a — oo uniformly inn ¢€ {0, 1,..., NV}, and the claim follows. (b) Since ¥>° defines a submartingale, we have that sup, E(Y¥ Fy») < sup, E(¥,') < co, the second inequality following by the uniform integrability of [¥,}. Using the martingale convergence theorem, ¥ran 2 Yr as. where E/¥7| < 90. Now 

El¥ran — ¥r| = E(|¥a — ¥rlfreny) = EC ¥alfrany) + E(\¥rléirent)Also F(T > 2} > 048 2 — oo, so that the final two terms tend to 0 (by the uniform integrability of the ¥; and the finiteness of E| ¥;-| respectively). Therefore Frpp aN Yy, and the claim follows by the standard theorem (7.10.3). 3. By uniform integrability, Yoo = liMpsoo Ye exists as. and in mean, and ¥_y = E(¥oq | Fn). (a) On the event {[F = v#} it is the case that Wr = ¥, and E(¥og | Fr) = E(¥oo | Fx); for the latter staternent, use the definition of conditional expectation. It follows that Fy = E(¥oq | Fr), irrespective of the value of 7. (b) We have from Exercise (12.4.7) that Fy © Fr. Now ¥s = E(Yoo | Fs) = EfE(Yoo | Fr} | Fs) = E(¥7 | Fs). 

4. Let T be the time until absorption, and note that {S,] is a bounded, and therefore uniformly integrable, martingale. Also P(V) < 90} = 1 since Y is no larger than the waiting time for NV consccutive steps in the same direction. It follows that E(Sq) = Z{(S;) = NF(Sp = N), so that P(S7 = N) = E(Sg}/N. Secondly, {s2 —n ‘in > O} is a martingale (see Exercise (12.1.4)), and the optional stopping theorem (if it may be applied) gives that K(S4) = E(S# — T) = N*P(Sp = N) —E(T), 

and hence (7) = NE(Sq) — E(S2) as required. It remains to check the conditions of the optional stopping theorem. Certainly P(¢ < oc) = 1, and in addition E(T2) < co by the argument above. We have that E|S? —T| < N74 37) < co. Finally, z{(s? — nitrsny } = (N? +a)P(T > 2) 30 as n —> 90, since E(T?) < 00. 5. Let Fy = o(S;, $2,...,$,). It is immediate from the identity cos(A + A) + cosfA — A} = 2cos AcosA that E(¥,i1|Fa)= oocos[A(Spee+ 1 — 4(6 — a))] +— cos[A(SynN— 1 — 3(6 — a))] = ah, Zicos A)" and therefore ¥ is a martingale (it is easy to sce that E|¥,| < co for all 2). Suppose that0 <A < 2/{a+ 6), and note that0 < |a{S, — 4(b —a)}| < 3hla +h) < Aor for n= fT. Now ¥y,~, constitutes a martingale which satisfies ()* —_+—_,—_cos{sA(a(cosayhanI + By} = F¥TM" =< —__.Cogs] ant 

401 

[12.5.6]-[12.5.8] Solutions 

Martingales 

If we can prove that E{(cos ay] < 90, it will follow that {¥;,,} is uniformly integrable. This will imply in turn that EC¥p) = limpsoc E(¥ Pan) = E(¥p), and therefore 

> cos{4a(a + b)}E{(cos A)?} = cos{zA(b — a)} 

as required. We have from (*) that 

## E(Y%) = ET) 2 cos{zA(a + b)JE{(cosa) 7%"). 

Now 7 An > T asa — oc, implying by Fatou’s lemma that 

**==> picture [198 x 29] intentionally omitted <==**

6. (a) The occurrence of the event {U7 = 2} depends on S$), S2,..., 5, only, and therefore €/ is a stopping time. Think of £/ as the time until the first sequence of five consecutive heads in a sequence of coins tosses. Using the renewal-theory argument of Problem (10.53.17), we find that E(t’) = 62. (b} Knowledgc of 5), S2,..., Sw is insufficient to determine whether or not V = x, and therefore VY is not a stopping time. Now E(V) = E(U) — 5 = 57. (c} W is a stopping time, since it is a first-passage time. Also E(W} = co since the walk is nuif persistent. 

7. With the asual notation, 

**==> picture [265 x 62] intentionally omitted <==**

Thus {M, : # 2 G} is a martingale, and evidently 7 is a stopping time. The conditions of the optional stopping theorem (12.5.1} hold, and therefore, by a result of Example (3.9.6), 7 a-- 4a = My = E(Mr) -E(os]r=} — 1k}. Fea 

8. We partition the sequence into consccutive batches ofa + 6 flips. If any such batch contains only i’s, then the game is over. Hence P(T > n(@a + b)) <= {1 — (dyer Wt _+ Qas 2 — oo. Therefore, E|S% — T| < E(S#) + E(T) < (@+6)° 4+ B(T) < 00, 

and E[(S% — Theron). = @+bY R(T > at E(Threny)) 20 wn ov. 

402 

Problems 

Solutions [12.7.1}-[12.9.2} 

## 12.7 Solutions. Backward martingales and continuous-time martingales 

1, Lets < +t. We have that E(n(X(t)) | ¥5, Xs =i) = a; pij (t — s)n(j). Hence d . aa! Flux) | #5, Xs =i) = (P;_;Gn’), =0, so that E(n{X (t)) | Fs, Xs = §) = nti), which is to say that H(n(X (t)) | Fs) = n(X(s)). 2. Let Wir) = exp{-@N(r) + ard] — e~°)) where @ > 0. It may be seen that W(t A Ty), 2 = 0, constitutes a martingale. Furthermore [Wit A Ta)| < exp{At A Ta)(l — e®)} f exp{ATu(1 —e79)} ast + 00, where, by assumption, the limit has finite expectation for sufficiently small positive 6 (this fact may be checked easily). In this case, {W(@ A T,} : t = O} is uniformly integrable. Now Wit A T,) —@ W{Ta) as. aS t > oo, and it follows by the optional stopping theorem that 1 = E(W(0)) = E( W(t A Ta) > E(W(Ta)) =e AR fe* 720 -€ @ 9}, Write s = e~° to obtain s~¢ = B{e*72('—-5)}, Differentiate ut s = 1 to find that @ = AE(7) and afa+ l= ME(T2), whence the claim is immediate. 3. Let §,,, be the o-field generated by the two sequences of random variables Sm, Sm 41... and Umny is Umy2>--+s Un. It is a straightforward exercise in conditional density functions to see that ™m Un =2 m—1[ E(s(Sy | Gm =5 1) m+—Spay.m+ E(UT!( m=!_I | $m-+1) = [ mr2 Sm(m+many"!des1)x mUm42m+] eC, whence E(Rm | $41) = Rm+1 as required. (The integrability condition is elementary.] LetT = max{m : Rm > 1} with the convention that T = 1 if R» < 1 for allm, As in the closely related Example (12.7.6), T is a stopping time. We apply the optional stopping theorem (12.7.5) to the backward martingale R to obtain that E(Rr | 9,,.) = Rn = Sn/t. Now, Ry > 1 on the event {Rm > 1 for some m <n}, whence 7 =B(Ry | Sx = y) = P(Rm = | forsomem <n Sq = y). [Equality may be shown to hold. Sec Karlin and Taylor 1981, pages 110-113, and Example (12.7.6).] 

## 12.9 Solutions to problems 

1. Clearly E(Z,) < (je +m)", and hence E|¥,| < oo. Secondly, Z,.; may be expressed as os, X; + A, where X), Xo,... are the family sizes of the members of the #th generation, and A is the number of immigrants to the (2 + 1)th generation. Therefore E(Zy 41 | Zn) = j4Zn +m, whence E(¥n+1 1 1— prt! | Zn) = pnt uZn tm | 1— wn =Vn. 2. Each birth in the (7 + 1)th generation is to an individual, say the sth, in the zth generation. Hence, for each r, Bg, +1),, may be expressed in the form By +1),r = Bras + B; {s), where B; (s) is the age of the parent when its jth child is born. Therefore . pe ! r sj s 

403 

[12.9.3]-[12.9.5] Solutions 

Martingales 

which gives that E(¥,.) | ¥n} = Ya. Finally, E(¥| (@)} = 1, and hence E(¥, (@)) = 1. 3% [fx,ec > 0, then 

(*) ( [skanmax ¥ > x) <P (muslek<n (¥, +o%> G40). Now (¥; + ¢)? is a convex function of ¥;, and therefore defines a submartingale (Exercise (12.1.7}). Applyingc)* for the theright-hand maximal sideinequalityof (#).toWe thissetsubmartingale,¢ = EY 2)/xweto obtain obtain anthe upperresult.boundof H{{¥, +e) txt 4. (a) Note that 2, = Z, , +c¢n{Xn — E(Xp, | F, 1)}, 30 that (2,¥) is a martingale. Let 7 be the stopping time 7 = min{k : e, ¥, = x}. Then E(Z7,,) = E(Zo} = 0, so that 0> 24 eran an — S*Tiank=l cgECXx | F-)} since the final term in the definition of Z, is non-negative. Therefore 

**==> picture [211 x 27] intentionally omitted <==**

where we have used the facts that ¥, => O and ECX, | ¥,_1) = 0. The claim follows. (b) Let x },43,... be independent random variables, with zero means and finite variances, and let ¥je= an X;. Then y? defines a non-negative submartingale, whence P{ max |¥y|>x]=P/ max ¥i>x7) < 1 Say? ¥? = | Sone?) l<k=n ~ leken & > ~ x2 = k kl x? k=l a 

5. The function A(z) = |x|" is convex, and therefore ¥;(m} = |S; — Sm|’, £ = m, defines a submartingale with respect to the filtration #; = a ({X; : 1 < j < i}). Apply the HRC inequality of Problem (12.9.4), with c, = 1, to obtain the required inequality. If r = 1, we have that 

## (*) 

**==> picture [123 x 29] intentionally omitted <==**

by the triangle inequality. Let #t,n — oo to find, in the usual way, that the sequence [{5,,} converges a.s.; Kronecker’s lemma (sec Exercise (7.8.2)) then yields the final claim. Suppose 1 <r < 2, in which case a little more work is required. The function #4 is differentiable, and therefore kG) — AG) = — wa) +0 UH {h’(e +x) — bh’ te}} dx. Now &/(y) = rly|"—'sign(y) has a derivative decreasing in |y|. It follows (draw a picture) that Aitatay—h'ta) < 2h'(4x) ifx > 0, and therefore the above integral is no larger than 2h(5 fv —u)). Apply this with v = §,,..21) — Sm andu = §,,4% — Sm, to obtain E(\Sn+eed — SmI") — E(\Sins& — SmI") SE (Zope1! (Sin sk — Sm)) + 2E(|AZmaep il”): 404 

Problems 

Solutions [12.9.6]-[12.9.10] 

Sum over & and use the fact that 

**==> picture [326 x 60] intentionally omitted <==**

The argument is completed as after (*). 6 With d= fy, =O}, WE have that 

E(¥n | Fn—1) =E(Xnfa—1 + 2¥n—1/Xmll — det)| Fa—1) =F, {E(Xa) + a¥y—-10l — fp-E|Xal = Yn-1 since E(Xn} — 0, E|\Xa| =n). Also El¥al < H{|Xal(l + #l¥n—il} and E|¥|| < oo, whence E|¥n| < oc. Therefore (¥, F) is a martingale. Now ¥, = 0 if and only if X, = 0. Therefore P(¥, = 0) = P(X, =0) = 1-47! 5 1 asin — oo, implying that ¥, = 0. On the other hand, 3°, P(X, #4 0) = ov, and therefore P(¥, # Oi.0.) = 1 by the second Borel-Cantelli lemma. However, ¥, takes only integer values, and therefore ¥, does not converge to 0 a.s. The martingale convergence theorem is inapplicable since SUP, #|¥n| = 00. 

7. Assume that tf > O and M(t) = 1. Then ¥, = e+ detines a positive martingale (with mean 1) with respect to ¥, = o{X,, X2,..., Xa). By the maximal inequality, 

P ( l<k<nmax 5, > x) = P( lak=snmax ¥, > ”) <¢ '*E(¥,), and the result follows by taking the limit as n — cc. 

8. The scquence ¥, = €%" defines a martingale; this may be scen easily, as in the solution to Exercise (12.1.15}. Now {¥,,} is uniformly bounded, and therefore Foo = limy—oo Yn exists a.5. and satisfies E(¥igg} = E(¥g) = &. Suppose 0 < & < |. Inthis case 2) is not as. zero, so that Z, cannot converge a.s. to a constant eunless ¢ € (0, co}. Therefore the a.s. convergence of ¥, entails the a.s. convergence of Z, to a lint random variable taking values 0 and 70. In this case, E(¥s5) = 1- P(Z, @ 0) +0- F(Z, > 00), implying that P(Z, — 0} = &, and therefore P(Z, — oc} = 1 — &. 9. It is a consequence of the maximal inequality that PCY > x) < x EW, hys.4) for x > 0. Therefore x oO E(¥,) ; -{9) EY! > xjdx < 14 fl[ PLY > x)dx ~ 1 = 1+E(%, logt ¥5) < 1+E(¥nlogt ¥,) + EW )/e. 

10. (a} We have, as in Exercise (12.7.1), that (*) B(A(X(#)) | BX (8) =1) =o py ORG) fors <4, i 

405 

[12.9.11]-[12.9.13] Solutions 

Martingates 

for any event B defined in terms of {X (%) : w < s}. The derivative of this expression, with respect to t,is (P;Gh’);, where P; is the transition semigroup, G is the generator, and h = (A(j) : 7 = 0). In this case, (Gh); = SO geht) =A; {AG + 1) — AU} — a(AG) — kU —D} =O k for all 7. Therefore the left side of (*) is constant for f > s, and is equal to its value at time s, 1. X (s}. Hence A(X (r}) defines a martingale. (b) We apply the optional stopping theorem with T = min{ : X(t) € {0, a}} to obtain E(A(X(T))) = E(4(X(0))), and therefore (1 — 2(m))A(n) = A(m) as required. It is necessary but not difficult to check the conditions of the optional stopping theorem. 

11, {a} Since ¥ is a submartingale, so is ¥* (sec Exercise (12.1.6)). Now 

E(Y, my 1 | Fn) = ELE) iy | Fngi)| Fn} = Etim | Fn). Therefore {E%S. mn | Fn} : m > O} is (a.s.) non-decreasing, and therefore converges (a.s.} to a limit M,,.. Also, by monotone convergence of conditional expectation, E(Mnot | Fn) = tim B{EMmp1 | Foi) | Fa} = im 20pm | Fn) = Mey and furthermore E(Mn) = litm—-oo EQ) < M. Itis the case that My is ¥,-measurable, and therefore it is a martingale. (b) We have that Zn = Mn — ¥» is the difference of a martingale and a submartingale, and is therefore a supermartingale. Also M, > Y,' > 0, and the decomposition for ¥, follows. (c) In this case Z, is a martingale, being the difference of two martingales. Also M, > EY, | Fry = Y,+ > ¥y ws., and the claim follows. 12. We may as well assume that 7 < P since the inequality is trivial otherwise. The moment generating function of P — C; is M(t) = gl (Put12,2yo%t , and we choose ¢ such that M(t) = i, ie., = —2(P — yt)/a*. Now define Z_, = minfe’**, 1} and F_ = o(C, Co,..., Cn). Certainly E|Z,| < co; also E(Zn41 | Fn) = B(ef%+1 | Fy) = ef M(t) = ef and E{Zn41 | Fn) < 1, implying that E(Z,4) | Fx) < Z,_. Therefore (Zn, F,) is a positive supermartingale, Let T = inf{n : ¥, < 0} = inf{m : Z, = 1}. Then 7 A m is a bounded stopping time, whence E{Zp)) > E(Zyp am) >= E(T < m). Let m — o0 to obtain the result. 

13. Let F, = 0(R), R2,..., Rn). (a}O < Y, < 1, and ¥, is #,-measurable. Also E(Rntz( nl | Ra)na}== Rahn + ntr+ob'ais whence ¥, satisfies E(¥,41 | Fn) = Yn. Therefore {Y¥, : n > 0} is auniformly integrable martingale, and therefore converges a.s. and in mean. (b) In order to apply the optional stopping theorem, it suffices that F(T < oc) = | (since ¥ is uniformly integrable). However P{T > n) = 3 . ' al =(n+1)!30. Using that theorem, E{¥;) = E(¥p), which is to say that E{7/(T + 2)} = i. and the result follows. (c) Apply the maximal inequality. 

406 

Problems Solutions [12.9.14]-[12.9.17] 

14. As inthe previous solution, with F, the o-field generated by A, A2,... and Fr, ees Rata R R B 19)= (RoeRa + Bn t+ **a** Ane) (eB)Rn + Br * Ream)Ry + Bn + An (Rew)Ra+ Bn R, = * ——— = Yas Rn t+ Bn sothatE(¥n41 | Fn) = E{EYni1 | Gn) | Fa} = Yn. Also |Yn| < 1, and therefore Y, is a martingale, We necd to show that P(T < 9.0) = 1. Let /, be the indicator function of the cvent {FT > nm]. We have by conditioning on the A, that EUn | A) = []jooa—] (-s¢5)]2+i Sj > |[jofas] (-s35)2+1 5; ast — oo, where Sj = an A;. The infinite product equals 0 a.s. if and only if x (2+5;) lies as. By monotone convergence, P(T < 90} = | under this condition. If this holds, we may apply the optional stopping theorem to obtain that E(¥;) = E(¥9), which is to say that B(1- 4?)1+A =<.l 24+ Sy 2 15. At each stage &, let Ly be the length of the sequence ‘in play’, and Ict ¥; be the sum of its entnes, so that Lp = 7, Yo = San x;. If you lose the (4 + 1)th gamble, then £y4; = £44 1 and Yoiy = Yep + 2, where 2; is the stake on that play, whereas if you win, then Lg ,1 = Ly — 2 and Your = ¥e — 2g; we have assumed that Ly > 2, similar relations being vulid if £; = 1. Note that L, is arandom walk with mean step size —1, iraplying that the first-passage time T to 0 is a.s. finite, and hus all moments finite. Your profits at time & amount to ¥y — Fz, whence your profit at time 7 is ¥y, since Fr = 0. Since the games are fair, ¥;, constitutes a martingale. Therefore E(¥ 7,4.) = E(¥p) # QO for all m. However 7 Am -> T as. asm — oo, so that Fran — Fr as. Now E(¥7} = 0 4 limp +00 E(¥7 ay), and it follows that (¥7 4. : 9 = 1) 15 not uniformly integrable. Therefore Z(SUD», Fram) = 00; see Exercise (7.10.6). 16. Since the game is fair, E(Sy41 | Sa} = Sx. Also |S,| < 1+2+---+ < 90. Therefore Sy 1s a martingale. The occurrence of the event {4 = n} depends only on the outcomes of the coin-tosses up to and including the ath; therefore WV is a stopping time. A tail appeared at time N — 3, followed by three heads. Therefore the gamblers G), G2, ..., Gy 3 have forfeited their initial capital by time NV, while Gyy_; has hadi + 1 successful rounds for 0 <i <2. Therefore Sy = N —(p7! + p72 + p74), after alittle calculation. It is easy to check that N satisfies the conditions of the optional stopping theorem, and it follows that E($)) = E(Sg) = 0, which is to say that E(W) = pol +p -*4p-3. In order to deal with HTH, the gamblers are re-programmed to act as follows. If they win on their first bet, they bet cheir current fortune on fails, returning to heads thereafter. In this case, Sy = N—-(p 14 Pp 29 1) where g = | — p (remember that the game is fair), and therefore EWN) = pl + pg". 17. Let Fa = o({X;,¥ 2 1 < i < n}), and note that 7 is a stopping time with respect to this filtration. Furthermore F(T < oo) = | since 7 is no larger than the first-passage time to 0 of cither of the two single-coordinate random walks, each of which has mean 0 and is therefore persistent. Let a? = var(X,) and af = var(¥,). We have that U, — Ug and V, — Vo are sums of independent summands with means 0 and variances a? and af respectively. It follows by considering 

407 

[12.9,18]-[12.9.19] Solutions 

Martingales 

the martingales (U/, — Ug)" —na} and (Vy, — Vo)” — nos (see equation (12.5.14) and Exercise (10.2.2)) that E((Ur — Up)?} = ofET), EL(Vr — Vo)?} = of E(T). Applying the same argument to (U, + ¥,) — (Uo + Yo), we obtain E{ (Ur + Vr — Up — Vo)?} = ECTYEL(X, + ¥1)*} = ECP)(a? + 2c + 09). Subtract the two earlier equations to obtain 

(*)} E{(Ur — Up)(Vr — Vo)} = cK(T) if ECT) < oo, Now Uy Vy = 0, and in addition E(Uy} = Up, E(Vy) = Vo, by Wald’s equation and the fact that E(X1) = E(¥)) = 0. It follows that -E(@/g Vg) = cE(T) if E(?) < oc, in which case e< 0. Suppose conversely that ¢ < 0. Then (+) is valid with T replaced throughout by the bounded stopping time T A m, and hence 

0 © EWU ramVram) = Z(UgVo) + cE(T Am). 

Therefore R(T Am) = E(€/p ¥o)/(2|e]} for all m, implying that E(7) = limm—+oo E(f Am) < 09, and so Z(7') = —E(Uq Va)/e as before. 

18. Certainly 0 < X, < 1, and in addition X, is measurable with respect to the o-field #, = a(R), R2,..., Ra). Also E(Ryi1 | Ra) = Ra — Rn/(52 — 2), whence 2(X,.1 | Fa} = Xan. Therefore X, is a martingale. A strategy corresponds to a stopping time. If the player decides to call at the stopping time 7, he wins with (conditional) probability X, and therefore PF(wins} = E(X 7), which equals E(Xy} (= 5) by the optional stepping theorem. Here is a trivial solution to the problem. It may be seen that the chance of winning is the same for a player who, after calling “Red Now”, picks the card placed at the bottom of the pack rather than that at the top. The bottom card is red with probability ;. irrespective of the strategy of the player. 19. (a} Asums of money in week¢ is equivalent tao asums /({1+a@)}' in week0, since the lattersum may be invested now to yield s in week f¢. If he sells in week z, his discounted costs are ye cf(l +o)" and his discounted profit is X;/(1 + a}. He wishes to find a stopping time for which his mean discounted gain is a maximum. Now if Cc - SU +ey"e = —{(1+a)7 - i}, n=l a so that (7) = B{{1 +a) Zp} — (e/a). (b) The function Atv) = ay — i P(Z, > y)dy is continuous and strictly increasing on [0, 00), with #(0) = —E(Z,) < O and Aty} + 00 as y — oc. Therefore there exists a unique y (> 0) such that A(y~} = 0, and we choose y accordingly. (c) Let #, = o(2,, Z2,..., Z_). We have that E(max{Z,, y}) = 7 +¥1%] [1 — G(y)]dy = (Ll +e@)y where G(y) = P(Z, < y). Therefore E(V,4) | Fa) = (1 +a) "vy < Vy, $0 that (Vp, Fa) is a non-negative supermarlingale. 

408 

Problems 

Solutions [12.9.20]-[12.9.21] 

Let jz(t)} be the mean gain of following the strategy ‘accept the first offer exceeding r — (c/e)’. The corresponding stopping time T satisfies PCF =n) = G(r}"C1 — G(r)), and therefore oo w(t) + (e/a) = SC E{C 40) *Zrierany} a0 os = Sod $0) "G(z)"1 — G@NE(Z | Z1 > 0) a=0 lia me = — —— grfl—Gir+ l1-Giyhdye. ae (.— G(r) [ (1 - Gy) y} Differentiate with care to find that the only value of ¢ lying in the support of Z, such that z'(r} = 0 is the value z = y. Furthermore this value gives a maximum for y(t). Therefore, amongst strategies of the above sort, the best is that with t = y. Note that w(v) = yGi 4+ a) — (e/a). Consider now a general strategy with corresponding stopping time 7, where P(7 < 00) = 1. For any positive integer m, T Am is a hounded stopping time, whence E( Vram} = E(¥o} = y{l+a). Now \Vram| < S725 [Vil and 37725 E|j| < oo. Therefore {Vramq at = 0} is uniformly integrable. Also Vram —> Vr as. as mt — oc, and it follows that E(Vy,,,} ~ EC’). We conclude that (FT) = E(Vy) -— (ef) < y(l +@) — (c/a) = p(y}. Therefore the strategy given above is optimal. (d) In the special case, P(Z, > ¥} = (y — 1) 2 for y > 2, whence y = i0. The target price is therefore 9, and the mean number of weeks before selling is GQ} /(1 — Gf») = 80. 20. Since Gis convex on [0, oc) wherever it is finite, and since G(1) = 1 and G’(1) < 1, there exists a unique value of y (> 1} such that G(y} = 4. Furthermore, Fy = 42" defines a Martingale with mean E(¥p) = 4. Using the maximal inequality (12.6.6), P(supZ, = k) = P(sup Y¥, = n*)k < a1 . n i’ i 

for positive integers &. Therefore 

ol E(sup(sup Zp)Zn) << > ASa 21. Let Mf, be the number present after the mth round, so Mg = K, and M,4,; = M,—Xy4i.n > 1, where X,, is the number of matches in the wth round. By the result of Problem (3.11.17), EX, = 1 for all 2, whence E(M,4) tat 1 | Fx) = Ma ta, where ¥,, is the o-ficld pencrated by My, M,,..., Afn. Thus the sequence {M, +} is a martingale. Now, NV is clearly a stopping time, and therefore K = Mj +0 = E(My + N} = EN. We have that Ef (Mast tat 1)*4+ Masi | Fa} = (My +n)" — (Mp 4+ 2E(Xn 41 — 1) + Ma +E{(Xn 41 — 1)? — Xngt Fa} < (Mn tn)?+ Ma, where we have used the fuct that var(Xni Fr = 1 if M, > i, | Fn) to if My = 1. 

409 

[12.9.22]-[12.9.24] Solutions 

Martingales 

Hence the sequence {(44, + ny? + M,,} is a supermartingale. By an optional stopping theorem for supermartingales, K? 4K = M2 + Mo = E{(My + NY + My} = E(N’), and therefore var(N} =< XK. 22. Inthe usual notation, E(Mis 5 st+t ; 3 +1) F) = e( (} Wiaidat i5 Wt) da — 5{W(s +1) — W(s) + Wo} | Fr) = M(s) + 4W(s) — W(SE((WG +) — W)P F.) = Mos) as required. We apply the optional stopping theorem (12.7.12) with the stopping time 7 = inf {x : Ww) € fa, b}}. The hypotheses of the theorem follow casily from the boundedness of the process fort € [0, 7], and it follows that e( FiT Wn) du — swiry’); =0. * Hence the required area A has mean F(A)a =E ul W(ujdu} =.l 2(W(T))= ~e?1 ( -———b } + -b?1 (--a }. (f @ “) gi(WY) = 34 (3)+; a—b [We have used the optional stopping theorem twice actually, in that E(W(7T)) = 0 and therefore P(W(T) = a) = —8/{a — b)] 23, With F, = o(W(u)}:0< 4 < 5), we have fors < f that 

E(R(t)? | F5) = E(|W(s)|* + |W() — WG)? + 2Wis)- (WO) — Ws) | Fs) = ROS)? + @ — 58), and the first claim follows. We apply the optional stopping theorem (12.7.12} with 7 = inf{n : | W ()| = a}, as in Problem (12.9.22), to find that 0 = E(R(7')* — 7) = a? — ECT). 24, We apply the optional stopping theorem to the martingale W(t) with the stopping time T to find that E(W(T)) = —a(l — pp) + bpp = 0, where pp = P(W(T) = 6). By Example (12.7.10), W(t)? —tisa Thartingale, and therefore, by the optional stopping theorem again, 

**==> picture [197 x 15] intentionally omitted <==**

whence E(7} = ab. For the final part, we take @ = & and apply the optional stopping theorem to the martingale exp[@ W (rf) — 5078] to obtain 

**==> picture [369 x 54] intentionally omitted <==**

410 

## Diffusion processes 

## 13.3 Solutions. Diffusion processes 

1. It is easily seen that 

B{X(t+h)—X() X()} = A—pwXWk + oH), E({X@ +h) — X()}* |X) = A+ wXWA t off), which sugecst a diffusion approximation with instantancous mean a(7, x) = (A — yt)x and instantaneous variance b(t, 1) = (A + pr. 

2. The following method is not entirely rigorous (it is an argument of the following weil-known type: it is valid when it works, and not otherwise}. We have that 

**==> picture [370 x 84] intentionally omitted <==**

3. Using Exercise (13.3.2) or otherwise, we obtain the equation 

**==> picture [84 x 21] intentionally omitted <==**

with boundary condition M(0, @} = 1. The solution is M(t} = cxp{ So (2m + 45th. 

4. Using Exercise (13.3.2) or otherwise, we obtain the equation 

aM ah — =-9—+19*m at a0 1 2 with boundary condition 4 (0, 8) = 1. The charactenstics of the equation are given by 

dt d@ 24M 1 6 62M’ 

with solution f(r, 4) = eA?142 e(fe—*) where zg is a function satisfying 1 = e4?142 #(@). Therefore M =exp{4e2(1 — e774}. 

41] 

[13.3.5]-[13.3.10] Solutions 

Diffusion processes 

5. Tixt > 0. Suppose we are given W)(s), Wots), Wats), for0 < s < +. By Pythagoras's theorem, Rit tu)? = x? + x3 + x¢ where the X; are independent V( Wj (f), #) variables. Using the result of Exercise (5.7.7), the conditional distribution of R(t + u)? {and hence of R(t + u) also) depends only on the valae of the non-centrality parameter @ = Rr)? of the relevant non-central x? distribution. It follows that # satisfies the Markov property. This argument is valid for the x-dimensional Bessel process. 6. By the spherical symmetry of the process, the conditional distribution of R(s +a) given R(s) = x is the same as that given W(s) = (x, 0,0). Therefore, recalling the solution to Exercise (13.3.5), P(R(st+a)<y R(s)=x) = Qo Faas1 EXP 4 —3(uw — x)? +07 + w? p du dv dw =|p-o¥ IJo=0an |Joxoi exp}(2ra)3/] 2PES2 roa 2a if] TT2 | 62 sin 8 dO de dp _ **i** ge Plt20a fy f=)2a gf 2")2a 1 gy , und the result follows by differentiating with respect to y. 7. Continuous functions of continuous functions are continuous. The Markov property is preserved because g(-) is single-valued with a unique inverse. 12 8. (a) Since E(e” Winy =¢2°"' this is nota martingale. (b) This is a Wtener process (sec Problem (13.12.1}}, and is certainly a martingale. fe) With ¥; = o(Wis}:0< 5 <p andt,x# > 0, EL e+ nWe+u) = |40fut Wis)ds 7}; = (t+a) Wit} — [At Wis} ds — |if itu Withds =tWiry — |40 t Wis) ds, 

whence this is a martingale. [The integrability condition is casily verificd.] 9, (4a) Withs < t, $(f) = S(s}exp{att —5)+ 6(W(t}) — W(s))}. Now Wit) — W(s) is independent of {[W(a) :0 < w < s}, and the claim follows. {b} S(z) is clearly integrabie and adupted to the filtration ¥ = (¥;) so that, for s < r, E(S(t)| Fs) = S()R(explace — 5) + b(WE) — W(s))} | Fs) = Sts)expla(t — 5) + 307¢ —5)}, which equals $(s) if and only if@ + 3h = 0. In this case, EC$(t)) = EGS(O)) = 1. 10. Either find the instantaneous mean and variance, and solve the forward equation, or argue directly as follows. With s < 7, P(S() < y | S{s) =x) = P(bW(t) < —at + log y | bW{s) = —as + log x). Now b( W(t} — W(s})} is independent of W (s) and is distributed as N’(0, b(t —s}}, and we obtain on differentiating with respect to y that fit,y|s.x)=“— ee exp _ Gog(y/) — ae — 8)? x.y 29 yy 2nb2r — 5) 2b°(t — s) a 

412 

Excursions 

and the Brownian bridge 

Solutions [13.4.1]-[13.6.1] 

## 13.4 Solutions. First passage times 

1, Certainiy X has continuous sampie paths, und in addition E|X(#)| < co. Also, ifs < 2, F(X() | Fs) _ X(s)e2?152 (sg (eftPate WO— Wis} | Fs) _ Xtsjer1 p2 (ts), 78142 (f—s) = X(s) as required, where we have used the fact that W(t} — W(s) is N(0, f — s} and is independent of ¥;. 2. Apply the optional stopping theorem to the martingale X of Exercise (13.4.1), with the stopping time 7, to obtain B(X(7)) = 1. Now W() = aT + 6, and therefore E(e#7 +) = 1 where i = (a0 + 507. Solve to find that 

**==> picture [180 x 22] intentionally omitted <==**

**----- Start of picture text -----**<br>
E(e¥?) =a exp {—6(/22 — 2+ a)}<br>**----- End of picture text -----**<br>


is the solution which gives a moment generating function. 

3. We have that 7 < w# if and only if there is no zero in (u,¢], an cvent with probability | — (2/7) cos} {/u/t}, and the claim follows on drawing a triangle. 

## 13.5 Solution. Barriers 

1. Solving the forward equation subject to the appropriate boundary conditions, we obtain as usual that P, f(t.9) = gt, y |) te"gee, y | -d) -foO 2me*™* e(t, y | x) dx 1 where g(t, y |x) = (2nt)2 exp{—(y — x — mi)*/(2e)}. The first two terms tend to O as f > 00, regardless ofthe[sign][ of][ m.] As[ for the][integral,][make][the][substitution] w = (x — y — mt)/,/1 to obtain, ust -> oO, _pee—20 a amermy®20_1ele2 du > { 2|m|e—20 —lly ififm. m ><0,0. 

13.6 Solutions. Excursions and the Brownian bridge 1. Let f(t, x) = (Qrty7 1Be /22), It may be seen that P(W(t) > «|Z, WO) =0) = ae)Ww >x Z,WO}=w) where Z = {no zeros in (G, ¢]}; the small missing step here may be filled by conditioning instead on the event {W(e) = w, no zeros in (€, t]}, and taking the limit ase | 0. Now, if w > 0, P(Wit) >x,Z Wi) = ur) = |xoO {ft,y —w)— f(t, y+ w)} dy by the reflection principie, and ox ; ul P(Z WO) =w) =1- 2 fw f@yody -|ul! i, wdy 413 

[13.6.2]-[13.6.5] Solutions 

Diffusion processes 

by a consideration of the minimum valuc of W on (0, ¢]. It follows that the density function of W{r), conditional on Z 1 {WO} = w}, where w > O, is 

> hiw(x) = LGGx x=- w) —= fet)f(t, x>0O. Divide top and bottom by 2w, and take the limit as w | 0: wolim Ay w(x)(x) = ——{@,0)1 Seafax xt e 2IO, a 0. 2, It is a standard exercise that, for a Wiener process W, E{ 1-7 W(t) | Wis) =a, WO) = 0} =a (=)—s 7 E{W(s)* | W(0) = W(1) =O} =s(1—s), ifQ0 <s <f <1. Therefore the Brownian bridge B satisfies, ford <5 <¢ <1, 

> E(B(s)B(t)) = E{ B(s)E(B(e) | B(s))} = Tal-? EB) =s(l—r as required. Certainly E(B{s)) = 0 for all s, by symmetry. 3. W is a zero-mean Gaussian process on [0, 1] with continuous sample paths, and also Wo) — W(1) = 0. Therefore W is a Brownian bridge if it has the same autocovariance function as the Brownian bridge, that is, c(s,?) = min{s,t} — st. Fors < , cov(W(s), Wiz) = cov(W(s) — sW(1), W) —1W()) =s — ts —st4st=s—st since cov(W (x), W(a)) = min{x, v}. The claim follows. 

4, Either calculate the instantaneous mean and variance of W, or tepeat the argument in the solution to Exercise (13.6.3). The only compiication in this case is the necessity to show that W(t) is as. continuous at = 1,i.c., that a7! W(u — 1) -> Oa.s.as uu > oo. There are various ways to show this. Certainly it is true in the limit as # —> oo through the integers, since, for integral u, W(u — 1) may be expressed as the sum of z— 1 independent NV (0, 1) vanubles (use the strong jaw). It remains to fill in the gaps. Let # be a positive integer, let x > 0, and write My, = max {|W {u) —-Wi)|:n2<u<nt 1}. We have by the stationarity of the increments that 

**==> picture [368 x 152] intentionally omitted <==**

414 

Stochastic calculus 

Solutions [13.7.1]-[13.7.5] 

## 13.7 Solutions. Stochastic calculus 

1. Let F; = o(Wy 20 < 4 <5). Fix > 1 and define X,(k) = |Wyrjqe| forO < & < 2". By Jensen’s inequality, the sequence {X,(k) : 0 < k < 2") is a non-negative submartingale with respect to the filtration Fj; /92, with finite variance. Hence, by Exercise (4.3.3) and equation (12.6.2), XR = max{X,(k) :0 < k < 2"} satisfics E(X*?) ox ag Xf -2fiu xP(X® > x}dx < 2 |Q E(Wyliye~ oy) dx = zai wi f0 ax} = 2E(W,' X*) < 2\/E(WZ)EC(X#2) —_ by the Cauchy—Schwarz inequality. Hence E(X*?) < 4E(W?). Now xe? is monotone increasing inn, and W has continuous sample paths. By monotone convergence, 

**==> picture [211 x 101] intentionally omitted <==**

2. See the solution to Exercise (8.5.4). 

3. (a) We have that 

The first summation equals we, by successive conceliation, and the mean-square limit of the second summation is ¢, by Exercise (8.5.4). Hence litmy—+o0 f) (n) = iw? = ht in mean square. Likewise, we obtain the mean-square limits: lim a) = WP +58 tim fam) = lim fan) = 47. 

**==> picture [368 x 219] intentionally omitted <==**

415 

[13.8.1]-[13.8.1] Solutions 

Diffusion processes 

after prolonged integration. By the linearity of the definition of U, it is a Gaussian process. From the calculation above, it has autocovariance function e(s, +f) = (ePtt-s) —e BUS) 728). From this we may calculate the instantaneous mean and variance, and thus we recognize an Ornstein-Uhlenbeck ptocess. See also Exercise (13.3.4) and Probiem (13.12.4). 

## 13.8 Solutions. The Ité integral 

1. (a) Fiat > Oandieta > | andé =t/n. We write tf; = jr/n and V; = W;,. By the absence of correlation of Wiener increments, and the Cauchy-Schwarz inequality, 

**==> picture [358 x 467] intentionally omitted <==**

Therefore, 

(b) As 2 — 00, 

The fact that the last two terms tend to Oin mean square may be verified in the usual way. For example, 

Ité’s formula 

Solutions [13.8.2]-[13.9.1] 

(c) It was shown in Exercise (13.7.3a) that — W; dW, = 5w? - $t. Hence, (| /0ft w.aWw,| 2) = {ECW} — 2E(WZ) + 27} = 327, and the result follows because =(W?) =f. 2 Fixt > Oandr > 1, and let d = t/n. We set Vj = Wyz/n. It is the case that X,; = limp—+oo 3°4) ¥tj—1 — t)). Each term in the sum is normally distributed, and all partial sums arc maltivariate normal for ail 6 > 0, and hence also in the limit as 6 + 0. Obviously E(X;) = 0. For 5<f, E(X;X;) =|Oo t #0i E(W,Ss W,) da du = f0 t [JOs min{u, v}dudu = dy[ 12ga7 wtfAO‘ wct—w) d“=52ft_§(5-3).2 6 

Hence var(X;} = 48, and the autocovariance function is (xx) <3,/° (L-£ PLAS, PON 1 é)° 

3. By the Cauchy—Schwarz inequality, as n — oc, E[{E(Xn | $) —E(X | 9)}"]2 < E[E{(Xn — X)*|G}] = E[(Xn — X)*] > 0. 

4. We square the equation|| 7 (¥v*) + %2)|l2 = || + %2|| and use the fact that || 7 (v;}|l2 = ||; || for i = 1, 2, to deduce the resuit. 5. The question permits us to use the integrating factor e#' to give, formally, etx, t W. r -[0 epsds - ds = ef W, — pf0 ef W, ds on integrating by parts. This is the required result, and substitution verifies that it satisfies the given equation. 6. Finda sequence ¢ = (¢) of predictable step functions such that ||6 — ¥|| > Oasn > oo. By the argument before equation (13.8.9), 1p) DS I(r) as 2 > oc. By Lemma (13.8.4), 46}|l2 = ||@ ||, and the claim follows. 

## 13.9 Solutions. Ité’s formula 

1. The process Z is continuous and adapted with Zp = 0. We have by Theorem (13.8.1 1) that E(Z; ~ Zs | ¥s) = 0, and by Exercise (13.8.6) that 

**==> picture [198 x 26] intentionally omitted <==**

The first claim follows by the Lévy characterization of a Wiener process (12.7.10). 

417 

[13.9.2]-[13.10.2] Solutions 

Diffusion processes 

We have in » dimensions that R* = x? + x3 cA OGr GS x2, and the same argument yields that Z, = ¥; fg(Xi/R) dX; is a Wiener process. By Example (13.9.7) and the above, d(R?) t H xX, = 22 Xi dX; tandr= 2R De dX; +ndt =2RdW +ndt. 2. Applying Itd’s formula (13.9.4) to ¥ = Wf we obtain d¥; = 4W? dW; + 6W? dr. Hence, EY) =e{ JO[ t aw? aWs) +e( |/0 t 6w?as} = 6 |0 t sds = 327. 

3. Apply It6’s formula (13.9.4) to obtain d¥; = W; dt + td W;. Cf. Exercise (13.8.1). 4. Note that X; = cos W and X> = sin W. By Ité’s formuia (13.9.4}, dY = d{X, +iX2} =dX) +i dX2 =d(cos W) + id(sin W) = —sinWdW — cosWdr+icosWdW — 3 sin Wadi. 

5. We apply [tG’s formula to obtain: fa} (l4ndX =-Xdr+dw, (b) dX = -}Xdt4+ V1- X2 aw, So d x =-s1/X dt QO -—-a/b x dW. () i(y) +( 7a o }ly 

## 13.10 Solutions. Option pricing 

**==> picture [354 x 126] intentionally omitted <==**

(b) We have that Sy = ae? where a = $; and, under the relevant conditional Q-distribution, Z is normal with mean y = (7 — 50°)(T — tf) and variance t? = 02(T — t), The claim now foliows by the result of part (a). 2 (a) Setéct, $} = EG, Se) and yr @, $) = w(t, 5;), in the natural notation. By Theorem (13.10.15), we have Wy = 4; = 0, whence v(t, x) = c for all ¢, x, and some constant c. (b) Recall that 2S = pSdt +oSdw. Now, 

ES +e") = a(S? + re") = (oe S)* dt + 28 dS te" dy + wre” dz, 

418 

Option pricing 

Solutions 

[13.10.3]-[13.10.5] 

by Example (13.9.7). By cquation (13.10.4), the portfolio is sclf-financing if this equals S$d¢S + wre’ dz, and thus we arrive at the SDE e” dy = —S dS — oS? dr, whence w(t, S) = - |0 t eSdSu— of0 eS?t dy, {c) Note first that 7, = fe S, du satisties dZ, = S;dt. By Example (13.9.8), d(5;2;) = 2; dS; + 3? dt, whence d(eS +e) = ZedS8, 4+ SP dete’ dw tre dt, Using equation (13.10.4), the portfolio is self-financing if this equals Z; ¢S; + yre"! dt, and thus we require that e”? dy = ~ 5S? dt, which is to say that w(t, S) = — |40 i e #82 du. 

3. We need to check equation (13.10.4) remembering that d44, = 0. Each of these portfolios is self-financing. 

(a) This case is obvious. (b) d(ES + yy) = dQS? — 82-1) = 28 dS + at —dt =éedS. (cy) dES +4) =—-S—tdS+S=EdS. (d) Recalling Exampie (13.9.8), we have that 

**==> picture [318 x 26] intentionally omitted <==**

4, The time of exercise of an American call option must be a stopping time for the filtration (F;). The value of the option, if exercised at the stopping time rt, is ¥; = (S; — K)T, and it follows by the usual argument that the value at time O of the option exercised at t is Eg(e"' ¥,). Thus the value at time 0 of the American option is sup, {Eg{e~'* V;)}, where the supremum is taken over all stopping times 7 satisfying P(t < 7) = L. Under the probability measure Q, the process e~"! Vy is a martingale, whence, by the optional stopping theorem, Eg(e"* Vr} = Vp for ali stopping times r. The claim foliows. 

5. We rewrite the value at time 0 of the European cali option, possibly with the aid of Exercise (13.10.1), as 

## eTE( (So exp{rT — la*T +ovTN}— K)*) = E((So exp{— ho°T +oaV/TN}\- Ke ory) ; 

where V is an N(0, 1) random variable. [t is immediate that this is increasing in Sq and r and is decreasing in K. To show monotonicity in 7, we argue as follows. Let 7; < T2 and consider the European option with exercise date 7,. In the corresponding American option we are allowed to exercise the option at the earlier time 7,. By Exercise (13.10.4), itis never better to stop cariier than Ts, and the claim follows. 

Monctonicity in ¢ may be shown by differentiation. 

419 

(13.11.1]-[13.12.2] Solutions 

Diffusion processes 

## 13.11 Solutions. Passage probabilities and potentials 

1. Let H beaclosed sphere withradius & (> |w|), anddefine pp(r) = P(G before H | [Way] =r). Then pr satisfies Laplace’s equation in fe? and hence 

**==> picture [369 x 73] intentionally omitted <==**

2. The electrical resistance 2, between 0 and the sct A, is no smailer than the resistance obtained by, for every i = 1,2,..., ‘shorting out’ all vertices in the set A;. This new network amounts to a linear chain of resistances in scrics, points labelled A; and A;) being joined by a resistance if size Nj |. It follows that x 1 R(G) = lim, Ra > > rn i=0 By Theorem (13.11.18), the walk is persistent if 57; Nn; =o. 3. Thinking of G as an electrical network, one may obtain the network H by replacing the resistance of every edge e lying in G but not in H by cc. Let 0 be a vertex of A. By a well known fact in the theory of electrical networks, R(H) => R(G), and the result follows by Theorem (13.11.19). 

## 13.12 Solutions to problems 

lL @ra=aWwt fa*) has continuous sampie paths with stationary independent increments, since W has these properties. Also T (t}/a is N(O, t/a), whence T(t) is NO, £). (b} As for part (a). 

{c} Certainly V has continuous sample paths on (0, 90}. For continuity at 0 it suffices to prove that merry —+ Qas.asr | 0; this was donc in the solution to Exercise (13.6.4). If (u,v), (s,¢) are disjoint time-intervals, then so are (vay, @o so): since W has independent increments, so has V. Finally, Vist+t— V6) =1Ws +2)1) —s{wo) - Wet} 

is V(O0, By ifs,¢ > G, where 

**==> picture [86 x 23] intentionally omitted <==**

**==> picture [369 x 55] intentionally omitted <==**

as required. 

420 

Froblemis 

Solutions [13,12.3]-[13.12.4] 

Ifu(s) =s,u() = 1-4, thenr() =2/(1 —1), andr—!(w) = w/{1 + wu) for0 < w < 00. In this ease X() = (1 —OWEe/U — 25). 3. Certainly U is Gaussian with zero means, and €/(0) = 0. Now, with 5; = erbt _ |], EUG +h) |UQ =a) =e FORwes a) | Wis) = we} = uePl)BE _ 4 — Buh + oh), 

whence the instantaneous mean of U is a(t, u) = —fx, Secondly, 5; ; , = 5¢ + 2peFt h + off), and therefore 

**==> picture [257 x 45] intentionally omitted <==**

It follows that 

**==> picture [318 x 26] intentionally omitted <==**

and the instantancous variance is b(t, #4) = 2f. 

**==> picture [269 x 43] intentionally omitted <==**

with boundary condition M(6,0) = e!# Solve this equution (as in the exercise given) to obtain 

**==> picture [181 x 19] intentionally omitted <==**

the moment generating function of the given normal distribution. Now M(t, @) > exp{ 5070? f(2B)} asi — oc, whence by the continuity theorem V{z) converges in distribution to the N’(0, tg2 7p) distribution. 

If V0) has this limit distnbution, then so does V(r) for allt. Therefore the sequence (V(t,),..., V (tn) has the same joint distribution as (V(@) + 4),...,V¥@,_ + 4)) for all A, t),..., tp, whenever V (0) has this normal distribution. 

In the stationary case, E(V (t}} = 0 and, fors < ¢, 

## cov(V(s), Vy) = E{V()E(VG) vis} = E{V(s)2e FE) _ e(O)e tS 

where c(0) = var(V(s}), we have used the first part here. This is the autocovariance function of a stationary Gaussian Markov process (see Exumpile (9.6.10}}. Since ail such processes have autocovariance functions of this form (1.e., for some choice of f), all such processes are stationary Ormstein—Uhlenbeck processes. The autocorrelation function is p(s) — e~®/!, which is the characteristic function of the Cauchy density function 

**==> picture [142 x 23] intentionally omitted <==**

421 

(13.12.5]-[13.12.7] Solutions 

Diffusion processes 

5. Bartlett's equation (see Exercise (13.3.2)) for M is 

**==> picture [101 x 21] intentionally omitted <==**

subject to M(0, 6) = e°4_ The characteristics satisfy 

**==> picture [367 x 184] intentionally omitted <==**

which converges to e 7224/8 ag ¢ > 00. 6. The equilibrium density function g(y) satisfies the (reduced) forward equation 

d 1 d (x)i —dy(eg)78) + =-,-5(bg)Say?! ) =0 where a(y) = —8y and b(y) = 0% are the instantaneous mean and variance. The boundary conditions are Bye 12 dg = tao dy ~* y= ed. Integrate (+) from —e to y, using the boundary conditions, to obtain 

**==> picture [369 x 189] intentionally omitted <==**

Problems 

Solutions [13.12.8]-[13.12.8] 

The mean value of the final term is, by the Cauchy—Schwarz inequality, no larger than 

**==> picture [338 x 29] intentionally omitted <==**

**----- Start of picture text -----**<br>
n--m—L | ja—i-l i2 a—m—-1 |n—-i-l —<br>2d X;Xj41G 7 } 42 — a—m4<br>Jel yo SE a2 | pg 20 —my<br>**----- End of picture text -----**<br>


Combine this with («) to obtain 

E(My, Mmm)” < E(M2 3 2m)" S E(Mi om) S al It follows that B(a=)wo Myr an) = Don=)oO aya6 impiyig that ean Mon 1 9n < ua.s. Therefore the series which defines W converges uniformly with probability 1 (along a subsequence), and hence W has (a.s.) continuous sample paths. Certainly W is a Gaussian process since W(t) is the sum of normal variables (sec Problem (7.11,19)). Furthermore E(W (t)) = 0, and (Wis), WO) = st 2 3 sin(ks) sin (kt) cov(W(s), =i, 1+; 2. Pe 

since the X; are independent with zcro means and unit variances. It is an exercise in Fourier analysis to deduce that cov(W(s), W(t)} = min{s, 7}. 8. We wish to find a solution g(t, y) to the equation 

**==> picture [233 x 25] intentionally omitted <==**

satisfying the boundary conditions 

## g0,yJ= dy if [yl SB, g(t,y)=0 if|y| =o. 

Let g(t, y | @) be the N(d, t) density function, and note that g(-,| @) satisfies («) for any ‘source’ d. Let oo s.yy= >> CD ett, y | 2kb), k=-—0cO 

aserics which converges absolutely and is differentiable term by term. Since each summand satisfies (*), sodoes the sum. Now g(0, y) is acombination of Dirac delta functions, one at each multiple of 2. Only one such multiple lies in [—8, 6], and hence g{y, 0) = dyo. Also, setting y = b, the contributions from the sources at —2(k — 1)b and 2ké cancel, so that g(t, 6} = 0. Similarly g(t, —b) = 0, and therefore g is the required solution. 

Here is an alternative method. Look for the solution to (*) of the form e—*"? sin{ dn (y + b)/b}; such a sine function vanishes when |y| = &. Substitute into (*) to obtain A, = n22?/(862). A linear combination of such functions has the form 

**==> picture [157 x 28] intentionally omitted <==**

423 

[13.12.9]-[13.12.11] Solutions 

Diffusion processes 

We choose the constants a, such that g(0, y) = 4,9 for |y| < 6. With the aid of a little Fourier analysis, one finds that a, = bol sin(5 nz). Finally, the required probability equals the probubility that W® has been absorbed by time ¢, a probability expressibie as 1 — f°, f(t, y) dy. Using the second expression for f?, this yields 442i _— > -e7hat sin*(}nz). a n=l : 

9. Recall that U(t) = e727") is a martingale. Let 7 be the time of absorption, and assume that the conditions of the optionai stopping theorem ure satisfied. Then E(?/(Q)) = E(U(7)), which is to say that 1 = E24py, + e—2mbyy — Pa). 10. (a) We may assume that 2, b > 0. With 

pr(b) =P (Wit) > b, F(0,t)| WO) =a), 

we have by the reflection pnnciple that 

pr(b) = P(W(t) > b| WO) =a) — P(W(t) < —b| W(0) =a) =P(b-—a < Wit) <b+a| WO) =90), 

giving that 

**==> picture [321 x 115] intentionally omitted <==**

(b) We know that 

ifO0 <s < +. The claim follows since F (to, tg) © F(t), f2). (c) Remember that sinx = x + o{x) asx | 0. Take the limit in part (b) as fg | Oto obtain \/f|/f2. ll. Let M(t) = sup{W(s}:O< 5 < t} and recall that M(t) has the same distribution as |W(t)|. By symmetry, B( sap |W(s)| > uw) < 2P(M(t) > w) =2P(\W(t)| > wv). Oas<yr By Chebyshovy's inequality, PUW(| (|| =2 w)w) ~< K(W(t)?)——ul2 = -we 

By Chebyshovy's inequality, 

Fix € > 0, and let 

An(€) = {|W(s)|/s > € for somes satisfying wles«< 2"). Note that An(e) € { 2 les<2nsup |W{s)| > pais) Cé O<ssup<2" |W(s)| = 28 

424 

Problems 

Solutions [13.12.12]-[13.12.13} 

for all large #, and also 

X= E[ O<s=2"sup |W(s}|>2°°2n/3 | s n=l3So =aaanantl < 00. Therefore $~,, (An (€}) < oc, implying by the Borel Cantelii lemma that (a.s.) only finitely many of the A,(e) occur. Therefore ri W(t} > Oas. ast + oo. Compare with the solution to the relevant part of Exercise (13.6.4). 12. We require the solution to Laplace's equation V7p = 0, subject to the boundary condition PLLw= ifwee.ifwe H, Look for a solution in polar coordinates of the form x pir, 8) = Ss r" fan sin(n@) + By cos(né)}. n=0 

Certainiy combinations having this form satisfy Laplace's equation, and the boundary condition gives thal 

**==> picture [292 x 30] intentionally omitted <==**

where 

**==> picture [118 x 21] intentionally omitted <==**

The collection {sin(m2), cosGn) > m > OQ} ure orthogonal over (—27, 27}. Multiply through (*) by sin(mé@) and integrate over (--7, 7) to obtain ma, = {1 — cos(t)}/m, and similarly bp = 5 and by = O form > 1. 13. The joint density function of two independent A (0, ¢) random variables is (2x2)! exp{—(x? + y*) /(@t)}. Since this function is unchanged by rotations of the planc, it follows that the two coordinates of the particle’s position are independent Wiener processes, regardless of the orientation of the coordinate system. We may thus assume that / is the line x = d for some fixed positive d. The particle is bound to visit the line { sooner or later, since P(W (ft) < d forall f) = 0. The first-passage time T has density function 

**==> picture [142 x 22] intentionally omitted <==**

Conditional on {7 = t}, D = W2(7) is NCO, ¢}. Therefore the density fanction of PD ts a) es) ~ od 2442 d fot) = i forri ||OFr@Ofr@dt= [ axel e WENO) gpaqlula dd ER, giving that D/d has the Cauchy distribution. The angle © = POR satisfies @ = tan~'(D/d), whence | @ 1 MO<6#)=EP(D<dtanAy=-+2 9 , ||< 37. 

425 

[13.12.14]-[13.12.18] Solutions 

Diffusion processes 

14. By an extension of Ité’s formula to functions of two Wiener processes, 6) = u(W), Wo) and ¥ = o(W, Wo) satisfy dU = uy dW, + uy dWy + Fuzz + by) dt, AV = vy dW) + vy dWy + dure + vy) dt, where #,, Uyy, etc, denote partial derivatives of a and v. Since @ is analytic, u and wv satisfy the Cauchy—Riemann equations a, = vy, #y = —vy, whence uw and v are harmonic in that vx, + Hyy = Uxx + Uyy = 0. Therefore, dU =4,dW, +uydWy, dV =—aydW) +4, dW. The matrix ( uy“x aux ) is an orthogonal rotation of 8 when ua +u; = 1. Since the joint distribution of the pair (W], W2) is invariant under such rotations, the claim follows. 15. One method of solution uses the fact that the reversed Wiener process {W(t—s})-—W(t): Gs < t} has the same distribution as {W(s):0 <s <r}. Thus M(t)— Wr) = maxges<;{W(s)—W(r)) has the same distribution as maxp<,,<;{W(u) — W(O)} = M(r). Alternatively, by the reflection principie, P(M(t) > x, Wt) <y) =P(W) = 2x — y) forx > max{0, y}. 

By differentiation, the pair M(t), W{1) has joint density function —26"(2x — y) for y < x, x = 0, where ¢ is the density function of the N(0, £5) distribution. Hence M(t} and M(r) — W(t) have the joint density function —2’(x + y). Since this function is symmetric in its arguments, M(t) and M(t) — Wit} have the same marginal distribution. 16. The Lebesguc measure A(Z)} is given by A{Z) = [ oO Aiwit=u) de, whence by Fubini’s theorem (cf. equation (5.6.13)), E(A(Z)) = |at}oO P(W(t} =u) dt =0. 17. LetO<a <b <e <d, and let M(x, y) = maxy<s<y Ws). Then M(c,d) — M(a,b) = max {W(s)— W(e)} + { Wee) — W(O)} — max {W(s) — Wey}. casad asseb Since the three terms on the right are independent and continuous random variables, it follows that P((M(c,d) = M(a,b)) = 0, Since there are only countably many rationals, we deduce that P((M(c, d) = M(a, b} for all rationals a < bcc < d) = i, and the result follows. 13. The result is easily seen by exhaustion to be truce when # = J. Suppose it is true forall m < a—1 where a > 2. WIfs, < 0, then (whatever the final term of the permutation) the number of positive partial sums and the position of the first maximam depend only on the remaining x» — 1 terms, Equality follows by the induction hypothesis, 

Gi If s_ > 0, then id Ar = D7 4,18), k=1 

426 

Problems 

Solutions § [13.12.19]-[13.12.20] 

where A,_1 (4) is the number of permutations with x, in the final place, for which exactly r — 1 of the first # — 1 terms are strictly positive. Consider a permutation 7 = (4). Xj..---.%i, yo Xk) with xg in the final place, and move the positionof x, to obtain the new permutation x’ = (xz, Nips tga +2 XG, )- The first appearance of the maximum in 7’ is at its rth place if and only if the first maximum of the reduced permutation (xj, Xj), -.-,4j,_,) is at its (r — 1)th place. [Note that r = 0 is impossible since s, > 0.] It follows that 

i B, = 9) Br_-1(h), k=] where B,_ (4) is the number of permutations with x, in the final place, for which the first appearance of the maximum is at the @ — Ith place. By the induction hypothesis, A4,_| (4) = 8,_1(k)}, since these quantitics depend on the n — 1 terms excluding x;. The result follows. 19. Suppose that Sq = yal Xj, GS m <= a, are the partial sums of » independent identicaily distributed random variables X;. Let A, be the number of strictly positive partial sums, and R» the index of the first appearance of the value of the maximal partial sum. Each of the nx! permutations of (X1, Xa,... , Xp} has the same joint distribution. Consider the &th permutation, and let %, be the indicator function of the event that exactly r partial sums are positive, and let 4; be the indicator function that the first appearance of the maximum ts at the rth place. Then, using Problem (13.12.18), 

**==> picture [369 x 366] intentionally omitted <==**

[13.12.21 ]-[13.12.24] 

Solutions 

Diffusion processes 

and similarly Vy = sup{t < 1: W(t) = x}, with ¥; = Lif Wer) 4 x for all ¢ [0, 1). Recall that (Ug and Vy have an arc sine distribution as in Problem (13.12.19). On the event {U, < 1}, we may write (using the re-scaling property of W) Uy =Ty +1 —Tr)U0, Ve = Tr + 1 — Tx)Vo, where Up and Vo are independent of Uy and V,, and have the above arc sine distribution. Hence t/, and Vy have the same distribution. Now 7, has the first passage distribution of Theorem (13.4.5), whence Se hae = — <= _- = ——— $< . fr,FxUo g(t) Vint3ae2t i a/@(T—$)=} Therefore, u—ft 1 t = | fi, —— _—, and fu, 7] 1 x2 @) [ FF,,U, tw) du ndatloa | dy <x < 21. Note that V is a martingale, by Theorem (13.8.11). Fix ¢ and let yy = sign(Ws), O= 5 < ¢. We have that ||y|| = 4/f, implying by Exercise (13.8.6) that E(V?) — I WIS =f. By a similar calculation, E(V? | ¥;) = V2 -+2—s for0<s <1. That isto say, V — 1 defines a martingale, and the result follows by the Lévy characterization theorem of Example (12.7.10}. 22. The mean cost per unit time is 1 y l r u(t) = ae + cf0 P(W(t)| = a) ar} = 7{R+2C i#Q (1 — &a/Vn) ar}. Differentiate to obtain that p’(7) = Oif R=2C fa T taf /\dt —Tb(a/VT)> = ac f0 T to(a//N dt, 

where we huve integrated by parts. 

23. Consider the portfolio with &(z, S;} units of stock and v(t, §) units of bond, having total value ut, Sp) = xEC, 0) + eT kt, S;). By assumption, 

(*) (1 — y)xE(t, x) = ye” We, x). Differentiate this equation with respect to x and substitute from equation (13.10.16) to obtain the differential equation (1 — y)& + xy = 0, with solution &£(¢, x) = A(t)x’—!, for some function A(t). We substitute this, together with (+), into equation (13.10.17) to obtain that 

A’ kh —y) yo? +r) =0. It follows that A(t) = Aexp{(] — WG yo" + yr)t}, where A is an absolute constunt to be determined according to the size of the initial investment. Finally, w(t, x) = yl xee, y= y! Aftyx’. 24. Using Ité’s formula (13.9.4), the drift term in the SDE for €/; is (—w\(T —t, W) + guan(T — 2, W)) ds, where it; and #29 denote partial derivatives of #. The drift function is identically zero if and only if HY = 729. 

428 

## Bibliographyi i 

A man will turn over half a library to make one book, 

## Samuel Johnson 

Abramowitz, M. and Stegun, I, A. (1965), Handbookof mathematical functions with formulas, graphs and mathematical tables, Dover, New York. Billingsley, P. (1995). Probability and measure (3rd edn). Wiley, New York. Breiman, L. (1968). Prabability. Addison-Wesley, Reading, MA, reprinted by SIAM, L992. Chung, K. L, (1974). A course in probability theory (2nd edn). Academic Press, New York, Cox, D, R. and Miller, H. D, (1965). The theary of stochastic processes, Chapman and Hall, London. 

Doob, J. L. (1953). Stochastic processes. Wiley, New York. Feller, W. (1968). An introduction to probability theory and its applications, Vol. 1 (3rd edn). Wiley, New York. 

- Feller, W. (1971). An introduction te probability theory and tts applications, Vol. 2 (2nd edn). Wiley, New York. 

Gnmmett, G. R. and Stirzaker, D. R. (2001). Probability and random processes, (Grd edn). Oxford University Press, Oxford. 

Grimmett, G. R. and Welsh, D. J. A. (1986). Probability, an introduction. Clarendon Press, Oxford. 

Hall, M. (1983). Combinatorial theory (2nd edn). Wilcy, New York. Harris, T. E. (1963), The theary af branching processes. Springer, Berlin. 

Karlin, §. and Taylor, 1, M. (1975), A first course in stochastic processes (2nd edn), Academic Press, New York. Karlin, 8. and Taylor, H. M. (1981). A second course in stochastic processes. Academic Press, New York. 

Laha, R. G. and Rohatgi, V. K. (1979). Probability theary, Wilcy, New York, Loéve, M. (1977). Probability theary, Vol. 1 (4th edn). Springer, Berlin. Loéve, M. (1978). Probability theory, Vol. 2 (4th edn). Springer, Berlin. 

Moran, P. A. P. (1968). An introduction to probability theory. Clarendon Press, Oxford. Stirzaker, D. R. (1994). Elementary probability.Cambridge University Press, Cambridge. Stirzaker, D. R. (1999). Probability and random variables. Cambridge University Press, 

## Cambridge. 

Williams, D. (1991). Probability with martingales. Cambridge University Press, Cambridge. 

429 

## Index 

Abbreviations used in this index: c.f. characteristic function, distn distribution; eqn equation; fn function; m.g.f.& moment FAgenerating & function; p-g.1.p.g.f. PprobabilityYsgenerating& function; P pr. process; r.v. random variable; r.w. random walk; s.r.w. simple random walk; thm theorem. A are sine laws for Wiener pr. Bemoulli: model 6.15.36; absolute valuea] of7 srw. 6.1.3 13.4.3,3.4.4, 13.12.10,13.12.10, 13.12.1913.12.15 rencwal1 &.7.3,8.7.3, shiftshift 9.17.19.17.14; absorbing bartiers: s..w. 1.7.3, Archimedes’s theorem 4.11.32 sum of rvs 3.11.14, 35 3.9.1, 5, 3.11.23, 25-26, arithmetic nv. 5.9.4 Bertrand’s paradox 4.14.8 12.5.4-5, 7; Wiener pr. attraction 1.8.29 Bessel: function 5.8.5, 11.8.4, 12.9.22-3, 13.12.8-9 . oe 11.8.16; B. pr. 12.9.23, . absorbing aulocorelation function 9.3.3, 13.3.5-6. 13.9.1 state. 6.2.1 9.7.5, 8 b ven _ : 791 ' 194 adaptedane FranstormarionProcess LE HBe)4.13.01; autocovariance9.5.2,“om 9.7.6, function19-20, 229.3.3, betaest05.fnpredictor1-2,4.4.2, 9.7.1,4.10.67.9.1; 3 linear 7.9.3, ae autoregressive sequence 8.7.2, beta distn: b.—binomial 4.6.5: age-dependent branching pr. 9.1.1, 9.2.1, 9.7.3 sample from 4.11.4-5 , §.5.1--2; conditional 4.1.2: average, see moving average hettine scheme 6.6.3 honest martingale 12.9.2; mean : Bs es ; 10.6.13 binary: expansion 9.].2; fission age, sce current life B cae airlines 1.8.39, 2.7.7 babies 5.10.2 binary tree 5.12.38; rw. on 6.4.7 alarm clock 6.15.21 backward martingale 12.7.3 pinomnial ny. 2.1.3, sum of 3.11.8, algorithm 3.11.33, 4.14.63, 6.14.2 bagged balls Tee 129.13-14 yin process 6.8.6; dishonest aliasing method 4.11.6 balance equations 11.7.13 6.8.7; forward eqns alternating renewal pr. 10.5.2, Bandrika 1.8.35-36, 4.2.3 6.8.4; divergent 6.8.7; 10.6.14 bankruptcy, see gambler's ruin with immigration 6.8.5; American. call option 13.10.4 Barket’s. algorithm: 6.14.2a ee ee analytic Ht 13.12.14 barriers: absorbing/retaining in birth-deathsee also simpleprocess: bi coupled ancestors in common 5.4.2 rw. 1.7.3, 3.9.1-2, 3.11.23, 6.15.46 inction 6.11.3 z alone ; 25-26; hitting by Wicner pr. ee ee anomalous numbers 3.6.7 eyey 5, 6.15.25, 12.9.10; honest Anscombe’santithetic variabletheorem4.11.117.11.28 Bartlett:™ equation; 13.3.2-4; 6.15.26;6.11.3, 6.13.18,immigrationdeath28; jump chain ants 6.15.41 theorem 8.7.6, 11.7.1 6.11.1; martingale 12.9.10; arbitra, 3 47, 663 batch service | 1.8.4 queue 8.7.4; reversible 6.5.1, to i ; y ; i, baulking 8.4.4, 11.8.2, 19 6.15.16; symmetric 6.15.27; peeing Sales Bayes’s formula 1.8.14, 1.8.36 see also simple birth-death arc sinc distn 4.11.13; sample , —e birthdays 1.8.30 from 4.11.13 bearsoe!6.13.1, 10.6.19 bivariate:_ Markov. chain. 6.15.4, arc sine law density 4.1.1 Bentford’s distn 3.6.7 negalive binomial distn arc sine laws for .w.: maxima Berkson’s fallacy 3.11.37 5.12.16; p.g-f. 5.1.3 3.11.28; sojourns 5.3.5; visits Bernoulli: Daniel 3.3.4, 3.4.3-4; — bivariate normal distn 4.7.54, 3.10.3 Nicholas 3.3.4 12, 4.9.4-5, 4.14.13, 16, 7.9.2, 

430 

index 

7.11.19; of 5.8.11; positive sample from 4.11.9; sum 4.8.2, continuous r¥.: independence part 4.7.5, 4.8.8, 5.9.8 5.11.4, 3.12.2425 4.5.5, 4.14.6; limits of discrete 

value 13.10.35 4.14.27 convergence: bounded 12.1.5; Bonferroni's inequality 1.8.37 central limit theorem 5.10.1, 3,9, Cauchy 7.3.1, 7.11.11; books 2.7.15 5.12.33, 40, 7.11.26, 10.6.3 complete 7.3.7; conditional Boole’s inequalitics 1.8.11 characteristic function 13.8.3, in distn 124, 7118, ; nee 16, 24; dominated 5.6.3, 7.2.2; Borel: normal number theorem 5.12.26--31; bivariate normal ; a : nae event of 7.2.6, martingale 9.7.14; paradox 4.6.1 5.8.11; continuity theorem 783 12.15. 1296: Poisson Borel-Cantelli lemmas 7.6.1, §.12.39; exponential distin pr 7 1 in probability 728 13.12.11 5.8.8; extreme-value distn 7.11.15; subsequence 7.11.25; bounded convergence 2.1.5 5.12.27; first passage distn in total variation 7.2.9 bow tic 6.4.11 ee _ 2 ew convex: fn 5.6.1, 12.1.6-7; rock Box-Muller normals 4.11.7 oF farge Mums 4.14.47; shape 4.13.2-3 . multinormal distn 5.8.6; tails Y : branching process: age-dependent : 4.14.61 5.5.12, . 5.7.6; weak law 7.11.15 §.4.2; 106.13; ancestors eyianae i ded corkscrew 8.4.5 conditioned 5.12.21, 5 fi . 8 Inequality: ONE-SIGLA Corn Flakes 1.3.4, 1.8.13 cial5 Sue rley ee i countable additivity 1.8.18 corclation 4.4.1; critical chemies 1.8.22 1066-8. 15 7.10.1; extinction 5.4.3; chess 6.6.6.7 counters ied geometricimbedded in5.4.3,queue5.4.6;11.3.2, GoTse; . 3ables)3 coupling:maximalbirth-death4.12.4-6, 7.11.16pr. 6.15.46; 11.7.5, 11; with immigration chi-squared distn: non-central coupons 3.3.2, 5.2.9, §.12.34 5.4.5, 7.7.2; inequality $.12.12; 9 5.7.7; sum 4.10.1, 4.14.12 covariance: matrix 3.11.15, 7.9.3; martingale 12.1.3, 9, 12.9.1-2, Cholesky decomposition 4.14.62 of Poisson pr. 7.11.5 8, maximum of 12.9.20; chromatic number 12.3.2 Cox process 6.15.22 aemoments S41Bet S44 coins: double 1.4.3; fair 1.3.2; Cp inequality oe ame ‘ete iG uevariance firspat **t** headerns 1.31 **.** 3.2,2, 5.21 **.** 8.2,6, 5.12.2,2.7.1; Cramér--Wold5.8.11 device 7.11.19, b ‘ap 1332 ween 10.6.17, 129.16; transitive criterion: irreducibility 6.15.15; mage 16.94 2.7.16; see Poisson flips Kolmogorov’s 6.4.2; for Brownian bridge "33 ee colouring: graph 12.2.2, sphere persistence 6.4.10 zerosNTO CONANof 13.6.5TICE Eee Ones 1.8.28; theorem 6.15.39 Crofton's method 4.13.9 Brownian motion; geometric competitioniti lemma 6.13.8 crudely¥ stationarySlabonary 8.2.36. - 13.3.9; tied-down, see complete convergence 7.3.7 cube fem in 7.11.22; nw. on Brownian bridge complex-valued process 9.7.8 > , 8744 Bufton: cross 4.5.3; needle 4.5.2, compound: Poisson pr. 6.15.21; ee 7 33 4.14.31-32; noodle 4.14.31 Poisson distn 3.8.6, 5.12.13 ups it 10S heond busyEGETperiod 6.12.1; inWuIGERiNGAGSI | Compas. ; eee GUTTER10.6.9;WelimitVo.)10.6.4;and Markovcxcess M/M/1 11.3.2, 11.8.5; in len STS ETE (Shea 10.3.2; Poisson 10.5.4 M/M/oe 11.8.9 concave fn 6.15.37 conditional: birth-death pr. D Cc 6.11.45; branching pr. dam 6.4.3 cake, hot 3.11.32 5.12.21, 6.7.14; convergence dead period 10.6.6-7 call option: American 13.10.4; 13.8.3; correlation 9.7.21; death-immigration pr. 6.11.3 - emtropy 6.15.45, expectation European 13.10.4—-5 372-4 462. 414.13, 794: decay 5.12.48, 6.4.8 Campbell-Hardy theorem 6.13.2 independence 1.5.5: probability decimal expansion 3.1.4, 7.11.4 capture-recapture 3.5.4 1.8.9; sw. 3.9.2--4; variance decomposition: Cholesky 4.14.62; car, parking 4.14.30 3.7.4, 4.6.7; Wiener pr. Krickeberg 12.9.11 cards 1.7.2, 5, 1.8.33 8.5.2, 9.7.21, 13.6.1; see also degrees of freedom 5.7.78 Carroll, Lewis 1.4.4 regression delayed renewal pr. 10.6.12 casino 3.9.6, 7.7.4, 12.9.16 continuily of: distn [ns 2.7.10; de Moivre: martingale 12.1.4, Cauchy convergence 7.3.1; in marginals 4.5.1; probability 12.4.6; trial 3.5.1 ms. FLL measures 1.8.16, 1.8.18: De Morgan laws 1.2.1 Cauchy distin 4.4.4; maximum transition probabilities 6.15.14 — gensity: are sine 4.11.13; arc 7.11.14; moments 4.4.4; continuity theorem 5.12.35, 39 sine law 4.).1: betsa 4.11.4, 

431 

index 

4.14.1], 19, 5.8.3; bivariate distribution: sec also density; doubly stochastic: matrix 6.1.12, normal 4.7.5-6, 12, 4.9.45, are sine 4.11.13; arithmetic 6.15.2; Poisson pr. 6.15.22-23 4.14.13, 16, 7.9.2, 7.11.19; 5.9.4; Benford 3.6.7; Bernoulli downcrossings inequality 12.3.1 Cauchy 4.4.4, 4.8.2, 4.10.3, 3.11.14, 35; beta 4.11.4; drift 13.3.3, 13.5.1, 13.8.9, 4.14.4, 16, 5.7.1, 5.11.4, beta—-binomial 4.6.5; binomial 13.12.9 5.12.19, 24-25, 7.11.14; 2.1.3, 3.11.8, 11, 5.12.39, chi-squared 4.10.1, 4.14.12, bivariate normal 4.7.5-6, 12; Meu ar 14 5.7.7; Dirichlet 4.14.58; Cauchy 4.4.4; chi-squared play be’ exponential 4.4.3, 4.5.5, 4.7.2, 4.10.1; compound 4.2.3; , 4.8.1, 4.10.4, 4.14.4-5, 17-19, compound Poisson 5.12.13; E 24, 33, 5.12.32, 39, 6.7.1; convergence 7.2.4; Dirichlet Eddington’s controversy 1.8.27 extreme-value 4.1.1, 4.14.46, 3.11.31, 4.14.58, empirical editors 6.4.1 7.11.13; Frys) 4.10.2, 4, 9.7.22; exponential 4.4.3, eges 5.12.13 5.7.8; first passage 5.10.7-8, 5.12.39; F(r, 5) 4.10.2-4; Ehrenfest model 6.5.5, 6.15.36 5.12.18-19; Fisher’s spherical extreme-valuc 4.1.1, 4.14.46, eigenvector 6.6.1-2, 6.15.7 4.14.36; gamma 4.14.10-12, 7.11.13; first passage . 5.8.3, 5.9.3, 5.10.3, 5.12.14, §.10.7-8. 5.12.18-19; gamma cmbirassmen val 33; hypoexponential 4.8.4, 4,14,10-]2; Gaussian, see PUES ©. __ log-nomnal 4.4.5, 5.12.43; normal; geometric 3.1.1, empirical distn 9.7.22 multinormal 4.9.2, 5.8.6; 3.2.2, 3.7.5, 3.11.7, 5.12.34, entrance fee 3.3.4 normal 4.9.3, 5, 4.14.1, 39, 6.11.4; hypergcometric entropy 7.5.1; conditional §.8.4-6, 5.12.23, 42, 795 3.11.10-11; hypoexponential 6.15.45; mutual 3.6.5 spectral 9.3.3; standard normal 4.8.4; infinitely divisible epidemic 6.15.32 4.7.5; Student’s ¢ 4.10.2--3, §.12.13--14; inverse square equilibrium, sce stationary 5.7.8; uniform 4.4.3, 4.5.4, 3.1.1; joint 2.5.4; lattice 5.7.5; equivalence class 7.1.1 4.6.6, 4.7.1, 3, 4, 4.8.5, 4.11.1, logarithmic 3.1.1, 5.2.3; ergodic: coefficient 6.14.4; 8, 4.14.4, 15, 19, 20, 23-26, fog-normal 4.4.5, 5.12.43; measure 9.7.11; stationary 5.12.32, 7.11.4, 9.1.2, 9.7.5: maximum 4.2.2, 4.14.17: measure 9.7.11 Weibull 4.4.7, 7.11.13 median 2.7.11, 4.3.4, 7.3.11; ergodic theorem: Markov chain departure pe. 11.2.7, 11.7.2-4, rae Ca tte 6.15.44, 7.11.32; Markov pr. 11.8.12 modified Poisson 3.1.1; 7.11.33, 10.5.1; stationary pr. derangement 3.4.9 moments 5.11.3; multinomial 9.7.10-11, 13 : tg 3.5.1, 3.6.2; multinormal : ; ; diagonal: selection 6.4.5 4.9.2:.9.2; nesativenegative binomialbi . Erlang’s loss. formulaae ]1.8.19 dice 1.5.2, 3.2.4, 3.3.3, 6.1.2; 3.8.4, 5.2.3, 5.124, 16; error 3.7.9; of prediction 9.2.2 weighted/loaded 2.7.12, negative hypergeometric 3.5.4; estimation 2.2.3, 4.5.3, 4.14.9, 5.12.36 non-central 5,7.7-8; normal 7AIBI difference eqns 1.8.20, 3.4.9, 4.4.6, 8, 4.9,3-5; Poisson Euler: constant 5.12.27, 6.15.32; 5.2.5 3.1.1, 3.5.2-3, 3.11.6, 4.14.11, product 5.12.34 difficult customers 11.7.4 5.2.3, 5.10.3, 5.12.8, 14,17, European call option 13.10.4-5 diffusion: absorbing barrier 33, 37, 39, 7.11.18: spectral event: of convergence 7.2.6; ; 13.12.8-9; Bessel pr. 12.9.23, 9.3.2, 4; standard normal 4.7.5; exchangeable 73.45, invariant 13.3.5-6, 13.9.1; Ehrenfest stationary 6.9.11; Student's 9.5.1; sequence 1.8.16; tail model 6.5.5, 36: first passage t 4.10.2-3, 5.7.8; symmetric 7.3.3 13.4.2; It6 pr. 13.9.3; models 3.2.5; tails 5.1.2, 5.6.4, 5.11.3; excess life 10.5.4; conditional 3.4.4, 6.5.5, 6.15.12, 36; tilted 5.7.11; trapezoidal 3.8.1; 10.3.4; and current 10.6.9; Omstein-Uhlenbeck pr. trinormal 4.9.8-9; uniform limit 10.3.3; Markov 8.3.2, 13.3.4, 13.7.4-5, 13.12.3-4, 2.7.20, 3.7.5, 3.8.1, 5.1.6, 10.3.2; moments 10.3.3; barrier 13.5.1, 13.12.6; Wiener = 2e or Zipf 3.11.5 reversed 8.3.2; stationary pr. 12.7.22-23; zeros 13.4.1, divergent birth pr. 6.8.7 10.3.3 13.12.10; Chapter 13 passim divine providence 3.11.22 exchangeability 7.3.4—5 diffusion approximation to Dobrushin’s bound and ergodic expectation: conditional birth-death pr. 13.3.1 coefficient 6.14.4 3.7.2-3, 4.6.2, 4.14.12, dimer problem 3.11.34 dog-fiea model 6.5.5, 6.15.36 7.9.4; independent ¢v.s 7.2.3; Dirichlet: density 4.14.58; di linearity 5.6.2; tail integral : ¥ 4.14.58; dist dominated convergence 5.6.3, 4.3.3, 5; tail sum 3.11.13, 3.11.31 722 4143 disasters 6.12.2-3, 6.15.28 Dooh’s £2 inequality 13.7.1 exponential distn: c.f. 5.8.8; discontinuous marginal 4.5.1 Doob-Kolmogorov inequality holding time 11.2.2; in Poisson dishonest birth pr. 6.8.7 7.8.12 pr. 6.8.3; lack-of-memory 

432 

index 

property 4.14.5; linut in gambling: advice 3.9.4; systems 11.4.1, 3; MAGI 11.3.1, branching pr. 5.6.2, §,12.21, Rta 11.7.4; unsuccessful 6.15.17 6.7.1; limit of geometric distn parma distn 4.14.10-12, 5.8.3, immigration: birth-i. 6.8.5; 5.12.39; heavy traffic limit 5.9,3, 5.10.3, 5.12.14, 33; g. branching 5.4.5, 7.7.2; i-death 11.6.1: distn of maximum and Poisson 4.14.11; sample 6.11.2, 6.15.18, with disasters 4.14.18; in Markov pr. 6.8.3, from 4.11.3; sum 4.14.11 6.12.23, 6.15.28 6.9.9; order statistics 4.14.33; gamma fn 4.4.1, 5.12.34 immoral stimulus 1.2.1 sample from 4.14.48; sum gaps: Poisson 8.4.3, 10.1.2; importance sampling 4.11.12 48.1, 4, 4.14.10, 5.12.50, recurrent events 5.12.45; inclusion-exclusion principle 6.15.42 renewal 10.1.2 1.34, 1.8.12 exponential martingale ed Gaussian distn, see normal distin increasing sequence: of events exponential smoothing 9.7.2 Gaussian pr. 9.6.2-4, 13.12.2; 1.8.16: of nv.s 2.7.2 extinetion: of birth--death pr. Markov 9.6.2; stationary 9.4.3; increments: independent 9.7.6, 6.11.3, 6.15.25, 27, 12.9.10; white noise 13.8.5 16-17; orthogonal 7.7.1; of branching pr. 6.7.2—3 generator 6.9.1 spectral 9.4.1, 3, stationary extreme-yaluc distn 4.1.1, geometric Brownian motion, 9.7.17, of Wicner pr. 9.7.6 4.14.46, 5.12.34, 711.13; cf Wiener pr. 13.3.9 independence and symmetry 1.5.3 and mean 5.12.27 geometric distn 3.1.1, 3.2.2, independent: conditionally 1.5.5: 374, 3.11.7, 5.12.34, 39; conlinuous ny.s 4.5.5, 4.14.6; F lack-of-memory property current and excess life 10.6.9; Fr, s) distin 4.10.2, 4; 3.11.7; as limit 6.11.4; sample customers 11.7.1; discrete non-central 5.7.8 from 4.11.8; sum 3.8.3-4 rvs 3.00.1, 3; events 1.5.1; fair fee 3.3.4 goat 1.4.5 increments 9.7.17, mean, families 1.5.7, 3.7.8 raph: colouring 12.2.2; rw. variance of normal sample . F 46, 9, 32-3 4.10.5, 3.12.42; normal distn family, planning 3.11.30 ‘ wee 4.7.5; pairwise 1.5.2, 3.2.1, - Farkas’s theorem 6.6.2 filter 9.7.2 7 . u . . 5.1.7;5.17 set 3.11.40; triplewise fingerprintingfiliration 12.4.1-2, 7 ay>Set Chow inequality indicators and matching 3.11.17 finite: Markov3.11.21chain 6.5.8, 6.6.5, Hall.81 Monty“OY 14.56" inequality:4.7.12; Bonferronibivariate normal1.8.37; 6.15.43-44; stopping time Hastings algorithm 6.14.2 Boole 1.8.11, Cauchy—Schwarz 12.4.5; waiting room 11.8.1 Hawaii 2.7.17 4.14.27; Chebyshov first passage: c.f. 5.10.7-8; hazard rate 4.1.4, 4.4.7; technique 7.11.9; Dobrushin 6.14.4; diffusion pr. 13.4.2; distn 4.11.10 Doob-Kolmogorov 5,10.7-8, 5.12.18-19; Markov — heat eqn 13.12.24 7.8.1; Doob £2 13.7.1; chain 6.2.1, 6.3.6, Markov pr. = Heathrow 10.2.1 downcrossings 12.3.1, FRG 6.9.5-6; mean 6.3.7; mug.f heavy traffic 11.6.1, 117.16 3.11.18; Hajcek-Rényi-Chow §.12.18; s.cw. 5.3.8; Wiener hen, see eggs 12.9.4--5; Hoeffding 12.2.1-2; pe. 13.42 Hewitt-Savage zero-one law Holder 4.14.27; Jensen 5.6.1, first visit by srw. 3.10.1, 3 734-5 7.9.4, Kolmogorov 7.8.1--2, Fisher: spherical distn 4.14.36; hiltine time 6.9.5-6: th ee ee F-Tippett-Gumbel distn ; 3.10.1,# time5.3.86.9.5-6; theorem Lyapunov 4.14.28;: maximal: FKG4.14.46inequality 3.11.18, 4.11.11 Hoelfdine’svelfding’sslder’s | jinequality; lity 12.2.|-212.2. 5.8.2,12.4.3-4,12.9.7,12.9.3,. Minkowski4,9;1mgt, ’ flip-flop ATG, all. Halder’s inequality 4.14.27 4.14.27; triangle 7.1.1, 3; forest 8.2.1 holding time 11.2.2 upcrossings 12.3.2 6.15.30 homogeneous Markov chain 6.1.1 infinite divisibility 5.12.13-14 Fourier: inversion thn 5.9.5; honest birth—death pr. 6.15.26 inner product 6.14.1, 7.1.2 series 9.7.15, 13.12.7 Hotelling’s theorem 4.14.59 inspection paradox 10.6.5 fourth moment strong law 7.11.6 house 4.2.1, 6.15.20, 51 insurance 11.8.18, 12.9.12 fractional moments 3.3.5, 4.3.] hypergeometnc distn 3.11.10-11 integral: Monte Carlo 4.14.9; function, upper-class 7.6.1 hypoexponential distn 4.8.4 normal 4.14.1, stochastic functional eqn 4.14.5, 19 9.7.19, 13.8.1-2 J invariant event 9.5.1 G idle period 11.5.2, 11.8.9 inverse square distn 3.1.1 Galton’s paradox 1.5.8 imbedding: jump chain 6.9.11, inverse transform technique 2.3.3 gambler’s ruin 3.11.25-26, 12.1.4, Markov chain 6.9.12, 6.15.17; inversion theorem 5.9.5; ef, 12.5.8 queues: DYM/1 11.7.16, G/M/1 §,12.20 

433 

fndex 

irreducible Markoy pr. 6.15.15 §.12.33, 40, 7.11.26, 10.6.3; Markov process: Gaussian 9.6.2; iterated logarithm 7.6.1 diffusion 13.3.1; distns 2.3.1; reversible 6.15.16 Ita: formula 13.9.2, process events 1.8.16, gamma 5.9.3; Markov property 6.1.5, 10; strong 398 geometnic—exponential 5.12.39, 6.1.6 l **i** m m **inf** 1.8.16;1.8.16; flimsup 1.8.11.8.1 **6** , Markov renewal.see Poisson pr. J 5.6.3, 7.3.2, 9-10, 12; local M “how ; news - se a ; ; Jaguar 3.11.25 7.8.3;3.9.2, 5.10.5-6;normal 5.12.41,martingale7.11.19 Markovianar ov ime,queue,see uasee M/M/1ime Jensen’s inequality 5.6.1, 7.9.4 Poisson 3.11.17; probability inarriage problem 3.4.3, 4.14.35 joint: c.f. 5.12.30, density 2.7.20; 1.8.16-18; ev. 2.7.2; uniform martingale: backward 12.7.3, disin 2.5.4; mass fn 2.5.5; 5.9.1 birth-death 12.9.10; moments 5.12.30; p.gf. 5.1.3-5 |inear dependence 3.11.15 branching pr. 12.1.3, 9, jump chain: of M/M/1 11.2.6 linear fn of normal cv. 4.9.3-4 12.9,1--2, 8, 20; casine K linearsae; predictionhtt9.7.1,3 7.74,12.7.1-2;’ continuousconvergenceparameter7.8.3, key renewal theorem 10.3.3, 5, local5.10.5-6central limit theorem 5.9.2, 12.1.5.vids 12.9.6:few, deOG MoiMONTE 10.6.11 | sthmic distn 3.1.1, 5.2.3 12.1.4, 12.4.6; exponential K€ynes, 1 M396 pes TATSTS TEL GTS Bet bes 13.3.9; finite stopping time knapsack I. Ne 97 log-convex 3.1.5 12.4.5; gambling 12.1.4, problem 12.2.1 log-likelihood 7.11.31 12.5.8; Markov chain 12.1.8, Kolmogorov. criterion 6.5.2; log-normal rv. 4.4.5, 5.12.43 12.3.3, 12.7.4; optional inequality 7.8.1-2, 7,11.29-30 lottery 1.8.31 stopping 12.5. 1-8; orthogonal Korolyuk—Khinchin theorem 8.2.3 Lyapunov’s inequality 4.14.28 increments 7.7.1; partial sum Kounias’s inequality 1.8.38 . 12.7.3; patterns 12.9.16; Krickcberg decomposition 12.9.1] M Poisson pr. 12.7.2; reversed Kronecker's lemma 7.8.2, hine 11.8.17 12.7.3, simple rw. 12.1.4, 7.11.30, 12.9.5 maemne 12.4.6, 12.5.4—7, stopping kurtosis 4.14.45 Tagnels 3.4.8 time 12.4.1, 3, 7; urn FAL, marginal: discontinuous 4.5.1; 12.9.13-14; Wiener pr. I mullinemial 3.6.2; order 12.9.22-23 boi i eG i statistics 4.14.22 mass function, joint 2.5.5 me mae ity 13.7. 5 Markov chain in continuous matching 3.4.9, 3.11.17, 5.2.7, abouc Se 12.9.15 lime: ergodic theorem 7.11.33, 12.921 lack of anticipation 6.9.4 10.5.1, first passage 6.9.5-6; — arrix: covariance 3.11.15: lack-of-memory property: irreducible 6.15.15; jump chain definite 4.9.1; doubly exponential distn 4.14.5; 6.9.11; martingale 12.7.]; stochastic 6.1.12. 6.18.2: geometric distn 3.11.7 mean first passage 6.9.6; multiplication 4.14.63; square ladders, see records mean recurrence time 6.9.11: root 4.9.1, stochastic 6.1.12 Lancaster's theorem 4.14.38 renewal pr. 8.3.5 : reversible 6.14.1; sub-stochastic 6.1.12; large deviations 5.11.1-3, 129.7 6)5.16. 38: stationary disin transition 7.] 1.31; tridiagonal last exits 6.2.1, 6.15.7 6.9.11; two-state 6.9. 1-2, 6.5.1, 6.15.16 ; : 6.15.17; visits 6.9.9 : : lattice distn 5.7.5 Markov chain in discrete time: maximal: coupling 4.12.4-6, law: anomalous numbers 3.6.7; Markow enain in tsereie ee 7.11.16; inequality 12.4.3-4, are . absorbing state 6.2.2; bivariate De sine 3.10.3, 3.11.28, 5.3.5; 6.15.4; convergence 6.15.43: 12.9.3, 5,9 Morgan 1.2.1; iterated dice 6.1.2: ergodic theorem maximum of: branching pr. 2.2.2, strong 7.4.1, 7.8.2, aon passages 6.2 1 6 4G ‘ iw. 3.10.2, 3.11.28, 5.3.1, 7.11.6, 9.7.10; unconscious homogeneous 6 1 1: imbedded 6.1.3, 12.4.6; uniforms statistician 3.11.3; weak 7.4.1, 65.11. 6.15 17 UW 4 1: last 5.12.32; Wiener pr. 13.12.8, Cele 2hPa ace alts exils 6.2.1, 6.15.7; martingale WA, 15, 17 734-5 12.1.8, 12.3.3; mean first Inaximum ov. 4.2.2, 4.5.4, l.cbesgue measure 6.15.29, passage 6.3.7; mean recurrence 4.14.17--18, 5.12.32, 7.11.14 13.12.16 time 6.9.11; persistent 6.4.10; mean: extreme-yalue 5.12.27; left-continuous rw. 5.3.7, 5.12.7 renewal 10.3.2; reversible first passage 6.3.7, 6.9.6; level sets of Wiener pr. 13.12.16 6.14.1; sampled 6.1.4, 6.3.8, negative binomial 3.12.4; Lévy metric 2.7.13, 7.1.4, 7.2.4 simulation of 6.14.3; stationary normal 4.4.6; recurrence time limit: binomial 3.11.10; distin 6.9.11; sum 6.1.8; 6.9.11; waiting time 11.4.2, binomial—Poisson 5.12.39; two-state 6.15.11, 17, 8.2.1; 11.8.6, 10 branching 12.9.8; central visils 6.2.3-5, 6.3.5, 6.15.5, 44 measure: ergodic 9.7.1 1-12; limit theorem 5.10.1, 3, 9, Markoy—Kakutani theorem 6.6.1 Lebesgue 6.15.29, 13.12.16; 

434 

index 

slalionary 9.7.11-12; strongly = norm 7.1.1, 7.9.6; equivalence parking 4.14.30 mixing 9.7.12 class 7.1.1; mean square 7.9.6; Parrando's paradox 6.15.48 median 2.7.11, 4.3.4, 7.3.11 rth mean 7.1.1 particle 6.15.33 ménages 1.8.23 nomial distn 4.4.6; bivariale partition of sample space 1.8.10 Mercator projection 6.13.5 4.7.5—6, 12; central limit Pasta property 6.9.4 mictcorites 9.7.4 Oe eke 5.12.23, patterns 1.3.2, 5.2.6, 5.12.2 nes ae 40; characterization of 5.12.23. 10.6 17 129-16 . metric 2.7.13, 7.14; Lévy 2.7.13, cumulants 5.7.4; limit 7.11.19; O17, 127, 7.1.4, 7.2.4; lotal variation linear transfomations 4.9.34; Pawns 2.7.18 2.7.13 Mills’s ratio 4.4.8, 4.14.1; Pepys’s problem 3.8.5 m.g.f. inequality 5.8.2, 12.9.7 moments 4.4.6, 4.14.1; periodic state 6.5.4, 6.15.3 migration pr, open 11.7.1, 5 multivariate 4.9.2, 5.8.6: persistent: chain 6.4.10, 6.15.6; millionaires 3.9.4 regression 4.8.7, 4.9.6, 4.14.13, ow. 5.12.56, 6.3.2, 6.9.8, Mills’s ratio 44.8, 414.1 7A: sample 4.10.5, 5.12.42: TG, 13.11.2; slate 6.2.3-4, _ . . simulation of 4.11.7, 4.14.49; 6.07 minimal, solution 6.3.6-7, 6.9.6 square 4.14.12; standard 4.7.5; Petersburg, see St Petersburg hea | s inequality 4.14.27 sum 4.9.3; sum of squares pig 1.8.22 misprints 6.4) Re CANTE points, problem of 3.9.4, 3.11.24 mixing, strong 9.7.12 TS aa 4.8.6 Poisson: approximation 3.11.35; mixture 2.1.4, 2.3.4, 4.1.4, 5.1.9 normal integral 4.14.1 coupling 4.12.2; flips 3.5.2, modified renewal 10.6.12 normal number theorem 9.7.14 5.12.37; sampling 6.9.4 moments: branching pr. 5.4.1: now 6.15.50 Poisson distn 3.5.3: fractional 3.3.5, 4.3.1; characterization of $.12.8, 15; generating$.11.3; joint nee5.12.30; problemety . Fare QO . compoundarama distn3.8.6,4.14.11;$.12.13;limitandof 5.12.43; renewal pr. 10.1.1; tail OFSEPARONtime for Wiener pe binomial 5.12.39: modified M integronte C **a** lrlo4.3.3,4.14.95.11.3 opencemigration 11.7.1, 5a Poisson3.1.1; pr.sum6.15.29;3.11.6,age7.2.1010.5.4; Monty Hall 1.4.5 optimal:12.9.14;packing 12.2.1; price| arrivals 8.7.4, 10.6.8; Moscow reset time 13.12.22; autocovariance 7.11.5 moving average11.8.3 8.7.1, 9.1.3 serving: 11.813F : auto6.1; characterizationTALS, 9 Fe a4 a O71 3 Tt: , optimal stopping: dice 3.3.8-9; 6.15.29, o.7.16; colouring ~“ — 7 Ce , marriage 4.14.35 theorem 6.15.39; compound Sage Ga ee **__** optional stopping 12.5.1-8, 6.15.21; conditional property LE) page See Poisson 12.7.2 7.11.5; covariance 7.11.5; multinormal distn 4.9.2; c.f. order statistics 4.14.21; differentiability 7.11.5; 5 8.6; conditioned 496-7; exponential 4.14.33; general doubly stochastic 6.15.22-23; covariance matnix 4.9.2; 4.14.21; marginals 4.14.22: excess life 6.8.3, 10.3.1; maximum 5.9.7; sampling uniform 4,14,.23-24, 39, forest 6.15.30; gaps 10.1.2; from 4.14.62, standard 4.9.2; 6.15.42, 12.7.3 Markoy renewal pr. 8.3.5, transformed 4.9.3, 4.14.62 Ornstcin—Ublenbeck pr. 9.7.19, 10.6.9, martingales 12.7.2; Murphy's law 1.3.2 13.3.4, 13.7.4-5, 13.12.34, 6; Non-homogeneous 6.13.7, mutual information 3.6.5 reflected 13.12.6 6.15.19-20; optional stopping orthogonal: increments 7.7.1; 12.7.2; perturbed 6.15.39-40; N polynomials 4.14.37 renewal 8.3.5, 10.6,9-10; needle, Buffon’s 4.5.2 osmosis 6.15.36 Rényi's theorem 6.15.39; 4 14 31-32 ; repairs rs sampling negative binomial distn 3.8.4; P oak a —- 1, bivariate 5.12.16, moments pairwise independent: events 9.7.6; sphere 6.13.3-4, 5.12.4; pf. SLL, 5.12.4 1.5.2; evs 3.2.1, 3.3.3, 5.1.7 stationary increments 9.7.6, negative hypergeometnc distn paradox: Bertrand 4.14.8; 16; superposed 6.8.1; thinned 3.5.4 Borel 4.6.1; Carroll 1.4.4; 6.8.2: total life 10.6.5; waffic Newton, |. 3.8.4 Galton 1.5.8; inspection 6.15.40, 49, 8.4.3 non-central distn 5.7.7-8 10.6.5; Parrando 6.15.48; St poker 1.8.33; dice 1.8.34 non-homogencous: birth pr. Petersburg 3.3.4, voler 3.6.6 Pélya’s urn 12.9.13-14 6.15.24; Poisson pr. 6.13.7, parallel lines 4.14.52 portfolio 13.12.23; self-financing 6.15.19-20 parallelogram 4.14.60; property 13.10.2-3 noodle, Buffon’s 4.14.31 TA: positive definite 9.6.1, 4.9.1 

435 

index 

positive state, sec non-null exchange 11.8.9, two servers orthogonal 7.7.1; p.g.f. 3.12.4, postage stamp lemma 6.3.9 8.4.1, 5, 11.7.3, 11.8.14; 13; Poisson 3.5.3; standard potential theory 13.11.1-3 virtual waiting 11.8.7; waiting normal 4.7.5; Student’s ¢ power series approximation time 11.2.3, 11.5.2-3, 11.8.6, 4.10,2-3, 5.7.8; symmetric WAL? 8, 10 3.2.5, 4.1.2, 5.12.22; tails Pratt’s lemma 7.10.5 quotient 3.3.1, 4.7.2, 10, 13-14, 3.11.13, 4.3.3,5,4.14.3, 5.1.2, predictabl fn 13.8.4 4.10.4, 4.11.10, 4.1411, 14, 5.6.4, 5.11.3; tilted 5.1.9, ictal € step in 1.5 16, 40. 5.2.4. 5.12.49. 6.15.42 5.7.11; trivial 3.11.2; truncated predictor: best 7.9.1: linear 7.9.3, , ' ' , 9.4.2: uncorrelated 3.11.12, 16, 9.2.1-2, 9.7.1, 3 4.5.7-8, 4.8.6; uniform 3.8.1, probabilistic method 1.8.28, 3.4.7 R 4.8.4, 4.11.1, 9.7.5; waiting probability: continuity 1.8.14, radioactivity 10.6.6-8 time, sec queue; Weibull 4.4.7; 1.8.18; pg. 3.12.4, 13; veetor yandom: bias 5.10.9; binomial zeta or Zipf 3.11.5 4.1.6 coefficient 5.2.1; chord random walk: absorbed 3.11.39, problem: matching 3.4.9, 3.11.17, 4.13.1; dead period 10.6.7; 12.5.4—4; arc sine laws 5.2.7, 12.9.21, ménages 1.8.23; harmonie series 7.11.37; 3.10.3, 3.11.28, 4.3.45; on Pepys 3.8.5, of points 3.9.4, integers 6.15.34; line 4.13.13, binary tree 6.4.7; conditional 3.11.24; Waldegrave 5.12.10 4.14.52: paper 4.14.56; 3.9.23; on cube 6.3.4; program, dual, lincar, and primal parameter 4.6.5, 5.1.6, first passage 5.3.8; first 6.63 5.2.3, 5.2.8; particles 6.4.8; visit 3.10.3; on graph 6.4.6, projected raw. 5.12.6 pebbles 4.14.51; permutation 9, 13.11.2-3; on hexagon projection theorem 9.2.10 4.11.2; perpendicular 4.14.50; 6.15.35; imbedded in queue proof-reading 6.4.1 polygons 4.13.10, 6.4.9; rock 11.2.2, 5; left-continuous 5.3.7, proportion, sce empirical ratio 4.14.57; rods 4.14.25-26, 5.12.7; maningale 12.1.4, te 5354; sample 4.14.21; 12.4.6, 12.5.4-5; maximum proportional investor 13.12.23 subsequence 7.11.25; sum 3.10.2, 3.11.28, 5.3.1; gee RELL Bess 3.7.6, 3.8.6, 5.2.3, 5.12.50, persistent 5.12.5-6, 6.3.2: protecal 1.4.5, 1.8.26 10.2.2; telegraph 8.2.2; triangle potentials 13.11.2-3; projected pull-through property 3.7.1 4.5.6, 4.13.6-8, 11, 13; 5.12.6; range of 3.11.27; velocity 6.15.33, 40 reflected 11.2.1-2; retaining Q random sample: normal 4.10.5; barrier | 1.2.4, returns to origin quadratic variation 8.4.4, 13.7.2 ordered 4,]2.21 3.10.1, 5.3.2: reversible 6.5.1; queue: batch 11.8.4; baulking random variable: sec also density simple 3.9.1-3, 5, 3.10.1—3; on 8.4.4, 11.8.2, 19; busy period and distribution; are sine square 5.3.3, symmetric 1.7.3, 6.12.1, 11.3.2-3, 11.5.1, 4.11.13; arithmetic 5.9.4, 3.11.23; three dimensional 11.8.5, 93 costs 11.8.13; Bernoulli 3.11.14, 35; beta 6.15.9-10; wansient 5.12.44, departure pr. 11.2.7, 11.7.2-4, 4.11.4; beta-binomial 4.6.5; 6.15.9, 7.5.3; truncated 6.5.7, 11.8.12; difficult customer binomial 2.1.3, 3.11.8, 11, two dimensional 5.3.4, 5.12.6, 11.7.4; D/M/T 11.4.3, 118.15; §.12.39: bivariate normal 12.9.17; visils 3.11.23, 6.9.8, dual 11.5.2; Hrlang’s loss fn 4.7.5-G, 12: Cauchy 4.4.4; 10; zero mean 7.5.3; zeros of 1.8.19: finite waiting room c.f, 5.12.26-31; chi-squared 3.10.1, 5.3.2, 5.12.5-6 11.8.1, GAGAT 11.5.1, 11.8.8; 4.10.1, compounding range of rw. 3.11.27 GML 11.4.1-2, 11.5.2-3; 5.2.3; continuous 2.3.1; rate of convergence 6.15.43 heavy traffic 11.6.1, 11.8.15; Dirichlet 3.11.31, 4.14.58; ratios 4.3.2; Mills’s 4.4.8, sex idle period 11.5.2, 11.8.9; expectation 3.6.2, 7.2.3; 3.11.22 imbedded branching 11.3.2, exponential 4.4.3, 5.12.39; record: times 4.2.1, 4, 4.6.6, 10; 11.8.5, 11; imbedded Markov extreme-value 4.1.1, 4.14.46; values 6.15.20, 7.11.36 pr. 11.2.6, 11.4.1, 3, 11.4.1; F(r, 8) 4.10.2, 4, 5.7.8; recurrence, sce difference imbedded4.1; imbedded renewal rw.nate11.2.2, ; gammageometnc4. renee3.1.1, 3.11.7;ad recurrencej time 6.9.11 5; Markov, see M/M/1; M/D/1 hypergeometric 3.11.10-11; een A soeone 73.2; 11.3.1, 11.8.10--11; MAG/1 independent 3.11.1, 3, 4.5.5, od a 12 ong 11.3.3, 11.8.6-7; MiGioo 7.2.3; indicator 3.11.17; dn 6.12.4, 11.8.9; migration infinitely divisible $.12.13-14; Teflecting bamer: srw. 11.2.1-2; system 11.7.1, 5; M/M/I 6.9.3, logarithmic 3.1.1, 5.2.3; drifting Wiener pr. 13.5.1; 6.12.1, 11.2.2-3, 5-6, 11.3.2, log-normal 4.4.5; median Ornstein—Uhlenbeek pr. 11.6.1, 11.8.5, 12; M/Mk 2.7.11, 4.3.4: mgt. 5.1.8, 13.12.6 11.7.2, 11.8.13; M/M/oo 8.7.4; 5.8.2, 5.11.3; multinontial regeneration 11.3.3 series ]|.8.3, 12; supermarket 3.5.1: multinormal 4.9.2; regression 4.8.7, 4.9.6, 4.14.13, 11.8.3; tandem 11.2.7, 11.8.3; negative binumial 3.8.4; 7.9.2 taxicabs 11.8.16; telephone nommal 4.4.6, 4.7.5-6, 12; rejection method 4.11.3-4, 13 

436 

. Index 

; 

reliability 3.4.5-6, 3.11.18-20, secretary problem 3.11.17, 5; queue length 8.4.4, 8.7.4, renewal: age, see current life; 4.14.35 11.2.1-2, 6, 11.4.1, 11.5.2, alternating 10.5.2, 10.6.14; self-financing portfolio 13.10.2-3 and Section 11.8 passim; rw. asymptotics 10.6.11; Bernoulli semi-invariant 5.7.3-4 11.2.1--2; waiting time 11.2.3, 8.7.3; central limit theorem sequence: of c.f.s 5.12.35; of 11,5.2-3, 11.8.8 10.6.3: counters 10.6.6-8, distns 2.3.1; of events 1.8.16; slationary excess life 10.3.3 15; current life 10.3.2, of heads and tails, see pattern; stationary increments 9.7.17 10.5.4, 10.6.4; delayed renewal 6.15.8, 8.3.1, 3; of stationary measure 9.7.11-12 10.6.12; excess life 8.3.2, Lvs 2.7.2 as ° : se foneh . " stationary renewal pr. 10.6.18, 10.3.1-4, 10.5.4; r. function series of queues 11.8.3, 12 ay theorem10.6.1; gaps10.3.3,10.1.2;5, 10.6.11;key 3. shift operator 9711-12ae marry9.6, * formula5.12.5, 6.15.9,oa7.11.3.11.22, Markov 8.3.5; m.g.f. 10.1.1; shocks 6.13.6 stochastic: integral 9.7.19, moments 10.1.1; Poisson shorting 13.11.2 13.8.1-2; matrix 6.1.12, 8.3.5, 10.6.9-10; r. process simple birth pr. 6.8.4-5, 6.15.23 6.14.1, 6.15.2; ordering 8.3.4; r—-reward 10.5.1-4; simple birth-death pr.: 4.12.1-2 r. sequence 6.15.8, 8.3.1, 3: conditioned 6.11.4-5; diffusion stopping time 6.].6, 10.2.2, stationary 10.6.18; stopping approximation 13.3.1; 12.4.1-2, 5, 7; for renewal pr. : time 12.4.2; sum/superposed extinction 6.1 1.3, 6.15.27; 12.4.2 10.6.10; thinning 10.6.16 Rényi’s theorem 6.15.39 simple; visitsimmigration-death6.11 4-7 pr. strategy6.15.50,3.3.8-9,12.9.19,3.11.25,13.12.224.14.35, repairman 11.7.18 . 6.11.2, 6.15.18 strong law of large numbers repulsion 1.8.29 simple: process 8.2.3; rw. 741, 7.5.1-3, 7.8.2. 7.11.6, . 3.9.1--3, 5, 3.10.1-3, 3.11.23, 9.7.10 reservoir 6.4.3 27-29, 11.2.1, 12.1.4, 12.4.6, "Mark 6.16 resources 6.15.47 1254-7 strong Markov property 6.1. retaining barrier 11.2.4 simplex 6.15.42; algorithm strong muxIng CH reversible: birth--death pr. 3.11.33 Student's ct Be: 6.15.16; chain 6.14.); Markov simulation, sec samplin non-central 3./. pr. 6.15.16, 38; queue sixes 3.2.4 Png subadditive In 6.15.14, 8.3.3 he 11.8.12, 14; nw. skewness 4.14.44 subgraph 13.113 aes sleuth 3.11.21 sum of independent CVS. Riemann-I .ebesgue lemma 5.7.6 Shutsky’s th 125 Bernoulli 3.11.14, 35; binomial robots 3.7.7 Sieh Saat 3.11.8, 11; Cauchy 4.8.2, rods 4.14.25-26 smoothing 9.7.2 5.11.4, 5.12.24-25; chi-squared ruin 11.8.18 129 12: sce also snow 1.7.1 4.10.1, 4.14.12; exponential gambler’s nin” space, vector 2.7.3, 3.6.1 4.8.1, 4, 4.14.10, 5.12.50, runs 1.8.21. 3.41, 3.7.10, 5.12.3, span of nv. 5.7.5, 5.9.4 6.15 2; gamma oa 11; nme Sparre Andersen theorem geometric 3.8.3-4; normal 3.1218 4.9.3, p.g.f. 5.12.1; Poisson s spectral: density 9.3.3; 3.11.6, 7.2.10; random 3.7.6, distribution 93.2, 4, 9.7,2-7: 3.8.6, 5.2.3, 5.12.50, 10,2.2; o-field 1.2.2, 4, 1.8.3, 9.5.1, increments 9.4.1, 3 renewals 10.6.10; uniform 9.7.13; increasing sequence spectrum 9.3.1 3.8.1, 4.8.5 . St of 12.4.7 sphere 1.8.28, 4.6.1, 6.13.34, sum of Markov chains 6.1.8 John’s College 4.14.51 12.9.23, 13.11.1; empty supercritical branching 6.7.2 St Petersburg paradox 3.3.4 6.15.31 supermartingale 12.1.8 sample: normal 4.10.5, 5.12.42; squeezing 4.14.47 superposed: Poisson pr. 6.8.1; ordered 4.12.21 standard: bivariate normal renewal pr. 10.6.10 sampling 3.11.36; Poisson 6.9.4; 4.7.5; multinormal 4.9.2; sure thing principle 1.7.4 with and without replacement normal 4.7.5; Wiener pr. 9.6.1, survival 3.4.3, 4.1.4 3.11.10 9.7.18-21, 13.12.1-3 Sylvester's problem 4.13.12, sampling from distn: arc sine state: absorbing 6.2.2; persistent 4.14.60 4.11.13; beta 4.11.4-5; Cauchy 6.2.3-4; symmetric 6.2.5; symmetric: rv. 3.2.5, 4.1.2, 4.11.9; exponential 4.14.48; transient 6.2.4 5.12.22; cw. 1.7.3; state 6.2.5 gamma 4.11.3; geometric stationary distn 6.9.1, 3-4, 11-12; | a ; . 4.11.8; Markov chain 6.14.3; 6.11.2; birth—death pr. 6.11.4; ¥™metry and independence 1.9.3 multinormal 4.14.62; normal current life 10.6.4; excess system 7.7.4, Labouchere 12.9.15 4.11.7, 4.14.49; s.nw, 4.11.6; life 10.3.3; Markov chain uniform 4,1].1 9.1.4, open migration 11.7.1, 

437 

Index 

T two-dimensional: rw. 5.3.4, 11.4.2; in M/D/I 11.8.10; t, Student's5.78 4.10.2-3; non-central >:13.12,12-1418 spel Wiener pr. in11.2.3: erstationary11.8.6; indistnwi| 1.2.3, tail: c.f. 5.7.6; equivalent 7.11.34; 'Wo server queuc 8.4.1, 5, 11.7.3, 11.5.2-3} virtual 11.8.7 eventintegral7.3.3,4.3.3,5; 5;functionsum 3.11.13,9.5.3; two-state11.8.14Markov chain; 6.15.11, Waldegrave’sWald’s eqn 10.2.2~3problem 5.12.10 4.14.3 17, 8.2.1; Markoy pr. 6.9.1-2, Warine’s th 18.13, 5.2.1 tail of distn: and moments 5.6.4, 6.15.16-17 aring’s& theorem 1.8.13, 5.2. §.11.3; pg. 5.1.2 Type: T. one counter 10.6.6-7; T. went OO are numbers 7.4.1, tandem queue 11.2.7, 11.8.3 two counter 10.6.15 ces . . Weibull distn 4.4.7, 7.11.13 taxis 11.8.16 telekinesis 2.7.8 U Mysika 87 a Weierstrass's theorem 7.3.6 telephone: exchange 11.8.9; sales yea a es white noise, Gaussian 13.8.5 3.11.38 unconscious statistician 3.11.3 Wiener process: absorbing testimony 1.8.27 uncorrelated rv. 3.11.12. 16, barricrs 13.13.8, 9; arc _ te P “C a uniform integrability: Section 13.12.19; area 12.9.22: three- Say he 2.1.10, FAO passim, 10.2.4, 12.5.1-2 Bartlett eqn 13.3.3; Bessel transienceof 6.15.9, uniform distn 3.8.1, 4.8.4, 4.11.1, pr. 13.3.5; on circle 13.9.4; three-dimensional Wiencr pr. 9.7.5; maximum 5.12.32; conditional 8.5.2, 9.7.21, 3.11.1 order statistics 4.14.23-24, 39, 13.6.1; constructed 13.12.7; three series theorem 7.11.35 6.15.42; sample from 4.11.1; d-dimensional 13.7.1; drift tied-down Wiener pr. 9.7.21-22, sum 3.8.1, 4.8.4 13.3.3, 13.5.1; on ellipse 13.6,.2-5 uniqueness of conditional 13.9.5; expansion 13.12.7; tilted distn 5.1.9. 5.7.11 expectation 3.7.2 first passage 13.4.2; geometric time-reversibility 6.5.1-3, 6.15.16 upcrossings inequality 12.3.2 3 rae ae us sphere totaltolal lifevariation. 10.6.5distance 4.12.3-4, upperurnsA 1.4.4,Reaclass 18.24.25.fn 7.6.1 ae3.42 13.4.2;12.9.22,“HLA,integrated13.3.8,miting 13.8.1-2;barrier9.7.20, level 7.2.9, 4, 6.3.10, 6.15.12; Pélya’s : : 7.11.16 12.9.13-14 sets 13.12.16; martingales lower property 3.7.1, 4.14.29 “ 12.9,22-23, 13.3.8-9; traffic: gaps 5.12.45, 8.4.3; Vv maximum 13.12.8, 11, 15, heavy 11.6.1, 11.8.15; Poisson - - 17; occupation ume 13.12.20; 6.15.40, 49. 8.4.3 value function 13.10.5 quadratic variation 8.5.4, for re 5 variance: branching pr. 5.12.9; 13.7.2; reflected 13.5.1; sign transform, inverse 2.3.3 conditional 3.7.4, 4.6.7; normal —-13.12.21; standard 9.7.18-21; transient: ow. 5.12.44, 7.5.3; 44.6 three-dimensional 13.1.1; Wiener pr. 13.1.1 vector space 2.7.3, 3.6.1 tied-down, see Brownian transition matrix 7.11.31 Vice-Chancellor 1.3.4, 1.8.13 ree: transformed 7718, transitive coins 2.7.16 virtual waiting 11.8.7 -12.1, 3; two-dimenstona trapezoidal distn 3.8.1 visits: birth-death pr. 6.11.6-7; Boe trial, de Moivre 3.5.1 Markov chain 6.2.3-5, 6.3.5, es triangle inequality FAA, 3 6.9.9, 6.15.5, 44; rw. 3.1 1.23, Noa ala eqn 11.3.3, 11.8.8 Trinity College 12.9.15 i aan - 66 inplewise independent 5.1.7 voter paradox 2.0. x trivariate normal distn 4.9.8-9 w X-ray 4.14.32 ee waiting room 11.8.1, 15 Sa £¥. 2.4.2; nw. 6.5.7 waiting time: dependent 11.2.7; Z Turan’s theorem 3.11.40 for a gap 10.).2: in G/G/I zero—one law, Hewitt-Savage turning time 4.6.10 11.5.2, 11.8.8; in G/M/1 7.3.4--5 

. 

438 

_ 

. 

This is a revised, updated and greatly expanded version of the authors’ Probability and Random Processes: Problems and Solutions, first published in 1992)The 1000+ exercisesillustrate containedthe concepts,withinilluminateare not merelythe subject drilland problemsboth inform but ravageane enter choseain theto student.probability A broadand random range ofvariables; subjectssampling;is covered,Markov including:chains; elementaryconvergence; aspects Station- of ary processes; renewals; queues; martingales; diffusion; mathematical finance and the Black- Scholes model, A bibliography and extensive index concludethe yolume. 

This text is intended to serve students as acompanionmpanion for elementary, intermermediforanyone needing a source for large numbers of problems in thes areas, In particularthis text acts as a companion to the authors’ Probability and Random Processes: 

FROM A REVIEW OF PROBABILITY AND RANDOM PROCESSES: PROBLEMS AND SOLUTIONS 

ALSO PUBLISHED BY OXFORD UNIVERSITY PRESS 

Probability: An Introduction Geoffrey Grimmett and Dominic Welsh Codes and Cryptography Dominic Welsh 

Introduction to Algebra Peter J, Cameron 

## OXFORD 

**==> picture [93 x 47] intentionally omitted <==**

**----- Start of picture text -----**<br>
ISBN 0-19-857221-2<br>9 °780198"572213<br>**----- End of picture text -----**<br>


**==> picture [72 x 9] intentionally omitted <==**

**----- Start of picture text -----**<br>
www.oup.com<br>**----- End of picture text -----**<br>


