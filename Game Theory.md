- GAME THEORY ~~a~~ An open access textbook with 165 solved exercises 

Giacomo Bonanno 

University of California, Davis http://www.econ.ucdavis.edu/faculty/bonanno/ 

## © 2015 Giacomo Bonanno 

This work is licensed under a Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License. To view a copy of this license, visit http://creativecommons.org/licenses/by-nc-nd/4.0/. Other than as provided by this license, no part of this book may be reproduced, transmitted, or displayed by any electronic or mechanical means without permission from the author. 

## CONTENTS 

Preface and acknowledgments .......................................................... vi 0. Introduction .................................................................................. 1 PART I: Games with ordinal payoffs ............................................... 5 1. Ordinal games in strategic form 

1.1 Game frames and games ..................................................................... 6 1.2 Strict and weak dominance .............................................................. 14 1.3 Second-price auction ........................................................................ 21 1.4 The pivotal mechanism ................................................................... 24 1.5 Iterated deletion procedures ............................................................ 28 1.6 Nash equilibrium ............................................................................. 32 1.7 Games with infinite strategy sets ..................................................... 37 Appendix 1.A: Proofs of theorems ........................................................ 40 Appendix 1.E: Exercises [23 exercises] .................................................. 43 Appendix 1.S: Solutions to exercises ..................................................... 51 2. Dynamic games with perfect information 2.1 Trees, frames and games .................................................................. 65 2.2 Backward induction ......................................................................... 69 2.3 Strategies in perfect-information games ........................................... 73 2.4 Relationship between backward induction and other solutions ................................................................................. 76 2.5 Perfect-information games with two players ................................... 81 Appendix 2.E: Exercises [13 exercises] .................................................. 84 Appendix 2.S: Solutions to exercises ..................................................... 92 

3. General dynamic games 

3.1 Imperfect information ................................................................... 107 3.2 Strategies ........................................................................................ 114 3.3 Subgames ....................................................................................... 116 3.4 Subgame-perfect equilibrium ......................................................... 119 3.5 Games with chance moves ............................................................. 127 Appendix 3.E: Exercises [14 exercises] ................................................ 132 Appendix 3.S: Solutions to exercises ................................................... 139 

i 

## PART II: Games with cardinal payoffs ......................................... 157 

## 4. Expected Utility 

4.1 Money lotteries and attitudes to risk ............................................. 158 4.2 Expected utility: theorems ............................................................. 160 4.3 Expected utility: the axioms .......................................................... 169 Appendix 4.E: Exercises [14 exercises] ................................................ 177 Appendix 4.S: Solutions to exercises ................................................... 181 

## 5. Mixed strategies in strategic-form games 

5.1 Strategic-form games with cardinal payoffs ................................... 186 5.2 Mixed strategies ............................................................................. 190 5.3 Computing the mixed-strategy Nash equilibria ............................. 195 5.4 Strict dominance and rationalizability ........................................... 201 Appendix 5.E: Exercises [15 exercises] ................................................ 205 Appendix 5.S: Solutions to exercises ................................................... 213 

## 6. Dynamic games with cardinal payoffs 

6.1 Behavioral strategies in dynamic games ......................................... 224 6.2 Subgame-perfect equilibrium revisited ........................................... 231 6.3 Problems with subgame-perfect equilibrium ................................. 235 Appendix 6.E: Exercises [9 exercises] .................................................. 237 Appendix 6.S: Solutions to exercises ................................................... 243 

ii 

PART III: Advanced Topics I: Knowledge, common knowledge, belief ....................................... 252 

## 7. Knowledge and common knowledge 

7.1 Individual knowledge .................................................................... 253 7.2 Interactive knowledge .................................................................... 257 7.3 Common Knowledge .................................................................... 265 Appendix 7.E: Exercises [14 exercises] ................................................ 272 Appendix 7.S: Solutions to exercises ................................................... 279 

## 8. Adding beliefs to knowledge 

8.1 Probabilistic beliefs ........................................................................ 289 8.2 Conditional probability, belief updating, Bayes’ rule .................... 292 8.3 Belief revision ................................................................................ 296 8.4 Harsanyi consistency of beliefs or like-mindedness ....................... 301 8.5 Agreeing to disagree ....................................................................... 306 Appendix 8.A: Proof of the Agreement Theorem .............................. 315 Appendix 8.E: Exercises [12 exercises] ................................................ 316 Appendix 8.S: Solutions to exercises ................................................... 323 

## 9. Common knowledge of rationality 

9.1 Models of strategic-form games ..................................................... 332 9.2 Common knowledge of rationality in strategic-form games ......... 336 9.3 Common knowledge of rationality in extensive-form games ........ 339 Appendix 9.A: Proofs .......................................................................... 342 Appendix 9.E: Exercises [7 exercises] .................................................. 344 Appendix 9.S: Solutions to exercises ................................................... 348 

iii 

PART IV: Advanced Topics II: Refinements of subgame-perfect equilibrium ................................ 353 

10. A First Attempt: Weak Sequential Equilibrium 10.1 Assessments and sequential rationality ........................................ 354 10.2 Bayesian updating at reached information sets ............................ 361 10.3 Weak sequential equilibrium ....................................................... 363 Appendix 10.E: Exercises [8 exercises] ................................................ 375 Appendix 10.S: Solutions to exercises ................................................. 380 

## 11. Sequential Equilibrium 

11.1 Consistent assessments ................................................................. 389 11.2 Sequential equilibrium ................................................................. 395 11.3 Is ‘consistency’ a good notion? .................................................... 397 Appendix 11.E: Exercises [6 exercises] ................................................ 400 Appendix 11.S: Solutions to exercises ................................................. 406 

12. Perfect Bayesian Equilibrium 12.1 Belief revision and AGM consistency .......................................... 418 12.2 Bayesian consistency .................................................................... 423 12.3 Perfect Bayesian equilibrium ....................................................... 426 12.4 Adding independence................................................................... 431 12.5 Filling the gap between Perfect Bayesian equilibrium and sequential equilibrium .......................................................... 434 Appendix 12.A: History-based definition of extensive-form game ..... 443 Appendix 12.B: Proof of Theorems 12.4 ............................................. 446 Appendix 12.E: Exercises [10  exercises] .............................................. 448 Appendix 12.S: Solutions to exercises ................................................. 456 

iv 

PART V: Advanced Topics III: Incomplete Information ................................................................ 470 

## 13. Incomplete Information: Static Games 

13.1 Interactive situations with incomplete information .................... 471 13.2 One-sided incomplete information .............................................. 473 13.3 Two-sided incomplete information ............................................. 482 13.4 Multi-sided incomplete information ............................................ 486 Appendix 13.E: Exercises [8 exercises] ................................................ 489 Appendix 13.S: Solutions to exercises ................................................. 497 

## 14. Incomplete Information: Dynamic  Games 

14.1 One-sided incomplete information .............................................. 510 14.2 Multi-sided incomplete information ............................................ 528 Appendix 14.E: Exercises [7 exercises] ................................................ 535 Appendix 14.S: Solutions to exercises ................................................. 541 

## 15. Incomplete Information: the type-space approach 

15.1 Types of players ........................................................................... 557 15.2 Types that know their own payoffs ............................................. 558 15.3 The general case ........................................................................... 563 Appendix 15.E: Exercises [4 exercises] ................................................ 566 Appendix 15.S: Solutions to exercises ................................................. 570 

References ...................................................................................... 576 

v 

## Preface and Acknowledgments 

After teaching game theory (at both the undergraduate and graduate level) at the University of California, Davis for 25 years, I decided to organize all my teaching material in a textbook. There are many excellent textbooks in game theory and there is hardly any need for a new one. However, there are two distinguishing features of this textbook: (1) it is open access and thus free,1 and (2) it contains an unusually large number of exercises (a total of 165) with complete and detailed answers. 

I tried to write the book in such a way that it would be accessible to anybody with minimum knowledge of mathematics (high-school level algebra and some elementary notions of probability) and no prior knowledge of game theory. However, the book is intended to be rigorous and it includes several proofs. I believe it is appropriate for an advanced undergraduate class in game theory and also for a first-year graduate-level class. 

I expect that there will be some typos and (hopefully minor) mistakes. If you come across any typos or mistakes, I would be grateful if you could inform me: I can be reached at gfbonanno@ucdavis.edu.  I will maintain an updated version of the book on my web page at 

http://www.econ.ucdavis.edu/faculty/bonanno/ 

I also intend to add, some time in the future, a further collection of exercises and exam questions with a solution manual to be given only to instructors. Details will appear on my web page. 

I am very grateful to Elise Tidrick for meticulously going through each chapter of the book and for suggesting numerous improvements. Her insightful and constructive comments have considerably enhanced this book. 

I would also like to thank Nicholas Bowden, Lester Lusher, Burkhard Schipper and Matthieu Stigler for pointing out typos. 

Davis, October 27, 2015 

> 1 There may be several other free textbooks on game theory available. The only one I am aware of is the excellent book by Ariel Rubinstein and Martin Osborne, MIT Press, 1994, which can be downloaded for free from Ariel Rubinstein’s web page: http://arielrubinstein.tau.ac.il. In my experience this book is too advanced for an undergraduate class in game theory. 

vi 

GAME THEORY – G. Bonanno 

Chapter 0 

## Introduction 

he discipline of game theory was pioneered in the early 20[th] century by mathematicians Ernst Zermelo (1913) and John von Neumann (1928). The breakthrough came with John von Neumann and Oscar T Morgenstern’s book, _Theory of games and economic behavior_ , published in 1944. This was followed by important work by John Nash (1950-51) and Lloyd Shapley (1953). Game theory had a major influence on the development of several branches of economics (industrial organization, international trade, labor economics, macroeconomics, etc.). Over time the impact of game theory extended to other branches of the social sciences (political science, international relations, philosophy,  sociology, anthropology, etc.) as well as to fields outside the social sciences, such as biology, computer science, logic, etc. In 1994 the Nobel prize in economics was given to three game theorists, John Nash, John Harsanyi and Reinhardt Selten, for their theoretical work in game theory which was very influential in economics. At the same time, the US Federal Communications Commission was using game theory to help it design a $7-billion auction of the radio spectrum for personal communication services (naturally, the bidders used game theory too!). The Nobel prize in economics was awarded to game theorists three more times: in 2006 to Robert Aumann and Thomas Schelling, in 2007 to Leonid Hurwicz, Eric Maskin and Roger Myerson and in 2010 to Lloyd Shapley and Alvin Roth. 

Game theory provides a formal language for the representation and analysis of _interactive situations_ , that is, situations where several “entities”,  called _players_ , take actions that affect each other. The nature of the players varies depending on the context in which the game theoretic language is invoked: in evolutionary biology (see, for example, John Maynard Smith, 1982) players are 

**1** 

GAME THEORY – G. Bonanno 

2 non-thinking living organisms; in computer science (see, for example, ShohamLeyton-Brown, 2008) players are artificial agents; in behavioral game theory (see, for example, Camerer, 2003) players are “ordinary” human beings, etc. Traditionally, however, game theory has focused on interaction among intelligent, sophisticated and rational individuals. For example, Aumann describes game theory as follows: 

“Briefly put, game and economic theory are concerned with the interactive behavior of _Homo rationalis_ - rational man. _Homo rationalis_ is the species that always acts both purposefully and logically, has well-defined goals, is motivated solely by the desire to approach these goals as closely as possible, and has the calculating ability required to do so.” (Aumann, 1985, p. 35.) 

This book is concerned with the traditional interpretation of game theory. 

Game theory is divided into two main branches. The first is _cooperative_ game theory, which assumes that the players can communicate, form coalitions and sign binding agreements. Cooperative game theory has been used, for example, to analyze voting behavior and other issues in political science and related fields. We will deal exclusively with the other main branch, namely _noncooperative_ game theory. Non-cooperative game theory models situations where the players are either unable to communicate or are able to communicate but cannot sign binding contracts. An example of the latter situation is the interaction among firms in an industry in an environment where antitrust laws make it illegal for firms to reach agreements concerning prices or production quotas or other forms of collusive behavior. 

The book is divided into three parts. 

**Part I** deals with games with _ordinal_ payoffs, that is, with games where the players’ preferences over the possible outcomes are only specified in terms of  an ordinal ranking (outcome _o_ is better than outcome _o_ or _o_ is just as good as  _o_ ). Chapter 1 covers strategic-form games, Chapter 2 deals with dynamic games with perfect information and Chapter 3 with dynamic games with (possibly) imperfect information. 

> 2 Evolutionary game theory has been applied not only to the analysis of animal and insect behavior but also to studying the “ most successful strategies”  for tumor and cancer cells (see, for example, Gerstung _et al._ , 2011). 

**2** 

GAME THEORY – G. Bonanno 

**Part II** is devoted to games with _cardinal_ payoffs, that is, with games where the players’ preferences extend to uncertain prospects or lotteries: players are assumed to have a consistent ranking of the set of lotteries over basic outcomes. Chapter 4 reviews the theory of expected utility, Chapter 5 discusses the notion of mixed strategy in strategic-form games and of mixed-strategy Nash equilibrium , while Chapter 6 deals with mixed strategies in dynamic games. 

Parts III, IV and V cover a number of advanced topics. 

**Part III** deals with the notions of knowledge, common knowledge and belief. Chapter 7 explains how to model what an individual knows and what she is uncertain about and how to extend the analysis to the interactive knowledge of several individuals (e.g. what Individual 1 knows about what Individual 2 knows about some facts or about the state of knowledge of Individual 1). The chapter ends with the notion of common knowledge. Chapter 8 adds probabilistic beliefs to the knowledge structures of the previous chapter and discusses the notions of Bayesian updating, belief revision, like-mindedness and the possibility of “agreeing to disagree”. Chapter 9 uses the interactive knowledge-belief structures of the previous two chapters to model the players’ state of mind in a possible play of a given game and studies the implications of common knowledge of rationality in strategic-form games. 

**Part IV** focuses on dynamic (or extensive-form) games and on the issue of how to refine the notion of subgame-perfect equilibrium (which was introduced in Chapters 3 and 6). Chapter 10 introduces a simple notion, called weak sequential equilibrium, which achieves some desirable goals (such as the elimination of strictly dominated choices) but fails to provide a refinement of subgame-perfect equilibrium. Chapter 11 explains the more complex notion of sequential equilibrium, which is extensively used in applications of game theory. That notion, however, leaves to be desired from a practical point of view (it is typically hard to show that an equilibrium is indeed a sequential equilibrium) and also from a conceptual point of view (it appeals to a topological condition, whose interpretation is not clear).  Chapter 12 introduces an intermediate notion, called perfect Bayesian equilibrium, whose conceptual justification is anchored in the so called AGM theory of belief revision, extensively studied in philosophy and computer science, which was pioneered by Carlos Alchourrón (a legal scholar),  Peter Gärdenfors (a philosopher) and David Makinson (a computer scientist) in 1985. In Chapter 12 we also provide an alternative characterization of sequential equilibrium based on the notion of  perfect Bayesian equilibrium, which is free of topological conditions. 

**3** 

GAME THEORY – G. Bonanno 

**Part V** deals with the so-called “theory of games of incomplete information”, which was pioneered by John Harsanyi (1967-68). This theory is usually explained using the so-called “type-space” approach suggested by Harsanyi. However, we follow a different approach: the so-called “state-space” approach, which makes use of the interactive knowledge-belief structures developed in Part III. We find this approach both simpler and more elegant. For completeness, in Chapter 15 we explain the commonly used type-based structures and show how to convert a state-space structure into a type-space structure and _vice versa_ (the two approaches are equivalent). Chapter 13 deals with situations of incomplete information that involve static (or strategic-form) games, while Chapter 14 deals with situations of incomplete information that involve dynamic (or strategic-form) games. 

Appendix E (‘E’ for ‘exercises’) at the end of each chapter contains several exercises, which are divided according the that chapter’s sections. Indeed, at the end of each chapter section the reader is invited to go to the appendix and try the exercises for that section. Complete and detailed answers for each exercise can be found in Appendix S (‘S’ for ‘solutions’) at the end of each chapter. For each chapter, the set of exercises culminates into a “challenging question”, which is more difficult and more time consuming than the other exercises. In game theory, as in mathematics in general, it is essential to test one’s understanding of the material by attempting to solve exercises and problems. The reader is encouraged to attempt solving exercises after the introduction of every new concept. 

**4** 

## PART I 

# Games with Ordinal Payoffs 

5 

GAME THEORY – Giacomo Bonanno 

**==> picture [106 x 119] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>1<br>**----- End of picture text -----**<br>


## Ordinal games in strategic form 

## **1.1. Game frames and games** 

game theory deals with interactive situations where two or more individuals, called _players_ , make decisions that jointly determine the final G outcome. To see an example point your browser to the following video 

## https://www.youtube.com/watch?v=tBtr8-VMj0E 

(if you search for ‘Split or Steal’ on youtube.com you will find several instances of this game). The video shows an excerpt from _Golden Balls_ , a British daytime TV game show. In it each of two players, Sarah and Steve, has to pick one of two balls: inside one ball appears the word ‘split’ and inside the other the word ‘steal’ (each player is first asked to secretly check which of the two balls in front of him/her is the split ball and which is the steal ball). They make their decisions simultaneously. The possible outcomes are shown in Table 1.1, where each row is labeled with a possible choice for Sarah and each column with a possible choice for Steven. Each cell in the table thus corresponds to a possible pair of choices and the resulting outcome is written inside the cell. 

**Steven** 

||**Steven**|**Steven**|
|---|---|---|
|**Split**<br>**Steal**<br>**Sarah**|**Split**<br>**Steal**||
||**Sarah gets**<br>**$50,000**<br>**Steven gets**<br>**$50,000**|**Sarah gets**<br>**nothing**<br>**Steven gets**<br>**$100,000**|
||**Sarah gets**<br>**$100,000**<br>**Steven gets**<br>**nothing**|**Sarah gets**<br>**nothing**<br>**Steven gets**<br>**nothing**|



**Table 1.1** 

**6** 

GAME THEORY – Giacomo Bonanno 

What should a rational player do in such a situation?  It is tempting to reason as follows. 

Let us focus on Sarah’s decision problem. She realizes that her decision alone is not sufficient to determine the outcome; she has no control over what Steven will choose to do. However, she can envision two scenarios: one where Steven chooses _Steal_ and the other where he chooses _Split_ . 

- If Steven decides to _Steal_ , then it does not matter what Sarah does, because she ends up with nothing, no matter what she chooses. 

- If Steven picks _Split,_ then Sarah will get either $50,000 (if she also picks _Split_ ) or $100,000 (if she picks _Steal_ ). 

Thus Sarah should choose _Steal._ 

The trouble with the above argument is that it is not a valid argument because it makes an implicit assumption about how Sarah ranks the outcomes, namely that she is _selfish and greedy_ , which may or may not be correct. Let us denote the outcomes as follows: 

**==> picture [243 x 67] intentionally omitted <==**

## **Table 1.2** 

− If, indeed, Sarah is _selfish and greedy_ in the sense that, in evaluating the outcomes, she focuses exclusively on what she herself gets and prefers more money to less − then her ranking of the outcomes is as follows: _o_ 3 ≻ _o_ 1 ≻ _o_ 2 ∼ _o_ 4 (which reads ‘ _[o]_ 3[ is better than ] _[o]_ 1[, ] _[o]_ 1[ is better than ] _[o]_ 2[ and ] _[o]_ 2[ is just as good as ] _[o]_ 4[’). But there ] are other possibilities. For example, Sarah might be _fair-minded_ and view the outcome where both get $50,000 as better than all the other outcomes. For instance, her ranking could be _o_ 1 ≻ _o_ 3 ≻ _o_ 2 ≻ _o_ 4 ; according to this ranking, besides valuing fairness, she also displays _benevolence_ towards Steven, in the sense that – when comparing the two outcomes where she gets nothing, namely _[o]_ 2[ and ] _[o]_ 4[−] she prefers the one where at least Steven goes home with some money. If, in fact, Sarah is fair-minded and benevolent, then the logic underlying the above argument would yield the opposite conclusion, namely that she should choose _Split_ . 

**7** 

GAME THEORY – Giacomo Bonanno 

Thus we cannot presume to know the answer to the question “What is the rational choice for Sarah?” if we don’t know what her preferences are. It is a common mistake (unfortunately one that even game theorists sometimes make) to reason under the assumption that players are selfish and greedy. This is, typically, an unwarranted assumption. Research in experimental psychology, philosophy and economics has amply demonstrated that many people are strongly motivated by considerations of fairness. Indeed, fairness seems to motivate not only humans but 1 also primates, as shown in the following video: 

## http://www.ted.com/talks/frans_de_waal_do_animals_have_morals 

The situation illustrated in Table 1.1 is not a game as we have no information about the preferences of the players; we use the expression _game-frame_ to refer to it.  In the case where there are only two players and each player has a small number of possible choices (also called strategies), a game-frame can be represented − as we did in Table 1.1 − by means of a table, with as many rows as the number of possible strategies of Player 1 and as many columns as the number of strategies of Player 2; each row is labeled with one strategy of Player 1 and each column with one strategy of Player 2; inside each cell of the table (which corresponds to a pair of strategies, one for Player 1 and one for Player 2) we write the corresponding outcome. 

Before presenting the definition of game-frame, we remind the reader of what the Cartesian product of two or more sets is.  Let _[S]_ 1[ and ] _S_ 2 be two sets. Then the Cartesian product of _[S]_ 1[ and ] _S_ 2 , denoted by _S_ 1 × _S_ 2 , is the set of _ordered pairs_ ( _x_ 1, _x_ 2 ) where _[x]_ 1[ is an element of ] _[S]_ 1[ (] _x_ 1 ∈ _S_ 1 ) and _[x]_ 2[ is an element of ] _S_ 2 ( _x_ 2 ∈ _S_ 2 ). For example, if _S_ 1 = { _a_ , _b_ , _c_ } and _S_ 2 = { _D_ , _E_ } then 

**==> picture [247 x 15] intentionally omitted <==**

The definition extends to the general case of _n_ sets ( _n_ ≥ 2): an element of _S_ 1 × _S_ 2 ×...× _Sn_ is an ordered _n_ -tuple ( _x_ 1, _x_ 2 ,..., _xn_ ) where, for each _i_ = 1,…, _n_ , _x_ ∈ _S_ . _i i_ 

The definition of game-frame is as follows. 

> 1 Also available at https://www.youtube.com/watch?v=GcJxRqTs5nk 

**8** 

GAME THEORY – Giacomo Bonanno 

**Definition 1.1.** A _game-frame in strategic form_ is a list of four items (a quadruple) _I_ ,( _S_ 1, _S_ 2 ,..., _S n_ ), _O_ , _f_ where: 

- _I_ = {1,2,…, _n_ } is a set of _players_ ( _n_ ≥ 2). 

- ( _S_ 1, _S_ 2 ,..., _Sn_ ) is a list of sets, one for each player. For every Player _i_ ∈ _I_ , _[S] i_[ is ] 

- the set of _strategies_ (or possible choices) of Player _i_ . We denote by _S_ the Cartesian product of these sets: _S_ = _S_ 1 × _S_ 2 ×...× _Sn_ ; thus an element of _S_ is a list _s_ = ( _s_ 1, _s_ 2,..., _sn_ ) consisting of one strategy for each player. We call _S_ the set of _strategy profiles_ . 

- _O_ is a set of _outcomes_ . 

- _f_ : _S_ → _O_ is a function that associates with every strategy profile _s_ an outcome _f_ ( _s_ ) ∈ _O_ . 

Using the notation of Definition 1.1, the situation illustrated in Table 1.1 is the following game-frame in strategic form: 

- _I_ = {1,2} (letting Sarah be Player 1 and Steven Player 2), 

- ( _S_ 1, _S_ 2 ) = ({ _Split, Steal_ }, { _Split, Steal_ }) ; thus _S_ 1 = _S_ 2 = { _Split, Steal_ }, so that the set of strategy profiles is _S_ = {( _Split,Split_ ) _,_ ( _Split,Steal_ ) _,_ ( _Steal,Split_ ) _,_ ( _Steal,Steal_ )} , 

- _O_ is the set of outcomes listed in Table 1.2, 

- _f_ is the following function: 

**==> picture [312 x 30] intentionally omitted <==**

**==> picture [291 x 16] intentionally omitted <==**

From a game-frame one obtains a game by adding, for each player, her preferences over (or ranking of) the possible outcomes. We use the following notation. 

Notation Meaning 

_o_ ≻ _o_ ′ Player _i_ considers outcome _o_ to be _better than_ outcome _o_ ′ _i_ 

- ′ 

- _o_ ∼ _o i_ 

′ Player _i_ considers _o_ to be _just as good as o_ ′ (that is, Player _i_ is indifferent between _o_ and _o_ ) 

**==> picture [49 x 18] intentionally omitted <==**

- ′ 

- Player _i_ considers _o_ to be _at least as good as o_ (that is, either better than or just as good as) 

## **Table 1.3** 

**9** 

GAME THEORY – Giacomo Bonanno 

For example, if _M_ denotes ‘Mexican food’ and _J_ ‘Japanese food’, _M_ ≻ _Alice J_ means that Alice prefers Mexican food to Japanese food and _M_ ∼ _Bob J_ means that Bob is indifferent between the two. 

**Remark 1.1.** The “at least as good” relation � is sufficient to capture also strict preference ≻ and indifference ∼ . In fact, starting from �, one can define strict preference as follows: _o_ ≻ _i o_ ′ if and only if _o_ � _i o_ ′ and _o_ ′ �/ _i o_ and one can define indifference as follows: _o_ ∼ _i o_ ′ if and only if _o_ � _i o_ ′ and _o_ ′ � _i o_ . 

We will assume throughout this book that the “at least as good” relation � _i_ of Player _i_ − which embodies her preferences over (or ranking of) the outcomes − is _complete_ (for every two outcomes _[o]_ 1[ and ] _[o]_ 2[, either ] _o_ 1 � _i o_ 2 or _o_ 2 � _i o_ 1) and 2 _transitive_ (if _o_ 1 � _i o_ 2 and _o_ 2 � _i o_ 3 then _o_ 1 � _i o_ 3 ). 

There are (at least) three ways of representing, or expressing, a complete and transitive ranking of a set of outcomes _O_ . For example, suppose that _O_ = { _o_ 1, _o_ 2, _o_ 3, _o_ 4 , _o_ 5} and that we want to represent the following ranking: _[o]_ 3[ is ] the best outcome, it is better than _[o]_ 5[, which is just as good as ] _[o]_ 1[, ] _[o]_ 1[ is better than ][, which, in turn, is better than ][ (so that ][ is the worst outcome). We can ] _[o]_ 4 _[o]_ 2 _[o]_ 2 represent this ranking in one of the following ways. 

1. By using the notation of Table 1.3: _o_ 3 ≻ _o_ 5 ∼ _o_ 1 ≻ _o_ 4 ≻ _o_ 2 . 

2. By listing the outcomes in a column, starting with the best at the top and proceeding down to the worst, thus using the convention that if outcome _o_ is ′ ′ ′ 

listed above outcome _o_ then _o_ is preferred to _o_ , while if _o_ and _o_ are written next to each other, then they are considered to be just as good: 

**==> picture [62 x 67] intentionally omitted <==**

> 2  Transitivity of the “at least as good” relation � implies transitivity of the indifference relation (if _o_ 1 ∼ _o_ 2 and _o_ 2 ∼ _o_ 3 then _o_ 1 ∼ _o_ 3 ) as well as transitivity of the strict preference relation (not only in the sense that (1) if _o_ 1 ≻ _o_ 2 and _o_ 2 ≻ _o_ 3 then _o_ 1 ≻ _o_ 3 , but also that (2) if _o_ 1 ≻ _o_ 2 and _o_ 2 ∼ _o_ 3 then _o_ 1 ≻ _o_ 3 and (3) if _o_ 1 ∼ _o_ 2 and _o_ 2 ≻ _o_ 3 then _o_ 1 ≻ _o_ 3 ). 

**10** 

GAME THEORY – Giacomo Bonanno 

3. By assigning a number to each outcome, with the convention that _if the_ ′ _number assigned to o  is greater than the number assigned to o then o  is preferred_ ′ _to o_ , and if two outcomes are assigned the same number then they are considered to be just as good. For example, we could choose the following numbers: _o_ 1 _o_ 2 _o_ 3 _o_ 4 _o_ 5 . Such an assignment of numbers is called a 6 1 8 2 6 _utility function_ . A useful way of thinking of utility is as an “index of satisfaction”: the higher the index the better the outcome; however, this suggestion is just to aid memory and should be taken with a grain of salt, because a utility function does not measure anything and, furthermore, as explained below, the actual numbers used as utility indices are completely arbitrary.[3] 

**Definition 1.2.** Given a complete and transitive ranking � of a finite set of outcomes _O,_ a function _U_ : _O_ → **R** (where **R** denotes the set of real numbers) is said to be an _ordinal utility function that represents the ranking_ � if, for every two ′ ′ ′ ′ outcomes _o_ and _o_ , _U_ ( _o_ ) > _U_ ( _o_ ) if and only if _o_ ≻ _o_ and _U_ ( _o_ ) = _U_ ( _o_ ) if and ′ only if _o_ ∼ _o_ . The number _U_ ( _o_ ) is called the _utility of outcome o_ . 

**Remark 1.2.** Note that the statement “for Alice the utility of Mexican food is 10” is in itself a meaningless statement; on the other hand, what would be a meaningful statement is “for Alice the utility of Mexican food is 10 and the utility of Japanese food is 5”, because such a statement conveys the information that she prefers Mexican food to Japanese food. However, the two numbers 10 and 5 have no other meaning besides the fact that 10 is greater than 5: for example we _cannot_ , and should not, infer from these numbers that she considers Mexican food twice as good as Japanese food. The reason for this is that we could have expressed the same fact, namely that she prefers Mexican food to Japanese food, by assigning utility 100 to Mexican food and  − 25 to Japanese food, or with any other two numbers. 

> 3 Note that assigning a utility of 1 to an outcome _o_ does _not_ mean that _o_ is the “first choice”. Indeed, in this example a utility of 1 is assigned to the worst outcome: _[o]_ 2[ is the worst outcome ] because it has the lowest utility (which happens to be 1, in this example). 

**11** 

GAME THEORY – Giacomo Bonanno 

It follows from the above remark that there is an infinite number of utility functions that represent the same ranking. For instance, the following are equivalent  ways of representing the ranking _o_ 3 ≻ _o_ 1 ≻ _o_ 2 ∼ _o_ 4 ( _f, g_ and _h_ are three out of the many possible utility functions): 

||→<br>↓<br>_utility function_<br>_outcome_|3<br>1<br>2<br>4<br>_o_<br>_o_<br>_o_<br>_o_|
|---|---|---|
||_f_<br>_g_<br>_h_|5<br>2<br>10<br>2<br>0.8<br>0.7<br>1<br>0.7<br>27<br>1<br>100<br>1|
||||



Utility functions are a particularly convenient way of representing preferences. In fact, by using utility functions one can give a more condensed representation of games, as explained in the last paragraph of the following definition. 

**Definition 1.3.** An _ordinal game in strategic form_ is a quintuple _I_ ,( _S_ 1,..., _Sn_ ) , _O_ , _f_ ,(� 1,...,� _n_ ) where: ● _I_ ,( _S_ 1,..., _Sn_ ), _O_ , _f_ is a game-frame in strategic form (Definition 1.1) and 

●   for every Player _i_ ∈ _I_ ,  � _i_ is a complete and transitive ranking of the set of outcomes _O_ . 

If we replace each ranking  � _i_ with a utility function _U i_ that represents it, and we assign, to each strategy profile _s,_ Player _i_ ’s utility of _f_ ( _s_ ) (recall that _f_ ( _s_ ) is the outcome associated with _s_ ) then we obtain a function π _i_ : _[S]_ → **R** called Player _i_ ’s 4 _payoff function_ . Thus π _i_ ( _s_ ) = _U i_ ( _f_ ( _s_ )) . Having done so, we obtain a triple _I_ , ( _S_ 1,..., _S n_ ) ,(π1,...,π _n_ ) called a _reduced-form ordinal game in strategic form_ (‘reduced-form’ because some information is lost, namely the specification of the possible outcomes). 

For example, take the game-frame illustrated in Table 1.1, let Sarah be Player 1 and Steven Player 2 and name the possible outcomes as shown in Table 1.2. Let us add the information that both players are selfish and greedy (that is, Player 1’s ranking is _o_ 3 ≻1 _o_ 1 ≻1 _o_ 2 ∼1 _o_ 4 and Player 2’s ranking is _o_ 2 ≻2 _o_ 1 ≻2 _o_ 3 ∼2 _o_ 4 ) and let us represent their rankings with the following utility functions (note, again, that the 

> 4 Note that, in this book, the symbol π  is not used to denote the irrational number used to compute the circumference and area of a circle, but rather as the Greek letter for ‘p’ which stands for ‘payoff’. 

**12** 

GAME THEORY – Giacomo Bonanno 

choice of numbers 2, 3 and 4 for utilities is arbitrary: any other three numbers would do): 

**==> picture [176 x 71] intentionally omitted <==**

Then we obtain the following reduced-form game, where in each cell the first number is the payoff of Player 1 and the second number is the payoff of Player 2. 

**Player 2 (Steven)** 

||**Player 2 (Steven)**|**Player 2 (Steven)**|
|---|---|---|
|**Split**<br>**Steal**<br>**Player 1**<br>**(Sarah)**|**Split**<br>**Steal**||
||**3**<br>**3**|**2**<br>**4**|
||**4**<br>**2**|**2**<br>**2**|



**Table 1.4** 

On the other hand, if we add to the game-frame of Table 1.1 the information that Player 1 is fair-minded and benevolent (that is, her ranking is _o_ 1 ≻1 _o_ 3 ≻1 _o_ 2 ≻1 _o_ 1 ), while Player 2 is selfish and greedy and represent these rankings with the following utility functions, 

**==> picture [183 x 76] intentionally omitted <==**

then we obtain the following reduced-form game: 

|**Split**<br>**Steal**<br>**Player 1**<br>**(Sarah)**|**Player 2 (Steven)**<br>**Split**<br>**Steal**|**Player 2 (Steven)**<br>**Split**<br>**Steal**|
|---|---|---|
||**4**<br>**3**<br>**3**<br>**2**|**2**<br>**4**|
|||**1**<br>**2**|



## **Table 1.5** 

**13** 

GAME THEORY – Giacomo Bonanno 

In general, a player will act differently in different games, even if they are based on the same game-frame, because her incentives and objectives (as captured by her ranking of the outcomes) will be different. For example, one can argue that in the game of Table 1.4 a rational Player 1 would choose _Steal_ , while in the game of Table 1.5 the rational choice for Player 1 is _Split_ . 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 1.E.1 of Appendix 1.E at the end of this chapter. 

## **1.2. Strict and weak dominance** 

In this section we define two relations on the set of strategies of a player. Before introducing the formal definition, we shall illustrate these notion with an example. The first relation is called “strict dominance”. Let us focus our attention on one player, say Player 1, and select two of her strategies, say _a_ and _b_ . We say that _a_ **strictly** dominates _b_ (for Player 1) if, for every possible strategy profile of the other players, strategy _a_ of Player 1, in conjunction with the strategies selected by the other players, yields a payoff for Player 1 which is **greater than** the payoff associated with strategy _b_ (in conjunction with the strategies selected by the other players). For example, consider the following two-player game, where only the payoffs of Player 1 are shown: 

**==> picture [243 x 183] intentionally omitted <==**

**----- Start of picture text -----**<br>
Player  2<br>E F G<br>A 3 … 2 … 1 …<br>B 2 … 1 … 0 …<br>Player 1<br>C 3 … 2 … 1 …<br>D 2 … 0 … 0 …<br>-<br>Table 1.6<br>**----- End of picture text -----**<br>


In this game for Player 1 strategy _A_ strictly dominates strategy _B_ : 

- if Player 2 selects _E_ then _A_ in conjunction with _E_ gives Player 1 a payoff of 3, while _B_ in conjunction with _E_ gives her only a payoff of 2, 

**14** 

GAME THEORY – Giacomo Bonanno 

- if Player 2 selects _F_ then _A_ in conjunction with _F_ gives Player 1 a payoff of 2, while _B_ in conjunction with _F_ gives her only a payoff of 1, 

- if Player 2 selects _G_ then _A_ in conjunction with _G_ gives Player 1 a payoff of 1, while _B_ in conjunction with _G_ gives her only a payoff of 0. 

In the game of Table 1.6 we also have that _A_ strictly dominates _D_ and _C_ strictly dominates _D_ ; however, it is not the case that _B_ strictly dominates _D_ because, in conjunction with strategy _E_ of Player 2, _B_ and _D_ yield the same payoff for Player 1. 

The second relation is called “weak dominance”. The definition is similar to that of strict dominance, but we replace  ‘greater than’  with  ‘greater than or equal to’ while  insisting on at least one strict inequality: _a_ **weakly** dominates _b_ (for Player 1) if, for every possible strategy profile of the other players, strategy _a_ of Player 1, in conjunction with the strategies selected by the other players, yields a payoff for Player 1 which is **greater than or equal to** the payoff associated with strategy _b_ (in conjunction with the strategies selected by the other players) and, furthermore, there is at least one strategy profile of the other players against which strategy _a_ gives a larger payoff to Player 1 than strategy _b_ . In the example of Table 1.6, we have that, while it is not true that _B strictly_ dominates _D_ , it is true that _B weakly_ dominates _D_ : 

- if Player 2 selects _E,_ then _B_ in conjunction with _E_ gives Player 1 the same payoff as _D_ in conjunction with _E_ (namely 2), 

- if Player 2 selects _F,_ then _B_ in conjunction with _F_ gives Player 1 a payoff of 2, while _B_ in conjunction with _F_ gives her only a payoff of 1, 

- if Player 2 selects _G_ then _B_ in conjunction with _G_ gives Player 1 the same payoff as _D_ in conjunction with _G_ (namely 0). 

In order to give the definitions in full generality we need to introduce some notation. Recall that _S_ denotes the set of strategy profiles, that is, an element _s_ of _S_ is an ordered list of strategies _s_ = ( _s_ 1,..., _sn_ ) , one for each player. We will often want to focus on one player, say Player _i_ , and view _s_ as a pair consisting of the strategy of Player _i_ and the remaining strategies of all the other players. For example, suppose that there are three players and the strategy sets are as follows: _S_ 1 = { _a_ , _b_ , _c_ } , _S_ 2 = { _d_ , _e_ } and _S_ 3 = { _f_ , _g_ } . Then one possible strategy profile is _s_ = ( _b_ , _d_ , _g_ ) (thus _[s]_ 1 = _b_ , _[s]_ 2 = _d_ and _[s]_ 3 = _g_ ) . If we focus on, say, Player 2 then we will denote by _s_ −2 the sub-profile consisting of the strategies of the players _other than_ 2: in this case _s_ −2[=] ( _b_ , _g_ ) . This gives us  an alternative way of denoting _s_ , namely as ( _s_ 2, _s_ −2 ) . Continuing our example where _s_ = ( _b_ , _d_ , _g_ ) , letting _s_ −2[=] ( _b_ , _g_ ) , we can denote _s_ also by ( _d_ , _s_ −2 ) and we can write the result of replacing Player 2’s strategy _d_ with her strategy _e_ in _s_ by ( _e_ , _s_ −2 ) ; thus ( _d_ , _s_ −2 ) = ( _b_ , _d_ , _g_ ) while ( _e_ , _s_ −2 ) = ( _b_ , _e_ , _g_ ) .  In 

**15** 

GAME THEORY – Giacomo Bonanno 

general, given a Player _i_ , we denote by _S_ − _i_ the set of strategy profiles of the players other than _i_ (that is, _S_ − _i_ is the Cartesian product of the strategy sets of the other players; in the above example we have that _S_ −2[=] _S_ 1 × _S_ 3 = { _a_ , _b_ , _c_ }×{ _f_ , _g_ } = {( _a_ , _f_ ),( _a_ , _g_ ),( _b_ , _f_ ),( _b_ , _g_ ),( _c_ , _f_ ),( _c_ , _g_ )} . We denote an element of _S_ − _i_ by _s_ − _i_ . 

**Definition 1.4.** Given an ordinal game in strategic form, let _i_ be a Player and _a_ and _b_ two of her strategies ( _a_ , _b_ ∈ _Si_ ). We say that, for Player _i,_ 

- _a strictly  dominates b_ (or _b is strictly dominated by a_ ) if, in every situation (that is, no matter what the other players do), _a_ gives Player _i_ a payoff which is _greater_ 5 

- than the payoff that _b_ gives. Formally: for every _s_ − _i_ ∈ _S_ − _i_ , ππ _i_ ( _a_ , _s_ − _i_ ) > π _i_ ( _b_ , _s_ − _i_ ) . 

   - 5 

   - _s_ − _i_ ∈ _S_ − _i_ , ππ _i_ ( _a_ , _s_ − _i_ ) > π _i_ ( _b_ , _s_ − _i_ ) . 

- _a weakly dominates b_ (or _b is weakly dominated by a_ ) if, in every situation, _a_ gives Player _i_ a payoff which is _greater than or equal to_ the payoff that _b_ gives and, furthermore, there is at least one situation where _a_ gives a greater payoff than _b_ . Formally: for every _s_ − _i_ ∈ _S_ − _i_ , π _i_ ( _a_ , _s_ − _i_ ) ≥ π _i_ ( _b_ , _s_ − _i_ ) and there exists an _s_ − _i_ ∈ _S_ − _i_ 6 

- such that π _i_ ( _a_ , _s_ − _i_ ) ≥ π _i_ ( _b_ , _s_ − _i_ ) . 

● _a is equivalent to b_ if, in every situation, _a_ and _b_ give Player _i_ the same payoff. 7 Formally: for every _s_ − _i_ ∈ _S_ − _i_ , π _i_ ( _a_ , _s_ − _i_ ) = π _i_ ( _b_ , _s_ − _i_ ) . 

|**_A_**<br>**_B_**<br>**_C_**<br>**_D_**<br>**Player 1**|**_G_**<br>**Player  2**<br>**_E_**<br>**_F_**|**_G_**<br>**Player  2**<br>**_E_**<br>**_F_**|**_G_**<br>**Player  2**<br>**_E_**<br>**_F_**|
|---|---|---|---|
||**3**<br>**…**|**2**<br>**…**|**1**<br>**…**|
||**2**<br>**…**|**1**<br>**…**|**0**<br>**…**|
||**3**<br>**…**|**2**<br>**…**|**1**<br>**…**|
||**2**<br>**…**|**0**<br>**…**|**0**<br>**…**|



For example, in the game of Table 1.6 reproduced above, we have that 

- A strictly dominates B. 

- A and C are equivalent. 

- A strictly dominates D. 

- B is strictly dominated by C. 

> 5 Or, stated in terms of rankings instead of payoffs, _f_ ( _a_ , _s_ − _i_ ) ≻ _i f_ ( _b_ , _s_ − _i_ ) for every _s_ − _i_ ∈ _S_ − _i_ . 

- 6 Or, stated in terms of rankings, _f_ ( _a_ , _s_ − _i_ ) � _i f_ ( _b_ , _s_ − _i_ ) , for every _s_ − _i_ ∈ _S_ − _i_ ,  and there exists an _s_ − _i_ ∈ _S_ − _i_ such that _f_ ( _a_ , _s_ − _i_ ) ≻ _i f_ ( _b_ , _s_ − _i_ ) . 

- 7 Or, stated in terms of rankings, _f_ ( _a_ , _s_ − _i_ ) ∼ _i f_ ( _b_ , _s_ − _i_ ) ,  for every _s_ − _i_ ∈ _S_ − _i_ . 

**16** 

GAME THEORY – Giacomo Bonanno 

- B weakly (but not strictly) dominates D. 

- C strictly dominates D. 

**Remark 1.3.** Note that if strategy _a_ strictly dominates strategy _b_ then it also satisfies the conditions for weak dominance, that is, ‘ _a_ strictly dominates _b_ ’ implies ‘ _a_ weakly dominates _b_ ’. Throughout the book the expression ‘ _a weakly_ dominates _b_ ’ will be interpreted as ‘ _a_ dominates _b weakly but not strictly_ ’. 

The expression ‘ _a_ dominates _b’_ can be understood as ‘ _a_ is better than _b_ ’. The next term we define is ‘dominant’ which can be understood as ‘best’. Thus one cannot meaningfully say “ _a_ dominates” because one needs to name another strategy that is dominated by _a_ ; for example, one would have to say “ _a_ dominates _b_ ”. On the other hand, one _can_ meaningfully say “ _a_ is dominant” because it is like saying “ _a_ is best”, _”_ which means “ _a_ is better than every other strategy . 

**Definition 1.5.** Given an ordinal game in strategic form, let _i_ be a Player and _a_ one of her strategies ( _a_ ∈ _Si_ ). We say that, for Player _i,_ 

- _a is a strictly dominant_ strategy if _a_ strictly dominates every other strategy of 

- Player _i_ . 

- _a is a weakly dominant_ strategy if, for every other strategy _x_ of Player _i_ , one of the following is true: (1) either _a_ weakly dominates _x_ or (2) _a_ is equivalent to _x_ . 

For example, in the game shown in Table 1.6, _A_ and _C_ are both weakly dominant strategies for Player 1. Note that if a player has two or more strategies that are weakly dominant, then any two of those strategies must be equivalent. On the other hand, there can be at most one strictly dominant strategy. 

**Remark 1.4.** The reader should convince herself/himself that the definition of weakly dominant strategy given in Definition 1.5 is equivalent to the following: _a_ ∈ _Si_ is a weakly dominant strategy for Player _i_ if and only if, for every _s_ − _i_ ∈ _S_ − _i_ , 8 π _i_ ( _a_ , _s_ − _i_ ) ≥ π _i_ ( _si_ , _s_ − _i_ ) for every _si_ ∈ _Si_ . 

In accordance with the convention established in Remark 1.3, the expression ‘ _a_ is a weakly dominant strategy’ will have the default interpretation ‘ _a_ is a _weakly but not strictly_ dominant strategy’. 

Note: if you claim that, for some player, “strategy _x_ is (weakly or strictly) dominated” then you ought to name another strategy of that player that dominates _x_ . Saying “ _x_ is dominated” is akin to saying “ _x_ is worse”: worse than what? On the 

> 8 Or, stated in terms of rankings, for every _s_ − _i_ ∈ _S_ − _i_ , _f_ ( _a_ , _s_ − _i_ ) � _i f_ ( _si_ , _s_ − _i_ ) for every _si_ ∈ _Si_ . 

**17** 

GAME THEORY – Giacomo Bonanno 

other hand, claiming that strategy _y_ is weakly dominant is akin to claiming that it is best, that is, better than, or just as good as, any other strategy. 

**Definition 1.6.** Given an ordinal game in strategic form, let _s_ = ( _s_ 1[,...,] _sn_ ) be a strategy profile. We say that 

- _s is a strict dominant-strategy  equilibrium_ if, for every Player _i_ , _[s] i_[ is a strictly ] 

- dominant strategy. 

- _s is a weak dominant-strategy  equilibrium_ if, for every Player _i_ , _[s] i_[ is a weakly ] 

- dominant strategy and, furthermore, for at least one Player _j_ , _[s] j_[ is not a strictly ] dominant strategy. 

If we refer to a strategy profile as a dominant-strategy equilibrium, without qualifying it as weak or strict, then the default interpretation will be ‘weak’. 

In the game of Table 1.4, reproduced below, _Steal_ is a weakly dominant strategy for each player and thus ( _Steal,Steal_ ) is a weak dominant-strategy equilibrium. 

|**Split**<br>**Steal**<br>**Player 1**<br>**(Sarah)**|**Player 2 (Steven)**<br>**Split**<br>**Steal**|**Player 2 (Steven)**<br>**Split**<br>**Steal**|
|---|---|---|
||**3**<br>**3**|**2**<br>**4**|
||**4**<br>**2**|**2**<br>**2**|



In the game of Table 1.5, reproduced below, _Split_ is a strictly dominant strategy for Player 1, while _Steal_ is a weakly (but not strictly) dominant strategy for Player 2 and thus ( _Split,Steal_ ) is a weak dominant-strategy equilibrium. 

|**Split**<br>**Steal**<br>**Player 1**<br>**(Sarah)**|**Player 2 (Steven)**<br>**Split**<br>**Steal**|**Player 2 (Steven)**<br>**Split**<br>**Steal**|
|---|---|---|
||**4**<br>**3**|**2**<br>**4**|
||**3**<br>**2**|**1**<br>**2**|



The _Prisoner’s Dilemma_ is an example of a game with a strict dominant-strategy equilibrium. For a detailed account of the history of this game and an in-depth analysis of it see 

http://plato.stanford.edu/entries/prisoner-dilemma or ' http://en.wikipedia.org/wiki/Prisoner s_dilemma. 

**18** 

GAME THEORY – Giacomo Bonanno 

An instance of the Prisoner’s Dilemma is the following. Doug and Ed work for the same company and the annual party is approaching. They know that they are the only two candidates for the best-worker-of-the-year prize and at the moment they are tied; however, only one person can be awarded the prize and thus, unless one of them manages to outperform the other, nobody will receive the prize. Each chooses between exerting _Normal_ effort or _Extra_ effort (that is, work overtime) before the party. The game-frame is as shown in Table 1.7 below. 

|Normal<br>effort<br>Extra<br>effort<br>**Player 1**<br>**(Doug)**|**Player 2 (Ed)**<br>Normal<br>effort<br>Extra<br>effort|**Player 2 (Ed)**<br>Normal<br>effort<br>Extra<br>effort|
|---|---|---|
||1_o_|2_o_|
||3_o_|4_o_|



_o_ 1 : nobody gets the prize and nobody sacrifices family time _o_ 2 : Ed gets the prize and sacrifices familytime, Doug does not _o_ 3 : Doug gets the prize and sacrifices family time, Ed does not _o_ 4 : nobody gets the prize and both sacrifice family time 

## **Table 1.7** 

Suppose that both Doug and Ed are willing to sacrifice family time to get the prize, but otherwise value family time; furthermore, they are envious of each other, in the sense that they prefer nobody getting the prize to the other person’s getting the prize (even at the personal cost of sacrificing family time). That is, their rankings are as follows: _o_ 3 ≻ _Doug o_ 1 ≻ _Doug o_ 4 ≻ _Doug o_ 2 and _o_ 2 ≻ _Ed o_ 1 ≻ _Ed o_ 4 ≻ _Ed o_ 3 . Using utility function with values from the set {0,1,2,3} we can represent the game in reduced form as follows: 

|Normal<br>effort<br>Extra<br>effort<br>**Player 1**<br>**(Doug)**|**Player 2 (Ed)**<br>Normal<br>effort<br>Extra<br>effort|**Player 2 (Ed)**<br>Normal<br>effort<br>Extra<br>effort|
|---|---|---|
||**2**<br>**2**|**0**<br>**3**|
||**3**<br>**0**|**1**<br>**1**|



## **Table 1.8** 

The Prisoner’s Dilemma game 

**19** 

GAME THEORY – Giacomo Bonanno 

In this game exerting extra effort is a strictly dominant strategy for every player; thus ( _Extra effort, Extra effort_ ) is a strict dominant-strategy equilibrium. 

′ **Definition 1.7.** Given an ordinal game in strategic form, let _o_ and _o_ be two ′ outcomes. We say that _o_ is _strictly Pareto superior_ to _o_ if every player prefers _o_ to _o_ ′ (that is, if _o_ ≻ _i o_ ′ for every Player _i_ ). We say that _o_ is _weakly Pareto superior_ ′ ′ to _o_ if every player considers _o_ to be at least as good as _o_ and at least one player prefers _o_ to _o_ ′ (that is, if _o i o_ ′  for every Player _i_ and there is a Player _j_ such that _o_ ≻ _j o_ ′ ).  In reduced-form games, this definition can be extended to strategy profiles ′ as follows. If _s_ and _s_ are two strategy profiles, then _s_ is _strictly Pareto superior_ to _s_ ′  if π _i_ ( _s_ ) > π _i_ ( _s_ ′) for every Player _i_ and _s_ is _weakly Pareto superior_ to _s_ ′  if π _i_ ( _s_ ) ≥ π _i_ ( _s_ ′) for every Player _i_ and, furthermore, there is a Player _j_ such that π _j_ ( _s_ ) > π _j_ ( _s_ ′) . 

For example, in the Prisoner’s Dilemma game of Table 1.8, outcome _[o]_ 1[ is strictly ] Pareto superior to _[o]_ 4[ or, in terms of strategy profiles, (] _[Normal effort, Normal effort]_[) ] is strictly Pareto superior to ( _Extra effort, Extra effort_ ). 

When a player has a strictly dominant strategy, it would be irrational for that player to choose any other strategy, since she would be guaranteed a lower payoff in every possible situation (that is, no matter what the other players do). Thus in the Prisoner’s Dilemma individual rationality leads to ( _Extra effort, Extra effort_ ) despite the fact that both players would be better off if they both chose _Normal effort_ . It is obvious that if the players could reach a _binding_ agreement to exert normal effort then they would do so; however, the underlying assumption in noncooperative game theory is that such agreements are not possible (e.g. because of lack of communication or because such agreements are illegal or cannot be enforced in a court of law, etc.). Any non-binding agreement to choose _Normal effort_ would not be viable: if one player expects the other player to stick to the agreement, then he will gain by cheating and choosing _Extra effort_ . On the other hand, if a player does not believe that the other player will honor the agreement then he will gain by deviating from the agreement herself. The Prisoner’s Dilemma game is often used to illustrate a conflict between _individual_ rationality and _collective_ rationality: ( _Extra effort, Extra effort_ ) is the individually rational outcome while ( _Normal effort, Normal effort_ ) would be the collectively rational one. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 1.E.2 of Appendix 1.E at the end of this chapter. 

**20** 

GAME THEORY – Giacomo Bonanno 

## **1.3. Second-price auction** 

The _second-price auction,_ or Vickrey auction, is an example of a game that has a weak dominant-strategy equilibrium. It is a “sealed-bid” auction where bidders submit bids without knowing the bids of the other participants in the auction. The object which is auctioned is then assigned to the bidder who submits the highest bid (the winner), but the winner pays not her own bid but rather the second-highest bid, that is the highest bid among the bids that remain after removing the winner’s own bid. Tie-breaking rules must be specified for selecting the winner when the highest bid is submitted by two or more bidders (in which case the winner ends up paying her own bid, because the second-highest bid is equal to the winner’s bid). We first illustrate this auction with an example. 

Two oil companies bid for the right to drill a field. The possible bids are $10 million, $20 million, …, $50 million. In case of ties the winner is Player 2 (this was decided earlier by tossing a coin). Let us take the point of view of Player 1. Suppose that Player 1 ordered a geological survey and, based on the report, concludes that the oil field would generate a profit of $30 million. Suppose also that Player 1 is indifferent between any two outcomes where the oil field is given to Player 2 and prefers to get the oil field herself if and only if it has to pay not more than $30 million for it; furthermore, getting the oil field for $30 million is just as good as not getting it. Then we can take as utility function for Player 1 the net gain to Player 1 from the oil field (defined as profits from oil extraction minus the price paid for access to the oil field) if Player 1 wins, and zero otherwise. In Table 1.9 we have written inside each cell only the payoff of Player 1. For example, why is Player 1’s payoff 20 when it bids $30M and Player 2 bids $10M? Since Player 1’s bid is higher than Player 2’s bid, Player 1 is the winner and thus the drilling rights are assigned to Player 1; hence Player 1 obtains something worth $30M and pays, not its own bid of $30M, but the bid of Player 2, namely $10M; thus Player 1’s net gain is $(30 − 10)M=$20M. It can be verified that for Player 1 submitting a bid equal to the value it assigns to the object (namely, a bid of $30 million) is a weakly dominant strategy: it always gives Player 1 the largest of the payoffs that are possible, given the bid of the other player. This does not imply that it is the only weakly dominant strategy; indeed, in this example bidding $40M is also a weakly dominant strategy for Player 1 (in fact, it is equivalent to bidding $30M). 

**21** 

GAME THEORY – Giacomo Bonanno 

|$10M<br>**Player**<br>$20M<br>**1**<br>$30M<br>**(value $30M)**<br>$40M<br>$50M|$10M<br>$20M<br>$30M<br>$40M<br>$50M<br>**Player 2**|$10M<br>$20M<br>$30M<br>$40M<br>$50M<br>**Player 2**|$10M<br>$20M<br>$30M<br>$40M<br>$50M<br>**Player 2**|$10M<br>$20M<br>$30M<br>$40M<br>$50M<br>**Player 2**|$10M<br>$20M<br>$30M<br>$40M<br>$50M<br>**Player 2**|
|---|---|---|---|---|---|
||**0**|**0**|**0**|**0**|**0**|
||**20**|**0**|**0**|**0**|**0**|
||**20**|**10**|**0**|**0**|**0**|
||**20**|**10**|**0**|**0**|**0**|
||**20**|**10**|**0**|**−10**|**0**|



**Table 1.9** 

A second-price auction where, in case of ties, the winner is Player 2. 

> Now we can describe the second-price auction in more general terms. Let _n_ ≥ 2 be the number of bidders. We assume that all non-negative bids are allowed and that the tie-breaking rule favors the player with the lowest index among those who submit the highest bid:  for example, if the highest bid is $250 and it is submitted by Players 5, 8 and 10, then the winner is Player 5. We shall denote the possible outcomes as pairs ( , _i p_ ) , where _i_ is the winner and _p_ is the price that the winner has to pay.  Finally we denote by _[b] i_[ the bid of Player ] _[i]_[. We start by describing the case ] where there are only two bidders and then generalize to the case of an arbitrary number of bidders. We denote the set of non-negative numbers by [0, ∞) . 

**The case where** _**n**_ **= 2** : in this case we have that _I_ = {1,2}, _S_ 1 = _S_ 2 = [0, ∞) , _O_ = {( , _i p_ ): _i_ ∈{1,2}, _p_ ∈[0, ∞)} and _f_ : _S_ → _O_ is given by 

**==> picture [157 x 34] intentionally omitted <==**

**The case where** _**n**_ **≥ 2:** in the general case the second-price auction is the following game-frame: 

- _I_ = {1,…, _n_ } 

- _[S] i_[=] [0, ∞) for every _i_ = 1,…, _n._ We denote an element of _[S] i_[ by ] _[b] i_[. ] 

- • _O_ = {( , _i p_ ): _i_ ∈ _I_ , _p_ ∈[0, ∞)} • _f_ : _S_ → _O_ is defined as follows.  Let _H_ ( _b_ 1[,...,] _bn_ ) be the set of bidders who submit the highest bid: _H_ ( _b_ 1[,...,] _bn_ ) = { _i_ ∈ _I_ : _bi_ ≥ _bj_ for all _j_ ∈ _I_ } and let _i_ ˆ( _b_ 1,..., _bn_ ) be the smallest number in the set _H_ ( _b_ 1[,...,] _bn_ ) , that is, the winner of the auction. Finally, let _b_ max denote the maximum bid (that is, 

**22** 

GAME THEORY – Giacomo Bonanno 

max _second b_ ( _b_ 1[,...,] _bn_ ) = _Max_ { _b_ 1,..., _bn_ } ), and let _b_ ( _b_ 1[,...,] _bn_ ) be the second9 _second_ max highest bid (that is, _b_ ( _b_ 1,..., _bn_ ) = _Max_ {{ _b_ 1,..., _bn_ }\{ _b_ ( _b_ 1,..., _bn_ )}} . ˆ _second_ Then _f_ ( _b_ 1,..., _bn_ ) = ( _i_ ( _b_ 1,..., _bn_ ) , _b_ ( _b_ 1,..., _bn_ )) . 

How much should a player bid in a second-price auction? Since what we have described is a game-frame and not a game, we cannot answer the question unless we specify the player’s preferences over the set of outcomes _O_ .  Let us say that Player _i_ in a second-price auction is _selfish and greedy_ if she only cares about whether or not she wins and, conditional on winning, prefers to pay less; furthermore, she prefers winning to not winning if and only if she has to pay less than the true value of the object for her, which we denote by _[v] i_[, and is indifferent between not winning and ] winning if she has to pay _[v] i_[. Thus the ranking of a selfish and greedy player is as ] follows (together with everything that follows from transitivity): 

**==> picture [297 x 68] intentionally omitted <==**

10 

An ordinal utility function that represents those preferences is 

**==> picture [142 x 33] intentionally omitted <==**

Using this utility function we get the following payoff function for Player _i_ : 

**==> picture [268 x 36] intentionally omitted <==**

We can now state the following theorem. The proof is given in Appendix 1.A at the end of this chapter. 

**==> picture [400 x 31] intentionally omitted <==**

**==> picture [388 x 40] intentionally omitted <==**

**23** 

GAME THEORY – Giacomo Bonanno 

**Theorem 1.1 [Vickrey, 1961].** In a second-price auction, if Player _i_ is selfish and greedy then it is a weakly dominant strategy for Player _i_ to bid her true value, that is, to choose _bi_ = _vi_ . 

Note that, for a player who is not selfish and greedy, Theorem 1.1 is not true. For example, if a player has the same preferences as above for the case where she wins, but, conditional on not winning, prefers the other player to pay as much as possible (she is spiteful) or as little as possible (she is generous), then bidding her true value is no longer a dominant strategy. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 1.E.3 of Appendix 1.E at the end of this chapter. 

## **1.4. The pivotal mechanism** 

An article in the _Davis Enterprise_ (the local newspaper in Davis, California) on January 12, 2001 started with the following paragraph: 

By consensus, the Davis City Council agreed Wednesday to order a communitywide public opinion poll to gauge how much Davis residents would be willing to pay for a park tax and a public safety tax. 

Opinion polls of this type are worthwhile only if there are reasons to believe that the people who are interviewed will respond honestly. But will they? If I would like more parks and believe that the final tax I will have to pay is independent of the amount I state in the interview, I would have an incentive to overstate my willingness to pay, hoping to swing the decision towards building a new park. On the other hand, if I fear that the final tax will be affected by the amount I report, then I might have an incentive to understate my willingness to pay. 

The _pivotal mechanism,_ or Clarke mechanism, is a game designed to give the participants an incentive to report their true willingness to pay. 

A public project, say to build a park, is under consideration. The cost of the project is $ _C_ . There are _n_ individuals in the community. If the project is carried out, individual _i_ ( _i_ = 1,…, _n_ ) will have to pay $ _ci_ (with _c_ 1 + _c_ 2 + ... + _cn_ = _C_ ); these amounts are specified as part of the project. Note that we allow for the possibility that some individuals might have to contribute a larger share of the total cost _C_ than others (e.g. because they live closer to the projected park and would therefore 

**24** 

GAME THEORY – Giacomo Bonanno 

benefit more from it). Individual _i_ has an initial wealth of  $ _mi_ > 0. If the project is carried out, individual _i_ receives benefits from it that she considers equivalent to receiving $ _vi_ . Note that for some individual _i_ , _[v] i_[ could be negative, that is, the ] individual could be harmed by the project (e.g. because she likes peace and quiet and a park close to her home would bring extra traffic and noise).  We assume that individual _i_ has the following utility-of-wealth function: 

**==> picture [244 x 34] intentionally omitted <==**

_n_ The socially efficient decision is to carry out the project if and only if ∑ _vi_ > _C i_ =1 

_n_ (recall that ∑ is the summation sign: _vi_ is a short-hand for _v_ 1 + _v_ 2 + ... + _vn_ ).[∑] _i_ =1 For example, suppose that _n_ = 2, _m_ 1  = 50, _m_ 2  = 60, _[v]_ 1[ = 19, ] _[v]_ 2[ = ][−][15, ] _[C]_[ = 6,  ] _n[c]_ 1[ = 6, ] _[c]_ 2[ = 0. In this case ] ∑ _vi_ = 19 − 15 = 4 < _C_ = 6 hence the project should _i_ =1 

_not_ be carried out. To see this consider the following table. 

**==> picture [261 x 88] intentionally omitted <==**

If the project is carried out, Individual 1 has a utility gain of 13, while Individual 2 has a utility loss of 15. Since the loss is greater than the gain, we have a _Pareto inefficient_ situation. Individual 2 could propose the following alternative to Individual 1: let us not carry out the project and I will pay you $14. Then Individual 1’s wealth and utility would be 50 + 14 = 64 and Individual 2’s wealth − and utility would be 60 14 = 46 and thus they would both be better off. 

Thus Pareto efficiency requires that the project be carried out if and only if _n_ ∑ _vi_ > _C_ . This would be a simple decision for the government if it knew the _[v] i_[’s. ] _i_ =1 

But, typically, these values are private information to the individuals. Can the government find a way to induce the individuals to reveal their true valuations? It seems that in general the answer is No: those who gain from the project would have an incentive to overstate their potential gains, while those who suffer would have an incentive to overstate their potential losses. Influenced by Vickrey’s work on second-price auctions, Clarke suggested the following procedure or game. Each 

**25** 

GAME THEORY – Giacomo Bonanno 

individual _i_ is asked to submit a number[ which will be interpreted as the gross ] _[w] i_ benefit (if positive) or harm (if negative) that individual _i_ associates with the project. Note that, in principle, individual _i_ can lie and report a value _[w] i_[ which is different ] from the true value[. Then the decision will be: ] _[v] i_ 

**==> picture [220 x 69] intentionally omitted <==**

However, this is not the end of the story. Each individual will be classified as either not pivotal or pivotal. 

**==> picture [359 x 75] intentionally omitted <==**

and she is pivotal otherwise. In other words individual _i_ is pivotal if the decision about the project that would be made in the restricted society resulting from removing individual _i_ is different from the decision that is made when she is included. If an individual is not pivotal then she has to pay no taxes. If 

individual _i_ is pivotal then she has to pay a tax in the amount of ∑ _wj_ − ∑ _c j_ , _j_ ≠ _i j_ ≠ _i_ 

> the absolute value of ∑ _w j_ − ∑ _c j_ (recall that the absolute value of _a_ is equal to _j_ ≠ _i j_ ≠ _i_ 

_a,_ if _a_ is positive, and to − _a,_ if _a_ is negative; for instance, 4 = 4 and −4 = −−( 4) = 4 ). For example, let _n_ = 3, _C_ = 10, _[c]_ 1[ = 3, ] _[c]_ 2[ = 2, ] _[c]_ 3[ = 5. Suppose that they state the ] following benefits/losses (which may or may not be the true ones): _w_ 1 = − 1, 3 _w_ 2 = 8, _w_ 3 =  3. Then ∑ _wi_ = 10 = _C_ . Thus the project will **not** be carried out. _i_ =1 Who is pivotal? The answer is provided in the following table. 

**26** 

GAME THEORY – Giacomo Bonanno 

|Individual|Σwj<br>(including i)|Σcj<br>(including i)|Decision|Σwjj≠i<br>(without i)|Σcjj≠i<br>(without i)|Decision|Pivotal?|Tax|
|---|---|---|---|---|---|---|---|---|
|1|10|10|No|8 + 3 = 11|2 + 5 = 7|Yes|Yes|11−7 = 4|
|2|10|10|No|−1 + 3 = 2|3+ 5=8|No|No|0|
|3|10|10|No|−1 + 8 = 7|3 + 2 = 5|Yes|Yes|7−5 = 2|



It may seem that, since it involves paying a tax, being pivotal is a bad thing and one should try to avoid it. It is certainly possible for individual _i_ to make sure that she is not pivotal: all she has to do is to report _wi_ = _ci_ ; in fact, if ∑ _w j_ > ∑ _c j_ then _j_ ≠ _i j_ ≠ _i_ 

_n_ adding _[c] i_[ to both sides yields ] ∑ _w j_ > _C_ and if ∑ _w j_ ≤ ∑ _c j_ then adding _[c] i_[ to ] _j_ =1 _j_ ≠ _i j_ ≠ _i n_ both sides yields ∑ _w j_ ≤ _C_ .  It is not true, however, that it is best to avoid being _j_ =1 

pivotal. The following example shows that one can gain by being truthful even if it involves being pivotal and thus having to pay a tax. Let _n_ = 4, _C_ = 15, _[c]_ 1[ = 5,  ] _[c]_ 2[ = 0, ] _[c]_ 3[ = 5 and ] _[c]_ 4[ = 5. Suppose that ] _m_ 1 = 40 and _[v]_ 1[ = 25. Imagine that you ] are individual 1 and, for whatever reason, you expect the following reports by the other individuals: _w_ 2 = − 40, _w_ 3 = 15 and _w_ 4 = 20. If you report _w_ 1 = _c_ 1 = 5 then you ensure that you are not pivotal. In this case 4 ∑ _w j_ = 5 − 40 +15 + 20 = 0 < _C_ = 15 and thus the project is not carried out and _j_ =1 your utility is equal to _m_ 1 = 40. If you report truthfully, that is, you report 4 _w_ 1 = _v_ 1 = 25 then ∑ _w j_ = 25 − 40 +15 + 20 = 20 > _C_ = 15 and the project is carried _j_ =1 

**==> picture [395 x 39] intentionally omitted <==**

(−40 +15 + 20) − (0 + 5 + 5) = −15 = 15 and your utility will be _m_ 1 + _v_ 1 − _c_ 1 − _t_ 1 = 40 + 25 – 5 – 15 =45; hence you are better off. Indeed, the following theorem states that no individual can ever gain by lying. 

The proof of Theorem 1.2 is given in Appendix 1.A at the end of this chapter. 

**27** 

GAME THEORY – Giacomo Bonanno 

**Theorem 1.2 [Clarke, 1971].** In the pivotal mechanism (under the assumed preferences) truthful revelation (that is,  stating _wi_ = _vi_ ) is a weakly dominant strategy for every Player _i_ . 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 1.E.4 of Appendix 1.E at the end of this chapter. 

## **1.5. Iterated deletion procedures** 

If in a game a player has a (weakly or strictly) dominant strategy then the player ought to choose that strategy: in the case of strict dominance choosing any other strategy guarantees that the player will do worse and in the case of weak dominance no other strategy can give a better outcome, no matter what the other players do. Unfortunately, games that have a dominant-strategy equilibrium are not very common. What should a player do when she does not have a dominant strategy? We shall consider two iterative deletion procedures that can help solve some games. 

**1.5.1. IDSDS.** _The Iterated Deletion of Strictly Dominated Strategies_ (IDSDS) is the following procedure or algorithm. Given a finite ordinal strategic-form game _G_ , let 1 _G_ be the game obtained by removing from _G_ , for every Player _i_ , those strategies of 2 Player _i_ (if any) that are strictly dominated in _G_ by some other strategy; let _G_ be 1 the game obtained by removing from _G_ , for every Player _i_ , those strategies of 1 Player _i_ (if any) that are strictly dominated in _G_ by some other strategy, and so on. Let _G_[∞] be the output of this procedure. Since the initial game _G_ is finite, _G_[∞] will be obtained in a finite number of steps. Figure 1.10 illustrates this procedure. If _G_[∞] contains a single strategy profile (this is not the case in the example of Figure 1.10) then we call that strategy profile the _iterated strict dominant-strategy equilibrium_ . If _G_[∞] contains two or more strategy profiles then we refer to those strategy profiles merely as the _output of the IDSDS procedure_ . For example, in the game of Figure 1.10 the output of the IDSDS procedure is the set of strategy profiles {( _A_ , _e_ ),( _A_ , _f_ ),( _B_ , _e_ ),( _B_ , _f_ )} . 

What is the significance of the output of the IDSDS procedure? Consider game _G_ of Figure 1.10. Since, for Player 2, _h_ is strictly dominated by _g_ , if Player 2 is rational she will not play _h_ . Thus, if Player 1 believes that Player 2 is rational then he believes that Player 2 will not play _h_ , that is, he restricts attention to game _G_ 1 ; since, in _G_ 1 , _D_ is strictly dominated by _C_ for Player 1, if Player 1 is rational he will not play _D_ . It follows that if Player 2 believes that Player 1 is rational and that Player 1 believes that Player 2 is rational, then Player 2 restricts attention to game _G_ 2 where rationality requires that Player 2 not play _g_ , etc. It will be shown in a 

**28** 

GAME THEORY – Giacomo Bonanno 

later chapter that if the players are rational and there is common belief of rationality11 then only strategy profiles that survive the IDSDS procedure can be played; the converse is also true: any strategy profile that survives the IDSDS procedure is compatible with common belief of rationality. 

**Figure 1.10** 

**Remark 1.5 .** In finite games, the order in which strictly dominated strategies are deleted is irrelevant, in the sense that any sequence of deletions of strictly dominated strategies leads to the same output. 

> 11 An event _E_ is commonly believed if everybody believes _E_ and everybody believes that everybody believes _E_ and everybody believes that everybody believes that everybody believes _E,_ and so on. 

**29** 

GAME THEORY – Giacomo Bonanno 

**1.5.1. IDWDS.** _The Iterated Deletion of Weakly Dominated Strategies_ (IDWDS) is a weakening of IDSDS in that it allows the deletion also of _weakly_ dominated strategies. However, this procedure has to be defined carefully, since in this case the order of deletion _can_ matter. To see this, consider the game shown in Figure 1.11. 

**Player 2** 

||**Player 2**|**Player 2**|
|---|---|---|
|**A**<br>**T**<br>**M**<br>**B**<br>**Player**<br>**1**|**L**<br>**R**||
||**4  ,0**<br>**3  ,2**<br>**1  ,1**<br>**0  ,0**|**0  ,0**|
|||**2  ,2**|
|||**0  ,0**|
|||**1  ,1**|



## **Figure 1.11** 

Since M is strictly dominated by T for Player 1, we can delete it and obtain 

|**A**<br>**T**<br>**B**<br>**Player**<br>**1**|**L**<br>**R**<br>**Player 2**|**L**<br>**R**<br>**Player 2**|
|---|---|---|
||**4 ,0**|**0  ,0**|
||**3  ,2**|**2  ,2**|
||**0  ,0**|**1,1**|



Now L is weakly dominated by R for Player 2. Deleting L we are left with 

|**A**<br>**T**<br>**B**<br>**Player**<br>**1**|**Player 2**<br>**R**|
|---|---|
||**0  ,  0**|
||**2  ,2**|
||**1 ,1**|



Now A and B are strictly dominated by T. Deleting them we are left with (T,R) with corresponding payoffs (2,2). 

**30** 

GAME THEORY – Giacomo Bonanno 

Alternatively, going back to the game of Figure 1.11, we could note that B is strictly dominated by T; deleting B we are left with 

**==> picture [169 x 98] intentionally omitted <==**

Now R is weakly dominated by L for Player 2. Deleting R we are left with 

## **Player 2** 

**==> picture [119 x 84] intentionally omitted <==**

Now T and M are strictly dominated by A and deleting them leads to (A,L) with corresponding payoffs (4,0). Since one order of deletion leads to (T,R) with payoffs (2,2)  and  the other to  (A,L) with payoffs (4,0), the procedure is not well defined: the output of a well-defined procedure should be unique. 

**Definition 1.8 (IDWDS).** In order to avoid the problem illustrated above, the IDWDS procedure is defined as follows: _at every step identify, for every player, all the strategies that are weakly (or strictly) dominated and then delete all such strategies in that step_ . If the output of the IDWDS procedure is a single strategy profile then we call that strategy profile the _iterated weak dominant-strategy equilibrium_ (otherwise we just use the expression ‘output of the IDWDS procedure’). 

For example, the IDWDS procedure when applied to the game of Figure 1.11 leads to the following output: 

|A<br>T<br>Player<br>1|L<br>R<br>Player 2|L<br>R<br>Player 2|
|---|---|---|
||**4  ,0**|**0  ,0**|
||**3  ,2**|**2  ,2**|



**31** 

GAME THEORY – Giacomo Bonanno 

Hence the game of Figure 1.11 does not have an iterated weak dominant-strategy equilibrium. 

The interpretation of the output of the IDWDS procedure is not as simple as that of the IDSDS procedure: certainly common belief of rationality is not sufficient. In order to delete weakly dominated strategies one needs to appeal not only to rationality but also to some notion of caution: a player should not completely rule out any of her opponents’ strategies. However, this notion of caution is in direct conflict with the process of deletion of strategies. In this book we shall not address the issue of how to justify the IDWDS procedure. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 1.E.5 of Appendix 1.E at the end of this chapter. 

## **1.6. Nash equilibrium** 

Games where either the IDSDS procedure or the IDWDS procedure leads to a unique strategy profile are not very common. How can one then “solve” games that are not solved by either procedure? The notion of Nash equilibrium offers a more general alternative. We first define Nash equilibrium for a two-player game. 

**Definition 1.9.** Given an ordinal game in strategic form with two players, a * * * strategy profile _s_ = ( _s_ 1 , _s_ 2 ) ∈ _S_ 1 × _S_ 2 is a Nash equilibrium if the following two conditions are satisfied: 

**==> picture [403 x 70] intentionally omitted <==**

**32** 

GAME THEORY – Giacomo Bonanno 

For example, in the game of Figure 1.12 there are two Nash equilibria: ( _T,L_ ) and ( _B,C_ ). 

|**Player**<br>_T_<br>**1**<br>_M_<br>_B_|_L_|**Player**<br>_C_|**2**<br>_R_|
|---|---|---|---|
||**3,  2**|**0,  0**|**1,  1**|
||**3,  0**|**1,  5**|**4,  4**|
||**1,  0**|**2,  3**|**3,  0**|



**Figure 1.12** 

There are several possible interpretations of this definition. 

* **‘No regret’ interpretation** : _s_ is a Nash equilibrium if there is no player who, after observing the opponent’s choice, regrets his own choice (in the sense that he could have done better with a different strategy of his, given the observed strategy of the opponent). 

**‘Self-enforcing agreement’ interpretation** : imagine that the players are able to communicate before playing the game and reach a non-binding agreement * expressed as a strategy profile _s_ ; then no player will have an incentive to deviate from the agreement, if she believes that the other player will follow the agreement, * if and only if _s_ is a Nash equilibrium. 

**‘Viable recommendation’ interpretation** : imagine that a third party makes a public recommendation to each player on what strategy to play; then no player will have an incentive to deviate from the recommendation, if she believes that the other players will follow the recommendation, if and only if the recommended strategy profile is a Nash equilibrium. 

**‘Transparency of reason’ interpretation** : if players are all “equally rational” and Player 2 reaches the conclusion that she should play _y_ , then Player 1 must be able to duplicate Player 2’s reasoning process and come to the same conclusion; it follows that Player 1’s choice of strategy is not rational unless it is a strategy _x_ that is optimal against _y_ . A similar argument applies to Player 2’s choice of strategy ( _y_ must be optimal against _x_ ) and thus ( _x,y_ ) is a Nash equilibrium. 

It is clear that all of the above interpretations are mere rewording of the formal definition of Nash equilibrium in terms of the inequalities of Definition 1.9. 

**33** 

GAME THEORY – Giacomo Bonanno 

The generalization of Definition 1.9 to games with more than two players is straightforward. 

**Definition 1.10.** Given an ordinal game in strategic form with _n_ players, a strategy * profile _s_ ∈ _S_ is a Nash equilibrium if the following inequalities are satisfied: 

**==> picture [320 x 14] intentionally omitted <==**

The reader should convince himself/herself that a (weak or strict) dominant strategy equilibrium is a Nash equilibrium and the same is true of a (weak or strict) iterated dominant-strategy equilibrium. 

**Definition 1.11.** Consider an ordinal game in strategic form, a Player _i_ and a strategy profile _s_ − _i_ ∈ _S_ − _i_ of the players other than _i_ . A strategy _si_ ∈ _Si_ of Player _i_ is a _best reply (or best response) to s_ − _i_ if π _i_ ( _si_ , _s_ − _i_ ) ≥ π _i_ ( _si_ ′, _s_ − _i_ ) for every _si_ ′∈ _Si_ . 

For example, in the game of Figure 1.12, reproduced below, for Player 1 there are two best replies to _L_ , namely _M_ and _T_ , while the unique best reply to _C_ is _B_ and the unique best reply to _R_ is _M_ ; for Player 2 the best reply to _T_ is _L_ , the best reply to _M_ is _C_ and the best reply to _B_ is _C_ . 

**==> picture [234 x 113] intentionally omitted <==**

**Remark 1.6.** Using the notion of best reply, an alternative definition of Nash equilibrium is as follows: _s_ ∈ _S_ is a Nash equilibrium if and only if, for every Player _i_ , _si_ ∈ _Si_ is a best reply to _s_ − _i_ ∈ _S_ − _i_ . 

A quick way to find the Nash equilibria of a two-player game is as follows: in each column of the table underline the largest payoff of Player 1 in that column (if there are several instances, underline them all) and in each row underline the largest payoff of Player 2 in that row; if a cell has both payoffs underlined then the corresponding strategy profile is a Nash equilibrium. Underlining of the maximum payoff of Player 1 in a given column identifies the best reply of Player 1 to the strategy of Player 2 that labels that column and similarly for Player 2. This 

**34** 

GAME THEORY – Giacomo Bonanno 

procedure is illustrated in Figure 1.13, where there is a unique Nash equilibrium, namely ( _B,E_ ). 

|_A_<br>**Player**<br>_B_<br>**1**<br>_C_<br>_D_|_E_|**Player**<br>_F_|**2**<br>_G_|_H_|
|---|---|---|---|---|
||**4 ,0**|**3 ,2**|**2 , 3**|**4 ,1**|
||**4 ,  2**|**2 ,1**|**1 , 2**|**0 , 2**|
||**3 , 6**|**5 ,5**|**3 ,1**|**5 ,0**|
||**2 , 3**|**3 ,2**|**1 ,2**|**3 , 3**|



**Figure 1.13** 

Exercise 1.2 in Appendix 1.E explains how to represent a three-player game by means of a set of tables. In a three-player game the procedure for finding the Nash equilibria is the same, with the necessary adaptation for Player 3: in each cell underline the payoff of Player 3 if and only if her payoff is the largest of all her payoffs in the same cell across different tables. This is illustrated in Figure 1.14, where there is a unique Nash equilibrium, namely ( _B,R,W_ ). 

|<br>**Player**<br>_T_<br>**1**<br>_B_|**Player 2**<br> <br>_L_<br>_R_<br>**0  ,0  , 0**<br>**2  , 8  , 6**<br>_T_<br>**5  ,3  , 2**<br>**3  , 4  , 2**<br>_B_|**Player 2**<br> <br>_L_<br>_R_<br>**0  ,0  , 0**<br>**2  , 8  , 6**<br>_T_<br>**5  ,3  , 2**<br>**3  , 4  , 2**<br>_B_|**Player 2**<br>_L_<br>_R_|**Player 2**<br>_L_<br>_R_|
|---|---|---|---|---|
||**0  ,0  , 0**|**2  , 8  , 6**|**0  ,0  , 0**|**1  , 2  ,5**|
||**5  ,3  , 2**|**3  , 4  , 2**|**1  , 6  ,1**|**0  ,0  ,1**|



**Player 3** chooses _W_ 

**Player 3** chooses _E_ 

**Figure 1.14** 

Unfortunately, when the game has too many players or too many strategies and it is thus impossible or impractical to represent it as a set of tables, there is no quick procedure for finding the Nash equilibria: one must simply apply the definition of Nash equilibrium. For example, consider the following game. 

**35** 

GAME THEORY – Giacomo Bonanno 

**Example 1.1.** There are 50 players. A benefactor asks them to simultaneously and secretly write on a piece of paper a request, which must be a multiple of $10 up to a maximum of $100 (thus the possible strategies of each player are $10, $20, …, $90, $100). He will then proceed as follows: if not more than 10% of the players ask for $100 then he will grant every player’s request, otherwise every player will get nothing. Assume that every player is selfish and greedy (only cares about how much money she gets and prefers more money to less). What are the Nash equilibria of this game? There are several: 

- every strategy profile where 7 or more players request $100 is a Nash equilibrium (everybody gets nothing and no player can get a positive amount by unilaterally changing her request, since there will still be more than 10% requesting $100; on the other hand, convince yourself that a strategy profile where exactly 6 players request $100 is not a Nash equilibrium), 

- every strategy profile where exactly 5 players request $100 and the remaining players request $90 is a Nash equilibrium. 

Any other strategy profile is not a Nash equilibrium: (1) if fewer than 5 players request $100, then a player who requested less than $100 can increase her payoff by switching to a request of $100, (2) if exactly 5 players request $100 and among the remaining players there is one who is not requesting $90, then that player can increase her payoff by increasing her request to $90. 

We conclude this section by noting that, since so far we have restricted attention to ordinal games, there is no guarantee that an arbitrary game will have at least one Nash equilibrium. An example of a game that has no Nash equilibria is the _Matching Penny_ game. This is a simultaneous two-player game where each player has a coin and decides whether to show the Heads face or the Tails face. If both choose _H_ or both choose _T_ then Player 1 wins, otherwise Player 2 wins. Each player strictly prefers the outcome where she herself wins to the alternative outcome. The game is illustrated in Figure 1.15. 

**Player 2** 

||**Player 2**|**Player 2**|
|---|---|---|
|_H_<br>_T_<br>**Player 1**|_H_<br>_T_||
||**1**<br>**0**|**0**<br>**1**|
||**0**<br>**1**|**1**<br>**0**|



**Figure 1.15** 

**36** 

GAME THEORY – Giacomo Bonanno 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 1.E.6 of Appendix 1.E at the end of this chapter. 

## **1.7. Games with infinite strategy sets** 

Games where the strategy set of one or more players is infinite cannot be represented using a table or set of tables. However, all the concepts introduced in this chapter can still be applied. In this section we will focus on the notion of Nash equilibrium. We start with an example. 

**Example 1.2.** There are two players. Each player has to write down a real number (not necessarily an integer) greater than or equal to 1; thus the strategy sets are _S_ 1 = _S_ 2 = [1, ∞) . Payoffs are as follows (π1 is the payoff of Player 1, π2 the payoff of Player 2, _x_ is the number written by Player 1 and _y_ the number written by Player 2): 

**==> picture [308 x 33] intentionally omitted <==**

What are the Nash equilibria of this game? 

There is only one Nash equilibrium, namely (1,1) with payoffs (0,0). First of all, we must show that (1,1) is indeed a Nash equilibrium.  If Player switched to some _x_ > 1 then her payoff would remain 0 and the same is true for Player 2 if he unilaterally switched to some _y_ > 1: π1[(] _x_[,1)] = 0 , for all _x_ ∈[1, ∞) and π2[(1,] _y_[)] = 0 , for all _y_ ∈[1, ∞) . Now we show that no other pair ( _x,y_ ) is a Nash equilibrium. Consider first an arbitrary pair ( _x,y_ ) with _x_ = _y_ > 1. Then π1(x,y) = 0, but if Player 1 switched to an _x_ ˆ  strictly between 1 and _x_ (1 < _x_ ˆ < _x_ ) her payoff would be ˆ π1( _x_[ˆ] , _y_ ) = _x_ −>1 0 (recall that, by hypothesis, _x_ = _y_ ). Now consider an arbitrary ( _x,y_ ) with _x_ < _y_ . Then π1(x,y) = _x_ − 1 , but if Player 1 switched to an _x_ ˆ  strictly ˆ ˆ between _x_ and _y_ ( _x_ < _x_ < _y_ ) her payoff would be π1( _x_[ˆ] , _y_ ) = _x_ −>1 _x_ −1. The argument for ruling out pairs  ( _x,y_ ) with _y_ < _x_ is similar. 

Note the interesting fact that, for Player 1, _x_ = 1 is a weakly dominated strategy: indeed it is weakly dominated by _any_ other strategy: _x_ = 1 guarantees a payoff of 0 for Player 1, while any _x_ ˆ > 1 would yield a positive payoff to Player 1 in some cases (against any _y_ > _x_ ˆ ) and 0 in the remaining cases.  The same is true for Player 2. Thus in this game there is _a unique Nash equilibrium where the strategy of each player is weakly dominated_ ! 

**37** 

GAME THEORY – Giacomo Bonanno 

[Note: the rest of this section makes use of calculus. The reader who is not familiar with calculus should skip this part.] 

We conclude this section with an example based on the analysis of competition among firms proposed by Augustine Cournot in a book published in 1838. In fact, Cournot is the one who invented what we now call Nash equilibrium, although his analysis was restricted to a small class of games. Consider _n_ ≥ 2 firms which produce an identical product. Let _[q] i_[ be the quantity produced by Firm ] _[i]_[ (] _[i ]_[=1,…,] _[n]_[). For ] Firm _i_ the cost of producing _[q] i_[ units of output is ] _c qi i_ , where _[c] i_[ is a positive ] constant. For simplicity we will restrict attention to the case of two firms ( _n_ = 2) and identical cost functions: _c_ 1 = _c_ 2 = _c_ . Let _Q_ be total industry output, that is, _Q_ = _q_ 1 + _q_ 2 . The price at which each firm can sell each unit of output is given by the inverse demand function _P_ = _a_ − _bQ_ where _a_ and _b_ are positive constants. Cournot assumed that each firm was only interested in its own profit and preferred higher profit to lower profit (that is, each firm is “selfish and greedy”). The profit function of Firm 1 is given by 

π1( _q_ 1, _q_ 2 ) = _Pq_ 1 − _cq_ 1 = [ _a_ − _b_ ( _q_ 1 + _q_ 2 )] _q_ 1 − _cq_ 1 = ( _a_ − _c_ ) _q_ 1 − _b_ ( _q_ 1)2 − _bq q_ 1 2 . Similarly, the profit function of Firm 2 is given by 

**==> picture [175 x 14] intentionally omitted <==**

Cournot defined an equilibrium as a pair ( _q_ 1 , _q_ 2 ) such that 

**==> picture [252 x 60] intentionally omitted <==**

Of course, this is the same as saying that ( _q_ 1 , _q_ 2 ) is a Nash equilibrium of the game where the players are the two firms, the strategy sets are _S_ 1 = _S_ 2 = [0, ∞) and the payoff functions are the profit functions. How do we find a Nash equilibrium? First of all, note that the profit functions are differentiable. Secondly note that (♣) says that, having fixed the value of _q_ 2 at _q_ 2 ,  the function π1 ( _q_ 1, _q_ 2 ) viewed as a function of _[q]_ 1[  alone is maximized at the point ] _q_ 1 = _q_ 1 . A necessary condition for this (if _q_ 1 > 0 ) is that the derivative of this function be zero at the point _q_ 1 = _q_ 1 , that is, it must be that ∂π1 ( _q_ 1 , _q_ 2 ) = 0. This condition is also sufficient since the ∂ _q_ 1 

**38** 

GAME THEORY – Giacomo Bonanno 

2 second derivative of this function is always negative ( ∂ π21 ( _q_ 1 , _q_ 2 ) = −2 _b_ for every ∂ _q_ 1 ( _q_ 1, _q_ 2 ) ). Similarly, by (♦) , it must be that ∂π2 ( _q_ 1 , _q_ 2 ) = 0. Thus the Nash ∂ _q_ 2 equilibrium is found by solving the system of two equations  _a_ −− _c_ 2 _bq_ 1 − _bq_ 2 = 0 _a_ − _c_ . The solution is _q_ 1 = _q_ 2 = . The corresponding price is −− _a c_ 2 _bq_ 2 − _bq_ 1 = 0 3 _b P_ = _a_ − _b_  2 _a_ − _c_  = _a_ + 2 _c_ and the corresponding profits are  3 _b_  3 π1( _a_ 3− _bc_ , _a_ 3− _bc_ ) = π2 ( _a_ 3− _bc_ , _a_ 3− _bc_ ) = ( _a_ 9− _bc_ )2 . For example, if _a_ = 25, _b_ = 2, _c_ = 1 then the 

Nash equilibrium is given by (4,4) with corresponding profits of 32 for each firm. The analysis can easily be extended to the case of more than two firms. The reader who is interested in further exploring the topic of competition among firms can consult any textbook on Industrial Organization. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 1.E.7 of Appendix 1.E at the end of this chapter. 

**39** 

GAME THEORY – Giacomo Bonanno 

## **Appendix 1.A: Proofs of theorems** 

**Theorem 1.1 [Vickrey, 1961].** In a second-price auction, if Player _i_ is selfish and greedy then it is a weakly dominant strategy for Player _i_ to bid her true value, that is, to choose _bi_ = _vi_ . 

**Proof.** In order to make the notation simpler and the argument more transparent, we give the proof for the case where _n_ = 2. We shall prove that bidding _[v]_ 1[ is a ] weakly dominant strategy for Player 1 (the proof for Player 2 is similar). Assume that Player 1 is selfish and greedy. Then we can take her payoff function to be as follows: π1( _b_ 1, _b_ 2 ) =  _v_ 1 − _b_ 2 if _b_ 1 ≥ _b_ 2 . We need to show that, whatever bid  0 if _b_ 1 < _b_ 2 Player 2 submits, Player 1 cannot get a higher payoff by submitting a bid different from _[v]_ 1[. Two cases are possible (recall that ] _[b]_ 2[ denotes the actual bid of Player 2, ] which is unknown to Player 1). 

**Case 1** : b2 ≤ v1. In this case, bidding _[v]_ 1[ makes Player 1 the winner and his payoff is ] _v_ 1 − _b_ 2 ≥ 0 .  Consider a different bid _[b]_ 1[. If ] _b_ 1 ≥ _b_ 2 then Player 1 is still the winner and his payoff is still _v_ 1 − _b_ 2 ≥ 0 . Thus such a bid is as good as (hence not better than) _[v]_ 1[. If  ] _b_ 1 < _b_ 2 then the winner is Player 2 and Player 1 gets a payoff of 0. Thus such a bid is also not better than _[v]_ 1[. ] **Case 2** : b2 > v1. In this case, bidding _[v]_ 1[ makes Player 2 the winner and thus Player ] 1 gets a payoff of 0. Any other bid _b_ 1 < _b_ 2 gives the same outcome and payoff. On the other hand, any bid _b_ 1 ≥ _b_ 2 makes Player 1 the winner, giving him a payoff of _v_ 1 − _b_ 2 < 0 , thus making Player 1 worse off than with a bid of _[v]_ 1[. ][�] 

**Theorem 1.2 [Clarke, 1971].** In the pivotal mechanism (under the assumed preferences) truthful revelation (that is,  stating _wi_ = _vi_ ) is a weakly dominant strategy for every Player _i_ . 

**Proof** _._ Consider an individual _i_ and possible statements _wj_ for _j_ ≠ _i_ . Several cases are possible. 

**40** 

GAME THEORY – Giacomo Bonanno 

**==> picture [345 x 176] intentionally omitted <==**

  Individual _i_ cannot gain by lying if and only if _mi_ + _vi_ − _ci_ ≥ _mi_ − ∑ _wj_ −∑ _c j_  ,  _j_ ≠ _i j_ ≠ _i_  

**==> picture [333 x 167] intentionally omitted <==**

**==> picture [315 x 40] intentionally omitted <==**

**==> picture [389 x 62] intentionally omitted <==**

**41** 

GAME THEORY – Giacomo Bonanno 

**==> picture [381 x 195] intentionally omitted <==**

**==> picture [394 x 316] intentionally omitted <==**

**==> picture [397 x 35] intentionally omitted <==**

**==> picture [257 x 24] intentionally omitted <==**

Since we have covered all the possible cases, the proof is complete.  � 

**42** 

GAME THEORY – Giacomo Bonanno 

## **Appendix 1.E: Exercises** 

## **1.E.1. Exercises for Section 1.1: Game frames and games** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 1.1** . Antonia and Bob cannot decide where to go to dinner. Antonia proposes the following procedure: she will write on a piece of paper either the number 2 or the number 4 or the number 6, while Bob will write on his piece of paper either the number 1 or 3 or 5. They will write their numbers secretly and independently. They then will show each other what they wrote and choose a restaurant according to the following rule: if the sum of the two numbers is 5 or less, they will go to a Mexican restaurant, if the sum is 7 they will go to an Italian restaurant and if the number is 9 or more they will go to a Japanese restaurant. 

- **(a)** Let Antonia be Player 1 and Bob Player 2. Represent this situation as a game frame, first by writing out each element of the quadruple of Definition 1.1 and then by using a table (label the rows with Antonia’s strategies and the columns with Bob’s strategies, so that we can think of Antonia as choosing the row and Bob as choosing the column). 

- **(b)** Suppose that Antonia and Bob have the following preferences (where _M_ stands for ‘Mexican’, _I_ for ‘Italian’ and _J_ for ‘Japanese). For Antonia: _M_ ≻ _Antonia I_ ≻ _Antonia J_ ; for Bob: _I_ ≻ _Bob M_ ≻ _Bob J_ . Using utility function with 

- values 1, 2 and 3 represent the corresponding reduced-form game as a table. 

**Exercise 1.2** . Consider the following two-player game-frame where each player is given a set of cards and each card has a number on it. The players are Antonia (Player 1) and Bob (Player 2). Antonia’s cards have the following numbers (one number on each card):  2, 4 and 6, whereas Bob’s cards are marked 0, 1 and 2 (thus different numbers from the previous exercise). Antonia chooses one of her own cards and Bob chooses one of his own cards: this is done without knowing the other player’s choice. The outcome depends on the sum of the points of the chosen cards, as follows. If the sum of the points on the two chosen cards is greater than or equal to 5, Antonia gets $10 minus that sum; otherwise (that is, if the sum is less than 5) she gets nothing; furthermore, if the sum of points is an odd number, Bob gets as many dollars as that sum; if the sum of points turns out to be an even number and is less than or equal to 6, Bob gets $2; otherwise he gets nothing. 

- **(a)** Represent the game-frame described above by means of a table. As in the previous exercise, assign the rows to Antonia and the columns to Bob. 

- **(b)** Using the game-frame of part (a) obtain a reduced-form game by adding the information that each player is selfish and greedy. This means that each player only cares about how much money he/she gets and prefers more money to less. 

**43** 

GAME THEORY – Giacomo Bonanno 

**Exercise 1.3** . Alice (Player 1), Bob (Player 2), and Charlie (Player 3) play the following simultaneous game. They are sitting in different rooms facing a keyboard with only one key and each has to decide whether or not to press the key. Alice wins if the number of people who press the key is odd (that is, all three of them or only Alice or only Bob or only Charlie) , Bob wins if exactly two people (he may be one of them) press the key and Charlie wins if nobody presses the key. 

- **(a)** Represent this situation as a game-frame. Note that we can represent a threeplayer game with a _set of tables_ : Player 1 chooses the row, Player 2 chooses the column and Player 3 chooses the table (that is, we label the rows with Player 1’s strategies, the columns with Player 2’s strategies and the tables with Player 3’s strategies). 

- **(b)** Using the game-frame of part (a) obtain a reduced-form game by adding the information that each player prefers winning to not winning and is indifferent between any two outcomes where he/she does not win. For each player use a utility function with values from the set {0,1}. 

- **(c)** Using the game-frame of part (a) obtain a reduced-form game by adding the information that (1) each player prefers winning to not winning,  (2) Alice is indifferent between any two outcomes where she does not win, (3)  conditional on not winning, Bob prefers if Charlie wins rather than Alice, (4)  conditional on not winning, Charlie prefers if Bob wins rather than Alice. For each player use a utility function with values from the set {0,1,2}. 

## **1.E.2. Exercises for Section 1.2: Strict/weak dominance** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 1.4** . There are two players. Each player is given an unmarked envelope and asked to put in it either nothing or $300 of his own money or $600 of his own money. A referee collects the envelopes, opens them, gathers all the money, then adds 50% of that amount (using his own money) and divides the total into two equal parts which he then distributes to the players. 

- **(a)** Represent this game frame with two alternative tables: the first table showing in each cell the amount of money distributed to Player 1 and the amount of money distributed to Player 2, the second table showing the change in wealth of each player (money received minus contribution). 

- **(b)** Suppose that Player 1 has some animosity towards the referee and ranks the outcomes in terms of how much money the referee loses (the more, the better), while Player 2 is selfish and greedy and ranks the outcomes in terms of her own net gain. Represent the corresponding game using a table. 

- **(c)** Is there a strict dominant-strategy equilibrium? 

**44** 

GAME THEORY – Giacomo Bonanno 

**Exercise 1.5** . **(a)** For the game of Part (b) of Exercise 1.1 determine, for each player, whether the player has _strictly_ dominated strategies. 

**(b)** For the game of Part (b) of Exercise 1.1 determine, for each player, whether the player has _weakly_ dominated strategies. 

**Exercise 1.6** . There are three players. Each player is given an unmarked envelope and asked to put in it either nothing or $3 of his own money or $6 of his own money. A referee collects the envelopes, opens them, gathers all the money and then doubles the amount (using his own money) and divides the total into three equal parts which he then distributes to the players. For example, if Players 1 and 2 put nothing and Player 3 puts $6, then the referee adds another $6 so that the total becomes $12, divides this sum into three equal parts and gives $4 to each player. Each player is selfish and greedy, in the sense that he ranks the outcomes exclusively in terms of his net change in wealth (what he gets from the referee minus what he contributed). 

- **(a)** Represent this game by means of a set of tables. (Do not treat the referee as a player.) 

- **(b)** For each player and each pair of strategies determine if one of the two dominates the other and specify if it is weak or strict dominance. 

- **(c)** Is there a strict dominant-strategy equilibrium? 

## **1.E.3. Exercises for Section 1.3: Second price auction** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 1.7** . For the second-price auction partially illustrated in Table 1.9, complete the representation by adding the payoffs of Player 2, assuming that Player 2 assigns a value of $50M to the field and, like Player 1, ranks the outcomes in terms of the net gain from the oil field (defined as profits minus the price paid, if Player 2 wins, and zero otherwise). 

**Exercise 1.8** . Consider the following “third-price” auction. There are _n_ ≥ 3 bidders. A single object is auctioned and Player _i_ values the object $ _vi_ , with _vi_ > 0. The bids are simultaneous and secret. The utility of Player _i_ is: 0 if she does not win and ( _[v] i_ − _p_ ) if she wins and pays $ _p_ . Every non-negative number is an admissible bid. Let[ denote the bid of Player ] _[i. ]_[The winner is the highest bidder. In case of ties ] _[b] i_ the bidder with the lowest index among those who submitted the highest bid wins (e.g. if the highest bid is $120 and it is submitted by players 6, 12 and 15, then the winner is Player 6). The losers don’t get anything and don’t pay anything. The winner gets the object and pays the **third** highest bid, which is defined as follows. Let _i_ be the winner and fix a Player _j_ such that _b j_ = max({ _b_ 1,..., _bn_ }\{ _bi_ }) [if max({ _b_ 1,..., _bn_ }\{ _bi_ }) contains more than one element, then we pick _one_ of them]. 

**45** 

GAME THEORY – Giacomo Bonanno 

Then the third price is defined as max({ _b_ 1,..., _bn_ }\{ _bi_ , _b j_ }) . For example, if _n_ = 3 and the bids are _b_ 1 = 30 , _b_ 2 = 40 and _b_ 3 = 40 then the winner is Player 2 and she pays $30; if _b_ 1 = _b_ 2 = _b_ 3 = 50 then the winner is Player 1 and she pays $50. 

For simplicity, let us restrict attention to the case where _n_ = 3 and _v_ 1 > _v_ 2 > _v_ 3 > 0 . Does Player 1 have a weakly dominant strategy in this auction? 

## **1.E.4. Exercises for Section 1.4: The pivotal mechanism** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 1.9** . The pivotal mechanism is used to decide whether a new park should be built. There are 5 individuals. According to the proposed project, the cost of the park would be allocated as follows: 

|individual|1|2|3|4|5|
|---|---|---|---|---|---|
|share of cost|c1= $30|c2= $25|c3= $25|c4= $15|c5= $5|



For every individual _i_ = 1, .., 5, let v _i_ be the perceived gross benefit (if positive; perceived gross loss, if negative) from having the park built. The v _i_ ’s are as follows: 

|individual|1|2|3|4|5|
|---|---|---|---|---|---|
|gross benefit|v1= $60|v2= $15|v3 = $55|v4 = $−25|v5 = $−20|



(Thus the **net** benefit (loss) to individual _i_ is  v _i_ − c _i._ ). Individual _i_ has the following utility of wealth function (where _mi_ denotes the wealth of individual _i_ ): 

**==> picture [216 x 34] intentionally omitted <==**

(Let _mi_ be the initial endowment of money of individual _i_ and assume that _mi_ is large enough that it exceeds c _i_ plus any tax that the individual might have to pay.) 

**(a)** What is the Pareto-efficient decision: to build the park or not? 

Assume that the pivotal mechanism is used, so that each individual _i_ is asked to state a number _wi_ which is going to be interpreted as the **gross** benefit to individual _i_ from carrying out the project. The are no restrictions on the number _wi_ : it can be positive, negative or zero. Suppose that the individuals make the following announcements: 

**46** 

GAME THEORY – Giacomo Bonanno 

|individual|1|2|3|4|5|
|---|---|---|---|---|---|
|stated benefit|w1=<br>$70|w2= $10|w3= $65|w4=  $−30|w5= $5|



- **(b)** Would the park be built based on the above announcements? 

- **(c)** Using the above announcements and the rules of the pivotal mechanism, fill in the following table: 

|individual|1|2|3|4|5|
|---|---|---|---|---|---|
|Pivotal?||||||
|Tax||||||



- **(d)** As you know, in the pivotal mechanism each individual has a dominant strategy. If all the individuals played their dominant strategies, would the park be built? 

- **(e)** Assuming that all the individuals play their dominant strategies, find out who is pivotal and what tax (if any) each individual has to pay? 

- **(f)** Show that if every other individual reports his/her true benefit, then it is best for Individual 1 to also report his/her true benefit. 

## **1.E.5. Exercises for Section 1.5: Iterated deletion procedures** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 1.10** . **(a)** Apply the IDSDS procedure (Iterated Deletion of Strictly Dominated Strategies) to the game of Part (b) of Exercise 1.1. 

**(b)** Apply the IDWDS procedure (Iterated Deletion of Weakly Dominated Strategies) to the game of Part (b) of Exercise 1.1. 

**47** 

GAME THEORY – Giacomo Bonanno 

**Exercise 1.11** . Apply the IDSDS procedure to the following game. Is there a strict iterated dominant-strategy equilibrium? 

|**Player**<br>_a_<br>**1**<br>_b_<br>_c_|**Player**<br>_d_|**2**<br>_e_|_f_|
|---|---|---|---|
||**8  ,  6**|**0  ,  9**|**3  ,  8**|
||**3  ,  2**|**2  ,  1**|**4  ,  3**|
||**2  ,  8**|**1  ,  5**|**3  ,  1**|



**Exercise 1.12** . Consider the following game. There is a club with three members: Ann, Bob and Carla. They have to choose which of the three is going to be president next year. Currently, Ann is the president. Each member is both a candidate and a voter. Voting is as follows: each member votes for one candidate (voting for oneself is allowed); if two or more people vote for the same candidate then that person is chosen as the next president; if there is complete disagreement, in the sense that there is exactly one vote for each candidate, then the person for whom Ann voted is selected as the next president. 

- **(a)** Represent this voting procedure as a game frame, indicating inside each cell of each table which candidate is elected. 

- **(b)** Assume that the players’ preferences are as follows: _Ann_ ≻ _Ann Carla_ ≻ _Ann Bob_ , _Carla_ ≻ _Bob Bob_ ≻ _Bob Ann_ , _Bob_ ≻ _Carla Ann_ ≻ _Carla Carla_ . Using utility values 0, 1 and 2, convert the game frame into a game. 

- **(c)** Apply the IDWDS to the game of part (b). Is there an iterated weak dominantstrategy equilibrium? 

- **(d)** Does the extra power given to Ann (in the form of tie-breaking in case of complete disagreement) benefit Ann? 

**Exercise 1.13** . Consider the following game: 

|**_a_**<br>Player 1<br>**_b_**<br>**_c_**|Player 2<br>**_D_**<br>**_E_**<br>**_F_**|Player 2<br>**_D_**<br>**_E_**<br>**_F_**|Player 2<br>**_D_**<br>**_E_**<br>**_F_**|
|---|---|---|---|
||**2**<br>**3**|**2**<br>**2**|**3**<br>**1**|
||**2**<br>**0**|**3**<br>**1**|**1**<br>**0**|
||**1**<br>**4**|**2**<br>**0**|**0**<br>**4**|



- **(a)** Apply the IDSDS procedure to it. Is there an iterated strict dominant-strategy equilibrium? 

- **(b)** Apply the IDWDS procedure to it. Is there an iterated weak dominant-strategy equilibrium? 

**48** 

GAME THEORY – Giacomo Bonanno 

## **1.E.6. Exercises for Section 1.6: Nash equilibrium.** 

The answers to the following exercises are in Appendix S at the end of this chapter. **Exercise 1.14** . Find the Nash equilibria of the game of Exercise 1.2. 

**Exercise 1.15** . Find the Nash equilibria of the games of Exercise 1.3 (b) and (c). 

**Exercise 1.16** . Find the Nash equilibria of the games of Exercise 1.4 (b). 

**Exercise 1.17** . Find the Nash equilibria of the game of Exercise 1.6. 

**Exercise 1.18** . Find the Nash equilibria of the game of Exercise 1.7. 

**Exercise 1.19** . Find one Nash equilibrium of the game of Exercise 1.8 for the case where 

_n_ = 3 and _v_ 1 > _v_ 2 > _v_ 3 > 0 . 

**Exercise 1.20** . Find the Nash equilibria of the game of part (b) of Exercise 1.12. **Exercise 1.21** . Find the Nash equilibria of the game of Exercise 1.13. 

## **1.E.7. Exercises for Section 1.6: Games with infinite strategy sets.** 

**Exercise 1.22** . Consider a simultaneous _n_ -player game where each player _i_ chooses an effort level _ai_ ∈ [0,1]. The payoff to player _i_ is given by π _i_ ( _a_ 1,..., _an_ ) = 4min{ _a_ 1,..., _an_ }− 2 _ai_ (efforts are complementary and each player’s cost per unit of effort is 2). 

- **(a)** Find all the Nash equilibria and prove that they are indeed Nash equilibria. 

- **(b)** Are any of the Nash equilibria Pareto efficient? 

- **(c)** Find a Nash equilibrium where each player gets a payoff of 1. 

**49** 

GAME THEORY – Giacomo Bonanno 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

**Exercise 1.23** : **Challenging Question** . The Mondevil Corporation operates a chemical plant, which is located on the banks of the Sacramento river. Downstream from the chemical plant is a group of fisheries. The Mondevil plant emits byproducts that pollute the river, causing harm to the fisheries. The profit Mondevil obtains from operating the chemical plant is $Π > 0 _._ The harm inflicted on the fisheries due to water pollution is equal to $ _L_ > 0 of lost profit [without pollution the fisheries’ profit is $ _A,_ while with pollution it is $( _A_ − _L_ )]. Suppose that the fisheries collectively sue the Mondevil Corporation. It is easily verified in court that Mondevil's plant pollutes the river. However, the values of Π and _L_ cannot be verified by the court, although they are commonly known to the litigants. Suppose that the court requires the Mondevil attorney (Player 1) and the fisheries’ attorney (Player 2) to play the following litigation game. Player 1 is asked to announce a number _x_ ≥ 0, which the court interprets as a claim about the plant’s profits. Player 2 is asked to announce a number _y_ ≥ 0, which the court interprets as the fisheries' claim about their profit _loss_ . The announcements are made simultaneously and independently. Then the court uses _Posner's nuisance rule_ to make its decision (R. Posner, _Economic analysis of Law_ , 9th edition, 1997). According to the rule, if _y_ > _x_ , then Mondevil must shut down its chemical plant. If _x_ ≥ _y_ , then the court allows Mondevil to operate the plant, but the court also requires Mondevil to pay the fisheries the amount _y_ . Note that the court cannot force the attorneys to tell the truth: in fact, it would not be able to tell whether or not the lawyers were reporting truthfully. Assume that the attorneys want to maximize the payoff (profits) of their clients. 

- **(a)** Represent this situation as a normal-form game by describing the strategy set of each player and the payoff functions. 

- **(b)** Is it a dominant strategy for the Mondevil  attorney to make a truthful announcement (i.e. to choose _x_ = Π )? [Prove your claim.] 

- **(c)** Is it a dominant strategy for the fisheries’ attorney to make a truthful announcement (i.e. to choose _y_ = _L_ )? [Prove your claim.] 

- **(d)** For the case where Π  > _L_ (recall that Πand _L_ denote the _true_ amounts), find **all** the Nash equilibria of the litigation game. [Prove that what you claim to be Nash equilibria are indeed Nash equilibria and that there are no other Nash equilibria.] 

- **(e)** For the case where Π  < _L_ (recall that Πand _L_ denote the _true_ amounts), find **all** the Nash equilibria of the litigation game. [Prove that what you claim to be Nash equilibria are indeed Nash equilibria and that there are no other Nash equilibria.] 

- **(f)** Does the court rule give rise to a Pareto efficient outcome? [Assume that the players end up playing a Nash equilibrium.] 

**50** 

GAME THEORY – Giacomo Bonanno 

## **Appendix 1.S: Solutions to exercises** 

**Exercise 1.1** . **(a)** _I_ = {1,2} **,** _S_ 1 = {2,4,6}, _S_ 2 = {1,3,5} **,** _O_ = { _M_ , _I_ , _J_ }(where _M_ stands for ‘Mexican’, _I_ for ‘Italian’ and _J_ for ‘Japanese); the set of strategy profiles is _S_ = {(2,1),(2,3),(2,5),(4,1),(4,3),(4,5),(6,1),(6,3),(6,5)} **;** the outcome function is _f_ (2,1) = _f_ (2,3) = _f_ (4,1) = _M_ , _f_ (2,5) = _f_ (4,3) = _f_ (6,1) = _I_ and _f_ (4,5) = _f_ (6,3) = _f_ (6,5) = _J_ . The representation as a table is as follows: 

Player 2 (Bob) 

||Player 2 (Bob)|Player 2 (Bob)|Player 2 (Bob)|
|---|---|---|---|
|2<br>Player 1<br>(Antonia)<br>4<br>6|1<br>3<br>5|||
||M|M|I|
||M|I|J|
||I|J|J|



**==> picture [394 x 87] intentionally omitted <==**

Player 2 (Bob) 

|**2**<br>**4**<br>**6**<br>Player 1<br>(Antonia)|**1**<br>**3**<br>**5**|**1**<br>**3**<br>**5**|**1**<br>**3**<br>**5**|
|---|---|---|---|
||**3**<br>**2**|**3**<br>**2**|**2**<br>**3**|
||**3**<br>**2**|**2**<br>**3**|**1**<br>**1**|
||**2**<br>**3**|**1**<br>**1**|**1**<br>**1**|



**51** 

GAME THEORY – Giacomo Bonanno 

## **Exercise 1.2** . 

## **(a)** The game-frame is as follows: 

Player  2 (Bob) 

|2<br>4<br>6<br>Player 1<br>(Antonia)|2<br>0<br>1|2<br>0<br>1|2<br>0<br>1|
|---|---|---|---|
||Antonia<br>gets nothing<br>Bob gets $2|Antonia<br>gets nothing<br>Bob gets $3|Antonia<br>gets nothing<br>Bob gets $2|
||Antonia<br>gets nothing<br>Bob gets $2|Antonia<br>gets$5<br>Bob gets $5|Antonia<br>gets$4<br>Bob gets $2|
||Antonia<br>gets $4<br>Bob gets $2|Antonia<br>gets $3<br>Bob gets $7|Antonia<br>gets $2<br>Bob<br>gets nothing|



**(b)** When the outcomes are sums of money and Player _i_ is selfish and greedy then we can take the following as _i_ ’s utility function: _U i_ ($ _x_ ) = _x_ (other utility functions would do too: the only requirement is that the utility of a larger sum of money is larger than the utility of a smaller sum of money). Thus the reduced-form game is as follows: 

**Player  2 (Bob)** 

|**2**<br>**4**<br>**6**<br>**Player 1**<br>**(Antonia)**|**2**<br>**0**<br>**1**|**2**<br>**0**<br>**1**|**2**<br>**0**<br>**1**|
|---|---|---|---|
||**0**<br>**2**|**0**<br>**3**|**0**<br>**2**|
||**0**<br>**2**|**5**<br>**5**|**4**<br>**2**|
||**4**<br>**2**|**3**<br>**7**|**2**<br>**0**|



## **Exercise 1.3** . 

## **(a)** The game-frame is as follows: 

P = Press 

## **Bob** 

||**Bob**|**Bob**|
|---|---|---|
|**P**<br>**Alice**<br>**not P**|**P**<br>**not P**||
||**Alice wins**|**Bob wins**|
||**Bob wins**|**Alice wins**|



**Charlie: P** 

|**P**<br>**Alice**<br>**not P**|**P**<br>**not P**<br>**Bob**|**P**<br>**not P**<br>**Bob**|
|---|---|---|
||**Bob wins**|**Alice wins**|
||**Alice wins**|**Charlie wins**|



**Charlie: not P** 

**52** 

GAME THEORY – Giacomo Bonanno 

## **(b)** The reduced-form game is as follows: 

|P = Press<br>**P**<br>**Alice**<br>**not P**|**P**<br>**not P**<br>**Bob**|**P**<br>**not P**<br>**Bob**|
|---|---|---|
||**1**<br>**0**<br>**0**|**0**<br>**1**<br>**0**|
||**0**<br>**1**<br>**0**|**1**<br>**0**<br>**0**|



**Charlie: P** 

|**P**<br>**Alice**<br>**not P**|**P**<br>**not P**<br>**Bob**|**P**<br>**not P**<br>**Bob**|
|---|---|---|
||**0**<br>**1**<br>**0**|**1**<br>**0**<br>**0**|
||**1**<br>**0**<br>**0**|**0**<br>**0**<br>**1**|



**Charlie: not P** 

**(c)** The reduced-form game is as follows. For Alice we chose 1 and 0 as utilities, but one could also use 2 and 1 or 2 and 0. 

P = Press 

|**P**<br>**Alice**<br>**not P**|**P**<br>**not P**<br>**Bob**|**P**<br>**not P**<br>**Bob**|
|---|---|---|
||**1**<br>**0**<br>**0**|**0**<br>**2**<br>**1**|
||**0**<br>**2**<br>**1**|**1**<br>**0**<br>**0**|



**Charlie: P** 

|**P**<br>**Alice**<br>**not P**|**P**<br>**not P**<br>**Bob**|**P**<br>**not P**<br>**Bob**|
|---|---|---|
||**0**<br>**2**<br>**1**|**1**<br>**0**<br>**0**|
||**1**<br>**0**<br>**0**|**0**<br>**1**<br>**2**|



**Charlie: not P** 

**53** 

GAME THEORY – Giacomo Bonanno 

## **Exercise 1.4** . **(a)** The tables are as follows: 

## **Distributed money** 

|**0**<br>**300**<br>**600**<br>**Player**<br>**1**|**Player  2**<br>**0**<br>**300**<br>**600**|**Player  2**<br>**0**<br>**300**<br>**600**|**Player  2**<br>**0**<br>**300**<br>**600**|
|---|---|---|---|
||**0**<br>**0**|**225**<br>**225**|**450**<br>**450**|
||**225**<br>**225**|**450**<br>**450**|**675**<br>**675**|
||**450**<br>**450**|**675**<br>**675**|**900**<br>**900**|



|**Net amounts**<br>**0**<br>**0**<br>**0**<br>**225**<br>**−75**<br>**450**<br>**−150**<br>**300**<br>**−75**<br>**225**<br>**150**<br>**150**<br>**375**<br>**75**<br>**600**<br>**−150**<br>**450**<br>**75**<br>**375**<br>**300**<br>**300**<br>**0**<br>**300**<br>**600**<br>**Player**<br>**1**<br>**Player  2**|**Net amounts**<br>**0**<br>**0**<br>**0**<br>**225**<br>**−75**<br>**450**<br>**−150**<br>**300**<br>**−75**<br>**225**<br>**150**<br>**150**<br>**375**<br>**75**<br>**600**<br>**−150**<br>**450**<br>**75**<br>**375**<br>**300**<br>**300**<br>**0**<br>**300**<br>**600**<br>**Player**<br>**1**<br>**Player  2**|**Net amounts**<br>**0**<br>**0**<br>**0**<br>**225**<br>**−75**<br>**450**<br>**−150**<br>**300**<br>**−75**<br>**225**<br>**150**<br>**150**<br>**375**<br>**75**<br>**600**<br>**−150**<br>**450**<br>**75**<br>**375**<br>**300**<br>**300**<br>**0**<br>**300**<br>**600**<br>**Player**<br>**1**<br>**Player  2**|**Net amounts**<br>**0**<br>**0**<br>**0**<br>**225**<br>**−75**<br>**450**<br>**−150**<br>**300**<br>**−75**<br>**225**<br>**150**<br>**150**<br>**375**<br>**75**<br>**600**<br>**−150**<br>**450**<br>**75**<br>**375**<br>**300**<br>**300**<br>**0**<br>**300**<br>**600**<br>**Player**<br>**1**<br>**Player  2**|
|---|---|---|---|
||**0**<br>**0**|**225**<br>**−75**|**450**<br>**−150**|
||**−75**<br>**225**|**150**<br>**150**|**375**<br>**75**|
||**−150**<br>**450**|**75**<br>**375**|**300**<br>**300**|



- **(b)** For Player 1 we can take as his payoff the total money lost by the referee and for Player 2 her own net gain: 

|||||**Player  2**|**Player  2**|**Player  2**||
|---|---|---|---|---|---|---|---|
|||**0**||**300**||**600**||
|**Player**<br>**1**|**0**|**0**|**0**|**150**|**−75**|**300**|**−150**|
||**300**|**150**|**225**|**300**|**150**|**450**|**75**|
||**600**|**300**|**450**|**450**|**375**|**600**|**300**|



**(c)** For Player 1 contributing $600 is a strictly dominant strategy and for Player 2 contribution $0 is a strictly dominant strategy. Thus ($600,$0) is the strict dominant-strategy equilibrium. 

**Exercise 1.5** . The game under consideration is the following: 

Player 2 (Bob) 

|**2**<br>**4**<br>**6**<br>Player 1<br>(Antonia)|**1**<br>**3**<br>**5**|**1**<br>**3**<br>**5**|**1**<br>**3**<br>**5**|
|---|---|---|---|
||**3**<br>**2**|**3**<br>**2**|**2**<br>**3**|
||**3**<br>**2**|**2**<br>**3**|**1**<br>**1**|
||**2**<br>**3**|**1**<br>**1**|**1**<br>**1**|



**(a)** For Player 1, 6 is strictly dominated by 2. There is no other strategy which is strictly dominated. Player 2 does not have any strictly dominated strategies. 

**54** 

GAME THEORY – Giacomo Bonanno 

- **(b)** For Player 1, 6 is weakly dominated by 4 (and also by 2, since strict dominance implies weak dominance); 4 is weakly dominated by 2.  Player 2 does not have any weakly dominated strategies. 

## **Exercise 1.6** . **(a)** The game is as follows: 

|**0**<br>**3**<br>**6**<br>**Play**<br>**er**<br>**1**|**0**<br>**0**<br>**0**<br>**2**<br>**−1**<br>**2**<br>**4**<br>**−2**<br>**4**<br>**0**<br>**−1**<br>**2**<br>**2**<br>**1**<br>**1**<br>**4**<br>**3**<br>**0**<br>**6**<br>**3**<br>**−2**<br>**4**<br>**4**<br>**0**<br>**3**<br>**6**<br>**2**<br>**2**<br>**8**<br>**6**<br>**Player 3:  0**<br>**0**<br>**3**<br>**6**<br>**Player   2**|**2**<br>**2**<br>**−1**<br>**4**<br>**1**<br>**1**<br>**6**<br>**0**<br>**3**<br>**0**<br>**1**<br>**4**<br>**1**<br>**3**<br>**3**<br>**3**<br>**5**<br>**2**<br>**5**<br>**3**<br>**0**<br>**6**<br>**3**<br>**2**<br>**5**<br>**5**<br>**4**<br>**4**<br>**7**<br>**6**<br>**Player 3:  3**<br>**3**<br>**6**<br>**0**<br>**Player   2**|**6**<br>**0**<br>**3**<br>**Player   2**|**6**<br>**0**<br>**3**<br>**Player   2**|**6**<br>**0**<br>**3**<br>**Player   2**|
|---|---|---|---|---|---|
||||**4**<br>**4**<br>**−2**|**6**<br>**3**<br>**0**|**8**<br>**2**<br>**2**<br>**7**<br>**4**<br>**4**<br>**6**<br>**6**<br>**6**|
||||**3**<br>**6**<br>**0**|**5**<br>**5**<br>**2**||
||||**2**<br>**8**<br>**2**|**4**<br>**7**<br>**4**||
||||**Player 3:  6**|||



- **(b)** For Player 1, 3 strictly dominates 6, 0 strictly dominates 6, 0 strictly dominates 3 (the same is true for every player). 

- **(c)** The strict dominant-strategy equilibrium is (0,0,0) (everybody contributes 0). 

**Exercise 1.7** .  The game is as follows: 

|$10M<br>**Player**<br>$20M<br>**1**<br>$30M<br>**(value $30M)**<br>$40M<br>$50M|$10M<br>$20M<br>$30M<br>$40M<br>$50M|$10M<br>$20M<br>$30M<br>$40M<br>$50M|$10M<br>$20M<br>$30M<br>$40M<br>$50M|$10M<br>$20M<br>$30M<br>$40M<br>$50M|$10M<br>$20M<br>$30M<br>$40M<br>$50M|
|---|---|---|---|---|---|
||**0, 40**|**0, 40**|**0, 40**|**0, 40**|**0, 40**|
||**20 ,0**|**0 ,30**|**0 ,30**|**0 ,30**|**0 ,30**|
||**20 ,0**|**10 ,0**|**0 ,20**|**0 ,20**|**0 ,20**|
||**20, 0**|**10, 0**|**0,  0**|**0, 10**|**0, 10**|
||**20, 0**|**10, 0**|**0,  0**|**−10, 0**|**0,  0**|



**Exercise 1.8** .  No. Suppose, by contradiction, that _[b]_[ˆ] 1[  is a weakly dominant ] ˆ strategy for Player 1. It cannot be that _b_ 1 > _v_ 1 , because when _b_ 2 = _b_ 3 = _b_[ˆ] 1 Player 1 wins and pays _[b]_[ˆ] 1[ , thereby obtaining a payoff of ] _v_ 1 − _b_[ˆ] 1 < 0 , whereas bidding 0 ˆ would give him a payoff of 0. It cannot be that _b_ 1 = _v_ 1 because when _b_ 2 > _b_[ˆ] 1 and _b_ 3 < _v_ 1 the auction is won by Player 2 and Player 1 gets a payoff of 0, while a bid of Player 1 greater than _[b]_ 2[ would make him the winner with a payoff of ] ˆ _v_ 1 − _b_ 3 > 0 . Similarly, it cannot be that _b_ 1 < _v_ 1 because when _b_ 2 > _b_[ˆ] 1 and _b_ 3 < _v_ 1 then the auction is won by Player 2 and Player 1 gets a payoff of 0, while a bid greater than _[b]_ 2[ would make him the winner with a payoff of ] _v_ 1 − _b_ 3 > 0 . 

**55** 

GAME THEORY – Giacomo Bonanno 

5 5 **Exercise 1.9** . **(a)** Since ∑ _vi_ = 85 < ∑ _ci_ = 100 the Pareto efficient decision is _i_ =1 _i_ =1 not to build the park. 

**==> picture [296 x 29] intentionally omitted <==**

**(c)** Individuals 1 and 3 are pivotal and each of them has to pay a tax of $20. The other individuals are not pivotal and thus are not taxed. 

**(d)** For each individual _i_ it is a dominant strategy to report _[v] i_[ and thus, by part ] (a), the decision will be the Pareto efficient one, namely not to build the park. 

**(e)** When every individual reports truthfully, Individuals 4 and 5 are pivotal and Individual 4 has to pay a tax of $25, while individual 5 has to pay a tax of $10. The others are not pivotal and do not have to pay a tax. 

**(f)** Assume that all the other individuals report truthfully; then if Individual 1 reports truthfully, he is not pivotal, the project is not carried out and his utility is _m_ 1 . Any other _w_ 1 that leads to the same decision (not to build the park) gives him the same utility. If, on the other hand, he chooses a _w_ 1 that leads to a decision to build the park, then Individual 1 will become pivotal and will have to pay a tax of $45 with a utility of _m_ 1 + _v_ 1 − 45 = _m_ 1 + 30 − 45 = _m_ 1 −15 , so that he would be worse off relative to reporting truthfully. 

**Exercise 1.10** .  The game under consideration is the following: 

|**e 1.10**.  The game|under consideration is the following:|under consideration is the following:|under consideration is the following:|
|---|---|---|---|
|**2**<br>**4**<br>**6**<br>Player 1<br>(Antonia)|**1**<br>**3**<br>**5**<br>Player 2 (Bob)|||
||**3**<br>**2**|**3**<br>**2**|**2**<br>**3**|
||**3**<br>**2**|**2**<br>**3**|**1**<br>**1**|
||**2**<br>**3**|**1**<br>**1**|**1**<br>**1**|



- **(a)** The first step of the procedure eliminates 6 for Player 1. After this step the procedure stops and thus the output is 

**56** 

GAME THEORY – Giacomo Bonanno 

Player 2 (Bob) 

||Player 2 (Bob)|Player 2 (Bob)|Player 2 (Bob)|
|---|---|---|---|
|**2**<br>**4**<br>Player 1<br>(Antonia)|**5**<br>**1**<br>**3**|||
||**3**<br>**2**|**3**<br>**2**|**2**<br>**3**|
||**3**<br>**2**|**2**<br>**3**|**1**<br>**1**|



- **(b)** The first step of the procedure eliminates 4 and 6 for Player 1 and nothing for Player 2. The second step of the procedure eliminates 1 and 3 for Player 2. Thus the output is the strategy profile (2,5), which constitutes the iterated weak dominant-strategy equilibrium of this game. 

**Exercise 1.11** .  The game under consideration is 

|**Player**<br>_a_<br>**1**<br>_b_<br>_c_|**Player**<br>_d_|**2**<br>_e_|_f_|
|---|---|---|---|
||**8  ,  6**|**0  ,  9**|**3  ,  8**|
||**3  ,  2**|**2  ,  1**|**4  ,  3**|
||**2  ,  8**|**1  ,  5**|**3  ,  1**|



In this game _c_ is strictly dominated by _b_ ; after deleting _c_ , _d_ becomes strictly dominated by _f_ ; after deleting _d, a_ becomes strictly dominated by _b_ ; after deleting _a_ , _e_ becomes strictly dominated by _f_ ; deletion of _e_ leads to only one strategy profile, namely ( _b_ , _f_ ). Thus ( _b_ , _f_ ) is the iterated strict dominant-strategy equilibrium. 

## **Exercise 1.12** . **(a)** The game-frame is as follows: 

|||||BOB|BOB|||||||BOB|BOB|BOB|BOB||||||BOB|BOB|BOB|BOB||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||||A||B||C||||A|||B||C||||A|||B||C|||
||A||A||A||A||A||A|||B||A||A||A|||A||C|||
|A||||||||A|||||||||A|||||||||||
|N|B||A||B||B|N|B||B|||B||B|N|B||B|||B||C|||
|N||||||||N|||||||||N|||||||||||
||C||A||C||C||C||C|||B||C||C||C|||C||C|||
||||Carla votes for A||||||||Carla votes for B|||||||||Carla votes for||||||C||



**(b)** The game is as follows: 

**57** 

GAME THEORY – Giacomo Bonanno 

**==> picture [397 x 129] intentionally omitted <==**

**----- Start of picture text -----**<br>
BOB BOB BOB<br>A B C A B C A B C<br>A 2,0,1 2,0,1 2,0,1 A 2,0,1 0,1,2 2,0,1 A 2,0,1 2,0,1 1,2,0<br>A A A<br>N B 2,0,1 0,1,2 0,1,2 N B 0,1,2 0,1,2 0,1,2 N B 0,1,2 0,1,2 1,2,0<br>N N N<br>C 2,0,1 1,2,0 1,2,0 C 1,2,0 0,1,2 1,2,0 C 1,2,0 1,2,0 1,2,0<br>Carla votes for A Carla votes for B Carla votes for C<br>**----- End of picture text -----**<br>


- **(c)** For Ann, both _B_ and _C_ are weakly dominated by _A_ , while the other two players do not have any dominated strategies. Thus in the first step of the IDWDS we delete _B_ and _C_ for Ann. Hence the game reduces to: 

## CARLA 

**==> picture [138 x 112] intentionally omitted <==**

**----- Start of picture text -----**<br>
A B C<br>A 0,1 0,1 0,1<br>B<br>O B 0,1 1,2 0,1<br>B<br>C 0,1 0,1 2,0<br>**----- End of picture text -----**<br>


Carla votes for A 

In this game, for Carla, _B_ weakly dominates both _A_ and _C_ and for Bob _A_ is weakly dominated by _B_ (and also by _C_ ). Thus in the second step of the IDWDS we delete _A_ and _B_ for Carla and _A_ for Bob. In the third and final step we delete _C_ for Bob. Thus we are left with a unique strategy profile, namely ( _A,B,B_ ), that is, Ann votes for herself and Bob and Carla vote for Bob. This is the iterated weak dominant-strategy equilibrium. 

- **(d)** The elected candidate is Bob, who is Ann’s least favorite; thus the extra power given to Ann (tie breaking in case of total disagreement) turns out to be detrimental for Ann! 

**58** 

GAME THEORY – Giacomo Bonanno 

**Exercise 1.13** . The game under consideration is 

Player 2 

||Player 2|Player 2|Player 2|
|---|---|---|---|
|**_a_**<br>Player 1<br>**_b_**<br>**_c_**|**_D_**<br>**_E_**<br>**_F_**|||
||**2**<br>**3**|**2**<br>**2**|**3**<br>**1**|
||**2**<br>**0**|**3**<br>**1**|**1**<br>**0**|
||**1**<br>**4**|**2**<br>**0**|**0**<br>**4**|



- **(a)** The output of the IDSDS is as follows (first delete _c_ and then _F_ ): 

|**_a_**<br>**_b_**<br>Player 1|**_D_**<br>**_E_**<br>Player 2|**_D_**<br>**_E_**<br>Player 2|
|---|---|---|
||**2**<br>**3**|**2**<br>**2**|
||**2**<br>**0**|**3**<br>**1**|



Thus there is no iterated strict dominant-strategy equilibrium. 

- **(b)** The output of the IDWDS is ( _b,E_ ) (in the first step delete _c_ and _F_ , the latter because it is weakly dominated by _D_ ; in the second step delete _a_ and in the third step delete _D_ ). Thus ( _b,E_ ) is the iterated weak dominant-strategy equilibrium. 

**Exercise 1.14** .  The game under consideration is 

|**2**<br>**4**<br>**6**<br>**Player 1**<br>**(Antonia)**|**2**<br>**Player  2 (Bob)**<br>**0**<br>**1**|**2**<br>**Player  2 (Bob)**<br>**0**<br>**1**|**2**<br>**Player  2 (Bob)**<br>**0**<br>**1**|
|---|---|---|---|
||**0**<br>**2**|**0**<br>**3**|**0**<br>**2**|
||**0**<br>**2**|**5**<br>**5**|**4**<br>**2**|
||**4**<br>**2**|**3**<br>**7**|**2**<br>**0**|



There is only one Nash equilibrium, namely (4,1) with payoffs (5,5). 

**59** 

GAME THEORY – Giacomo Bonanno 

**Exercise 1.15** .  The game of part (b) of Exercise 1.3 is as follows: 

|P = Press<br>**P**<br>**not P**<br>**P**<br>**1**<br>**0**<br>**0**<br>**0**<br>**1**<br>**0**<br>**Alice not P**<br>**0**<br>**1**<br>**0**<br>**1**<br>**0**<br>**0**<br>**Bob**|P = Press<br>**P**<br>**not P**<br>**P**<br>**1**<br>**0**<br>**0**<br>**0**<br>**1**<br>**0**<br>**Alice not P**<br>**0**<br>**1**<br>**0**<br>**1**<br>**0**<br>**0**<br>**Bob**|P = Press<br>**P**<br>**not P**<br>**P**<br>**1**<br>**0**<br>**0**<br>**0**<br>**1**<br>**0**<br>**Alice not P**<br>**0**<br>**1**<br>**0**<br>**1**<br>**0**<br>**0**<br>**Bob**|
|---|---|---|
||**1**<br>**0**<br>**0**|**0**<br>**1**<br>**0**|
||**0**<br>**1**<br>**0**|**1**<br>**0**<br>**0**|



**Charlie: P** 

||**Charlie: P**|**Charlie: P**|
|---|---|---|
|**P**<br>**Alice not P**|**P**<br>**not P**<br>**Bob**||
||**0**<br>**1**<br>**0**|**1**<br>**0**<br>**0**|
||**1**<br>**0**<br>**0**|**0**<br>**0**<br>**1**|



**Charlie: not P** 

This game has only one Nash equilibrium, namely (not P, P, not P). 

The game of part (c) of Exercise 1.3 is as follows: 

|P = Press<br>**P**<br>**Alice**<br>**not P**|**P**<br>**not P**<br>**Bob**|**P**<br>**not P**<br>**Bob**|
|---|---|---|
||**1**<br>**0**<br>**0**|**0**<br>**2**<br>**1**|
||**0**<br>**2**<br>**1**|**1**<br>**0**<br>**0**|
||**Charlie: P**||
||||
|**P**<br>**Alice**<br>**not P**|**P**<br>**not P**<br>**Bob**||
||**0**<br>**2**<br>**1**|**1**<br>**0**<br>**0**|
||**1**<br>**0**<br>**0**|**0**<br>**1**<br>**2**|



**Charlie: not P** 

This game does not have any Nash equilibria. 

**Exercise 1.16** .  The game under consideration is 

|**ise 1.16**.|The ga|me under|conside|ration is|ration is|ration is||
|---|---|---|---|---|---|---|---|
|||||**Player  2**||||
|||**0**||**300**||**600**||
|**Player**<br>**1**|**0**|**0**|**0**|**150**|**−75**|**300**|**−150**|
||**300**|**150**|**225**|**300**|**150**|**450**|**75**|
||**600**|**300**|**450**|**450**|**375**|**600**|**300**|



This game has only one Nash equilibrium, namely (600,0). 

**60** 

GAME THEORY – Giacomo Bonanno 

**Exercise 1.17** .  The game under consideration is: 

|**0**<br>**3**<br>**6**<br>**Play**<br>**er**<br>**1**|**0**<br>**0**<br>**0**<br>**2**<br>**−1**<br>**2**<br>**4**<br>**−2**<br>**4**<br>**0**<br>**−1**<br>**2**<br>**2**<br>**1**<br>**1**<br>**4**<br>**3**<br>**0**<br>**6**<br>**3**<br>**−2**<br>**4**<br>**4**<br>**0**<br>**3**<br>**6**<br>**2**<br>**2**<br>**8**<br>**6**<br>**Player 3:  0**<br>**0**<br>**3**<br>**6**<br>**Player   2**|**2**<br>**2**<br>**−1**<br>**4**<br>**1**<br>**1**<br>**6**<br>**0**<br>**3**<br>**0**<br>**1**<br>**4**<br>**1**<br>**3**<br>**3**<br>**3**<br>**5**<br>**2**<br>**5**<br>**3**<br>**0**<br>**6**<br>**3**<br>**2**<br>**5**<br>**5**<br>**4**<br>**4**<br>**7**<br>**6**<br>**Player 3:  3**<br>**3**<br>**6**<br>**0**<br>**Player   2**|**6**<br>**0**<br>**3**<br>**Player   2**|**6**<br>**0**<br>**3**<br>**Player   2**|**6**<br>**0**<br>**3**<br>**Player   2**|
|---|---|---|---|---|---|
||||**4**<br>**4**<br>**−2**|**6**<br>**3**<br>**0**|**8**<br>**2**<br>**2**|
||||**3**<br>**6**<br>**0**|**5**<br>**5**<br>**2**|**7**<br>**4**<br>**4**|
||||**2**<br>**8**<br>**2**|**4**<br>**7**<br>**4**|**6**<br>**6**<br>**6**|
||||**Player 3:  6**|||



This game has only one Nash equilibrium, namely (0,0,0). 

**Exercise 1.18** .  The game under consideration is as follows: 

|$10M<br>**Player**<br>$20M<br>**1**<br>$30M<br>**(value $30M)**<br>$40M<br>$50M|$10M<br>$20M<br>$30M<br>$40M<br>$50M|$10M<br>$20M<br>$30M<br>$40M<br>$50M|$10M<br>$20M<br>$30M<br>$40M<br>$50M|$10M<br>$20M<br>$30M<br>$40M<br>$50M|$10M<br>$20M<br>$30M<br>$40M<br>$50M|
|---|---|---|---|---|---|
||**0, 40**|**0, 40**|**0, 40**|**0, 40**|**0, 40**|
||**20 ,0**|**0 ,30**|**0 ,30**|**0 ,30**|**0 ,30**|
||**20 ,0**|**10 ,0**|**0 ,20**|**0 ,20**|**0 ,20**|
||**20, 0**|**10, 0**|**0,  0**|**0, 10**|**0, 10**|
||**20 , 0**|**10 , 0**|**0  ,  0**|**−10 , 0**|**0  ,  0**|



This game has 15 Nash equilibria: (10,30), (10,40), (10,50), (20,30), (20,40), (20,50), (30,30), (30,40), (30,50), (40,40), (40,50), (50,10), (50,20), (50,30), (50,50). 

**Exercise 1.19** .  A Nash equilibrium is _b_ 1 = _b_ 2 = _b_ 3 = _v_ 1 (with payoffs (0,0,0)). Convince yourself that this is indeed a Nash equilibrium. There are many more Nash equilibria: for example, any triple ( _b_ 1, _b_ 2 , _b_ 3) with _b_ 2 = _b_ 3 = _v_ 1 and _b_ 1 > _v_ 1 is a Nash equilibrium (with payoffs (0,0,0)) and so is any triple ( _b_ 1, _b_ 2 , _b_ 3) with _b_ 2 = _b_ 3 = _v_ 2 and _b_ 1 ≥ _v_ 2 (with payoffs ( _v_ 1 − _v_ 2 ,0,0) ). 

**61** 

GAME THEORY – Giacomo Bonanno 

**Exercise 1.20** .  The game under consideration is 

|||||||BOB|BOB||||||||||||BOB|BOB|BOB|BOB||||||||||BOB|BOB|||||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||||A|||B|||C||||||A||||B|||||C|||||A|||B||||C|||
||A||2,0,1||||2,0,1|2,0,1|||||A||2,0,1||||0,1,2||||2,0,1|||||A||2,0,1|||2,0,1||1,2,0|||||
|A||||||||||||A|||||||||||||||A|||||||||||||
|N|B||2,0,1||||0,1,2|0,1,2||||N|B||0,1,2||||0,1,2||||0,1,2||||N|B||0,1,2|||0,1,2||1,2,0|||||
|N||||||||||||N|||||||||||||||N|||||||||||||
||C||2,0,1||||1,2,0|1,2,0|||||C||1,2,0||||0,1,2||||1,2,0|||||C||1,2,0|||1,2,0||1,2,0|||||
||||Carla votes|||||for A|||||||Carla||||votes||||for B|||||||Carla votes for||||||||C||



There are 5 Nash equilibria: (A,A,A), (B,B,B), (C,C,C), (A,C,A) and (A,B,B). **Exercise 1.21** .  The game under consideration is as follows: 

Player 2 

|**_a_**<br>Player 1<br>**_b_**<br>**_c_**|**_D_**<br>**_E_**<br>**_F_**|**_D_**<br>**_E_**<br>**_F_**|**_D_**<br>**_E_**<br>**_F_**|
|---|---|---|---|
||**2**<br>**3**|**2**<br>**2**|**3**<br>**1**|
||**2**<br>**0**|**3**<br>**1**|**1**<br>**0**|
||**1**<br>**4**|**2**<br>**0**|**0**<br>**4**|



There are 2 Nash equilibria: ( _a_ , _D_ ) and ( _b_ , _E_ ). 

**Exercise 1.22** . **(a)** For every _e_ ∈[0,1] , ( _e_ , _e_ ,..., _e_ ) is a Nash equilibrium. The payoff of Player _i_ is π _i_ ( _[e]_ , _[e]_ ,..., _e_ ) = 2 _e_ ; if player _i_ increases her effort to _a_ > _e_ (of course, this can only happen if _e_ < 1), then her payoff decreases to 4 _e_ − 2 _a_ and if she decreases her effort to _a_ < _e_ (of course, this can only happen if _e_ > 0), then her payoff decreases to 2 _a_ . 

There is no Nash equilibrium where two players choose different levels of effort. Proof: suppose there is an equilibrium ( _a_ 1, _a_ 2 ,..., _an_ ) where _ai_ ≠ _a j_ for two players _i_ and _j_ . Let _a_ min = min{ _a_ 1,..., _an_ } and let _k_ be a player such that _[a] k_ > _a_ min (such a player exists by our supposition). Then the payoff to player _k_ is π _k_ = 4 _a_ min − 2 _ak_ and if she reduced her effort to _a_ min her payoff would increase to 2 _a_ min . 

**(b)** Any symmetric equilibrium with _e_ < 1 is Pareto inefficient, because all the players would be better off if they simultaneously switched to (1,1,…,1).  On the other hand, the symmetric equilibrium (1,1,…,1) is Pareto efficient. 

1 1 1 **(c)** The symmetric equilibrium ( 2 , 2 ,..., 2 ) . 

**62** 

GAME THEORY – Giacomo Bonanno 

**Exercise 1.23** . **(a)** The strategy sets are S1 = S2 = [0,∞). The payoff functions are as follows: 

**==> picture [324 x 33] intentionally omitted <==**

- **(b)** Yes, for player 1 choosing _x_ = Π is a weakly dominant strategy. **Proof.** Consider an arbitrary _y_ . We must show that _x_ = Π  gives at least a high a payoff against _y_ as any other _x_ . Three cases are possible. **Case 1:** _**y**_ **< Π** . In this case _x_ = Π or any other _x_ such that _x_ ≥ _y_ yields π1 = Π− _y_ > 0, while any _x_ < _y_ yields π1 = 0. **Case 2:** _**y**_ **= Π .** In this case 1’s payoff is zero no matter what _x_ he chooses. **Case 3:** _**y >**_ **Π** . In this case _x_ = Π or any other _x_ such that _x_ < _y_ yields π1 = 0, while any _x_ ≥ _y_ yields π1 = Π− _y_ < 0. 

- **(c)** No, choosing y = _L_ is not a dominant strategy for Player 2. For example, if _x_ > _L_ then choosing _y_ = _L_ yields π2 = _A_ while choosing a _y_ such that _L_ < _y_ ≤ _x_ yields π2 = _A_ − _L_ + _y_ > _A._ 

- **(d) Suppose that Π > L** . If (x,y) is a Nash equilibrium **with x ≥ y** then it must be that y ≤ Π (otherwise Player 1 could increase its payoff by reducing _x_ below _y_ ) and _y_ ≥ _L_ (otherwise Player 2 would be better off by increasing _y_ above _x_ ). Thus it must be _L_ ≤ _y_ ≤ Π, which is possible, given our assumption. However, it cannot be that x > y, because Player 2 would be getting a higher payoff by increasing _y_ to _x_ . Thus it must be **x ≤ y** , which x ≥ 

- (together with our hypothesis that y) implies that x = y. Thus the following are Nash equilibria: 

**==> picture [216 x 14] intentionally omitted <==**

Now consider pairs (x,y) **with x < y** . Then it cannot be that y < Π, because Player 1 could increase its payoff by increasing _x_ to _y_ . Thus it must be _y_ ≥ Π (hence, by our supposition that  Π > _L_ , _y_ > _L_ ). Furthermore, it must be that _x_ ≤ _L_ (otherwise Player 2 could increase its profits by  reducing _y_ to (or below) _x_ .  Thus 

(x,y) with x < y  is a Nash equilibrium if and only if _x_ ≤ _L_ and _y_ ≥ Π. 

- **(e) Suppose that Π < L** . For the same reasons given above, an equilibrium with _x_ ≥ _y_ requires _L_ ≤ _y_ ≤ Π. However, this is not possible given that Π < L. Hence, 

there is no Nash equilibrium ( _x,y_ ) with _x_ ≥ _y_ . 

**63** 

GAME THEORY – Giacomo Bonanno 

Thus we must restrict attention to pairs (x,y) **with x < y** . As explained above, it must be that _y_ ≥ Π and _x_ ≤ _L_ .  Thus, 

   - ( _x,y_ ) with _x_ < _y_ is a Nash equilibrium if and only if Π ≤ _y_ and _x_ ≤ _L_ . 

- **(f)** Pareto efficiency requires that the chemical plant be shut down if Π < L and that it remain operational if Π > L. Now, when Π < L all the equilibria have _x_ < _y_ which leads to shut-down, hence a Pareto efficient outcome. When Π > L, there are two types of equilibria: one where _x_ = _y_ and the plant remains operational (a Pareto efficient outcome) and the other where x < y in which case the plant shuts down, yielding a Pareto inefficient outcome. 

**64** 

GAME THEORY – Giacomo Bonanno 

**==> picture [106 x 119] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>2<br>**----- End of picture text -----**<br>


## Dynamic games with perfect information 

## **2.1 Trees, frames and games** 

ften interactions are not simultaneous but sequential. For example, in the game of Chess the two players, White and Black, take turns moving O pieces on the board, having full knowledge of the opponent’s (and their own) past moves. Games with sequential interaction are called _dynamic  games_ or _games in extensive form_ . This chapter is devoted to the subclass of dynamic games characterized by _perfect information_ , namely the property that, whenever it is her turn to move, a player knows all the preceding moves. Perfect-information games are represented by means of rooted directed trees. 

A _rooted directed tree_ consists of a set of nodes and directed edges joining them. The root of the tree has no directed edges leading to it (has indegree 0), while every other node has exactly one directed edge leading to it (has indegree 1). There is a unique path (that is, a unique sequence of directed edges) leading from the root to any other node. A node that has no directed edges out of it (has outdegree 0) is called a _terminal node_ , while every other node is called a _decision node_ . We shall denote the set of nodes by _X_ , the set of decision nodes by _D_ and the set of terminal nodes by _Z_ . Thus _X_ = _D_ ∪ _Z_ . 

**Definition 2.1.** A _finite extensive form (or frame) with perfect information_ consists of the following items. 

- A finite rooted directed tree. 

- A set of players _I_ = {1,..., _n_ } and a function that assigns one player to every decision node. 

- A set of actions _A_ and a function that assigns one action to every directed edge, satisfying the restriction that no two edges out of the same node are assigned the same action. 

- A set of outcomes _O_ and a function that assigns an outcome to every terminal node. 

**65** 

GAME THEORY – Giacomo Bonanno 

**Example 2.1.** Amy (Player 1) and Beth (Player 2) have decided to dissolve a business partnership whose assets have been valued at $100,000. The charter of the partnership prescribes that the senior partner, Amy, make an offer concerning the division of the assets to the junior partner, Beth. The junior partner can _Accept_ , in which case the proposed division is implemented, or _Reject_ , in which case the case goes to litigation. Litigating involves a cost of $20,000 in legal fees for each partner and the typical verdict assigns 60% of the assets to the senior partner and the remaining 40% to the junior partner. Suppose, for simplicity, that there is no uncertainty about the verdict (how to model uncertainty will be discussed in a later chapter). Suppose also that there are only two possible offers that Amy can make: a 50-50 split or a 70-30 split. This situation can be represented as a finite extensive form with perfect information as shown in Figure 2.1. Each outcome is represented as two sums of money: the top one is what Player 1 gets and the bottom one what Player 2 gets. 

**==> picture [325 x 229] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>Offer Offer<br>50-50 70-30<br>2 2<br>Accept Reject Accept Reject<br>o   o   o   o<br>1 2 3 4<br>$50,000 $40,000 $70,000 $40,000<br>$50,000 $20,000 $30,000 $20,000<br>**----- End of picture text -----**<br>


**Figure 2.1** 

A perfect-information extensive form representing the situation described in Example 2.1 

What should we expect the players to do in the above game? Consider the following reasoning, which is called _backward induction_ reasoning, because it starts from the end of the game and proceeds backwards towards the root: 

**66** 

GAME THEORY – Giacomo Bonanno 

If Player 2 (the junior partner) is offered a 50-50 split then, if she accepts, she will get $50,000, while, if she rejects, she will get $20,000 (the court-assigned 40% minus legal fees in the amount of $20,000); thus, if rational, she will accept. Similarly, if Player 2 is offered a 70-30 split then, if she accepts, she will get $30,000, while, if she rejects, she will get $20,000 (the court-assigned 40% minus legal fees in the amount of $20,000); thus, if rational, she will accept. Anticipating all of this, Player 1 realizes that, if she offers a 50-50 split then she will end up with $50,000, while if she offers a 70-30 split then she will end up with $70,000; thus, if Player 1 is rational and believes that Player 2 is rational, she will offer a 70-30 split and Player 2, being rational, will accept. 

The above reasoning suffers from the same flaws as the reasoning described in Chapter 1 (Section 1.1): it is not a valid argument because it is based on an implicit assumption about how Player 2 ranks the outcomes, which may or may not be correct. For example, Player 2 may feel that she worked as hard as her senior partner and the only fair division is a 50-50 split; indeed she may feel so strongly about this that  – if offered an unfair 70-30 split − she would be willing to sacrifice $10,000 in order to “teach a lesson to Player 1”; in other words, she ranks outcome _[o]_ 4[ above outcome ] _[o]_ 3[.  ] 

Using the terminology introduced in Chapter 1, we say that the situation represented in Figure 2.1 is not a game but a _game-frame_ . In order to convert that frame into a game we need to add a ranking of the outcomes for each player. 

**Definition 2.2.** A _finite extensive game with perfect information_ is a finite extensive form with perfect information together with a ranking � _i_ of the set of outcome _O_ , for every player _i_ ∈ _I_ . 

As usual, it is convenient to represent the ranking of Player _i_ by means of an ordinal utility function _U i_ : _O_ → **R** . For example, take the extensive form of Figure 2.1 and assume that Player 1 is selfish and greedy, that is, her ranking is: 

**==> picture [347 x 48] intentionally omitted <==**

while Player 2 is concerned with fairness and her ranking is: 

**67** 

GAME THEORY – Giacomo Bonanno 

**==> picture [347 x 49] intentionally omitted <==**

Then we can represent the players’ preferences using the following utility functions: 

**==> picture [287 x 329] intentionally omitted <==**

**----- Start of picture text -----**<br>
outcome → o 1 o 2 o 3 o 4<br>utility function ↓<br>U 1 (Player 1) 2 1 3 1<br>U 2 (Player 2) 3 2 1 2<br>1<br>Offer Offer<br>50-50 70-30<br>2 2<br>Accept Reject Accept Reject<br>2 1 3 1<br>3 2 1 2<br>**----- End of picture text -----**<br>


and replace each outcome in Figure 2.1 with a pair of utilities or payoffs, as shown in Figure 2.2, thereby obtaining one of the many possible games based on the frame of Figure 2.1. 

**Figure 2.2** 

A perfect-information game based on the extensive form of Figure 2.1. 

Now that we do have a game, rather than just a game-frame, we can indeed apply the backward-induction reasoning and conclude that Player 1 will offer a 50-50 split, anticipating that Player 2 would reject the offer of a 70-30 split, and Player 2 will accept Player 1’s 50-50 offer. The choices selected by the backward-induction reasoning have been highlighted in Figure 2.2 by doubling the corresponding edges. 

**68** 

GAME THEORY – Giacomo Bonanno 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 2.E.1 of Appendix 2.E at the end of this chapter. 

## **2.2 Backward induction** 

The backward-induction reasoning mentioned above can be formalized as an algorithm for solving any perfect-information game, as follows. We say that a node is _marked_ if a payoff or utility vector is associated with it. Initially all and only the terminal nodes are marked; the following procedure provides a way of marking all the nodes. 

**Definition 2.3.** The _backward-induction algorithm_ is the following procedure for solving a finite perfect-information game. 

1. Select a decision node _x_ whose immediate successors are all marked. Let _i_ be the player who moves at _x_ . Select a choice that leads to an immediate successor of _x_ with the highest payoff or utility for Player _i_ (highest among the utilities associated with the immediate successors of _x_ ). Mark _x_ with the payoff vector associated with the node following the selected choice. 

2. Repeat the above step until all the nodes have been marked. 

Note that, since the game is finite, the above procedure is well defined. In the initial steps one starts at those decision nodes that are followed only by terminal nodes, call them penultimate nodes. After all the penultimate nodes have been marked, there will be unmarked nodes whose immediate successors are all marked and thus the step can be repeated. 

Note also that, in general, at a decision node there may be several choices that maximize the payoff of the player who moves at that node. If that is the case then the procedure requires that _one_ such choice be selected. This arbitrary choice may lead to the existence of several backward-induction  solutions. For example, consider the game of Figure 2.3. 

**69** 

GAME THEORY – Giacomo Bonanno 

**==> picture [338 x 257] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a b<br>2 2<br>x y<br>c d e f<br>3<br>Player 1's payoff 2 0 3<br>g h<br>Player 2's payoff 1 0 1<br>Player 3's payoff 0 2 0<br>1 0<br>2 0<br>1 1<br>**----- End of picture text -----**<br>


**Figure 2.3** 

A perfect-information game with multiple backward-induction solutions. 

In this game, starting at node _x_ of Player 2 we select choice _c_ (since it gives Player 2 a higher payoff than _d_ ). Then we move on to Player 3’s node and we find that both choices there are payoff maximizing for Player 3; thus there are two ways to proceed. In Figure 2.4 we show the steps of the backwardinduction algorithm with the selection of choice _g_ , while Figure 2.5 shows the steps of the algorithm with the selection of choice _h_ . As before, the selected choices are shown by double edges. In Figures 2.4 and 2.5 the marking of nodes is shown explicitly, but later on we will represent the backward-induction solution more succinctly by merely highlighting the selected choices. 

**70** 

GAME THEORY – Giacomo Bonanno 

**==> picture [416 x 444] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 1<br>a b a b<br>2 2 2 2 2 2<br>1 1<br>0 x y 0 x y<br>c d e f c d e f<br>1<br>3 3 2<br>1<br>2 0 3 2 0 3<br>1 0 1 g h 1 0 1 g h<br>0 2 0 0 2 0<br>1 0 1 0<br>2 0 2 0<br>1 1 1 1<br>STEP 1  STEP 2<br>1 21 1 21<br>0 0<br>a b a b<br>2 2 2 1 2 2 2 1<br>1 2 1 2<br>0 x y 1 0 x y 1<br>c d e f c d e f<br>1 1<br>3 21 3 21<br>2 0 3 2 0 3<br>1 0 1 g h 1 0 1 g h<br>0 2 0 0 2 0<br>1 0 1 0<br>2 0 2 0<br>1 1 1 1<br>STEP 3  LAST STEP<br>**----- End of picture text -----**<br>


**Figure 2.4** One possible output of the backward-induction algorithm to the game of Figure 2.3. 

**71** 

GAME THEORY – Giacomo Bonanno 

**==> picture [398 x 415] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 1<br>a b a b<br>2 2 2 2 2 2<br>1 1<br>0 x y 0 x y<br>c d e f c d e f<br>0<br>3 3 0<br>1<br>2 0 3 2 0 3<br>1 0 1 g h 1 0 1 g h<br>0 2 0 0 2 0<br>1 0 1 0<br>2 0 2 0<br>1 1 1 1<br>STEP 1  STEP 2<br>1 1 3<br>1<br>0<br>a b a b<br>2 2 2 3 2 2 2 3<br>1 1 1 1<br>0 x y 0 0 x y 0<br>c d e f c d e f<br>0 0<br>3 0 3 0<br>1 1<br>2 0 3 2 0 3<br>1 0 1 g h 1 0 1 g h<br>0 2 0 0 2 0<br>1 0 1 0<br>2 0 2 0<br>1 1 1 1<br>STEP 3  LAST STEP<br>**----- End of picture text -----**<br>


**Figure 2.5** 

Another possible output of the backward-induction algorithm to the game of Figure 2.3 

How should one define the output of the backward-induction algorithm and the notion of backward-induction solution? What kind of objects are they? Before we answer this question we need to introduce the notion of strategy in a perfect-information game. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 2.E.2 of Appendix 2.E at the end of this chapter. 

**72** 

GAME THEORY – Giacomo Bonanno 

## **2.3 Strategies in perfect-information games** 

A strategy for a player in a perfect-information game is a complete, contingent plan on how to play the game. Consider, for example, the following game - which reproduces Figure 2.3 - and let us focus on Player 2. 

**==> picture [273 x 206] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a b<br>2 2<br>x y<br>c d e f<br>3<br>Player 1's payoff 2 0 3<br>g h<br>Player 2's payoff 1 0 1<br>Player 3's payoff 0 2 0<br>1 0<br>2 0<br>1 1<br>**----- End of picture text -----**<br>


Before the game is played, Player 2 does not know what Player 1 will do and thus a complete plan needs to specify what she will do if Player 1 decides to play _a_ and what she will do if Player 1 decides to play _b_ . A possible plan, or strategy, is “if Player 1 chooses _a_ then I will choose _c_ and if Player 1 chooses _b_ then I will choose _e_ ”, which we can denote more succinctly as ( _c,e_ ). The other possible plans, or strategies, for Player 2 are ( _c,f_ ), ( _d,e_ ) and ( _d,f_ ). The formal definition of strategy is as follows. 

**Definition 2.4.** A _strategy_ for a player in a perfect-information game is a list of choices, one for each decision node of that player. 

For example, suppose that Player 1 has three decision nodes in a given game: at one node she has three possible choices, _a_ 1, _a_ 2 and _[a]_ 3[, at another node she has two ] possible choices, _[b]_ 1[ and ] _[b]_ 2[, and at the third node she has four possible choices, ] _c_ 1, _c_ 2 ,c3 and _[c]_ 4[. Then a strategy for Player 1 in that game can be thought of as a ] 

  way of filling in three blanks:  _______ , _______ , _______  . Since there are 3  ���������� �����   one of _a_ 1 , _a_ 2 , _a_ 3 one of _b_ 1 , _b_ 2 one of _c_ 1 , _c_ 2 , _c_ 3 , _c_ 4  choices for the first blank, 2 for the second and 4 for the third, the total number of possible strategies for Player 1 in this case would be 3× 2× 4 = 24 . One strategy is ( _a_ 2 , _b_ 1, _c_ 1 ) , another strategy is  ( _a_ 1, _b_ 2 , _c_ 4 ) , etc. 

**73** 

GAME THEORY – Giacomo Bonanno 

It should be noted that the notion of strategy involves redundancies. To see this, consider the game of Figure 2.6 below. In this game a possible strategy for Player 1 is ( _a,g_ ), which means that Player 1 is planning to choose _a_ at the root of the tree and would choose _g_ at her other node. But if Player 1 indeed chooses _a_ , then her other node will _not_ be reached and thus why should Player 1 make a plan on what to do there? One could justify this redundancy in the notion of strategy in a number of ways:  (1) Player 1 is so cautious that she wants her plan to cover also the possibility that she might make mistakes in the implementation of parts of her plan (in this case, she allows for the possibility that − despite her intention to play _a_ − she might end up playing _b_ ) or (2) we can think of a strategy as a set of instructions given to a third party on how to play the game on Player 1’s behalf, in which case Player 1 might indeed be worried about the possibility of mistakes in the implementation and thus want to cover all contingencies, etc. An alternative justification relies on a different interpretation of the notion of strategy: not as a plan of Player 1 but as a belief in the mind of Player 2 concerning what Player 1 would do. For the moment we will set this issue aside and simply use the notion of strategy as given in Definition 2.4. 

**==> picture [248 x 240] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a b<br>2 2<br>x y<br>c d e f<br>1<br>2 0 3<br>g h<br>1 0 1<br>1 1<br>2 0<br>**----- End of picture text -----**<br>


**Figure 2.6** A perfect-information game. 

Using Definition 2.4, one can associate with every perfect-information game a strategic-form (or normal-form) game: a strategy profile determines a unique terminal node that is reached if the players act according to that strategy profile and thus a unique vector of payoffs. Figure 2.7 shows the strategic-form associated with the perfect-information game of Figure 2.6, with the Nash equilibria highlighted. 

**74** 

GAME THEORY – Giacomo Bonanno 

|_ag_<br>_ah_<br>_bg_<br>_bh_<br>Player 1|_de_<br>_df_<br>Player  2<br>_ce_<br>_cf_|_de_<br>_df_<br>Player  2<br>_ce_<br>_cf_|_de_<br>_df_<br>Player  2<br>_ce_<br>_cf_|_de_<br>_df_<br>Player  2<br>_ce_<br>_cf_|
|---|---|---|---|---|
||2<br>1|2<br>1|0<br>0|0<br>0|
||2<br>1|2<br>1|0<br>0|0<br>0|
||3<br>1|1<br>2|3<br>1|1<br>2|
||3<br>1|1<br>0|3<br>1|1<br>0|



**Figure 2.7** 

The strategic form of the perfect-information game of Figure 2.6 with the Nash equilibria highlighted. 

Because of the redundancy discussed above, the strategic form also displays redundancies: in this case the top two rows are identical. 

Armed with the notion of strategy, we can now revisit the notion of backwardinduction solution. Figure 2.8 shows the two backward-induction solutions of the game of Figure 2.6. 

**==> picture [460 x 240] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 1<br>a b a b<br>2 2 2 2<br>x y x y<br>c d e f c d e f<br>1<br>1<br>2 0 3<br>2 0 3 g h 1 0 1 g h<br>1 0 1<br>1 1<br>1 1<br>2 0<br>2 0<br>( a ) ( b )<br>**----- End of picture text -----**<br>


**Figure 2.8** 

The backward-induction solutions of the game of Figure 2.6. 

**75** 

GAME THEORY – Giacomo Bonanno 

It is clear from the definition of the backward-induction algorithm (Definition 2.3) that the procedure selects a choice at every decision node and thus yields a strategy profile for the entire game: the backward-induction solution shown in Panel _a_ of Figure 2.8 is the strategy profile (( _a_ , _g_ ),( _c_ , _f_ )) , while the backward-induction solution shown in Panel _b_ is the strategy profile (( _b_ , _h_ ),( _c_ , _e_ )) . Both of them are Nash equilibria of the strategic form, but not all the Nash equilibria correspond to backward -induction solutions. The relationship between the two concepts will be explained in the following section. 

**Remark 2.1.** A backward-induction solution is a strategy profile. Since strategies contain a description of what a player actually does and also of what the player would do in circumstances that do not arise, one often draws a distinction between the backward-induction solution and the _backwardinduction outcome_ which is defined as the sequence of actual moves. For example, the backward-induction outcome associated with the solution (( _a_ , _g_ ),( _c_ , _f_ )) is the play _ac_ with corresponding payoff (2,1), while the backward-induction outcome associated with the solution (( _b_ , _h_ ),( _c_ , _e_ )) is the play _be_ with corresponding payoff (3,1). 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 2.E.3 of Appendix 2.E at the end of this chapter. 

## **2.4 Relationship between backward induction and other solutions** 

If you have gone through the exercises for the previous three sections, you will have seen that in all those games the backward-induction solutions are also Nash equilibria. This is always true, as stated in the following theorem. 

**Theorem 2.1.** Every backward-induction solution of a perfect-information game is a Nash equilibrium of the associated strategic form. 

In some games the set of backward-induction solutions coincides with the set of Nash equilibria (see, for example, Exercise 2.9), but typically the set of Nash equilibria is larger than (is a proper superset of) the set of backward-induction solutions (as shown for the game of Figure 2.6, which has two backward-induction solutions, shown in Figure 2.8, but five Nash equilibria, shown in Figure 2.7). Nash equilibria that are not backward-induction solutions often involve _incredible threats_ . To see this, consider the following game. An industry is currently a monopoly and 

**76** 

GAME THEORY – Giacomo Bonanno 

the incumbent monopolist is currently making a profit of $5 million. A potential entrant is considering whether or not to enter this industry. If she does not enter, she will make $1 million in an alternative investment; if she does enter, then the incumbent can either fight entry with a price war whose outcome is that both firms make zero profits, or it can accommodate entry, by sharing the market with the entrant, in which case both firms make a profit of $2 million. This situation is illustrated in Figure 2.9  with the associated strategic form. Note that we are assuming that each player is selfish and greedy, that is, cares only about its own profit and prefers more money to less. 

|Potential|Potential|Potential||Incumbent|Incumbent|Incumbent|Incumbent||||
|---|---|---|---|---|---|---|---|---|---|---|
|entrant|||in||||||||
||||||||accommodate|||2<br>2|
|out||||fight|||||||
||||||||||||
||||||||||||
||1||||0||||||
||5||||0||||||



|In<br>Out<br>Potential<br>entrant|fight<br>accommodate<br>Chain store|fight<br>accommodate<br>Chain store|
|---|---|---|
||0,0|2,2|
||1,5|1,5|



**Figure 2.9** The entry game. 

The backward-induction solution is (in, accommodate) and it is also a Nash equilibrium. However, there is another Nash equilibrium, namely (out, fight). The latter should be discarded as a “rational solution” because it involves an incredible threat on the part of the incumbent, namely that it will fight entry if the potential entrant enters. It is true that, if the potential entrant believes the incumbent’s threat, then she is better off staying out; however, she should ignore the incumbent’s threat because she should realize that − when faced with the _fait accompli_ of entry − the incumbent would not want to carry out the threat. 

Reinhard Selten (who shared the 1994 Nobel prize in economics with two other game theorists, John Harsanyi and John Nash) discussed a repeated version of the above entry game, which has become known as Selten’s Chain Store Game. The 

**77** 

GAME THEORY – Giacomo Bonanno 

story is as follows. A chain store is a monopolist in an industry. It owns stores in _m_ different towns ( _m_ ≥ 2). In each town the chain store makes $5 million if left to enjoy its privileged position undisturbed. In each town there is a businesswoman who could enter the industry in that town, but earns $1 million if she chooses not to enter; if she decides to enter, then the monopolist can either fight the entrant, leading to zero profits for both the chain store and the entrant in that town, or it can accommodate entry and share the market with the entrant, in which case both players make $2 million in that town. Thus, in each town the interaction between the incumbent monopolist and the potential entrant is as illustrated in Figure 2.9 above. However, decisions are made sequentially, as follows. At date _t_ ( _t_ = 1, ..., _m_ ) the businesswoman in town _t_ decides whether or not to enter and if she enters then the chain store decides whether or not to fight in that town. What happens in town _t_ at date _t_ becomes known to everybody. Thus, for example, the businesswoman in town 2 at date 2 knows what happened in town 1 at date 1 (either that there was no entry or that entry was met with a fight or that entry was accommodated). Intuition suggests that in this game the threat by the incumbent to fight early entrants might be credible, for the following reason. The incumbent could tell Businesswoman 1 the following: 

“It is true that, if you enter and I fight, I will make zero profits, while by accommodating your entry I would make $2 million and thus it would seem that it cannot be in my interest to fight you. However, somebody else is watching us, namely Businesswoman 2. If she sees that I have fought your entry then she might fear that I would do the same with her and decide to stay out, in which case in town 2  I would make $5 million, so that my total profits in towns 1 and 2 would be $(0+5) = $5 million. On the other hand, if I accommodate your entry, then she will be encouraged to entry herself and I will make $2 million in each town, for a total profit of $4 million. Hence − as you can see − it is indeed in my interest to fight you and thus you should stay out.” 

Does the notion of backward induction capture this intuition? To check this, let us consider the case where _m_ = 2, so that the extensive game is not too large to draw. It is shown in Figure 2.10, where at each terminal node the top number is the profit of the incumbent monopolist (it is the sum of the profits in the two towns), the middle number is the profit of Businesswoman 1 and the bottom number is the profit of Businesswoman 2. All profits are expressed in millions of dollars. We assume that all the players are selfish and greedy, so that we can take the profit of each player to be that player’s payoff. 

**78** 

GAME THEORY – Giacomo Bonanno 

The backward-induction solution is unique and is shown by the thick directed edges in Figure 2.10. The corresponding outcome is that both businesswomen will enter and the incumbent monopolist accommodates entry in both towns. 

**==> picture [400 x 416] intentionally omitted <==**

**----- Start of picture text -----**<br>
$0 $2 $5<br>$0 $0 $0<br>$0 $2 $1<br>acquiesce<br>fight<br>$10m  chain store<br>$1m    buswmn 1<br>chain store<br>$1m    buswmn2<br>in out<br>businesswoman 2<br>out<br>fight businesswoman 1<br>chain store businesswoman 2<br>in out<br>in<br>acquiesce<br>businesswoman 2 chain store<br>fight acquiesce<br>in out<br>chain store<br>$5 $7<br>fight acquiesce $1 $1<br>$0 $2<br>$2 $4 $7<br>$2 $2 $2<br>$0 $2 $1<br>Figure 2.10<br>Selten’s Chain-Store game.<br>**----- End of picture text -----**<br>


Thus the backward-induction solution does not capture the “reputation” argument outlined above. However, the backward-induction solution does seem to capture the notion of rational behavior in this game. Indeed, Businesswoman 1 should reply to the incumbent with the following counter-argument: 

**79** 

GAME THEORY – Giacomo Bonanno 

“Your reasoning is not valid. Whatever happens in town 1, it will be common knowledge between you and Businesswoman 2 that your interaction in town 2 will be the last; in particular, nobody else will be watching and thus there won’t be an issue of establishing a reputation in the eyes of another player. Hence in town 2 it will be in your interest to accommodate entry, since − in essence − you will be playing the one-shot entry game of Figure 2.9. Hence a rational Businesswoman 2 will decide to enter in town 2 _whatever happened in town_ 1: what you do against me will have no influence on her decision. Thus your “reputation” argument does not apply and it will in fact be in your interest not to fight my entry: your choice will be between a profit of $(0+2) = $2 million, if you fight me, and a profit of $(2+2) = $4 million, if you don’t fight me. Hence I will enter and you will not fight me.” 

In order to capture the reputation argument described above we need to allow for some uncertainty in the mind of some of the players, as we will show in a later chapter. In a perfect-information game uncertainty is ruled out by definition. 

By Theorem 2.1 the notion of backward induction can be seen as a refinement of the notion of Nash equilibrium. Another solution concept that is related to backward induction is the iterated elimination of weakly dominated strategies. Indeed the backward-induction algorithm could be viewed as a step-wise procedure that eliminates dominated choices at decision nodes, and thus strategies that contain those choices. What is the relationship between the two notions? In general this is all that can be said: applying the iterated deletion of weakly dominated strategies to the strategic form associated with a perfect-information game leads to a set of strategy profiles that contains at least one backward-induction solution; however, (1) it may also contain strategy profiles that are not backward-induction solutions and (2) it may fail to contain all the backward-induction solutions, as shown in Exercise 2.8. 

**80** 

GAME THEORY – Giacomo Bonanno 

## **2.5 Perfect-information games with two players** 

We conclude this chapter with a discussion of finite two-player extensive games with perfect information. 

We will start with games that have only to outcomes, namely “Player 1 wins” (denoted by _W_ 1 ) and “Player 2 wins” (denoted by _W_ 2 ). We assume that Player 1 strictly prefers _W_ 1 to _W_ 2 and Player 2 strictly prefers _W_ 2 to _W_ 1 . Thus we can use utility functions with values 0 and 1 and associate with each terminal node either the payoff vector (1,0) (if the outcome is _W_ 1 ) or the payoff vector (0,1) (if the outcome is _W_ 2 ). We call these games _win-lose games_ . An example of such a game is the following. 

**Example 2.2.** Two players take turns choosing a number from the set {1,2,…,10}, with Player 1 moving first. The first player who brings the sum of all the chosen numbers to 100 or more wins. 

The following is one possible play of the game (the red numbers are the ones chosen by Player 1 and the blue numbers the ones chosen by Player 2): 

10,  9,  9,  10,  8,  7,  10,  10,  1,  8,  1,  7,  6,  4 

In this play Player 2 wins: at her last move the sum is 96 and with her choice of 4 she brings the total to 100. However, in this game Player 1 has a _winning strategy_ , that is, a strategy that guarantees that he will win, no matter what numbers Player 2 chooses. To see this, we can use backward-induction reasoning. Drawing the tree is not a practical option, since the number of nodes is very large: one needs 10,000 nodes just to represent the first 4 moves! But we can imagine drawing the tree, placing ourselves towards the end of the tree and ask what partial sum represents a “losing position”, in the sense that whoever is choosing in that position cannot win, while the other player can then win with his subsequent choice. With some thought one can see that 89 is the largest losing position: whoever moves there can take the sum to any number in the set {90, 91, …, 99}, thus coming short of 100, while the other player can then take the sum to 100  with an appropriate choice. What is the largest losing position that precedes 89? The answer is 78: whoever moves at 78 must take the sum to a number in the set {79, 80, …, 88} and then from there the other player can make sure to take the sum to 89 and then we know what happens from there! Repeating this reasoning we see that the losing positions are: 89, 78, 67, 56, 45, 34, 23, 12, 1. Since Player 1 moves first he can choose 1 and put − − Player 2 in the first losing position; then whatever Player 2 chooses Player 1 can put her in the next losing position, namely 12, etc. Recall that a strategy for Player 1 must specify what to do in every possible situation in which he might find himself. 

**81** 

GAME THEORY – Giacomo Bonanno 

In his game Player 1’s winning strategy is as follows: 

Start with the number 1. Then, at every turn, choose the number (11 − _n_ ), where _n_ is the number that was chosen by Player 2 in the immediately preceding turn. 

Here is an example of a possible play of the game where Player 1 employs the winning strategy and does in fact win: 

1,  9,  2,  6,  5,  7,  4,  10,  1,  8,  3,  3,  8,  9,  2,  5,  6,  1,  10. 

We can now state a general result about this class of games. 

**Theorem 2.2.** In every finite two-player, win-lose game with perfect information one of the two players has a winning strategy. 

Although we will not give a detailed proof, the argument of the proof is rather simple. By applying the backward-induction algorithm we assign to every decision node either the payoff vector (1,0) or the payoff vector (0,1). Imagine applying the algorithm up to the point where the immediate successors of the root have been assigned a payoff vector. Two cases are possible. 

**Case 1** : at least one of the immediate successors of the root has been assigned the payoff vector (1,0). In this case Player 1 is the one who has a winning strategy and his initial choice should be such that a node with payoff vector (1,0) is reached and then his future choices should also be such that only nodes with payoff vector (1,0) are reached. 

**Case 2:** all the immediate successors of the root have been assigned the payoff vector (0,1). In this case it is Player 2 who has a winning strategy. An example of a game where it is Player 2 who has a winning strategy is given in Exercise 2.11. 

We now turn to finite two-player games where there are three possible outcomes: “Player 1 wins” ( _W_ 1 ), “Player 2 wins” ( _W_ 2 ) and  “Draw” ( _D_ ). We assume that the rankings of the outcomes are as follows: _W_ 1 ≻1 _D_ ≻1 _W_ 2 and _W_ 2 ≻2 _D_ ≻2 _W_ 1 . Examples of such games are Tic-Tac-Toe (http://en.wikipedia.org/wiki/Tic-tactoe), Draughts or Checkers (http://en.wikipedia.org/wiki/Draughts) and Chess (although there does not seem to be agreement as to whether the rules of Chess guarantee that every possible play of the game is finite). What can we say about such games? The answer is provided by the following theorem. 

**82** 

GAME THEORY – Giacomo Bonanno 

**Theorem 2.3.** Every finite two-player, perfect-information game with three outcomes: Player 1 wins ( _W_ 1 ), Player 2 wins ( _W_ 2 ) and Draw ( _D_ ) falls within one of the following three categories: 

(1) Player 1 has a strategy that guarantees outcome _W_ 1 . 

(2) Player 2 has a strategy that guarantees outcome _W_ 2 . 

- (3) Player 1 has a strategy that guarantees that the outcome will be _W_ 1 or _D_ and Player 2 has a strategy that guarantees that the outcome will be _W_ 2 or _D_ , so that, if both players employ these strategies, the outcome will be _D_ . 

The logic of the proof is as follows. By applying the backward-induction algorithm we assign to every decision node either the payoff vector (2,0) (corresponding to outcome _W_ 1 ) or the payoff vector (0,2) (corresponding to outcome _W_ 2 )  or the payoff vector (1,1) (corresponding to outcome _D_ ).  Imagine applying the algorithm up to the point where the immediate successors of the root have been assigned a payoff vector. Three cases are possible. 

**Case 1** : at least one of the immediate successors of the root has been assigned the payoff vector (2,0); in this case Player 1 is the one who has a winning strategy. 

**Case 2:** all the immediate successors of the root have been assigned the payoff vector (0,2);  in this case it is Player 2 who has a winning strategy. 

**Case 3:** there is at least one immediate successor of the root to which the payoff vector  (1,1)  has been assigned and all the other immediate successors of the root have been assigned either (1,1) or (0,2). In this case we fall within the third category of Theorem 2.10. 

Both Tic-Tac-Toe and Draughts fall within the third category (http://en.wikipedia.org/wiki/Solved_game#Solved_games). As of 2015 it is not known to which category the game of Chess belongs. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 2.E.5 of Appendix 2.E at the end of this chapter. 

**83** 

GAME THEORY – Giacomo Bonanno 

## **Appendix 2.E: Exercises** 

## **2.E.1. Exercises for Section 2.1: trees, frames and games** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 2. 1** . How could they do that! They abducted Speedy, your favorite tortoise! They asked for $1,000 in unmarked bills and threatened to kill Speedy if you don’t pay. Call the tortoise-napper Mr. T.  Let the possible outcomes be as follows: 

**==> picture [211 x 67] intentionally omitted <==**

You are attached to Speedy and would be willing to pay $1,000 to get it back. However, you also like your money and you prefer not to pay, conditional on the two separate events “Speedy is released” and “Speedy is killed”. Thus your ranking of the outcomes is _o_ 1 ≻ _you o_ 2 ≻ _you o_ 3 ≻ _you o_ 4 .  On the other hand, you 

are not quite sure of what Mr. T’s ranking is. 

- **(a)** Suppose first that Mr T has communicated that he wants you to go to Central Park tomorrow at 10:00am and leave the money in a garbage can; he also said that, two miles to the East and at the exact same time, he will decide whether or not to free Speedy in front of the police station and then go and collect his money in Central Park. What should you do? 

- **(b)** Suppose that Mr T is not as dumb as in part (a) and he instead gives you the following instructions: _first_ you leave the money in a garbage can in Central Park and then he will go there to collect the money. He also told you that if you left the money there then he will free Speedy, otherwise he will kill it. Draw an extensive form or frame to represent this situation. 

- **(c)** Now we want to construct a game based on the extensive form of part (b). For this we need Mr T’s preferences. There are two types of criminals in Mr T’s line of work: the professionals and the one-timers. Professionals are in the business for the long term and thus worry about reputation; they want it to be known that (1) every time they were paid they honored their promise to free the hostage  and (2) their threats are to be taken seriously, in the sense that every time they were not paid, the hostage was killed. The one-timers hit once and then they disappear; they don’t try to establish a reputation and the only thing they worry about, besides money, is not to be caught: whether or not they get paid, they prefer to kill the hostage in 

**84** 

GAME THEORY – Giacomo Bonanno 

order to eliminate any kind of evidence (DNA traces, fingerprints, etc.). Construct two games based on the extensive form of part (b) representing the two possible types of Mr T. 

**Exercise 2.2** . A three-man board, composed of A, B, and C, has held hearings on a personnel case involving an officer of the company.  This officer was scheduled for promotion but, prior to final action on his promotion, he made a decision that cost the company a good deal of money.  The question is whether he should be (1) promoted anyway, (2) denied the promotion, or (3) fired. The board has discussed the matter at length and is unable to reach unanimous agreement.  In the course of the discussion it has become clear to all three of them that their separate opinions are as follows: 

- A considers the officer to have been a victim of bad luck, not bad judgment, and wants to go ahead and promote him but, failing that, would keep him rather than fire him. 

- B considers the mistake serious enough to bar promotion altogether; he’d prefer to keep the officer, denying promotion, but would rather fire than promote him. 

- C thinks the man ought to be fired but, in terms of personnel policy and morale, believes the man ought not to be kept unless he is promoted, i.e., that keeping an officer who has been declared unfit for promotion is even worse than promoting him. 

To recapitulate, their preferences among the three outcomes are 

||PROMOTE|KEEP|FIRE|
|---|---|---|---|
|A:|best|middle|worst|
|B:|worst|best|middle|
|C:|middle|worst|best|



Assume that everyone’s preferences among the three outcomes are fully evident as a result of discussion. The three must proceed to a vote. 

Consider the following voting procedure.  First A proposes an action (either promote or keep or fire). Then it is B’s turn. If B accepts A’s proposal, then this becomes the final decision. If B disagrees with A’a proposal, then C makes the final decision (which may be _any of the three_ : promote, keep of fire). Represent this situation as an extensive game with perfect information. 

**85** 

GAME THEORY – Giacomo Bonanno 

## **2.E.2. Exercises for Section 2.2: backward induction.** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 2.3** . Apply the backward-induction algorithm to the two games of Exercise 2.1 Part _c_ . 

**Exercise 2.4** . Apply the backward-induction algorithm to the game of Exercise 2.2. 

## **2.E.3. Exercises for Section 2.3: strategies in perfect-information games.** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 2.5** . Write the strategic form of the game of Figure 2.2, find all the Nash equilibria and verify that the backward-induction solution is a Nash equilibrium. 

**Exercise 2.6** . Write the strategic form of the game of Figure 2.3, find all the Nash equilibria and verify that the backward-induction solutions are Nash equilibria. 

**Exercise 2.7** . **(a)** Write down all the strategies of Player _B_ in the game of Exercise 2.2. 

- **(b)** How many strategies does Player _C_ have? 

**Exercise 2.8** . Consider the following perfect-information game: 

**==> picture [262 x 192] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>L R<br>2 2<br>a b c d e<br>1<br>2 4 2 3 W E<br>1 0 0 2<br>1 0<br>2 3<br>**----- End of picture text -----**<br>


- **(a)** Find the backward-induction solutions. 

- **(b)** Write down all the strategies of Player 1. 

- **(c)** Write down all the strategies of Player 2. 

- **(d)** Write the strategic form  associated with this game. 

- **(e)** Does Player 1 have a dominant strategy? 

- **(f)** Does Player 2 have a dominant strategy? 

**86** 

GAME THEORY – Giacomo Bonanno 

- **(g)** Is there a dominant-strategy equilibrium? 

- **(h)** Does Player 1 have any dominated strategies? 

- **(i)** Does Player 2 have any dominated strategies? 

- **(j)** What do you get when you apply the iterative elimination of weakly dominated strategies? 

- **(k)** What are the Nash equilibria? 

**Exercise 2.9** . Consider an industry where there are two firms, a large firm, Firm 1, and a small firm, Firm 2. The two firms produce identical products. Let _x_ be the output of Firm 1 and _y_ the output of Firm 2. Industry output is _Q_ = _x_ + _y_ . The price _P_ at which each unit of output can be sold is determined by the inverse demand function _P_ = 130 −10 _Q_ . For example, if Firm 1 produces 4 units and Firm 2 produces 2 units, then industry output is 6 and each unit is sold for _P_ = 130− 60 = $70. For each firm the cost of producing _q_ units of output is _C_ ( _q_ ) = 10 _q_ + 62.5 . Each firm is only interested in its own profits. The profit of Firm 1 depends on both _x_ and _y_ and is given by Π1( _x_ , _y_ ) = _x_ [130 −10( _x_ + _y_ )] − (10 _x_ + 62.5) and similarly the profit function of ��������� ����� revenue cos _t_ Firm 2 is given by Π 2 ( _x_ , _y_ ) = _y_ [130 −10( _x_ + _y_ )] − (10 _y_ + 62.5) . The two firms ��������� ����� revenue cos _t_ 

play the following sequential game. First Firm 1 chooses its own output _x_ and commits to it; then Firm 2, after having observed Firm 1’s output, chooses its own output _y_ ;  then the price is determined according to the demand function and the two firms collect their own profits. In what follows assume, for simplicity, that _x_ can only be 6 or 6.5 units and _y_ can only be 2.5 or 3 units. 

- **(a)** Represent this situation as an extensive game with perfect information. 

- **(b)** Solve the game using backward induction. 

- **(c)** Write the strategic form associated with the perfect-information game. 

- **(d)** Find the Nash equilibria of this game and verify that the backwardinduction solutions are Nash equilibria. 

**87** 

GAME THEORY – Giacomo Bonanno 

**Exercise 2.10** . Consider the following perfect-information game where _x_ is an integer. 

**==> picture [342 x 196] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>A B<br>2 2<br>C D E F<br>Player 1's payoff   2 1 1 x<br>Player 2's payoff   5 0 0 2<br>**----- End of picture text -----**<br>


**(a)** For every value of _x_ find the backward induction solution(s). 

- **(b)** Write the corresponding strategic-form and find all the Nash equilibria. 

## **2.E.5. Exercises for Section 2.5: two-player games.** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 2.11** . Consider the following perfect-information game. Player 1 starts by choosing a number from the set {1,2,3,4,5,6,7}, then Player 2 chooses a number from this set, then Player 1 again, followed by Player 2, etc. The first player who brings the cumulative sum of all the numbers chosen (up to and including the last one) to 48 or more wins. By Theorem 2.9 one of the two players has a winning strategy. Find out who that player is and fully describe the winning strategy. 

**Exercise 2.12** . Consider the following two-player, perfect-information game. A coin is placed in the cell marked ‘START’ (cell A1). Player 1 moves first and can move the coin one cell up (to A2) or one cell to the left (to B1) or one cell diagonally in the left-up direction (to B2). Then Player 2 moves, according to the same rules (e.g. if the coin is in cell B2 then the admissible moves are shown by the directed edges). The players alternate moving the coin. Black cells are not accessible (so that, for example, from A3 the coin can only be moved to A4 or B3 and from F3 it can only be moved to G4, as shown by the directed edge). **The player who manages to place the coin in the cell marked ‘END’ wins.** 

**88** 

GAME THEORY – Giacomo Bonanno 

- **(a)** Represent this game by means of an extensive form with perfect information by drawing the initial part of the tree that covers the first two moves (the first move of Player 1 and the first move of Player 2). 

- **(b)** Suppose that the coin is currently in cell G4 and it is Player 1’s turn to move. Show that Player 1 has a strategy that allows her to win the game starting from cell G4. Describe the strategy in detail. 

- **(c)** Describe a play of the game (from cell A1) where Player 1 wins (describe it by means of the sequence of cells visited by the coin). 

- **(d)** Describe a play of the game (from cell A1) where Player 2 wins (describe it by means of the sequence of cells visited by the coin). 

- **(e)** Now go back to the beginning of the game. The coin is in cell A1 and player 1 has the first move. By Theorem 2.9 one of the two players has a winning strategy. Find out who that player is and fully describe the winning strategy. 

**89** 

GAME THEORY – Giacomo Bonanno 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

**Exercise 2.13: Challenging Question.** Two women, Anna and Bess, claim to be the legal owners of a diamond ring that – each claims – has great sentimental value. Neither of them can produce evidence of ownership and nobody else is staking a claim on the ring. Judge Sabio wants the ring to go to the legal owner, but he does not know which of the two women is in fact the legal owner.  He decides to proceed as follows. First he announces a fine of $ _F_ > 0 and then asks Anna and Bess to play the following game. 

**Move 1** :  Anna moves first. Either she gives up her claim to the ring (in which case Bess gets the ring, the game ends and nobody pays the fine) or she asserts her claim, in which case the game proceeds to Move 2. 

**Move 2** : Bess either accepts Anna’s claim (in which case Anna gets the ring, the game ends and nobody pays the fine) or challenges her claim. In the latter case, Bess must put in a bid, call it _B_ , and Anna must pay the fine of $ _F_ to Sabio. The game goes on to Move 3. 

**Move 3** : Anna now either matches Bess’s bid (in which case Anna gets the ring, Anna pays $ _B_ to Sabio − in addition to the fine that she already paid − and Bess pays the fine of $ _F_ to Sabio) or chooses not to match (in which case Bess gets the ring and pays her bid of $ _B_ to Sabio and, furthermore, Sabio keeps the fine that Anna already paid). 

Denote by CA the monetary equivalent of getting the ring for Anna (that is, getting the ring is as good, in Anna’s mind, as getting $CA) and CB the monetary equivalent of getting the ring for Bess.  Not getting the ring is considered by both as good as getting zero dollars. 

- **(a)** Draw an extensive game with perfect information to represent the above situation, assuming that there are only two possible bids: B1 and B2. Write the payoffs to Anna and Bess next to each terminal node. 

- **(b)** Find the backward-induction solution of the game you drew in part (a) for the case where _B1_ > CA > CB > _B2_ > F > 0. 

Now consider the general case where the bid _B_ can be any non-negative number and assume that both Anna and Bess are very wealthy. Assume also that CA, CB and F are positive numbers and that CA and CB are common knowledge between Anna and Bess . We want to show that, at the backwardinduction solution of the game, the ring always goes to the legal owner. Since we (like Sabio) don’t know who the legal owner is, we must consider two cases. 

**90** 

GAME THEORY – Giacomo Bonanno 

**Case 1:** the legal owner is Anna. Let us assume that this implies that CA > CB. 

**Case 2:** the legal owner is Bess. Let us assume that this implies that CB > CA. 

- **(c)** Find the backward-induction solution for Case 1 and show that it implies that the ring goes to Anna. 

- **(d)** Find the backward-induction solution for Case 2 and show that it implies that the ring goes to Bess. 

- **(e)** How much money does Sabio make in equilibrium? How much money do Ann and Bess end up paying in equilibrium? (By ‘equilibrium’ we mean ‘backward induction solution’.) 

**91** 

GAME THEORY – Giacomo Bonanno 

## **Appendix 2.S: Solutions to exercises** 

**Exercise 2.1** . **(a)** For you it is a strictly dominant strategy to not pay and thus you should not pay. 

- **(b)** The extensive form is as follows: 

**==> picture [215 x 153] intentionally omitted <==**

**----- Start of picture text -----**<br>
You<br>not<br>pay<br>pay<br>Mr T Mr T<br>release kill release kill<br>[o] 1 [o] 3 [o] 2 [o] 4<br>**----- End of picture text -----**<br>


**(c)** For the professional, concern with reputation implies that _o_ 2 ≻ _MrT o_ 4 and _o_ 3 ≻ _MrT o_ 1 . If we add the reasonable assumption that − after all − money is what they are after, then we can take the full ranking to be _o_ 2 ≻ _MrT o_ 4 ≻ _MrT o_ 3 ≻ _MrT o_ 1 . Representing preferences with ordinal utility functions with values in the set {1,2,3,4}, we have 

**==> picture [175 x 70] intentionally omitted <==**

**----- Start of picture text -----**<br>
outcome → o 1 o 2 o 3 o 4<br>utility function ↓<br>U 4 3 2 1<br>you<br>U MrT 1 4 2 3<br>**----- End of picture text -----**<br>


The corresponding game is as follows: 

**==> picture [244 x 201] intentionally omitted <==**

**----- Start of picture text -----**<br>
You<br>not<br>pay<br>pay<br>Mr T<br>Mr T<br>release kill release kill<br>4 2 3 1<br>1 2 4 3<br>**----- End of picture text -----**<br>


**92** 

GAME THEORY – Giacomo Bonanno 

For the one-timer, the ranking can be taken to be (although this is not the only possibility) _o_ 4 ≻ _MrT o_ 2 ≻ _MrT o_ 3 ≻ _MrT o_ 1 , with corresponding utility representation: 

|3<br>1<br>_MrT_<br>_MrT_<br>_o_<br>_o_<br><br>≻<br>,|with|with||cor|resp|ondi|ng u|
|---|---|---|---|---|---|---|---|
|outcome|→|||1<br>_o_|2<br>_o_|3<br>_o_|4<br>_o_|
|utility function||↓||||||
|||||||||
|_you_<br>_U_||||4|3|2|1|
|_MrT_<br>_U_||||1|3|2|4|



and extensive game: 

**==> picture [244 x 201] intentionally omitted <==**

**----- Start of picture text -----**<br>
You<br>not<br>pay<br>pay<br>Mr T<br>Mr T<br>release kill release kill<br>4 2 3 1<br>1 2 3 4<br>**----- End of picture text -----**<br>


## **Exercise 2.2** . 

The game is as follows (“P” stands for promote, “K” for keep (without promoting), “F” for fire): 

**==> picture [362 x 208] intentionally omitted <==**

**----- Start of picture text -----**<br>
A<br>P F<br>B<br>accept K B<br>3 P accept  F 1<br>1 B<br>2<br>2 reject reject reject 3<br>C K C C<br>2<br>P K F 3 P K F P K F<br>1<br>P K F P K F P K F<br>3 2 1 3 2 1 3 2 1<br>1 3 2 1 3 2 1 3 2<br>2 1 3 2 1 3 2 1 3<br>accept<br>**----- End of picture text -----**<br>


**93** 

GAME THEORY – Giacomo Bonanno 

**Exercise 2.3** .  The application of the backward-induction algorithm is shown by double edges in the following games, the first refers to the professional Mr. T and the second to the one-timer. 

**==> picture [244 x 425] intentionally omitted <==**

**----- Start of picture text -----**<br>
You<br>not<br>pay<br>pay<br>Mr T<br>Mr T<br>release kill release kill<br>4 2 3 1<br>1 2 4 3<br>You<br>not<br>pay<br>pay<br>Mr T<br>Mr T<br>release kill release kill<br>4 2 3 1<br>1 2 3 4<br>**----- End of picture text -----**<br>


Thus, against a professional you would pay and against a one-timer you would not pay. With the professional you would get Speedy back, with the one-timer you will hold a memorial service for Speedy. 

**94** 

GAME THEORY – Giacomo Bonanno 

**Exercise 2.4** .  The backward-induction algorithm yields two solutions, shown below. The difference between the two solutions lies in what Player _B_ would do if Player _A_ proposed _F_ . In both solutions the officer is kept without promotion. 

**==> picture [381 x 436] intentionally omitted <==**

**----- Start of picture text -----**<br>
A<br>P F<br>B<br>accept K B<br>accept<br>3<br>1<br>1 B<br>2<br>2 reject reject reject 3<br>C C C<br>2<br>P K F 31 P K F P K F<br>3 2 1 3 2 1 3 2 1<br>1 3 2 1 3 2 1 3 2<br>2 1 3 2 1 3 2 1 3<br>A<br>P F<br>B<br>B<br>accept K<br>accept<br>3<br>1<br>1 B<br>2<br>2 reject reject reject 3<br>C C C<br>2<br>P K F 31 P K F P K F<br>3 2 1 3 2 1 3 2 1<br>1 3 2 1 3 2 1 3 2<br>2 1 3 2 1 3 2 1 3<br>accept<br>accept<br>**----- End of picture text -----**<br>


**95** 

GAME THEORY – Giacomo Bonanno 

**Exercise 2.5** .  The game of Figure 2.2 is reproduced below, with the unique backward-induction solution marked by double edges: 

**==> picture [208 x 152] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>Offer Offer<br>50-50 70-30<br>2 2<br>Accept Reject Accept Reject<br>2 1 3 1<br>3 2 1 2<br>**----- End of picture text -----**<br>


The corresponding strategic form is as follows (for each of Player 2’s strategies, the first element in the pair is what Player 2 would do at her left node and the second element what she would do at her right node). The Nash equilibria are highlighted. One Nash equilibrium, namely (Offer 50-50,(Accept,Reject)), corresponds to the backward induction solution, while the other Nash equilibrium, namely (Offer 70-30,( Reject,Reject)) does not correspond to a backward-induction solution. 

**Player  2** 

|**offer 50-50**<br>**offer 70-30**<br>**Player 1**|(Accept,Accept)<br>(Accept,Reject)<br>(Reject,Accept)<br>(Reject,Reject)|(Accept,Accept)<br>(Accept,Reject)<br>(Reject,Accept)<br>(Reject,Reject)|(Accept,Accept)<br>(Accept,Reject)<br>(Reject,Accept)<br>(Reject,Reject)|(Accept,Accept)<br>(Accept,Reject)<br>(Reject,Accept)<br>(Reject,Reject)|
|---|---|---|---|---|
||2<br>**3**<br>3<br>**1**|2<br>**3**|1<br>**2**|1<br>**2**|
|||1<br>**2**|3<br>**1**|1<br>**2**|



**Exercise 2.6** .  The game of Figure 2.3 is reproduced below with the two backward-induction solutions marked by double edges. 

**==> picture [390 x 195] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 1<br>a b a b<br>2 2 2 2<br>x y x y<br>c d e f c d e f<br>3<br>3<br>2 0 3<br>1 0 1 g h 2 0 3 h<br>1 0 1 g<br>0 2 0<br>0 2 0<br>1 0<br>1 0<br>2 0<br>2 0<br>1 1<br>1 1<br>**----- End of picture text -----**<br>


**96** 

GAME THEORY – Giacomo Bonanno 

The corresponding strategic form is as follows. The Nash equilibria are highlighted. The backward-induction solutions are ( _a_ ,( _c,f_ ), _g_ ) and ( _b_ ,( _c,e_ ), _h_ ) and both of them are Nash equilibria. There are three more Nash equilibria which are not backward-induction solutions, namely ( _a_ ,( _d,f_ ), _g_ ), ( _b_ ,( _c,f_ ), _h_ ) and ( _b_ ,( _d,e_ ), _h_ ). 

|Player _a_<br>1<br>_b_|**_ce_**|**_ce_**|**_ce_**|**Player**<br>**_cf_**|**Player**<br>**_cf_**|**Player**<br>**_cf_**|**2**<br>**_de_**|**2**<br>**_de_**|**2**<br>**_de_**|**_df_**|**_df_**|**_df_**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
||**2**|**1**|**0**|**2**|**1**|**0**|**0**|**0**|**2**|**0**|**0**|**2**|
||**3**|**1**|**0**|**1**|**2**|**1**|**3**|**1**|**0**|**1**|**2**|**1**|



**Player 3:** _**g**_ 

|Player _a_<br>1<br>_b_|**_ce_**|**_ce_**|**_ce_**|**Player**<br>**_cf_**|**Player**<br>**_cf_**|**Player**<br>**_cf_**|**2**<br>**_de_**|**2**<br>**_de_**|**2**<br>**_de_**|**_df_**|**_df_**|**_df_**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
||**2**|**1**|**0**|**2**|**1**|**0**|**0**|**0**|**2**|**0**|**0**|**2**|
||**3**|**1**|**0**|**0**|**0**|**1**|**3**|**1**|**0**|**0**|**0**|**1**|



**Player 3:** _**h**_ 

**Exercise 2.7** .  The game of Exercise 2.2 is reproduced below: 

**==> picture [283 x 163] intentionally omitted <==**

**----- Start of picture text -----**<br>
A<br>P F<br>accept B K B<br>3 P accept  F 1<br>1 B<br>2<br>2 reject reject reject 3<br>C K C C<br>2<br>P K F 3 P K F P K F<br>1<br>P K F P K F P K F<br>3 2 1 3 2 1 3 2 1<br>1 3 2 1 3 2 1 3 2<br>2 1 3 2 1 3 2 1 3<br>accept<br>**----- End of picture text -----**<br>


**(a)** All the possible strategies of Player _B_ are shown in the following table: 

|eposs|ible strategies of P|layer_B_are shown|in the followingta|
|---|---|---|---|
||If A chooses P|If A chooses K|If A chooses F|
|1|accept|accept|accept|
|2|accept|accept|reject|
|3|accept|reject|accept|
|4|accept|reject|reject|
|5|reject|accept|accept|
|6|reject|accept|reject|
|7|reject|reject|accept|
|8|reject|reject|reject|



**97** 

GAME THEORY – Giacomo Bonanno 

- **(b)** Player _C_ has three decision nodes and three choices at each of her nodes. Thus she has 3× 3× 3 = 27 strategies. 

**Exercise 2.8** . 

- **(a)** One backward-induction solution is the strategy profile (( _L W_ , ),( _a_ , _e_ )) shown in the following figure by doubling the corresponding edges. The corresponding backward-induction outcome is the play _La_ with associated payoff vector (2,1). 

**==> picture [322 x 236] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>L R<br>2 2<br>a b c d e<br>1<br>2 4 2 3 W E<br>1 0 0 2<br>1 0<br>2 3<br>**----- End of picture text -----**<br>


The other backward-induction solution is the strategy profile (( _R_ , _W_ ),( _a_ , _d_ )) shown in the following figure. The corresponding backward-induction outcome is the play _Rd_ with associated  payoff vector (3,2). 

**98** 

GAME THEORY – Giacomo Bonanno 

**==> picture [328 x 241] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>L R<br>2 2<br>a b c d e<br>1<br>2 4 2 3 W E<br>1 0 0 2<br>1 0<br>2 3<br>**----- End of picture text -----**<br>


- **(b)** Player 1 has four strategies are: _LW, LE, RW, RE_ . 

- **(c)** Player 2 has six strategies: _ac, ad, ae, bc, bd, be_ . 

- **(d)** The strategic form is as follows: 

2 

|The strate|gic form|is as follo|ws:<br>2||||
|---|---|---|---|---|---|---|
|1<br>_LW_<br>_LE_<br>_RW_<br>_RE_|_ac_|_ad_|_ae_|_bc_|_bd_|_be_|
||2,1|2,1|2,1|4,0|4,0|4,0|
||2,1|2,1|2,1|4,0|4,0|4,0|
||2,0|3,2|1,2|2,0|3,2|1,2|
||2,0|3,2|0,3|2,0|3,2|0,3|



- **(e)** Player 1 does not have a dominant strategy. 

- **(f)** For Player 2 _ae_ is a weakly dominant strategy. 

- **(g)** There is no dominant strategy equilibrium. 

- **(h)** For Player 1 _RE_ is weakly dominated by _RW_ (and _LW_ and _LE_ are equivalent). 

- **(i)** For Player 2 _ac_ is weakly dominated by _ad_ (or _ae_ ), _ad_ is weakly dominated by _ae_ , _bc_ is (strictly or weakly) dominated by every other strategy, _bd_ is weakly dominated by _be_ (and by _ae_ and _ad_ ), _be_ is weakly dominated by _ae_ . Thus the dominated strategies are: _ac_ , _ad_ , _bc, bd_ and _be_ . 

**99** 

GAME THEORY – Giacomo Bonanno 

- **(j)** The iterative elimination of weakly dominated strategies yields the following reduced game (in Step 1 eliminate RE for Player 1 and _ac_ , _ad_ , _bc, bd_ and _be_ for Player 2; in Step 2 eliminate RW for Player 1: 

**==> picture [88 x 54] intentionally omitted <==**

Thus we are left with one of the two backward-induction solutions, namely (( _L W_ , ),( _a_ , _e_ )) but also with (( _L_ , _E_ ),( _a_ , _e_ )) which is not a backward-induction solution. 

- **(k)** The Nash equilibria are highlighted in the following table. There are five Nash equilibria: ( _LW,ac_ ), ( _LE,ac_ ), ( _RW,ad_ ), ( _LW,ae_ ) and ( _LE,ae_ ). 

## 2 

1 

||||2||||
|---|---|---|---|---|---|---|
|_LW_<br>_LE_<br>_RW_<br>_RE_|_ac_|_ad_|_ae_|_bc_|_bd_|_be_|
||2,1|2,1|2,1|4,0|4,0|4,0|
||2,1|2,1|2,1|4,0|4,0|4,0|
||2,0|3,2|1,2|2,0|3,2|1,2|
||2,0|3,2|0,3|2,0|3,2|0,3|



**Exercise 2.9** . **(a)** The extensive game is as follows: 

**==> picture [280 x 172] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>x=6 x=6.5<br>2 2<br>y=2.5 y=3 y=2.5 y=3<br>147.5 117.5 132.5 100<br>25 27.5 12.5 12.5<br>**----- End of picture text -----**<br>


- **(b)** There are two backward-induction solutions. The first is the strategy profile (6,(3,3)) shown in the following figure. The corresponding backwardinduction outcome is given by Firm 1 producing 6 units and Firm 2 producing 3 units with profits 117.5 for Firm 1 and 27.5 for Firm 2. 

**100** 

GAME THEORY – Giacomo Bonanno 

**==> picture [326 x 202] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>x=6 x=6.5<br>2 2<br>y=2.5 y=3 y=2.5 y=3<br>147.5 117.5 132.5 100<br>25 27.5 12.5 12.5<br>**----- End of picture text -----**<br>


> The other backward-induction solution is the strategy profile (6.5,(3,2.5)) shown in the following figure. The corresponding backward-induction outcome is given by Firm 1 producing 6.5 units and Firm 2 producing 2.5 units with profits 132.5 for Firm 1 and 12.5 for Firm 2. 

**==> picture [345 x 213] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>x=6 x=6.5<br>2 2<br>y=2.5 y=3 y=2.5 y=3<br>147.5 117.5 132.5 100<br>25 27.5 12.5 12.5<br>**----- End of picture text -----**<br>


**(c)** The strategic form is as follows. 

**101** 

GAME THEORY – Giacomo Bonanno 

**Firm  2** 

|**6**<br>**6.5**<br>**Firm 1**|**(2.5,2.5)**<br>**(2.5,3)**<br>**(3,2.5)**<br>**(3,3)**|**(2.5,2.5)**<br>**(2.5,3)**<br>**(3,2.5)**<br>**(3,3)**|**(2.5,2.5)**<br>**(2.5,3)**<br>**(3,2.5)**<br>**(3,3)**|**(2.5,2.5)**<br>**(2.5,3)**<br>**(3,2.5)**<br>**(3,3)**|
|---|---|---|---|---|
||147.5<br>**25**|147.5<br>**25**|117.5<br>**27.5**|117.5<br>**27.5**|
||132.5<br>**12.5**|100<br>**12.5**|132.5<br>**12.5**|100<br>**12.5**|



- **(d)** The Nash equilibria are highlighted in the above table. In this game the set of Nash equilibria coincides with the set of backward-induction solutions. 

**Exercise 2.10** .  The game under consideration is the following, where _x_ is an integer: 

**==> picture [156 x 129] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>A B<br>2 2<br>C D E F<br>2 1 1 x<br>5 0 0 2<br>**----- End of picture text -----**<br>


- **(a)** The backward-induction strategy of Player 2 is the same, no matter what _x_ is, namely ( _C,F_ ). Thus the backward induction solutions are as follows. 

   - If _x_ < 2, there is only one: ( _A_ , ( _C,F_ )). 

   - If _x_ = 2 there are two: ( _A_ , ( _C,F_ )) and ( _B_ , ( _C,F_ )). 

   - If _x_ > 2, there is only one: ( _B_ , ( _C,F_ )). 

- **(b)** The strategic form is as follows: 

**Player  2** 

|A<br>B<br>Player 1|CE<br>CF<br>DE<br>DF|CE<br>CF<br>DE<br>DF|CE<br>CF<br>DE<br>DF|CE<br>CF<br>DE<br>DF|
|---|---|---|---|---|
||2<br>**5**|2<br>**5**|1<br>**0**|1<br>**0**|
||1<br>**0**|_x_<br>**2**|1<br>**0**|_x_<br>**2**|



First note that **(** _**A**_ **, (** _**C,E**_ **)) is a Nash equilibrium for every value of** _**x**_ . Now, depending on the value of _x_ the other Nash equilibria are as follows: • If _x_ < 1: ( _A_ , ( _C,F_ )). 

**102** 

GAME THEORY – Giacomo Bonanno 

- If 1 ≤ _x_ < 2, ( _A_ , ( _C,F_ )) and ( _B_ , ( _D,F_ )). 

- If _x_ = 2, ( _A_ , ( _C,F_ )), ( _B_ , ( _C,F_ )) and ( _B_ , ( _D,F_ 

- If _x_ > 2, ( _B_ , ( _C,F_ )) and ( _B_ , ( _D,F_ )). 

**Exercise 2.11** .  Let us find the losing positions. If  player _i_ , with his choice, can bring the sum to **40** then he can win (the other player with her next choice will take the sum to a number between 41 and 47 and then player _i_ can win with his next choice). Working backwards, the previous losing position is **32** (from here the player who has to move will take the sum to a number between 33 and 39 and after this the opponent can take it to 40). Reasoning backwards, the earlier losing positions are **24** , **16** , **8** and **0** . Thus Player 1 starts from a losing position and therefore it is Player 2 who has a winning strategy. The winning strategy is: at every turn, if Player 1’s last choice was _n_ then Player 2 should choose **(8 −** _**n**_ **).** 

**Exercise 2.12** . **(a)** The initial part of the game is shown below. 

**==> picture [268 x 93] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>A2 B2<br>B1<br>2 2 2<br>C3<br>A3 B3 B2 C2 B3<br>B2 C1 C2<br>**----- End of picture text -----**<br>


- **(b)** From G4 Player 1 should move the coin to H5. From there Player 2 has to move it to H6 and Player 1 to H7 and Player 2 to H8 and from there Player 1 wins by moving it to H9. 

- 1 2 1 2 1 2 1 2 1 

- **(c)** _A_ 1→ _B_ 2→ _C_ 3→ _D_ 4→ _E_ 5→ _F_ 5→ _G_ 6 → _H_ 7 → _H_ 8→ _H_ 9 

- 1 2 1 2 1 2 1 2 1 2 

- **(d)** _A_ 1→ _B_ 2→ _C_ 3→ _D_ 4→ _E_ 5→ _F_ 5→ _G_ 6 → _G_ 7 → _H_ 7 → _H_ 8→ _H_ 9 

- **(e)** Using backward induction we can label each cell with a W (meaning that the player who has to move when the coin is there has a winning continuation strategy) or with an L (meaning that the player who has to move when the coin is there can be made to lose). If all the cells that are accessible from a given cell are marked with a W then that cell must be marked  with an L. If from a cell there is an accessible cell marked with an L then that cell should be marked with a W. See the following picture. 

**103** 

GAME THEORY – Giacomo Bonanno 

From the picture it is clear that it is Player 1 who has a winning strategy. The winning strategy of Player 1 is: move the coin to cell B1 and from then on, after every move of Player 2, move the coin to a cell marked L. 

**Exercise 2.13** . **(a)** The game is as follows: 

**==> picture [255 x 264] intentionally omitted <==**

**----- Start of picture text -----**<br>
give up<br>Anna claim<br>0<br>C<br>assert B<br>claim<br>accept<br>Bess C A<br>0<br>challenge and<br>challenge and<br>choose B 1 choose B 2<br>Anna<br>Anna<br>don't don't<br>match match match<br>match<br>\ /<br>on<br>−F C  A−  B  1 − F −F C  − B   − F<br>A 2<br>C  B− B 1 −F C  B− B 2 −F<br>**----- End of picture text -----**<br>


**104** 

GAME THEORY – Giacomo Bonanno 

- **(b)** The backward-induction solution is marked by thick arrows in the above figure. 

- **(c)** The structure of the game is as follows: 

**==> picture [180 x 293] intentionally omitted <==**

**----- Start of picture text -----**<br>
give up<br>Anna claim<br>0<br>C<br>assert B<br>claim<br>accept<br>Bess C A<br>0<br>challenge and<br>choose B<br>Anna<br>don't<br>match<br>match<br>−F C  − B − F<br>A<br>C  B− B −F<br>**----- End of picture text -----**<br>


Suppose that Anna is the legal owner and values the ring more than Bess does: CA > CB.  At the last node Anna will choose “match” if CA > B and “don’t match” if B ≥ CA. In the first case Bess’s payoff will be − _F_ , while in the second case it will be CB − _B_ which is negative since B ≥ CA and CA > CB. Thus in either case Bess’s payoff would be negative. Hence at her decision node Bess will choose “accept” (Bess can get the ring at this stage only if she bids more than the ring is worth to her). Anticipating this, Anna will assert her claim at the first decision node. Thus at the backward-induction solution the ring goes to Anna, the legal owner. The payoffs are CA for Anna and 0 for Bess. **Note that no money changes hands** . 

**105** 

GAME THEORY – Giacomo Bonanno 

- **(d)** Suppose that Bess is the legal owner and values the ring more than Anna does: CB > CA.  At the last node Anna will choose “match” if CA > B and “don’t match” if B ≥ CA. In the first case Bess’s payoff will be − _F_ , while in the second case it will be CB − _B_ , which will be positive as long as CB > B. Hence at her decision node Bess will choose to challenge and bid any amount B such that  CB > B > CA. Anticipating this, at her first decision node Anna will give up (and get a payoff of 0), because if she asserted her claim then her final payoff would be − F. Thus at the backward-induction solution the ring goes to Bess, the legal owner. The payoffs are 0 for Anna and CB for Bess. **Note that no money changes hands** . 

- **(e)** As pointed out above, in both cases no money changes hands at the backward-induction solution. Thus Sabio collects no money at all and both Ann and Bess pay nothing. 

**106** 

GAME THEORY – Giacomo Bonanno 

**==> picture [106 x 119] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>3<br>**----- End of picture text -----**<br>


## General dynamic games 

## **3.1 Imperfect information** 

here are many situations where players have to make decisions with only partial information about previous moves by other players. Here is an T example from my professional experience: in order to discourage copying and cheating in exams, I prepare two versions of the exam, print one version on white paper and the other on pink paper and distribute the exams in such a way that if a student gets, say, the white version then the students on his left and right have the pink version. For simplicity let us assume that there is only one question in the exam. What matters for my purpose is not that the question is indeed different in the two versions, but rather that the students _believe_ that they are different and thus refrain from copying from their neighbors. The students, however, are not naïve and realize that I might be bluffing; indeed, introducing differences between the two versions of the exam involves extra effort on my part. Consider a student who finds himself in the embarrassing situation of not having studied for the final exam and is tempted to copy from his neighbor, whom he knows to be a very good student. Let us assume that, if he does not copy, then he turns in a blank exam; in this case, because of his earlier grades in the quarter, he will get a C; on the other hand, if he copies he will get an A if the two versions are identical but will be caught cheating and get an F if the two versions are slightly different. How can we represent such a  situation? Clearly this is a situation in which decisions are made sequentially: first the Professor decides whether to write identical versions (albeit printed on different-color paper) or different versions and then the Student chooses between copying and leaving the exam blank. We can easily represent this situation using a tree as we did with the case of perfectinformation games, but the crucial element here is the fact that the Student _does not know_ whether the two versions are identical or different. In order to represent this uncertainty (or lack of information) in the mind of the Student, we use the notion of _information set_ . An information set for a player is a collection of decision nodes of that player and the interpretation is that the player does not know at which of these nodes he is making his decision. Graphically, we represent an information set 

**107** 

GAME THEORY – Giacomo Bonanno 

by enclosing the corresponding nodes in  a rounded rectangle. Figure 3.1 represents the situation described above. 

**==> picture [382 x 173] intentionally omitted <==**

**----- Start of picture text -----**<br>
PROFESSOR<br>identical different<br>versions versions<br>STUDENT<br>copy blank copy blank<br>Student Student Student caught Student<br>gets A gets C cheating, gets F gets C<br>**----- End of picture text -----**<br>


**Figure 3.1** 

An extensive form, or frame, with imperfect information 

As usual we need to distinguish between a game-frame and a game. Figure 3.1 depicts a game-frame: in order to obtain a game from it  we need to add a ranking of the outcomes for each player. For the moment we shall ignore payoffs and focus on frames. A game-frame such as the one shown in Figure 3.1 is called an _extensive form (or frame) with imperfect information_ : in this example it is the Student who has imperfect information, or uncertainty, about the earlier decision of the Professor. 

We now give a general definition of extensive form that allows for perfect information (Definition 2.1, Chapter 2) as a special case. The first four items of • Definition 3.1, marked by the bullet symbol , coincide with Definition 2.1; what is new is the additional item marked by the symbol ♦. 

First some additional terminology and notation. Given a directed tree and two nodes _x_ and _y_ we say that _y is a successor of x_ or _x is a predecessor of y_ if there is a sequence of directed edges from _x_ to _y_ (if the sequence consists of a single directed edge then we say that _y is an immediate successor of x_ or _x is the immediate predecessor of y_ ). A _partition_ of a set _H_ is a collection H = { _H_ 1[,...,] _H m_ } ( _m_ ≥ 1) of non-empty subsets of _H_ such that (1) any two elements of H are disjoint (if _H j_ , _H k_ ∈H with _j_ ≠ _k_ then _H j_ ∩ _H k_ = ∅ ) and (2) together the elements of H cover _H_ : _H_ 1 ∪... ∪ _H m_ = _H_ . 

**108** 

GAME THEORY – Giacomo Bonanno 

**Definition 3.1.** A _finite extensive  form  (or frame)  with perfect recall_ consists of the following items. 

- A finite rooted directed tree. 

- A set of players _I_ = {1,..., _n_ } and a function that assigns one player to every decision node. 

- A set of actions _A_ and a function that assigns one action to every directed edge, satisfying the restriction that no two edges out of the same node are assigned the same action. 

- A set of outcomes _O_ and a function that assigns an outcome to every terminal node. 

- ♦ For every player _i_ ∈ _I_ , a partition D _i_ of the set _Di_ of decision nodes assigned to player _i_ (thus D _i_ is a collection of mutually disjoint subsets of _Di_ whose union is equal to _Di_ ). Each element of  D _i_ is called an _information set of player i._ The elements of D _i_ satisfy the following restrictions: 

   - (1) the actions available at any two nodes in the same information set must be the same (that is, for every _D_ ∈D _i_ , if _x_ , _y_ ∈ _D_ then the outdegree of _x_ is equal to the outdegree of _y_ and the set of actions assigned to the directed edges out of _x_ is equal to the set of actions assigned to the directed edges out of _y_ ), 

   - (2) if _x_ and _y_ are two nodes in the same information set then it is not the case that one node is a predecessor of the other, 

   - (3) each player has _perfect recall_ in the sense that if node _x_ ∈ _D_ ∈D _i_ is a predecessor of node _y_ ∈ _D_ ′∈D _i_ (thus, by (2), _D_ ≠ _D_ ′ ), and _a_ is the action assigned to the directed edge out of _x_ in the sequence of edges leading from _x_ ′ 

   - to _y_ , then for every node _z_ ∈ _D_ there is a predecessor _w_ ∈ _D_ such that the action assigned to the directed edge out of _w_ in the sequence of edges leading from _w_ to _z_ is that same action _a_ . 

The perfect-recall restriction says that if a player takes action _a_ at an information set and later on has to move again, then at the later time she remembers that she took action _a_ at that earlier information set (because every node she is uncertain about at the later time comes after taking action _a_ at that information set). Perfect recall can be interpreted as requiring that _a player always remember what she knew in the past and what actions she herself took in the past_ . Figure 3.2 shows two examples of violation of perfect recall. In the frame shown in Panel ( _i_ ) Player 1 first chooses between _a_ and _b_ and then chooses between _c_ and _d_ having forgotten his previous choice: he does not remember _what_ he chose previously. In the frame shown in Panel ( _ii_ ) when Player 2 has to choose between _e_ and _f_ she is uncertain whether this 

**109** 

GAME THEORY – Giacomo Bonanno 

is the first time she moves (left node) or the second time (right node): she is uncertain _whether_ she moved in the past. 

**==> picture [362 x 241] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>1<br>b<br>a<br>2<br>a b<br>d<br>c<br>1<br>c d c d 2<br>e f e f<br>( i )<br>( ii )<br>**----- End of picture text -----**<br>


**Figure 3.2** 

Examples of violations of perfect recall 

If every information set of every player consists of a single node, then the frame is said to be a _perfect-information frame_ : it is easy to verify that, in this case, the last item of Definition 3.1 (marked by the symbol ♦) is trivially satisfied and thus Definition 3.1 coincides with Definition 2.1 (Chapter 2). Otherwise (that is, if at least one player has at least one information set that consists of at least two nodes), the frame is said to have _imperfect information_ . An example of an extensive frame with imperfect information is the one shown in Figure 3.1. We now give two more examples. In order to simplify the figures, when representing an extensive frame we enclose an information set in a rounded rectangle if and only if that information set contains at least two nodes. 

**Example 3.1.** There are three players, Ann, Bob and Carla. Initially, Ann and Bob are in the same room and Carla is outside the room. Ann moves first, chooses either a red card or a black card from a full deck of cards, shows it to Bob and puts it, face down, on the table. Now Carla enters the room and Bob makes a statement to Carla: he either says “Ann chose a Red card” or he says “Ann chose a Black card”; thus Bob could be lying or could be telling the truth. After hearing Bob’s statement Carla guesses the color of the card that was picked by Ann. The card is then turned and if Carla’s guess was correct then Ann and Bob give $1 each to Carla, otherwise Carla gives $1 to each of Ann and Bob. When drawing an 

**110** 

GAME THEORY – Giacomo Bonanno 

extensive frame to represent this situation, it is important to be careful about what Carla knows, when she makes her guess, and what she is uncertain about. The extensive frame is shown in Figure 3.3. 

**==> picture [328 x 333] intentionally omitted <==**

**----- Start of picture text -----**<br>
ANN<br>Red Black<br>BOB BOB<br>Red Black Red Black<br>CARLA<br>Red Black Red Black<br>− −<br>$1 $1 $1 $1<br>− −<br>$1 $1 $1 $1<br>− −<br>$2 $2 $2 $2<br>CARLA<br>Red Black Red Black<br>− −<br>$1 $1 $1 $1<br>− −<br>$1 $1 $1 $1<br>− −<br>$2 $2 $2 $2<br>**----- End of picture text -----**<br>


**Figure 3.3** 

The extensive form, or frame, representing Example 3.1. 

Carla’s top information set captures the situation she is in after hearing Bob say “Ann chose a red card” and not knowing if he is telling the truth (left node) or he is lying (right node). Carla’s bottom information set captures the alternative situation where she hears Bob say “Ann chose a black card” and does not know if he is lying (left node) or telling the truth (right node). In both situations Carla knows something, namely what Bob tells her, but lacks information about something else, namely what Ann chose. The fact that Bob knows the color of the card chosen by Ann is captured by giving Bob two information sets, each consisting of a single node: Bob’s left node represents the situation he is in when he sees that Ann picked a red card, while his right node represents the situation he is in when he sees that Ann picked a black card. 

**111** 

GAME THEORY – Giacomo Bonanno 

**Example 3.2.** Yvonne and Fran were both interviewed for the same job, but only one person can be hired. The employer told each candidate: “don’t call me, I will call you if I want to offer you the job”. He also told them that he desperately needs to fill the position and thus, if turned down by one candidate, he will automatically make the offer to the other candidate, without revealing whether he is making a first offer or a “recycled” offer.  This situation is represented in the extensive frame shown in Figure 3.4. 

**==> picture [198 x 276] intentionally omitted <==**

**----- Start of picture text -----**<br>
yes no yes<br>Yvonne<br>first call<br>Yvonne<br>no<br>no<br>Employer<br>first call<br>Fran<br>Fran<br>yes yes no<br>**----- End of picture text -----**<br>


**Figure 3.4** 

The extensive form, or frame, representing Example 3.2. 

As before, in order to obtain a game from an extensive frame all we need to do is add a ranking of the outcomes for each player. As usual, the best way to represent such rankings is by means of an ordinal utility function for each player and thus represent an extensive-form game by associating a vector of utilities with each terminal node. For instance, expanding on Example 3.2, suppose that the employer only cares about whether the position is filled or not,  prefers filling the position to not filling it, but is indifferent between filling it with Yvonne or with Fran; thus we can assign a utility of 1 for the employer to every outcome where one of the two candidates accepts the offer and a utility of 0 to every other outcome. Yvonne’s favorite outcome is to be hired if she was the recipient of the first call by the employer; her second best outcome is not to be hired and her worst outcome is to 

**112** 

GAME THEORY – Giacomo Bonanno 

accept a recycled offer (in the latter case Fran would have a blast telling Yvonne “You took that job?! It was offered to me but I turned it down. Who, in her right mind, would want that job? What’s wrong with you?!”). Thus for Yvonne we can use utilities of 2 (if she accepts a first offer), 1 (if she is not hired) and 0 (if she accepts a recycled offer). Finally, suppose that Fran has preferences similar (but symmetric) to Yvonne’s. Then the extensive frame of Figure 3.4 gives rise to the extensive game shown in Figure 3.5. 

**==> picture [271 x 366] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 0 1 Employer's utility<br>0 1 2 Yvonne's utility<br>1 1 1 Fran's utility<br>yes no yes<br>Yvonne<br>first call<br>Yvonne<br>no<br>no<br>Employer<br>first call<br>Fran<br>Fran<br>yes yes no<br>1 1 0<br>1 1 1<br>2 0 1<br>**----- End of picture text -----**<br>


**Figure 3.5** 

A game based on the extensive form of Figure 3.4. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 3.E.1 of Appendix 3.E at the end of this chapter. 

**113** 

GAME THEORY – Giacomo Bonanno 

## **3.2. Strategies** 

The notion of strategy for general extensive games is the same as before: a strategy for Player _i_ is a complete, contingent plan that covers all the possible situations Player _i_ might find herself in. In the case of a perfect-information game a “possible situation” for a player is a decision node of that player; in the general case, where there may be imperfect information, a “possible situation” for a player is an _information set_ of that player. The following definition reduces to Definition 2.4 (Chapter 2) if the game is a perfect-information game (where each information set consists of a single node). 

**Definition 3.2.** A _strategy_ for a player in an extensive-form game is a list of choices, one for every information set of that player. 

For example, in the game of Figure 3.5, Yvonne has only one information set and thus a strategy for her is what to do at that information set, namely either say Yes or say No. Yvonne cannot make the plan “if the employer calls me first I will say Yes and if he calls me second I will say No”, because when she receives the call she is not told if this is a first call or a recycled call and thus she cannot make her decision depend on information she does not have. 

As in the case of perfect-information games, the notion of strategy allows us to associate with every extensive-form game a strategic-form game. For example, the strategic form associated with the game of Figure 3.5 is shown in Table 3.6 with the Nash equilibria highlighted. 

|**first call**<br>**Yvonne**<br>**first call**<br>**Fran**<br>**Employer**|**Yes**<br>**Yvonne**|**Yes**<br>**Yvonne**|**Yes**<br>**Yvonne**|**No**|**No**|**No**|
|---|---|---|---|---|---|---|
||**1**|**2**|**1**|**1**|**1**|**0**|
||**1**|**1**|**2**|**1**|**1**|**2**|
||**Fran:**|||**Yes**|||



|**first call**<br>**Yvonne**<br>**first call**<br>**Fran**<br>**Employer**|**Yes**<br>**Yvonne**|**Yes**<br>**Yvonne**|**Yes**<br>**Yvonne**|**No**|**No**|**No**|
|---|---|---|---|---|---|---|
||**1**|**2**|**1**|**0**|**1**|**1**|
||**1**|**0**|**1**|**0**|**1**|**1**|
||**Fran:**|||**No**|||



## **Table 3.6** 

The strategic form of the game of Figure 3.5 with the Nash equilibria highlighted. 

**114** 

GAME THEORY – Giacomo Bonanno 

As another example, consider the extensive form of Figure 3.3 and view it as a game by assuming that each player is selfish and greedy (only cares about how much money he/she gets and prefers more money to less). Then the associated strategic forms is shown in Table 3.7, where Bob’s strategy ( _x_ , _y_ ) means “I say _x_ if Ann chose a black card and I say _y_ if Ann chose a red card”. Thus (R,B) means “if Ann chose a black card I say Red and if Ann chose a red card I say Black” (that is, Bob plans to lie in both cases). Similarly, Carla’s strategy ( _x_ , _y_ ) means “I guess _x_ if Bob tells me Black and I guess _y_ if Bob tells me Red”. Thus (B,R) means “if Bob tells me Black I guess Black and if Bob tells me Red I guess Red” (that is, Carla plans to repeat what Bob says). 

|||B,B|||BOB<br>R,R          B,R|BOB<br>R,R          B,R|BOB<br>R,R          B,R|BOB<br>R,R          B,R||R,B|||B,B|B,B||R,R          B,R<br>BOB||R,B|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|A|B|-1,-1,2|||-1,-1,2|||-1,-1,2||-1,-1,2|A|B||1,1,-2||1,1,-2<br>1,1,-2||1,1,-2|
|N|||||||||||N||||||||
|N|R|1,1,-2|||1,1,-2|||1,1,-2||1,1,-2|N|R|-1,-1,2|||-1,-1,2<br>-1,-1,2||-1,-1,2|
||||CARLA: B,|||||B||||||||CARLA: R, R|||



||||||BOB|BOB|BOB|||||||||BOB|BOB|BOB||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||B,B||R,R|||B,R|||R,B|||B,B|||R,R||B,R|||R,B|
|A|B|-1,-1,2||1,1,-2|||-1,-1,2|||1,1,-2|A|B|1,1,-2||-1,-1,2|||1,1,-2|||-1,-1,2|
|N|||||||||||N|||||||||||
|N|R|1,1,-2||-1,-1,2|||-1,-1,2|||1,1,-2|N|R|-1,-1,2|||1,1,-2||1,1,-2|||-1,-1,2|
||||CARLA:|||B, R|||||||||CARLA:|||R, B||||



**Table 3.7** 

The strategic form of the game of Figure 3.3. 

In order to “solve” an extensive-form game we could simply construct the associated strategic-form game and look for the Nash equilibria. However, we saw in Chapter 2 that in the case of perfect-information games not all Nash equilibria of the associated strategic form can be considered “rational solutions” and we introduced the notion of backward induction to select the “reasonable” Nash equilibria. What we now need is a generalization of the notion of backward induction that can be applied to general extensive-form games. This generalization is called _subgame-perfect equilibrium_ . First we need to define the notion of subgame. 

**115** 

GAME THEORY – Giacomo Bonanno 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 3.E.2 of Appendix 3.E at the end of this chapter. 

## **3.3. Subgames** 

Roughly speaking, a subgame of an extensive-form game is a portion of the game that could be a game in itself. What we need to be precise about is the meaning of “portion of the game”. 

**Definition 3.3.** A _proper subgame_ of an extensive-form game is obtained as follows: 

- **(1)** start from a decision node _x,_ different from the root, whose information set consists of node _x_ only and enclose in an oval node _x_ itself and all its successors, 

- **(2)** if the oval does not “cut” any information sets (that is, there is no information set _S_ and two nodes _y_ , _z_ ∈ _S_ such that _y_ is a successor of _x_ while _z_ is not) then what is included in the oval is a proper subgame, otherwise it is not. 

The reason why we use the qualifier ‘proper’ is that one could start from the root, in which case one would end up taking the entire game and consider this as a (trivial) subgame (just like any set is a subset of itself; a proper subgame is analogous to a proper subset). 

Consider, for example, the extensive-form game of Figure 3.8 below. There are three possible starting points for identifying a proper subgame: nodes _x_ , _y_ and _z_ (the other nodes fail to satisfy condition (1) of Definition 3.3). 

- Starting from node _x_ and including all of its successors, we do indeed obtain a proper subgame, which is the portion included in the blue oval on the left. 

- Starting from node _y_ and including all of its successors we obtain the portion of the game that is included in the red oval on the right; in this case, condition (2) of Definition 3.3 is violated, since we are cutting the top information set of Player 3; hence the portion of the game inside the red oval is _not_ a proper subgame. 

- _z_ 

- Finally, starting from node and including all of its successors, we do obtain a proper subgame, which is the portion included in the purple oval at the bottom. 

**116** 

GAME THEORY – Giacomo Bonanno 

Thus the game of Figure 3.8 has two proper subgames. 

**==> picture [407 x 323] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>R y U 4<br>1<br>L D 2<br>3 c 1 x a 3 a 1<br>1 2<br>2 d b b 4<br>0<br>4 2<br>4 0<br>proper z 2 3<br>subgame not a<br>e f subgame<br>3<br>g h g h<br>proper<br>4 3 2 1<br>3 2 0 1 subgame<br>0 1 2 0<br>**----- End of picture text -----**<br>


**Figure 3.8** 

An extensive-form game and its proper subgames. 

**Definition 3.4.** A  proper subgame of an extensive-form game is called _minimal_ if it does not strictly contain another proper subgame (that is, if there is no other proper subgame which is contained in it and does not coincide with it). 

For example, the game shown in Figure 3.9 below has three proper subgames, one starting at node _x_ , another at node _y_ and the third at node _z_ . The ones starting at nodes _x_ and _z_ are minimal subgames, while the one that starts at node _y_ is _not_ a minimal subgame, since it contains the one that starts at node _z_ . 

**117** 

**==> picture [394 x 692] intentionally omitted <==**

**----- Start of picture text -----**<br>
GAME THEORY – Giacomo Bonanno<br>1<br>a<br>b<br>2 2<br>x y<br>c d e f<br>3 3<br>g h g h A B A B<br>1<br>z<br>2 3 6 2 C D 0 3 0<br>2 0 3 1 2 2 0<br>3 2 1 2 0 1 1<br>2<br>E F E F<br>3 1 1 1<br>0 1 1 0<br>4 1 6 8<br>Figure 3.9<br>An extensive-form game with three proper subgames, two of which are minimal.<br> This is a good time to test your understanding of the concepts introduced in<br>this section, by going through the exercises in Section 3.E.3 of Appendix 3.E at the<br>end of this chapter.<br>[>]<br>118<br>**----- End of picture text -----**<br>


GAME THEORY – Giacomo Bonanno 

## **3.4. Subgame-perfect equilibrium** 

A subgame-perfect equilibrium of an extensive-form game is a Nash equilibrium of the entire game which remains an equilibrium in every proper subgame. Consider an extensive-form game and let _s_ be a strategy profile for that game. Let _G_ be a proper subgame. Then the _restriction of s to G,_ denoted by _s_ | _G_ , is that part of _s_ which prescribes choices at every information set of _G_ and only at those information sets. For example, consider the extensive-form game of Figure 3.9 

**==> picture [403 x 100] intentionally omitted <==**

**Definition 3.5.** Given an extensive-form game, let _s_ be a strategy profile for the entire game. Then _s_ is a _subgame-perfect equilibrium_ if 

(1) _s_ is a Nash equilibrium of the entire game and 

(2) for every proper subgame _G_ , _s_ | _G_ (the restriction of _s_ to _G_ ) is a Nash equilibrium of _G._ 

For example, consider again the extensive-form game of Figure 3.9 and the strategy profile _s_ = (( _a_ , _C_ ),( _d_ , _f_ , _E_ ),( _h_ , _B_ )) . Then _s_ is a Nash equilibrium of the entire game: Player 1’s payoff is 2 and, if he were to switch to any strategy where he plays _b,_ his payoff would be 0; Player 2’s payoff is 1 and if she were to switch to any strategy where she plays _c_ her payoff would be 0; Player 3’s payoff is 2 and if he were to switch to any strategy where he plays _g_ his payoff would be 0. However, _s_ is not a subgame-perfect equilibrium, because the restriction of _s_ to the proper subgame that starts at node _z_ of Player 1, namely ( _C_ , _E_ ) , is not a Nash equilibrium of that subgame: in that subgame, for Player 2 the unique best reply to _C_ is _F_ . 

One way of finding the subgame-perfect equilibria of a given game is to first find the Nash equilibria and then, for each of them, check if it satisfies condition (2) of Definition 3.5. However, this is not a practical way to proceed. A quicker and easier way is to apply the following algorithm, which generalizes the backwardinduction algorithm for games with perfect information (Definition 2.3, Chapter 2). 

**119** 

GAME THEORY – Giacomo Bonanno 

**Definition 3.6.** Given an extensive-form game, the _subgame-perfect equilibrium algorithm_ is the following procedure. 

1. Start with a minimal proper subgame and select a Nash equilibrium of it. 

2. Delete the selected proper subgame and replace it with the payoff vector associated with the selected Nash equilibrium, making a note of the strategies that constitute the Nash equilibrium. This yields a smaller extensive-form game. 

3. Repeat Steps 1 and 2 in the smaller game so obtained. 

For example, let us apply the algorithm  to the game of Figure 3.9. Begin with the proper subgame that starts at node _x_ of Player 2, shown below with its associated strategic form, where the unique Nash equilibrium ( _d_ , _h_ ) is highlighted. Note that this is a game only between Players 2 and 3 and thus in Figure 3.10 we only show the payoffs of these two players. 

**==> picture [397 x 230] intentionally omitted <==**

**----- Start of picture text -----**<br>
2<br>c d<br>Player 3<br>3 g h<br>c 2 3 0 2<br>g h g h Player 2<br>d 3 1 1 2<br>2 0 3 1<br>3 2 1 2<br>**----- End of picture text -----**<br>


## **Figure 3.10** 

A minimal proper subgame of the game of Figure 3.9 and its strategic form. 

Now we delete the proper subgame, thereby turning node _x_ into a terminal node to which we attach the full payoff vector associated, in the original game, with the 

**120** 

GAME THEORY – Giacomo Bonanno 

terminal node following history _adh_ , namely (2,1,2). Hence we obtain the smaller game shown in Figure 3.11. 

**==> picture [374 x 280] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a b<br>2<br>2<br>e f<br>(d,h) 1<br>2<br>3<br>A B A B<br>1<br>0 3 0<br>C D<br>2 2 0<br>0 1 1<br>2<br>E F E F<br>3 1 1 1<br>0 1 1 0<br>4 1 6 8<br>**----- End of picture text -----**<br>


**Figure 3.11** 

The reduced game after replacing a proper minimal subgame in the game of Figure 3.9. 

Now, in the reduced game of Figure 3.11 we select the only minimal proper subgame, namely the one that starts at the bottom decision node of Player 1. This subgame is shown in Figure 3.12 together with its associated  strategic form. The unique Nash equilibrium of that subgame is ( _C_ , _F_ ) . 

**121** 

GAME THEORY – Giacomo Bonanno 

**==> picture [402 x 216] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>C D Player 3<br>E F<br>2<br>C 3 0 1 1<br>E F E F Player 2<br>D 1 1 1 0<br>3 1 1 1<br>0 1 1 0<br>**----- End of picture text -----**<br>


**Figure 3.12** 

A minimal proper subgame of the game of Figure 3.11 and its strategic form. 

Then, in the reduced game of Figure 3.11, we replace the selected proper subgame with the payoff vector associated with the history _beACF_ , namely (1,1,1), thus obtaining the smaller game shown in Figure 3.13. 

**==> picture [379 x 252] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>b<br>a 2<br>e f<br>2<br>(d,h) 1 3<br>2<br>A B A B<br>1 0 3 0<br>(C,F) 1 2 2 0<br>1 0 1 1<br>**----- End of picture text -----**<br>


**Figure 3.13** 

The reduced game after replacing a proper minimal subgame in the game of Figure 3.11. 

**122** 

GAME THEORY – Giacomo Bonanno 

The game of Figure 3.13 has a unique proper  subgame, which has a unique Nash equilibrium, namely ( _f_ , _A_ ) . Replacing the subgame with the payoff vector associated with the history _bfA_ we get the following smaller game. 

**==> picture [366 x 185] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>b<br>a<br>3<br>2 (f,A)<br>(d,h) 1 2 (C,F)<br>1<br>2<br>**----- End of picture text -----**<br>


**Figure 3.14** 

The reduced game after replacing the subgame in the game of Figure 3.13. 

In the reduced game of Figure 3.14 the unique Nash equilibrium is _b_ . Now patching together the choices selected during the application of the algorithm we get the following subgame-perfect equilibrium for the game of Figure 3.9: (( _b_ , _C_ ),( _d_ , _f_ , _F_ ),( _h_ , _A_ )) . 

As a second example, consider the game of Figure 3.15, which reproduces the game of Figure 3.8. 

**123** 

GAME THEORY – Giacomo Bonanno 

**==> picture [381 x 370] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>R y U 4<br>1<br>D 2<br>L<br>3 c 1 x a 3 a 1<br>1 2<br>2 d b b 4<br>0<br>2<br>4<br>0<br>4<br>3<br>z 2<br>e f<br>3<br>g h g h<br>4 3 2 1<br>3 2 0 1<br>0 1 2 0<br>**----- End of picture text -----**<br>


**Figure 3.15** Reproduction of the game of Figure 3.8. 

Begin with the subgame that starts at node _x_ and replace it with the payoff vector _z_ (3,1,2). Next replace the subgame that starts at node with the payoff vector (3,2,1) which corresponds to the Nash equilibrium ( _e,h_ ) of that subgame, so that the game is reduced to the one shown in Figure 3.16, together with its strategic form. 

**124** 

GAME THEORY – Giacomo Bonanno 

**==> picture [396 x 504] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>R U<br>4<br>1<br>L D 2<br>a 3 a<br>3 1<br>( c ) 1 2<br>2 b b 4<br>3 2<br>( e,h ) 2 0<br>1 3<br>Player 2<br>U D<br>L 3 1 2 3 1 2<br>Player  1 R 4 1 2 1 2 4<br>Player 3:   a<br>Player 2<br>U D<br>L 3 2 1 3 2 1<br>Player  1 R 4 1 2 2 0 3<br>Player 3:  b<br>**----- End of picture text -----**<br>


**Figure 3.16** 

The game of Figure 3.15 reduced after solving the proper subgames and the associated strategic form with the Nash equilibria highlighted. 

**125** 

GAME THEORY – Giacomo Bonanno 

The reduced game of Figure 3.16 has two Nash equilibria: ( _L,D,a_ ) and ( _R,U,b_ ). Thus the game of Figure 3.15 has two subgame-perfect equilibria: 

**==> picture [330 x 48] intentionally omitted <==**

**Remark 3.1.** As shown in the last example, it is possible that – when applying the subgame-perfect equilibrium algorithm – one encounters a proper subgame or a reduced game that has several Nash equilibria. In this case one Nash equilibrium must be selected to continue the procedure and in the end one obtains one subgame-perfect equilibrium. One then has to repeat the procedure by selecting a different Nash equilibrium and thus obtain a different subgameperfect equilibrium, and so on. This is similar to what happens with the backward-induction algorithm in perfect-information games. 

**Remark 3.2.** It is also possible that – when applying the subgame-perfect equilibrium algorithm – one encounters a proper subgame or a reduced game that has no Nash equilibria.12 In such a case the game under consideration does not have any subgame-perfect equilibria. 

**Remark 3.3.** When applied to perfect-information games, the notion of subgame-perfect equilibrium coincides with the notion of backward-induction solution. Thus subgame-perfect equilibrium is a generalization of backward induction. 

**Remark 3.4.** For extensive-form games that have no proper subgames (for example, the game of Figure 3.3) the set of Nash equilibria coincides with the set of subgame-perfect equilibria. In general, however, the notion of subgameperfect equilibrium is a refinement of the notion of Nash equilibrium. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 3.E.4 of Appendix 3.E at the end of this chapter. 

> 12 We will see in Part II that, when payoffs are cardinal and one allows for mixed strategies, then every finite game has at least one Nash equilibrium in mixed strategies. 

**126** 

GAME THEORY – Giacomo Bonanno 

## **3.5. Games with chance moves** 

So far we have only considered games where the outcomes do not involve any uncertainty.  As a way of introducing the topic discussed in Part II, in this section we consider games where uncertain, probabilistic events are incorporated in the extensive form. 

We begin with an example. There are three cards, one black and two red. They are shuffled  well and put face down on the table. Adele picks the top card, looks at it without showing it to Ben and then tells Ben either “the top card is black” or “the top card is red”: she could be telling the truth or she could be lying. Ben then has to guess the true color of the top card. If he guesses correctly he gets $9 from Adele, otherwise he gives her $9. How can we represent this situation? Whether the top card is black or red is not the outcome of a player’s decision, but the outcome a random event, namely the shuffling of the cards. In order to capture this random event we introduce a fictitious player called _Nature_ or _Chance_ . We assign a probability distribution to Nature’s “choices”. In this case, since one card is black and the other two are red, the probability that the top card is black is 13[ and the ] probability that the top card is red is 23[. Note that we don’t  assign payoffs to ] Nature and thus the only real players are Adele and Ben. The situation can be represented as shown in Figure 3.17, where the numbers associated with the terminal nodes are dollar amounts. 

**==> picture [299 x 300] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>Black Red<br>1/ 3 2/ 3<br>ADELE ADELE<br>Red Red<br>BEN<br>Black Red Red Black<br>Black<br>Black<br>−9   9 −9   9<br>  9 −9   9 −9<br>BEN<br>Black<br>Black Red Red<br>−9   9   9 −9<br>  9 −9 −9   9<br>Figure 3.17<br>**----- End of picture text -----**<br>


An extensive form with a chance move. 

**127** 

GAME THEORY – Giacomo Bonanno 

Clearly, the notion of strategy is not affected by the presence of chance moves. In the game of Figure 3.17 Adele has four strategies and so does Ben. However, we do encounter a difficulty when we try to write the associated strategic form. For example, consider the following strategy profile: (( _B_ , _R_ ),( _B_ , _B_ )) where Adele’s strategy is to be truthful (say Black if she sees a black card and Red if she sees a red card) and Ben’s strategy is to guess Black no matter what Adele says. What is the outcome in this case? It depends on what the true color of the top card is and thus the outcome is a probabilistic one: 

**==> picture [303 x 47] intentionally omitted <==**

We call such probabilistic outcomes _lotteries_ . In order to convert the game-frame into a game we need to specify how the players rank probabilistic outcomes. Consider the case where Adele is selfish and greedy, in the sense that she only cares about her own wealth and she prefers more money to less. Then, from her point of view, the above probabilistic outcome reduces to the following monetary lottery −  $9 $9   1 2  . If Ben is also selfish and greedy, then he views the same outcome as  3 3  −  $9 $9  the lottery  1 2  .  3 3  

How do we convert a lottery into a payoff or utility? The general answer to this question will be provided in Chapter 4. Here we consider one possibility, which is particularly simple. 

**==> picture [384 x 66] intentionally omitted <==**

**==> picture [130 x 16] intentionally omitted <==**

**==> picture [400 x 34] intentionally omitted <==**

$ 5( 15 ) +15( 52 ) + 25( 25 ) = $(1+ 6 +10) = $17 and the expected value of the lottery −  $9 $9   1 2  is $3. We call lotteries whose outcomes are sums of money, _money_  3 3  _lotteries._ 

**128** 

GAME THEORY – Giacomo Bonanno 

**Definition 3.8.** A player is defined to be _risk neutral_ if she considers a money lottery to be just as good as its expected value. Hence a risk neutral person ranks money lotteries according to their expected value. 

**==> picture [403 x 34] intentionally omitted <==**

 $16   $0 $32 $48 _L_ 2 =  1  and _L_ 3 =  58 18 14  . The expected value of _[L]_ 1[ is $17 and the ] expected value of both _L_ 2 and _L_ 3 is $16. Thus a risk-neutral player would have the following ranking: _L_ 1 ≻ _L_ 2 ∼ _L_ 3 , that is, she would prefer _[L]_ 1[ to ] _[L]_ 2[ and be ] indifferent between _[L]_ 2[ and ] _[L]_ 3[.  ] 

For a selfish and greedy player who is risk neutral we can take the expected value of a money lottery as the utility of that lottery. For example, if we make the assumption that, in the extensive form of Figure 3.17, Adele and Ben are selfish, greedy _and risk neutral_ then we can associate a strategic-form game to it as shown in Table 3.18. Note that inside each cell we have two numbers: the first is the utility (= expected  value) of the underlying money lottery as perceived by Adele and the second number is the utility (= expected value) of the underlying money lottery as perceived by Ben. 

## Ben 

||Ben|Ben|Ben|Ben|
|---|---|---|---|---|
|_BB_<br>_BR_<br>_RB_<br>_RR_<br>Adele|_RB_<br>_RR_<br>_BB_<br>_BR_||||
||3<br>−3|−3<br>3|3<br>−3|−3<br>3|
||3<br>−3|9<br>−9|−9<br>9|−3<br>3|
||3<br>−3|−9<br>9|9<br>−9|−3<br>3|
||3<br>−3|3<br>−3|−3<br>3|−3<br>3|



## **Figure 3.18** 

The strategic form of the game of Figure 3.17 when the two players are selfish, greedy and risk neutral. The first element of Adele’s strategy is what she says if she sees a black card and the second element what she says if she sees a red card. The first element of Ben’s strategy is what he guesses if Adele says “Red”, the second element what he guesses if Adele says “Black”. 

**129** 

GAME THEORY – Giacomo Bonanno 

We conclude this section with one more example. 

**Example 3.3.** There are three unmarked, opaque envelopes. One contains $100, one contains $200 and the third contains $300. They are shuffled well and then one envelope is given to Player 1 and another is given to Player 2 (the third one remains on the table). Player 1 opens her envelope and checks its content without showing it to Player 2. Then she either says “pass”, in which case each player gets to keep his/her envelope, or she asks Player 2 to trade his envelope for hers. Player 2 is not allowed to see the content of his envelope and has to say either Yes or No. If he says No, then the two players get to keep their envelopes. If Player 2 says Yes, then they trade envelopes and the game ends. Each player is selfish, greedy and risk neutral. 

This situation is represented by the extensive-form game shown in Figure 3.19, where (100,200) means that Player 1 gets the envelope with $100 and Player 2 gets the envelope with $200, etc.; P stands for “pass” and T for “suggest a trade”; Y for “Yes” and N for “No”. 

**==> picture [394 x 252] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE (all choices have an equal<br>probability of 1/6)<br>P 1 1 1<br>P<br>T P T T P P P<br>T<br>100 T T<br>200 100 200 200 300 300<br>300 100 300 100 200<br>2<br>Y N Y N Y N Y N Y N Y N<br>200 100 300 100 100 200 300 200 100 300 200 300<br>100 200 100 300 200 100 200 300 300 100 300 200<br>(100,200) (300,200)<br>(100,300)<br>(200,100) (200,300) (300,100)<br>**----- End of picture text -----**<br>


**Figure 3.19** The extensive-form game of Example 3.3 

In this game Player 1 has eight strategies. One possible strategy is: “if I get $100 I will pass, if I get $200 I will propose a trade, if I get $300 I will pass”: we will use the 

**130** 

GAME THEORY – Giacomo Bonanno 

shorthand PTP for this strategy. Similarly for the other strategies. Player 2 has only two strategies: Yes and No. The strategic form associated with the game of Figure 3.19 is shown in Table 3.20, where the Nash equilibria are highlighted. 

**==> picture [400 x 314] intentionally omitted <==**

**----- Start of picture text -----**<br>
Player 2<br>Y N<br>P  PPP 200 , 200 200 , 200<br>l  PPT 150 , 250 200 , 200<br>a  PTP 200 , 200 200 , 200<br>y  PTT 150 , 250 200 , 200<br>e  TPP 250 , 150 200 , 200<br>r  TPT 200 , 200 200 , 200<br>TTP 250 , 150 200 , 200<br>1<br>oa TTT 200 , 200 200 , 200<br>Table 3.20<br>The strategic form of the game of Figure 3.19<br>How did we get those payoffs? Consider,  for example, the first cell. Given the<br>strategies PPP and Y, the outcomes are ($100,$200) with probability 1/6,<br>($100,$300) with probability 1/6, ($200,$100) with probability 1/6, ($200,$300)<br>with probability 1/6, ($300,$100) with probability 1/6, ($300,$200) with<br>probability 1/6. Being risk neutral,  Player 1  views his corresponding money<br>lottery as equivalent to getting its expected value  $(100 + 100 + 200 + 200 + 300<br>+ 300) (1/6) = $200. Similarly for Player 2 and for the other cells.<br>**----- End of picture text -----**<br>


Since the game of Figure 3.19 has no proper subgames, all the Nash equilibria are also subgame-perfect equilibria. Are some of the Nash equilibria more plausible than others? For Player 1 all the strategies are weakly dominated, except for TPP and TTP.  Elimination of the weakly dominated strategies leads to a game where Y is strictly dominated for Player 2. Thus one could argue that (TPP, N) and (TTP, N) are the most plausible equilibria; in both of them Player 2 refuses to trade. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 3.E.5 of Appendix 3.E at the end of this chapter. 

**131** 

GAME THEORY – Giacomo Bonanno 

## **Appendix 3.E: Exercises** 

## **3.E.1. Exercises for Section 3.1: Imperfect information** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 3.1** . Amy and Bill simultaneously write a bid on a piece of paper. The bid can only be either $2 or $3. A referee then looks at the bids, announces the amount of the lowest bid (without revealing who submitted it) and invites Amy to pass or double her initial bid. If Amy’s final bid and Bill’s bid are equal then Bill gets the object (and pays his bid), otherwise Amy gets the object (and pays her bid). Represent this situation by means of two alternative extensive frames. **Note** : (1) when there are simultaneous moves we have a choice as to which player we select as moving first: the important thing is that the second player does not know what the first player did; (2) when representing, by means of information sets, what a player is uncertain about, we typically assume that a player is smart enough to deduce relevant information, even if that information is not explicitly given to her. 

**Exercise 3.2** . Consider the following situation. An incumbent monopolist decides at date 1 whether to build a small plant or a large plant. At date 2 a potential entrant observes the plant built by the incumbent and decides whether or not to enter. If she does not enter then her profits are 0 while the incumbent’s profits are $25 million with a small plant and $20 million with a large plant. If the potential entrant decides to enter, she pays a cost of entry equal to $ _K_ million and at date 3 the two firms **simultaneously** decide whether to produce high output or low output. The profits of the firms are as follows (these figure do **not** include the cost of entry for the entrant; thus you need to subtract that cost for the entrant). In each cell, the first number is the profit of the entrant in millions of dollars and the second is the profit of the incumbent. 

|||incumbent|incumbent|||incumbent|incumbent|
|---|---|---|---|---|---|---|---|
|Entrant||low<br>output|high<br>output|Entrant||low<br>output|high<br>output|
||low<br>output|10 , 10|7 , 7||low<br>output|10 , 7|5 , 9|
||high<br>output|7 , 6|4 , 3||high<br>output|7 , 3|4 , 5|
||If incumbent has smallplant||||If incumbent has largeplant|||



Draw an extensive form that represents this situation. 

**132** 

GAME THEORY – Giacomo Bonanno 

## **3.E.2. Exercises for Section 3.2: Strategies** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 3.3** . Write the strategic-form game-frame of the extensive form of Exercise 3.1 (that is, instead of writing payoffs in each cell you write the outcome). Verify that the strategic forms of the two possible versions of the extensive form are identical. 

**Exercise 3.4** . Consider the extensive-form game of Exercise 3.2. 

**(a)** Write down in words one of the strategies of the potential entrant. 

**(b)** How many strategies does the potential entrant have? 

**(c)** Write the strategic-form game associated with the extensive-form game. 

**(d)** Find the Nash equilibria for the case where _K_ = 2. 

## **3.E.3. Exercises for Section 3.3: Subgames** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 3.5** . How many proper subgames does the extensive form of Figure 3.3 have? 

**Exercise 3.6** . How many proper subgames does the extensive game of Figure 3.5 have? 

**Exercise 3.7** . **(a)** How many proper subgames does the extensive game of Figure 2.3 (Chapter 2) have? **(b)** How many of those proper subgames are minimal? 

**133** 

GAME THEORY – Giacomo Bonanno 

## **3.E.4. Exercises for Section 3.4: Subgame-perfect equilibrium** 

**Exercise 3.8** . Find the Nash equilibria and the subgame-perfect equilibria of the following game. 

**==> picture [181 x 181] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>B<br>A 1<br>4<br>2<br>3<br>C D<br>3<br>E F E F<br>0 2 3 0<br>2 3 3 0<br>1 0 0 2<br>**----- End of picture text -----**<br>


**Exercise 3.9** . Find the Nash equilibria and the subgame-perfect equilibria of the following game. 

**==> picture [323 x 248] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>B 2<br>D<br>A<br>4<br>3 C 3<br>2<br>E F<br>2 1<br>4<br>G H G H<br>3<br>2 2 4 0<br>2 0 5 6<br>4 1 3 0<br>**----- End of picture text -----**<br>


**134** 

GAME THEORY – Giacomo Bonanno 

**Exercise 3.10** . Find the subgame-perfect equilibria of the following extensive-form game. 

**==> picture [376 x 353] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>2<br>P 1<br>5<br>1<br>L R<br>1 2 0<br>3<br>B P<br>6<br>M 0<br>A<br>0<br>2<br>C E<br>D<br>R<br>3 4<br>1<br>F H F H F H 1<br>G G G<br>1 5 1 2 0 3 0 1 2 Player 1's payoff<br>0 2 1 1 1 2 0 0 3 Player 2's payoff<br>0 0 1 0 2 1 1 1 2 Player 3's payoff<br>**----- End of picture text -----**<br>


## **3.E.5. Exercises for Section 3.5: Games with chance moves** 

**Exercise 3.11** . Modify the game of Example 3.3 as follows: Player 2 is allowed to secretly check the content of his envelope before he decides whether or not to accept Player 1’s proposal. 

**(a)** Represent this situation as an extensive-form game. 

- **(b)** List all the strategies of Player 1 and all the strategies of Player 2. 

**135** 

GAME THEORY – Giacomo Bonanno 

**Exercise 3.12** . Three players, Avinash, Brian and John, play the following game. Two cards, one red and the other black, are shuffled well and put face down on the table. Brian picks the top card, looks at it without showing it to the other players (Avinash and John) and puts it back face down on the table. Then Brian whispers either “Black” or “Red” in Avinash’s ear, making sure that John doesn’t hear. Avinash then tells John either “Black” or “Red”. Finally John announces either “Black” or “Red” and this exciting game ends. The payoffs are as follows: if John’s final announcement matches the true color of the card Brian looked at, then Brian and Avinash give $2 each to John. In every other case John gives $2 each to Brian and Avinash. 

- **(a)** Represent this situation as an extensive-form game. 

- **(b)** Write the corresponding strategic form (or normal form) assuming that the players are selfish, greedy and risk neutral. 

**Exercise 3.13** . Consider the following highly simplified version of Poker. There are three cards, marked  A, B and C.  A beats B and C,  B beats C. There are two players, Yvonne and Zoe. Each player contributes $1 to the pot before the game starts. The cards are then shuffled and the top card is given, face down, to Yvonne and the second card (face down) to Zoe. Each player looks at, and only at, her own card: **she does not see the card of the other player nor the remaining card.** Yvonne, the first player, may _pass_ , or _bet_ $1. If she passes, the game ends, the cards are turned and the pot goes to the high-card holder (recall that A beats B and C, B beats C). If Yvonne bets, then Zoe can _fold_ , in which case the game ends and the pot goes to Yvonne, or _see_ by betting $1. If Yvonne sees the game ends, the cards are turned and the pot goes to the high-card holder. Both players are selfish, greedy and risk neutral. 

- **(a)** Draw the extensive-form game. 

- **(b)** How many strategies does Yvonne have? 

- **(c)** How many strategies does Zoe have? 

- **(d)** Consider the following strategies.   For Yvonne: If A pass, if B pass, if C bet. For Zoe: if Yvonne bets and I get an A I will fold, if Yvonne bets and I get a B I will fold, if Yvonne bets and I get a C I will fold. Calculate the corresponding payoffs. 

- **(e)** Redo the same with the following strategies. For Yvonne: If A pass, if B pass, if C bet.  For Zoe: see always (that is, no matter what card she gets). 

- **(f)** Now that you have understood how to calculate the payoffs, represent the entire game as a normal form game, assigning the rows to Yvonne and the columns to Zoe.  [This might take you the entire night, but at your age sleep is not that important and also it will keep you out of trouble.] 

- **(g)** What strategies of Yvonne are weakly dominated? What strategies of Zoe are weakly dominated? 

- **(h)** What do you get when you apply the procedure of iterative elimination of weakly dominated strategies? 

**136** 

GAME THEORY – Giacomo Bonanno 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

**Exercise 3.14** : **Challenging Question** . In an attempt to reduce the deficit, the th government of Italy has decided to sell a 14 century palace near Rome. The palace is in disrepair and is not generating any revenue for the government. From now on we’ll call the government Player G. A Chinese millionaire has offered to purchase the palace for $ _p_ . Alternatively, Player G can organize an auction among _n_ interested parties ( _n_ ≥ 2). The participants to the auction (we’ll call them players) have been randomly assigned labels 1,2,…,n. Player _i_ is willing to pay up to $ _pi_ for the palace, where _pi_ is a positive integer. For the auction assume the following: (1) it is a simultaneous, sealed-bid second-price auction, (2) bids must be non-negative integers, (3) each player only cares about his own wealth, (4) the tie-breaking rule for the auction is that the palace is given to that player who has the lowest index (e.g. if the highest bid was submitted by Players 3, 5 and 12 then the palace is given to Player 3). All of the above is commonly known among everybody involved, as is the fact that for every _i_ , _j_ ∈{1,..., _n_ } with _i_ ≠ _j_ , _pi_ ≠ _p j_ . We shall consider four different scenarios. In all scenarios you can assume that the _pi_ ‘s are common knowledge. 

**Scenario 1** . Player _G_ first decides whether to sell the palace to the Chinese millionaire or make a public and irrevocable decision to auction it. 

- **(a)** Draw the extensive form of this game for the case where _n_ = 2 and the only possible bids are $1 and $2. [List payoffs in the following order: first _G_ then 1 then 2.] 

- **(b)** For the general case where _n_ ≥ 2 and every positive integer is a possible bid, find a pure-strategy subgame-perfect equilibrium of this game. What are the players’ payoffs at the equilibrium? 

**Scenario 2** . Here we assume that _n_ = 2, and _p_ 1 > _p_ 2 + 1 > 2 . First Player _G_ decides whether to sell the palace to the Chinese or make a public and irrevocable decision to auction it. In the latter case he first asks Player 2 to publicly announce whether or not he is going to participate in the auction. If Player 2 says Yes then he has to pay $1 to Player _G_ as a participation fee, which is non-refundable. If he says No then she is out of the game. After player 2 has made his announcement (and paid his fee if he decided to participate) Player 1 is asked to make the same decision (participate and pay a nonrefundable fee of $1 to Player _G_ or stay out); Player 1 knows player 2’s decision when he makes his own decision. After both players have made their decisions, player _G_ proceeds as follows: (1) if both 1 and 2 said Yes then he makes them play a simultaneous second-price auction, (2) if only one player said Yes then he is asked to put an amount $ _x_ of his choice in an envelope (where _x_ is a  positive integer) and give it to Player _G_ in exchange for the palace, (3) if both 1 and 2 said No then _G_ is no longer bound by his commitment to auction the palace and he sells it to the Chinese. 

- **(c)** Draw the extensive form of this game for the case where the only possible bids are $1 and $2 and also _x_ ∈ {1,2} [List payoffs in the following order: first _G_ then 1 then 2.] 

- **(d)** For the general case where all possible bids are allowed (subject to being positive integers) and _x_ can be any positive integer, find a pure-strategy subgame-perfect equilibrium of this game. What are the players’ payoffs at the equilibrium? 

**137** 

GAME THEORY – Giacomo Bonanno 

**Scenario 3** . Same as Scenario 2; the only difference is that if both Players 1 and 2 decide to participate in the auction then Player _G_ gives to the loser the fraction _a_ (with 0 < _a_ < 1) of the amount paid by the winner _in the auction_ (note that player _G_ still keeps 100% of the participation fees). This is publicly announced at the beginning and is an irrevocable commitment. 

**(e)** For the general case where all possible bids are allowed (subject to being positive integers) find a subgame-perfect equilibrium of this game. What are the players’ payoff at the equilibrium? 

## **Scenario 4** . Player _G_ tells the Chinese millionaire the following: 

“First you (= the Chinese) say Yes or No; if you say No I will sell you the palace for the price that you offered me, namely $100 (that is, we now assume that _p_ = 100); if you say Yes then we play the following perfect information game. I start by choosing a number from the set {1,2,3}, then you (= the Chinese) choose a number from this set, then I choose again, followed by you, etc. The first player who brings the cumulative sum of all the numbers chosen (up to and including the last one) to 40 **wins** . If you win I will sell you the palace for $50, while if I win I will sell you the palace for $200.”  Thus there is no auction in this scenario. Assume that the Chinese would actually be willing to pay up to $300 for the palace. 

**(f)** Find a pure-strategy subgame-perfect equilibrium of this game. 

**138** 

GAME THEORY – Giacomo Bonanno 

## **Appendix 3.S: Solutions to exercises** 

**Exercise 3.1** .  One possible extensive frame is as follows, where Amy moves first. Note that we have only one non-trivial information set for Amy, while each of the other three consists of a single node. The reason is as follows: if Amy initially bids $3 and Bill bids $2 then the referee announces “the lowest bid was $2”; this announcement does not directly reveal to Amy that Bill’s bid was $2, but she can figure it out from her knowledge that her own bid was $3; similarly, if the initial two bids are both $3 then the referee announces “the lowest bid was $3”, in which case Amy is able to figure out that Bill’s bid was also $3. If we included those two nodes in the same information set for Amy, we would not show much faith in Amy’s reasoning ability! 

**==> picture [394 x 206] intentionally omitted <==**

**----- Start of picture text -----**<br>
AMY<br>$2 $3<br>BILL<br>$2 $3 $2 $3<br>AMY AMY AMY<br>pass $4 pass $4 pass $6 pass $6<br>Bill wins Amy wins Bill wins Amy wins Amy wins Amy wins Bill wins Amy wins<br>and pays $2 and pays $4 and pays $3 and pays $4 and pays $3 and pays $6 and pays $3 and pays $6<br>**----- End of picture text -----**<br>


**139** 

GAME THEORY – Giacomo Bonanno 

## Another possible extensive frame is as follows, where Bill moves first. 

**==> picture [394 x 542] intentionally omitted <==**

**----- Start of picture text -----**<br>
BILL<br>$2 $3<br>AMY<br>$2 $3 $2 $3<br>AMY<br>pass $4 pass $6<br>AMY AMY<br>Bill wins Amy wins Bill wins Amy wins<br>and and  and and<br>pass $6<br>pays $2 pays $4 pass $4 pays $3 pays $6<br>Amy wins Amy wins Bill wins Amy wins<br>and pays $3 and pays $4 and pays $3 and pays $6<br>Exercise 3.2 .  The extensive form is as follows.<br>small INCUMBENT large<br>plant plant<br>ENTRANT<br>ENTRANT<br>out<br>out<br>in in<br>0 INCUMBENT 0 INCUMBENT<br>high low<br>25 low 20 high<br>output output<br>output output<br>ENTRANT ENTRANT<br>high<br>low high low output low high low high<br>output output output output output<br>10 - K 7 - K 7 - K 4 - K 10 - K 7 - K 5 - K 4 -K<br>10 6 7 3 7 3 9 5<br>**----- End of picture text -----**<br>


## **Exercise 3.2** .  The extensive form is as follows. 

**140** 

## GAME THEORY – Giacomo Bonanno 

**Exercise 3.3** .  Amy’s strategy ( _x,y,w,z_ ) means: at the beginning I bid $ _x_ , at the non-trivial information set on the left I choose _y_ , at the singleton node in the middle I choose _w_ and at the singleton node on the right I choose _z._ The numbers are bid amounts and _P_ stands for “Pass”. 

**BILL** 

|$2, P, P, $P<br>2 , P, P, 6<br>2, P, 6, P<br>2, P, 6, 6<br>**A**<br>2, 4, P, P<br>**M**<br>2, 4, P, 6<br>**Y**<br>2, 4, 6, P<br>2, 4, 6, 6<br>3, P, P, P<br>3 , P, P, 6<br>3, P, 6, P<br>3, P, 6, 6<br>3, 4, P, P<br>3, 4, P, 6<br>3, 4, 6, P<br>3, 4, 6, 6|bid $2|bid $3|
|---|---|---|
||Bill wins pays 2|Bill wins pays 3|
||Bill wins pays 2|Bill wins pays 3|
||Bill wins pays 2|Bill wins pays 3|
||Bill wins pays 2|Bill wins pays 3|
||Amy wins pays 4|Amy wins pays 4|
||Amy wins pays 4|Amy wins pays 4|
||Amy wins pays 4|Amy wins pays 4|
||Amy wins pays 4|Amy wins pays 4|
||Amy wins pays 3|Bill wins pays 3|
||Amy wins pays 3|Amy wins pays 6|
||Amy wins pays 6|Bill wins pays 3|
||Amy wins pays 6|Amy wins pays 6|
||Amy wins pays 3|Bill wins pays 3|
||Amy wins pays 3|Amy wins pays 6|
||Amy wins pays 6|Bill wins pays 3|
||Amy wins pays 6|Amy wins pays 6|



**Exercise 3.4** . **(a)** The potential entrant has four information sets, hence a strategy has to say what she would do in each of the four situations. A possible strategy is: “if the incumbent chooses a small plant I stay out, if the incumbent chooses a large plant I enter, if small plant and I entered then I choose low output, if large plant and I entered then I choose high output”. 

4 **(b)** The potential entrant has 2 = 16  strategies. 

**141** 

GAME THEORY – Giacomo Bonanno 

## **(c)** The strategic form is as follows. 

|OOLL<br>OOLH<br>OOHL<br>OOLH<br>E<br>OILL<br>N<br>OILH<br>T<br>OIHL<br>R<br>OIHH<br>A<br>IOLL<br>N<br>IOLH<br>T<br>IOHL<br>IOHH<br>IILL<br>IILH<br>IIHL<br>IIHH|SLL|SLH|SHL|INCUMBENT<br>SHH<br>LLL|INCUMBENT<br>SHH<br>LLL|LLH|LHL|LHH|
|---|---|---|---|---|---|---|---|---|
||0,25|0,25|0,25|0,25|0,20|0,20|0,20|0,20|
||0,25|0,25|0,25|0,25|0,20|0,20|0,20|0,20|
||0,25|0,25|0,25|0,25|0,20|0,20|0,20|0,20|
||0,25|0,25|0,25|0,25|0,20|0,20|0,20|0,20|
||0 , 25|0 , 25|0 , 25|0 , 25|10−K<br>,7|5−K,<br>9|10−K<br>,7|5−K,<br>9|
||0 , 25|0 , 25|0 , 25|0 , 25|7−K,<br>3|4−K,<br>5|7−K,<br>3|4−K,<br>5|
||0 , 25|0 , 25|0 , 25|0 , 25|10−K<br>,7|5−K,<br>9|10−K<br>,7|5−K,<br>9|
||0 , 25|0 , 25|0 , 25|0 , 25|7−K,<br>3|4−K,<br>5|7−K,<br>3|4−K,<br>5|
||10−K,<br>10|10−K,<br>10|7−K, 7|7−K,<br>7|0 , 20|0 , 20|0 , 20|0 , 20|
||10−K,<br>10|10−K,<br>10|7−K, 7|7−K,<br>7|0 , 20|0 , 20|0 , 20|0 , 20|
||7−K, 6|7−K, 6|4−K,3|4−K,<br>3|0 , 20|0 , 20|0 , 20|0 , 20|
||7−K, 6|7−K, 6|4−K,3|4−K,<br>3|0 , 20|0 , 20|0 , 20|0 , 20|
||10−K,<br>10|10−K,<br>10|7−K, 7|7−K,<br>7|10−K<br>,7|5−K,<br>9|10−K<br>,7|5−K,<br>9|
||10−K,<br>10|10−K,<br>10|7−K, 7|7−K,<br>7|7−K,<br>3|4−K,<br>5|7−K,<br>3|4−K,<br>5|
||7−K, 6|7−K, 6|4−K,3|4−K,<br>3|10−K<br>,7|5−K,<br>9|10−K<br>,7|5−K,<br>9|
||7−K, 6|7−K, 6|4−K,3|4−K,<br>3|7−K,<br>3|4−K,<br>5|7−K,<br>3|4−K,<br>5|



- **(d)** For the case where _K_ =2 the Nash equilibria are highlighted in the above table. 

**Exercise 3.5** .  None. 

**Exercise 3.6** .  None. 

**142** 

GAME THEORY – Giacomo Bonanno 

**Exercise 3.7** . The game under consideration is the following: 

**==> picture [199 x 206] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a b<br>2 2<br>x y<br>c d e f<br>3<br>2 0 3<br>g h<br>1 0 1<br>0 2 0<br>1 0<br>2 0<br>1 1<br>**----- End of picture text -----**<br>


- **(a)** There are three proper subgames: one starting from node _x_ ,  one starting from node _y_ and one starting at the node of Player 3. 

- **(b)** Two: the one starting from node _x_ and the one starting at the decision node of Player 3. In a perfect-information game a minimal proper subgame is one that starts at a decision node followed only by terminal nodes. 

**Exercise 3.8** .  The Nash equilibria are ( _B,C,E_ ) and ( _B,D,F_ ). There are no subgame-perfect equilibria since the proper subgame has no Nash equilibria. 

**Exercise 3.9** .  The strategic form is as follows: 

**==> picture [391 x 119] intentionally omitted <==**

**----- Start of picture text -----**<br>
Player 2 Player 2<br>GC          GD        HC        HD GC          GD        HC        HD<br>Pl A 2, 2, 4 2, 2, 4 2, 0, 1 2, 0, 1 A 4, 5, 3 4, 5, 3 0, 6, 0 0, 6, 0<br>a<br>y<br>er B 1, 4, 3 4, 3, 2 1, 4, 3 4, 3, 2 B 1, 4, 3 4, 3, 2 1, 4, 3 4, 3, 2<br>1<br>Player 3 chooses E Player 3 chooses F<br>**----- End of picture text -----**<br>


The Nash equilibria are: ( _A,_ ( _G,C_ ), _E_ ) and ( _B,_ ( _H,C_ ), _F_ ). 

The extensive-form game has two proper subgames. The one on the left has a unique Nash equilibrium, ( _G_ , _E_ ), and the one on the right has a unique Nash equilibrium, _C_ . Hence the game reduces to: 

**143** 

GAME THEORY – Giacomo Bonanno 

**==> picture [149 x 140] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>B<br>A<br>1<br>4<br>2<br>3<br>2<br>4<br>**----- End of picture text -----**<br>


where _A_ is the unique optimal choice. Hence there is only one subgame-perfect equilibrium, namely ( _A,_ ( _G,C_ ), _E_ ). 

**Exercise 3.10.** Consider first the subgame that starts at Player 2’s decision node coming after choice _A_ of Player 1 (only the payoff of Players 2 and 3 are shown in the following table): 

|Player<br>2<br>_C_<br>_D_<br>_E_|_F_|Player   3<br>_G_||_H_|_H_|
|---|---|---|---|---|---|
||0,0|2,0||1,1||
||1,0|1,2||2,1||
||0 , 1|0 , 1||3,2.||



The unique Nash equilibrium is (E, H). 

Now consider the subgame that starts at Player 2’s decision node coming after choice _B_ of Player 1 

|Player  2<br>_L_<br>_M_||Player   3<br>_P_|Player   3<br>_P_|Player   3<br>_P_|_R_|_R_|
|---|---|---|---|---|---|---|
|||2,1.|||1  ,  0||
|||0  ,  0|||1,1.||



There are two Nash equilibria: ( _L, P_ ) and ( _M, R_ ). 

Thus there are two subgame-perfect equilibria of the entire game: 

- (1) ( _A_ ,( _E_ , _L_ ),(( _H_ , _P_ )) . Player 1’s strategy: _A_ ,  Player 2’s strategy: _E_ if _A_ and _L_ if _B_ , Player 3’s strategy: _H_ if _A_ and _P_ if _B_ : 

**144** 

GAME THEORY – Giacomo Bonanno 

- (2) ( _B_ ,( _E_ , _M_ ),(( _H_ , _R_ )) . Player 1’s strategy: _B_ ,  Player 2’s strategy: _E_ if _A_ and _M_ if _B_ , Player 3’s strategy: _H_ if _A_ and _R_ if _B_ . 

**Exercise 3.11** . **(a)** The game is as follows. 

**==> picture [356 x 334] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE (all choices have an equal<br>           probability of 1/6)<br>P 1 1 1<br>P P<br>T P T T P P<br>T<br>100 T<br>200 100 200 200 300 300 T<br>300 100 300 100 200<br>2<br>Y N Y N<br>2<br>200 100 Y N Y N 200 300<br>100 200 300 200<br>300 100 300 200<br>100 300 200 300<br>2<br>Y N<br>Y N<br>100 200 100 300<br>200 100 300 100<br>(300,200)<br>(100,200)<br>(100,300) (200,100) (200,300) (300,100)<br>**----- End of picture text -----**<br>


- **(b)** Player 1’s strategies are the same as in Example 3.3. Player 2 now has 8 strategies. Each strategy has to specify how to reply to Player 1’s proposal depending on the sum he (Player 2) has. Thus one possible strategy is: if I have $100 I say No, if I have $200 I say Yes and if I have $300 I say No. 

**145** 

GAME THEORY – Giacomo Bonanno 

## **Exercise 3.12** . **(a)** The game is as follows. 

**==> picture [394 x 258] intentionally omitted <==**

**----- Start of picture text -----**<br>
−2,−2,4 R R −2,−2,4<br>B B<br>2,2,−4 R B 2,2,−4<br>R −2,−2,4<br>R<br>−2,−2,4 R Brian B<br>R B<br>2,2,−4 B J Av 1/2 Red Av J B 2,2,−4<br>o i i o<br>h n Nature n h<br>n a a n<br>s 1/2 Black s<br>h h R<br>2,2,−4 R R R B B 2,2,−4<br>Brian B<br>−2,−2,4 B −2,−2,4<br>R<br>B R<br>R 2,2,−4<br>2,2,−4<br>B<br>B<br>−2,−2,4 −2,−2,4<br>**----- End of picture text -----**<br>


**(b)** Each player has two information sets, two choices at each information set, hence four strategies. The strategic form is given by the following set of tables. 

**Avinash** 

|if B, B,<br>if R, R<br>**Brian**<br>if B, B,<br>if R, B<br>if B, R,<br>if R, R<br>if B, R,<br>if R, B|if B, B,<br>if R, R|if B, B,<br>if R, B|if B, R,<br>if R, R|if B, R,<br>if R, B|
|---|---|---|---|---|
||−2,−2, 4|0, 0, 0|0, 0, 0|2, 2,−4|
||0, 0, 0|0, 0, 0|0, 0, 0|0, 0, 0|
||0, 0, 0|0, 0, 0|0, 0, 0|0, 0, 0|
||2, 2,−4|0, 0, 0|0, 0, 0|−2,−2, 4|



**John** chooses: if B, B and if R, R 

**146** 

GAME THEORY – Giacomo Bonanno 

## **Avinash** 

|if B, B,<br>if R, R<br>**Brian**<br>if B, B,<br>if R, B<br>if B, R,<br>if R, R<br>if B, R,<br>if R, B|if B, B,<br>if R, R|if B, B,<br>if R, B|if B, R,<br>if R, R|if B, R,<br>if R, B|
|---|---|---|---|---|
||0, 0, 0|0, 0, 0|0, 0, 0|0, 0, 0|
||0, 0, 0|0, 0, 0|0, 0, 0|0, 0, 0|
||0, 0, 0|0, 0, 0|0, 0, 0|0, 0, 0|
||0, 0, 0|0, 0, 0|0, 0, 0|0, 0, 0|



## **John** chooses: if B, B and if R, B 

−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−− 

**Avinash** 

|if B, B,<br>if R, R<br>**Brian**<br>if B, B,<br>if R, B<br>if B, R,<br>if R, R<br>if B, R,<br>if R, B|if B, B,<br>if R, R|if B, B,<br>if R, B|if B, R,<br>if R, R|if B, R,<br>if R, B|
|---|---|---|---|---|
||0, 0, 0|0, 0, 0|0, 0, 0|0, 0, 0|
||0, 0, 0|0, 0, 0|0, 0, 0|0, 0, 0|
||0, 0, 0|0, 0, 0|0, 0, 0|0, 0, 0|
||0, 0, 0|0, 0, 0|0, 0, 0|0, 0, 0|



**John** chooses: if B, R and if R, R 

−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−−− 

**147** 

GAME THEORY – Giacomo Bonanno 

## **Avinash** 

|if B, B,<br>if R, R<br>**Brian**<br>if B, B,<br>if R, B<br>if B, R,<br>if R, R<br>if B, R,<br>if R, B|if B, B,<br>if R, R|if B, B,<br>if R, B|if B, R,<br>if R, R|if B, R,<br>if R, B|
|---|---|---|---|---|
||2, 2,−4|0, 0, 0|0, 0, 0|−2,−2, 4|
||0, 0, 0|0, 0, 0|0, 0, 0|0, 0, 0|
||0, 0, 0|0, 0, 0|0, 0, 0|0, 0, 0|
||−2,−2, 4|0, 0, 0|0, 0, 0|2, 2,−4|



**John** chooses: if B, R and if R, B 

How can we fill in the payoffs without spending more than 24 hours on this problem? There is a quick way of doing it.  First of all, when John’s strategy is to guess Black, no matter what Avinash says, then he has a 50% chance of being right and a 50% chance of being wrong. Thus his expected payoff is 12 (4) + 12 (−4) = 0 and, similarly, the expected payoff of each of the other two players is 12 (2) + 12 (−2) = 0 . This explains why the second table is filled with the same payoff vector, namely (0,0,0). The same reasoning applies to the case where when John’s strategy is to guess Red, no matter what Avinash says (leading to the third table, filled with the same payoff vector (0,0,0)). 

For the remaining strategies of John’s, one can proceed as follows. Start with the two colors, B and R. Under B write T (for true) if Brian’s strategy says “if B then B” and write F (for false) if Brian’s strategy says “if B then R”; similarly, under R write T (for true) if Brian’s strategy says “if R then R” and write F (for false) if Brian’s strategy says “if R then B”. In the next row, in the B column rewrite what is in the previous row if  Avinash’s strategy says “if B then B” and change a T into an F or an F into a T if Avinash’s strategy says “if B then R”. Similarly for the R column. Now repeat the same for John (in the B column a T remains a T and an F remains an F is John’s strategy is “if B then B”, while a T is changed into an F and an F is changed into a T if John’s strategy is “if B − − then R”). Now in each column the payoffs are ( 2, 2, 4) if the last row has a T − 1 and (2, 2, 4) if the last row has an F. The payoffs are then given by 2[ the ] payoff in the left column plus 12[ the payoff in the right column.   For example, ] 

**148** 

GAME THEORY – Giacomo Bonanno 

for the cell in the second row, third column of the third table we have the following. 

|following.||||
|---|---|---|---|
||B|R|Payoffs:<br>1<br>2 (2, 2,−4) +<br>1<br>2 (−2,−2, 4) = (0, 0,<br>0)|
|Brian’s strategy:<br>if B,B  and if R,B|T|F||
|Avinash’s<br>strategy:<br>if B, R  and if R,<br>R|F|T||
|John’s strategy:<br>if B, R  and if R,<br>R|F|T||
|Payoffs|(2, 2,−4)|(−2,−2, 4)||



**Exercise 3.13** . **(a)** The extensive-form representation of the simplified poker game is as follows (the top number is Yvonne’s net take in dollars and the bottom number is Zoe’s net take). 

**==> picture [411 x 315] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>ABC (1/6)<br>CBA (1/6)<br>BAC (1/6) CAB (1/6)<br>ACB (1/6) BCA (1/6)<br>Y Y Y<br>Bet<br>Bet<br>Pass Pass Pass Pass Pass<br>Bet<br>Pass<br>1<br>-1 Bet 1 -1 1 -1 -1<br>-1 1 -1 1 1<br>Bet<br>Zoe Bet Zoe<br>Fold See Fold See Fold See Fold See<br>1-1 2-2 1-1 2-2 1-1 2-2 1-1 -22<br>Zoe<br>Fold S F See<br>1 -2 1 -2<br>-1 2 -1 2<br>**----- End of picture text -----**<br>


**149** 

GAME THEORY – Giacomo Bonanno 

- **(b) and (c)** Each player has eight strategies (three information sets, two choices at each information set, thus 2 × 2 × 2 = 8 possible strategies). 

- **(d)** Yvonne uses the strategy “If A pass, if B pass, if C bet” and Zoe uses the strategy “If A fold, if B fold, if C fold”). We calculate the expected net payoff for Yvonne. Zoe’s expected net payoff is the negative of that. 

|Possible<br>Cases<br>Top card is A<br>Second is B<br>A<br>C<br>B<br>A<br>B<br>C<br>C<br>A<br>C<br>B<br>Y’s payoff<br>1<br>1<br>−1<br>1<br>1<br>1<br>Explain<br>pass<br>pass<br>pass<br>pass<br>bet +<br>fold<br>bet +<br>fold|Sum<br>Probability<br>of each<br>Expected<br>payoff<br>4<br>1<br>6<br> <br>4<br>6<br>|
|---|---|



- **(e)** Yvonne uses the strategy “If A pass, if B pass, if C bet” and Zoe uses the strategy “see with any card”. Once again, we calculate the expected net payoff for Yvonne. Zoe’s expected net payoff is the negative of that. 

Possible Top card is A A B B C C Sum Probability Expected Cases of each payoff Second is B C A C A B 1 Y’s payoff 1 1 −1 1 −2 −2 −2 −[2] 6 6 Explain pass pass pass pass bet + bet + see see 

**150** 

GAME THEORY – Giacomo Bonanno 

## **(f)** The strategic form is as follows. 

If A pass, if B pass if C pass If A bet, if B bet if C bet If A bet, if B pass if C pass If A pass, if B bet if C pass If A pass, if B pass if C bet If A bet, if B bet if C pass If A bet, if B pass if C bet if A Pass, If B or C, Bet, 

|If A fold,<br>If B fold,<br>If C fold|If A see,<br>If B see,<br>If C see|If A see,<br>If B fold,<br>If C fold|**ZOE**<br>If A fold,<br>If B see,<br>If C fold|If A fold,<br>If B fold,<br>If C see|If A see,<br>If B see,<br>If C fold|If A see,<br>If B fold,<br>If C see|If A fold,<br>If B see,<br>If C see|
|---|---|---|---|---|---|---|---|
|**0,  0**|**0,  0**|**0,  0**|**0,  0**|**0,  0**|**0,  0**|**0,  0**|**0,  0**|
|**1,−1 **|**0,   0**|**0,   0**|**4/6,−4/6**|**8/6,−8/6**|**−2/6, 2/6**|**2/6,−2/6**|**1,−1 **|
|**0,  0**|**2/6,−2/6**|**0,  0**|**1/6,−1/6**|**1/6,−1/6**|**1/6,−1/6**|**1/6,−1/6**|**2/6,−2/6**|
|**2/6,−2/6**|**0,  0**|**−1/6, 1/6**|**2/6,−2/6**|**3/6,−3/6**|**−1/6, 1/6**|**0,  0**|**3/6,−3/6**|
|**4/6,−4/6**|**−2/6, 2/6**|**1/6,−1/6**|**1/6,−1/6**|**4/6,−4/6**|**−2/6, 2/6**|**1/6,−1/6**|**1/6,−1/6**|
|**2/6,−2/6**|**2/6,−2/6**|**−1/6, 1/6**|**3/6,−3/6**|**4/6,−4/6**|**0,  0**|**1/6,−1/6**|**5/6,−5/6**|
|**4/6,−4/6**|**0,  0**|**1/6,−1/6**|**2/6,−2/6**|**5/6,−5/6**|**−1/6, 1/6**|**2/6,−2/6**|**3/6,−3/6**|
|**1,−1**|**−2/6, 2/6**|**0,  0**|**3/6,−3/6**|**7/6,−7/6**|**−3/6, 3/6**|**1/6,−1/6**|**4/6,−4/6**|



**(g)** Let � denote weak dominance, that is, _a_ � _b_ means that _a_ weakly dominates _b_ . 

**==> picture [397 x 34] intentionally omitted <==**

**==> picture [410 x 70] intentionally omitted <==**

**151** 

GAME THEORY – Giacomo Bonanno 

**(h)** Eliminating rows 1, 4, 5 and 8 and all columns except 3 and 6 we are left with: 

|Bet always<br>**Y**<br>If A, Bet,<br>otherwise<br>pass<br>If A or B,<br>Bet,<br>if C Pass<br>If A or C,<br>Bet,<br>if B Pass|See only if<br>A|**Zoe**<br>See with A or<br>B|
|---|---|---|
||**0,   0**|**−2/6, 2/6**|
||**0,  0**|**1/6,−1/6**|
||**−1/6, 1/6**|**0,  0**|
||**1/6,−1/6**|**−1/6, 1/6**|



In the above table, the second row dominates the first and the third. Eliminating them we have the following, which is a remarkable simplification of the original strategic form: 

|**Y**<br>If A, Bet,<br>otherwise<br>pass<br>If A or C,<br>Bet,<br>if B Pass|See only if<br>A|**Zoe**<br>See with A or<br>B|
|---|---|---|
||**0,  0**|**1/6,−1/6**|
||**1/6,−1/6**|**−1/6, 1/6**|



**152** 

GAME THEORY – Giacomo Bonanno 

## **Exercise 3.14** . **(a)** The extensive form is as follows: 

**==> picture [297 x 236] intentionally omitted <==**

**----- Start of picture text -----**<br>
G sell to Chinese<br>p<br>0<br>auction<br>0<br>1<br>$1 $2<br>2<br>$1 $2 $1 $2<br>G 1 1 1 2<br>pl. 1 p 1−1 0 p 1−1 p 1−2<br>pl. 2 0 p 2−1 0 0<br>**----- End of picture text -----**<br>


- **(b)** In the auction subgame for every player it is a weakly dominant strategy to bid his own value. Let _p j_ = _i_ max=1,..., _n_ { _pi_ } be the highest value and _pk_ = _i_ max=1,..., _n_ { _pi_ } be the second highest value. Then the auction, if it takes _i_ ≠ _j_ 

place, will be won by Player _j_ and he will pay _[p] k_[. Hence there are three ] cases. **Case 1** : _p_ > _pk ._ In this case Player G will sell to the Chinese (and the strategy of Player _i_ in the subgame is to bid _[p] i_[), G’s payoff is ] _[p ]_[and the ] payoff of Player _i_ is 0. **Case 2:** _p_ < _pk_ . In this case Player G announces the auction, the strategy of Player _i_ in the subgame is to bid _[p] i_[, the winner is ] Player _j_ and he pays _[p] k_[, so that the payoff of G is ] _[p] k_[, the payoff of player ] _[j ]_ is _p j_ − _pk_ and the payoff of every other player is 0. **Case 3:** _p_ = _pk ._ In this case there are two subgame-perfect equilibria: one as in Case 1 and the other as in Case 2 and G is indifferent between the two. 

**153** 

GAME THEORY – Giacomo Bonanno 

## **(c)** The game is as follows: 

**==> picture [323 x 325] intentionally omitted <==**

**----- Start of picture text -----**<br>
G<br>sell to Chinese<br>p<br>0<br>auction<br>0<br>1<br>p No No 2<br>0<br>0<br>Yes<br>Yes<br>2 $1 2<br>No<br>$1 1 0<br>1 p 2−2<br>Yes<br>2 $2 $2<br>p 1−2 1<br>3<br>0 $1 $2<br>3 0<br>p 1−3 2 p 2−3<br>0<br>$1 $2 $1 $2<br>G 3 3 3 4<br>pl. 1 p 1−2 −1 p 1− 2 p 1−3<br>pl. 2 −1 p 2−2 −1 −1<br>**----- End of picture text -----**<br>


- **(d)** In the simultaneous subgame after both players have said Yes, the participation fee paid is a sunk cost and for every player bidding the true value is a weakly dominant strategy. Thus the outcome there is as follows: Player 1 bids _p_ 1, gets the palace by paying _p_ 2, _G_ ’s payoff is ( _p_ 2 + 2), 1’s − − − 

- payoff is ( _p_ 1 _p_ 2 1) and Player 2’s payoff is 1. In the subgames where one player said No and the other said Yes the optimal choice is obviously _x_ = 1, with payoffs of 2 for Player _G_ , 0 for the player who said No and _pi_ − 2 for the player who said Yes. Thus the game reduces to the one shown in Figure A below: 

**154** 

GAME THEORY – Giacomo Bonanno 

**==> picture [428 x 202] intentionally omitted <==**

**----- Start of picture text -----**<br>
G sell to Chinese G sell to Chinese<br>p p<br>0<br>auction 0<br>0 auction<br>0<br>1<br>p No No 2<br>0 No 2<br>2<br>0<br>Yes p 1−2<br>Yes<br>No 0 Yes<br>1 2<br>0<br>p 12−2 Yes p 2−2<br>0 p2+2<br>p 1− p 2−1<br>G p2+ 2<br>pl. 1 p 1− p 2−1 −1<br>pl. 2 −1<br>Figure A Figure B<br>**----- End of picture text -----**<br>


By assumption, _p_ 1 > _p_ 2 + 1 > 2, so that _p_ 1 − _p_ 2 − 1 > 0 and _p_ 1 − 2 > 0. Thus at the bottom node and at the left node player 1 prefers Yes to No. Thus the game reduces to the one shown in Figure B. Hence Player 2 will say No. Thus the subgame-perfect equilibrium is as follows: 

(1) if _p_ > 2 then player _G_ will sell to the Chinese (and the choices off the equilibrium path are as explained above) and the payoffs are ( _p_ , 0 , 0); (2) if _p_ < 2  then _G_ chooses to auction, 2 says No, 1 says Yes and then offers $1 and the payoffs are (2, _p_ 1 − 2,0) (and the choices off the equilibrium path are as explained above); 

   - (3) if _p_ = 2 then there are two equilibria: one as in (1) and the other as in (2). 

- **(e)** When the loser is given the fraction _a_ of the amount paid by the winner (that is, the loser is given the fraction _a_ of his own bid), **it is no longer true that bidding one’s true value is a dominant strategy** . In fact, ( _p_ 1, _p_ 2 ) is 

not even a Nash equilibrium any more. To see this, imagine that Player 1’s true value is 10 and Player 2’s true value is 6 and _a_ = 50%. Then if Player 1 bids 10 and 2 bids 6, Player 2 ends up losing the auction but being given $3, while if he increased his bid to 8 then he would still lose the auction but receive $4. This shows that there cannot be a Nash equilibrium where Player 2 bids less than Player 1. Now there are several Nash equilibria of the auction, for example, all pairs ( _b_ 1, _b_ 2 ) with _b_ 1 = _b_ 2 = _b_ and _p_ 2 ≤ _b_ < _p_ 1 provided that _p_ 1 − _b_ ≥ _a_ ( _b_ −1) , that is, _b_ ≤ _p_ 1 + _a_ (but there are more: for 1+ _a_ example all pairs ( _b_ 1, _b_ 2 ) with _b_ 1 = _b_ 2 = _b_ and _b_ < _p_ 2 provided that _p_ 1 − _b_ ≥ _a_ ( _b_ −1) and _ab_ ≥ _p_ 2 − _b_ ). Thus to find a subgame-perfect 

**155** 

GAME THEORY – Giacomo Bonanno 

equilibrium of the game one first has to select a Nash equilibrium of the auction game and then apply backward induction to see if the players would want to say Yes or No to the auction, etc. 

- **(f)** Let us start by considering the perfect-information game that is played if the Chinese says Yes. This is a game similar to the one discussed in Example 2.2 (Chapter 2, Section 2.5). We first determine the losing positions. Whoever has to move when the sum is 36 cannot win. Thus 36 is a losing position. Working backwards, the losing positions are 32, 28, 24, 20, 16, 12, 8, 4 and 0. Thus the first player (= player _G_ ) starts from a losing position: whatever his initial choice, he can be made to choose the second time when the sum is 4, and then 8, etc. Hence **the second player (= the Chinese) has a winning strategy** , which is as follows: if Player _G_ just chose _n,_ then choose (4 − _n_ ). If the Chinese says Yes and then follows this strategy he can guarantee that he will buy the palace for $50. Thus the subgame-perfect equilibrium of this game is: the Chinese says Yes and uses the winning strategy in the ensuing game, while for Player _G_ we can pick any arbitrary choices. 

**156** 

## PART II 

## Games with Cardinal Payoffs 

157 

GAME THEORY – Giacomo Bonanno 

**==> picture [106 x 119] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>4<br>**----- End of picture text -----**<br>


## Expected Utility 

## **4.1 Money lotteries and attitudes to risk** 

t the end of Chapter 3 we showed how to incorporate random events in extensive-form games by means of chance moves. The introduction A of chance moves gives rise to probabilistic outcomes, which we called lotteries. In Chapter 3 we restricted attention to lotteries whose outcomes are sums of money (money lotteries) and to one possible way of ranking such lotteries, based on the notion of risk neutrality. In this section we will continue 1 to focus on money lotteries and define other possible attitudes to risk. 

Throughout this chapter we will restrict attention to finite lotteries. Recall that a money lottery is a probability distribution of the form 

**==> picture [384 x 33] intentionally omitted <==**

and that (Definition 3.13, Chapter 3) its expected value is the number ( _x_ 1 _p_ 1 + _x_ 2 _p_ 2 + ... + _xn pn_ ) . If _L_ is a money lottery, we will denote by E[ _L_ ] the  $30 $45 $90  expected value of _L_ . Thus, for example, if _L_ =  1 5 1  then E[ _L_ ]=  3 9 9  13 (30) + 95 (45) + 91 (90) = 45. Recall also (Definition 3.14, Chapter 3) that a person is said to be risk neutral if she considers a money lottery to be just as good as its expected value. For example, a risk-neutral person would consider getting $45 with certainty to be just as good a playing lottery 

> 1 In the next section we will consider more general lotteries, where the outcomes need not be sums of money, and also introduce the theory of expected utility which will then be used in the context of games in Chapters 5 and 6. 

158 

GAME THEORY – Giacomo Bonanno 

**==> picture [400 x 51] intentionally omitted <==**

**Definition 4.1.** Let _L_ be a money lottery and consider the choice between _L_  $E[ _L_ ] and the degenerate lottery   (that is, the choice between facing the  1  lottery _L_ or getting the expected value of _L_ with certainty). Then 

- An individual who prefers $ E[ _L_ ] for certain to _L_ is said to be _risk averse._ 

- An individual who is indifferent between $ E[ _L_ ] for certain and _L_ is said to be _risk neutral._ 

- An individual who prefers _L_ to $ E[ _L_ ] for certain is said to be _risk loving._ 

Note the following: if an individual is risk neutral, has transitive preferences over money lotteries and prefers more money to less, then we can tell how that individual ranks any two money lotteries. For example, how would such an  $30 $45 $90   $5 $100 individual rank the two lotteries _L_ 1 =  1 5 1  and _L_ 2 =  3 2  ?  3 9 9   5 5  Since E[ _L_ 1] = 45 and the individual is risk neutral, _L_ 1 ∼ $45 ; since E[ _L_ 2 ] = 43 and the individual is risk neutral, $43 ∼ _L_ 2 ; since the individual prefers more money to less, $45 ≻ $43 ; thus, by transitivity, _L_ 1 ≻ _L_ 2 . On the other hand, knowing that an individual is risk averse, has transitive preferences over money lotteries and prefers more money to less is not sufficient to predict how she will choose between two arbitrary money lotteries. For example, as we will see later  $28 (Exercise 4.11), it is possible that one such individual will prefer _L_ 3 =    1  

 $10 $50  (whose expected value is 28) to _L_ 4 =  1 1  (whose expected value is 27),  2 2  

while another such individual will prefer _L_ 4 to _[L]_ 3[. Similarly, knowing that an ] individual is risk loving, has transitive preferences over money lotteries and prefers more money to less is not sufficient to predict how she will choose between two arbitrary money lotteries. 

159 

GAME THEORY – Giacomo Bonanno 

**Remark 4.1.** Note that “rationality” does not and cannot dictate whether an individual should be risk neutral, risk averse or risk loving: an individual’s attitude to risk is merely a reflection of that individual’s preferences. It is a generally accepted principle that _de gustibus non est disputandum_ (in matters of taste, there can be no disputes). According to this principle, there is no such thing as an irrational preference and thus there is no such thing as an irrational attitude to risk. As a matter of fact, most people reveal through their choices (e.g. the decision to buy insurance) that they are risk averse, at least when the stakes are high. 

As noted above, with the exception of risk-neutral individuals, even if we restrict attention to money lotteries we are not able to say much about how an individual would choose among lotteries. What we need is a theory of “rational” preferences over lotteries that is general enough to cover lotteries whose outcomes are not just sums of money and is capable of accounting for different attitudes to risk in the case of money lotteries. One such theory is the _theory of expected utility_ , to which we now turn. 

Test your understanding of the concepts introduced in this section, by going through the exercises in Section 4.E.1 of Appendix 4.E at the end of this chapter. 

## **4.2 Expected utility: theorems** 

The theory of expected utility was developed by the founders of game theory, namely John Von Neumann and Oskar Morgenstern, in their 1944 book _Theory of Games and Economic Behavior_ . In a rather unconventional way, we shall first (in this section) state the main result of the theory (which we split into two theorems) and then (in the following section) explain the assumptions (or axioms) behind that result. The reader who is not interested in understanding the conceptual foundation of expected utility theory, but wants to understand what the theory says and how it can be used, can thus study this section and skip the next. First we review the notation. 

Let _O_ be a set of _basic outcomes_ . Note that a basic outcome need not be a sum of money: it could be the state of an individual’s health, or whether the individual under consideration receives an award, or whether it will rain on the day of her planned outdoor party, etc. Let L( _O_ ) be the set of _simple lotteries_ (or 

160 

GAME THEORY – Giacomo Bonanno 

probability distributions) over _O_ . We will assume throughout that _O_ is a finite set: _O_ = { _o_ 1, _o_ 2 ,..., _om_ ) . Thus an element of L( _O_ ) is of the form  _o_ 1 _o_ 2 ... _om_    with 0 ≤ _pi_ ≤ 1, for all _i_ = 1,2,..., _m_ and _p_ 1 + _p_ 2 + ... + _pm_ = 1.  _p_ 1 _p_ 2 ... _pm_  

We will use the symbol _L_ (with or without subscript) to denote an element of L( _O_ ) , that is, a simple lottery. Lotteries are used to represent situations of uncertainty. For example, if _m_ = 4 and the individual faces the lottery _L_ =  _o_ 21 _o_ 02 _o_ 13 _o_ 24  then she knows that, eventually, the outcome will be one  5 5 5  and only one of _o_ 1, _o_ 2, _o_ 3, _o_ 4 , but does not know which one; furthermore, she is able to quantify her uncertainty by assigning probabilities to these outcomes. We take these probabilities either as objectively obtained from relevant past data or as subjective estimates by the individual. For example, an individual who is considering whether or not to insure her bicycle against theft for the following 12 months, knows that there are two relevant basic outcomes: either the bicycle will be stolen or it will not be stolen. Furthermore, she can look up data about past bicycle thefts in her area and use the proportion of bicycles that was stolen as an “objective” estimate of the probability that her bicycle will be stolen; alternatively, she can use a more subjective estimate: for example she might use a lower probability of theft than suggested by the data because she knows herself to be very conscientious and – unlike other people – to always lock her bicycle when left unattended. 

The assignment of zero probability to a particular basic outcome is taken to be an expression of _belief_ not of impossibility: the individual is _confident_ that the outcome will not arise, but she cannot rule out that outcome on logical grounds or by appealing to the laws of nature. 

Among the elements of L( _O_ ) there are the _degenerate lotteries_ that assign probability 1 to one basic outcome: for example, if _m_ = 4 one degenerate lottery is  _o_ 1 _o_ 2 _o_ 3 _o_ 4  . To simplify the notation we will often denote  0 0 1 0  degenerate lotteries as basic outcomes, that is, instead of writing  _o_ 1 _o_ 2 _o_ 3 _o_ 4  we will simply write _[o]_ 3[. Thus, in general, the degenerate ]  0 0 1 0  lottery  _o_ 1 ... _oi_ −1 _oi oi_ +1 ... _om_  will be denoted by _[o] i_[ . As another ]  0 0 0 1 0 0 0  simplification, we will often omit those outcomes that are assigned zero 

161 

GAME THEORY – Giacomo Bonanno 

**==> picture [400 x 34] intentionally omitted <==**

**==> picture [172 x 34] intentionally omitted <==**

Throughout this chapter we shall call the individual under consideration the _Decision-Maker_ , or DM for short. The theory of expected utility assumes that the DM has a complete and transitive ranking � of the elements of L( _O_ ) (indeed, this is one of the axioms listed in the next section). By completeness, given any two lotteries _L_ and _L_ ′ , either _L_ ≻ _L_ ′ (the DM prefers _L_ to _L_ ′ ) or _L_ ′ ≻ _L_ (the DM prefers _L_ ′  to _L_ ) or _L_ ∼ _L_ ′ (the DM is indifferent between _L_ and _L_ ′ ). Furthermore, by transitivity, for any three lotteries _L_ 1, _L_ 2 and _L_ 3 , if _L_ 1 � _L_ 2 (the DM considers _[L]_ 1[ to be at least as good as ] _L_ 2 ) and _L_ 2 � _L_ 3 then _L_ 1 � _L_ 3 .  Besides completeness and transitivity, a number of other “rationality” constraints are postulated on the ranking � of the elements of L( _O_ ) ; these constraints are the so-called Expected Utility Axioms and are discussed in the next section. 

**Definition 4.2.** A ranking � of the elements of L( _O_ ) that satisfies the Expected Utility Axioms is called a _von Neumann-Morgenstern ranking_ . 

The following two theorems are the key results in the theory of expected utility. 

**Theorem 4.1 [von Neumann-Morgenstern, 1944].** Let _O_ = { _o_ 1, _o_ 2 ,..., _om_ } be a set of basic outcomes and L( _O_ ) the set of lotteries over _O_ . If �  is a von Neumann-Morgenstern ranking of the elements of L( _O_ ) then there exists a function _U_ : _O_ → **R** ,  called a _von Neumann-Morgenstern utility function_ , that assigns a number (called utility) to every basic outcome and is such that, for any 

**==> picture [376 x 131] intentionally omitted <==**

162 

GAME THEORY – Giacomo Bonanno 

E[ _U_ ( _L_ )] is the expected value of the lottery _U_ ( _L_ ) and E[ _U_ ( _L_ ′)] is the expected value of the lottery _U_ ( _L_ ′) , that is, 

**==> picture [218 x 36] intentionally omitted <==**

E[ _U_ ( _L_ )] is called the _expected utility of lottery L_ (and E[ _U_ ( _L_ ′)] the expected utility of lottery _L_ ′ ). We say that any function _U_ : _O_ → **R** that satisfies the property that, for any two lotteries _L_ and _L_ ′ , _L_ � _L_ ′ if and only if E[ _U_ ( _L_ )] ≥ E�[ _U_ ( _L_ ′)] _represents the preferences (or ranking)_ �. 

Before we comment on Theorem 4.1 we give an example of how one can use of it. Theorem 4.1 sometimes allows us to predict an individual’s choice between two lotteries _C_ and _D_ if we know how that individual ranks two _different_ lotteries _A_ and _B_ .  For example, suppose  we observe that Susan is faced with the choice between lotteries _A_ and _B_ below and she says that she prefers _A_ to _B_ 

**==> picture [295 x 33] intentionally omitted <==**

With this information we can predict which of the following two lotteries _C_ and _D_ she will choose, _if she has von Neumann-Morgenstern preferences_ : 

**==> picture [298 x 33] intentionally omitted <==**

Applying the theorem, let _U_ be a von Neumann-Morgenstern utility function whose existence is guaranteed by Theorem 4.1. Let _U_ ( _o_ 1) = _a_ , _U_ ( _o_ 2) = _b_ and _U_ ( _o_ 3) = _c_ (where _a_ , _b_ and _c_ are numbers). Then, since Susan prefers _A_ to _B_ , the expected utility of _A_ must be greater than the expected utility of _B_ : 0.25 _b_ +0.75 _c_ > 0.2 _a_ +0.8 _c_ . This inequality is equivalent to  0.25 _b_ > 0.2 _a_ + 0.05 _c_ or, dividing both sides by 0.25, _b_ > 0.8 _a_ +0.2 _c_ . It follows from this and Theorem 4.1 that Susan prefers _D_ to _C_ , because the expected utility of _D_ is _b_ and the expected utility of _C_ is 0.8 _a_ +0.2 _c_ . Note that, in this example, we merely used the fact that a von Neumann-Morgenstern utility function _exists_ , even though we don’t know what the values of this function are. 

Theorem 4.1 is an example of a _representation theorem_ and is a generalization of a similar result for the case of the ranking of a finite set of basic outcomes _O_ . It is not difficult to prove that if � is a complete and transitive ranking of _O_ then there exists a function _U_ : _O_ → **R** , called a _utility function_ (see Chapter 1), such that, for any two basic outcomes _o_ , _o_ ′∈ _O_ , _U_ ( _o_ ) ≥ _U_ ( _o_ ′) if and only if _o_ � _o_ ′ . 

163 

## GAME THEORY – Giacomo Bonanno 

Now, it is quite possible that an individual has a complete and transitive ranking of _O_ , is fully aware of her ranking and yet she is not able to answer the question “what is your utility function?”, perhaps because she has never heard about utility functions. A utility function is a tool that we use to represent her ranking, nothing more than that. The same applies to von Neumann-Morgenstern rankings: Theorem 4.1 tells us that if an individual has a von Neumann-Morgenstern ranking of the set of lotteries L( _O_ ) then there 

exists a von Neumann-Morgenstern utility function that we can use to represent her preferences, but it would not make sense for us to ask the individual “what is your von Neumann-Morgenstern utility function?” (indeed this was a question that could not even be conceived before von Neumann and Morgenstern stated and proved Theorem 4.1 in 1944!). Theorem 4.1 tells us that such a function exists. The next theorem can be used to actually construct such a function by asking the individual to answer a few questions, formulated in a way that is fully comprehensible to her (that is, without using the word ‘utility’). 

The next theorem says that, although there are many utility functions that represent a given von Neumann-Morgenstern ranking, once you know one function you know them all, in the sense that there is a simple operation that takes you from one function to the other. 

**Theorem 4.2 [von Neumann-Morgenstern, 1944].** Let �  be a von Neumann-Morgenstern ranking of the set of basic lotteries L( _O_ ) , where _O_ = { _o_ 1, _o_ 2 ,..., _om_ } . Then the following are true. 

- (A) If _U_ : _O_ → **R** is a von Neumann-Morgenstern utility function that represents �, then, for any two real numbers _a_ and _b_ with _a_ > 0, the function _V_ : _O_ → **R** defined by _V_ ( _oi_ ) = _aU_ ( _oi_ ) + _b_ ( _i_ = 1,2,…, _m_ ) is also a von Neumann-Morgenstern utility function that represents  �. 

- (B) If _U_ : _O_ → **R** and _V_ : _O_ → **R** are two von Neumann-Morgenstern utility functions that represent  �, then there exist two real numbers _a_ and _b_ with _a_ > 0 such that _V_ ( _oi_ ) = _aU_ ( _oi_ ) + _b_ ( _i_ = 1,2,…, _m_ ). 

**==> picture [400 x 78] intentionally omitted <==**

164 

GAME THEORY – Giacomo Bonanno 

**==> picture [315 x 32] intentionally omitted <==**

**==> picture [381 x 192] intentionally omitted <==**

That is, the function _V_ is a von Neumann-Morgenstern utility function that represents the ranking  �. 

The proof of Part (B) will be given later, after introducing some more notation and some observations.  � 

Since among the lotteries there are the degenerate ones that assign probability 1 to a single basic outcome, this implies that the DM has a complete and transitive ranking of the basic outcomes. We shall write _obest_ for a best basic outcome, that is, a basic outcome which is at least as good as any other outcome ( _obest_ � _o_ , for every _o_ ∈ _O_ ) and _oworst_ for a worst basic outcome, that is, a basic outcome such that every other outcome is at least as good as it ( _o_ � _oworst_ , for every _o_ ∈ _O_ ). Note that there may be several best outcomes (then the DM would be indifferent among them) and several worst outcomes. We shall assume throughout that the DM is not indifferent among all the outcomes, that is, we shall assume that _obest_ ≻ _oworst_ . We now show that, in virtue of Theorem 4.2, among the von NeumannMorgenstern utility functions that represent a given von NeumannMorgenstern ranking � of L( _O_ ) , there is one that assigns the value 1 to the best basic outcome(s) and the value 0 to the worst basic outcome(s). To see this, consider an arbitrary von Neumann-Morgenstern utility function _F_ : _O_ → **R** that represents � and define _G_ : _O_ → **R** as follows: for every _o_ ∈ _O_ , _G_ ( _o_ ) = _F_ ( _o_ ) − _F_ ( _oworst_ ) . Then, by Theorem 4.5, _G_ is also a utility function that represents � and, by construction, _G_ ( _oworst_ ) = _F_ ( _oworst_ ) − _F_ ( _oworst_ ) = 0 ; note also 

165 

GAME THEORY – Giacomo Bonanno 

that, since _obest_ ≻ _oworst_ , it follows that _G_ ( _obest_ ) > 0 . Finally, define _U_ : _O_ → **R** as _G_ ( _o_ ) follows: for every _o_ ∈ _O_ , _U_ ( _o_ ) = . Then, by Theorem 4.2, _U_ is a utility _G_ ( _obest_ ) function that represents � and, by construction, _U_ ( _oworst_ ) = 0 and _U_ ( _obest_ ) = 1. For example, if there are six basic outcomes and the ranking of the basic outcomes is _o_ 3 ∼ _o_ 6 ≻ _o_ 1 ≻ _o_ 4 ≻ _o_ 2 ∼ _o_ 5 , then one can take as _obest_ either _o_ 3 or _o_ 6 and as _oworst_ either _o_ 2 or _o_ 5 ; furthermore, if _F_ is given by 

**==> picture [403 x 100] intentionally omitted <==**

**Definition 4.3.** Let _U_ : _O_ → **R** be a utility function that represents a given von Neumann-Morgenstern ranking � of the set of lotteries L( _O_ ) . We say that _U_ is the _normalized utility function_ if _U_ ( _oworst_ ) = 0 and _U_ ( _obest_ ) = 1. 

The transformations described above show how to normalize any given utility function. 

Armed with the notion of normalized utility function we can now complete the proof of Theorem 4.2. 

**Proof of Part (B) of Theorem 4.2.** Let _F_ : _O_ → **R** and _G_ : _O_ → **R** be two von Neumann-Morgenstern utility functions that represent a given von NeumannMorgenstern ranking of L( _O_ ) . Let _U_ : _O_ → **R** be the normalization of _F_ and _V_ : _O_ → **R** be the normalization of _G_ . First we show that it must be that _U_ = _V_ , that is, _U_ ( _o_ ) = _V_ ( _o_ ) for every _o_ ∈ _O_ . Suppose, by contradiction,  that there ˆ ˆ ˆ is an _o_ ∈ _O_ such that _U_ ( _o_ ) ≠ _V_ ( _o_ ) . Without loss of generality we can assume ˆ ˆ  _obest oworst_  that _U_ ( _o_ ) > _V_ ( _o_ ) . Construct the following lottery: _L_ =  _p_ ˆ 1− _p_ ˆ  with ˆ ˆ ˆ _p_ = _U_ ( _o_ ) . Then E[ _U_ ( _L_ )] = E[ _V_ ( _L_ )] = _U_ ( _o_ ) . Hence, according to _U_ it must be ˆ that _o_ ∼ _L_ (this follows from Theorem 4.1), while according to _V_ it must be ˆ ˆ ˆ (again, by Theorem 4.1) that _L_ ≻ _o_ (since E[ _V_ ( _L_ )] = _U_ ( _o_ ) > _V_ ( _o_ ) ). Then _U_ and _V_ cannot be two representations of the same ranking. 

166 

GAME THEORY – Giacomo Bonanno 

Now let _a_ 1 = 1 and _b_ 1 = − _F_ ( _oworst_ ) . Note that _F_ ( _obest_ ) − _F_ ( _oworst_ ) _F_ ( _obest_ ) − _F_ ( _oworst_ ) _a_ 1 > 0 . Then it is easy to verify that, for every _o_ ∈ _O_ , _U_ ( _o_ ) = _a F_ 1 ( _o_ ) + _b_ 1 . Similarly let _a_ 2 = 1 and _b_ 2 = − _G_ ( _oworst_ ) ; again, _G_ ( _obest_ ) − _G_ ( _oworst_ ) _G_ ( _obest_ ) − _G_ ( _oworst_ ) _a_ 2 > 0 and, for every _o_ ∈ _O_ , _V_ ( _o_ ) = _a_ 2 _G_ ( _o_ ) + _b_ 2 . We can invert the latter transformation and obtain that, for every _o_ ∈ _O_ , _G_ ( _o_ ) = _V_ ( _o_ ) − _b_ 2 . Thus we _a_ 2 _a_ 2 can transform _F_ into _U_ , which − as proved above − is the same as _V,_ and then transform _V_ into _G_ as follows: _G_ ( _o_ ) = _aF_ ( _o_ ) + _b_ where _a_ = _a_ 1 > 0 and _a_ 2 

**==> picture [73 x 29] intentionally omitted <==**

**Remark 4.2.** Theorem 4.2 is often stated as follows: a utility function that represents a von Neumann-Morgenstern ranking � of L( _O_ ) is _unique up to a_ 2 _positive affine transformation_ . Because of Theorem 4.2, a von NeumannMorgenstern utility function is usually referred to as a _cardinal_ utility function. 

Theorem 4.1 guarantees the existence of a utility function that represents a given von Neumann-Morgenstern ranking � of L( _O_ ) and Theorem 4.2 characterizes the set of such functions. Can one actually construct a utility function that represents a given ranking? The answer is affirmative: if there are _m_ basic outcomes one can construct an individual’s von Neumann-Morgenstern utility function by asking her at most ( _m_ −1) questions. The first question is “what is your ranking of the basic outcomes?”. Then we can construct the normalized utility function by first assigning the value 1 to the best outcome(s) and the value 0 to the worst outcome(s). This leaves us with at most ( _m_ − 2) values to determine. For this we appeal to one of the axioms discussed in the next section, namely the _Continuity Axiom_ , which says that, for every basic outcome _[o] i_[  there is a probability ] _[p] i_[∈] [0,1] such that the DM is indifferent between _[o] i_[  for certain and the lottery that gives a best outcome with ] probability _[p] i_ and a worst outcome with probability (1− _[p] i_ ) :  _obest oworst_  _oi_ ∼  _pi_ 1− _pi_  . Thus, for each basic outcome _[o] i_[  for which a utility has not ] 

2 An affine transformation is a function _f_ : **R** → **R**[ of the form ] _f_ ( _x_ ) = _ax_ + _b_ with _a_ , _b_ ∈ **R** . The affine transformation is positive if _a_ > 0. 

167 

GAME THEORY – Giacomo Bonanno 

been determined yet, we should ask the individual to tell us the value of _[p] i_  _obest oworst_  such that _oi_ ∼  _pi_ 1− _pi_  ; then we can then set _U i_ ( _oi_ ) = _pi_ , because the  _obest oworst_  expected utility of the lottery  _pi_ 1− _pi_  is _pUi i_ ( _obest_ ) + (1− _pi_ ) _Ui_ ( _oworst_ ) = _pi_ (1) + (1− _pi_ ) 0 = _pi_ . 

**Example 4.1.** Suppose that there are five basic outcomes, that is, _O_ = { _o_ 1, _o_ 2, _o_ 3, _o_ 4 , _o_ 5} and the DM, who has von Neumann-Morgenstern preferences, tells us that her ranking of the basic outcomes is as follows: 

**==> picture [108 x 10] intentionally omitted <==**

Then we can begin by assigning utility 1 to the best outcome _[o]_ 2[ and utility 0 to ]  outcome _o_ 1 _o_ 2 _o_ 3 _o_ 4 _o_ 5  the worst outcomes _o_ 3 and _o_ 4 :   . There is only  utility ? 1 0 0 ?  one value left to be determined, namely the utility of _[o]_ 1[ (which is also the ] utility of _[o]_ 5[, since ] _o_ 1 ∼ _o_ 5 ). To find this value, we ask the DM to tell us what value of _p_ makes her indifferent between the lottery _L_ =  _op_ 2 1− _o_ 3 _p_  and outcome _[o]_ 1[ with certainty. Suppose that her answer is: 0.4. Then her ] normalized von Neumann-Morgenstern utility function is  outcome _o_ 1 _o_ 2 _o_ 3 _o_ 4 _o_ 5  .  Knowing this, we can predict her choice  utility 0.4 1 0 0 0.4  among any set of lotteries over the five basic outcomes. 

Test your understanding of the concepts introduced in this section, by going through the exercises in Section 4.E.2 of Appendix 4.E at the end of this chapter. 

168 

GAME THEORY – Giacomo Bonanno 

## **4.3 Expected utility: the axioms** 

We can now turn to the list of “rationality” axioms proposed by von Neumann and Morgenstern. Let _O_ = { _o_ 1, _o_ 2 ,..., _om_ } be the set of basic outcomes and L( _O_ ) the set of simple lotteries, that is, the set of probability distributions over _O_ . Let � be a binary relation on L( _O_ ) . We say that � is a von NeumannMorgenstern ranking of L( _O_ ) if it satisfies the following four axioms or properties. 

## **Axiom 1 [Completeness and transitivity].** � is complete and transitive. 

As noted in the previous section, Axiom 1 implies that there is a complete and transitive ranking of the basic outcomes. Recall that _obest_ denotes a best basic outcome and _oworst_ denotes a worst basic outcome and that we are assuming that _obest_ ≻ _oworst_ , that is, that the DM is not indifferent among all the basic outcomes. 

**==> picture [381 x 33] intentionally omitted <==**

**Axiom 3 [Continuity].** For every basic axioms _[o] i_[  there is a ] _[p] i_[∈] [0,1] such that  _obest oworst_  _oi_ ∼  _pi_ 1− _pi_  . 

Before we introduce the last axiom we need one more definition. 

**Definition 4.1.** A _compound lottery_ is a lottery of the form  _x_ 1 _x_ 2 ... _xr_   _p_ 1 _p_ 2 ... _pr_  where each _[x] i_[ is either an element of ] _[O]_[ or an element of ] L( _O_ ) . Given a compound lottery C =  _x_ 1 _x_ 2 ... _xr_  the _corresponding simple lottery_  _p_ 1 _p_ 2 ... _pr_  

**==> picture [397 x 49] intentionally omitted <==**

169 

GAME THEORY – Giacomo Bonanno 

**==> picture [266 x 92] intentionally omitted <==**

**==> picture [118 x 29] intentionally omitted <==**

**==> picture [400 x 293] intentionally omitted <==**

**Figure 4.1** The compound lottery C . 

Then _o_ 1( _x_ 1) = 13 , _o_ 1( _x_ 2 ) = 1 and ( _o_ 1 _x_ 3 ) = 15 so that _q_ 1 = 12 ( 13 ) + 14 (1)+ 14 ( 15 ) = 6028[. ] Similarly, _q_ 2 = 12 ( 16 ) + 14 (0)+ 14 (0) = 121 = 605 , _q_ 3 = 12 ( 13 ) + 14 (0)+ 14 ( 15 ) = 1360 and _q_ 4 = 12 ( 16 ) + 14 (0)+ 14 ( 35 ) = 1460 .  These numbers correspond to multiplying the probabilities along the edges of the tree of Figure 4.1 leading to an outcome, as shown in Figure 4.2 (a) and then adding up the probabilities of each outcome, as shown in Figure 4.2 (b). Thus the simple lottery _L_ C( ) that corresponds to C is _L_ (C) =  _o_ 281 _o_ 52 _o_ 133 _o_ 144  , namely the lottery shown in Figure 4.2 (b).  60 60 60 60  

170 

GAME THEORY – Giacomo Bonanno 

**==> picture [408 x 421] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 1<br>6 121 16 121 4 201 201 203<br>o o o o o o o o<br>1 2 3 4 1 1 3 4<br>(a) Simplification of Figure 4.1 obtained by condensing paths into simple edges<br>and associating with the simple edges the products of the probabilities along the<br>path.<br>28 14<br>60 60<br>5 13<br>60 60<br>o o o o<br>1 2 3 4<br>(b) Simplification of Part (a) obtained by adding, for each outcome,<br>the probabilities of that outcome.<br>**----- End of picture text -----**<br>


## **Figure 4.2** 

**Axiom 4 [Independence or substitutability].** Consider an arbitrary basic outcome _[o] i_ and an arbitrary simple lottery  _o_ 1 ... _oi_ −1 _oi oi_ +1 ... _om_  ˆ _L_ =   . If _L_[ˆ] is a simple lottery such that _[o] i_ ∼ _L_  _p_ 1 ... _pi_ −1 _pi pi_ +1 ... _pm_  then _L_ ∼ _M_ where _M_ is the simple lottery corresponding to the compound lottery C =  _o_ 1 ... _oi_ −1 _L_ ˆ _oi_ +1 ... _om_  (Definition 4.9) obtained by    _p_ 1 ... _pi_ −1 _pi pi_ +1 ... _pm_  replacing _[o] i_[  with ] _[L]_[ˆ][  in ] _[L]_[. ] 

171 

GAME THEORY – Giacomo Bonanno 

We can now prove the first theorem of the previous section. 

**Proof of Theorem 4.1.** To simplify the notation, throughout this proof we will assume that we have renumbered the basic outcomes in such a way that _obest_ = _o_ 1 and _oworst_ = _om_ . 

**==> picture [400 x 52] intentionally omitted <==**

The existence of such values ' _[s]_[  is guaranteed by the Continuity Axiom ] _[u] i_ (Axiom 3); clearly _u_ 1 = 1 and _um_ = 0 .  Now consider an arbitrary lottery 

**==> picture [398 x 88] intentionally omitted <==**

**==> picture [400 x 324] intentionally omitted <==**

172 

GAME THEORY – Giacomo Bonanno 

Note, again, that _[o]_ 3[ is assigned probability zero in ] _[L]_ 3[. By Axiom 4, ] _L_ 2 ∼ _L_ 3 ; thus, by transitivity (since _L_ 1 ∼ _L_ 2 and _L_ 2 ∼ _L_ 3 ) we have that _L_ 1 ∼ _L_ 3 . Repeating this argument we get that _L_ 1 ∼ _Lm_ −1 , where 

**==> picture [353 x 34] intentionally omitted <==**

Since _u_ 1 = 1 and _um_ = 0 , 

**==> picture [365 x 121] intentionally omitted <==**

and 

**==> picture [287 x 50] intentionally omitted <==**

**==> picture [403 x 252] intentionally omitted <==**

173 

GAME THEORY – Giacomo Bonanno 

_M_ � _M_ ′ ; by the Monotonicity Axiom (Axiom 2), _M_ � _M_ ′ if and only if _m m_ ∑ _p ui i_ ≥ ∑ _q ui i_ .  � _i_ =1 _i_ =1 

3 The following example, known as the _Allais paradox_ , suggests that one should view expected utility theory as a _prescriptive_ or _normative_ theory (that is, as a theory about how rational people should choose) rather than as a _descriptive_ theory (that is, as a theory about the actual behavior of individuals). In 1953 the French economist Maurice Allais published a paper regarding a survey he had conducted in 1952 concerning a hypothetical decision problem. Subjects “with good training in and knowledge of the theory of probability, so that they could be considered to behave rationally” were asked to rank the following pairs of lotteries: 

**==> picture [253 x 34] intentionally omitted <==**

and 

**==> picture [302 x 33] intentionally omitted <==**

Most subjects reported the following ranking: 

**==> picture [95 x 10] intentionally omitted <==**

Such ranking violates the axioms of expected utility. To see this, let _O_ = { _o_ 1, _o_ 2 , _o_ 3} with _o_ 1 = $5 million , _o_ 2 = $1 million and _o_ 3 = $0 . Let us assume that the individual in question prefers more money to less: _o_ 1 ≻ _o_ 2 ≻ _o_ 3 and has a von Neumann-Morgenstern ranking of the lotteries over _O_ .  Let _u_ 2 ∈ (0,1) is  $5 million $0  such that _D_ ∼  _u_ 2 1− _u_ 2  (the existence of such _[u]_ 2[ is guaranteed by ] the Continuity Axiom). Then, since _D_ ≻ _C_ , by transitivity 

**==> picture [289 x 34] intentionally omitted <==**

> 3 See http://en.wikipedia.org/wiki/Allais_paradox . 

174 

GAME THEORY – Giacomo Bonanno 

**==> picture [400 x 107] intentionally omitted <==**

By the Independence Axiom, _C_ ∼ _C_ ′ and thus, by (♣) and transitivity, 

**==> picture [259 x 35] intentionally omitted <==**

Hence, by the Monotonicity Axiom, _u_ 2 > 10089 + 10010 _u_ 2 , that is, 

**==> picture [263 x 26] intentionally omitted <==**

**==> picture [400 x 69] intentionally omitted <==**

Independence Axiom, _B_ ∼ _B_ ′ ; thus, since _A_ ≻ _B_ , by transitivity _A_ ≻ _B_ ′ and therefore, by the Monotonicity Axiom, 10089 > 10090 _[u]_ 2 , that is, _u_ 2 < 8990 , contradicting (♦).  Thus, if one finds the expected utility axioms compelling as axioms of rationality, then one cannot consistently express a preference for _A_ over _B_ and also a preference for _D_ over _C_ . 

Another well-known paradox is the _Ellsberg paradox_ . Suppose you are told that an urn contains 30 red balls and 60 other balls that are either blue or yellow. You don't know how many blue or how many yellow balls there are, but the number of blue balls plus the number of yellow ball equals 60 (they could be all blue or all yellow or any combination of the two). The balls are well mixed so that each individual ball is as likely to be drawn as any other. You are given a choice between the bets _A_ and _B,_ where 

_A_ = you get $100 if you pick a **red** ball and nothing otherwise, 

_B_ = you get $100 if you pick a **blue** ball and nothing otherwise. 

Many subjects in experiments state a strict preference for _A_ over _B_ : _A_ ≻ _B_ . Consider now the following bets: 

175 

GAME THEORY – Giacomo Bonanno 

C = you get $100 if you pick a **red or yellow** ball and nothing otherwise, D = you get $100 if you pick a **blue or yellow** ball and nothing otherwise. 

Do the axioms of expected utility constrain your ranking of _C_ and _D_ ? Many subjects in experiments state the following ranking: _A_ ≻ _B_ and _D C_ . All such people violate the axioms of expected utility. The fraction of red balls in the urn is 3090 = 13 Let _[p]_ 2[ be the fraction of blue balls and ] _[p]_ 3[ the fraction of ] yellow balls (either of these can be zero: all we know is that _p_ 2 + _p_ 3 = 6090 = 23 ). Then _A, B, C_ and _D_ can be viewed as the following lotteries: 

**==> picture [293 x 34] intentionally omitted <==**

**==> picture [109 x 34] intentionally omitted <==**

Let _U_ be the normalized von Neumann-Morgenstern utility function that represents the individual’s ranking; then _U_ ($100) = 1 and _U_ (0) = 0 . Thus E[ _U_ ( _A_ )] = 13 , E[ _U_ ( _B_ )] = _p_ 2 , E[ _U_ ( _C_ )] = 13 + _p_ 3 and E[ _U_ ( _D_ )] = _p_ 2 + _p_ 3 = 23 . Hence, _A_ ≻ _B_ if and only if 13 > _p_ 2 , which implies that _p_ 3 > 13 , so that E[ _U_ ( _C_ )] = 13 + _p_ 3 > E[ _U_ ( _D_ )] = 23 and thus _C_ ≻ _D_ (similarly, _B_ ≻ _A_ if and only if 13 < _p_ 2 , which implies that E[ _U_ ( _C_ )] < E[ _U_ ( _D_ )] and thus _D_ ≻ _C_ ). 

Test your understanding of the concepts introduced in this section, by going through the exercises in Section 4.E.3 of Appendix 4.E at the end of this chapter. 

176 

GAME THEORY – Giacomo Bonanno 

## **Appendix 4.E: Exercises** 

## **4.E.1. Exercises for Section 4.1:** 

## **Money lotteries and attitudes to risk.** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**==> picture [373 x 34] intentionally omitted <==**

**==> picture [340 x 33] intentionally omitted <==**

_o_ 1 = you get an invitation to have dinner at the White House _o_ 2 = you get (for free) a puppy of your choice _o_ 3 = you get $600. 

What is the expected value of this lottery? 

**Exercise 4.3** . Consider the following money lottery 

**==> picture [230 x 34] intentionally omitted <==**

- **(a)** What is the expected value of the lottery? 

- **(b)** Ann says that, between getting $20 for certain and playing the above lottery, she would prefer the $20 for certain. What is her attitude to risk? 

- **(c)** Bob prefers more money to less and has transitive preferences. He says that, given the same choice as Ann, he would prefer playing the lottery. What is his attitude to risk? 

**Exercise 4.4** . Sam has a debilitating illness and has been offered two mutually exclusive courses of action: (1) take some well-known drugs which have been tested for a long time and (2) take a new experimental drug. If he chooses (1) then for certain his pain will be reduced to a bearable level. If he chooses (2) then he has a 50% chance of being completely cured and a 50% chance of no benefits from the drug and possibly some harmful side effects. He chose (1). What is his attitude to risk? 

177 

GAME THEORY – Giacomo Bonanno 

## **4.E.2. Exercises for Section 4.2: Expected utility theory.** 

**Exercise 4.5** . Ben is offered a choice between the following two money  $0    lotteries: _A_ = [$4,000] [and] _[B ]_[= ] [$3,000]  . He says he strictly  0.8 0.2  1  prefers _B_ to _A_ . Which of the following two lotteries, _C_ and _D,_ will Ben choose if he satisfies the axioms of expected utility and prefers more money to less? 

**==> picture [253 x 33] intentionally omitted <==**

**Exercise 4.6** . There are three basic outcomes, _o_ 1, _o_ 2 and _o_ 3 . Ann satisfies the axioms of expected utility and her preferences over lotteries involving these three outcomes can be represented by the following von NeumannMorgenstern utility function: _V_ ( _o_ 2 ) = _a_ > _V_ ( _o_ 1) = _b_ > _V_ ( _o_ 3 ) = _c_ . Normalize the utility function. 

**Exercise 4.7** . Consider the following lotteries: 

**==> picture [395 x 75] intentionally omitted <==**

Jennifer says that she is indifferent between lottery _L_ 1 and getting $2,000 for certain. She is also indifferent between lottery _L_ 2 and getting  $1,000 for certain. Finally, she says that between _L_ 3 and _L_ 4 she would choose L3.  Is she rational according to the theory of expected utility? [Assume that  she prefers more money to less.] 

**==> picture [400 x 169] intentionally omitted <==**

178 

GAME THEORY – Giacomo Bonanno 

**Exercise 4.9** . Consider the following lotteries: 

**==> picture [308 x 33] intentionally omitted <==**

- **(a)** Which lottery would a risk neutral person choose? 

- **(b)** Paul’s von Neumann-Morgenstern utility-of-money function is _U_ ( _m_ ) = ln( _m_ ), where ln denotes the natural logarithm. Which lottery would Paul choose? 

**Exercise 4.10** . There are five basic outcomes. Jane has a von NeumannMorgenstern ranking of the set of lotteries over the set of basic outcomes that can be represented by either of the utility functions _U_ or _V_ given below: 

**==> picture [162 x 52] intentionally omitted <==**

- **(a)** Show how to normalize each of _U_ and _V_ and verify that you get the same normalized utility function. 

- **(b)** Show how to transform _U_ into _V_ with a positive affine transformation of the form _x_ ֏ _ax_ + _b_ with _a_ , _b_ ∈ **R** and _a_ > 0. 

**==> picture [399 x 34] intentionally omitted <==**

- **(a)** Ann has the following von Neumann-Morgenstern utility function: _U Ann_ ( _m_ ) = _m_ . How does she rank the two lotteries? 

- **(b)** Bob has the following von Neumann-Morgenstern utility function: 4 

- _m_ 

- _U Bob_ ( _m_ ) = 2 _m_ − 1003 . How does he rank the two lotteries? 

- **(c)** Verify that both Ann and Bob are risk averse, by determining what they would choose between lottery _[L]_ 4[ and its expected value for certain. ] 

179 

GAME THEORY – Giacomo Bonanno 

**4.E.2. Exercises for Section 4.3: Expected utility axioms.** The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 4.12** . Let _O_ = { _o_ 1, _o_ 2 , _o_ 3, _o_ 4} . Find the simple lottery corresponding to the following compound lottery 

**==> picture [200 x 54] intentionally omitted <==**

**Exercise 4.13** . Let _O_ = { _o_ 1, _o_ 2 , _o_ 3, _o_ 4} . Suppose that the DM has a von Neumann-Morgenstern ranking of L( _O_ ) and states the following indifference: _o_ 1 ∼  _o_ 12 _o_ 34  and _o_ 2 ∼  _o_ 33 _o_ 24  . Find a lottery that the DM considers just as good  4 4   5 5  as _L_ =  _o_ 11 _o_ 2 2 _o_ 1 3 _o_ 1 4   3 9 9 3 [.  ] 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

## **Exercise 4.14: Challenging Question.** 

Would you be willing to pay more in order to reduce the probability of dying within the next hour from one sixth to zero or from four sixths to three sixths? Unfortunately, this is not a hypothetical question: you accidentally entered the office of an Italian mad scientist and have been overpowered and tied to a chair. The mad scientist has put six glasses in front of you, numbered 1 to 6, and tells you that one of them contains a deadly poison and the other five a harmless liquid. He says that he is going to roll a die and make you drink from the glass whose number matches the number that shows up from the rolling of the die. You beg to be exempted and he asks you “what is the largest amount of money that you would be willing to pay to replace the glass containing the poison with one containing a harmless liquid?”. Interpret this question as “what sum of money _x_ makes you indifferent between (1) leaving the poison in whichever glass contains it and rolling the die, and (2) reducing your wealth by $ _x_ and rolling the die after the poison has been replaced by a harmless liquid”. Your answer is: $ _X_ . Then he asks you “suppose that instead of one glass with poison there had been four glasses with poison (and two with a harmless liquid); what is the largest amount of money that you would be willing to pay to replace one glass with poison with a glass containing a harmless liquid (and thus roll the die with 3 glasses with poison and 3 with a harmless liquid)?”. Your answer is: $ _Y_ . Show that if _X_ > _Y_ then you do not satisfy the axioms of Expected Utility Theory. [Hint: think about what the basic outcomes are; assume that you do not care about how much money is left in your estate if you die and that, when alive, you prefer more money to less.] 

180 

GAME THEORY – Giacomo Bonanno 

## **Appendix 4.S: Solutions to exercises** 

**Exercise 4.1.** The expected value of the lottery 

**==> picture [118 x 34] intentionally omitted <==**

**==> picture [168 x 26] intentionally omitted <==**

**Exercise 4.2.** This was a trick question! There is no expected value because the basic outcomes are not numbers. 

**Exercise 4.3. (a)** The expected value is 

**==> picture [395 x 26] intentionally omitted <==**

- **(b)** Presumably Ann prefers more money to less, so that she prefers $21.917 to $20. She said that she prefers $20 to the lottery _L_ . Thus, assuming that her preferences are transitive, she prefers $21.917 to _L_ . Hence she is risk averse. 

- **(c)** The answer is: we cannot tell. First of all, since Bob prefers more money to less, he prefers $21.917 to $20. Bob could be risk neutral, because a risk neutral person would be indifferent between _L_ and $21.917; since Bob prefers $21.917 to $20 and has transitive preferences, if risk neutral he would prefer _L_ to $20 for certain. However, Bob could also be risk loving: a risk-loving person prefers _L_ to $21.917 and we know that he prefers $21.917 to $20; thus, by transitivity, if risk loving, he would prefer _L_ to $20 for certain. But Bob could also be risk averse: he could consistently prefer $21.917 to _L_ and _L_ to $20 (for example, he could consider _L_ to be just as good as $20.50). 

**Exercise 4.4.** Just like Exercise 4.2, this was a trick question! Here the basic outcomes are not sums of money but states of health. Since the described choice is not one between money lotteries, the definitions of risk aversion/neutrality/love are not applicable. 

**Exercise 4.5.** Since Ben prefers _B_ to _A_ , he must prefer _D_ to _C_ . 

_Proof:_ Let _U_ be a von Neumann-Morgenstern utility function that represents Ben's preferences. Let U($4,000) = _a_ , U($3,000) = _b_ and U($0) = _c_ . Since Ben prefers more money to less, _a_ > _b_ > _c_ . Now, _EU_ ( _A_ ) = 0.8 _U_ ($4,000) + 0.2 _U_ ($0) = 0.8 _a_ + 0.2 _c_ and _EU_ ( _B_ ) = _U_ ($3,000) = _b_ . Since Ben prefers _B_ to _A_ , it must be that _b_ > 0.8 _a_ + 0.2 _c_ .  Let us now compare 

181 

GAME THEORY – Giacomo Bonanno 

_C_ and _D_ : _EU_ ( _C_ ) = 0.2 _a_ + 0.8 _c_ and _EU_ ( _D_ ) = 0.25 _b_ + 0.75 _c_ . Since _b_ > 0.8 _a_ + 0.2 _c_ , 0.25 _b_ > 0.25(0.8 _a_ + 0.2 _c_ ) = 0.2 _a_ + 0.05 _c_ and thus, adding 0.75 _c_ to both sides, we get that 0.25 _b_ + 0.75 _c_ > 0.2 _a_ + 0.8 _c_ , that is, _EU_ ( _D_ ) > _EU_ ( _C_ ), so that _D_ ≻ _C_ . 

**Exercise 4.6.** Define the function _U_ as follows: 

**==> picture [198 x 26] intentionally omitted <==**

Then _U_ represents the same preferences as _V_ (note that, by hypothesis, _a_ > _c_ and thus _a_ 1− _c_[>] 0 ). Then 

**==> picture [324 x 57] intentionally omitted <==**

_b_ − _c_ Note that, since _a_ > _b_ > _c_ , 0 < < 1. _a_ − _c_ 

**==> picture [403 x 181] intentionally omitted <==**

**==> picture [403 x 90] intentionally omitted <==**

182 

GAME THEORY – Giacomo Bonanno 

**==> picture [403 x 106] intentionally omitted <==**

**Exercise 4.9. (a)** The expected value of _L_ 2 is 101 (30) + 104 (28) + 105 8 = 18.2 . The expected value of _L_ 1 is 102 (30) + 101 (28) + 101 (24) + 102 (18) + 104 (8) = 18 . Hence a riskneutral person would prefer _L_ 2 to _L_ 1. 

1 2 1 **(b)** The expected utility of _L_ 2 is ⋅ln(30) + ⋅ln(28) + ⋅ln(8) = 2.713  while the 10 5 2 1 1 1 2 expected utility of _L_ 1 is[1] ⋅ln(30) + ⋅ln(28) + ⋅ln(24) + ⋅ln(18) + ⋅ln(8) = 2.741. 5 10 10 5 5 Thus Paul prefers _L_ 1 to _L_ 2. 

**Exercise 4.10. (a)** To normalize _U_ first add 10 to each value and then divide by 180. Denote the normalization of _U_ by _U_ . Then 

**==> picture [267 x 34] intentionally omitted <==**

To normalize _V_ first subtract 5 from each value and then divide by 100. Denote the normalization of _V_ by _V_ . Then 

**==> picture [248 x 34] intentionally omitted <==**

**(b)** The transformation is of the form _V_ ( _o_ ) = _aU_ ( _o_ ) + _b_ . To find the values of _a_ and _b_ plug in two sets of values and solve the system of equations 44 _a_ + _b_ = 32 .  The solution is _a_ = 12[,] _b_ = 10 . Thus _V_ ( _o_ ) = 12 _U_ ( _o_ ) +10 . 170 _a_ + _b_ = 95 

**Exercise 4.11. (a)** Ann prefers _L_ 3 to _L_ 4 . In fact, E[ _U Ann_ ( _L_ 3)] = 28 = 5.2915 while E[ _U Ann_ ( _L_ 4 )] = 12 10 + 12 50 = 5.1167 . 

**==> picture [403 x 66] intentionally omitted <==**

183 

GAME THEORY – Giacomo Bonanno 

- **(c)** The expected value of lottery _[L]_ 4[ is $30; thus a risk-averse person would ][. We saw in part (a) that ] 

- strictly prefer $30 with certainty to the lottery _[L]_ 4[ is 5.1167; the utility of $30 is ] 

- for Ann the expected utility of lottery _[L]_ 4 30 = 5.47723 . Thus Ann would indeed choose $30 for certain over the 

- lottery _[L]_ 4[. We saw in part (b) that for Bob the expected utility of lottery ] 

   - 304 

   - _[L]_ 4[ is 56.87; the utility of $30 is ] 2(30) − 1003 = 59.19 . Thus Bob would[. ] 

   - indeed choose $30 for certain over the lottery _[L]_ 4 

**==> picture [400 x 54] intentionally omitted <==**

**==> picture [400 x 101] intentionally omitted <==**

**Exercise 4.14.** Let _W_ be your initial wealth. The basic outcomes are: 

1. you do not pay any money, don’t die and live to enjoy your wealth _W_ (denote this outcome by _A_ 0) _,_ 

2. you pay $ _Y_ , don’t die and live to enjoy your remaining wealth _W_ − _Y_ (call this outcome _AY_ ), 

3. you pay $ _X_ , don’t die and live to enjoy your remaining wealth _W_ − _X_ (call this outcome _AX_ ), 

4. you die (call this outcome _D_ ); this could happen because (a) you do not pay any money, roll the die and drink the poison or (b) you pay $ _Y_ , roll the die and drink the poison; we assume that you are indifferent between these two outcomes. 

_X_ > _Y_ Since, by hypothesis, , your ranking of these outcomes must be _A_ 0 ≻ _AY_ ≻ _AX_ ≻ _D_ . If you satisfy the von Neumann-Morgenstern axioms, then your preferences can be represented by a von Neumann-Morgenstern utility function _U_ defined on the set of basic outcomes. We can normalize your utility function by setting _U_ ( _A_ 0 ) = 1 and _U_ ( _D_ ) = 0 . Furthermore, it must be that 

**==> picture [235 x 13] intentionally omitted <==**

184 

GAME THEORY – Giacomo Bonanno 

The maximum amount _p_ that you are willing to pay is that amount that makes you indifferent between (1) rolling the die with the initial number of poisoned glasses and (2) giving up $ _p_ and rolling the die with one less poisoned glass. Thus − based on your answers − you are indifferent between the two lotteries 

**==> picture [400 x 130] intentionally omitted <==**

185 

GAME THEORY – Giacomo Bonanno 

**==> picture [106 x 119] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>5<br>**----- End of picture text -----**<br>


## Mixed Strategies in Strategic-Form Games 

## **5.1 Strategic-form games with cardinal payoffs** 

t the end of Chapter 3 we discussed the possibility of incorporating random events in extensive-form games by means of chance moves. A The introduction of chance moves gives rise to probabilistic outcomes and thus to the issue of how a player might rank such outcomes. Random events can also occur in strategic-form games, as the following example illustrates. 

**Example 5.1.** Consider the following, very simple, first-price auction. Two players simultaneously submit a bid for a painting. Only two bids are possible: $100 and $200. If one player bids $200 and the other $100 then the high bidder wins the painting and has to pay her own bid. If the two players bid the same amount then a fair coin is tossed and if the outcome is Heads the winner is Player 1 (who then has to pay her own bid) while if the outcome is Tails the winner is Player 2 (who then has to pay her own bid). Define the following basic outcomes: 

**==> picture [219 x 67] intentionally omitted <==**

Then this situation can be represented by means of the game-frame in strategic form shown in Table 5.1. 

186 

GAME THEORY – Giacomo Bonanno 

**Player 2** 

**==> picture [226 x 121] intentionally omitted <==**

**----- Start of picture text -----**<br>
bid $100 bid $200<br>bid   o 1 o 2 <br>$100  1 1  [o] 3<br> 2 2 <br>Player 1<br>$200bid [o] 4  o 13 o 14 <br> 2 2 <br>**----- End of picture text -----**<br>


where 

_o_ 1 : Player 1 gets the painting and pays $100 _o_ 2 : Player 2 gets the painting and pays $100 _o_ 3 : Player 2 gets the painting and pays $200 _o_ 4 : Player 1 gets the painting and pays $200 

## **Table 5.1** 

A game-frame in strategic form representing Example 5.1 

Suppose that Player 1 ranks the basic outcomes as follows: _o_ 1 ≻ _o_ 4 ≻ _o_ 2 ∼ _o_ 3 , that is, she prefers winning to not winning; conditional on winning, she prefers to pay less and, conditional on not winning, she is indifferent as to how much Player 2 pays. Suppose also that Player 1 believes that Player 2 is going to submit a bid of $100 (perhaps she has been informed of this by somebody spying on Player 2). What should we expect Player 1 to do? Knowing her ranking of the basic outcomes is of no help, because we need to know how she 

 _o_ 1 _o_ 2  ranks the probabilistic outcome  1 1  relative to the basic outcome _[o]_ 4[.  ]  2 2  

The theory of expected utility introduced in Chapter 4 provides one possible answer to the question of how players rank probabilistic outcomes. With the aid of expected utility theory we can now generalize the definition strategicform game. First we generalize the notion of game-frame in strategic form (Definition 1.1, Chapter 1) by allowing probabilistic outcomes, or lotteries, to be associated with strategy profiles.  In the following definition, the bulleted items coincide with the first three items of Definition 1.1 (Chapter 1); the modified item is the last one, preceded by the symbol ♦. 

187 

GAME THEORY – Giacomo Bonanno 

**Definition 5.1.** A _game-frame in strategic form_ is a quadruple _I_ ,( _Si_ ) _i_ ∈ _I_ , _O_ , _f_ where: 

- _I_ = {1,…, _n_ } is a set of _players_ ( _n_ ≥ 2). 

- For every Player _i_ ∈ _I_ , _[S] i_[ is the set of ] _[strategies]_[ (or choices) of Player ] _[i]_[. As ] before, we denote by _S_ = _S_ 1 ×[...] × _Sn_ the set of _strategy profiles_ . 

- _O_ is a set of _basic outcomes_ . 

- ♦ _f_ : _S_ → L( _O_ ) is a function that associates with every strategy profile _s_ a lottery over the set of basic outcomes _O_ (as in Chapter 4, we denote by L( _O_ ) the set of lotteries, or probability distributions, over _O_ ). 

If,  for every _s_ ∈ _S_ , _f_ ( _s_ ) is a degenerate lottery (that is, a basic outcome) then we are back to Definition 1.1 (Chapter 1). 

From a game-frame one obtains a game by adding, for every player _i_ ∈ _I_ , a von Neumann-Morgenstern ranking � _i_ of the elements of L( _O_ ) . It is more convenient to represent such a ranking by means of a von NeumannMorgenstern utility function _U i_ : _O_ → **R** . We denote by E[ _U i_ ( _f_ ( _s_ ))] the expected utility of lottery _f_ ( _s_ ) ∈ L( _O_ ) for Player _i_ .  The following definition mirrors Definition 1.2 of Chapter 1. 

**Definition 5.2.** A _game in strategic form with cardinal payoffs_ is a quintuple _I_ ,( _Si_ ) _i_ ∈ _I_ , _O_ , _f_ ,(� _i_ ) _i_ ∈ _I_ where: 

- _I_ ,( _Si_ ) _i_ ∈ _I_ , _O_ , _f_ is a game-frame in strategic form (Definition 5.1) and 

- for every Player _i_ ∈ _I_ , � _i_ is a von Neumann-Morgenstern ranking of the set of lotteries L( _O_ ) . 

If we represent each ranking � _i_ by means of a von Neumann-Morgenstern utility function _U i_ and define π _i_ : _[S]_ → **R** by π _i_ ( _s_ ) = E[ _U i_ ( _f_ ( _s_ ))] , then the triple _I_ , ( _S_ 1,..., _S n_ ) ,(π1,...,π _n_ ) is called a _reduced-form game in strategic form with cardinal payoffs_ (‘reduced-form’ because some information is lost, namely the specification of the possible outcomes). The function π _i_ : _[S]_ → **R** is called the _von Neumann-Morgenstern payoff  function_ of Player _i_ . 

For example, consider the first-price auction of Example 5.1 whose game-frame in strategic form was shown in Table 5.1.  Let _O_ = { _o_ 1, _o_ 2 , _o_ 3, _o_ 4} and suppose that Player 1 has a von Neumann-Morgenstern ranking of L( _O_ ) that is 

188 

GAME THEORY – Giacomo Bonanno 

represented by the following von Neumann-Morgenstern utility function _U_ 1 (note that the implied ordinal ranking of the basic outcomes is indeed _o_ 1 ≻ _o_ 4 ≻ _o_ 2 ∼ _o_ 3 ): 

**==> picture [132 x 28] intentionally omitted <==**

**==> picture [400 x 33] intentionally omitted <==**

expected utility of lottery  _o_ 13 _o_ 14  is 1.5. Suppose also that Player 2 has  2 2  (somewhat spiteful) preferences represented by the following von NeumannMorgenstern utility function _U_ 2 : 

**==> picture [400 x 66] intentionally omitted <==**

expected utility of lottery  _o_ 13 _o_ 14  is 4.5. Then we can represent the game in  2 2  reduced form as shown in Table 5.2. 

**Player 2** 

**==> picture [231 x 77] intentionally omitted <==**

**Table 5.2** 

A cardinal game in reduced form based on the game-frame of Table 5.1 

The game of Table 5.2 does not have any Nash equilibria. However, we will show in the next section that if we extend the notion of strategy, by allowing players to choose randomly, then the  game of Table 5.2 does have a Nash equilibrium. 

Test your understanding of the concepts introduced in this section, by going through the exercises in Section 5.E.1 of Appendix 5.E at the end of this chapter. 

189 

GAME THEORY – Giacomo Bonanno 

## **5.2 Mixed strategies** 

**Definition 5.3.** Consider a game in strategic form with cardinal payoffs and recall that[ denotes the set of strategies of Player ] _[i]_[. From now on, we shall ] _[S] i_ call[ the set of ] _[pure strategies]_[ of Player ] _[i.]_[ We assume that ][ is a finite set (for ] _[S] i[S] i_ every _i_ ∈ _I_ ). A _mixed strategy_ of Player _i_ is a probability distribution over the set of pure strategies _[S] i_[. The set of mixed strategies of Player ] _[i ]_[is denoted by ][Σ] _i_[.  ] 

**Remark 5.1.** Since among the mixed strategies of Player _i_ there are the degenerate strategies that assign probability 1 to a pure strategy, the set of mixed strategies includes the set of pure strategies (viewed as degenerate probability distributions). 

For example, one possible mixed strategy for Player 1 in the game of Table 5.2  $100 $200  is  1 2  . The traditional interpretation of a mixed strategy is in terms  3 3  of objective randomization: the player, instead of choosing a pure strategy 4 herself, delegates the choice to a random device. For example, Player 1  $100 $200  choosing the mixed strategy  1 2  is interpreted as a decision to let,  3 3  

say, a die determine whether she will bid $100 or $200: Player 1 will roll a die and if the outcome is 1 or 2 then she will bid $100, while if the outcome is 3, 4, 5 or 6 then she will bid $200. Suppose that Player 1 chooses this mixed strategy  $100 $200  and Player 2 chooses the mixed strategy  3 2  . Since the players rely  5 5  

on independent random devices, this pair of mixed strategies gives rise to the following probabilistic outcome: 

**==> picture [372 x 73] intentionally omitted <==**

> 4 An alternative interpretation of mixed strategies in terms of beliefs will be discussed in a later chapter. 

190 

GAME THEORY – Giacomo Bonanno 

If the two players have von Neumann-Morgenstern preferences, then - by the Compound Lottery Axiom (Chapter 4) – they will view the above as the following lottery: 

**==> picture [162 x 34] intentionally omitted <==**

Using the von Neumann-Morgenstern utility functions postulated above, 

**==> picture [400 x 136] intentionally omitted <==**

Note that we can calculate these payoffs in a different − but equivalent − way by using the reduced-form game of Table 5.2, as follows. 

**==> picture [380 x 52] intentionally omitted <==**

so that the expected payoff of Player 1 is 153 (2.5) + 152 (1) + 156 (2) + 154 (1.5) = 5530 and the expected payoff of Player 2 is 153 (3.5) + 152 (4) + 156 (5) + 154 (4.5) = 13330 . 

The above example motivates the following definition. First some notation. Let σ _i_ ∈Σ _i_ be a mixed strategy of player _i_ ; then, for every pure strategy _si_ ∈ _Si_ of 5 Player _i_ , we denote by σ _i_ ( _[s] i_ ) the probability that σ _i_ assigns to _[s] i_[.] Let Σ  be the set of mixed-strategy profiles, that is, Σ = Σ1 ×[...] ×Σ _n_ . Consider a mixedstrategy profile σ = (σ1,...,σ _n_ ) ∈Σ  and a pure-strategy profile _s_ = ( _s_ 1,..., _sn_ ) ∈ _S_ ; 

> 5 In the above example, if σ1 =  $1001 $2002  then σ1($200) = 23 .  3 3  

191 

GAME THEORY – Giacomo Bonanno 

then we denote by σ( _s_ ) the product of the probabilities σ _i_ ( _[s] i_ ) , that is, _n_ 6 σ( _s_ ) = ∏σ _i_ ( _si_ ) = σ1( _s_ 1) ×...×σ _n_ ( _sn_ ) . _i_ =1 

**Definition 5.4.** Consider a reduced-form game in strategic form with cardinal payoffs _G_ = _I_ ,( _S_ 1,..., _Sn_ ),(π1,...,π _n_ ) (Definition 5.2), where, for every Player _i_ ∈ _I ,_ the set of pure strategies _[S] i_[ is finite. Then the ] _[mixed-strategy extension][of ] G_ is the reduced-form game in strategic form _I_ , (Σ1,..., Σ _n_ ), (Π1,..., Π _n_ ) where, for every Player _i_ ∈ _I ,_ 

- [ is the set of mixed strategies of Player ] _[i]_[ in ] _[G]_[ (that is, ][ is the set of ] 

- [Σ] _i_[Σ] _i_ probability distributions over _[S] i_[).  ] 

**==> picture [357 x 25] intentionally omitted <==**

**Definition 5.5.** Fix a reduced-form game in strategic form with cardinal payoffs _G_ = _I_ ,( _S_ 1,..., _Sn_ ), (π1,...,π _n_ ) (Definition 5.3), where, for every _i_ ∈ _I ,_ the set of pure strategies _[S] i_[ is finite. A ] _[Nash equilibrium in][mixed-strategies of G]_ is a Nash equilibrium of the mixed-strategy extension of _G_ . 

For example, consider the reduced-form game of Table 5.2, which is reproduced in Table 5.3 below with all the payoffs multiplied by 10 (this corresponds to representing the preferences of the players with different utility functions that are a obtained from the ones used above by multiplying them by 

 $100 $200   $100 $200  10). Is σ = (σ1,σ2 ) with σ1 =  1 2  and σ2 =  3 2  a mixed-strategy  3 3   5 5  Nash equilibrium of this game? 

**==> picture [400 x 102] intentionally omitted <==**

192 

GAME THEORY – Giacomo Bonanno 

**Player 2** 

||**Player 2**|**Player 2**|
|---|---|---|
|_$100_<br>_$200_<br>**Player 1**|_$100_<br>_$200_||
||**25**<br>**35**|**10**<br>**40**|
||**20**<br>**50**|**15**<br>**45**|



## **Table 5.3** 

The game of Table 5.2 with the payoffs multiplied by 10 

The payoff of Player 1 is Π1(σ1,σ2 ) = 153 (25) + 152 (10) + 156 (20) + 154 (15) = 553  $100 $200  ˆ  $100 $200  = 18.33. If Player 1 switched from σ1 =  1 2  to σ1 =    3 3   1 0 [, that is, to ] the pure strategy $100, then Player 1’s payoff would be larger: Π1(σˆ1,σ2 ) = 53 (25) + 52 (10) = 19 . Thus (σ1,σ2 ) is not a Nash equilibrium. 

John Nash, who shared the 1994 Nobel prize in economics with John Harsanyi and Reinhard Selten, proved the following theorem. 

**Theorem 5.1 [Nash, 1951].** Every reduced-form game in strategic form with cardinal payoffs _I_ , ( _S_ 1,..., _S n_ ) ,(π1,...,π _n_ ) (Definition 5.2), where, for every Player _i_ ∈ _I ,_ the set of pure strategies _[S] i_[ is finite, has at least one Nash ] equilibrium in mixed-strategies _._ We will not give the proof of this theorem, since it is rather complex (it requires the use of fixed-point theorems). 

Going back to the game of Table 5.3, let us verify that, on the other hand, * * * * *  $100 $200  σ = (σ1 ,σ2 ) with σ1 = σ2 =  1 1  is a Nash equilibrium in mixed  2 2  strategies. The payoff of Player 1 is 

Π1(σ1*,σ2*) = 14 (25) + 14 (10) + 14 (20) + 14 (15) = 704 = 17.5 . 

Could Player 1 obtain a larger payoff with some other mixed strategy  $100 $200  σ1 =  _p_ 1− _p_ [ for some ] _p_ ≠ 12 ? Fix an arbitrary _p_ ∈[0,1] and let us compute 

193 

GAME THEORY – Giacomo Bonanno 

**==> picture [400 x 129] intentionally omitted <==**

*  $100 $200  Thus if  Player 2 uses the mixed strategy σ2 =  1 1  , then _Player 1 gets the_  2 2  _same payoff no matter what mixed strategy she employs_ . It follows that any mixed *  $100 $200  strategy of Player 1 is a best reply to σ2 =  1 1  ; in particular,  2 2  *  $100 $200  *  $100 $200  σ1 =  1 1  σ2 =  1 1   2 2 [ is a best reply to ]  2 2 [. It is easy to verify that the ] same applies to Player 2: any mixed strategy of Player 2 is a best reply to Player *  $100 $200  * * * 1’s mixed strategy σ1 =  1 1  . Hence σ = (σ1 ,σ2 ) is indeed a Nash  2 2  equilibrium in mixed strategies. 

We will see in the next section that this “indifference” phenomenon is true in general. 

**Remark 5.2.** Since, among the mixed strategies of Player _i_ there are the degenerate strategies that assign probability 1 to a pure strategy (Remark 5.5), every Nash equilibrium in pure strategies is also a Nash equilibrium in mixed strategies. That is, the set of mixed-strategy Nash equilibria includes the set of pure-strategy Nash equilibria. 

Test your understanding of the concepts introduced in this section, by going through the exercises in Section 5.E.2 of Appendix 5.E at the end of this chapter. 

194 

GAME THEORY – Giacomo Bonanno 

## **5.3 Computing the mixed-strategy Nash equilibria** 

How can we find the mixed-strategy equilibria of a given game? The first important observation is that if a pure strategy is strictly dominated by another pure strategy then it cannot be played with positive probability at a Nash equilibrium. Thus, for the purpose of finding Nash equilibria, one can delete all the strictly dominated strategies and focus on the resulting game. But then the same reasoning applies to the resulting game and one can delete all the strictly dominated strategies in that game, and so on. Thus we have the following observation. 

**Remark 5.3.** In order to find the mixed-strategy Nash equilibria of a game one can first apply the iterated deletion of strictly dominated strategies (IDSDS: Section 1.5.1, Chapter 1) and then find the Nash equilibria of the resulting game (which can then be viewed as Nash equilibria of the original game where all the pure strategies that were deleted are assigned zero probability). Note, however, that – as we will see in Section 5.4 - one can perform more deletions than allowed by the IDSDS procedure. 

For example, consider the game of Table 5.4. 

|_A_<br>_B_<br>_C_<br>_D_<br>**Player**<br>**1**|**Player**<br>**2**<br>_E_<br>_F_<br>_G_|**Player**<br>**2**<br>_E_<br>_F_<br>_G_|**Player**<br>**2**<br>_E_<br>_F_<br>_G_|**Player**<br>**2**<br>_E_<br>_F_<br>_G_|
|---|---|---|---|---|
||**2**<br>**4**|**3**<br>**3**|**6**|**0**|
||**4**<br>**0**|**2**<br>**4**|**4**|**2**|
||**3**<br>**3**|**4**<br>**2**|**3**|**1**|
||**3**<br>**6**|**1**<br>**1**|**2**|**6**|



**Table 5.4** 

A reduced-form game with cardinal payoffs 

In this game there are no pure-strategy Nash equilibria; however, by Nash’s theorem there will be at least one mixed-strategy equilibrium. To find it we can first note that, for Player 1, _D_ is strictly dominated by _B_ ; deleting _D_ we get a smaller game where, for Player 2, _G_ is strictly dominated by _F_ . Deleting _G_ we are left with a smaller game where _A_ is strictly dominated by _C_ . Deleting _A_ we are left with the game shown in Table 5.5. 

195 

GAME THEORY – Giacomo Bonanno 

|_B_<br>_C_<br>**Player**<br>**1**|_E_<br>_F_<br>**Player  2**|_E_<br>_F_<br>**Player  2**|
|---|---|---|
||**4**<br>**0**|**2**<br>**4**|
||**3**<br>**3**|**4**<br>**2**|



**Table 5.5** 

The result of applying the IDSDS procedure to the game of Table 5.4. 

We will see below that the game of Table 5.5 has a unique Nash equilibrium in   _B C_  _E F_   mixed strategies given by   1 4 , 2 1   . Thus the game of Table 5.4 has   5 5  3 3   a unique Nash equilibrium in mixed strategies given by   _A B C D_  _E F G_     0 1 4 0 , 2 1 0   .   5 5  3 3   

Once we have simplified the game as suggested in Remark 5.3, in order to find the mixed-strategy Nash equilibria we can use the following result. First we recall some notation that was introduced in Chapter 1. Given a mixed-strategy profile σ = (σ1,...,σ _n_ ) and a Player _i_ , we denote by σ− _i_ = (σ1,...,σ _i_ −1,σ _i_ +1,...,σ _n_ ) the profile of strategies of the players other than _i_ and use (σ _i_ ,σ − _i_ ) as an alternative notation for σ; furthermore, (τ _i_ ,σ − _i_ ) denotes the result of replacing σ _i_ with τ _i_ in σ , that is, (τ _i_ ,σ − _i_ ) = (σ1,...,σ _i_ −1,τ _i_ ,σ _i_ +1,...,σ _n_ ) . 

**Theorem 5.2.** Consider a reduced-form game in strategic form with cardinal * * * payoffs. Suppose that σ = (σ1 ,...,σ _n_ ) is a Nash equilibrium in mixed strategies. Consider an arbitrary Player _i_ . Let Π* _i_ = Π _i_ ([σ] *) be the payoff of Player _i_ at this Nash equilibrium and let _sij_ , _sik_ ∈ _Si_ be two pure strategies of Player _i_ such that * * σ _i_ ( _[s] ij_ ) > 0 and σ _i_ ( _[s] ik_ ) > 0 , that is, _[s] ij_[ and ] _[s] ik_[ are two pure strategies to which ] the mixed strategy σ _i_ * of Player _i_ assigns positive probability. Then Π _i_ (( _sij_ ,σ−* _i_ )) = Π _i_ (( _sik_ ,σ−* _i_ )) = Π* _i_ . In other words, when the other players use the mixed-strategy profile σ −* _i_ , Player _i_ gets the same payoff no matter whether she plays the mixed strategy σ _i_ * or the pure strategy _[s] ij_[ or the pure strategy ] _[s] ik_[. ] 

The details of the proof of Theorem 5.2 will be omitted, but the idea is simple: if _[s] ij_[ and ] _[s] ik_[ are two pure strategies to which the mixed strategy ] σ _i_ * of Player _i_ 

196 

GAME THEORY – Giacomo Bonanno 

assigns positive probability and Π _i_ (( _sij_ ,σ−* _i_ )) > Π _i_ (( _sik_ ,σ−* _i_ )) , then Player _i_ can increase her payoff from Π* _i_ = Π _i_ ([σ] *) to a larger number by reducing the probability of _[s] ik_[ to zero and adding that probability to ] σ _i_ *( _[s] ij_ ) , that is, by * ˆ ˆ switching from σ _i_ to the mixed strategy σ _i_ obtained as follows: σ _i_ ( _[s] ik_ ) = 0 , ˆ * * ˆ * σ _i_ ( _sij_ ) = σ _i_ ( _sij_ ) + σ _i_ ( _sik_ ) and, for every other _si_ ∈ _Si_ , σ _i_ ( _si_ ) = σ _i_ ( _si_ ) . But this * * * would contradict the hypothesis that σ = (σ1 ,...,σ _n_ ) is a Nash equilibrium. 

Let us now go back to the game of Table 5.5, reproduced below, and see how we can use Theorem 5.2 to find the Nash equilibrium in mixed strategies. 

|_B_<br>_C_<br>**Player**<br>**1**|_E_<br>_F_<br>**Player  2**|_E_<br>_F_<br>**Player  2**|
|---|---|---|
||**4**<br>**0**|**2**<br>**4**|
||**3**<br>**3**|**4**<br>**2**|



We want to find values of _p_ and _q,_ strictly between 0 and 1, such that   _B C_  _E F_     _p_ 1− _p_ , _q_ 1− _q_   is a Nash equilibrium. By Theorem 5.2, if Player 1  _E F_  played the pure strategy _B_ against  _q_ 1− _q_ [  she should get the same payoff as if ] she were to play the pure strategy _C_ . The former would give her a payoff of 4 _q_ + 2(1− _q_ ) and the latter a payoff of 3 _q_ + 4(1− _q_ ) . Thus we need _q_ to be such that 4 _q_ + 2(1− _q_ ) = 3 _q_ + 4(1− _q_ ) , that is, _q_ = 23 . When _q_ = 23 , both _B_ and _C_ give Player 1 a payoff of 103[ and thus any mixture of ] _[B]_[ and ] _[C]_[ would also give the ] same payoff of 103[. In other words, Player 1 is indifferent among all her mixed ]  _E F_  strategies and thus any mixed strategy is a best response to  2 1  . Similar  3 3  reasoning for Player 2 reveals that, by Theorem 5.2, we need _p_ to be such that  _B C_  0 _p_ + 3(1− _p_ ) = 4 _p_ + 2(1− _p_ ) , that is, _p_ = 15 . Against  1 4  any mixed strategy  5 5  of Player 2 gives him the same payoff of 125[; thus any mixed strategy of Player 2 ]  _B C_    _B C_  _E F_   is a best reply to  1 4    1 4 , 2 1   is a Nash  5 5 [. It follows that ]   5 5  3 3   equilibrium. 

197 

GAME THEORY – Giacomo Bonanno 

**Remark 5.4.** It follows from Theorem 5.2, and was illustrated in the above example, that at a mixed strategy Nash equilibrium where Player _i_ plays two or more pure strategies with positive probability, Player _i_ does not have an incentive to use that mixed strategy: she would get the same payoff if, instead of randomizing, she played with probability 1 one of the pure strategies in the support of her mixed strategy (that is, if she increased the probability of any 8 pure strategy from a positive number to 1). _The only purpose of randomizing is to make the other player indifferent among two or more of his own pure strategies._ 

**==> picture [400 x 80] intentionally omitted <==**

**Player 2** 

|_A_<br>**Player 1**<br>_B_<br>_C_|_D_<br>_E_|_D_<br>_E_|
|---|---|---|
||**3**<br>**0**|**0**<br>**2**|
||**0**<br>**2**|**3**<br>**0**|
||**2**<br>**0**|**2**<br>**1**|



**Table 5.6** 

A reduced-form game with cardinal payoffs 

 _D E_  Given that Player 2 plays the mixed strategy  1 1   2 2 [, Player 1 is indifferent ] 

between the two pure strategies that are in the support of her own mixed strategy, namely _A_ and _B_ : the payoff from playing _A_ is 1.5 and so is the payoff from playing _B_ (and 1.5 is also the payoff associated with the mixed strategy 

  _A B C_  _D E_  under consideration). However, the profile   1 1 , 1 1  is not a Nash   2 2 0  2 2  equilibrium, because Player 1 could get a payoff of 2 by switching to the pure strategy _C_ .  We know from Theorem 5.1 that this game does have a mixedstrategy Nash equilibrium. How can we find it? 

> 8 The support of a mixed strategy is the set of pure strategies that are assigned positive probability by that mixed strategy. 

198 

GAME THEORY – Giacomo Bonanno 

Let us calculate the best response of Player 1 to every possible mixed strategy  _D E_   _q_ 1− _q_ [ of Player 2 (with ] _q_ ∈[0,1]). For Player 1 the payoff from playing _A_  _D E_  against  _q_ 1− _q_ [ is ][3] _[q]_[ , the payoff from playing ] _[B]_[ is ][3] − 3 _q_ and the payoff from playing _C_ is constant and equal to 2. These functions are shown in Figure 5.7. 

**==> picture [290 x 250] intentionally omitted <==**

**----- Start of picture text -----**<br>
3<br>1 2<br>3 3<br>2.5<br>2<br>A(q)<br>B(q) 1.5<br>C(q)<br>1<br>0.5<br>0<br>0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1<br>q<br>**----- End of picture text -----**<br>


**Figure 5.7** 

Player 1’s payoff from each pure strategy against an arbitrary mixed strategy of Player 2. 

The red upward-sloping line plots the function _A_ ( _q_ ) = 3 _q_ , the blue downwardsloping  line plots the function _B_ ( _q_ ) = 3 − 3 _q_ and the horizontal green dotted line the function _C_ ( _q_ ) = 2 . The blue and green lines intersect when _q_ = 13 and 2 the red and green lines intersect when _q_ = 3 . The maximum payoff is given by 1 2 the blue line up to _q_ = 3 , then by the green line up to _q_ = 3 and then by the red line. Thus the best reply function of Player 1 is as follows: 

199 

GAME THEORY – Giacomo Bonanno 

**==> picture [307 x 128] intentionally omitted <==**

Hence if there is a mixed-strategy Nash equilibrium it is either of the form   _A B C_   _D E_     _A B C_   _D E_     0 _p_ 1− _p_  , 13 32   or of the form   _p_ 0 1− _p_  , 23 13   . The latter cannot be a Nash equilibrium for any _p_ , because when Player 1 plays _B_ with probability 0, _E_ strictly dominates _D_ for Player 2 and thus Player 2’s  _D E_  mixed strategy  2 1   3 3 [ is not a best reply (] _[E]_[ is the unique best reply). Thus the ] only candidate for a Nash equilibrium is of the form   _A B C_   _D E_     0 _p_ 1− _p_  , 13 32   . In this case, by Theorem 5.11, we need _p_ to be such that Player 2 is indifferent between _D_ and _E_ , that is, we need 2 _p_ = 1− _p_ , that is,   _A B C_  _D E_   1 _p_ = 3 . Hence the Nash equilibrium is   0 1 2 , 1 2   .   3 3  3 3   

In games where the number of strategies or the number of players are larger than in the examples we have considered, finding the Nash equilibria involves lengthier calculations.  However, computer programs have been developed that can be used to compute all the Nash equilibria of a finite game in a relatively short time. 

Test your understanding of the concepts introduced in this section, by going through the exercises in Section 5.E.3 of Appendix 5.E at the end of this chapter. 

200 

GAME THEORY – Giacomo Bonanno 

## **5.4 Strict dominance and rationalizability** 

We remarked in the previous section that a pure strategy that is strictly dominated by another pure strategy cannot be played with positive probability at a Nash equilibrium. Thus, when looking for a Nash equilibrium, one can first simplify the game by applying the IDSDS procedure (Section 1.5.1, Chapter 1). When payoffs are cardinal (von Neumann-Morgenstern payoffs) it turns out that, _in a two-person game_ , a pure strategy cannot be a best response to any mixed-strategy of the opponent not only when it is strictly dominated by another pure strategy but also when it is strictly dominated _by a mixed strategy_ . To see this, consider the game of Table 5.8 below. 

|_A_<br>**Player 1**<br>_B_<br>_C_|_D_<br>_E_<br>**Player 2**|_D_<br>_E_<br>**Player 2**|
|---|---|---|
||**0**<br>**1**|**4**<br>**0**|
||**1**<br>**2**|**1**<br>**4**|
||**2**<br>**0**|**0**<br>**1**|



**Table 5.8** 

A strategic-form game with cardinal payoffs. 

The pure strategy _B_ of Player 1 is not strictly dominated by another pure strategy and yet it cannot be a best reply to any mixed strategy of Player 2. To  _D E_  see this, consider an arbitrary mixed strategy  _q_ 1− _q_  of Player 2 with _q_ ∈[0,1] . If Player 1 plays _B_ against it, she gets a payoff of 1; if, instead, she  _A B C_  1 2 4 plays the mixed strategy  13 0 23 [ then her payoff is ] 3 4(1− _q_ ) + 3 2 _q_ = 3 > 1 . 

**Theorem 5.3 [Pearce, 1984].** Consider a two-player reduced-form game in strategic form with cardinal payoffs, an arbitrary Player _i_ and a pure strategy _[s] i_ of Player _i_ . Then there is no mixed-strategy  of the opponent to which _[s] i_[ is a ] best response, if and only if _[s] i_[ is strictly dominated by a mixed strategy ] σ _i_ of Player _i_ (that is, there is a σ _i_ ∈Σ _i_ such that Π _i_ (σ _i_ ,σ _j_ ) > Π _i_ ( _si_ ,σ _j_ ) , for every σ _j_ ∈Σ _j_ ). 

201 

GAME THEORY – Giacomo Bonanno 

Note that, since the set of mixed strategies includes the set of pure strategies, strict dominance by a mixed strategy includes as a sub-case strict dominance by a pure strategy. 

When the number of players is 3 or more, the generalization of Theorem 5.3 raises some subtle issues: see Exercise 5.14.  However, we can appeal to the intuition behind Theorem 5.3 (see Remark 5.5 below) to refine the IDSDS procedure (Section 1.5.1, Chapter 1) for general _n_ -player games with cardinal payoffs as follows. 

**Definition 5.6 [Cardinal IDSDS].** The _Cardinal Iterated Deletion of Strictly Dominated Strategies_ is the following algorithm. Given a finite _n_ -player ( _n_ ≥ 2) 1 strategic-form game with cardinal payoffs _G_ , let _G_ be the game obtained by removing from _G_ , for every Player _i_ , those _pure_ strategies of Player _i_ (if any) 2 that are strictly dominated in _G_ by some _mixed_ strategy of Player _i_ ; let _G_ be 1 the game obtained by removing from _G_ , for every Player _i_ , those pure 1 strategies of Player _i_ (if any) that are strictly dominated in _G_ by some mixed strategy of Player _i_ , and so on. Let _G_[∞] be the output of this procedure. Since the initial game _G_ is finite, _G_[∞] will be obtained in a finite number of steps. For every Player _i_ , the pure strategies of Player _i_ in _G_[∞] are called her _rationalizable_ strategies. 

Figure 5.9 illustrates this procedure as applied to the game in Panel (i). 

202 

GAME THEORY – Giacomo Bonanno 

|**_A_**<br>**_B_**<br>**_C_**<br>Player<br>1|**3**<br>**4**<br>**2**<br>**1**<br>**1**<br>**2**<br>**0**<br>**0**<br>**1**<br>**3**<br>**4**<br>**1**<br>**1**<br>**4**<br>**1**<br>**4**<br>**2**<br>**6**<br>**_F_**<br>Player  2<br>**_D_**<br>**_E_**<br>(_i_) The game_G_<br>0=_G_|**_A_**<br>**3**<br>**4**<br>**2**<br>**1**<br>**_B_**<br>**0**<br>**0**<br>**1**<br>**3**<br>Player<br>1<br>Player 2<br>**_D_**<br>**_E_**<br>(_iii_) The game_G_<br>2after Step 2|
|---|---|---|
|**_A_**<br>**3**<br>**4**<br>**2**<br>**1**<br>**1**<br>**2**<br>**_B_**<br>**0**<br>**0**<br>**1**<br>**3**<br>**4**<br>**1**<br>Player 2<br>Player<br>1<br>**_D_**<br>**_E_**<br>**_F_**<br>(_ii_) The game_G_<br>1after Step 1||Player 1<br>**_A_**<br>**3**<br>**4**<br>**2**<br>**1**<br>Player 2<br>**_D_**<br>**_E_**<br>Player 1<br>**_A_**<br>**3**<br>**4**<br>**_D_**<br>Player 2<br>(_iv_) The game_G_<br>3at the top.<br>The game<br>4<br>_G_ =_G_∞at the bottom|



## **Figure 5.9** 

Application of the cardinal IDSDS procedure. 

In the first step, the pure strategy _C_ of Player 1 is deleted, because it is strictly  _A B_  1 dominated by the mixed strategy  1 1  thus yielding game _G_ shown in  2 2  Panel (ii).  In the second step, the pure strategy _F_ of Player 2 is deleted, because  _D E_  2 it is strictly dominated by the mixed strategy  1 1  thus yielding game _G_  2 2  

shown in Panel (iii).  In the third step, _B_ is deleted because it is strictly 3 dominated by _A_ thus yielding game _G_ shown in the top part of Panel (iv). In the final step, _E_ is deleted because it is strictly dominated by _D_ so that the final output is the strategy profile ( _A,D_ ). Hence the only rationalizable strategies are _A_ for Player 1 and _D_ for Player 2. 

203 

GAME THEORY – Giacomo Bonanno 

Note that, in the game of Figure 5.9 (i), since the only rationalizable strategy profile is ( _A,D_ ), it follows that ( _A,D_ ) is also the unique Nash equilibrium. 

As noted in Chapter 1 (Section 1.5.1) the significance of the output of the IDSDS procedure is as follows. Consider game _G_ in Panel (i) of Figure 5.9. Since, for Player 1, _C_ is strictly dominated, if Player 1 is rational she will not play _C_ . Thus, if Player 2 believes that Player 1 is rational then he believes that Player 1 will not play _C_ , that is, he restricts attention to game _G_ 1 ; since, in _G_ 1 , _F_ is strictly dominated for Player 2, if Player 2 is rational he will not play _F_ . It follows that if Player 1 believes that Player 2 is rational and that Player 2 believes that Player 1 is rational, then Player 1 restricts attention to game _G_ 2 where rationality requires that Player 1 not play _B_ , etc. 

**Remark 5.5.** Define a player to be rational if her chosen pure strategy is a best reply to her belief about what the opponent will do. In a two-player game a belief of Player 1 about what Player 2 will do can be expressed as a probability distribution over the set of pure strategies of Player 2; but this is the same object as a mixed strategy of Player 2. Thus, by Theorem 5.3, a rational Player 1 cannot choose a pure strategy that is strictly dominated by one of her own mixed strategies. The iterated reasoning outlined above can be captured by means of the notion of common belief of rationality. Indeed, it will be shown in a later chapter that if the players are rational and there is common belief of rationality then only rationalizable strategy profiles can be played.  In a game with more than two players a belief of Player _i_ about her opponents is no longer the same object as a mixed-strategy profile of the opponents, because a belief can allow for correlation in the behavior of the opponents, while the notion of  mixed-strategy profile rules out such correlation (see Exercise 5.14). 

**Remark 5.6.** The iterated reasoning outlined above _requires that the von Neumann-Morgenstern preferences of both players be common knowledge between them_ . For example, if Player 2 believes that Player 1 is rational but only knows her ordinal ranking of the outcomes, then Player 2 will not be able to deduce that it is irrational for Player 1 to play _C_ and thus it cannot be irrational for him to play _F_ . Expecting a player to know the von Neumann-Morgenstern preferences of another player is often (almost always?) very unrealistic! Thus one should be aware of the implicit assumptions that one makes (and one should question the assumptions made by others in their analyses). 

Test your understanding of the concepts introduced in this section, by going through the exercises in Section 5.E.4 of Appendix 5.E at the end of this chapter. 

204 

GAME THEORY – Giacomo Bonanno 

## **Appendix 5.E: Exercises** 

## **5.E.1. Exercises for Section 5.1: Strategic-form games with cardinal payoffs** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 5.1** . Consider the following game-frame in strategic form, where _o_ 1, _o_ 2, _o_ 3 and _o_ 4 are basic outcomes: 

**Player 2** 

||**Player 2**|**Player 2**|
|---|---|---|
|_a_<br>_b_<br>**Player 1**|_c_<br>_d_||
||1_o_|2_o_|
||3_o_|4_o_|



Both players satisfy the axioms of expected utility. The best outcome for Player 1 is _[o]_ 3[; she is indifferent between outcomes ] _o_ 1 and _o_ 4 and ranks them both as worst; she considers _[o]_ 2[ to be worse than ] _[o]_ 3[ and better than ] _[o]_ 4[; she is ] indifferent between _[o]_ 2[ with certainty and the lottery ]  _o_ 3 _o_ 1  . The best  0.25 0.75 outcome for Player 2 is _[o]_ 4[, which he considers to be just as good as ] _[o]_ 1[; he ] considers _[o]_ 2[ to be worse than ] _[o]_ 1[ and better than ] _[o]_ 3[; he is indifferent between ] _[o]_ 2[ with certainty and the lottery ]  _o_ 1 _o_ 3  .  0.4 0.6  

Find the normalized von Neumann-Morgenstern utility functions for the two players and write the corresponding reduced-form game. 

205 

GAME THEORY – Giacomo Bonanno 

**Exercise 5.2** . Consider the following game-frame, where _o_ 1,..., _o_ 4 are basic outcomes. 

**==> picture [198 x 143] intentionally omitted <==**

**----- Start of picture text -----**<br>
Player 2<br>C D<br> o 1 o 4   o 1 o 2 <br>A  1 3   1 1 <br> 4 4   2 2 <br>Player 1<br> o 3 o 4 <br>B [o] 3  2 3 <br> 5 5 <br>**----- End of picture text -----**<br>


Both players have von Neumann-Morgenstern rankings of the basic outcomes. The ranking of Player 1 can be represented by the following von NeumannMorgenstern utility function 

**==> picture [132 x 29] intentionally omitted <==**

and the ranking of Player 2 can be represented by the following von NeumannMorgenstern utility function 

**==> picture [138 x 29] intentionally omitted <==**

Write the corresponding reduced-form game. 

206 

GAME THEORY – Giacomo Bonanno 

## **5.E.2. Exercises for Section 5.2: Mixed strategies.** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 5.3** . Consider the following reduced-form game with cardinal payoffs: 

|_A_<br>**Player 1**<br>_B_<br>_C_|**Player**<br>**2**<br>_D_<br>_E_|**Player**<br>**2**<br>_D_<br>_E_|
|---|---|---|
||**0**<br>**1**|**6**<br>**3**|
||**4**<br>**4**|**2**<br>**0**|
||**3**<br>**0**|**4**<br>**2**|



  _A B C_  _D E_   **(a)** Calculate the player’s payoffs from the mixed strategy   14 43 0  12 12   . 

**==> picture [243 x 33] intentionally omitted <==**

**Exercise 5.4** . Consider the following reduced-form game with cardinal payoffs: 

**==> picture [292 x 116] intentionally omitted <==**

## **5.E.3. Exercises for Section 5.3: Computing the mixed-strategy Nash equilibria.** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 5.5** . **(a)** Find the mixed-strategy Nash equilibrium of the game of Exercise 5.1. **(b)** Calculate the payoffs of both players at the Nash equilibrium. 

207 

GAME THEORY – Giacomo Bonanno 

**Exercise 5.6** . Find the Nash equilibrium of the game of Exercise 5.2. 

**Exercise 5.7** . Find all the mixed-strategy Nash equilibria of the game of Exercise 5.4. Calculate the payoffs of both players at every Nash equilibrium that you find. 

**Exercise 5.8** . Find the mixed-strategy Nash equilibria of the following game: 

Player   2 

||Player   2|Player   2|
|---|---|---|
||||
|Player  1<br>T<br>C<br>B|L|R|
||1 , 4|4 , 3|
||2 , 0|1 , 2|
||1 , 5|0 , 6|



**Exercise 5.9** . Consider the following two-player game, where z1, z2, …, z6 are basic outcomes. 

|_a_<br>Player 1<br>_b_<br>_c_|Player 2<br>_d_<br>_e_|Player 2<br>_d_<br>_e_|
|---|---|---|
||z1|z2|
||z3|z4|
||z5|z6|



Player 1 ranks the outcomes as indicated by _A_ below and Player 2 ranks the ′ outcomes as indicated by _B_ below (if outcome _z_ is above outcome _z_ then _z_ is ′ ′ strictly preferred to _z ,_ and if _z_ and _z_ are written next to each other then the player is indifferent between the two). 

**==> picture [162 x 87] intentionally omitted <==**

208 

GAME THEORY – Giacomo Bonanno 

- **(a)** One player has a strategy that is strictly dominated. Identify the player and the strategy. 

[Hint: in order to answer the following questions, you can  make your life a lot easier if you simplify the game on the basis of your answer to part (a).] 

Player 1 satisfies the axioms of Expected Utility Theory and is indifferent  _z_ 1 _z_ 5  between _z_ 6 and the lottery  4 1  and is indifferent between _z_ 2 and the  5 5  

**==> picture [95 x 34] intentionally omitted <==**

- **(b)** Suppose that Player 1 believes that Player 2 is going to play _d_ with probability 12[ and ] _[e]_[ with probability ] 12[. Which strategy should he play? ] 

Player 2 satisfies the axioms of Expected Utility Theory and is indifferent  _z_ 2 _z_ 6  between _z_ 5 and the lottery  1 3  .  4 4  

- **(c)** Suppose that Player 2 believes that Player 1 is going to play _a_ with probability 14[ and ] _[c ]_[with probability ] 34[. Which strategy should she play? ] 

- **(d)** Find all the (pure- and mixed-strategy) Nash equilibria of this game. 

**Exercise 5.10** . Consider the following game (where the payoffs are von Neumann-Morgenstern payoffs): 

|n payoffs):|||
|---|---|---|
|_A_<br>_B_<br>**Player 1**|**Player 2**<br>_C_<br>_D_||
||**_x_**<br>**_y_**|**3**<br>**0**|
||**6**<br>**2**|**0**<br>**4**|



- **(a)** Suppose that _x_ = 2 and _y_ = 2. Find the mixed-strategy Nash equilibrium and calculate the payoffs of both players at the Nash equilibrium. 

**==> picture [371 x 35] intentionally omitted <==**

**Exercise 5.11** . Find the mixed-strategy Nash equilibria of the game of Exercise 5.3. Calculate the payoffs of both players at every Nash equilibrium that you find. 

209 

GAME THEORY – Giacomo Bonanno 

## **5.E.4. Exercises for Section 5.4: Strict dominance and rationalizability** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 5.12** . In the following game, for each player, find all the rationalizable pure strategies (that is, apply the cardinal IDSDS procedure). 

|Player<br>A<br>1<br>B<br>C|Player<br>L|2<br>M|R|
|---|---|---|---|
||3,5|2,0|2 ,2|
||5,2|1,2|2,1|
||9, 0|1,5|3 ,2|



**Note:** The next three exercises are more difficult than the previous ones. 

**Exercise 5.13** . Is the following statement true or false? (Either prove that it is true or give a counterexample.) 

“Consider a two-player strategic-form game with cardinal payoffs. Let _A_ and _B_ be two pure strategies of Player 1. Suppose that both _A_ and _B_ are rationalizable (that is, they survive the cardinal IDSDS procedure). Then any mixed strategy that attaches positive probability to both _A_ and _B_ and zero to every other strategy is a best reply to some mixed strategy of Player 2.” 

**Exercise 5.14** . Consider the following three-player game, where only the payoffs of Player 1 are shown. 

|**A**<br>**B**<br>**C**<br>**D**<br>**Player**<br>**1**|**E**<br>**F**<br>**3**<br>**0**<br>**A**<br>**0**<br>**3**<br>**B**<br>**0**<br>**0**<br>**C**<br>**2**<br>**0**<br>**D**<br>**Player**<br>**1**<br>**Player 2**<br>**Player 3: G**|**E**<br>**F**<br>**Player 2**|**E**<br>**F**<br>**Player 2**|
|---|---|---|---|
|||**0**|**0**|
|||**3**|**0**|
|||**0**|**3**|
|||**0**|**2**|
|||**Player 3: H**||



**(a)** Show that if Player 1 assigns probability 21[ to the event “Player 2 will play ] _E_ and Player 3 will play _G_ ” and probability 21[ to the event “Player 2 will ] play _F_ and Player will play _H_ ” _,_ then playing _D_ is a best reply. 

210 

GAME THEORY – Giacomo Bonanno 

Next we want to show that there is no mixed-strategy profile   _E F_  _G H_   σ −1 =   _p_ 1− _p_ , _q_ 1− _q_   of Players 2 and 3 against which _D_ is a best reply for Player 1. We do this in steps. First define the following functions: _A_ ( _p_ , _q_ ) = Π1( _A_ , σ −1) (that is, _A_ ( _p_ , _q_ ) is Player 1’s expected payoff if she plays the pure strategy _A_ against σ −1 ), _B_ ( _p_ , _q_ ) = Π1( _B_ ,σ −1) , _C_ ( _p_ , _q_ ) = Π1( _C_ ,σ −1) and _D_ ( _p_ , _q_ ) = Π1( _D_ ,σ −1) . 

- **(b)** In the ( _p,q_ ) plane (with 0 ≤ _p_ ≤ 1 and 0 ≤ _q_ ≤ 1) draw the curve corresponding to the equation _A_ ( _p_ , _q_ ) = _D_ ( _p_ , _q_ ) and identify the region where _A_ ( _p_ , _q_ ) > _D_ ( _p_ , _q_ ) . 

- **(c)** In the ( _p,q_ ) plane draw the curve corresponding to the equation _C_ ( _p_ , _q_ ) = _D_ ( _p_ , _q_ ) and identify the region where _C_ ( _p_ , _q_ ) > _D_ ( _p_ , _q_ ) . 

- **(d)** In the ( _p,q_ ) plane draw the two curves corresponding to the equation _B_ ( _p_ , _q_ ) = _D_ ( _p_ , _q_ ) and identify the region where _B_ ( _p_ , _q_ ) > _D_ ( _p_ , _q_ ) . 

- **(e)** Infer from parts (b)-(c) that there is no mixed-strategy profile of Players 2 and 3 against which _D_ is a best reply for Player 1. 

211 

GAME THEORY – Giacomo Bonanno 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

**Exercise 5.15: Challenging Question** . A team of _n_ professional swimmers ( _n_ ≥ 2) − from now on called players − are partying on the bank of the Sacramento river on a cold day in January. Suddenly a passerby shouts “Help! My dog fell into the water!”. Each of the swimmers has to decide whether or not to jump into the icy cold water to rescue the dog. One rescuer is sufficient: the dog will be saved if at least one player jumps into the water; if nobody does, then the dog will die. Each player prefers somebody else to jump in, but each player prefers to jump in himself if nobody else does.  Let us formulate this as a game. The strategy set of each player _i_ = 1,…, _n_ is _[S] i_ = { _J_ , ¬ _J_ }, where _J_ stands for ‘jump in’ and ¬ _J_ for ‘not jump in’. The possible basic outcomes can be expressed as subsets of the set _I_ = {1,..., _n_ } of players: outcome _N_ ⊆ _I_ is interpreted as ‘the players in the set _N_ jump into the water’; if _N_ = ∅ the dog dies, while if _N_ ≠∅ the dog is saved. Player _i_ has the following ordinal ranking of the outcomes: (1) _N_ ∼ _N_ ′ , for every _N_ ≠∅, _N_ ′ ≠∅ with _i_ ∉ _N_ and _i_ ∉ _N_ ′ , (2) _N_ ≻ _N_ ′ for every _N_ ≠∅, _N_ ′ ≠∅ with _i_ ∉ _N_ and _i_ ∈ _N_ ′ , (3) { } _i_ ≻ ∅ . 

## **(a)** Find all the pure-strategy Nash equilibria. 

- **(b)** Suppose that each player _i_ has the following von Neumann-Morgenstern payoff function (which is consistent with the above ordinal ranking): 

**==> picture [252 x 51] intentionally omitted <==**

Find the symmetric mixed-strategy Nash equilibrium (symmetric means that all the players use the same mixed strategy). 

- **(c)** Assuming that the players behave according to the symmetric mixedstrategy Nash equilibrium of part (b), is it better for the dog if _n_ (the number of players) is large or if _n_ is small? Calculate the probability that the dog is saved at the mixed-strategy Nash equilibrium as a function of _n_ , for all possible values of _c_ and _v_ (subject to 0 < _c_ < _v_ ) _,_ and plot it for the case where _c_ = 10 and _v_ = 12. 

212 

GAME THEORY – Giacomo Bonanno 

## **Appendix 5.S: Solutions to exercises** 

**Exercise 5.1.** The normalized von Neumann-Morgenstern utility functions are: 

**==> picture [305 x 66] intentionally omitted <==**

Thus the reduced-form game is as follows: 

**==> picture [267 x 61] intentionally omitted <==**

**Exercise 5.2.** The expected utility of the lottery  _o_ 11 _o_ 34  is 14 (12) + 34 (16) = 15  4 4  for Player 1 and 14 (6) + 34 (10) = 9 for Player 2. The expected utility of the lottery  _o_ 11 _o_ 12  is 11 for Player 1 and 10 for Player 2. The expected utility of  2 2  the lottery  _o_ 23 _o_ 34  is 12 for Player 1 and 9.2 for Player 2. Thus the reduced 5 5  form game is as follows. 

**Player 2** 

||**Player 2**|**Player 2**|
|---|---|---|
|_A_<br>_B_<br>**Player 1**|_C_<br>_D_||
||**15**<br>**9**|**11**<br>**10**|
||**6**<br>**8**|**12**<br>**9.2**|



**Exercise 5.3. (a)** Π1 = 18 0 + 18 6 + 83 4 + 83 2 = 3 and Π 2 = 18 1+ 18 3 + 83 4 + 83 0 = 2 . **(b)** No, because if Player 1 switched to the pure strategy _C_ then her payoff would be 1 3 + 1 4 = 3.5 > 2. 2 2 

213 

GAME THEORY – Giacomo Bonanno 

**==> picture [400 x 314] intentionally omitted <==**

**Exercise 5.5. (a)** We have to find the Nash equilibrium of the following game. 

## **Player 2** 

**==> picture [239 x 46] intentionally omitted <==**

To make calculations easier, let us multiply all the payoffs by 100 (that is, we re-scale the von Neumann-Morgenstern utility functions by a factor of 100): 

## **Player 2** 

**==> picture [241 x 46] intentionally omitted <==**

There are no pure-strategy Nash equilibria. To find the mixed-strategy Nash equilibrium, let _p_ be the probability with which Player 1 chooses _a_ and _q_ be the probability with which Player 2 chooses _c_ . Then, for Player 1, the payoff from  _c d_  playing _a_ against  _q_ 1− _q_  must be equal to the payoff from playing _b_ against 

214 

GAME THEORY – Giacomo Bonanno 

>  _qc_ 1− _d q_  . That is, it must be that 25(1− _q_ ) = 100 _q_ , which yields _q_ = 15 .  _a b_  Similarly, for Player 2, the payoff from playing _c_ against  _p_ 1− _p_  must be  _a b_  equal to the payoff from playing _d_ against  _p_ 1− _p_  . This requires 100 _p_ = 40 _p_ +100(1− _p_ ) , that is, _p_ = 85 .  Thus the Nash equilibrium is   _a b_  _c d_     5 3 , 1 4   . **(b)** At the Nash equilibrium the payoffs are 20 for Player 1   8 8  5 5   and 62.5 for Player 2. (If you worked with the original payoffs, then the Nash equilibrium payoffs would be 0.2 for Player 1 and 0.625 for Player 2.) 

**Exercise 5.6.** We have to find the Nash equilibria of the following game. 

## **Player 2** 

|_A_<br>_B_<br>**Player 1**|_C_<br>_D_|_C_<br>_D_|
|---|---|---|
||**15**<br>**9**|**11**<br>**10**|
||**6**<br>**8**|**12**<br>**9.2**|



For Player 2 _D_ is a strictly dominant strategy, thus at a Nash equilibrium Player 2 must play _D_ with probability 1. For Player 1, the unique best reply to _D_ is _B_ . Thus the pure-strategy profile ( _B,D_ ) is the only Nash equilibrium. 

**Exercise 5.7.** We have to find the Nash equilibria of the following game. 

**==> picture [169 x 64] intentionally omitted <==**

( _B,D_ ) (with payoffs (6,6)) and ( _A,E_ ) (with payoffs (8,5)) are both Nash equilibria. To see if there is also a mixed-strategy equilibrium we need to solve the following equations, where _p_ is the probability of _A_ and _q_ is the probability of _D_ : 2 _q_ + 8(1− _q_ ) = 6 _q_ + 4(1− _q_ ) and 3 _p_ + 6(1− _p_ ) = 5 _p_ + 2(1− _p_ ) . The solution 2 1 is _p_ = 3 and _q_ = 2 and indeed we verified in Exercise 5.4 that   _A B_  _C D_     2 1 , 1 1   is a Nash equilibrium. The payoffs at this Nash   3 3   2 2   equilibrium are 5 for Player 1 and 4 for Player 2. 

215 

GAME THEORY – Giacomo Bonanno 

**Exercise 5.8.** Since _B_ is strictly dominated (by _C_ ), it cannot be assigned positive probability at a Nash equilibrium. Let _p_ be the probability of _T_ and _q_ the probability of _L_ . Then _p_ must be such that 4 _p_ +0(1− _p_ ) = 3 _p_ +2(1 − _p_ ) and _q_ must be such that _q_ +4(1− _q_ )=2 _q_ +(1 − _q_ ). Thus _p_ = 23 and _q_ = 34 . Hence there is   _T C B_  _L R_   only one mixed-strategy equilibrium, namely   23 13 0 ,  34 14   . 

**Exercise 5.9. (a)** Since Player 1 prefers _z_ 5 to _z_ 3 and prefers _z_ 6 to _z_ 4, strategy _b_ is strictly dominated by strategy c. Thus, at a Nash equilibrium, Player 1 will not play _b_ with positive probability and we can simplify the game to 

|_a_<br>_c_<br>Player 1|_d_<br>_e_<br>Player 2|_d_<br>_e_<br>Player 2|
|---|---|---|
||z1|z2|
||z5|z6|



_z_ **(b)** Of the remaining outcomes, for Player 1 1 is the best (we can assign utility _z_ 1 to it) and 5 is the worst (we can assign utility 0 to it). Since he is  _z_ 1 _z_ 5  4 indifferent between _z_ 6 and the lottery  4 1  , the utility of _z_ 6 is 5[. Hence ]  5 5  

the expected utility of  _z_ 16 _z_ 15  is 12 ( 54) + 12 (0) = 25 and thus the utility of _z_ 2  2 2  is also 52[. So, if Player 2 is going to play ] _[d]_[ with probability ] 12[ and ] _[e]_[ with ] probability 12[, then for Player 1 playing ] _[a]_[ gives a payoff of  ] 12 (1) + 12 ( 25 ) = 107 , while playing _c_ gives a payoff of 12 (0) + 12 ( 54) = 104 . Hence he should play _a_ . [If you did not take the hint to simplify the analysis as was done above, then you can still reach the same answer, although in a lengthier way. You would still set _U_ ( _z_ 1) = 1. Then the expected payoff from playing _a_ is 

**==> picture [382 x 126] intentionally omitted <==**

216 

GAME THEORY – Giacomo Bonanno 

**==> picture [214 x 14] intentionally omitted <==**

Replacing (***) in (**) we get _U_ ( _z_ 2 ) = 52 + 53 _U_ ( _z_ 5 ) and replacing this expression in (*) we get Π1( _a_ ) = 107 + 103 _U_ ( _z_ 5 ) . Similarly, Π1( _c_ ) = 12 _U_ ( _z_ 5 ) + 12 _U_ ( _z_ 6 ) = 12 _U_ ( _z_ 5 ) + 12 ( 54 + 15 _U_ ( _z_ 5 )) = 104 + 106 _U_ ( _z_ 5 ) . Now, Π1( _a_ ) > Π1( _c_ ) if and only if 107 + 103 _U_ ( _z_ 5 ) > 104 + 106 _U_ ( _z_ 5 ) if and only if 3 > 3 _U_ ( _z_ 5 ) if and only if _U_ ( _z_ 5 ) < 1 which is the case because _[z]_ 5[ is worse ] than _[z]_ 1[ and ] _U_ ( _z_ 1) = 1. Similar steps would be taken to answer (c) and (d).] 

_z_ **(c)** In the reduced game, for Player 2 2 is the best outcome (we can assign _z_ utility 1 to it) and 6 is the worst (we can assign utility 0 to it). Thus, since  _z_ 2 _z_ 6  1 she is indifferent between _z_ 5 and the lottery  1 3  , the utility of _z_ 5 is 4  4 4  and so is the utility of _z_ 1. Thus playing _d_ gives an expected payoff of 14 ( 14) + 43 ( 14) = 14 , while playing _e_ gives an expected utility of 14 (1) + 34 (0) = 14 . Thus she is indifferent between playing _d_ and playing _e_ (and any mixture of _d_ and _e_ ). 

- **(d)** Using the calculations of parts (b) and (c) the game is as follows: 

**==> picture [74 x 57] intentionally omitted <==**

There is no pure-strategy Nash equilibrium. At a mixed-strategy Nash equilibrium, each player must be indifferent between his/her two strategies. From part (c) we already know that Player 2 is indifferent if Player 1 plays 1 3 _a_ with probability 4[ and ] _[c ]_[with probability ] 4[. Now let ] _[q]_[ be the probability ] with which Player 2 plays _d_ . Then we need _q_ + 52 (1− _q_ ) = 54 (1− _q_ ) , hence  _a b c d e_  2 _q_ = 7 . Thus the Nash equilibrium is  1 0 3 2 5  which can be  4 4 7 7   _a c d e_  written more succinctly as  1 3 2 5  .  4 4 7 7  

217 

GAME THEORY – Giacomo Bonanno 

**Exercise 5.10. (a)** Let _p_ be the probability of _A_ and _q_ the probability of _B_ . Then, Player 1 must be indifferent between playing _A_ and playing _B_ : 2 _q_ + 3(1− _q_ ) = 6 _q_ . This gives _q_ = 73 . Similarly, Player 2 must be indifferent between playing _C_ and playing _D_ : 2 = 4(1− _p_ ) . This gives _p_ = 12 . Thus the Nash equilibrium is given by   _A_ 1 _B_ 1  , _[C]_ 3 _D_ 4   . The equilibrium payoffs are   2 2  7 7   

> 187[ = 2.57 for Player 1 and 2 for Player 2. ] **(b)** Player 1 must be indifferent between playing _A_ and playing _B_ : 

> 34 _x_ + 14 3 = 34 6 . Thus _x_ = 5. Similarly, Player 2 must be indifferent between playing _C_ and playing _D_ : 15 _y_ + 54 2 = 54 4 . Thus _y_ = 8. 

**Exercise 5.11.** We have to find the Nash equilibria of the following game. 

|_A_<br>**Player 1**<br>_B_<br>_C_|**Player**<br>**2**<br>_D_<br>_E_|**Player**<br>**2**<br>_D_<br>_E_|
|---|---|---|
||**0**<br>**1**|**6**<br>**3**|
||**4**<br>**4**|**2**<br>**0**|
||**3**<br>**0**|**4**<br>**2**|



There are two pure-strategy equilibria, namely ( _B,D_ ) and ( _A,E_ ). To see if there is a mixed-strategy equilibrium we calculate the best response of Player 1 to  _D E_  every possible mixed strategy  _q_ 1− _q_ [ of Player 2 (with ] _q_ ∈[0,1]). For Player  _D E_  1 the payoff from playing _A_ against  _q_ 1− _q_ [ is ][6] − 6 _q_ , the payoff from playing _B_ is 4 _q_ + 2(1− _q_ ) = 2 + 2 _q_ and the payoff from playing _C_ is 3 _q_ + 4(1− _q_ ) = 4 − _q_ . These functions are shown in the following diagram. 

218 

GAME THEORY – Giacomo Bonanno 

**==> picture [260 x 229] intentionally omitted <==**

**----- Start of picture text -----**<br>
6<br>2 2<br>5 3<br>4<br>A(q)<br>B(q)<br>C(q)<br>2<br>0<br>0 0.2 0.4 0.6 0.8 1<br>q<br>**----- End of picture text -----**<br>


The red downward-sloping line plots the function where _A_ ( _q_ ) = 6 − 6 _q_ , the blue upward-sloping line plots the function _B_ ( _q_ ) = 2 + 2 _q_ and the green dotted line the function _C_ ( _q_ ) = 4 − _q_ . It can be seen from the diagram that 

**==> picture [310 x 128] intentionally omitted <==**

Thus if there is a mixed-strategy equilibrium it is either of the form   _A C_   _D E_     _B C_   _D E_     _p_ 1− _p_  , 25 35   or of the form   _p_ 1− _p_  , 23 13   . In the first case, where Player 1 chooses _B_ with probability zero, _E_ strictly dominates _D_ for  _D E_  Player 2 and thus  2 3  is not a best reply for Player 2, so that  5 5    _A C_   _D E_     _p_ 1− _p_  , 25 53   is not a Nash equilibrium for any _p_ . In the second case we need _D_ ( _p_ ) = _E_ ( _p_ ) , that is, 4 _p_ = 2(1− _p_ ) , which yields _p_ = 13 . Thus the mixed- 

219 

GAME THEORY – Giacomo Bonanno 

**==> picture [400 x 54] intentionally omitted <==**

 _A C_  **Exercise 5.12.** For Player 1, _B_ is strictly dominated by  1 1  ;  for Player 2, _R_  2 2  

 _L M_  is strictly dominated by  1 1  .  Eliminating _B_ and _R_ we are left with  2 2  

**Player** 2 

**==> picture [191 x 60] intentionally omitted <==**

In this game no player has a strictly dominated strategy. Thus for Player 1 both _A_ and _C_ are rationalizable and for Player 2 both _L_ and _M_ are rationalizable. 

**Exercise 5.13.** The statement is false. Consider, for example, the following game: 

**==> picture [191 x 106] intentionally omitted <==**

Here both _A_ and _B_ are rationalizable (indeed, they are both part of a Nash equilibrium; note that the cardinal IDSDS procedure leaves the game  _A B_  unchanged). However, the mixture  1 1  (which gives Player 1 a payoff of  2 2  1.5, no matter what Player 2 does) _cannot_ be a best reply to any mixed strategy of Player 2, since it is strictly dominated by _C_ . 

220 

GAME THEORY – Giacomo Bonanno 

**Exercise 5.14. (a)** if Player 1 assigns probability 21[ to the event “Player 2 will ] play _E_ and Player 3 will play _G_ ” and probability 21[ to the event “Player 2 will ] play _F_ and Player will play _H_ ”, then _A_ gives Player 1 an expected payoff of 1.5, _B_ an expected payoff of 0, _C_ and expected payoff of 1.5 and _D_ an expected payoff of 2. Thus _D_ is a best reply to those beliefs. 

The functions are as follows: _A_ ( _p_ , _q_ ) = 3 _pq_ , _B_ ( _p_ , _q_ ) = 3(1− _p_ ) _q_ + 3 _p_ (1− _q_ ) , _C_ ( _p_ , _q_ ) = 3(1− _p_ )(1− _q_ ) , _D_ ( _p_ , _q_ ) = 2 _pq_ + 2(1− _p_ )(1− _q_ ) . 

2 − 2 _p_ **(b)** _A_ ( _p_ , _q_ ) = _D_ ( _p_ , _q_ ) at those points ( _p,q_ ) such that _q_ = . The set of such 2 − _p_ points is the red curve in the diagram below. The region where _A_ ( _p_ , _q_ ) > _D_ ( _p_ , _q_ ) is the region **above** the red curve. 

1− _p_ **(c)** _C_ ( _p_ , _q_ ) = _D_ ( _p_ , _q_ ) at those points ( _p,q_ ) such that _q_ = . The set of such 1+ _p_ points is the blue curve in the diagram below. The region where _C_ ( _p_ , _q_ ) > _D_ ( _p_ , _q_ ) is the region **below** the blue curve. 

**(c)** _B_ ( _p_ , _q_ ) = _D_ ( _p_ , _q_ ) at those points ( _p,q_ ) such that _q_ = 2 − 5 _p_ (for _p_ ≠ 21[). The ] 5 −10 _p_ set of such points is given by the two green curves in the diagram below. The region where _B_ ( _p_ , _q_ ) > _D_ ( _p_ , _q_ ) is the region **between** the two green curves. 

221 

GAME THEORY – Giacomo Bonanno 

**==> picture [384 x 302] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.8<br>qA(p)0.6<br>qC(p)<br>qB(p)<br>0.4<br>0.2<br>0<br>0 0.2 0.4 0.6 0.8 1<br>p<br>**----- End of picture text -----**<br>


Thus in the region **strictly above the red curve** _A_ is better than _D_ , in the region **strictly below the blue curve** _C_ is better than _D_ and in the region **on and between the red and blue curves** _B_ is better that _D._ Hence,  at every point in the ( _p,q_ ) square there is a pure strategy of Player 1 which is strictly better than _D_ . It follows that there is no mixed-strategy σ −1 against which _D_ is a best reply. 

**Exercise 5.15. (a)** There are _n_ pure-strategy Nash equilibria: at each equilibrium exactly one player jumps in. 

- **(b)** Let _p_ be the probability with which each player jumps into the water. Consider a Player _i_ . The probability that none of the other players jump in _n_ −1 

- is (1− _p_ ) and thus the probability that somebody else jumps in is _n_ −1 

- 1− (1− _p_ )  − _c_ , while his expected  [.  Player ] _[i]_[’s payoff if he jumps in is ] _[v] n_ −1 _n_ −1 

- payoff if he does not jump in is _v_ 1− (1− _p_ )  + 0(1− _p_ ) =   

- _n_ −1 _n_ −1 

- _v_ 1− (1− _p_ )  _v_ − _c_ = _v_ 1− (1− _p_ )   [.  Thus we need ]  [, that is, ] 1 

- _c_  _n_ −1 

- _p_ = 1−  , which is strictly between 0 and 1 because _c_ < _v_ .  _v_  

222 

GAME THEORY – Giacomo Bonanno 

- **(c)** At the Nash equilibrium the probability that nobody jumps in is 

**==> picture [380 x 35] intentionally omitted <==**

_n_  _c_  _n_ −1 dog is rescued with the remaining probability 1−  .  This is a  _v_  

decreasing function of _n._ Thus the larger the number of swimmers who are present, the more likely it is that the dog dies. The plot of this function when _c_ = 10 and _v_ = 12 is shown below. 

**==> picture [336 x 253] intentionally omitted <==**

**----- Start of picture text -----**<br>
0.35<br>0.3<br>f (n) 0.25<br>0.2<br>0.15<br>0 4 8 12 16 20 24 28 32 36 40<br>n<br>probability that dog is saved<br>**----- End of picture text -----**<br>


number of players 

223 

GAME THEORY – Giacomo Bonanno 

**==> picture [106 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>**----- End of picture text -----**<br>


**==> picture [106 x 95] intentionally omitted <==**

**----- Start of picture text -----**<br>
6<br>**----- End of picture text -----**<br>


## Dynamic Games with Cardinal Payoffs 

## **6.1 Behavioral strategies in dynamic games** 

he definition of dynamic (or extensive-form) game with cardinal payoffs is just like the definition of extensive form game with ordinal T payoffs (Definition 3.1, Chapter 3), the only difference being that we postulate von Neumann-Morgenstern preferences instead of merely ordinal preferences. 

In Chapter 5 we generalized the notion of strategic-form frame by allowing for lotteries (rather than just simple outcomes) to be associated with strategy profiles. One could do the same for extensive-form frames, as shown in Figure 6.1. 

**==> picture [228 x 214] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a b<br>2<br>c d c d<br>1<br>[z] 1 [z] 2 [z] 3<br>e f<br> o 1 o 2   o 1 o 3 o 4 <br> 2 1  [o] 3  1 3 1 <br> 3 3   5 5 5 <br>[z] 4 [z] 5<br>[o] 4 [o] 5<br>**----- End of picture text -----**<br>


**Figure 6.1** 

An extensive frame with probabilistic outcomes. The[’s are terminal nodes and the ] _[z] i[o] i_[ ’s are basic outcomes. ] 

**224** 

GAME THEORY – Giacomo Bonanno 

> In Figure 6.1 { _z_ 1, _z_ 2,..., _z_ 5} is the set of terminal nodes and { _o_ 1, _o_ 2 ,..., _o_ 5} is the set of basic outcomes. Associated with _[z]_ 1[ is the lottery ]  _o_ 21 _o_ 12  , while the  3 3  

**==> picture [238 x 34] intentionally omitted <==**

However, as we saw at the end of Chapter 3, in extensive forms one can explicitly represent random events by means of chance moves (also called moves of Nature). Thus an alternative representation of the extensive-form frame of Figure 6.1 is the extensive form shown in Figure 6.2. 

**==> picture [331 x 218] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a b<br>2<br>d<br>c d c<br>1<br>Nature Nature<br>23 13 15 3 15 e f<br>5<br>[o] 1 [o] 2 [o] 3 [o] 1 [o] 3 [o] 4 [o] 4 [o] 5<br>**----- End of picture text -----**<br>


**Figure 6.2** 

An alternative representation of the extensive frame of Figure 6.1. The terminal nodes have not been labeled. The _[o] i_[ ’s are basic outcomes.  ] 

Hence we can continue to use the definition of extensive-form frame given in Chapter 3, but from now on we will allow for the possibility of chance moves. 

The notion of strategy remains, of course, unchanged: a _strategy_ for a player is a list of choices, one for every information set of that player (Definition 3.4, Chapter 3). For example, the set of strategies for Player 1 in the extensive frame of Figure 6.2 is _S_ 1 = {( _a_ , _e_ ),( _a_ , _f_ ),( _b_ , _e_ ),( _b_ , _f_ )}. Thus mixed strategies can easily be introduced also in extensive frames. For example, in the extensive frame of Figure 6.2, the set of mixed strategies for Player 1, Σ1 , is the set of probability distributions over _[S]_ 1[:  ] 

**225** 

GAME THEORY – Giacomo Bonanno 

**==> picture [372 x 34] intentionally omitted <==**

9 However, it turns out that in extensive forms with perfect recall one can use simpler objects than mixed strategies, namely behavioral strategies. 

**Definition 6.1.** A _behavioral strategy_ for a player in an extensive  form  is a list of probability distributions, one for every information set of that player; each probability distribution is over the set of choices at the corresponding information set. 

For example, the set of behavioral strategies for Player 1 in the extensive frame  _a b e f_   of Figure 6.2 is  _p_ 1− _p q_ 1− _q_  : _p_ , _q_ ∈[0,1] . A behavioral strategy is a simpler object than a mixed strategy: in this example, specifying a behavioral strategy for Player 1 requires specifying the values of two parameters ( _p_ and _q_ ), while specifying a mixed strategy requires specifying the values of three parameters ( _p, r_ and _q_ ). Can one then use behavioral strategies rather than mixed strategies? The answer is affirmative, as Theorem 6.2 below states. First we illustrate with an example based on the extensive form of Figure 6.3 (which is a simplified version of the extensive form of Figure 6.2, obtained by removing the moves of Nature; the _[z] i_[’s are terminal nodes and the outcomes ] have been omitted). 

**==> picture [220 x 199] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a b<br>2<br>c d c d<br>1<br>[z] 1 [z] 2 [z] 3<br>e f<br>[z] 4 [z] 5<br>**----- End of picture text -----**<br>


**Figure 6.3** 

An extensive frame with the outcomes omitted. The[’s are terminal nodes. ] _[z] i_ 

9 The definition of perfect recall was included as part of Definition 3.1 (Chapter 3). 

**226** 

GAME THEORY – Giacomo Bonanno 

Consider the mixed-strategy profile σ = (σ1,σ2 ) with 

**==> picture [268 x 34] intentionally omitted <==**

We can compute the probability of reaching every terminal node as follows: 

_P_ ( _z_ 1) = σ1 (( _a_ , _e_ ))σ2 ( _c_ ) + σ1 (( _a_ , _f_ ))σ2 ( _c_ ) = 121 ( 13 ) + 124 ( 13 ) = 365 , _P_ ( _z_ 2 ) = σ1 (( _a_ , _e_ ))σ2 ( _d_ ) +σ1 (( _a_ , _f_ ))σ2 ( _d_ ) = 121 ( 23 ) + 124 ( 32 ) = 1036 _P_ ( _z_ 3) = σ1 (( _b_ , _e_ ))σ2 ( _c_ ) +σ1 (( _b_ , _f_ ))σ2 ( _c_ ) = 122 ( 13 ) + 125 ( 13 ) = 367 _P_ ( _z_ 4 ) = σ1 (( _b_ , _e_ ))σ2 ( _d_ ) = 122 ( 23 ) = 364 _P_ ( _z_ 5 ) = σ1 (( _b_ , _f_ ))σ2 ( _d_ ) = 125 ( 23 ) = 1036 

That is, the mixed-strategy profile σ = (σ1,σ2 ) gives rise to the following 

probability distribution over terminal nodes:  _z_ 51 _z_ 102 _z_ 73 _z_ 44 _z_ 105  . Now  36 36 36 36 36   _a b e f_  consider the following behavioral strategy of Player 1:  5 7 2 5  . What  12 12 7 7  probability distribution over the set of terminal nodes would it determine in  _c d_  conjunction with Player 2’s mixed strategy σ2 =  1 2  ?  The calculations are  3 3  

simple ( _P_ ( _x_ ) denotes the probability of choice _x_ for Player 1, according to the given behavioral strategy): 

**==> picture [349 x 56] intentionally omitted <==**

**==> picture [400 x 73] intentionally omitted <==**

**==> picture [395 x 48] intentionally omitted <==**

**227** 

GAME THEORY – Giacomo Bonanno 

**Theorem 6.1 [Kuhn, 1953].** In extensive forms _with perfect recall,_ behavioral strategies and mixed strategies are equivalent, in the sense that, for every mixed strategy there is a behavioral strategy that gives rise to the same probability distribution over terminal nodes.10 

Without perfect recall, Theorem 6.1 does not hold. To see this, consider the one-player extensive form shown in Figure 6.4 and the mixed strategy  ( _a_ , _c_ ) ( _a_ , _d_ ) ( _b_ , _c_ ) ( _b_ , _d_ )   1 0 0 1  which induces the probability distribution  2 2   _z_ 11 _z_ 02 _z_ 03 _z_ 14  on the set of terminal nodes.  2 2  

**==> picture [245 x 174] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a b<br>1<br>c d c d<br>[z] 1 [z] 2 [z] 3 [z] 4<br>**----- End of picture text -----**<br>


**Figure 6.4** 

A one-player extensive frame without perfect recall. 

 _a b c d_  Consider an arbitrary behavioral strategy  _p_ 1− _p q_ 1− _q_  , whose corresponding probability distribution over the set of terminal nodes is  _z_ 1 _z_ 2 _z_ 3 _z_ 4   − − − −  . In order to have _P_ ( _z_ 2 ) = 0 it must be  _pq p_ (1 _q_ ) (1 _p_ ) _q_ (1 _p_ )(1 _q_ )  

10 A more precise statement is as follows. Consider an extensive form with perfect recall and a Player _i._ Let _x_ − _i_ be an arbitrary profile of strategies of the players other than _i_ , where, for every _j_ ≠ _i_ , _[x] j_[ is either a mixed or a behavioral strategy of Player ] _[j]_[. Then, for every mixed ] strategy σ _i_ of Player _i_ there is a behavioral strategy _[b] i_[ of Player ] _[i]_[ such  that ][(] σ _i_ , _x_ − _i_ ) and ( _bi_ , _x_ − _i_ ) give rise to the same probability distribution over the set of terminal nodes. 

**228** 

GAME THEORY – Giacomo Bonanno 

that either _p_ = 0 or _q_ = 1. If _p_ = 0 then _P_ ( _z_ 1) = 0 and if _q_ = 1 then _P_ ( _z_ 4 ) = 0 . Thus the probability distribution  _z_ 11 _z_ 02 _z_ 03 _z_ 14  cannot be achieved with a  2 2  behavioral strategy. 

Since the focus of this book is on extensive-form games with perfect recall, by appealing to Theorem 6.3 from now on we can restrict attention to behavioral strategies. 

As usual, one goes from a frame to a game by adding preferences over outcomes. Let _O_ be the set of basic outcomes (recall that with every terminal node is associated a basic outcome) and L( _O_ ) the set of lotteries (probability distributions) over _O_ . 

**Definition 6.2.** An _extensive-form game with cardinal payoffs_ is an extensive frame (with, possibly, chance moves) together  with a von NeumannMorgenstern ranking � _i_ of the set of lotteries L( _O_ ) , for every Player _i_ . 

As usual, it is convenient to represent a von Neumann-Morgenstern ranking by means of a von Neumann-Morgenstern utility function and replace the outcomes with a vector of utilities, one for every player. 

For example, consider the extensive form of Figure 6.2 where the set of basic outcomes is _O_ = { _o_ 1, _o_ 2 , _o_ 3, _o_ 4 , _o_ 5} and suppose that Player 1 has a von Neumann-Morgenstern ranking of L( _O_ ) that is represented by the following von Neumann-Morgenstern utility function: outcome : _o_ 1 _o_ 2 _o_ 3 _o_ 4 _o_ 5  _U_ 1 : 5 2 0 1 3 

**==> picture [397 x 48] intentionally omitted <==**

Then from the extensive frame of Figure 6.2 we obtain the extensive-form game with cardinal payoffs shown in Figure 6.5.  Since the expected utility of lottery  _o_ 21 _o_ 12  is 4 for both players, and the expected utility of lottery  _o_ 11 _o_ 33 _o_ 14   3 3   5 5 5  

is 1.2 for Player 1 and 4 for Player 2, we can simplify the game by replacing the first move of Nature with the payoff vector (4,4) and the second move of Nature with the payoff vector (1.2, 4). The simplified game is shown in Figure 6.6. 

**229** 

GAME THEORY – Giacomo Bonanno 

**==> picture [331 x 260] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a b<br>2<br>d<br>c d c<br>1<br>Nature Nature<br>2 1 1 1<br>3 3 5 3 5 e f<br>5<br>[o] 1 [o] 2 [o] 3 [o] 1 [o] 3 [o] 4 [o] 4 [o] 5<br>5 2 0 5 0 1 1 3<br>3 6 4 3 4 5 5 0<br>**----- End of picture text -----**<br>


**Figure 6.5** 

An extensive game based on the frame of Figure 6.2. The terminal nodes have not been labeled. The _[o] i_[ ’s are basic outcomes.  ] 

**==> picture [10 x 20] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>**----- End of picture text -----**<br>


**==> picture [236 x 212] intentionally omitted <==**

**----- Start of picture text -----**<br>
a b<br>2<br>c d c d<br>1<br>[z] 1 [z] 2 [z] 3<br>e f<br>4 0 1.2<br>4 4 4<br>[z] 4 [z] 5<br>1 3<br>5 0<br>**----- End of picture text -----**<br>


**Figure 6.6** A simplified version of the game of Figure 6.5. The _[z] i_[’s are terminal nodes. ] Note that this is a game based on the frame of Figure 6.3 

**230** 

GAME THEORY – Giacomo Bonanno 

Given an extensive game with cardinal payoffs, associated with every behavioral strategy profile is a lottery over basic outcomes and thus, using a von Neumann-Morgenstern utility function for each player, a payoff for each   _a b e f_  _c d_   player. For example,  the behavioral strategy profile   5 7 2 5 , 1 2     12 12 7 7  3 3   for the extensive game of Figure 6.5 gives rise to the lottery  _o_ 1 _o_ 2 _o_ 3 _o_ 4 _o_ 5 [ is ]  71 25 213 81 150  (for instance, the probability of basic outcome _[o]_ 1  540 540 540 540 540  calculated as follows: _P_ ( _o_ 1) = _P_ ( _a_ ) _P_ ( _c_ ) 23 + _P_ ( _b_ ) _P_ ( _c_ ) 15 = 125 13 23 + 127 13 15 = 54071 ). Using the utility function postulated above for Player 1, namely outcome : _U_ 1[:] _o_ 51 _o_ 22 _o_ 03 _o_ 14 _o_ 35 , we get a corresponding payoff of 54071 5 + 54025 2 + 540213 0 + 54081 1+ 150540 3 = 936540 = 1.733 . An alternative way of computing this payoff is by using the simplified game of Figure 6.6 where the behavioral strategy profile   _a b e f_  _c d_     5 7 2 5 , 1 2   yields the probability distribution over terminal   12 12 7 7  3 3   nodes  _z_ 51 _z_ 102 _z_ 73 _z_ 44 _z_ 105  , which, in turn, yields the probability distribution  36 36 36 36 36   4 0 1.2 1 3   5 10 7 4 10  over utilities for Player 1. From the latter we get that the  36 36 36 36 36  expected payoff for Player 1 is 365 4 + 1036 0 + 367 1.2 + 364 1+ 1036 3 = 936540 = 1.733 . The calculations for  Player 2 are similar (see Exercise 6.3). 

Test your understanding of the concepts introduced in this section, by going through the exercises in Section 6.E.1 of Appendix 6.E at the end of this chapter. 

## **6.2 Subgame-perfect equilibrium revisited** 

The notion of subgame-perfect equilibrium was introduced in Chapter 3 (Definition 3.5) for extensive-form games with ordinal payoffs. When payoffs are ordinal, a subgame-perfect equilibrium might fail to exist because either the entire game or a proper subgame does not have any Nash equilibria. In the case of finite extensive-form games with cardinal payoffs, a subgame-perfect − equilibrium always exists, because by Nash’s theorem (Theorem 5.1, Chapter − 5) every finite game has at least one Nash equilibrium in mixed strategies. Thus, in the case of cardinal payoffs, the subgame-perfect equilibrium algorithm (Definition 3.6, Chapter 3) never halts and the output of the 

**231** 

GAME THEORY – Giacomo Bonanno 

algorithm is a subgame-perfect equilibrium. We shall illustrate this with the extensive-form game shown in Figure 6.7 below. 

**==> picture [307 x 217] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>L R<br>2 2<br>A B E F<br>3 3<br>C D C D G H G H<br>1 2 2 0 2 0 1 2<br>3 0 0 1 0 1 2 0<br>1 2 3 2 3 2 1 3<br>**----- End of picture text -----**<br>


**Figure 6.7** An extensive-form game with cardinal payoffs. 

Let us apply the subgame-perfect equilibrium algorithm to this game. We start with the proper subgame that begins at Player 2’s decision node on the left, whose strategic form is shown in Table 6.8. Note that this subgame has no pure-strategy Nash equilibria. Thus if payoffs were merely ordinal payoffs the algorithm would halt and we would conclude that the game of Figure 6.7 has no subgame-perfect equilibria. However, we will assume that payoffs are cardinal (that is, that they are von Neumann-Morgenstern utilities). 

**==> picture [165 x 61] intentionally omitted <==**

**Table 6.8** 

The strategic form of the proper subgame on the left in the game of Figure 6.7. 

To find the mixed-strategy Nash equilibrium of the game of Table 6.8, let _p_ be the probability of _A_ and _q_ the probability of _C_ . Then we need _q_ to be such that 3 _q_ = 1− _q_ , that is, _q_ = 14 , and _p_ to be such that _p_ + 3(1− _p_ ) = 2 , that is, _p_ = 12 . 

**232** 

GAME THEORY – Giacomo Bonanno 

  _A B_  _C D_   Thus the Nash equilibrium of this proper subgame is   1 1 , 1 3   ,   2 2  4 4   yielding the following payoffs: 12 14 1+ 12 34 2 + 12 14 2 + 12 43 0 = 1.125 for Player 1, 12 14 3 + 12 43 0 + 12 14 0 + 12 34 1 = 0.75 for Player 2 and 12 14 1+ 12 34 2 + 12 14 3 + 12 43 2 = 2 for 11 Player 3. Thus we can simplify the game of Figure 6.7 as follows: 

**==> picture [264 x 244] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>L R<br>2<br>F<br>E<br>1.125<br>0.75<br>3<br>2<br>G H G H<br>2 0 1 2<br>0 1 2 0<br>3 2 1 3<br>**----- End of picture text -----**<br>


**Figure 6.9** 

The game of Figure 6.7 after replacing the proper subgame on the left with the payoffs associated with its Nash equilibrium. 

Now consider the proper subgame of the game of Figure 6.9 (the subgame that starts at Player 2’s node). Its strategic form is shown in Table 6.10. 

|**Player**<br>**_E_**<br>**2**<br>**_F_**|**_G_**<br>**_H_**<br>**Player 3**|**_G_**<br>**_H_**<br>**Player 3**|
|---|---|---|
||**0  ,  3**|**1  ,  2**|
||**2  ,  1**|**0  ,  3**|



**Table 6.10** 

The strategic form of the proper subgame of the game of Figure 6.9. 

> 11 Note that, by Theorem 5.2 (Chapter 5) the Nash equilibrium payoff of Player 2 can be computed much more quickly as the expected payoff from the pure strategy _A_ , namely 34[, ] and the payoff of Player 3 as the expected payoff from the pure strategy _D_ , namely 2. 

**233** 

GAME THEORY – Giacomo Bonanno 

Again, there is no pure-strategy Nash equilibrium. To find the mixed-strategy equilibrium let _p_ be the probability of _E_ and _q_ the probability of _G_ . Then we need _q_ to be such that 1− _q_ = 2 _q_ , that is, _q_ = 13 , and _p_ to be such that 3 _p_ +1− _p_ = 2 _p_ + 3(1− _p_ ) , that is, _p_ = 23 . Hence the Nash equilibrium is   _E F_  _G H_     2 1 , 1 2   yielding the following payoffs: 23 13 2 + 23 23 0 + 13 13 1+ 13 23 2 = 1   3 3  3 3   for Player 1, 23 13 0 + 23 23 1+ 13 13 2 + 13 23 0 = 0.67 for Player 2 and 23 13 3 + 23 23 2 + 13 131+ 13 23 3 = 2.33 for Player 3. 

Thus we can simplify the game of Figure 6.9 as shown in Figure 6.11 below, where  the optimal choice for Player 1 is _L_ . 

**==> picture [211 x 126] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>L R<br>wooOS~<br>1.125 1<br>0.75 0.67<br>2 2.33<br>**----- End of picture text -----**<br>


**Figure 6.11** 

The game of Figure 6.9 after replacing the proper subgame with the payoffs associated with the Nash equilibrium. 

Hence the subgame-perfect equilibrium of the game of Figure 6.7 (expressed in terms of behavioral strategies) is: 

**==> picture [225 x 36] intentionally omitted <==**

We conclude this section with the following theorem, which is a corollary of Theorem 5.1 (Chapter 5). 

**Theorem 6.2.** Every finite extensive-form game with cardinal payoffs has at least one subgame-perfect equilibrium 

Test your understanding of the concepts introduced in this section, by going through the exercises in Section 6.E.2 of Appendix 6.E at the end of this chapter. 

**234** 

GAME THEORY – Giacomo Bonanno 

## **6.3 Problems with the notion of subgameperfect equilibrium** 

The notion of subgame-perfect equilibrium is a refinement of Nash equilibrium. As explained in Chapter 2, in the context of perfect-information games, the notion of subgame-perfect equilibrium eliminates some “unreasonable” Nash equilibria that involve incredible threats. However, not every subgame-perfect equilibrium can be viewed as a “rational solution”. To see this, consider the extensive-form game shown in Figure 6.12 below. This game has no proper subgames and thus the set of subgame-perfect equilibria coincides with the set of Nash equilibria. The pure-strategy Nash equilibria of this game are ( _a_ , _f_ , _c_ ) , ( _a_ , _e_ , _c_ ) , ( _b_ , _e_ , _c_ ) and ( _b_ , _f_ , _d_ ) . It can be argued that neither ( _a_ , _f_ , _c_ ) nor ( _b_ , _f_ , _d_ ) can be considered “rational solutions”. 

Consider first the Nash equilibrium ( _a_ , _f_ , _c_ ) . Player 2’s plan to play _f_ is rational only in the very limited sense that, given that Player 1 plays _a_ , what Player 2 plans to do is irrelevant because it cannot affect anybody’s payoff; thus _f_ is as good as _e_ . However, if we take Player 2’s strategy as a “serious” plan − specifying what Player 2 would actually do if she had to move, then given that Player 3 plays _c_ − _e_ would give Player 2 a payoff of 2, while _f_ would only give a payoff of 1. Thus _e_ seems to be a better strategy than _f_ , if Player 2 takes the contingency “seriously”. 

**==> picture [239 x 223] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>b f<br>1<br>1<br>a e 0<br>3<br>c d c d<br>2 0 2 0<br>2 0 2 0<br>2 0 2 0<br>**----- End of picture text -----**<br>


**Figure 6.12** An extensive-form game showing the insufficiency of the notion of subgame-perfect equilibrium. 

**235** 

GAME THEORY – Giacomo Bonanno 

Consider now the Nash equilibrium ( _b_ , _f_ , _d_ ) and focus on Player 3. As before, Player 3’s plan to play _d_ is rational only in the very limited sense that, given that Player 1 plays _a_ and Player 2 plays _f,_ what Player 3 plans to do is irrelevant, so that _c_ is as good as _d_ . However, if Player 3 did find himself having to play, it would not be rational for him to play _d_ , since _d_ is a strictly dominated choice: no matter whether he is making his choice at the left node or at the right node of his information set, _c_ gives him a higher payoff than _d_ . How can it be then that _d_ can be part of a Nash equilibrium? The answer is that _d_ is strictly dominated _conditional on Player 3’s information set being reached_ but not as a plan formulated before the play of the game starts. In other words, _d_ is strictly dominated _as a choice but not as a strategy_ . 

The notion of subgame-perfect equilibrium is not strong enough to eliminate “unreasonable” Nash equilibria such as ( _a_ , _f_ , _c_ ) and ( _b_ , _f_ , _d_ ) in the game of Figure 6.12. In order to do that we will need a stronger notion. This issue is postponed to a later chapter. 

**236** 

GAME THEORY – Giacomo Bonanno 

## **Appendix 6.E: Exercises** 

## **6.E.1. Exercises for Section 6.1:** 

## **Behavioral strategies in dynamic games** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 6.1** . What properties must an extensive-form frame satisfy in order for it to be the case that, for a given player, the set of mixed strategies coincides with the set of behavioral strategies? [Assume that there are at least two choices at every information set.] 

**Exercise 6.2** . Suppose that, in a given extensive-form frame, Player 1 has four information sets: at one of them she has two choices and at each of the other three she has three choices. 

- **(a)** How many parameters are needed to specify a mixed strategy of Player 1? 

- **(b)** How many parameters are needed to specify a behavioral strategy of Player 1? 

**==> picture [395 x 37] intentionally omitted <==**

calculate the payoff of Player 2 in two ways: (1) using the game of Figure 6.5 and (2) using the simplified game of Figure 6.6. 

**Exercise 6.4** . Consider the following extensive form, where _o_ 1,..., _o_ 5 are basic outcomes. 

**==> picture [303 x 193] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>b f<br>Nature<br>1 1<br>a e 2 2<br>3<br>[o] 2 [o] 5<br>c d c d<br>[o] 1 [o] 2 [o] 3 [o] 4<br>**----- End of picture text -----**<br>


**237** 

GAME THEORY – Giacomo Bonanno 

Player 1’s ranking of _O_ is _o_ 1 ≻1 _o_ 5 ≻1 _o_ 4 ≻1 _o_ 2 ∼1 _o_ 3 ;  furthermore, she is indifferent between[ and the lottery ]  _o_ 1 _o_ 2 _o_ 3  and is also indifferent _[o]_ 5  6 1 1   8 8 8  between _[o]_ 4[ and the lottery ]  _o_ 22 _o_ 15  .  Player 2’s ranking of _O_ is  3 3  _o_ 1 ∼ 2 _o_ 2 ∼ 2 _o_ 4 ≻2 _o_ 3 ≻2 _o_ 5 ;  furthermore, he is indifferent between _[o]_ 3[ and the ]  _o_ 1 _o_ 2 _o_ 5  lottery  1 1 8  . Finally, Player 3’s ranking of _O_ is  10 10 10  _o_ 2 ≻3 _o_ 4 ≻3 _o_ 3 ∼3 _o_ 5 ≻3 _o_ 1 ; furthermore, she is indifferent between _[o]_ 4[ and the ] lottery  _o_ 11 _o_ 12 _o_ 13  and is also indifferent between _[o]_ 3[ and the lottery ]  4 2 4   _o_ 31 _o_ 22  .   Write the corresponding extensive-form game.  5 5  

## **6.E.2. Exercises for Section 6.2: Subgame-perfect equilibrium revisited** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 6.5** . Consider the following extensive-form game with cardinal payoffs. 

**==> picture [220 x 214] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>U<br>1<br>5<br>D<br>2<br>l r<br>1<br>L R L R<br>3 2 0 1<br>2 4 3 1<br>**----- End of picture text -----**<br>


**238** 

GAME THEORY – Giacomo Bonanno 

- **(a)** Write the corresponding strategic-form game and find all the purestrategy Nash equilibria. 

- **(b)** Find the subgame-perfect equilibrium. 

**Exercise 6.6** . Consider the following extensive form (where the basic outcomes are denoted by _xj_ instead of _oj_ , _j_ = 1,…, 10). 

**==> picture [255 x 239] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>u<br>x10<br>d<br>2<br>a<br>b c<br>3<br>d e f d e f d e f<br>x1 x2 x3 x4 x5 x6 x7 x8 x9<br>**----- End of picture text -----**<br>


All the players satisfy the axioms of expected utility. They rank the outcomes as indicated below (if outcome _w_ is above outcome _y_ then _w_ is strictly preferred to _y,_ and if _w_ and _y_ are written next to each other then the player is indifferent between the two): 

**==> picture [369 x 87] intentionally omitted <==**

 _x_ 1 _x_ 2  Furthermore, Player 2 is indifferent between _x_ 4 and the lottery  1 1  and  2 2  

 _x_ 2 _x_ 5  Player 3 is indifferent between _x_ 1 and the lottery  1 1  .  Although the  2 2  above information is not sufficient to determine the von NeumannMorgenstern utility functions of the players, it is sufficient to compute the subgame-perfect equilibrium. Find the subgame-perfect equilibrium. 

**239** 

GAME THEORY – Giacomo Bonanno 

**Exercise 6.7** . Consider the following extensive-form game with cardinal payoffs. 

**==> picture [282 x 203] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>L R<br>2 2<br>A B C D<br>1 1<br>E F E F G H G H<br>2 0 0 4 1 2 4 1<br>0 6 2 1 4 0 3 2<br>**----- End of picture text -----**<br>


**(a)** Write the corresponding strategic-form game. 

**(b)** Find all the pure-strategy Nash equilibria. 

- **(c)** Find the mixed-strategy subgame-perfect equilibrium. 

**Exercise 6.8** . Consider the following extensive-form game with cardinal payoffs: 

**==> picture [241 x 250] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>R<br>x 0 1 player 1's payoff<br>0 player 2's payoff<br>0 player 3's payoff<br>L M<br>l<br>01 x 1 2 x 2<br>1<br>0<br>r l r<br>0<br>0<br>x 3 3 x 4<br>0<br>a b a b<br>0 0 2 0<br>1 1 2 0<br>1 0 1 0<br>**----- End of picture text -----**<br>


**(a)** Find all the pure-strategy Nash equilibria. Which ones are also subgame perfect? 

**240** 

GAME THEORY – Giacomo Bonanno 

**(b)** [This is a more challenging question] Prove that there is no mixed-strategy Nash equilibrium where Player 1 plays _M_ with probability strictly between 0 and 1. 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

## **Exercise 6.9: Challenging Question** . 

You have to go to a part of town where many people have been mugged recently. You consider whether you should leave your wallet at home or carry it with you. Of the four possible outcomes, your most preferred one is having your wallet with you and not being mugged. Being mugged is a very unpleasant experience, so your second favorite alternative is not carrying your wallet and not being mugged (although not having any money with you can be very inconvenient). If, sadly enough, your destiny is to be mugged, then you prefer to have your wallet with you (possibly with not too much money in it!) because you don't want to have to deal with a frustrated mugger. A typical potential mugger, on the other hand, does not care whether or not you are carrying a wallet, in case he decides not to mug you (that is, he is indifferent between the corresponding two outcomes). Of course his favorite outcome is the one where you have your wallet with you and he mugs you. His least preferred outcome is the one where he attempts to mug you and you don't have your wallet with you (he risks being caught for nothing). Denote the possible outcomes as follows: 

|**You**<br>Leave wallet at home<br>Take wallet with you|**Potential mugger**<br>Not  mugMug|**Potential mugger**<br>Not  mugMug|
|---|---|---|
||_z_1|_z_2|
||_z_3|_z_4|



- **(a)** What is the ordinal ranking of the outcomes for each player? 

**==> picture [400 x 154] intentionally omitted <==**

the normalized von Neumann-Morgenstern utility function. 

**241** 

GAME THEORY – Giacomo Bonanno 

You have to decide whether or not to leave your wallet at home. Suppose that, if you leave your wallet at home, with probability _p_ (with 0 < _p_ < 1) the potential mugger will notice that your pockets are empty and with probability − (1 _p_ ) he will not notice. If the potential mugger does not notice that your pockets are empty then he will nevertheless be aware of the fact that you might have left the wallet at home and he simply cannot tell. 

- **(c)** Represent this situation as an extensive game with imperfect information. 

- **(d)** Write the corresponding normal form. 

- **(e)** Find all the subgame-perfect equilibria (including the mixed-strategy ones, if any). [Hint: your answer should distinguish between different values of _p_ ]. 

**242** 

GAME THEORY – Giacomo Bonanno 

## **Appendix 6.S: Solutions to exercises** 

**Exercise 6.1** .  It must be the case that the player under consideration has only one information set. 

**Exercise 6.2** . **(a)** 53. The number of pure strategies is 2 × 3× 3× 3 = 54 and thus 53 probabilities are needed to specify a mixed strategy. **(b)** 7: one probability for the information set where she has two choices and two probabilities for each of the other three information sets. 

**Exercise 6.3** .  (1) The induced probability distribution on basic outcomes is  _o_ 711 _o_ 252 _o_ 2133 _o_ 814 150 _o_ 5  . Thus Player 2’s expected utility is 54071 3 + 54025 6 + 540213 4 +  540 540 540 540 540  54081 5 + 150540 0 = 1620540 = 3 .   (2) The induced probability distribution on terminal nodes is  _z_ 51 _z_ 102 _z_ 73 _z_ 44 _z_ 105  . Thus Player 2’s expected payoff is  36 36 36 36 36  365 4 + 1036 4 + 367 14 + 364 5 + 1036 0 = 10836 = 3 . Not surprisingly, the same number as in part (1). 

**Exercise 6.4** .  The normalized von Neumann-Morgenstern utility functions are  _o_ 1 _o_ 2 _o_ 3 _o_ 4 _o_ 5  _U_ 1 1 0 0 0.25 0.75   . Thus the extensive-form game is as follows:  _U_ 2 1 1 0.2 1 0   _U_ 3 0 1 0.4 0.6 0.4  

**==> picture [308 x 223] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>b f<br>Nature<br>1 1<br>a e 2 2<br>3<br>0 0.75<br>c d c d 1 0<br>1 0.4<br>1 0 0 0.25<br>1 1 0.2 1<br>0 1 0.4 0.6<br>**----- End of picture text -----**<br>


**243** 

GAME THEORY – Giacomo Bonanno 

Or, in a simplified form obtained by removing the move of Nature, as follows: 

**==> picture [271 x 203] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>b f<br>0.375<br>0.5<br>a e 0.7<br>3<br>c d c d<br>1 0 0 0.25<br>1 1 0.2 1<br>0 1 0.4 0.6<br>**----- End of picture text -----**<br>


**Exercise 6.5** . **(a)** The strategic form is as follows. 

**Player  2** 

||**Player  2**|**Player  2**|
|---|---|---|
|_UL_<br>_UR_<br>_DL_<br>_DR_<br>**Player 1**|_l_<br>_r_||
||**1**<br>**5**|**1**<br>**5**|
||**1**<br>**5**|**1**<br>**5**|
||**3**<br>**2**|**0**<br>**3**|
||**2**<br>**4**|**1**<br>**1**|



The pure-strategy Nash equilibria are ( _UL,r_ ) and  ( _UR,r_ ). 

**(b)** The strategic form of the proper subgame that starts at Player 2’s node is: 

**Player  2** 

||**Player  2**|**Player  2**|
|---|---|---|
|_L_<br>_R_<br>**Player 1**|**3**<br>**2**<br>**0**<br>**3**<br>**2**<br>**4**<br>**1**<br>**1**<br>_l_<br>_r_||
|||**0**<br>**3**|
|||**1**<br>**1**|



This game has a unique mixed-strategy Nash equilibrium given by   _L R_  _l r_     3 1 , 1 1   , yielding Player 1 an expected payoff of 1.5. Thus the   4 4  2 2   unique subgame-perfect equilibrium, expressed as a behavioral-strategy profile, 

**244** 

GAME THEORY – Giacomo Bonanno 

**==> picture [403 x 76] intentionally omitted <==**

**Exercise 6.6** .  There is only one proper subgame starting from Player 2’s node; its strategic-form frame is as follows: 

|**_a_**<br>Player 2<br>**_b_**<br>**_c_**|Player 3<br>**_d_**<br>**_e_**<br>**_f_**|Player 3<br>**_d_**<br>**_e_**<br>**_f_**|Player 3<br>**_d_**<br>**_e_**<br>**_f_**|
|---|---|---|---|
||**x1**|**x2**|**x3**|
||**x4**|**x5**|**x6**|
||**x7**|**x8**|**x9**|



For Player 2 strategy _c_ is strictly dominated by strategy _b_ (she prefers _x_ 4 to _x7_ , and _x_ 5 to _x_ 8 and _x_ 6 to _x_ 9) and for Player 3 strategy _f_ is strictly dominated by strategy d (she prefers _x_ 1 to _x_ 3, and _x_ 4 to _x_ 6 and _x_ 7 to _x_ 9). Thus we can simplify the game to the following. 

**Player 3** 

|**Player**<br>_a_<br>**2**<br>_b_|_d_<br>_e_|_d_<br>_e_|
|---|---|---|
||**x1**|**x2**|
||**x4**|**x5**|



**==> picture [403 x 51] intentionally omitted <==**

**==> picture [398 x 51] intentionally omitted <==**

function. The we can set _U_ ( _x_ 1) = 1 and _U_ ( _x_ 2 ) = 0 . Thus, since she is indifferent  _x_ 1 _x_ 2  between _x_ 4 and _x_ 5 and also between _x_ 4 and the lottery  1 1  , _U_ ( _x_ 4) = _U_ ( _x_ 5)  2 2  1 = 2[. Let ] _[V]_[  be Player 3’s von Neumann-Morgenstern utility function. The we ] 

**245** 

GAME THEORY – Giacomo Bonanno 

can set _V_ ( _x_ 2 ) = 1 and ( _V x_ 5 ) = 0 . Thus, since she is indifferent between _x_ 1 and _x_ 4  _x_ 2 _x_ 5  1 and also between _x_ 1 and the lottery  1 1  , _V_ ( _x_ 1) = _V_ ( _x_ 4) = 2[. Hence the ]  2 2  above game-frame becomes the following game: 

## **Player 3** 

**==> picture [208 x 88] intentionally omitted <==**

There is no pure-strategy Nash equilibrium. Let _p_ be the probability of _a_ and _q_ 1 1 the probability of _d_ . Then for a Nash equilibrium we need _q_ = 2[  and  ] _[p]_[ = ] 2[. ] Hence in the subgame the outcome will be  _x_ 11 _x_ 12 _x_ 14 _x_ 15  . Since all of these  4 4 4 4  outcomes are better than _x_ 10 for Player 1, Player 1 will play _d_ . Thus the   _d u_   _a b c_  _d e f_   subgame-perfect equilibrium is   1 0  , 12 12 0 , 12 12 0   . 

**Exercise 6.7** . **(a)** The strategic form is as follows: 

PLAYER  2 

|P<br>L<br>A<br>Y<br>E<br>R<br>1<br>_LEG_<br>_LEH_<br>_LFG_<br>_LFH_<br>_REG_<br>_REH_<br>_RFG_<br>_RFH_|_AC_|_AD_|_BC_|_BD_|
|---|---|---|---|---|
||2 , 0|2 , 0|0 , 2|0 , 2|
||2 , 0|2 , 0|0 , 2|0 , 2|
||0 , 6|0 , 6|4 , 1|4 , 1|
||0 , 6|0 , 6|4 , 1|4 , 1|
||1 , 4|4 , 3|1 , 4|4 , 3|
||2 , 0|1 , 2|2 , 0|1 , 2|
||1 , 4|4 , 3|1 , 4|4 , 3|
||2 , 0|1 , 2|2 , 0|1 , 2|



**246** 

GAME THEORY – Giacomo Bonanno 

**(b)** There are no pure-strategy Nash equilibria. 

**(c)** First let us solve the subgame on the left: 

**==> picture [163 x 80] intentionally omitted <==**

There is no pure-strategy Nash equilibrium. Let us find the mixed-strategy equilibrium. Let _p_ be the probability assigned to E and _q_ the probability assigned to A. Then _p_ must be the solution to  6(1 − _p_ )=2 _p_ +(1− _p_ ) and _q_ must be the solution to 2 _q_ =4(1− _q_ ). Thus _p_ = 57 and _q_ = 23 . The expected payoff of Player 1 is 43 = 1.33 , while the expected payoff of player 2 is 127 = 1.714 . 

Next we solve the subgame on the right: 

**==> picture [176 x 96] intentionally omitted <==**

There is no pure-strategy Nash equilibrium. Let us find the mixed-strategy equilibrium. Let _p_ be the probability assigned to G and _q_ the probability assigned to C. Then _p_ must be the solution to  4 _p_ = 3 _p_ + 2(1− _p_ ) and _q_ must be the solution to _q_ +4(1− _q_ ) = _2q_ +(1− _q_ ). Thus _p_ = 23 and _q_ = 34 . The expected payoff of Player 1 is 74 = 1.75 . Thus the game reduces to: 1 L R 1.33 1.75 1.714 2.67 

Hence the subgame-perfect equilibrium is: 

**247** 

GAME THEORY – Giacomo Bonanno 

**==> picture [219 x 36] intentionally omitted <==**

**Exercise 6.8** . **(a)** The strategic form is as follows: 

**==> picture [419 x 75] intentionally omitted <==**

**Player 3 Player 3** chooses _b_ chooses _a_ 

The pure-strategy Nash equilibria are highlighted: ( _R,l,a_ ), ( _M,r,a_ ), ( _L,l,a_ ), ( _R,l,b_ ), ( _R,r,b_ ) and ( _L,l,b_ ).  They are all subgame perfect because there are no proper subgames. 

**(b)** Since, for Player 3, _a_ strictly dominates _b_ conditional on his information set being reached, he will have to play _a_ if his information set is reached with positive probability. Now, Player 3’s information set is reached with positive probability if and only if player 1 plays _M_ with positive probability. Thus when Pr( _M_ ) _>_ 0 the game essentially reduces to 

**==> picture [248 x 183] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>R<br>x 0 1 player 1's payoff<br>0 player 2's payoff<br>0 player 3's payoff<br>L M<br>l<br>01 x 1 2 x 2<br>1<br>0<br>r l r<br>0<br>0 2<br>0<br>0 x 31 3 2 x 4<br>1 1<br>**----- End of picture text -----**<br>


Now, in order for Player 1 to be willing to assign positive probability to _M_ he must expect a payoff of at least 1 (otherwise _R_ would be better) and the only way he can expect a payoff of at least 1 is if Player 2 plays _r_ with probability at least 1 1 2[. Now if Player 2 plays ] _[r]_[ with probability greater than ] 2[, then ] _[M]_[ gives ] Player 1 a higher payoff than both _L_ and _R_ and thus he will choose _M_ with probability 1, in which case Player 2 will choose _r_ with probability 1 (and Player 3 will choose _a_ with probability 1) and so we get the pure strategy 

**248** 

GAME THEORY – Giacomo Bonanno 

1 equilibrium ( _M,r,a_ ). If Player 2 plays _r_ with probability exactly 2[ then Player 1 ] is indifferent between _M_ and _R_ (and can mix between the two), but finds _L_ inferior and must give it probability 0. But then Player 2’s best reply to a mixed strategy of Player 1 that assigns positive probability to _M_ and _R_ and zero probability to _L_ is to play _r_ with probability 1 (if his information set is reached it can only be reached at node _x_ 2). Thus there cannot be a mixed-strategy equilibrium where Player 1 assigns to _M_ probability _p_ with 0 < _p_ < 1 : it must be either Pr( _M_ ) =0 or Pr( _M_ ) = 1. 

**==> picture [395 x 69] intentionally omitted <==**

**==> picture [243 x 51] intentionally omitted <==**

**(b)** Let _U_ be your utility function. Let _U_ ( _z_ 3) = 1, _U_ ( _z_ 1) = _a_ , _U_ ( _z_ 4) = _b_ and _U_ ( _z_ 2) = 0, with 0 < _b_ < _a_ < 1. The expected utilities are as follows: _EU_ ( _L_ 1) = 203 _a_ + 203 , _EU_ ( _L_ 2 ) = 12 _b_ , _EU_ ( _L_ 3) = 13 and _EU_ ( _L_ 4 ) = 12 _a_ . From _EU_ ( _L_ 3) = _E_ ( _L_ 4 ) we get that _a_ = 23 . Substituting this into the equation _EU_ ( _L_ 1) = _EU_ ( _L_ 2 ) gives _b_ = 12 .  Thus _U_ ( _z_ 3) = 1, _U_ ( _z_ 1) = 23[, ] _[U]_[(] _[z]_ 4[)][ = ] 12[ and ] _[U]_[(] _[z]_ 2[)] = 0.  Let _V_ be the mugger’s utility function. Let _V_ ( _z_ 4) = 1, _V_ ( _z_ 1) = _V_ ( _z_ 3) = _c_ and _V_ ( _z_ 2) = 0 with 0 < _c_ < 1. The expected utilities are as follows: _EV_ ( _L_ 5 ) = 14 (2 _c_ +1) and _EV_ ( _L_ 6 ) = 1281 (24 _c_ + 37) . Solving _EV_ ( _L_ 5) = _EV_ ( _L_ 6 ) gives 1 1 _c_ = 8[. Thus, ] _[V]_[(] _[z]_ 4[)][ = 1, ] _[V]_[(] _[z]_ 1[) =] _[ V]_[(] _[z]_ 3[) ][= ] 8[ and ] _[V]_[(] _[z]_ 2[)][ = 0. ] 

**(c)** The extensive game is as follows: 

**249** 

GAME THEORY – Giacomo Bonanno 

**==> picture [347 x 254] intentionally omitted <==**

**----- Start of picture text -----**<br>
You<br>leave<br>take<br>NATURE<br>not notice<br>notice<br>p 1-p<br>Mugger Mugger<br>not<br>mug<br>not mug not mug<br>z 1 z 2 z 1 z 2 z 3 z 4<br>2/3 0 2/3 0 1 1/2<br>1/8 0 1/8 0 1/8 1<br>**----- End of picture text -----**<br>


**(d)** The strategic form is as follows (for the mugger’s strategy the first item refers to the left node, the second item to the information set on the right): 

|L<br>T<br>**You**|NN<br>NM<br>MN<br>MM<br>**Potential Mugger**|NN<br>NM<br>MN<br>MM<br>**Potential Mugger**|NN<br>NM<br>MN<br>MM<br>**Potential Mugger**|NN<br>NM<br>MN<br>MM<br>**Potential Mugger**|
|---|---|---|---|---|
||2/3 , 1/8|(2/3)p , (1/8)p|2/3(1-p) , 1/8 (1-p)|0 , 0|
||1 , 1/8|1/2 , 1|1 , 1/8|1/2 , 1|



**(e)** At a subgame-perfect equilibrium the mugger will choose not to mug when he notices your empty pockets. Thus the normal form can be simplified as follows: 

|L<br>T<br>**You**|NN<br>NM<br>**Potential Mugger**|NN<br>NM<br>**Potential Mugger**|
|---|---|---|
||2/3 , 1/8|(2/3)p , (1/8)p|
||1 , 1/8|1/2 , 1|



- If _p_ < ¾  then Take is a strictly dominant strategy for you and therefore there is a unique subgame-perfect equilibrium given by (Take, (Not mug,Mug)). 

**250** 

GAME THEORY – Giacomo Bonanno 

- If _p_ = ¾  then there is a continuum of equilibria where the Mugger 

- chooses (Not mug,Mug) with probability 1 and you choose L with probability _q_ and T with probability (1− _q_ ) for any _q_ with 0 ≤ _q_ ≤ 2928 (obtained from 323 _q_ +1− _q_ ≥ 18) 

- If p > ¾  then there is no pure-strategy subgame-perfect equilibrium. Let _q_ be the probability that you choose _L_ and _r_ the probability that the mugger chooses NN. Then the unique mixed strategy equilibrium is given by the solution to: 23 _r_ + 23 _p_ (1− _r_ ) = _r_ + 12 (1− _r_ ) and 18 = 18 _pq_ + (1− _q_ ) which is _q_ = 7 and _r_ = 4 _p_ − 3 8 − _p_ 4 _p_ −1[. Thus the unique ] 

- subgame-perfect equilibrium is: 

**==> picture [232 x 52] intentionally omitted <==**

**251** 

GAME THEORY – Giacomo Bonanno 

## PART III 

## Advanced Topics  I 

Knowledge, Common Knowledge, Belief 

252 

GAME THEORY – Giacomo Bonanno 

**==> picture [106 x 119] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>7<br>**----- End of picture text -----**<br>


## Knowledge and Common Knowledge 

## **7.1 Individual knowledge** 

n extensive-form games with imperfect information we use information sets to represent what the players, when it is their turn to move, know about past I choices. An information set of Player _i_ is a collection of nodes in the tree where it is Player _i_ ’s turn to move and the interpretation is that Player _i_ knows that she is making her choice at one of those nodes, but she does not know which of these nodes has actually been reached. In this chapter we extend the notion of information set to more general settings. 

We start with an example. After listening to her patient’s symptoms, a doctor reaches the conclusion that there are only five possible causes: (1) a bacterial infection, (2) a viral infection, (3) an allergic reaction to a drug, (4) an allergic reaction to food and (5) environmental factors. The doctor decides to do a lab test. If the lab test turns out to be positive then the doctor will be able to rule out causes (3)-(5), while a negative lab test will be an indication that causes (1) and (2) can be ruled out. To represent the doctor’s possible states of information and knowledge we can use five states: _a, b, c, d,_ and _e_ . Each state represents a possible cause, as shown in Figure 7.1. We can partition the set { _a_ , _b_ , _c_ , _d_ , _e_ } into two sets: the set { _a_ , _b_ } , representing the state of knowledge of the doctor if she is informed that the lab test is positive, and the set { _c_ , _d_ , _e_ } , representing the state of knowledge of the doctor if she is informed that the lab test is negative. 

253 

GAME THEORY – Giacomo Bonanno 

|bacterial<br>infection|bacterial<br>infection|bacterial<br>infection|bacterial<br>infection|bacterial<br>infection|viral<br>infection|viral<br>infection|viral<br>infection|viral<br>infection|drug<br>allergy|drug<br>allergy|food<br>allergy|environment|environment|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||_a_||||_b_||||_c_|_d_|_e_||
|||||||||||||||
||positive lab test||||||||||negative lab test|||



**Figure 7.1** 

Consider the proposition “the cause of the patient’s symptoms is either an infection or environmental factors”. We can think of this proposition as the set of states { _a_ , _b_ , _e_ } where the proposition is in fact true; furthermore, we can ask the question “after receiving the result of the lab test, at which state would the doctor know the proposition represented by the set { _a_ , _b_ , _e_ }?”. If the true state is _a_ , then − after − viewing the result of the lab test the doctor will think that it is possible that the state is either _a_ or _b_ and in either case it is indeed the case that the cause of the patient’s symptoms is either an infection or environmental factors, so that the doctor will know this; the same is true if the true state is _b_ . On the other hand, if the true state is _e_ then the doctor will consider _c_ , _d_ and _e_ as possibilities and thus will not be able to claim that she knows that the cause of the patient’s symptoms is either an infection or environmental factors. Thus the answer to the question “after receiving the result of the lab test, at which state would the doctor know the proposition represented by the set { _a_ , _b_ , _e_ }?” is “at states _a_ and _b_ ”.  We can now turn to the general definitions. 

**Definition 7.1.** Let _W_ be a finite set of _states_ , where each state is to be understood as a complete specification of the relevant _facts_ about the world. An _information partition_ is a partition I of _W_ (that is, a collection of subsets of _W_ that (1) are pairwise disjoint and (2) whose union covers the entire set _W_ ); the elements of the partition are called _information sets_ . For every _w_ ∈ _W_ we denote by _I_ ( _w_ ) the information set that contains state _w_ . 

In the example of the doctor, _W_ = { _a_ , _b_ , _c_ , _d_ , _e_ } and I = {{ _a_ , _b_ },{ _c_ , _d_ , _e_ }} furthermore, _I_ ( _a_ ) = _I_ ( _b_ ) = { _a_ , _b_ } and _I_ ( _c_ ) = _I_ ( _d_ ) = _I_ ( _e_ ) = { _c_ , _d_ , _e_ } . 

**Definition 7.2.** Let _W_ be a set of states. We will call the subsets of _W events._ Let I  be a partition of _W, E_ an event (thus _E_ ⊆ _W_ ) and _w_ ∈ _W_ a state.  We say that _at w the agent knows E_ if and only if the information set to which _w_ belongs is contained in _E_ , that is, if and only if _I_ ( _w_ ) ⊆ _E_ . 

254 

GAME THEORY – Giacomo Bonanno 

In the example of the doctor, where _W_ = { _a_ , _b_ , _c_ , _d_ , _e_ } and I = {{ _a_ , _b_ },{ _c_ , _d_ , _e_ }} , let _E_ = { _a_ , _b_ , _d_ , _e_ }; then at _a_ and _b_ the doctor knows _E_ because _I_ ( _a_ ) = _I_ ( _b_ ) = { _a_ , _b_ } ⊆ _E_ , but at _d_ it is not true that the doctor knows _E_ because _I_ ( _d_ ) = { _c_ , _d_ , _e_ } ⊈ _E_ (since _c_ ∈ _I_ ( _d_ ) but _c_ ∉ _E_ ) and, for the same reason, also at _c_ and _e_ it is not true that the doctor knows _E_ . Note that it is possible that there is no state where the agent knows a given event. In the doctor example, if we consider event _F_ = { _a_ , _c_ } then there is no state where the doctor knows _F_ . 

**Definition 7.3.** Using Definition 7.2, we can define a _knowledge operator K_ on events that, given as input any event _E_ ,  produces as output the event _KE_ defined as the set of states at which the agent knows _E_ . Let 2 _[W]_ denote the set of 1 events, that is the set of subsets of _W_ . Then the knowledge operator is the function _K_ : 2 _W_ → 2 _W_ defined as follows: for every _E_ ⊆ _W_ , _KE_ = { _w_ ∈ _W_ : _I_ ( _w_ ) ⊆ _E_ } . 

In the example of the doctor, where _W_ = { _a_ , _b_ , _c_ , _d_ , _e_ } and I = {{ _a_ , _b_ },{ _c_ , _d_ , _e_ }} let _E_ = { _a_ , _b_ , _d_ , _e_ } and _F_ = { _a_ , _c_ }; then _KE_ = { _a_ , _b_ } and _KF_ = ∅ . 

Given an event _G_ ⊆ _W_ we denote by ¬ _G_ the complement of _G_ , that is, the set of states that are **not** in _G_ . For example, if _W_ = { _a_ , _b_ , _c_ , _d_ , _e_ } and _G_ = { _a_ , _b_ , _d_ } then ¬ _G_ = { _c_ , _e_ } . Thus while _KG_ is the event that the agent knows _G_ , ¬ _KG_ is the event that the agent does _not_ know _G_ . Note the important difference between event ¬ _KG_ and event _K_ ¬ _G_ : if _w_ ∈¬ _KG_ then at state _w_ the agent does not know _G_ but she might not know ¬ _G_ either, that is, it may be that she considers _G_ possible ( _I_ ( _w_ ) ∩ _G_ ≠∅ ) and she also considers ¬ _G_ possible ( _I_ ( _w_ ) ∩¬ _G_ ≠∅ ).[2] On the other hand, if _w_ ∈ _K_ ¬ _G_ then at state _w_ the agent knows that _G_ is not true, because every state that she considers possible is in ¬ _G_ ( _I_ ( _w_ ) ⊆¬ _G_ ). Thus _K_ ¬ _G_ ⊆¬ _KG_ but the converse inclusion does not 

> 1 If _W_ contains _n_ elements, then there are 2 _n_ subsets of _W_ , hence the notation 2 _W_ .   For example, if _W_ = { _a_ , _b_ , _c_ } then 2 _W_ = {∅,{ _a_ },{ _b_ },{ _c_ },{ _a_ , _b_ },{ _a_ , _c_ },{ _b_ , _c_ },{ _a_ , _b_ , _c_ }} . 

> 2 In the example of the doctor, where _W_ = { _a_ , _b_ , _c_ , _d_ , _e_ } and I = {{ _a_ , _b_ },{ _c_ , _d_ , _e_ }} , if _F_ = { _a_ , _c_ } (so that ¬ _F_ = { _b_ , _d_ , _e_ }) then _KF_ = ∅ and _K_ ¬ _F_ = ∅ ; for instance, if the true state is _a_ then the doctor considers _F_ possible (because her information set is _I_ ( _a_ ) = { _a_ , _b_ } and _I_ ( _a_ ) ∩ _F_ = { _a_ } ≠∅[) but she also considers ] ¬ _F_ possible (because _I_ ( _a_ ) ∩¬ _F_ = { _b_ } ≠∅ ). 

255 

GAME THEORY – Giacomo Bonanno 

hold. In the example of the doctor, where _W_ = { _a_ , _b_ , _c_ , _d_ , _e_ } and I = {{ _a_ , _b_ },{ _c_ , _d_ , _e_ }} , again let _E_ = { _a_ , _b_ , _d_ , _e_ } (so that ¬ _E_ = { _c_ }) and _F_ = { _a_ , _c_ } (so that ¬ _F_ = { _b_ , _d_ , _e_ }); then _KE_ = { _a_ , _b_ }, ¬ _KE_ = { _c_ , _d_ , _e_ } , _K_ ¬ _E_ = ∅ , _KF_ = ∅ , ¬ _KF_ = _W_ and _K_ ¬ _F_ = ∅ . 

Note the interesting fact that, since we can apply the knowledge operator to any event, we can also compute the event that the agent knows that she knows _E_ (that is, the event _K_ ( _KE_ ) , which we will denote more simply as _KKE_ ) and the event that the agent knows that she does not know _E_ (that is, the event _K_ ¬ _KE_ ).  Continuing the example of the doctor, where _W_ = { _a_ , _b_ , _c_ , _d_ , _e_ }, I = {{ _a_ , _b_ },{ _c_ , _d_ , _e_ }} and _E_ = { _a_ , _b_ , _d_ , _e_ } _KKE_ is the set of states where the agent knows event _KE_ = { _a_ , _b_ }; thus _KKE_ = { _a_ , _b_ }. Furthermore, since ¬ _KE_ = { _c_ , _d_ , _e_ } , _K_ ¬ _KE_ = { _c_ , _d_ , _e_ }. As noted in the following remark, this is not a coincidence. 

**Remark 7.1.** The knowledge operator _K_ : 2 _W_ → 2 _W_ satisfies the following properties (which you are asked to prove in Exercise 7.5): for every event _E_ ⊆ _W_ , 

**==> picture [91 x 52] intentionally omitted <==**

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 7.E.1 of Appendix 7.E at the end of this chapter. 

256 

GAME THEORY – Giacomo Bonanno 

## **7.2 Interactive knowledge** 

We can now extend our analysis to the case of several agents and talk about not only what an individual knows about relevant facts but also about what she knows about what other individuals know and what they know about what she knows, etc. There is an entertaining episode of the TV series _Friends_ in which Phoebe and Rachel reason about whether Chandler and Monica know that they (=Phoebe and Rachel) know that Chandler and Monica are having an affair. Search for the string “Friends-They Don't Know That We Know They Know We Know” on www.youtube.com or point your browser to https://www.youtube.com/watch?v=LUN2YN0bOi8 

Again we start with a set of states _W_ , where each state represents a complete description of the relevant _facts_ . Let there be _n_ individuals. To represent the possible states of mind of each individual we use an information partition:[I] _i_ denotes the partition of individual _i_ ∈ {1,…, _n_ }. As before, we call the subsets of _W_ events. Using Definition 7.3 we can define a knowledge operator for every individual. Let _Ki_ be the knowledge operator of individual _i_ ; thus, for every event _E_ ⊆ _W_ , _K Ei_ = { _w_ ∈ _W_ : _Ii_ ( _w_ ) ⊆ _E_ }. Now consider an event _E_ and an individual, say Individual 1; since _K_ 1 _E_ is an event (it is the set of states where Individual 1 knows event _E_ ), we can compute the event _K_ 2 _K_ 1 _E_ , which is the event that Individual 2 knows event _K_ 1 _E_ , that is, the event that 2 knows that 1 knows _E_ . But there is no need to stop there: we can also compute the event _K_ 3 _K_ 2 _K_ 1 _E_ (the event that 3 knows that 2 knows that 1 knows _E_ ) and the event _K_ 1 _K_ 3 _K_ 2 _K_ 1 _E_ (the event that 1 knows that 3 knows that 2 knows that 1 knows _E_ ), etc. A few examples will be useful. 

We begin with an abstract example, without interpreting the states in terms of specific facts. Let the set of states be _W =_ { _a, b, c, d, e, f, g, h_ } _._ There are three individuals, Ann, Bob and Carol, with the information partitions shown in Figure 7.2. 

257 

GAME THEORY – Giacomo Bonanno 

**==> picture [351 x 151] intentionally omitted <==**

**----- Start of picture text -----**<br>
Ann a b c d e f g h<br>Bob a b c d e f g h<br>Carol a b c d e f g h<br>**----- End of picture text -----**<br>


## **Figure 7.2** 

Consider the event _E =_ { _a, b, c, f, g_ }. Let us compute the following events: _KAnnE_ (the event that Ann knows _E_ ), _KBobE,  KCarolE,  KCarol KAnnE_ (the event that Carol knows that Ann knows _E_ ), _KBobKCarol KAnnE_ and _KAnn_ ¬ _KBobKCarolE_ (the event that Ann knows that Bob does not know that Carol knows _E_ ). All we need to do is apply Definition 7.3. First of all, 

**==> picture [94 x 12] intentionally omitted <==**

(for example, _b_ ∈ _K AnnE_ because _I Ann_ ( _b_ ) = { _b_ , _c_ } and  { _b_ , _c_ } ⊆ _E_ , while _f_ ∉ _K AnnE_ because _I Ann_ ( _f_ ) = { _e_ , _f_ , _g_ } and { _e_ , _f_ , _g_ } is not a subset of _E_ ). Similarly, 

**==> picture [129 x 31] intentionally omitted <==**

To compute _KCarol K AnnE_ we need to find the set of states where Carol knows event { _a_ , _b_ , _c_ } , since _K AnnE_ = { _a_ , _b_ , _c_ }. Thus 

**==> picture [119 x 26] intentionally omitted <==**

Hence _K Bob KCarol K AnnE_ = ∅ , that is, there is no state where Bob knows that Carol ����� ={ _b_ , _c_ } 

knows that Ann knows _E_ . To compute _K Ann_ ¬ _K BobKCarol E_ first we start with _KCarol E_ , which we have already computed: _KCarol E_ = { _b_ , _c_ , _f_ , _g_ } ; then we compute 

258 

GAME THEORY – Giacomo Bonanno 

_K Bob KCarol E f_[}] : _K BobKCarol E_ = { _f_ }; then we take the complement of[���] ={ _b_ , _c_ , _f_ , _g_ }[, which is ][{] this: ¬ _K BobKCarol E_ = { _a_ , _b_ , _c_ , _d_ , _e_ , _g_ , _h_ } and finally we compute _K Ann_ of this event: 

**==> picture [181 x 27] intentionally omitted <==**

Thus, for example, at state _a_ it is true that Ann knows that Bob does not know that Carol knows _E_ , while at state _e_ this is not true. 

Next we discuss a concrete example. The professor in a game theory class calls three students to the front of the room, shows them a large transparent box that contains many hats, some red and some white (there are no other colors) and tells them the following: 

“I will blindfold you and put a hat on each of you, then I will remove the box from the room and, after that, I will remove your blindfolds, so that each of you can see the color(s) of the hats worn by the other two students, but you will not be able to see the color of your own hat. Then I will ask you questions starting with Student 1 then Student 2 then Student 3 then back to Student 1 and so on.” 

After having placed the hats and removed the blindfolds, the professor asks Student 1 “do you know the color of your own hat?”. She replies “No”. Then he asks Student 2 the same question: “do you know the color of your own hat?”. Student 2 says “No”. Then he asks Student 3 and she says “No”. Then he asks the same question again to Student 1 and again the answer is “No”, and so on. After asking the same question over and over and always hearing the answer “No” he gets tired and tells them “I’ll give you a piece of information: **I did not pick three white hats** ”.  He then resumes the questioning: first he asks Student 1 “do you know the color of your own hat?”. She replies “No”. Then he asks Student 2 the same question: “do you know the color of your own hat?”. Student 2 says “No”. Then he asks Student 3 and she says “Yes I do!” What color hat does she have? What color hats do Students 1 and 2 have? 

To answer these questions, we begin by defining the set of possible states. We can think of a state as a triple ( _C_ 1, _C_ 2, _C_ 3 ) , where _Ci_ ∈{ _R_ , _W_ } is the color of the hat of Student _i_ ( _R_ means Red and _W_ means White). Thus, for example, ( _R W_ , , _R_ ) is the state where Students 1 and 3 have a red hat, while Student 2 has a white hat. The 

259 

GAME THEORY – Giacomo Bonanno 

possible states of information of the three students _before the professor announces that he did not pick three white hats_ are represented by the information partitions shown in Figure 7.3, where we have connected with a line states that are in the same information set. Whatever the state (that is, whatever hats the professor picks), each student is only uncertain about the color of her own hat: she can see, and thus knows, the colors of the hats of the other two students. Thus each information set contains only two elements. 

**==> picture [394 x 65] intentionally omitted <==**

**----- Start of picture text -----**<br>
Student 1: (W,W,W)   (W,W,R)   (W,R,W)   (W,R,R )    (R,R,R)   (R,R,W)   (R,W,R)   (R,W,W)<br>Student 2: (W,W,W)   (W,W,R)   (W,R,W)   (W,R,R)   (R,R,R)   (R,R,W)   (R,W,R)   (R,W,W)<br>**----- End of picture text -----**<br>


**Student 3:** (W,W,W ~~)   (~~ W,W,R)   (W,R,W ~~)   (~~ W,R,R)   (R,R,R ~~)~~ (R,R,W)   (R,W,R) ~~(~~ R,W,W) 

**Figure 7.3** 

> Consider a particular state, say the state where all three hats are red: ( _R_ , _R_ , _R_ ) . At that state, obviously, each student knows that not all hats are white: he/she can actually see two red hats. Furthermore, each student knows that every other 3 student knows that not all hats are white. Take, for example, Student 1. She sees that the hats of the other two students are red and thus she reasons that Student 2 also sees that the hat of Student 3 is red and hence Student 2 knows that not all hats are white (similarly, she reasons that Student 3 knows that not all hats are white). But does Student 1 know that Student 2 knows that Student 3 knows that not all hats are white? The answer is No. Seeing two red hats, Student 1 must consider it possible that her own hat is white, in which case Student 2 would, like Student 1, see a red hat on Student 3 but (unlike Student 1) would also see a white hat on 

> 3 It is unfortunate that many people would use, incorrectly, the expression “all hats are not white” to mean that “it is not the case that all hats are white”. The latter expression is equivalent to “at least one hat is red (possibly one, possibly two, possibly all three)”, while the former is equivalent to “every hat is not white”, that is, in this context, “every hat is red”. [It is also unfortunate that when asked “how are you?” most people answer “I am good”, instead of “I am well” or “I am fine”!] 

260 

GAME THEORY – Giacomo Bonanno 

Student 1; thus Student 2 would have to consider the possibility that her own hat is white in which case, putting herself in the shoes of Student 3, would reason that Student 3 would see two white hats and consider it possible that his own hat was also white, that is, consider it possible that all hats were white. We can see this more clearly by using the information partitions and the associated knowledge operators. To simplify matters, let us assign names to the states and rewrite the information partitions using these names, as shown in Figure 7.4. 

(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R)   (R,R,R)   (R,R,W)   (R,W,R)   (R,W,W) _a            b          c          d         e          f           g         h_ 

**==> picture [237 x 68] intentionally omitted <==**

## **Figure 7.4** 

The proposition “not all hats are white” corresponds to event _E_ = { _b_ , _c_ , _d_ , _e_ , _f_ , _g_ , _h_ } (the set of all states, excluding only state _a_ ). Using Definition 7.3 we get the following events: 

**==> picture [143 x 104] intentionally omitted <==**

Note that the intersection of all these events is the singleton set { _e_ } . Thus at state _e_ (where all the hats are red), and only at state _e_ ,  everybody knows that not all hats are white and everybody knows that everybody knows that not all hats are white. Proceeding one step further, we have that 

_K_ 1 _K_ 2 _K_ 3 _E_ = _K_ 1 _K_ 3 _K_ 2 _E_ = _K_ 2 _K_ 1 _K_ 3 _E_ = _K_ 2 _K_ 3 _K_ 1 _E_ = _K_ 3 _K_ 1 _K_ 2 _E_ = _K_ 3 _K_ 2 _K_ 1 _E_ = ∅ . 

261 

## GAME THEORY – Giacomo Bonanno 

Thus there is no state (not even _e_ ) where a student knows that another student knows that the third student knows that not all hats are white. 

Let us now continue with the formal analysis of the story of the three hats. At some stage the professor makes the public announcement “I did not choose three white hats” (that is, he announces event _E_ = { _b_ , _c_ , _d_ , _e_ , _f_ , _g_ , _h_ } ). This announcement makes it commonly known that state _a_ is to be ruled out. Thus, after the announcement, the information partitions are reduced to the ones shown in Figure 7.5, obtained from Figure 7.3 by deleting the state ( _W_ , _W_ , _W_ ) . 

|(W,W,W)   (W,W,R)   (W,R,W~~)   (~~W,R,R)   (R,R,R~~)~~(R,R,W)   (R,W,R)~~(~~R,W,W)<br>**Student 1:**<br>(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R~~)~~(R,R,R)   (R,R,W)   (R,W,R)   (R,W,W)<br>**Student 2:**<br>(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R)   (R,R,R)   (R,R,W)   (R,W,R)   (R,W,W)<br>**Student 3:**|(W,W,W)   (W,W,R)   (W,R,W~~)   (~~W,R,R)   (R,R,R~~)~~(R,R,W)   (R,W,R)~~(~~R,W,W)<br>**Student 1:**<br>(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R~~)~~(R,R,R)   (R,R,W)   (R,W,R)   (R,W,W)<br>**Student 2:**<br>(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R)   (R,R,R)   (R,R,W)   (R,W,R)   (R,W,W)<br>**Student 3:**|(W,W,W)   (W,W,R)   (W,R,W~~)   (~~W,R,R)   (R,R,R~~)~~(R,R,W)   (R,W,R)~~(~~R,W,W)<br>**Student 1:**<br>(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R~~)~~(R,R,R)   (R,R,W)   (R,W,R)   (R,W,W)<br>**Student 2:**<br>(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R)   (R,R,R)   (R,R,W)   (R,W,R)   (R,W,W)<br>**Student 3:**|||
|---|---|---|---|---|
||||||
||(W,W,W)|(W,W,R)   (W,R,W)   (W,R,R~~)~~(R,R,R)   (R,R,W)   (R,W,R)   (R,W,W)|||
||||||
||(W,W,W)|(W,W,R)   (W,R,W)   (W,R,R)   (R,R,R)   (R,R,W)   (R,W,R)   (R,W,W)|||
||(W,W,W)|(W,W,R)   (W,R,W~~)   (~~W,R,R)   (R,R,R~~)~~(R,R,W)   (R,W,R)~~(~~R,W,W)|||



**Figure 7.5** 

Note that, at this stage, if the true state is ( _R W_ , , _W_ ) Student 1 knows that her hat is red (she sees two white hats and, having been informed that the professor did not choose three white hats, she can deduce that hers must be red). Similarly, if the true state is ( _W_ , _R W_ , ) , Student 2 knows that her own hat is red and, if the true state is ( _W_ , _W_ , _R_ ) ,  Student 3 knows that her own hat is red. According to the story, after announcing that not all hats are white, the professor first asks Student 1 if she knows the color of her hat and she answers No. From this answer everybody can deduce that the state is not ( _R W_ , , _W_ ) and thus this state can be deleted and the information partitions reduce to the ones shown in Figure 7.6. 

262 

GAME THEORY – Giacomo Bonanno 

**==> picture [395 x 133] intentionally omitted <==**

**----- Start of picture text -----**<br>
Student 1: (W,W,W)   (W,W,R)   (W,R,W)   (W,R,R )    (R,R,R)   (R,R,W)   (R,W,R)   (R,W,W)<br>Student 2: (W,W,W)   (W,W,R)   (W,R,W)   (W,R,R)   (R,R,R)   (R,R,W)   (R,W,R)   (R,W,W)<br>Student 3: (W,W,W)   (W,W,R)   (W,R,W )   ( W,R,R)   (R,R,R )    (R,R,W)   (R,W,R)   (R,W,W)<br>**----- End of picture text -----**<br>


**Figure 7.6** 

Now, according to the story, Student 2 is asked whether she knows the color of her hat. Let us see what the possibilities are. 

**1.** Student 2 will answer **Yes** if state is either ( _W_ , _R W_ , ) (in fact, in this case, she knew even before hearing Student 1’s answer) or ( _R_ , _R W_ , ) (in this case, before hearing Student 1’s answer, she thought the state might be either ( _R_ , _R W_ , ) or ( _R W_ , , _W_ ) but then, after hearing Student 1’s answer, she was able to eliminate ( _R W_ , , _W_ ) as a possibility). In either of these two states Student 2’s hat is red and thus she knows that her hat is red. Furthermore, upon hearing Student 2 say Yes, Student 3 learns that the state is either ( _W_ , _R W_ , ) or ( _R_ , _R W_ , ) and in both of these states his hat is white, thus he acquires the knowledge that his own hat is white. 

**2.** In each of the remaining states, namely ( _W_ , _W_ , _R_ ) , ( _W_ , _R_ , _R_ ) , ( _R_ , _R_ , _R_ ) and ( _R W_ , , _R_ ) , Student 2 will answer **No** . Then everybody learns that the state is neither ( _W_ , _R W_ , ) nor ( _R_ , _R W_ , ) and thus the information partitions reduce to the ones shown in Figure 7.7. 

263 

GAME THEORY – Giacomo Bonanno 

|(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R)   (R,R,R)   (R,R,W)   (R,W,R)<br>**Student 1:**<br>(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R~~)~~(R,R,R)   (R,R,W)   (R,W,R)<br>**Student 2:**<br>(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R)   (R,R,R)   (R,R,W)   (R,W,R)<br>**Student 3:**|(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R)   (R,R,R)   (R,R,W)   (R,W,R)<br>**Student 1:**<br>(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R~~)~~(R,R,R)   (R,R,W)   (R,W,R)<br>**Student 2:**<br>(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R)   (R,R,R)   (R,R,W)   (R,W,R)<br>**Student 3:**|(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R)   (R,R,R)   (R,R,W)   (R,W,R)<br>**Student 1:**<br>(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R~~)~~(R,R,R)   (R,R,W)   (R,W,R)<br>**Student 2:**<br>(W,W,W)   (W,W,R)   (W,R,W)   (W,R,R)   (R,R,R)   (R,R,W)   (R,W,R)<br>**Student 3:**|||||||||
|---|---|---|---|---|---|---|---|---|---|---|
||||||||||||
||(W,W,W)|(W|,W,R)||(W,R,W)|(W,R,R~~)~~(R,R,R)||(R,R,W)|(R|,W,R)|
||||||||||||
||||||||||||
||(W,W,W)|(W,||W,R)|(W,R,W)|(W,|R,R)   (R,R,R)|(R,R,W)|(R,W,R)||
||||||||||||
||||||||||||
||(W,W,W)|(W,||W,R)|(W,R,W)|(W,|R,R)   (R,R,R)|(R,R,W)|(R,W,R)||



**Figure 7.7** 

Note that each of the remaining states is now a singleton information set for Student 3 and thus, upon hearing Student 2 say No, he learns what the state is: in particular he learns that his own hat is red (at each of these states Student 3’s hat is red). In the original story, Students 1 and 2 answered No and Student 3 answered Yes and thus we fall in this second case. 

Now consider a blindfolded witness, who cannot see the color of anybody’s hat, but knows that they are either red or white and hears the professor’s announcement and subsequent questions, as well as the answers by the three students. What would the blindfolded witness learn about the true state? The initial information set of the witness would consist of the set of all states; then, (1) after the announcement of the professor, he would be able to eliminate state ( _W_ , _W_ , _W_ ) , (2) after the negative answer of Student 1 he would be able to eliminate state ( _R W_ , , _W_ ) and (3) after the negative answer of Student 2 he would be able to eliminate states ( _W_ , _R W_ , ) and ( _R_ , _R W_ , ) . The affirmative answer of Student 3 is not informative, because in each of these states Student 3 knows that the color of her own hat is red. Thus at the end of the exchange the witness’s information set is 

**==> picture [207 x 15] intentionally omitted <==**

Hence all the witness knows is that the hat of Student 3 is red (on the other hand, Student 3 knows the color of all the hats, because she has figured out the color of her own hat and can see the hats of the other two students). 

264 

GAME THEORY – Giacomo Bonanno 

Let us now focus on state( _R_ , _R_ , _R_ ) where all hats are red. Initially, before the professor makes the announcement, no student is ever able to figure out the color of her own hat, no matter how many times the students are asked. However, as we saw, once the professor announces that not all hats are white, then after Students 1 and 2 reply negatively to the question whether they know the color of their own hat, Student 3 is able to deduce that her hat is red. Thus the professor’s announcement provides crucial information. This, however, seems puzzling, because the professor merely tells the students _what they already knew_ : each student, seeing two red hats, knows that not all hats are white (furthermore, as we saw above, each student also knows that every other students knows this). So how can giving the students a piece of information that they already possess make any difference? The answer is that the professor’s _public_ announcement makes it a matter of _common knowledge_ that not all hats are white. Indeed, we saw above that − at the beginning − if the true state is ( _R_ , _R_ , _R_ ) , although everybody knows that not all hats are white and also everybody knows that everybody knows that not all hats are white, it is not the case that Student 1 knows that Student 2 knows that Student 3 knows that not all hats are white. Thus it is not common knowledge that not all hats are white.  The notion of common knowledge is discussed in the next section. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 7.E.2 of Appendix 7.E at the end of this chapter. 

## **7.3 Common knowledge** 

Common knowledge is the strongest form of interactive knowledge: an event _E_ is common knowledge if everybody knows _E_ and everybody knows that everybody knows _E_ and everybody knows that everybody knows that everybody knows _E,_ and so on. For example, in the case of two individuals, we say that at state _w_ event _E_ is common knowledge if 

**==> picture [305 x 13] intentionally omitted <==**

We denote by _CKE_ the event that (that is, the set of states where) event _E_ is common knowledge. Thus, in the case of two individuals, 

_CKE_ = _K_ 1 _E_ ∩ _K_ 2 _E_ ∩ _K_ 1 _K_ 2 _E_ ∩ _K_ 2 _K_ 1 _E_ ∩ _K_ 1 _K_ 2 _K_ 1 _E_ ∩ _K_ 2 _K_ 1 _K_ 2 _E_ ∩... 

265 

GAME THEORY – Giacomo Bonanno 

Given the definition of common knowledge, it may seem impossible to check if an event is common knowledge, because it requires checking an infinite number of conditions. We will see that, on the contrary, it is very easy to determine if an event is common knowledge at any state. We begin with an example. 

**Example 7.1** . Abby proposes the  following to Bruno and Caroline. 

“Tomorrow I will put you in two separate rooms, so that there will be no possibility of communication between you. I will then pick randomly an even number from the set {2,4,6}. Let _n_ be that number. Then I will write the number _n_ − 1 on a piece of paper and the number _n_ +1 on another piece of paper, shuffle the two pieces of paper and hand one to Bruno and the other to Caroline. For example, if I happen to pick the number 6, then I will write 5 on a piece of paper and 7 on another piece of paper, shuffle and give one piece of paper to each of you. After seeing the number handed to you, each of you will then write a pair of numbers on your piece of paper and return it to me. If (1) you write the same pair of numbers and (2) at least one of the two numbers is equal to the number that was actually given to Bruno then I will give $1,000 to each of you, otherwise each of you will give me $1,000.” 

Should Bruno and Caroline accept to play this game? They can agree today on how they should act tomorrow under various contingencies, bearing in mind that they will be unable to communicate with each other tomorrow. 

We will see that Bruno and Caroline should indeed accept, because they have a strategy that _guarantees_ that they will each get $1,000 from Abby. The first step is to represent the set of possible states and the information partitions. We will describe a state by a triple _abc,_ where _a_ is the number picked by Abby, _b_ is the number given to Bruno and _c_ is the number given to Caroline. Bruno only observes _b_ and Caroline only observes _c_ . Thus the information partitions are as shown in Figure 7.8. 

266 

GAME THEORY – Giacomo Bonanno 

**==> picture [388 x 130] intentionally omitted <==**

**----- Start of picture text -----**<br>
Bruno: 2 1 3 2 3 1 4 3 5 4 5 3 6 5 7 6 7 5<br>Caroline: 2 1 3 2 3 1 4 3 5 4 5 3 6 5 7 6 7 5<br>**----- End of picture text -----**<br>


**Figure 7.8** 

Let us see if the following would be a successful strategy for Bruno and Caroline: “if Bruno gets a 1 or a 3 we will write the pair (1,3) and if Bruno gets a 5 or a 7 we will write the pair (5,7)”.  Consider the event “Bruno gets a 1 or a 3”; call this event _E_ . Then _E_ = {213, 231, 435} .  If this event occurs (e.g. because the actual state is 213), will it be common knowledge between Bruno and Caroline that it occurred? It is straightforward to check that ( _B_ stands for Bruno and _C_ for Caroline) _K BE_ = _E_ , _KC E_ = {231} and thus _K BKC E_ = ∅ . Hence, while Bruno, of course, will know if he gets a 1 or a 3, Caroline might know (if the state is 231) or she might not know (that happens if the state is 213 or 435), but Bruno will never know that Caroline knows. Thus event _E_ is far from being common knowledge, if it occurs. It is easy to check that the same is true of the event “Bruno gets a 5 or a 7”. In order to be successful, a coordination strategy must be based on events that, when they occur, are commonly known. 

Let us now consider an alternative strategy, namely 

**==> picture [300 x 27] intentionally omitted <==**

Let _F_ be the event “Bruno gets a 1 or a 5”, that is, _F_ = {213, 453, 657} . Then _K BF_ = _F_ and _KC F_ = _F_ , so that _K B KC F_ = _F_ , _KC K BF_ = _F_ , _K B KC K BF_ = _F_ , � � ����� = _F_ = _F_ = _F_ 

267 

GAME THEORY – Giacomo Bonanno 

_KC K BKC F_ = _F_ and so on. Hence _CKF_ = _F_ , that is, if event _F_ occurs then it is ����� = _F_ 

common knowledge between Bruno and Caroline that it occurred. Similarly, letting _G_ = {231, 435, 675} be the event “Bruno gets a 3 or a 7” we have that _CKG_ = _G_ . Hence strategy (♦) will be a successful coordination strategy, since the conditioning events, when they occur, are common knowledge between Bruno and Caroline. 

In the above example we were able to show directly that an event was common knowledge at a given state (for example, we showed that for every _w_ ∈ _F_ , _w_ ∈ _CKF_ ). We now show a faster method for computing, for every event _E,_ the event _CKE_ . The crucial step is to derive from the individuals’ information partitions a new partition of the set of states which we call the _common knowledge partition_ . 

**Definition 7.4.** Consider a set of states _W_ and _n_ partitions I1, I 2 ,..., I _n_ of _W_ . As usual, if _w_ is a state, we denote by _[I] i_ ( _[w]_ )[ the element (information set) of the ] partition[I] _i_[ that contains ] _[w.]_[ Given two states ] _w_ , _w_ ′∈ _W_ , we say that 

- ′ 

- • _w_ is _reachable from w in one step_ if there exists an _i_ ∈{1,..., _n_ } such that _w_ ′∈ _Ii_ ( _w_ ) . 

- ′ 

- • _w_ is _reachable from w in two steps_ if there exists  a state _x_ ∈ _W_ such that ′ 

- _x_ is reachable from _w_ in one step and _w_ is reachable from _x_ in one 4 

- step. 

- ′ 

- • In general, _w_ is _reachable from w in m steps_ ( _m_ ≥ 1) if there is a sequence ′ 

- of states _w_ 1, _w_ 2,..., _wm_ such that (1) _w_ 1 = _w_ , (2) _wm_ = _w_ and (3) for every _k_ = 2,..., _m_ , _wk_ is reachable from _wk_ −1 in one step. 

Finally, we say that _w_ ′ is _reachable from w_ if, for some _m_ ≥ 1, _w_ ′ is _reachable from w in m steps._ 

> 4 Thus _w_ ′ is _reachable from w  in two steps_ if there exist _x_ ∈ _W_ and _i_ , _j_ ∈{1,..., _n_ } such that _x_ ∈ _Ii_ ( _w_ ) and _w_ ′∈ _I j_ ( _x_ ) . 

268 

GAME THEORY – Giacomo Bonanno 

**Definition 7.5.** Consider a set of states _W_ and _n_ partitions I1, I 2 ,..., I _n_ of _W_ . Given a state _w,_ the _common knowledge information set that contains w_ , denoted by _ICK_ ( _w_ ) , is the set of states reachable from _w_ . The _common knowledge information partition_ is the collection of common knowledge information sets. 

**Example 7.1 continued.** Let us go back to Example 7.1, where there are two individuals, Bruno and Caroline, with the following information partitions: 

|Bruno:<br>Caroline:|**2**<br>**3**<br>**1**|**2**<br>**3**<br>**4**<br>**3**<br>**1**<br>**5**<br>|**4**<br>**5**<br>**3**<br>**6**<br>**5**<br>**7**|**6**<br>**7**<br>**5**|
|---|---|---|---|---|
||**2**<br>**3**<br>**1**|**2**<br>**3**<br>**4**<br>**3**<br>**1**<br>**5**|**4**<br>**5**<br>**3**<br>**6**<br>**5**<br>**7**|**6**<br>**7**<br>**5**|
||||**4**<br>**5**<br>**3**||
||||||



Applying Definition 7.5 we have that _ICK_ (213) = _ICK_ (453) = _ICK_ (657) = 5 {213,453,657} and _ICK_ (231) = _ICK_ (435) = _ICK_ (675) = {231,435,675}. Thus the common knowledge partition is as shown in Figure 7.9 

**==> picture [274 x 39] intentionally omitted <==**

**----- Start of picture text -----**<br>
2 2 4 4 6 6<br>1 3 3 5 5 7<br>3 1 5 3 7 5<br>**----- End of picture text -----**<br>


**Figure 7.9** 

5 In fact, 213 is reachable from itself in one step (through either Bruno or Caroline), 453 is reachable in one step from 213 (through Bruno) and 657 is reachable in two steps from 213 (the first step − to 453 − through Caroline and the second step − from 453 − through Bruno). 

269 

GAME THEORY – Giacomo Bonanno 

As a second example, consider the information partitions of Figure 7.2, reproduced below: 

**==> picture [351 x 150] intentionally omitted <==**

**----- Start of picture text -----**<br>
Ann a b c d e f g h<br>Bob a b c d e f g h<br>Carol a b c d e f g h<br>**----- End of picture text -----**<br>


The corresponding common knowledge partition is shown in Figure 7.10. 

_a b c d e f g h_ 

**Figure 7.10** 

The following theorem states that, determining whether an event _E_ is common knowledge at a state _w,_ is equivalent to determining whether an individual whose information partition coincided with the common knowledge partition would know _E_ at _w_ . 

**Theorem 7.1.** At state _w_ ∈ _W_ event _E_ ⊆ _W_ is common knowledge (that is, _w_ ∈ _CKE_ ) if and only if _ICK_ ( _w_ ) ⊆ _E_ . Thus the we can define the common _W W_ knowledge operator _CK_ : 2 → 2 as follows: _CKE_ = { _w_ ∈ _W_ : _ICK_ ( _w_ ) ⊆ _E_ }. 

**Example 7.1 continued.** Let us go back to Example 7.1 about Bruno and Caroline. Let _F_ be the event that Bruno gets a 1 or a 5: _F_ = {213, 453, 657} . Then, using Theorem 7.1, _CKF_ = _F_ because _ICK_ (213) = _ICK_ (453) = _ICK_ (657) = {213,453,657}; thus − confirming what we found in Example 7.1 − at any state where Bruno gets a 1 or a 5 it is common knowledge between Bruno and Caroline that Bruno got a 1 or a 5. 

270 

GAME THEORY – Giacomo Bonanno 

Now let _H_ be the event “Bruno did _not_ get a 5”, that is, _H_ = {213,231,435,675}. Then, using Theorem 7.1 we have that _CKH_ = {231,435,675} . Thus while at state 231 Bruno does not get a 5 and this is common knowledge between Bruno and Caroline, at state 213 Bruno does not get a 5 but this is _not_ common knowledge between Bruno and Caroline (in fact 213∉ _KCarolineH_ = {231,435,675}). 

As a last example, consider again the information partitions of Figure 7.2, whose common knowledge partition was shown in Figure 7.10 and is reproduced below: _a b c d e f g h_ ~~ee~~ Let _E_ = { _a,b,c,d,e,f_ }. Then _CKE_ = { _a,b,c,d_ }.  Let _F_ = { _a,b,f,g,h}_ }. Then _CKF_ = ∅. The smallest event that is common knowledge at state _a_ is _ICK_ ( _a_ ) = { _a_ , _b_ , _c_ , _d_ } and the smallest event that is common knowledge at state _g_ is _ICK_ ( _g_ ) = { _e_ , _f_ , _g_ , _h_ } . 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 7.E.3 of Appendix 7.E at the end of this chapter. 

271 

GAME THEORY – Giacomo Bonanno 

## **Appendix 7.E: Exercises** 

## **7.E.1. Exercises for Section 7.1: Individual knowledge** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 7.1** . You are in a completely dark room, where you cannot see anything. You open a drawer that you know to contain **individual** socks, all of the same size but of different colors. You know that 5 are blue and 7 are white. 

- **(a)** First use your intuition to answer the following question. What is the **smallest** number of socks you need to take out in order to know (that is, to be absolutely certain) that you have a matching pair (i.e. either a pair of blue socks or a pair of white socks)? 

- **(b)** Now represent this situation using states and information sets. Do this to (1) represent the situation after you have taken out one sock, (2) represent the situation after you have taken out two socks and (3) represent the situation after you have taken out three socks. Remember that a state should encode a complete description of the relevant aspects of the situation; in particular, the state should tell us how many socks you have taken out and the color of each sock that you have taken out (thus the set of states changes over time as you take out more socks). 

**Exercise 7.2** . Consider the situation described in Exercise 7.1: the room is dark and **you have taken out three socks** . Consider the following alternative scenarios. 

- **(a)** Somebody tells you the color of the third sock (but you still don’t know the color of the other two socks). Represent your state of knowledge by means of an information set. 

- **(b)** Somebody tells you the color of the matching pair (but you don’t know what socks you picked). Represent your state of knowledge by means of an information set. 

**Exercise 7.3** . Let the set of states be _W =_ { _a, b, c, d, e, f, g, h, k, m, n_ } and the information partition of an individual be {{ _a,b,c_ } _,_ { _d_ } _,_ { _e, f, g, h_ } _,_ { _k,m_ } _,_ { _n_ }}. Consider the following event: _E =_ { _a,b,d,k,n}_ . 

- **(a)** Does the individual know _E_ at state _a_ ? 

- **(b)** Does the individual know _E_ at state _c_ ? 

- **(c)** Does the individual know _E_ at state _d_ ? 

- **(d)** Does the individual know _E_ at state _h_ ? 

- **(e)** Does the individual know _E_ at state _k_ ? 

- **(f)** Let _KE_ denote the event that the individual knows _E_ (that is, the set of states where the individual knows _E_ ). What is _KE_ ? 

272 

## GAME THEORY – Giacomo Bonanno 

- **(g)** [Recall that, given an event, say _F_ , denote by ¬ _F_ be the complement of _F_ , that is, the set of states that are **not** in _F_ .]  Once again, let _E =_ { _a,b,d,k,n}_ . What is the event ¬ _KE_ , that is the event that the individual does not know _E_ ? What is the event _K_ ¬ _KE_ , that is, the event that the individual knows that she does not know _E_ ? 

**Exercise 7.4** . The famous pirate Sandokan has captured you and put you in front of three chests containing coins. Chest number 1 is labeled “gold,” chest number 2 is labeled “bronze,” and chest number 3 is labeled “gold or silver.” One chest contains gold coins only, another contains silver coins only, and the third bronze coins only. 

- **(a)** Represent the set of possible states in the case where the labels might or might not be correct (a state must describe the label and content of each box). 

- **(b)** Let _E_ be the event “Box number 1 is mislabeled” (that is, what the label says is false). What states are in event _E_ ? 

- **(c)** Let _F_ be the event “Box number 2 is mislabeled”. What states are in event _F_ ? 

- **(d)** What is the event “both boxes 1 and 2 are mislabeled”? 

- **(e)** Suppose now that Sandokan tells you that _all_ the chests are falsely labeled, that is, what the label says is false (for example, if it says “gold” then you can be sure that the chest does _not_ contain gold coins). If you correctly announce the content of **all** the chests you will be given a total of $1,000. If you make a mistake (e.g. state that a chest contains, say, gold coins while in fact it contains bronze coins) then you don’t get any money at all. You can open any number of chests you like in order to inspect the content. However, the first time you open a chest, you have to pay $500, the second time $300, the third time $100. **(e.1)** What is the set of possible states (assuming that Sandokan told you the truth)? **(e.2)** What is the maximum amount of money you can be absolutely certain to make? 

**Exercise 7.5** . Prove each of the following properties of the knowledge operator. The proofs are straightforward applications of Definition 7.2. 

- **Truth:** _KE_ ⊆ _E,_ that is, if at a state _w_ one knows _E_ , then _E_ is indeed true at _w_ . 

**Consistency:** _KE_ ∩ _K_ ¬ _E_ = ∅, that is, one never simultaneously knows E and also ¬ _E_ (¬ _E_ denotes the complement of _E_ ). 

273 

GAME THEORY – Giacomo Bonanno 

- **Positive introspection:** _KE_ ⊆ _KKE_ , that is, if one knows _E_ then one knows that one knows _E_ (one is fully aware of what one knows). [Note that it follows from this and Truth that _KE_ = _KKE_ , because from Truth we get that _KKE_ ⊆ _KE._ ] 

- **Negative Introspection:** ¬ _KE_ ⊆ _K_ ¬ _KE_ , that is, if one does not know _E_ , then one knows that one does not know _E_ (one is fully aware of what one does not know). [Note that it follows from this and Truth that ¬ _KE_ = _K_ ¬ _KE_ , because from Truth we get that _K_ ¬ _KE_ ⊆ ¬ _KE_ .] 

**Monotonicity:** If _E_ ⊆ _F_ , then _KE_ ⊆ _KF_ , that is, if _E_ implies _F_ then if one knows _E_ then one knows _F_ . 

**Conjunction:** _KE_ ∩ _KF_ = _K_ ( _E_ ∩ _F_ ), that is, if one knows _E_ and one knows _F_ , then one knows _E_ and _F_ , and _vice versa_ . 

## **7.E.2. Exercises for Section 7.2: Interactive knowledge** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 7.6** . Let the set of states be _W =_ { _a, b, c, d, e, f, g, h_ } _._ There are three individuals with the following information partitions: 

|Ann|||_a_|_a_||||_b_|||_c_|||_d_|_d_|||_e_|_e_|||_f_||||_g_||||_h_|_h_||
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||||||||||||||||||||||||||||||||||
|Bob|||_a_|||||_b_|||_c_|||_d_||||_e_||||_f_||||_g_||||_h_|||
||||||||||||||||||||||||||||||||||
|Carol|||_a_|||||_b_|||_c_|||_d_||||_e_||||_f_||||_g_||||_h_|||
||||||||||||||||||||||||||||||||||
||||||||||||||||||||||||||||||||||
||||||||||||||||||||||||||||||||||
||||||||||||||||||||||||||||||||||
||||||||||||||||||||||||||||||||||



Consider the event _E = {a,b,c,f,g}_ . Find the following events. 

**(a)** _KAnnE_ (the event that Ann knows _E_ ). **(b)** _KBobE,_ **(c)** _KCarolE,_ 

**(d)** _KCarol KAnnE_ (the event that Carol knows that Ann knows _E_ ), 

**(e)** _KBobKCarol KAnnE,_ **(f)** _KAnn_ ¬ _KBobKCarolE_ (the event that Ann knows that Bob does not know that Carol knows _E_ ). 

274 

GAME THEORY – Giacomo Bonanno 

**Exercise 7.7.** Dan is at the airport. He calls his office and leaves a voice message that says: “My flight was cancelled and I am waiting to see if they can re-route me through Los Angeles or San Francisco. I will call one of you at home tonight at 8:00 sharp to let that person know whether I am in San Francisco or Los Angeles.” Dan’s office staff, consisting of Ann, Barb and Carol, were out for lunch. When they come back they listen to the message together. They leave the office at 5:00 pm and each goes to her home. 

- **(a)** Using information partitions, represent the possible states of knowledge of Ann, Barb and Carol concerning Dan’s whereabouts at 8:15 pm, after Dan’s call (there has been no communication among Ann, Barb and Carol after they left the office). 

- **(b)** Let _E_ be the event that Dan calls either Barb or Carol. What states are in _E_ ? 

- **(c)** For the event _E_ of part (b), find _K AE_ (Ann knows _E_ ), _K BK AE_ (Barb knows that Ann knows _E_ ) and ¬ _KC E_ (Carol does not know _E_ or it is not the case that Carol knows _E_ ). 

- **(d)** For the event _E_ of part (b), find a state _x_ where all of the following are true: (1) at _x_ Ann knows _E_ , (2) at _x_ Barb knows that Ann knows _E_ , (3) at _x_ it is not the case that Carol knows _E_ . 

**Exercise 7.8** .  A set of lights is controlled by two switches, each of which can be in either the Up position or in the Down position. One switch is in room number 1, where Ann is; the other switch is in room number 2, where Bob is. The lights are in room number 3, where Carla is. There are two lights: one red and one green. The red light is on if the two switches are in different positions (one up and the other down: it doesn’t matter which is up and which is down), while the green light is on if the two switches are in the same position (both up or both down). All this is common knowledge among Ann, Bob and Carla. 

- **(a)** Represent the possible states (you need to specify the position of each switch and which light is on). 

- **(b)** Represent the possible states of information of Ann, Bob and Carla by means of information partitions. 

- **(c)** Let _G_ be the event “the green light is on”. Find the events _G_ , _KAG_ (Ann knows _G_ ), _KBG_ (Bob knows _G_ ), _KCG_ (Carla knows _G_ ). 

- **(d)** Let _L_ be the event “either the green light is on or the red light is on”. Find the events _L_ , _KAL_ (Ann knows _L_ ), _KBL_ (Bob knows _L_ ), _KCL_ (Carla knows _L_ ). 

275 

GAME THEORY – Giacomo Bonanno 

## **7.E.3. Exercises for Section 7.3: Common knowledge** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 7.9** .  In Exercise 7.6, 

- **(a)** find the common knowledge partition, 

- **(b)** find the event _CKE_ (that is, the event that _E_ is common knowledge; recall that _E =_ { _a,b,c,f,g_ }) 

- **(c)** Letting _F_ = { _a,b,c,d,e,g_ }, find _CKF_ , that is, the event that _F_ is common knowledge. 

**Exercise 7.10** .  In Exercise 7.7, 

- **(a)** find the common knowledge partition, 

- **(b)** find the event _CKE_ (where _E_ is the event that Dan calls either Barb or Carol). 

**Exercise 7.11** .  In Exercise 7.8, 

- **(a)** find the common knowledge partition, 

- **(b)** find the event _CKG_ (where _G_ is the event “the green light is on”), 

- **(c)** find the event _CKL_ (where _L_ is the event “either the green light is on or the red light is on”). 

**Exercise 7.12** .  The set of states is _W_ = { _a, b, c, d, e, f, g, h_ }. There are four individuals with the following information partitions: 

Individual 1: { { _a, b_ } _,_ { _c_ } _,_ { _d_ } _,_ { _e, f_ } _,_ { _g_ } _,_ { _h_ } } Individual 2: { { _a_ } _,_ { _b, c_ } _,_ { _d , e_ } _,_ { _f_ } _,_ { _g_ } _,_ { _h_ } } Individual 3: { { _a, c_ } _,_ { _b_ } _,_ { _d_ } _,_ { _e_ } _,_ { _g_ } _,_ { _f , h_ } } Individual 4: { { _a_ } _,_ { _b , c_ } _,_ { _d , e_ } _,_ { _f , g_ } _,_ { _h_ } } 

- **(a)** Let _E_ = { _a, c, d, e_ }. Find the following events: _K_ 1 _E,   K_ 2 _E,   K_ 3 _E_ , _K_ 4 _E_ and _K_ 1 _K_ 2 ¬ _K_ 3 _E_ (Recall that ¬  denotes the complement of a set, that is, ¬ _F_ is the set of all states that are _not_ in _F_ ). 

- **(b)** Find the common knowledge partition. 

- **(c)** At what states is event _E_ = { _a, c, d, e_ } common knowledge? 

- **(d)** Let _F_ ={ _a, b, c, d, g, h_ }. Find the event that _F_ is common knowledge, that is, find _CKF_ . 

276 

GAME THEORY – Giacomo Bonanno 

**Exercise 7.13** .  Amy, Beth and Carla are now in Room 1. They are asked to proceed, one at a time, to Room 3 through Room 2. In Room 2 there are two large containers, one with many red hats and the other with many white hats. They have to choose one hat, put it on their head and then go and sit in the chair in Room 3 that has their name on it. 

**==> picture [265 x 87] intentionally omitted <==**

**----- Start of picture text -----**<br>
room 1 room 2 room 3<br>Carla Beth Amy<br>white  red<br>hats hats<br>**----- End of picture text -----**<br>


Amy goes first, then Beth then Carla. The chairs are turned with the back to the door. Thus a person entering Room 3 can see whomever is already seated there, but cannot be seen by them.  Beth and Carla don’t know how many hats there were in each box. 

- **(a)** Use information partitions to represent the possible states of knowledge of Amy, Beth and Carla after they are seated in Room 3. 

- **(b)** Suppose that Amy chose a white hat, Beth a red hat and Carla a white hat. Find the smallest event that is common knowledge among them. Give also a verbal description of this event. 

- **(c)** Repeat Parts (a) and (b) for the modified setting where there is a mirror in Room 3 that allows Amy to see the hat of Carla (but not that of Beth). 

277 

GAME THEORY – Giacomo Bonanno 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

## **Exercise 7.14** . **Challenging Question** . 

Pete and his three daughters Elise, Andrea and Theresa are in the same room. Pete gives a sealed envelope to Elise and tells her (in a loud voice, so that everybody can hear) “in this envelope I put a sum of money; I don’t remember how much I put in it, but I know for sure that it was either $4 or $8 or $12. Now, my dear Elise, go to your room by yourself and open it. Divide the money into two equal amounts, put the two sums in two different envelopes, seal them and give one to Andrea and one to Theresa”. Unbeknownst to her sisters,  Elise likes one of them more than the other and decides to disobey her father: after dividing the sum into two equal parts, she takes $1 from one envelope and puts it in the other envelope. She then gives the envelope with more money to her favorite sister and the envelope with the smaller amount to the other sister. Andrea and Theresa go to their respective rooms and privately open their envelopes, to discover, to their surprise, an odd number of dollars. So they realize that Elise did not follow their father’s instructions. Neither Andrea nor Theresa suspect that Elise kept some money for herself; in fact, it is common knowledge between them that Elise simply rearranged the money, without taking any for herself. Of course, _neither Andrea nor Theresa know in principle how much money Elise took from one envelope_ (although in some cases they might be able to figure it out). Thus it is _not_ common knowledge between Andrea and Theresa that Elise took only $1 from one of the two envelopes. Your answers should reflect this. 

- **(a)** Use states and information partitions to represent the possible states of knowledge of Andrea and Theresa 

- **(b)** Let _E_ be the event that Andrea is Elise’s favorite sister. Find the events _KAE_ (the event that Andrea knows it), _KTE_ (the event that Theresa knows it), _KAKTE_ and _KTKAE_ . 

- **(c)** Find the common knowledge partition. 

- **(d)** Is there a state at which it is common knowledge between Andrea and Theresa that Elise’s favorite sister is Andrea? 

- **(e)** The night before, Pete was looking through his digital crystal ball and saw what Elise was planning to do. However the software was not working properly (the screen kept freezing) and he could not tell whether Elise was trying to favor Andrea or Theresa. He knew he couldn’t stop Elise and wondered how much money he should put in the envelope to make sure that the mistreated sister (whether it be Andrea or Theresa) would not know that she had been mistreated. How much money should he put in the envelope? 

278 

GAME THEORY – Giacomo Bonanno 

## **Appendix 7.S: Solutions to exercises** 

**Exercise 7.1** . **(a)** The answer is that you need to take out three socks. **(b)** Describe a state by the number of socks you have taken out and the color of each sock that you have taken out. 

1 1 **After you have taken out only one sock** : (the information set B W 

captures the fact that you cannot see the color of the sock because it is dark) 

||2<br>B<br>B<br>2<br>B<br>W<br>2<br>W<br>B<br>2<br>W<br>W|
|---|---|
|**After you have taken out two socks:**|2<br>B<br>B<br>2<br>B<br>W<br>2<br>W<br>B<br>2<br>W<br>W|



## **After you have taken out three socks:** 

|3|3|3|3|3|3|3|3|
|---|---|---|---|---|---|---|---|
|B|B|B|B|W|W|W|W|
|B|B|W|W|B|B|W|W|
|B|W|B|W|B|W|B|W|



Now at every state there are (at least) two socks of the same color, thus you know that you have a matching pair, even though you don’t know what state you are in and hence you don’t know the color of the matching pair. An alternative (and equivalent) way to proceed would be to describe the state as a quadruple of numbers as follows: 

**==> picture [159 x 67] intentionally omitted <==**

Clearly, it must always be that _x_ 1 + _x_ 3 = 5 and _x_ 2 + _x_ 4 = 7.  The initial state is _x_ 1 = 5, _x_ 2 = 7, _x_ 3 = _x_ 4 = 0. Taking one sock from the drawer will modify the state as follows: 

279 

## GAME THEORY – Giacomo Bonanno 

**==> picture [128 x 112] intentionally omitted <==**

**----- Start of picture text -----**<br>
5<br>7<br>0<br>0<br>take blue take white sock<br>sock<br>4 5<br>7 6<br>1 0<br>0 1<br>**----- End of picture text -----**<br>


Since it is dark and you don’t know what color sock you took, you cannot distinguish between the two states and we have represented this by enclosing the two states in a dashed rectangle, representing an information set. 

Now taking a second sock will modify the state as follows. 

**==> picture [200 x 134] intentionally omitted <==**

**----- Start of picture text -----**<br>
4 5<br>7 6<br>1 0<br>0 1<br>take blue take  white takeblue take white<br>3 4 5<br>7 6 5<br>2 1 0<br>0 1 2<br>**----- End of picture text -----**<br>


Since you could not distinguish between the two initial states, you cannot now distinguish among the three states that represent all the possibilities. In two of the states you have a matching pair, but you cannot be certain that you have a matching pair because you might be in the middle state where you have one blue sock and one white sock. 

Now taking a third sock will lead to: 

**==> picture [329 x 175] intentionally omitted <==**

**----- Start of picture text -----**<br>
3 4 5<br>7 6 5<br>2 1 0<br>0 1 2<br>take blue take blue<br>take blue take take take<br>  white   white   white<br>2 3 4 5<br>7 6 5 4<br>3 2 1 0<br>0 1 2 3<br>**----- End of picture text -----**<br>


Now you know that you have a matching pair because in every possible state you have at least 2 socks of the same color. Thus the answer is indeed that you need to take out three socks. 

280 

GAME THEORY – Giacomo Bonanno 

## **Exercise 7.2** . 

**==> picture [244 x 156] intentionally omitted <==**

**----- Start of picture text -----**<br>
3 3 3 3 3 3 3 3<br>B B W W B B W W<br>(a)<br>B W B W B W B W<br>B B B B W W W W<br>3 3 3 3 3 3 3 3<br>B B W B W B W W<br>B W B B W W B W<br>(b)   B B B W B W W W<br>you have a blue you have a white<br>matching pair matching pair<br>**----- End of picture text -----**<br>


**Exercise 7.3** . **(a)** No, because the information set containing _a_ is { _a,b,c_ } which is not contained in _E_ = { _a,b,d,k,n_ }. 

- **(b)** No, because the information set containing _c_ is { _a,b,c_ } which is not contained in _E_ = { _a,b,d,k,n_ }. 

- **(c)** Yes, because the information set containing _d_ is { _d_ } which _is_ contained in _E_ = { _a,b,d,k,n_ }. 

- **(d)** No, because the information set containing _h_ is { _e,f,g,h_ } which is not contained in _E_ = { _a,b,d,k,n_ }. 

- **(e)** No, because the information set containing _k_ is { _k,m_ } which is not contained in _E_ = { _a,b,d,k,n_ }. 

- **(f)** _KE_ = { _d,n_ }. 

- **(g) ¬** _KE_ = { _a,b,c,e,f,g,h,k,m_ }. _K_ **¬** _KE_ = { _a,b,c,e,f,g,h,k,m_ } = **¬** _KE_ . 

**Exercise 7.4** . 

**(a)** Describe a state by a triple (( _x_ 1, _y_ 1),( _x_ 2, _y_ 2 ),( _x_ 3, _y_ 3)) where _xi_ is the **label** on box number _i_ ( _i_ = 1,2,3) and _yi_ is the **content** of box number _i_ . Then the set of possible states is 

_z z_ 1 = ((G,B),(B,G),(G or S,S)) , 2 = ((G,B),(B,S),(G or S,G)), 

**==> picture [300 x 15] intentionally omitted <==**

- _z z_ 5 = ((G,S),(B,B),(G or S,G)) , 6 = ((G,S),(B,G),(G or S,B)). 

_z_ Thus, for example, state 4 is one where box number 1 (which is labeled ‘gold’) in fact contains gold coins, box number 2 (which is labeled ‘bronze’) as a matter of fact contains silver coins, and box number 3 (which is labeled ‘gold or silver’) as a matter of fact contains bronze coins. More simply, we could write a state as a triple ( _y_ 1, _y_ 2, _y_ 3) denoting 

281 

GAME THEORY – Giacomo Bonanno 

the content of each box (since we are told what the labels are). In this simpler notation the states are: 

**==> picture [213 x 32] intentionally omitted <==**

- **(b)** _E_ = {(B,G,S), (B,S,G), (S,B,G), (S,G,B)} (recall that the label says “gold”). 

- **(c)** _F_ = {(B,G,S), (B,S,G), (G,S,B), (S,G,B)} (recall that the label says “bronze”). 

- **(d)** _E_ ∩ _F_ = {(B,G,S), (B,S,G), (S,G,B)}. 

- **(e)** Of all the states listed above, only state _z_ 6 is such that **all** the labels are false. Hence Sandokan’s statement reduces the set of states to only one: _z_ 6 = (S,G,B). This is because the label “gold or silver” must be on the 

- chest containing the bronze coins. Hence we are only left with gold and silver. Then silver must be in the chest labeled “gold”. Hence gold must be in the chest labeled “bronze”.  Thus, by looking at the labels you can correctly guess the content without opening any chests: you know that the true state is (S,G,B). So your expected payoff is $1,000 (you are not guessing at random, you are deducing by reasoning). 

## **Exercise 7.5** . 

**Truth:** _KE_ ⊆ _E_ . Consider an arbitrary _w_ ∈ _KE_ . We have to show that _w_ ∈ _E_ . Since 

_w_ ∈ _KE_ , by Definition 7.2 _I_ ( _w_ ) ⊆ _E_ . Since _w_ ∈ _I_ ( _w_ ), it follows that _w_ ∈ _E_ . 

**Consistency:** _KE_ ∩ _K_ ¬ _E_ = ∅. Suppose that _w_ ∈ _KE_ ∩ _K_ ¬ _E_ for some _w_ and some _E_ . Then, by Definition 7.2, _I_ ( _w_ ) ⊆ _E_ (because _w_ ∈ _KE_ ) and _I_ ( _w_ ) ⊆ ¬ _E_ (because _w_ ∈¬ _E_ ) and thus _I_ ( _w_ ) ⊆ _E_ ∩ ¬ _E._ Since _E_ ∩ ¬ _E_ = ∅, this implies that _I_ ( _w_ ) = ∅, which is not true because _w_ ∈ _I_ ( _w_ ). 

**Positive introspection:** _KE_ ⊆ _KKE._ Consider an arbitrary _w_ ∈ _KE_ . We need to show that _w_ ∈ _KKE_ , that is, that _I_ ( _w_ ) ⊆ _KE_ which means that _w_ ′ ∈ _KE_ for every _w_ ′ ∈ _I_ ( _w_ ).  Since _w_ ∈ _KE_ , by Definition 7.2, _I_ ( _w_ ) ⊆ _E_ . Consider an arbitrary _w_ ′ ∈ _I_ ( _w_ ). By definition of partition, _I_ ( _w_ ′) = _I_ ( _w_ ). Thus _I_ ( _w_ ′) ⊆ _E_ , that is, by Definition 7.2, _w_ ′ ∈ _KE._ 

**Negative Introspection:** ¬ _KE_ ⊆ _K_ ¬ _KE_ . Consider an arbitrary _w_ ∈ ¬ _KE_ . We need to show that _w_ ∈ _K_ ¬ _KE_ , that is, that _I_ ( _w_ ) ⊆ ¬ _KE_ . By Definition 7.2, since _I_ ( _w_ ) ⊆ ¬ _KE_ , _I_ ( _w_ ) ∩ ¬ _E_ ≠ ∅. Consider an arbitrary _w_ ′ ∈ _I_ ( _w_ ); then, since (by definition of partition) _I_ ( _w_ ′) = _I_ ( _w_ ), _I_ ( _w_ ′) ∩ ¬ _E_ ≠ ∅ so that _w_ ′ ∈ ¬ _KE_ . Thus we have shown that, for every _w_ ′ ∈ _I_ ( _w_ ), _w_ ′ ∈ ¬ _KE_ , that is, _I_ ( _w_ ) ⊆ ¬ _KE_ which, by Definition 7.2,  yields _w_ ∈ _K_ ¬ _KE._ 

282 

## GAME THEORY – Giacomo Bonanno 

**Monotonicity:** if _E_ ⊆ _F_ , then _KE_ ⊆ _KF_ . Consider an arbitrary _w_ ∈ _KE_ . We need to show that _w_ ∈ _KF_ . Since _w_ ∈ _KE_ , by Definition 7.2, _I_ ( _w_ ) ⊆ _E_ . Hence, since − by hypothesis − _E_ ⊆ _F_ , _I_ ( _w_ ) ⊆ _F_ , that is, by Definition 7.2, _w_ ∈ _KF._ 

**Conjunction:** _KE_ ∩ _KF_ = _K_ ( _E_ ∩ _F_ ). Let _w_ ∈ _KE_ ∩ _KF_ . Then _w_ ∈ _KE_ and _w_ ∈ _KF_ ; by Definition 7.2,  the former implies that _I_ ( _w_ ) ⊆ _E_ and the latter that _I_ ( _w_ ) ⊆ _F_ , so that _I_ ( _w_ ) ⊆ _E_ ∩ _F_ and hence, by Definition 7.2, _w_ ∈ _K_ ( _E_ ∩ _F_ ). Conversely, suppose that _w_ ∈ _K_ ( _E_ ∩ _F_ ). Then, by Definition 7.2, _I_ ( _w_ ) ⊆ _E_ ∩ _F_ and thus _I_ ( _w_ ) ⊆ _E_ and _I_ ( _w_ ) ⊆ _F_ so that, by Definition 7.2, _w_ ∈ _KE_ and _w_ ∈ _KF_ ; hence _w_ ∈ _KE_ ∩ _KF_ . 

**Exercise 7.6** . **(a)** _KAnnE = {a,b,c}_ , **(b)** _KBobE = {a,b,f},_ **(c)** _KCarolE =_ 

## _{b,c,f,g},_ 

- **(d)** _KCarol KAnnE = KCarol{a,b,c} = {b,c},_ **(e)** _KBobKCarol KAnnE = KBob{b,c} =_ ∅ 

- **(f)** _KAnn_ ¬ _KBobKCarolE = KAnn_ ¬ _KBob{b,c,f,g} = KAnn_ ¬ _{f}_ = _KAnn{a,b,c,d,e,g,h} = {a,b,c,d,h}._ 

**Exercise 7.7** . **(a)** We can represent a state as a pair ( _x,y_ ) where _x_ is the city where Dan is (SF for San Francisco or LA for Los Angeles) and _y_ is the person that Dan called ( _A_ for Ann, _B_ for Barb and _C_ for Carol). The information partitions are as follows: 

||||||||||||
|---|---|---|---|---|---|---|---|---|---|---|
|ANN<br>BARB<br>CAROL|(SF,A)<br>(LA,A)|||(LA,A)||(SF,B)||(LA,C)<br>(LA,B)<br>(SF,C)|||
||||||||||||
||(SF,A)<br>(LA,A)|||||(SF,B)||(LA,B)|(LA,C)<br>(SF,C)||
||||||||||||
||||||||||||
||||||||||||
|||||||||(LA,B)|||
||(SF,A)<br>(LA,A)|||||(SF,B)||(LA,B)|||
||||||||||(SF,C)||



- **(b)** _E_ = {(SF,B), (LA,B), (SF,C), (LA,C)}. 

- **(c)** _KAnnE = E_ , _KBarbKAnnE_ = {(SF,B), (LA,B)} and _KCarolE_ = {(SF,C), (LA,C)} so that  ¬ _KCarolE_ = {(SF,A), (LA,A), (SF,B), (LA,B)}. 

283 

GAME THEORY – Giacomo Bonanno 

- **(d)** We want a state _x_ such that _x_ ∈ _K AnnE_ , _x_ ∈ _K BarbK AnnE_ and _x_ ∈¬ _KCarol E_ (that is, _x_ ∉ _KCarol E_ ). There are only two such states: (SF,B) and (LA,B). Thus either _x_ = (SF,B) or _x_ = (LA,B). 

_x_ **Exercise 7.8** . **(a)** We can represent a state as a triple _y_ where _x_ is the position _z_ 

of the switch in room 1 (Up or Down), _y_ is the position of the switch in room 2 and _z_ is the light which is on (Green or Red): 

**==> picture [102 x 40] intentionally omitted <==**

## **(b)** 

**==> picture [155 x 41] intentionally omitted <==**

U U D D Bob U D U D G R R G 

U U D D Carla U D U D G R R G 

**==> picture [286 x 54] intentionally omitted <==**

**(d)** _L_ is the set of all states. Hence _K AL_ = _K BL_ = _KC L_ = _L_ . 

284 

GAME THEORY – Giacomo Bonanno 

**Exercise 7.9** . **(a)** The common knowledge partition is: 

_a b c d e f g h_ 

**(b)** _CKE_ = ∅ (where _E =_ { _a,b,c,f,g_ }). 

**(c)** _CKF_ = { _a,b,c,d_ } (where _F_ = { _a,b,c,d,e,g_ }). 

**Exercise 7.10** . **(a)** The common knowledge partition is: 

(SF,A) (LA,A) (SF,B) (LA,B) (SF,C) (LA,C) 

**(b)** _CKE_ = ∅. 

**Exercise 7.11** . **(a)** The common knowledge partition is: 

|U|U|D|D|
|---|---|---|---|
|U|D|U|D|
|G|R|R|G|



**(b)** _CKG_ = ∅. **(c)** _CKL_ = _L_ . 

**Exercise 7.12** . **(a)** Let _E_ = { _a, c, d, e_ }. Then: _K_ 1 _E_ = { _c, d_ } _,  K_ 2 _E_ = { _a, d, e_ } _, K_ 3 _E_ = { _a, c, d, e_ }, _K_ 4 _E_ = { _a, d, e_ } and _K_ 1 _K_ 2 ¬ _K_ 3 _E_ = { _g , h_ }  [in fact, ¬ _K_ 3 _E_ = { _b, f, g, h_ }, so that _K_ 2 ¬ _K_ 3 _E_ = { _f, g, h_ } and _K_ 1 _K_ 2 ¬ _K_ 3 _E_ = { _g , h_ }]. 

**(b)** The common knowledge partition is { { _a , b , c_ } _,_ { _d, e,  f , g , h_ } } 

**(c)** At no state is event _E_ = { _a, c, d, e_ } common knowledge: _CKE_ = ∅. 

**(d)** _CKF ={a,b,c}_ (where _F_ ={ _a, b, c, d, g, h_ }). 

**Exercise 7.13** . **(a)** Represent the state as a triple of letters, where the top letter denotes the color of Amy’s hat, the second letter the color of Beth’s hat and the bottom letter the color of Carla’s hat. Each of them knows which hat she chose; furthermore, Beth can see Amy’s hat and Carla can see everything. Thus the partitions are as follows. 

285 

GAME THEORY – Giacomo Bonanno 

**==> picture [370 x 217] intentionally omitted <==**

**----- Start of picture text -----**<br>
W W W W R R R R<br>Amy  WW WR RW RR RR RW WR WW<br>W W W W R R R R<br>Beth  W W R R R R W W<br>W R W R R W R W<br>W W W W R R R R<br>Carla  W W R R R R W W<br>W R W R R W R W<br>Common<br>W W W W R R R R<br>knowledge  W W R R R R W W<br>partition  W R W R R W R W<br>**----- End of picture text -----**<br>


**(b)** When the true state is ( _W, R, W_ ), the smallest event that is common knowledge among them is the first information set of the common knowledge partition, that is, the fact that Amy has a white hat. **(c)** In the modified setting the information partitions are as follows: 

**==> picture [371 x 250] intentionally omitted <==**

**----- Start of picture text -----**<br>
W W W W R R R R<br>Amy  W W R R R R W W<br>W R W R R W R W<br>W W W W R R R R<br>Beth  W W R R R R W W<br>W R W R R W R W<br>Carla  W W W W R R R R<br>W W R R R R W W<br>W R W R R W R W<br>Common<br>knowledge  WW WW WR WR RR RR RW RW<br>partition  W R W R R W R W<br>**----- End of picture text -----**<br>


286 

GAME THEORY – Giacomo Bonanno 

The common knowledge partition is the same as before, hence the smallest event that is common knowledge among all three of them is that Amy has a white hat. 

**Exercise 7.14 (Challenging Question)** . **(a)** Describe the state by three numbers  where the top number is the amount of money that Dan put in the envelope, the middle umber is the amount given to Andrea and the bottom number is the amount given to Theresa. As a matter of fact, each sister can only find either $1 or $3 or $5 or $7 in the envelope. Thus the **objectively** possible 

4 4 8 8 12  12      states are: 1 , 3 , 3 , 5 , 5 and 7 . However, besides these there are also     3 1 5 3 7   5  

**==> picture [400 x 42] intentionally omitted <==**

Andrea and Theresa don’t know that Elise only transferred $1 from one envelope to the other). The information partitions are as follows: 

**==> picture [375 x 98] intentionally omitted <==**

**(b)** The event that Andrea is Elise’s favorite sister is 

**==> picture [160 x 40] intentionally omitted <==**

**==> picture [425 x 58] intentionally omitted <==**

287 

GAME THEORY – Giacomo Bonanno 

**(c)** The common knowledge partition is: 

**==> picture [280 x 44] intentionally omitted <==**

- **(d)** At no state. In fact, _CKE_ = ∅. 

- **(e)** Dan should put either $8 or $12 in the envelope. If he were to put $4, then one sister would end up with $1 and know that she was mistreated. In no other case does a mistreated sister know that she got less money than the other. 

288 

GAME THEORY – Giacomo Bonanno 

**==> picture [106 x 119] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>8<br>**----- End of picture text -----**<br>


## Adding Beliefs to Knowledge 

## **8.1 Probabilistic beliefs** 

n information set contains all the states that an individual considers possible, that is, the states that the individual cannot rule out, given A her information. However, of all the states that are possible, the individual might consider some to be more likely than others and might even dismiss some states as “extremely unlikely” or “implausible”. For example, suppose that there are only three students in a class: Ann, Bob and Carla. The professor tells them that in the last exam one of them got 95 points (out of 100), another 78 and the third 54. We can think of a state as a triple ( _a,b,c_ ), where _a_ is Ann’s score, _b_ Bob’s score and _c_ Carla’s score. Then, based on the information given by the professor, Ann must consider all of the following states as possible: (95,78,54), (95,54,78), (78,95,54), (78,54,95), (54,95,78) and (54,78,95). Suppose, however, that in almost all the past exams Ann and Bob always obtained a higher score than Carla and often Ann outperformed Bob.  Then she might consider states (95,78,54) and (78,95,54) much more likely than (78,54,95) and (54,78,95). To represent such judgments of relative likelihood we add to an information set a probability distribution over the states in the information set.[6] The probability distribution expresses the individual’s _beliefs,_ while the information set represents what the individual _knows_ . In this 

> 6 Recall that a probability distribution over a finite set { _x_ 1, _x_ 2,..., _xm_ } is an assignment of a number _[p] i_[ to every element ] _[x] i_[ of the set satisfying two properties: (1) for every ] _[i ]_[∈] {1,2,…, _m_ }, 0 ≤ _[p] i_ ≤ 1 and  (2) _p_ 1 + _p_ 2 + ... + _pm_ = 1. 

289 

GAME THEORY – Giacomo Bonanno 

example, Ann’s beliefs could be as shown in Table 8.1. 

_state_ (95, 78, 54) (95, 54, 78) (78, 95, 54) (54, 95, 78) (78, 54, 95) (54, 78, 95) _probability_ 169 164 162 161 0 0 **Table 8.1** 

According to the beliefs expressed by the probability distribution shown in Table 8.1, Ann considers it very likely that she got the highest score, is willing to dismiss the possibility that Carla received the highest score (she assigns probability 0 to the two states where Carla’s score is 95) and considers it much more likely that she, rather than Bob, received the highest score. 

Let _W_ be a set of states (which we can think of as an information set of an individual). A _probability distribution on W_ is a function _P_ : _W_ → [0,1] such that ∑ _P_ ( _w_ ) = 1.  As usual, we call the subsets of _W_ events. The _probability of event w_ ∈ _W E_ ⊆ _W_ , denoted by _P_ ( _E_ ) , is defined as the sum of the probabilities of the elements of _E_ : _P_ ( _E_ ) = ∑ _P_ ( _w_ ) . For instance, in the example of Table 8.1, the _w_ ∈ _E_ proposition “Ann received the highest score” corresponds to event _E_ = − − {(95,78,54),(95,54,78)} and according to Ann’s beliefs the probability of that event is _P_ ( _E_ ) = _P_ ((95,78,54)) + _P_ ((95,54,78)) = 169 + 164 = 1613 ; on the other hand, event _F_ = {(95,78,54),(78,95,54),(54,95,78)} corresponds to the proposition − − “Bob’s score was higher than Carla’s score” and according to Ann’s beliefs the probability of that event is _P_ ( _F_ ) = _P_ ((95,78,54)) + _P_ ((78,95,54)) + _P_ ((54,95,78)) = 169 + 162 + 161 = 1216 = 34 = 75%. 

**Definition 8.1.** We say that an individual is _certain_ of event _E_ if she attaches probability 1 to _E_ , that is, if _P_ ( _E_ ) = 1 . 

In the above example, Ann is certain of event _G_ = {(95,78,54), (95,54,78), (78,95,54), (54,95,78)}, corresponding to the proposition “Carla did not get the highest score”. 

290 

GAME THEORY – Giacomo Bonanno 

**Remark 8.1.** Note the important difference between knowledge and certainty: if at a state _w_ the individual knows an event _E_ ( _w_ ∈ _KE_ ) then at that state _E_ is 7 indeed true ( _w_ ∈ _E_ ), that is, it is never the case that an individual knows something which is false;  on the other hand, an individual can be certain of something which is false, that is, it is possible that the individual assigns 8 probability 1 to an event _E_ even though the true state is not in _E_ . 

Continuing the example of the exam scores, suppose that Ann has the beliefs shown in Table 8.1 and now the professor makes a new announcement: “I was surprised to see that, unlike past exams, Ann did not get the highest score.” This new announcement by the professor informs the students that the true state is neither (95,78,54) nor (95,54,78). Thus we can view the effect of the new piece of information as shrinking Ann’s information set from {(95,78,54), (95,54,78), (78,95,54), (54,95,78), (78,54,95), (54,78,95)} to {(78,95,54), (54,95,78), (78,54,95), (54,78,95)}. How should Ann revise her beliefs in response to the new information? The answer cannot be that we simply drop states (95,78,54) and (95,54,78) from Table 8.1, because the result would be 

**==> picture [253 x 29] intentionally omitted <==**

which is not a probability distribution, since the probabilities do not add up to 1 (they add up to 163[).  The topic of belief revision is addressed in next section. ] 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 8.E.1 of Appendix 8.E at the end of this chapter. 

> 7 Indeed it was proved in Exercise 7.5  (Chapter 7) that, for every event _E_ , _KE_ ⊆ _E_ . 

> 8 In the above example, if the true state is (78,54,95) then it does not belong to event _G_ , representing the proposition “Carla did not get the highest score” and yet Ann assigns probability 1 to _G_ , that is, she is certain of _G_ . 

291 

GAME THEORY – Giacomo Bonanno 

## **8.2 Conditional probability, belief updating, Bayes’ rule** 

We start by reviewing the notion of conditional probability. 

**Definition 8.2.** Let _W_ be a finite set of states and _P_ : _W_ → [0,1] a probability distribution on _W_ .  Let _w_ ∈ _W_ be a state and _E_ ⊆ _W_ an event such that _P_ ( _E_ ) > 0 .  Then the _probability of w conditional  on E_ (or _given E_ ), denoted by _P_ ( _w_ | _E_ ) , is defined as 

**==> picture [142 x 67] intentionally omitted <==**

For example, let _W_ = { _a_ , _b_ , _c_ , _d_ , _e_ , _f_ , _g_ } and let _P_ be as shown in Table 8.2. 

**==> picture [183 x 30] intentionally omitted <==**

## **Table 8.2** 

Let _E_ = { _a_ , _d_ , _e_ , _g_ }; thus _P_ ( _E_ ) = _P_ ( _a_ ) + _P_ ( _d_ ) + _P_ ( _e_ ) + _P_ ( _g_ ) = 203 + 201 + 0 + 205 = 209 . Then _P_ ( _b_ | _E_ ) = _P_ ( _c_ | _E_ ) = _P_ ( _f_ | _E_ ) = 0 (since each of these states does not belong to _E_ ), _P_ ( _a_ | _E_ ) = 2093 = 93 , _P_ ( _d_ | _E_ ) = 2019 = 19 , _P_ ( _e_ | _E_ ) = 09 = 0 and 20 20 20 5 _P_ ( _g_ | _E_ ) = 209 = 59 . Thus the operation of conditioning on event _E_ yields the 20 _updated (on E)_ probability distribution shown in Table 8.3. 

**==> picture [172 x 31] intentionally omitted <==**

## **Table 8.3** 

292 

GAME THEORY – Giacomo Bonanno 

Philosophers and logicians have argued that, when forming new beliefs in response to new information, the rational way to proceed is to modify the initial probabilities by using the conditional probability rule. Of course, this can only be done if the new information is _not surprising_ , in the sense that it is represented by an event _E_ that, given the initial beliefs, has positive probability ( _P_ ( _E_ ) > 0 ).[9] 

**Definition 8.3.** We use the expression _‘belief updating’_ or ‘ _Bayesian updating’_ to refer to the modification of initial beliefs (expressed by an initial probability distribution _P_ ) obtained by applying the conditional probability rule; this assumes that  the belief change is prompted by the arrival of new information, represented by an event _E_ such that _P_ ( _E_ ) > 0. 

**Definition 8.4.** The conditional probability formula can be extended from states to events as follows. Let _A_ and _B_ be two events, with _P(B)_ > 0. Then the _probability of A conditional on B_ (or given _B_ ), denoted by _P_ ( _A_ | _B_ ) is defined by 

**==> picture [107 x 29] intentionally omitted <==**

It is straightforward to check (the reader should convince himself/herself of this) that an equivalent way of defining _P_ ( _A_ | _B_ ) is as follows: _P_ ( _A_ | _B_ ) = ∑ _P_ ( _w_ | _B_ ) . _w_ ∈∩ _A B_ 

For example, consider again the initial beliefs shown in Table 8.2, which is reproduced below. 

**==> picture [183 x 31] intentionally omitted <==**

As before, let _E_ = { _a_ , _d_ , _e_ , _g_ } and consider the event _D_ = { _a_ , _b_ , _c_ , _f_ , _g_ } . What is the probability of _D_ given _E_ ? First compute the intersection of _D_ and _E_ : _D_ ∩ _E_ = { _a_ , _g_ }; thus _P_ ( _D_ ∩ _E_ ) = _P_ ( _a_ ) + _P_ ( _g_ ) = 203 + 205 = 208 . _P_ ( _E_ ) was computed before: _P_ ( _E_ ) = _P_ ( _a_ ) + _P_ ( _d_ ) + _P_ ( _e_ ) + _P_ ( _g_ ) = 203 + 201 + 0 + 205 = 209 . Thus, using the formula given in Definition 8.4, we obtain 

> 9 When _P_ ( _E_ ) = 0, _P_ ( _w_ | _E_ ) is not well defined because division by zero has no meaning in arithmetics. 

293 

GAME THEORY – Giacomo Bonanno 

_P_ ( _D_ | _E_ ) = _P_ ( _PD_ (∩ _E_ ) _E_ ) = 202089 = 89 ≃ 89% . Thus, before receiving information _E_ , the individual was assigning probability _P_ ( _D_ ) = _P_ ( _a_ ) + _P_ ( _b_ ) + _P_ ( _c_ ) + _P_ ( _f_ ) + _P_ ( _g_ ) = 203 + 0 + 207 + 204 + 205 = 1920 = 95% to event _D_ and, after receiving information _E_ , she updates that probability to 89%. 

According to Definition 8.4, the probability of _A_ conditional on _B_ is given by 

**==> picture [237 x 28] intentionally omitted <==**

Similarly, the probability of _B_ conditional on _A_ is given by _P_ ( _B_ ∩ _A_ ) _P_ ( _B_ | _A_ ) = , which [since _A_ ∩ _B_ = _B_ ∩ _A_ and thus _P_ ( _A_ ) _P_ ( _A_ ∩ _B_ ) = _P_ ( _B_ ∩ _A_ ) ] can be written as 

**==> picture [270 x 13] intentionally omitted <==**

_P_ ( _B_ | _A_ ) _P_ ( _A_ ) From (♣) and (♦) we get that _P_ ( _A_ | _B_ ) = which is known as _P_ ( _B_ ) _Bayes’ rule_ . 

**Definition 8.5.** Let _E_ and _F_ be two events, with _P_ ( _F_ ) > 0 . Then _Bayes’ rule_ says that the probability of _E_ conditional on _F_ is equal to the probability of _F_ conditional on _E_ times the probability of _E,_ divided by the probability of _F_ : 

**==> picture [130 x 29] intentionally omitted <==**

As an example of the application of Bayes’ rule, suppose that you  are a doctor examining a middle-aged man who complains of lower-back pain. You know that 25% of men in your patient’s age group suffer from lower-back pain. There are various causes of lower back pain; one of them is chronic inflammation of the kidneys. This is not a very common disease: it affects only 4% of men in the age group you are considering. Among those who suffer from chronic inflammation of the kidneys, 85% complain of lower-back pain. What is the probability that your patient has chronic inflammation of the kidneys? 

294 

GAME THEORY – Giacomo Bonanno 

Let _I_ denote inflammation of the kidneys and _L_ denote lower-back pain. The information you have is that _P_ ( _I_ ) = 1004 = 4% , _P_ ( _L_ ) = 10025 = 25% and _P_ ( _L_ | _I_ ) = 10085 = 85% . Thus, using Bayes’ rule we get that _P_ ( _I_ | _L_ ) = _P_ ( _LP_ | ( _IL_ ) ) _P_ ( _I_ ) = 10085100251004 = 0.136 = 13.6% . This can also be seen as follows. Suppose there are 2,500 men in your patient’s age group; 4% (= 100) have inflammation of the kidneys and the remaining 96% (= 2,400) don’t: 

||Lower-back<br>pain|No lower-<br>back pain|Total||
|---|---|---|---|---|
|Inflammation|||100||
|No inflammation|||2,400||
||||2,500|Total|



We also know that 25% (= 625) of the population has lower-back pain and the remaining 75% (=1,875) don’t: 

||Lower-back<br>pain|No lower-<br>back pain|Total||
|---|---|---|---|---|
|Inflammation|||100||
|No inflammation|||2,400||
||625|1,875|**2,500**|Total|



Of the 100 people with inflammation of the kidneys, 85% (= 85) suffer from lower-back pain and the remaining 15 don’t: 

||Lower-back<br>pain|No lower-<br>back pain|Total||
|---|---|---|---|---|
|Inflammation|85|15|100||
|No inflammation|||2,400||
||625|1,875|**2,500**|Total|



Thus we can fill in the highlighted cells by taking the differences: 625 −85 = 540 and 1,875 − 15 = 1,860: 

|540 and 1,875−|15 = 1,860:||||
|---|---|---|---|---|
||Lower-back<br>pain|No lower-<br>back pain|Total||
|Inflammation|85|15|100||
|No inflammation|540|1,860|2,400||
||625|1,875|**2,500**|Total|



Thus the fraction of people, _among those who suffer from lower-back pain,_ who have inflammation of the kidneys is 62585 = 0.136 = 13.6% . 

295 

GAME THEORY – Giacomo Bonanno 

So far we have focused on belief _updating_ . The next section deals with belief _revision_ . 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 8.E.2 of Appendix 8.E at the end of this chapter. 

## **8.3 Belief revision** 

[Note: the material of this section will not be needed until Chapter 12. It is presented here for completeness on the topic of beliefs.] 

How should a “rational” individual revise her beliefs when receiving information that is surprising, that is, when informed of an event _E_ to which her initial beliefs assigned zero probability ( _P_ ( _E_ ) = 0 )? The best known theory of “rational” belief revision is the so-called _AGM theory_ , which takes its name from its originators: Carlos Alchourrón (a legal scholar), Peter Gärdenfors (a philosopher) and David Makinson (a computer scientist); their pioneering contribution was published in 1985. Just like the theory of expected utility (Chapter 4), the AGM theory is an axiomatic theory: it provides a list of “rationality” axioms for belief revision and provides representation theorems.[10] Although the AGM theory was developed within the language of propositional logic, it can be restated in terms of a set of states and a collection of possible items of information represented as events. We first introduce the nonprobabilistic version of the theory and then add graded beliefs, that is, probabilities. 

Let _W_ be a finite set of states and E ⊆ 2 _[W]_ a collection of events (subsets of _W_ ) representing possible items of information; we assume that _W_ ∈E  and ∅∉ E . To represent initial beliefs and revised beliefs we introduce a function _f_ : E → 2 _W_ , which we call a belief revision function. 

> 10 We will not list and discuss the axioms here. The interested reader can consult http://plato.stanford.edu/entries/formal-belief/ or, for a discussion which is closer to the approach followed in this section, see Bonanno (2009). 

296 

GAME THEORY – Giacomo Bonanno 

**Definition 8.6.** Let _W_ be a finite set of states and E  a collection of events such _W_ that _W_ ∈E  and ∅∉E . A _belief revision function_ is a function _f_ : E → 2 that satisfies the following properties: for every _E_ ∈E ,  (1) _f_ ( _E_ ) ⊆ _E_ and  (2) _f_ ( _E_ ) ≠∅ . 

The interpretation of a belief revision function is as follows. First of all, _f_ ( _W_ ) represents the initial beliefs, namely the set of states that the individual initially 11 considers possible. Secondly, for every _E_ ∈E , _f_ ( _E_ ) is the set of states that the individual would consider possible if informed that the true state belongs to _E_ ; thus _f_ ( _E_ ) represents the individual’s _revised beliefs_ after receiving 12 information _E_ . 

One of the implications of the AGM axioms for belief revision is the following condition, which is known as _Arrow’s Axiom_ (proposed by the Nobel laureate Ken Arrow in the context of rational choice, rather than rational belief revision): 

**==> picture [309 x 12] intentionally omitted <==**

Arrow’s Axiom says that if information _E_ implies information _F_ ( _E_ ⊆ _F_ ) and there are states in _E_ that would be considered possible upon receiving information _F_ ( _E_ ∩ _f_ ( _F_ ) ≠∅ ), then the states that the individual would consider possible if informed that _E_ are precisely those that belong to both _E_ and _f_ ( _F_ ) ( _f_ ( _E_ ) = _E_ ∩ _f_ ( _F_ ) ). Although necessary for a belief revision policy that satisfies the AGM axioms, Arrow’s Axiom is not sufficient. Before stating the necessary and sufficient condition for rational belief revision, we remind the reader of the notion of a complete and transitive relation on a set _W_ 

- 11 If the initial beliefs were to be expressed probabilistically, by means of a probability distribution _P_ over _W_ , then _f_ ( _W_ ) would be the support of _P_ , that is, the set of states to which _P_ assigns positive probability. Thus _f_ ( _W_ ) would be the smallest event of which the individual would initially be certain: she would initially be certain of any event _F_ such that _f_ ( _W_ ) ⊆ _F_ . 

- 12 If the revised beliefs after receiving information _E_ were to be expressed probabilistically, by means of a probability distribution _PE_ over _W_ , then _f_ ( _E_ ) would be the support of _PE_ , that is, 

the set of states to which _PE_ assigns positive probability. Thus _f_ ( _E_ ) would be the smallest event of which the individual would be certain after having been informed that _E_ : according to her revised beliefs she would be certain of any event _F_ such that _f_ ( _E_ ) ⊆ _F_ . [Note that, since - by assumption - _f_ ( _E_ ) ⊆ _E_ , the individual is assumed to be certain of the information received (e.g. because she trusts the source of the information).] 

297 

GAME THEORY – Giacomo Bonanno 

(Remark 1.1, Chapter 1). In Chapter 1 the relation was denoted by � and was interpreted in terms of preference: _o_ � _o_ ′ was interpreted as “the individual ′ considers outcome _o_ to be at least as good as outcome _o_ ”. In the present context the relation will be denoted by ≾ and the interpretation is in terms of “plausibility”: _w_ ≾ _w_ ′ is to be read as “the individual considers state _w_ to be _at least as plausible_ as state _w_ ′ ” ( _w_ ≺ _w_ ′ means that _w_ is considered to be _more plausible_ than _w_ ′ and _w_ ∼ _w_ ′ means that _w_ is considered to be _just as plausible_ as _w_ ′ ).[13] An alternative reading of _w_ ≾ _w_ ′ is “ _w weakly precedes w_ ′ _in terms of plausibility”._ 

**Definition 8.7.** A _plausibility order_ on a set of states _W_ is a binary relation ≾ on _W_ that is complete (for every two states _w_ 1 and _w_ 2 , either _w_ 1 ≾ _w_ 2 or _w_ 2 ≾ _w_ 1 or both) and _transitive_ (if _w_ 1 ≾ _w_ 2 and _w_ 2 ≾ _w_ 3 then _w_ 1 ≾ _w_ 3 ). We define _w_ ≺ _w_ ′ as “ _w_ ≾ _w_ ′ and _w_ ′ ≾/ _w_ ” and _w_ ∼ _w_ ′ as “ _w_ ≾ _w_ ′ and _w_ ′ ≾ _w_ ”). 

**Theorem 8.1** (Grove, 1988; Bonanno, 2009). Let _W_ be a finite set of states, E  a collection of events (representing possible items of information), with _W_ ∈E and ∅∉E , and _f_ : E → 2 _W_ a belief revision function (Definition 8.6). Then the belief revision policy represented by the function _f_ is compatible with the AGM axioms of belief revision if and only if there exists a plausibility order ≾ on _W_ that _rationalizes f_ in the sense that, for every _E_ ∈E , _f_ ( _E_ ) is the set of ′ ′ most plausible states in _E_ : _f_ ( _E_ ) = { _w_ ∈ _E_ : _w_ ≾ _w_ for every _w_ ∈ _E_ } . 

**Definition 8.8.** A belief revision function _f_ : E → 2 _W_ which is rationalized by a plausibility order is called an _AGM belief revision function_ . 

**Remark 8.2.** An AGM belief revision function satisfies Arrow’s Axiom (the reader is asked to prove this in Exercise 8.6). The converse is not true: it is possible for a belief revision function _f_ : E → 2 _W_ to satisfy Arrow’s Axiom and yet fail to be rationalized by a plausibility order. 

> 13 One reason for the reversal of notation is that, in this context, when representing the order ≾[ numerically, it will be convenient to assign ] _[lower]_[ values to ] _[more]_[ plausible histories. ] Another reason is that it is the standard notation in the extensive literature that deals with AGM belief revision (for a recent survey of this literature the reader is referred to the special issue of the _Journal of Philosophical Logic_ , Vol. 40, Issue 2, April 2011). 

298 

GAME THEORY – Giacomo Bonanno 

Within the context of probabilistic beliefs, let _P_ be the probability distribution on the set of states _W_ that represents the initial beliefs and _PE_ be the probability distribution representing the updated beliefs after receiving not surprising information _E_ (not surprising in the sense that _P_ ( _E_ ) > 0). The _support_ of a probability distribution _P_ , denoted by _Supp_ ( _P_ ), is the set of states to which _P_ assigns positive probability: _Supp_ ( _P_ ) = { _w_ ∈ _W_ : _P_ ( _w_ ) > 0} .  The rule for _updating_ beliefs upon receiving information _E_ (Definition 8.2) implies the following: 

if _E_ ∩ _Supp_ ( _P_ ) ≠∅ (that is, if _P_ ( _E_ ) > 0 ) then _Supp_ ( _PE_ ) = _E_ ∩ _Supp_ ( _P_ ) . 

We call this the _qualitative belief updating rule_ . It is easy to check that the qualitative belief updating rule is implied by Arrow’s Axiom.[14] Thus, by Remark 8.2, an AGM belief revision function has incorporated in it the qualitative belief updating rule. In other words, _belief updating is included in the notion of AGM belief revision_ . A belief revision function, however, goes beyond belief updating because it also encodes new beliefs after receipt of surprising information (that is, after being informed of an event _E_ such that _P_ ( _E_ ) = 0). 

**==> picture [400 x 169] intentionally omitted <==**

> Then _PW_ gives the initial probabilistic beliefs and, for every other _E_ ∈E , _PE_ gives the revised probabilistic beliefs after receiving information _E_ . The 

> 14 For every event _E_ representing a possible item of information, let _PE_ be the probability distribution on _E_ representing the _revised_ beliefs of the individual after receiving information _E_ . Let _P_ be the probability distribution on _W_ representing the individual’s _initial_ beliefs. Define the following belief revision function _f_ : _f_ ( _W_ ) = _Supp_ ( _P_ ) and _f_ ( _E_ ) = _Supp_ ( _PE_ ) . Suppose that _f_ satisfies Arrow’s Axiom. Then, for every event _E_ , if _E_ ∩ _f_ ( _W_ ) ≠∅ [that is, if _E_ ∩ _Supp_ ( _P_ ) ≠∅ ] then _f_ ( _E_ ) = _E_ ∩ _f_ ( _W_ ) [that is, _Supp_ ( _PE_ ) = _E_ ∩ _Supp_ ( _P_ ) ]. 

299 

GAME THEORY – Giacomo Bonanno 

> collection { _PE_ } _E_ ∈E[ of probability distributions on ] _[W]_[ so obtained gives the ] individual’s _probabilistic_ belief revision policy (while the function _f_ : E → 2 _W_ gives the _qualitative_ probabilistic belief revision policy). 

**Definition 8.9.** Let _W_ be a finite set of states and E  a collection of events such that _W_ ∈E  and ∅∉E . A _probabilistic belief revision policy_ is a collection { _PE_ } _E_ ∈E[ of probability distributions on ] _[W]_[ such that, for every ] _[E]_[ ∈][E][ , ] _Supp_ ( _PE_ ) ⊆ _E_ . _PW_ represents the initial beliefs and, for every other _E_ ∈E , _PE_ represents the revised beliefs after receiving information _E_ . The collection { _PE_ } _E_ ∈E[ is called an ] _[AGM][probabilistic belief revision policy]_[ if it ] satisfies the following properties: 

- (1) there exists a plausibility order ≾ on _W_ such that, for every _E_ ∈E , _Supp_ ( _PE_ ) is the set of most plausible states in _E_ , that is, ′ ′ 

- _Supp_ ( _PE_ ) = { _w_ ∈ _E_ : _w_ ≾ _w_ for every _w_ ∈ _E_ } ,[15] and 

- (2) there exists a full-support probability distribution _[P]_ 0[  on ] _[W]_[ such that,  ] for every _E_ ∈E , _PE_ is equal to the probability distribution obtained by conditioning _[P]_ 0[  on ] _Supp_ ( _PE_ ) . 

As we will see in Part IV, belief revision is very important in dynamic (or extensive-form) games. In such games a player may find herself at an information set that, according to her initial beliefs, had zero probability of being reached and thus will have to form new beliefs reflecting the unexpected information. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 8.E.3 of Appendix 8.E at the end of this chapter. 

> 15 _W_ 

> This condition says that if one defines the function _f_ : E → 2 by _f_ ( _E_ ) = _Supp_ ( _PE_ ) then this function _f_ is an AGM belief revision function. 

300 

GAME THEORY – Giacomo Bonanno 

## **8.4 Harsanyi consistency of beliefs or like-mindedness** 

[Note: the material of this section will not be needed until Chapter 13. It is presented here for completeness on the topic of beliefs.] 

We can easily extend the analysis to the case of two or more individuals. We already know how to model interactive knowledge by means of information partitions; the addition of beliefs is a simple step: we merely add, for every individual and for every information set, a probability distribution over the elements of that information set. A two-person example is shown in Figure 8.4 below. 

**==> picture [302 x 109] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 1 1 1 1<br>1: 2 4 4 2 2<br>a b c d e<br>2: 2 1 1 2 1<br>3 3 3 3<br>**----- End of picture text -----**<br>


**Figure 8.4** 

In this example, at every state, the two individuals hold different beliefs. For example, consider event _E_ ={ _b,c_ } and state _a._ Individual 1 attaches probability 1 1 2[ to ] _[E]_[ while Individual 2 attaches probability ] 3[ to ] _[E]_[. Can two “equally ] rational” individuals hold different beliefs? The answer is: of course! In the above example it is not surprising that the two individuals assign different probabilities to the same event _E_ , because they have different information. If the true state is _a,_ then Individual 1’s information is that the true state is either _a_ or _b_ or _c_ , while Individual 2 considers only _a_ and _b_ possible (Individual 2 knows more than Individual 1). Is there a precise way of expressing the fact that two individuals assign different probabilities to an event _precisely because they have different information?_ In the above example we could ask the hypothetical question: if Individual 1 had the same information as Individual 2, would he agree with Individual 2’s assessment that the probability of event _E_ = { _b,c_ } is 13[? This is, of course, a counterfactual question. The answer to this ] counterfactual question is affirmative: imagine giving Individual 1 the information that the true state is either _a_ or _b_ ; then - according to Definition 

301 

GAME THEORY – Giacomo Bonanno 

**==> picture [400 x 34] intentionally omitted <==**

same beliefs as Individual 2. 

We say that two individuals are _like-minded_ if it is the case that they would have the same beliefs if they had the same information. It is not straightforward how to turn this into a precise definition. Consider, again, the example of Figure 8.4 and event _E_ = { _b,c_ }. Above we asked the question “what would Individual 1 believe if he knew _as much as_ Individual 2?”. This is a simple question because we can imagine giving more information to Individual 1 and have him update his beliefs based on that information. However, we could also have asked the question “what would Individual 2 believe if he knew _as little as_ Individual 1?”. In this case we would have to imagine “taking away information” from Individual 2, by increasing his information set from { _a,b_ } to { _a,b,c_ }. This is _not_ the same as asking Individual 2 to update his beliefs based on information { _a,b,c_ }, because updating on something you already know leaves your beliefs unchanged. 

There is a sense in which the beliefs of the two individuals of Figure 8.4 are “in agreement”: for example, they both consider state _a_ twice as likely as state _b_ . One could try to use this condition to define like-mindedness: for every two states _x_ and _y_ , whenever two individuals consider both _x_ and _y_ as possible (given their information) then they agree on the relative likelihood of _x_ versus _y_ . Unfortunately, this condition is too weak. To see this, consider the threeindividual example of Figure 8.5. 

1: _a          b          c_ 2: _a          b          c_ 3: _a          b          c_ 

**Figure 8.5** 

No matter what the true state is, we cannot find two individuals and two states _x_ and _y_ that both individuals consider possible. Thus any beliefs would make 

302 

GAME THEORY – Giacomo Bonanno 

the three individuals like-minded. For example, Individual 1 at his information set { _b,c_ } could assign equal probability to _b_ and _c_ , Individual 2 at her information set { _a,b_ } could assign probability 34[ to ] _[a ]_[and ] 14[ to ] _[b]_[ and Individual ] 1 3 3 at his information set { _a,c_ } could assign probability 4[ to ] _[a ]_[and ] 4[ to ] _[c]_[. But ] then, putting together the beliefs of Individuals 1 and 2 we would have that _a_ is judged to be three times more likely than _c_ (according to Individual 1, _a_ is three times more likely than _b_ and, according to Individual 2, _b_ is just as likely as _c_ ), while Individual 3 has the opposite judgment that _c_ is three times more likely than _a_ . 

In order to give a precise definition of like-mindedness we need to introduce some notation. Let there be _n_ individuals ( _n_ ≥ 2). Let _W_ be a set of states and let[ be the information partition of individual ] _[i]_[  (] _[i]_[∈][{1,…,] _[n]_[}). As usual, if ] _[w ]_[is a ][I] _i_ state, we denote by _[I] i_ ( _[w]_ )[ the element (information set) of the partition ][I] _i_[ that ] contains _w._ Let _Pi_ , _w_ be the beliefs of individual _i_ at state _w_ , that is, _Pi_ , _w_ is a probability distribution over _[I] i_ ( _[w]_ )[. Clearly, we can think of  ] _Pi_ , _w_ as a probability distribution over the entire set of states _W_ satisfying the property ′ that if _w_ ′∉ _Ii_ ( _w_ ) then _Pi_ , _w_[(] _w_ ) = 0 . Note that, for every individual _i_ , there is just one probability distribution over _[I] i_ ( _[w]_ )[ and thus if ] _w_ ′∈ _Ii_ ( _w_ ) then _Pi_ , _w_ ′[=] _Pi_ , _w_ . 

**Definition 8.10.** A probability distribution _P_ over _W_ is called a _common prior_ if, for every individual _i_ and for every state _w_ ,  (1) _P_ ( _Ii_ ( _w_ )) > 0 and  (2) updating _P_ on _[I] i_ ( _[w]_ )[ (see Definition 8.4) yields precisely ] _Pi_ , _w_ , that is, ′ ′ _P_ ( _w_ | _Ii_ ( _w_ )) = _Pi_ , _w_ ( _w_ ) , for every _w_ ′∈ _W_ . When a common prior exists we say that the individuals are _like-minded_ or that 16 the individuals’ beliefs are _Harsanyi consistent_ . 

> 16 John Harsanyi, who in 1994 won the Nobel prize in Economics (together with Reinhardt Selten and John Nash), introduced the theory of games of incomplete information which will be the object of Part V. In that theory the notion of Harsanyi consistency plays a  crucial role. 

303 

GAME THEORY – Giacomo Bonanno 

For instance, in the example of Figure 8.4, reproduced below, a common prior exists and thus the two individuals are like-minded. 

**==> picture [302 x 110] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 1 1 1 1<br>1: 2 4 4 2 2<br>a b c d e<br>2: 2 1 1 2 1<br>3 3 3 3<br>**----- End of picture text -----**<br>


 _a b c d e_  A common prior is  2 1 1 2 2  (the reader should convince  8 8 8 8 8  himself/herself that, indeed, updating this probability distribution on each information set yields the probability distribution written inside that information set). 

How can we determine if a common prior exists? The issue of existence of a common prior can be reduced to the issue of whether a system of equations has a solution. To see this, let us go back to the example of Figure 8.4, reproduced above. A common prior would be a probability distribution  _a b c d e_    that satisfies the following conditions.  _pa pb pc pd pe_  

1. Updating on information set { _a,b,c_ } of Individual 1 we need 

**==> picture [187 x 26] intentionally omitted <==**

Note that from these two the third condition follows, namely 

**==> picture [88 x 27] intentionally omitted <==**

**==> picture [385 x 27] intentionally omitted <==**

**==> picture [201 x 27] intentionally omitted <==**

304 

GAME THEORY – Giacomo Bonanno 

**==> picture [382 x 27] intentionally omitted <==**

**==> picture [200 x 27] intentionally omitted <==**

**==> picture [385 x 26] intentionally omitted <==**

**==> picture [201 x 27] intentionally omitted <==**

= = From the first we get _pb pc_ , from the second _pd pe_ , from the third _pa_ = 2 _pb_ and from the fourth _pd_ = 2 _pc_ . Adding to these three equalities the requirement that _pa_ + _pb_ + _pc_ + _pd_ + _pe_ = 1 , we have a system of five equations  _a b c d e_  in five unknowns, which admits a unique solution, namely  2 1 1 2 2  .  8 8 8 8 8  

It is not always the case that a common prior exists. For instance, if we add to the example of Figure 8.5 the beliefs shown in Figure 8.6, then we get a situation where the individuals’ beliefs are not Harsanyi consistent. 

**==> picture [168 x 31] intentionally omitted <==**

**==> picture [175 x 73] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 1<br>2: a  2        b  2        c<br>3: a   3       b          c  1<br>4 4<br>**----- End of picture text -----**<br>


**Figure 8.6** 

In this case, from the updating conditions of Individuals 1 and 2 one would get that _pa_ = _pb_ and _pb_ = _pc_ , from which it follows that _pa_ = _pc_ ; however, from the updating condition for Individual 3 we get that _pa_ = 3 _pc_ , yielding a contradiction. 

305 

GAME THEORY – Giacomo Bonanno 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 8.E.4 of Appendix 8.E at the end of this chapter. 

## **8.5 Agreeing to disagree** 

Can two rational and like-minded individuals agree to disagree? This question was raised in 1976 by Robert Aumann (who received the Nobel Prize in Economics in 2005, together with Thomas Schelling). 

As remarked above, it is certainly quite possible for two rational individuals to have different beliefs about a particular event, because they might have different information. Let us go back to the example of Figure 8.4, reproduced below in Figure 8.7, together with the common prior (showing that the individuals are like-minded). Suppose that the true state is _a_ and consider what the two individuals believe about event _E_ = { _b,c_ }. Individual 1’s information set is { _a,b,c_ } and, given his beliefs at that information set, he attaches probability 14 + 14 = 12 to _E_ : let us denote this by “at state _a_ , _P_ 1( _E_ ) = 12 ”. Individual 2’s information set is { _a,b_ } and, given her beliefs at that information set, she attaches probability 13[ to ] _[E]_[: let us denote this by “at state ] _[a]_[, ] _P_ 2 ( _E_ ) = 13 ”. Thus the two individuals disagree about the probability of event _E_ . Furthermore, _they know that they disagree_ . To see this, let _P_ 1( _E_ ) = 12 be the event that Individual 1 attaches probability 21[ to ] _[E]_[; then ] _P_ 1( _E_ ) = 12 = { _a, b, c_ }. Similarly, let _P_ 2 ( _E_ ) = 13 be the event that Individual 2 attaches probability 13 to _E_ ; then _P_ 2 ( _E_ ) = 13 = { _a, b, c, d_ }. These are events and thus we can check at what states the two individuals know them. Using Definition 7.3 (Chapter 7), we have that _K_ 1 _P_ 2 ( _E_ ) = 13 = { _a_ , _b_ , _c_ } and _K_ 2 _P_ 1( _E_ ) = 12 = { _a_ , _b_ }. Hence 

**==> picture [312 x 14] intentionally omitted <==**

306 

GAME THEORY – Giacomo Bonanno 

**==> picture [343 x 276] intentionally omitted <==**

**----- Start of picture text -----**<br>
E = {b , c}<br>1<br>P1(E) = 2 P1(E) = 0<br>1 1 1 1 1<br>1: 2 4 4 2 2<br>a b c d e<br>2 1 1 2<br>2: 3 3 3 3 1<br>P2(E) = 13 P2(E) = 13 P2(E) = 0<br>"common<br>2 1 1 2 2<br>prior" 8 8 8 8 8<br>Figure 8.7<br>**----- End of picture text -----**<br>


Thus at state _a_ not only do the individuals disagree, but they know that they disagree. However, their disagreement is not common knowledge. Indeed, _K_ 1 _K_ 2 _P_ 1( _E_ ) = 12 = ∅ and thus _a_ ∉ _K_ 1 _K_ 2 _P_ 1( _E_ ) = 12 = ∅ , that is, at state _a_ it is not the case that Individual 1 knows that Individual 2 knows that Individual 1 assigns probability 21[ to event ] _[E]_[.  As the following theorem states, the opinions ] of two like-minded individuals about an event _E_ cannot be in disagreement and, at the same time, commonly known. 

The following theorem is proved in Appendix 8.A at the end of this chapter. 

**Theorem 8.1** (Agreement Theorem; Aumann, 1976). Let _W_ be a set of states and consider a knowledge-belief structure with two individuals, 1 and 2. Let _E_ be an event and let _p_ , _q_ ∈ [0,1]. Suppose that at some state _w_ it is common knowledge that Individual 1 assigns probability _p_ to _E_ and Individual 2 assigns probability _q_ to _E_ . Then, if the individuals’ beliefs  are Harsanyi consistent (Definition 8.10), _p_ = _q_ . In other words, two like-minded individuals _cannot agree to disagree_ about the probability of an event. Formally, if there exists a common prior and _w_ ∈ _CK_ ( _P_ 1( _E_ ) = _p_ ∩ _P_ 2 ( _E_ ) = _q_ ) then _p_ = _q_ . 

307 

GAME THEORY – Giacomo Bonanno 

Another way to think of this result is to imagine that the two individuals communicate their opinions to each other. Hearing that the other person has a different opinion is in itself a valuable piece of information, which ought to be incorporated (by updating) into one’s beliefs. Thus sequential communication leads to changing beliefs. If, at the end of this process, the beliefs become common knowledge, then they must be identical. We shall illustrate this with an example. 

Imagine two scientists who agree that the laws of Nature are such that the true state of the world must be one of  seven, call them _a, b, c, d, e, f, g._ They also agree on the relative likelihood of these possibilities, which they take to be as shown in Figure 8.8. 

**==> picture [289 x 52] intentionally omitted <==**

**----- Start of picture text -----**<br>
4/32 2/32 8/32 5/32 7/32 2/32 4/32<br>a b c d e f g<br>**----- End of picture text -----**<br>


## **Figure 8.8** 

Experiments can be conducted to learn more. An experiment leads to a partition of the set of states. For example, if the true state is _a_ and you perform an experiment then you might learn that the true state cannot be _d_ or _e_ or _f_ or _g_ but you still would not know which is the true state among the remaining ones. Suppose that the scientists agree that Scientist 1, from now on denoted by S1, will perform experiment 1 and Scientist 2, denoted by S2, will perform experiment 2. They also agree that each experiment would lead to a partition of the set of states as shown in Figure 8.9. 

308 

GAME THEORY – Giacomo Bonanno 

## Experiment 1: 

**==> picture [304 x 56] intentionally omitted <==**

**----- Start of picture text -----**<br>
a b c d e f g<br>**----- End of picture text -----**<br>


## Experiment 2: 

**==> picture [305 x 106] intentionally omitted <==**

**----- Start of picture text -----**<br>
c e f g<br>a b d<br>**----- End of picture text -----**<br>


**Figure 8.9** 

Suppose that the scientists are interested in establishing the truth of a proposition that is represented by the event _E_ = { _a, c, d, e_ } _._ Initially (given the shared probabilistic beliefs shown in Figure 8.8) they agree that the probability that _E_ is true is 75%: 

_P_ ( _E_ ) = _P_ ( _a_ ) + _P_ ( _c_ ) + _P_ ( _d_ ) + _P_ ( _e_ ) = 324 + 328 + 325 + 327 = 3224 = 43 = 75%. 

Before they perform the experiments they also realize that, depending on what the true state is, after the experiment they will have an updated probability of event _E_ conditional on what the experiment has revealed. For example, they agree that if one performs experiment 1 and the true state is _b_ then the experiment will yield the information _F_ = { _a_ , _b_ , _c_ } and _P_ ( _E_ | _F_ ) is given by 

309 

GAME THEORY – Giacomo Bonanno 

**==> picture [351 x 30] intentionally omitted <==**

[Note the interesting fact that sometimes experiments, although they are informative - that is, they reduce one’s state of uncertainty - might actually induce one to become more confident of the truth of something that is false: in this case one would increase one’s subjective probability that _E_ is true from 75% to 86%, although _E_ is actually false if the true state is _b_ , as we hypothesized).] 

We can associate with every cell of each experiment (that is, with every possible state of information yielded by the experiment) a new updated probability of event _E_ , as shown in Figure 8.10. 

**==> picture [287 x 85] intentionally omitted <==**

**----- Start of picture text -----**<br>
Experiment 1:<br>Prob(E) = 12/14 Prob(E) = 12/14 Prob(E) = 0<br>a b c d e f g<br>**----- End of picture text -----**<br>


**==> picture [272 x 149] intentionally omitted <==**

**----- Start of picture text -----**<br>
Experiment 2:<br>Prob(E) =  15/21<br>c e f g<br>a b d<br>Prob(E) = 9/11<br>**----- End of picture text -----**<br>


**Figure 8.10** 

Suppose now that each scientist goes to her laboratory and performs the respective experiment (Scientist 1 experiment 1 and Scientist 2 experiment 2). 

310 

GAME THEORY – Giacomo Bonanno 

**Assume** also **that the true state is** _**f**_ **.** Suppose that the two scientists send each other an e-mail communicating their new subjective estimates of the truth of _E_ . Scientist 1 writes that he now attaches probability 1214[ to ] _[E]_[, while Scientist ] 2 says that she attaches probability 1521[ to ] _[E]_[. So their estimates disagree (not ] surprisingly, since they have performed different experiments and have collected different information). Should they be happy with these estimates? The answer is negative. 

Consider first S1 (Scientist 1). He hears that S2 has a revised probability of 1521 (recall our assumption that the true state is _f_ ). What does he learn from this? He learns that the true state cannot be _d_ (if it had been, then he would have received an e-mail from S2 saying “my new probability is 119[”). S][1][’s new state of ] knowledge and corresponding probabilities after receiving S2’s e-mail are then as shown in Figure 8.11. 

**==> picture [397 x 318] intentionally omitted <==**

**----- Start of picture text -----**<br>
If  g  is the true state,<br>Scientist 1 learns from 2's e-mail:<br>then experiment 1<br>reveals it.<br>Prob(E)  Prob(E)<br>Prob(E) = 4/6 = 1  = 1 Prob(E) = 7/9 Prob(E) = 0 If either  d ,  e  or  f  is the<br>true state then<br>experiment 1 reveals<br>a b c d e f g<br>{ d,e,f }. With  e  or  f   S2’s<br>e-mail is “15/21”, with  d<br>it is “9/11”. Thus with  e<br>or  f  one can narrow<br>true state<br>down to { e,f } while<br>Experiment 2: with  d  one learns that<br>the true state is  d .<br>Prob(E) =  15/21<br>If the true state is  a, b  or<br>c  then experiment 1<br>c e f g reveals { a,b,c }. With  a<br>or  b   S2 sends “9/11”<br>while with  c  she sends<br>a b d “15/21”. Thus the e-<br>mail splits { a,b,c } into<br>Prob(E) = 9/11<br>{ a,b } and { c }.<br>**----- End of picture text -----**<br>


**Figure 8.11** 

311 

## GAME THEORY – Giacomo Bonanno 

Consider now Scientist 2. From S1’s e-mail she learns that S1 has a new updated probability of 1214[. What can she deduce from this? That the true state is ] _[not  g]_ (if it had been _g_ then she would have received an e-mail from S1 saying that her revised probability of _E_ was zero). Thus she can revise her knowledge partition by eliminating _g_ from her information set. A similar reasoning applies to the other states. S2’s new state of knowledge and corresponding probabilities after receiving S1’s e-mail are shown in Figure 8.12. 

**==> picture [387 x 304] intentionally omitted <==**

**----- Start of picture text -----**<br>
Experiment 1: If either  c, e, f  or  g  is<br>the true state then<br>Prob(E) = 12/14 Prob(E) = 12/14 Prob(E) = 0 experiment 2 reveals<br>{ c,e,f,g }. With  c, e  or  f<br>S1’s e-mail is “12/14”,<br>a b c d e f g<br>with  g  it is “0”. Thus<br>with  c, e  or  f   one can<br>narrow down to<br>{ c,e,f } while with  g<br>one learns that the<br>What scientist 2 learns from S1's first e-mail:<br>true state is  g .<br>Prob(E) =  15/17 Prob(E) = 0<br>If the true state is  a, b<br>or  d  then experiment<br>c e f g 2 reveals { a,b,d }. In<br>all three cases S1’s e-<br>mail is “12/14” and<br>a b d therefore nothing is<br>Prob(E) = 9/11 learned.<br>**----- End of picture text -----**<br>


**Figure 8.12** 

Thus the new situation after the first exchange of e-mails is as shown in Figure 8.13 below. 

312 

GAME THEORY – Giacomo Bonanno 

## Scientist 1: 

**==> picture [332 x 309] intentionally omitted <==**

**----- Start of picture text -----**<br>
Prob(E)  Prob(E)<br>Prob(E) = 4/6 = 1  = 1 Prob(E) = 7/9 Prob(E) = 0<br>a b c d e f g<br>true state<br>Scientist 2:<br>Prob(E) =  15/17 Prob(E) = 0<br>c e f g<br>a b d<br>Prob(E) = 9/11<br>**----- End of picture text -----**<br>


**Figure 8.13** 

Now there is a second round of e-mails. S1 communicates “in light of your e- mail, my new _P_ ( _E_ ) is 7/9”, while S2 writes “after your e-mail I changed my _P_ ( _E_ ) to 15/17”. While S1 learns nothing new from S2’s second e-mail, S2 learns that the true state cannot be _c_ (the second e-mail would have been “ _P_ ( _E_ ) = 1” if _c_ had been the true state; in the hypothetical case where S2’s revised information was { _a,b,d_ } then after S1’s second e-mail it would split into { _a,b_ } and { _d_ }). Thus the new situation is a shown in Figure 8.14. 

313 

GAME THEORY – Giacomo Bonanno 

## Scientist 1: 

**==> picture [305 x 273] intentionally omitted <==**

**----- Start of picture text -----**<br>
Prob(E)  Prob(E)<br>Prob(E) = 4/6 = 1  = 1 Prob(E) = 7/9 Prob(E) = 0<br>a b c d e f g<br>PI<br>true state<br>Scientist 2:<br>Prob(E)  Prob(E)<br>Prob(E) = 4/6 = 1  = 1 Prob(E) = 7/9 Prob(E) = 0<br>a b c d e f g<br>CS ala<br>Figure 8.14<br>**----- End of picture text -----**<br>


Now they have reached complete agreement: _P_ ( _E_ ) = 79[. Further exchanges do ] not convey any new information. Indeed it has become common knowledge (at state _f_ ) that both scientists estimate the probability of event _E_ to be 79[ = 78%   ] (before the experiments the probability of _E_ was judged to be 3224[ = 75%;  note, ] again, that with the experiments and the exchange of information they have gone farther from the truth than at the beginning!). 

Notice that before the last step it was never common knowledge between the two what probability each scientist attached to _E_ . When one scientist announced his subjective estimate, the other scientist found that announcement informative and revised her own estimate accordingly. After the exchange of two e-mails, the further announcement by one scientist of his/her estimate of the probability of _E_ would not make the other scientist change his/her own estimate: the announcement would reveal nothing new. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 8.E.5 of Appendix 8.E at the end of this chapter. 

314 

GAME THEORY – Giacomo Bonanno 

## **Appendix 8.A: Proof of the Agreement Theorem** 

First we prove the following. 

**Lemma.** Let _W_ be a finite set of states, _P_ a probability distribution on _W_ and _E,F_ ⊆ _W_ two events. Let { _F_ 1, ..., _Fm_ } be a partition of _F_ (thus _F_ = _F_ 1 ∪ ... ∪ _Fm_ and any two _Fj_ and _Fk_ with _j_ ≠ _k_ are non-empty and disjoint). Suppose that _P_ ( _E_ |F _j_ ) = _q_ for all _j_ = 1, ..., _m_ .  Then _P_ ( _E_ | _F_ ) = _q_ . 

_Proof._ By definition of conditional probability, _P_ ( _E_ | _Fj_ ) = _P_ ( _PE_ (∩ _FjF_ ) _j_ ) . Hence, since _P_ ( _E_ |F _j_ ) = _q_ , we have that _P_ ( _E_ ∩ _Fj_ ) = _q P_ ( _Fj_ ) . Adding over _j_ , the lefthand side becomes _P_ ( _E_ ∩ _F_ ) [because _E_ ∩ _F_ = ( _E_ ∩ _F_ 1) ∪ … ∪  ( _E_ ∩ _Fm_ ) and for any _j_ and _k_ with _j_ ≠ _k,_ ( _E_ ∩ _Fj_ ) ∩ ( _E_ ∩ _Fk_ )= ∅, so that _P_ ( _E_ ∩ _F_ ) = _P_ ( _E_ ∩ _F_ 1) + … + _P_ ( _E_ ∩ _Fm_ )] and the right-hand side becomes _qP_ ( _F_ ). Hence _P_ ( _E_ ∩ _F_ ) _q P_ ( _F_ ) _P_ ( _E_ | _F_ ) = = = _q_ . _P_ ( _F_ ) _P_ ( _F_ ) 

**Proof of Theorem 8.1** _._ Suppose that _CK_ ( _P_ 1( _E_ ) = _p_ ∩ _P_ 2 ( _E_ ) = _q_ ) ≠∅ . Let _P_ be a common prior. Select an arbitrary _w_ ∈ _CK_ ( _P_ 1( _E_ ) = _p_ ∩ _P_ 2 ( _E_ ) = _q_ ) and let _I_ CK( _w_ ) be the cell of the common knowledge partition containing _w_ . Consider Individual 1. _I_ CK( _w_ ) is equal to the union of a collection of cells (information sets) of 1’s information partition. On each such cell 1’s conditional probability of _E_ , using the common prior _P,_ is _p_ . Hence, by the above lemma, _P_ ( _E_ | _I_ CK( _w_ )) = _p_ . A similar reasoning for Individual 2  leads to _P_ ( _E_ | _I_ CK( _w_ )) = _q_ .  Hence _p_ = _q_ . � 

315 

GAME THEORY – Giacomo Bonanno 

## **Appendix 8.E: Exercises** 

## **8.E.1. Exercises for Section 8.1: Probabilistic beliefs** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 8.1** . Let the set of states be _W_ = { _a_ , _b_ , _c_ , _d_ , _e_ , _f_ , _g_ , _h_ , _i_ }. Amy’s initial beliefs are given by the following probability distribution: 

**==> picture [221 x 31] intentionally omitted <==**

**(a)** Let _E_ = { _a_ , _f_ , _g_ , _h_ , _i_ } . What is the probability of _E_ ? 

**(b)** Find all the events that Amy is certain of. 

**Exercise 8.2** . Let _W_ be a finite set of states and let _A_ and _B_ be two events. Recall that _A_ ∪ _B_ is the union of _A_ and _B_ , that is, the set of states that belong to either _A_ or _B_ (or both) and _A_ ∩ _B_ is the intersection of _A_ and _B_ , that is, the set of states that belong to both _A_ and _B_ . Explain why _P_ ( _A_ ∪ _B_ ) = _P_ ( _A_ ) + _P_ ( _B_ ) − _P_ ( _A_ ∩ _B_ ) . 

## **8.E.2. Exercises for Section 8.2: Conditional probability, belief updating, Bayes’ rule** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 8.3** .  In a remote rural clinic with limited resources, a patient arrives complaining of low-abdomen pain. Based on all the information available, the doctor thinks that there are only four possible causes: a bacterial infection ( _b_ ), a viral infection ( _v_ ), cancer ( _c_ ), internal bleeding ( _i_ ). Of the four, only the bacterial infection and internal bleeding are treatable at the clinic. In the past the doctor has seen 600 similar cases and they eventually turned out to be as follows: 

316 

GAME THEORY – Giacomo Bonanno 

|Bacterial infection<br>_b_|Viral infection<br>_v_|Cancer<br>_c_|Internal<br>bleeding_i_|
|---|---|---|---|
|140|110|90|260|



Her probabilistic estimates are based on those past cases. 

- **(a)** What is the probability that the patient has a treatable disease? 

There are two possible ways of gathering more information: a blood test and an ultrasound. A positive blood test will reveal that there is an infection, however it could be either a bacterial or a viral infection; a negative blood test rules out an infection (either bacterial or viral) and thus leaves cancer and internal bleeding as the only possibilities. The ultrasound, on the other hand, will reveal if there is internal bleeding. 

- **(b)** Suppose that the patient gets an ultrasound and it turns out that there is no internal bleeding. What is the probability that he does **not** have a treatable disease? What is the probability that he has cancer? 

- **(c)** If instead of getting the ultrasound he had taken the blood test and it had been positive, what would have been the probability that he had a treatable disease? 

- **(d)** Now let us go back to the hypothesis that the patient only gets the ultrasound and it turns out that there is no internal bleeding. He then asks the doctor: “if I were to take the blood test too, how likely is it that it would be positive?”. What should the doctor’s answer be? 

- **(e)** Finally, suppose that the patient gets both the ultrasound and the blood test and the ultrasound reveals that there is no internal bleeding, while the blood test is positive. How likely is it that he has a treatable disease? 

317 

GAME THEORY – Giacomo Bonanno 

**Exercise 8.4** . _A_ and _B_ are two events such that _P_ ( _A_ ) = 0.2 , _P_ ( _B_ ) = 0.5 and _P_ ( _B_ | _A_ ) = 0.1 .  Calculate _P_ ( _A_ | _B_ ) using Bayes’ rule. 

**Exercise 8.5** . A lab technician was asked to mark some specimens with two letters, one from the set {A, B, C} and the other from the set {E,F,G}. For example, a specimen could be labeled as AE or BG, etc. He had a **total of 220 specimens** . He has to file a report to his boss, consisting of the following table. 

|a report to his|boss, consisti|
|---|---|
|LABEL|number|
|AE||
|AF||
|AG||
|BE||
|BF||
|BG||
|CE||
|CF||
|CG||



Unfortunately, he does not remember all the figures. He had written some notes to himself, which are reproduced below. Help him fill in the above table with the help of his notes and the conditional probability formula. Here are the technician’s notes: 

- **(a)** Of all the ones that he marked with an E, one fifth were also marked with an A and one fifth were marked with a B. 

- **(b)** He marked 36 specimens with the label CE. 

- **(c)** Of all the specimens that he marked with a C, 1233[ were marked with a G. ] 

- **(d)** Of all the specimens, 5523[  were marked with a C. ] 

- **(e)** The number of specimens marked BG was twice the number of specimens marked BE. 

- **(f)** Of all the specimens marked with an A, 3 

   - 203[ were marked  with an E. ] 

- **(g)** Of all the specimens marked with an A, one tenth were marked  with a G. 

318 

GAME THEORY – Giacomo Bonanno 

## **8.E.3. Exercises for Section 8.3: Belief revision** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 8.6** .  Prove that an AGM belief revision function satisfies Arrow’s Axiom (Remark 8.2). 

**Exercise 8.7** . Let _W_ = { _a,b,c,d,e,g,h,k,m_ } and let ≾ be the following plausibility order on _W_ (we use the convention that if the row to which state _w_ belongs is above the row to which state _w_ ′ belongs then _w_ ≺ _w_ ′ , and if _w_ and _w_ ′ belong to the same row then _w_ ∼ _w_ ′ ). 

**==> picture [109 x 64] intentionally omitted <==**

least plausible _a_ 

Let E�= {{ _a_ , _e_ },{ _d_ , _e_ , _k_ , _m_ },{ _b_ , _d_ , _e_ , _k_ }, _W_ } . Find the belief revision function _f_ : E�→ 2 _[W]_ that is rationalized by ≾. 

**Exercise 8.8** . As in Exercise 8.7, let _W_ = { _a,b,c,d,e,g,h,k,m_ } and     E�= { _a_ , _e_ },{ _d_ , _e_ , _k_ , _m_ },{ _b_ , _d_ , _e_ , _k_ }, _W_  . Using the plausibility order of Exercise � ����������  _E F G_  

> 8.7, find a collection of probability distributions { _PE_ , _PF_ , _PG_ , _PW_ } that provides an AGM probabilistic belief revision policy (Definition 8.9). [There are many: find one.] 

319 

GAME THEORY – Giacomo Bonanno 

## **8.E.4. Exercises for Section 8.4: Harsanyi consistency of beliefs** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 8.9** . Consider the following knowledge-belief structure: 

**==> picture [388 x 92] intentionally omitted <==**

**----- Start of picture text -----**<br>
Player 1: a 1/3 b 2/3 c 1/3 d 2/3<br>Player 2: a 1/3 b 1/3 c 2/3 d 2/3<br>**----- End of picture text -----**<br>


Are the individuals’ beliefs Harsanyi consistent? 

**Exercise 8.10** . Consider the following knowledge-belief structure: 

**==> picture [256 x 31] intentionally omitted <==**

**==> picture [253 x 74] intentionally omitted <==**

1 **(a)** Show that if _p_ = 13 then the beliefs are Harsanyi consistent. 

**(b)** Show that if _p_ ≠ 131 then the beliefs are _not_ Harsanyi consistent. 

320 

GAME THEORY – Giacomo Bonanno 

## **8.E.5. Exercises for Section 8.5: Agreeing to disagree** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 8.11** . Consider the following knowledge-belief structure: 

**==> picture [309 x 108] intentionally omitted <==**

**----- Start of picture text -----**<br>
1: a  23        b  13        c  16        d 62        e  36        f   13         g 23<br>2: a  24        b  23        c  13        d  14        e 73         f  14         g 74<br>**----- End of picture text -----**<br>


- **(a)** Find the common knowledge partition. 

- **(b)** Find a common prior. 

- **(c)** Let _E_ = { _b,d,f_ }. **(c.1)** Is the probability that Individual 1 assigns to _E_ common knowledge? **(c.2)** Is the probability that Individual 2 assigns to _E_ common knowledge? 

- **(d)** Let _E_ = { _b,d,f_ }. **(d.1)** At state _b_ does Individual 1 know what probability Individual 2 assigns to _E_ ? **(d.2)** At state _c_ does Individual 1 know what probability Individual 2 assigns to _E_ ? **(d.3)** At state _f_ does Individual 1 know what probability Individual 2 assigns to _E_ ? 

321 

GAME THEORY – Giacomo Bonanno 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

## **Exercise 8.12** . **Challenging Question** . 

[This is known as the Monty Hall problem.] 

You are a contestant in a show. You are shown three doors, numbered 1, 2 and 3. Behind one of them is a new car, which will be yours if you choose to open that door. The door behind which the car was placed was chosen randomly with equal probability (a die was thrown, if it came up 1 or 2 then the car was placed behind door 1, if it came up 3 or 4 then the car was placed behind door 2 and if it came up 5 or 6 then the car was placed behind door 3).  You have to choose one door. Suppose that you have chosen door number 1. **Before the door is opened** the show host tells you that he knows where the car is and, to help you, he will open _one of the other two doors_ , making sure that he opens a door behind which there is no car; if there are two such doors, then he will choose randomly with equal probability. Afterwards he will give you a chance to change your mind and switch to the other closed, **but you will have to pay $50 if you decide to switch** . Suppose that (initially you chose door 1 and) the host opens door 3 to show you that the car is not there. Should you switch from door 1 to door 2? [Assume that, if switching increases the probability of getting the car, then you find it worthwhile to pay $50 to switch.] 

## Let us approach this problem in two different ways. 

- **(a)** Method 1. Draw (part of) an extensive form with imperfect information where Nature moves first and chooses where the car is, then you choose one door and then the host chooses which door to open (of course, the host’s choice is made according to the rules specified above). Reasoning about the information set you are in after you have pointed to door 1 and the host has opened door 3, determine if you should switch from door 1 to door 2. 

- **(b)** Method 2. Let _Dn_ denote the event that the car is behind door _n_ ∈{1,2,3}. Let _On_ denote the event that the host opens door _n_ . The prior probabilities are _P_ ( _D_ 1) = _P_ ( _D_ 2 ) = _P_ ( _D_ 3 ) = 13 . Compute _P_ ( _D_ 1 | _O_ 3) using Bayes’ rule (if _P_ ( _D_ 1 | _O_ 3) = 21[ then you should not switch, since there is a cost in ] switching). 

322 

GAME THEORY – Giacomo Bonanno 

## **Appendix 8.S: Solutions to exercises** 

**Exercise 8.1** .   The probability distribution is 

**==> picture [395 x 71] intentionally omitted <==**

- **(b)** Amy is certain of all events that have probability 1, namely { _a_ , _c_ , _d_ , _e_ , _f_ , _g_ , _h_ } , { _a_ , _b_ , _c_ , _d_ , _e_ , _f_ , _g_ , _h_ } , { _a_ , _c_ , _d_ , _e_ , _f_ , _g_ , _h_ , _i_ } and { _a_ , _b_ , _c_ , _d_ , _e_ , _f_ , _g_ , _h_ , _i_ } . 

**Exercise 8.2** . Since _P_ ( _A_ ) = ∑ _P_ ( _w_ ) and _P_ ( _B_ ) = ∑ _P_ ( _w_ ) , when adding _P_ ( _A_ ) to _w_ ∈ _A w_ ∈ _B_ 

_P_ ( _B_ ) the elements that belong to both _A_ and _B_ (that is, the elements of _A_ ∩ _B_ ) are added twice and thus we need to subtract _P_ ( _w_ ) from _P_ ( _A_ ) + _P_ ( _B_ ) in _w_ ∈∩[∑] _A B_ order to get _P_ ( _w_ ) , which is equal to _P_ ( _A_ ∪ _B_ ) . _w_ ∈∪[∑] _A B_ 

**Exercise 8.3** .  The probabilities are as follows: 

|_b_|_v_|_c_|_i_|
|---|---|---|---|
|140<br>7<br>600<br>30<br>=|110<br>11<br>600<br>60<br>=|90<br>3<br>600<br>20<br>=|260<br>13<br>600<br>30<br>=|



**(a)** The event that the patient has a treatable disease is { _b_ , _i_ }. _P_ ({ _b_ , _i_ }) = _P_ ( _b_ ) + _P_ ( _i_ ) = 307 + 1330 = 32 . 

- **(b)** A negative result of the ultrasound is represented by the event { _b_ , _v_ , _c_ }. A non-treatable disease is the event { _v_ , _c_ }. Thus 

**==> picture [344 x 77] intentionally omitted <==**

323 

GAME THEORY – Giacomo Bonanno 

- **(c)** A positive blood test is represented by the event { _b_ , _v_ }. A treatable disease is the event { _b_ , _i_ }. Thus 

**==> picture [363 x 76] intentionally omitted <==**

- **(e)** The information is { _b_ , _v_ }∩{ _b_ , _v_ , _c_ } = { _b_ , _v_ } . Thus we want _P_ ({ _b_ , _i_ }|{ _b_ , _v_ }) which was calculated in Part (c) as 1425[. ] 

**==> picture [288 x 29] intentionally omitted <==**

**Exercise 8.5** .  Let P(xy) be the fraction of the total number of specimens that were marked xy and P(x|y) be the number of specimens marked with an x as a fraction of the specimens that were marked with a y (this is like a conditional probability). This is how we can re-write the information contained in the technician’s notes: 

- **(a)** P(A|E) = P(B|E) = 15[. It follows that the remaining three fifths were ] marked with a _C_ , that is, P( _C_ | _E_ ) = 35[. ] 

**(b)** The number of CEs is 36.  Thus P(CE) = 22036[.  Thus  ] _P_ ( _C_ | _E_ ) = _PP_ (( _CEE_ )) . 36 Using (a) we get 35 = _P_ 220( _E_ ) , that is, P(E) = 22036 53 = 113 . Hence the number of specimens marked with an E is 113[220] = 60. Furthermore, _P_ ( _A_ | _E_ ) = _PP_ (( _AEE_ )) . Thus, using (a), 15 = _P_ ( 11 _AE_ 3 ) , that is, P(AE) = 553[. Thus ] the number of specimens marked AE is 553[220][ = 12. The calculation for ] P(B|E) is identical; thus  the number of specimens marked BE is also 12. Thus, so far, we have: 

324 

GAME THEORY – Giacomo Bonanno 

|LABEL|number|
|---|---|
|AE|12|
|AF||
|AG||
|BE|12|
|BF||
|BG||
|CE|36|
|CF||
|CG||



**(c)** _P_ ( _G_ | _C_ ) = 1223 . Thus _P_ ( _G_ | _C_ ) = _PP_ ( _CG_ ( _C_ )) , that is, 1223 = _PP_ ( _CG_ ( _C_ )) . 

23 12 = _P_ ( _CG_ ) 12 **(d)** P(C) = 55[. Thus, using (c) we get ] 23 23 , that is, P(CG) = 55[. Hence ] 55 the number of specimens marked CG is 1255[220] = 48. Since P(C) = 5523[, the ] total number of specimens marked with a C is 5523[220 = 92. Since 36 were ] marked CE and 48 were marked CG, it follows that the number of specimens marked CF is 92 −48 −36 = 8. Thus, so far, we have: 

|LABEL|number|
|---|---|
|AE|12|
|AF||
|AG||
|BE|12|
|BF||
|BG||
|CE|36|
|CF|8|
|CG<br>48||



- **(e)** The number of BGs is twice the number of BEs. Since the latter is 12, the number of BGs is 24. 

325 

GAME THEORY – Giacomo Bonanno 

**==> picture [400 x 28] intentionally omitted <==**

3 that 203 = _P_ (55 _A_ ) . Hence _P_ ( _A_ ) = 553 203 = 114 .  Thus the number of specimens marked with an A is 114[220] = 80 . Since P(A) = 114[ and (from (d)) P(C) = ] 5523[, ] − 4[−] 23 12 it follows that P(B) = 1 11 55[ = ] 55[. Thus the number of specimens ] marked with a B is 1255[220 = 48. Of these, 12 were marked BE and 24 were ] marked BG. Thus the number of specimens marked BF is 48 −12 −24 = 12. Thus, so far, we have: 

|LABEL|number|
|---|---|
|AE|12|
|AF||
|AG||
|BE|12|
|BF|12|
|BG|24|
|CE|36|
|CF|8|
|CG<br>48||



**(g)** P(G|A) = 101[. ] _P_ ( _G_ | _A_ ) = _PP_ (( _AGA_ )) . From (f) we have that P(A) = 114[. Thus ] 1 = _P_ ( _AG_ ) 1 4 = 4 10 4 . Thus P(AG) = 10 ( 11) 110 .  Thus the number of specimens 11 marked AG is 1104[220] = 8 . Since the number marked with an A is 114[220] = 80 and those marked AE are 12 and those marked AG are 8, we get that the number of specimens marked AF is 80 −12 −8 = 60. Thus we have completed the table: 

326 

GAME THEORY – Giacomo Bonanno 

|LABEL|number|
|---|---|
|AE|12|
|AF|60|
|AG|8|
|BE|12|
|BF|12|
|BG|24|
|CE|36|
|CF|8|
|CG<br>48||



**Exercise 8.6** .  Let _f_ : E → 2 _W_ be an AGM belief revision function. Let _E_ , _F_ ∈E be such that _E_ ⊆ _F_ and _E_ ∩ _f_ ( _F_ ) ≠∅ . We need to show that _f_ ( _E_ ) = _E_ ∩ _f_ ( _F_ ) . By definition of AGM belief revision function, ′ ′ _f_ ( _F_ ) = { _w_ ∈ _F_ : _w_ ≾ _w_ for every _w_ ∈ _F_ } (1) 

and 

**==> picture [301 x 16] intentionally omitted <==**

Choose an arbitrary _w_ ∈ _E_ ∩ _f_ ( _F_ ) . Then, by (1) and the fact that _E_ ⊆ _F_ , _w_ ≾ _w_ ′ for every _w_ ′∈ _E_ and thus, by (2), _w_ ∈ _f_ ( _E_ ) . Hence _E_ ∩ _f_ ( _F_ ) ⊆ _f_ ( _E_ ) . Conversely, choose an arbitrary _w_ 1 ∈ _f_ ( _E_ ) . Then, since _f_ ( _E_ ) ⊆ _E_ , _w_ 1 ∈ _E_ . We want to show that _w_ 1 ∈ _f_ ( _F_ ) [so that _w_ 1 ∈ _E_ ∩ _f_ ( _F_ ) and, therefore, _f_ ( _E_ ) ⊆ _E_ ∩ _f_ ( _F_ ) ]. Suppose not. Then, by (1), there exists a _w_ 2 ∈ _F_ such that _w_ 2 ≺ _w_ 1 . Select a _w_ 3 ∈ _E_ ∩ _f_ ( _F_ ) (recall that, by hypothesis, _E_ ∩ _f_ ( _F_ ) ≠∅ ). Then, by (1) (since _w_ 2, _w_ 3 ∈ _f_ ( _F_ ) ), _w_ 3 ≾ _w_ 2 , from which it follows (by transitivity of ≾ and the fact that _w_ 2 ≺ _w_ 1 ) that _w_ 3 ≺ _w_ 1 . But then, since _w_ 3 ∈ _E_ , it is not true that _w_ 1 ≾ _w_ ′ for every _w_ ′∈ _E_ , contradicting - by (2) - the hypothesis that _w_ 1 ∈ _f_ ( _E_ ) . 

327 

GAME THEORY – Giacomo Bonanno 

**Exercise 8.7** . We have that E�= {{ _a_ , _e_ },{ _d_ , _e_ , _k_ , _m_ },{ _b_ , _d_ , _e_ , _k_ }, _W_ } and the plausibility order is 

**==> picture [100 x 57] intentionally omitted <==**

least plausible _a_ 

The belief revision function rationalized by this plausibility order is given by _f_ ({ _a_ , _e_ }) = { _e_ }, _f_ ({ _d_ , _e_ , _k_ , _m_ }) = { _k_ , _m_ }, _f_ ({ _b_ , _d_ , _e_ , _k_ }) = { _b_ } and _f_ ( _W_ ) = { _b_ , _g_ } . 

**Exercise 8.8** .  From Exercise 8.7 we get that { _PE_ , _PF_ , _PG_ , _PW_ } must be such that _Supp_ ( _PE_ ) = { _e_ } , _Supp_ ( _PF_ ) = { _k_ , _m_ }, _Supp_ ( _PG_ ) = { _b_ } and _Supp_ ( _PW_ ) = { _b_ , _g_ }. For every full support probability distribution _[P]_ 0[  on ] _[W]_[, there is a corresponding ] collection { _PE_ , _PF_ , _PG_ , _PW_ } . For example, if _[P]_ 0[  is the uniform distribution on ] _[W]_ (that assigns probability 19[ to every state) then the corresponding ] { _PE_ , _PF_ , _PG_ , _PW_ } is given by: state _a b c d e g h k m PE_ 1 0 0 0 0 0 0 0 0 _PF_ 0 0 0 0 0 0 0 12 12 _P_ 0 1 0 0 0 0 0 0 0 _G P_ 0 1 0 0 0 1 0 0 0 _W_ 2 2 

If _[P]_ 0[  is the following probability distribution ] 

**==> picture [207 x 31] intentionally omitted <==**

> then the corresponding { _PE_ , _PF_ , _PG_ , _PW_ } is given by: _PE_ and _PG_ the same as above, and _PF_ and _PW_ as follows: 

**==> picture [184 x 49] intentionally omitted <==**

328 

GAME THEORY – Giacomo Bonanno 

**==> picture [77 x 34] intentionally omitted <==**

**Exercise 8.9** .  Yes. The following is a common prior: 

**Exercise 8.10** . **(a)** Assume that _p_ = 131 (so that 1− _p_ = 1213 ). From the updating conditions for Individual 1 we get _pb_ = 2 _pa_ and _pe_ = _p f_ ;  from the updating conditions for Individual 2 we get _pc_ = 3 _pb_ and _pe_ = 4 _pd_ ;  from the updating conditions for Individual 3 we get _pc_ = _pd_ and _p f_ = 12 _pb_ . All these equations have a solution, which constitutes a common prior, namely  _a b c d e f_  .  1 2 6 6 24 24   63 63 63 63 63 63  

**(b)** From the equations of part (a) we have that _p f_ = _pe_ , _pe_ = 4 _pd_ , _pd_ = _pc_ and _pc_ = 3 _pb_ , from which it follows that _p f_ = 12 _pb_ . Thus, updating on the information set { _b,f_ } of Individual 3 we get that we must have (1− _p_ ) = _pb p_ + _f p f_ = _pb_ 12+12 _pb pb_ = 1213 and thus _p_ = 131 . Hence, if _p_ ≠ 131 there is no common prior. 

**Exercise 8.11** . **(a)** and **(b)** The common knowledge partition and the common prior are shown below. 

**==> picture [308 x 35] intentionally omitted <==**

**==> picture [299 x 35] intentionally omitted <==**

**----- Start of picture text -----**<br>
2: a  24        b  23        c  13        d  14        e 73         f  14         g 74<br>**----- End of picture text -----**<br>


**==> picture [334 x 49] intentionally omitted <==**

**----- Start of picture text -----**<br>
CK partition a          b          c          d          e          f           g<br>and common<br>4 2 1 2 3 2 4<br>prior 18 18 18 18 18 18 18<br>**----- End of picture text -----**<br>


**(c.1)** Individual 1 assigns probability 13[ to ] _[E]_[  at every state. Thus his assessment ] of the probability of _E_ is common knowledge at every state. 

329 

GAME THEORY – Giacomo Bonanno 

- 1 

- **(c.2)** At state _a_ Individual 2 assigns probability 2[ to ] _[E]_[, while at state ] _[b ]_[she ] assigns probability 23[ to ] _[E]_[. Thus her assessment of the probability of ] _[E]_[ is ] not common knowledge at any state. 

- **(d.1)** At state _a_ Individual 1’s information set is { _a,b_ }; since at _a_ Individual 2 assigns probability 12[ to ] _[E]_[, while at ] _[b ]_[she assigns][probability ] 23[ to ] _[E]_[, it ] follows that at _a_ it is not the case that Individual 1 knows Individual 2’s assessment of the probability of _E._ 

- **(d.2)** At state _c_ Individual 1’s information set is { _c,d,e_ }; since at _c_ Individual 2 assigns probability 23[ to ] _[E]_[, while at ] _[d ]_[she assigns][probability ] 12[ to ] _[E]_[, it ] follows that at _c_ it is not the case that Individual 1 knows Individual 2’s assessment of the probability of _E._ 

- **(d.3)** At state _f_ Individual 1’s information set is { _f,g_ }; since at _f_ Individual 2 assigns probability 12[ to ] _[E]_[, while at ] _[g ]_[she assigns][probability 0 to ] _[E]_[, it ] follows that at _f_ it is not the case that Individual 1 knows Individual 2’s assessment of the probability of _E._ 

## **Exercise 8.12** ( **Challenging question** ). 

- **(a)** The extensive form is as follows (‘cb _n_ ’ means ‘the car is behind door _n_ ’, ‘ch _n_ ’ means ‘you choose door _n_ ’). 

**==> picture [313 x 217] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>cb1 cb3<br>ch3 cb2 1/3 ch3<br>1/3 1/3<br>ch2<br>ch2<br>YOU<br>ch2 ch3<br>choose 1<br>choose 1 choose 1<br>HOST<br>HOST HOST<br>open 3<br>open 2 open 3<br>1/2 open 2<br>1/2<br>x YOU y<br>YOU<br>**----- End of picture text -----**<br>


The hypothesized sequence of events leads to either node _x_ or node _y_ (you first choose door 1 and then the host opens door 3). The prior probability of getting to _x_ is 13 × 12 = 16 while the prior probability of getting to _y_ is 

330 

GAME THEORY – Giacomo Bonanno 

> 13 ×1 = 13 . The information you have is { _x,y_ } and, using the conditional probability rule, _P_ ({ _x_ }|{ _x_ , _y_ }) = _P_ ({ _Px_ ({}∩ _x_ ,{ _yx_ }), _y_ }) = _PP_ ({({ _x_ , _x_ }) _y_ }) = 16 +16 13 = 13 . Thus you should switch. 

**==> picture [400 x 28] intentionally omitted <==**

_P_ ( _O_ 3 | _D_ 1) = 12 (when the car is behind door 1 then the host has a choice between opening door 2 and opening door 3 and he chooses with equal probability). Thus 

**==> picture [262 x 30] intentionally omitted <==**

Thus we only need to compute _P_ ( _O_ 3). By Bayes’ rule, 

_P_ ( _O_ 3) = _P_ ( _O_ 3 | _D_ 1) _P_ ( _D_ 1) + _P_ ( _O_ 3 | _D_ 2 ) _P_ ( _D_ 2 ) + _P_ ( _O_ 3 | _D_ 3) _P_ ( _D_ 3 ) = _P_ ( _O_ 3 | _D_ 1) 13 + _P_ ( _O_ 3 | _D_ 2 ) 13 + _P_ ( _O_ 3 | _D_ 3) 13 = 12 × 13 +1× 13 + 0 × 13 = 16 + 13 = 12 because _P_ ( _O_ 3 | _D_ 1) = 12 , _P_ ( _O_ 3 | _D_ 2 ) = 1 and _P_ ( _O_ 3 | _D_ 3) = 0 .  Substituting 21[ for ] _P_ ( _O_ 3) in (♦) we get that _P_ ( _D_ 1 | _O_ 3) = 13 . Hence the updated probability that the car is behind the other door (door 2) is 23[ and therefore you should ] switch. 

331 

GAME THEORY – Giacomo Bonanno 

**==> picture [106 x 119] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>9<br>**----- End of picture text -----**<br>


## Common Knowledge of Rationality 

## **9.1 Models of strategic-form games** 

n Chapter 1 (Section 1.5) and Chapter 5 (Section 5.4) we discussed the procedure of iterative elimination of strictly dominated strategies and I claimed that it captures the notion of common knowledge of rationality in strategic-form games. We now have the tools to state this precisely. 

The _epistemic foundation program_ in game theory aims to identify, for every game, the strategies that might be chosen by rational and intelligent players who know the structure of the game and the preferences of their opponents and who recognize each other’s rationality.  The two central questions are thus: (1) Under what circumstances is a player rational? and (2) What does ‘mutual recognition of rationality’ mean? A natural interpretation of the latter notion is in terms of ‘common knowledge of rationality’.[17] Thus we only need to define what it means for a player to be rational. Intuitively, a player is rational if she chooses an action which is “best” given what she believes. In order to make this more precise we need to introduce the notion of a model of a game. We shall focus on strategic-form games with cardinal payoffs (Definition 5.2, Chapter 5). 

> 17 As pointed out in Chapter 7 (Remark 7.1), a defining characteristic of knowledge is truth: if, at a state, a player knows event _E_ then, at that state, _E_ must be true. A more general notion is that of _belief_ , which allows for the possibility of mistakes: believing _E_ is compatible with _E_ being false. Thus a more appealing notion is that of _common belief_ of rationality; however, in order to simplify the exposition, we shall restrict attention to the notions of knowledge and common knowledge developed in Chapter 7. For the analysis of common belief and an overview of the epistemic foundation program in game theory the reader is referred to Battigalli and Bonanno (1999). 

332 

GAME THEORY – Giacomo Bonanno 

The definition of a strategic-form game specifies the choices available to the players and what motivates those choices (their preferences over the possible outcomes); however, it leaves out an important factor in the determination of players’ choices, namely what they believe about the other players. Adding a specification of the players’ knowledge and beliefs determines the context in which a particular game is played; this can be done with the help of an interactive knowledge-belief structure. 

Recall that an interactive knowledge-belief structure consists of a set of states _W, n_ partitions I1, I 2 ,..., I _n_ of _W_ and a collection of probability distributions on _W_ , one for each information set of each partition, whose support is a subset of that information set. The probability distributions encode the beliefs of the players in each possible state of knowledge. Recall also that if _w_ is a state we denote by _[I] i_ ( _[w]_ )[ the element of the partition ][I] _i_[ that contains ] _[w]_[, that is, the ] information set of Player _i_ at state _w_ and by _Pi_ , _w_ the probability distribution on _[I] i_ ( _[w]_ )[, representing the beliefs of Player ] _[i ]_[at state ] _[w]_[. ] 

**Definition 9.1.** Let _G_ be a _n_ -player strategic-form game with cardinal payoffs. A _model of G_ is an interactive knowledge-belief structure together with a function σ _i_ : _W_ → _Si_ (for every _i_ ∈{1,…, _n_ }) that associates with every state a pure strategy of Player _i_ (recall that _Si_ denotes the set of pure strategies of Player _i_ ).[18] The interpretation of _si_ = σ _i_ ( _w_ ) is that, at state _w_ , Player _i_ plays (or has chosen) strategy _si_ . We impose the restriction that a player always knows what strategy she has chosen, that is, the function σ _i_ is constant on each ′ information set of Player _i_ : if _w_ ′∈ I _i_ ( _w_ ) then σ _i_ ( _w_ ) = σ _i_ ( _w_ ) . 

The addition of the functions σ _i_ to an interactive knowledge-belief structure yields an interpretation of events in terms of propositions about what strategies the players choose, thereby giving content to players’ knowledge and beliefs. Figure 9.1 shows a strategic-form game and a model of it. 

> 18 In Chapter 5 we used the symbol σ _i_ to denote a mixed strategy of Player _i_ . Mixed strategies will play no role in this chapter and thus there will be no possibility of confusion. 

333 

GAME THEORY – Giacomo Bonanno 

**==> picture [254 x 293] intentionally omitted <==**

**----- Start of picture text -----**<br>
Player  2<br>L C R<br>T 4 , 6 3 , 2 8 , 0<br>Player 1  M 0 , 9 0 , 0 4 , 12<br>B 8 , 3 2 , 4 0 , 0<br>1: α  12        β  12        γ          δ0 1<br>2: α          β  23        γ  13        δ<br>CK<br>α          β          γ          δ<br>partition<br>σ  : B            B            M           M<br>1<br>σ  : C            L            L           R<br>2<br>**----- End of picture text -----**<br>


**Figure 9.1** 

State β  in Figure 9.1 describes the following situation. 

- Player 1 plays _B_ (σ1[(] β[)] = _B_ ) and Player 2 plays _L_ (σ2[(] β[)] = _L_ ). 

- Player 1 (whose information set is {α,β }) is uncertain as to whether Player 2 has chosen to play _C_ (σ2[(] α[)] = _C_ ) or _L_ (σ2[(] β[)] = _L_ ); furthermore, he attaches probability 21[ to each of these two possibilities. ] 

- Player 2 (whose information set is {β,γ}) is uncertain as to whether Player 1 has chosen to play _B_ (σ1[(] β[)] = _B_ ) or _M_ (σ1[(] γ[)] = _M_ ); furthermore, she attaches probability 23[ to Player 1 playing ] _[B ]_[and ] 13[ to ] Player 1 playing _M_ . 

Are the two players’ choices rational at state β ? 

Consider first Player 1. Given his beliefs and his choice of _B_ , his expected payoff is 12 π1( _B_ , _C_ ) + 12 π1( _B_ , _L_ ) = 12 (2) + 12 (8) = 5 . Given his beliefs about Player 2, could he obtain a higher expected payoff with a different choice? With _M_ his 

334 

GAME THEORY – Giacomo Bonanno 

expected payoff would be 12 π1( _M_ , _C_ ) + 12 π1( _M_ , _L_ ) = 12 (0) + 12 (0) = 0 , while with _T_ his expected payoff would be 12 π1( _T_ , _C_ ) + 12 π1( _T_ , _L_ ) = 12 (3) + 12 (4) = 3.5 . Thus, given his beliefs, Player 1’s choice of _B_ is optimal and we can say that Player 1 is rational at state β. Consider now Player 2. Given her beliefs and her choice of _L_ , her expected payoff is 23 π2 ( _B_ , _L_ ) + 13 π2 ( _M_ , _L_ ) = 32 (3) + 13 (9) = 5 . Given her beliefs about Player 1, could she obtain a higher expected payoff with a different choice? With _C_ her expected payoff would be 23 π2 ( _B_ , _C_ ) + 13 π2 ( _M_ , _C_ ) = 23 (4) + 13 (0) = 83 , while with _R_ her expected payoff would be 23 π2 ( _B_ , _R_ ) + 13 π2 ( _M_ , _R_ ) = 23 (0) + 13 (12) = 4 . Thus, given her beliefs, Player 2’s choice of _L_ is optimal and we can say that also Player 2 is rational at state β. 

One can view a strategic-form game as only a partial description of an interactive situation: it specifies who the players are, what actions they can take and how they rank the possible outcomes. A model of the game completes this description by also specifying what each player actually does and what she believes about what the other players are going to do. Once we know what a player does and what she believes then we are in a position to judge her choice to be either rational or irrational. 

The following definition says that at a state (of a model) a player is rational if her choice at that state is optimal, given her beliefs, that is, if there is no other pure strategy that would give her a higher expected payoff, given what she believes about the choices of her opponents. 

Given a state _w_ and a Player _i_ , we denote by σ − _i_ ( _[w]_ ) the profile of strategies chosen at _w_ by the players other than _i_ : 

**==> picture [227 x 16] intentionally omitted <==**

Furthermore, as in Chapter 8, we denote by _Pi_ , _w_ the beliefs of individual _i_ at state _w_ , that is, _Pi_ , _w_ is a probability distribution over _[I] i_ ( _[w]_ )[ (although we can ] think of _Pi_ , _w_ as a probability distribution over the entire set of states _W_ ′ satisfying the property that if _w_ ′∉ _Ii_ ( _w_ ) then _Pi_ , _w_[(] _w_ ) = 0 ). Note that, for every Player _i_ , there is just one probability distribution over _[I] i_ ( _[w]_ )[, that is, if ] _w_ ′∈ _Ii_ ( _w_ ) then _Pi_ , _w_ ′[=] _Pi_ , _w_ . 

335 

GAME THEORY – Giacomo Bonanno 

**Definition 9.2.** Player _i_ is _rational_ at state _w_ if, given her beliefs _Pi_ , _w_ , there is no pure strategy _si_ ′∈ _Si_ of hers that yields a higher expected payoff than σ _i_ ( _[w]_ ) (recall that σ _i_ ( _[w]_ ) is the strategy chosen by Player _i_ at state _w_ ): 

**==> picture [338 x 43] intentionally omitted <==**

Given a model of a game, using Definition 9.2 we can determine, for every player, the set of states where that player is rational. Let _**[R]** i_[  be the event that ] (that is, the set of states at which) Player _i_ is rational and let _**R**_ = _**R**_ 1 ∩...∩ _**R** n_ be the event that all players are rational. 

In the example of Figure 9.1 we have that _**R**_ 1 = {α,β} . Indeed, it was shown above that β ∈ _**R**_ 1 ; since Player 1’s choice and beliefs at α  are the same as at β, it follows that also α ∈ _**R**_ 1 . On the other hand, Player 1 is not rational at state γ because he is certain (that is, attaches probability 1 to the fact) that Player 2 plays _R_ and his choice of _M_ is not optimal against _R_ (the unique best response to _R_ is _T_ ). The same is true of state δ.  For Player 2 we have that _**R**_ 2 = {α,β,γ,δ}, that is, Player 2 is rational at every state (the reader should convince himself/herself of this). Thus _**R**_ = {α,β} . 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 9.E.1 of Appendix 9.E at the end of this chapter. 

## **9.2 Common knowledge of rationality in strategic-form games** 

Since we have defined the rationality of a player and the rationality of all the players as events, we can apply the knowledge operator and the common knowledge operator to these events; thus we can determine, for example, if there are any states where the rationality of all the players is common knowledge and see what strategy profiles are compatible with common knowledge of rationality. 

336 

GAME THEORY – Giacomo Bonanno 

**REMARK 1.** Note that, for every player i, _K_ i _**R** i_ = _**R** i_ , that is, every player is rational if and only if she knows it (this is a consequence of the assumption that a player always knows what strategy she has chosen and knows her own beliefs: ′ if _w_ ′∈ I _i_ ( _w_ ) then σ _i_ ( _w_ ) = σ _i_ ( _w_ ) and _Pi_ , _w_ ′[=] _Pi_ , _w_ ). Note also that _CK_ _**R**_ ⊆ _**R**_ , that is, if it is common knowledge that all the players are rational, then they are indeed rational.[19] 

In Chapters 1 (for ordinal strategic-form games) and 5 (for cardinal strategicform games) we claimed that the iterated deletion of strictly dominated strategies corresponds to the notion of common knowledge of rationality. We are now able to state this precisely. The following two theorems establish the correspondence between the two notions for the case of strategic-form games with cardinal payoffs. A corresponding characterization holds for strategicform games with ordinal payoffs.[20] The proofs of Theorems 9.1 and 9.2 are given in Appendix 9.A. 

**Theorem 9.1.** Given a finite strategic-form game with cardinal payoffs _G_ , the following is true: for any model of _G_ and any state _w_ in that model, if _w_ ∈ _CK_ _**R**_ (that is, at _w_ there is common knowledge of rationality) then the pure-strategy profile associated with _w_ must be one that survives the iterated deletion of strictly dominated strategies (Definition 5.6, Chapter 5). 

**Theorem 9.2.** Given a finite strategic-form game with cardinal payoffs _G_ , the following is true: if _s_ ∈ _S_ is a pure-strategy profile that survives the iterated deletion of strictly dominated strategies, then there is a model of _G_ and a state _w_ in that model, such that _w_ ∈ _CK_ _**R**_ and the strategy profile associated with _w_ is _s_ . 

As an application of Theorem 9.1 consider again the game of Figure 9.1, reproduced below in Figure 9.2. 

> 19 Indeed, the common knowledge operator, like the individual knowledge operators, satisfies the  Truth property (see Remark 7.1 and Exercise 7.5, Chapter 7). Note that, although _CK_ _**R**_ ⊆ _**R** ,_ the converse (that is, the inclusion _**R**_ ⊆ _CK_ _**R**_ ) is _not_ true: it is possible for all the players to be rational at a state without this fact being common knowledge among them at that state. For example, this is the case at state α in the model of Figure 9.1. 

> 20 See Bonanno (2015). 

337 

GAME THEORY – Giacomo Bonanno 

||||||Player  2||
|---|---|---|---|---|---|---|
||||_L_||_C_|_R_|
||_T_|4|,|6|3 , 2|8 , 0|
|Player<br>1|_M_<br>_B_|0 <br>8|, <br> ,|9<br> 3|0 , 0<br>2 , 4|4 , 12<br>0 , 0|



**Figure 9.2** 

In this game the iterated deletion of strictly dominated strategies leads to the following strategy profiles: ( _T, L_ ), ( _T, C_ ), ( _B, L_ ) and ( _B, C_ ).[21] Thus these are the only strategy profiles that are compatible with common knowledge of rationality. Hence, by Theorem 9.1, at a state in a model of this game where there is common knowledge of rationality the players can play only one of these strategy profiles. Furthermore, by Theorem 9.2, any of these four strategy profiles can in fact be played in a situation where there is common knowledge of rationality. It is worth stressing that common knowledge of rationality does _not_ imply that the players play a Nash equilibrium: indeed, none of the above four strategy profiles is a Nash equilibrium. However, since a pure-strategy Nash equilibrium always survives the iterated deletion of strictly dominated strategies, the pure-strategy Nash equilibria (if any) are always compatible with common knowledge of rationality. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 9.E.2 of Appendix 9.E at the end of this chapter. 

> 21 For Player 1, _M_ is strictly dominated by any mixed strategy  _Tp_ 1− _Bp_  with _p_ > 12 . After deletion of _M_ , for Player 2 _R_ becomes strictly dominated by either of the other two strategies. 

338 

GAME THEORY – Giacomo Bonanno 

## **9.3 Common knowledge of rationality in extensive-form games** 

So far we have only discussed the implications of common knowledge of rationality in strategic-form games, where the players make their choices simultaneously (or in ignorance of the other players’ choices). We now turn to a brief discussion of the issues that arise when one attempts to determine the implications of common knowledge of rationality in dynamic (or extensiveform) games. 

How should a model of a dynamic game be constructed? One approach in the literature has been to consider models of the corresponding strategic-form. However, there are several conceptual issues that arise in this context. In the models considered in Section 9.1 the interpretation of _si_ = σ _i_ ( _w_ ) is that at state _w_ player _i_ “plays” or “chooses” strategy _[s] i_[. Now consider the perfect-] information game shown in Figure 9.3 below and a model of the strategic-form game associated with it. Let _w_ be a state in that model where σ1( _w_ ) = ( _d_ 1, _a_ 3 ) . What does it mean to say that Player 1 “chooses” strategy ( _d_ 1, _a_ 3) ? The first part of the strategy, namely _[d]_ 1[, can be interpreted as a description of Player 1’s ][), but the second part of the ] actual behavior (what he actually does: he plays _[d]_ 1 strategy, namely _[a]_ 3[, has no such interpretation: if Player 1 in fact plays ] _[d]_ 1[ then ] he knows that he will not have to make any further choices and thus it is not clear what it means for him to “choose” to play _[a]_ 3[ in a situation that is made ] impossible by his decision to play _[d]_ 1[.  ] 1 2 1 _[a]_ 1 _[a]_ 2 _[a]_ 3 2 _[d]_ 1 _d_ 2 _[d]_ 3 4 1 0 3 0 2 1 

**Figure 9.3** 

339 

GAME THEORY – Giacomo Bonanno 

Thus it does not seem to make sense to interpret σ1( _w_ ) = ( _d_ 1, _a_ 3 ) as ‘at state _w_ Player 1 chooses ( _d_ 1, _a_ 3) ’. Perhaps the correct interpretation is in terms of a[ and if - contrary to ] more complex sentence such as ‘Player 1 chooses to play _[d]_ 1[ and Player 2 were to follow with][, then Player 1 ] this plan - he were to play _[a]_ 1 _[a]_ 2 would play _[a]_ 3[’. Thus, while in a simultaneous game the association of a ] strategy of Player _i_ to a state can be interpreted as a description of Player _i’_ s actual behavior at that state, in the case of dynamic games this interpretation is no longer valid, since one would end up describing not only the actual behavior of Player _i_ at that state but also his counterfactual behavior. Methodologically, this is not satisfactory: if it is considered to be necessary to specify what a player would do in situations that do not occur at the state under consideration, then one should model the counterfactual explicitly. But why should it be necessary to specify at state _w_ (where Player 1 is playing _[d]_ 1[) what ] he would do at the counterfactual node following actions _[a]_ 1[ and ] _[a]_ 2[? Perhaps ] what matters is not so much what Player 1 would actually do in that situation but what Player 2 _believes_ that Player 1 would do: after all, Player 2 might not[ and she needs to consider what to do ] know that Player 1 has decided to play _[d]_ 1[. So, perhaps, the ] in the eventuality that Player 1 actually ends up playing _[a]_ 1 strategy of Player 1 is to be interpreted as having two components: (1) a description of Player 1’s behavior and (2) a conjecture in the mind of Player 2 about what Player 1 would do. If this is the correct interpretation, then one could object – again from a methodological point of view - that it would be preferable to disentangle the two components and model them explicitly.[22] 

An alternative - although less common - approach in the literature dispenses with strategies and considers models of games where (1) states are described in terms of players’ _actual behavior_ and (2) players’ conjectures concerning the actions of their opponents in various hypothetical situations are modeled by means of a generalization of the knowledge-belief structures considered in Section 9.1. The generalization is obtained by encoding not only the initial beliefs of the players (at each state) but also their _dispositions to revise those beliefs_ under various hypotheses.[23] 

> 22 For an extensive discussion of these issues see Bonanno (forthcoming). 

> 23 The interested reader is referred to Perea (2012). 

340 

GAME THEORY – Giacomo Bonanno 

A third approach has been to move away from static models (like the models considered in Section 9.1) and consider dynamic models where time is introduced explicitly into the analysis. These are behavioral models where strategies play no role and the only beliefs that are specified are the actual beliefs of the players at the time of choice. Thus players’ beliefs are modeled as temporal, rather than conditional, beliefs and rationality is defined in terms of actual choices, rather than hypothetical plans.[24] 

A discussion of the implications of common knowledge (or common belief) of rationality in dynamic games would require the introduction of several new concepts and definitions. For the sake of brevity, we shall not pursue this topic in this book. 

> 24 The interested reader is referred to Bonanno (2014). 

341 

GAME THEORY – Giacomo Bonanno 

## **Appendix 9.A: Proofs** 

In order to prove Theorem 9.1 we will need the following extension of Theorem 5.3 (Chapter 5) to the case of an arbitrary number of players. A proof of Theorem 9.3 can be found in Osborne and Rubinstein (1994, Lemma 60.1, p. 60). 

**Theorem 9.3.** Consider a finite _n_ -player game in strategic form with cardinal payoffs _I_ ,( _Si_ ) _i_ ∈ _I_ ,(π _i_ ) _i_ ∈ _I_ . Select an arbitrary Player _i_ and a pure strategy _[s] i_[ of ] Player _i_ . For every Player _j_ ≠ _i,_ let _S_ ′ _j_ ⊆ _S j_ be a subset of _j’_ s set of pure ′ ′ ′ ′ ′ strategies and let _S_ − _i_ = _S_ 1 ×...× _Si_ −1 × _Si_ +1 ×...× _Sn_ be the Cartesian product of the sets _[i]_[). Then the following are equivalent:  ] _[S]_[′] _j_[  (] _[j ]_[≠] (1) There is a belief of Player _i_ on _S_ −′ _i_ (that is, a probability distribution _P_ : _S_ −′ _i_ → [0,1] )  that makes _[s] i_[ a best response (that is, for every ] _x_ ∈ _Si_ , ∑ π _i_ ( _si_ , _s_ −′ _i_ ) _P_ ( _s_ −′ _i_ ) ≥ ∑ π _i_ ( _x_ , _s_ −′ _i_ ) _P_ ( _s_ −′ _i_ ) ), _s_ −′ _i_ ∈ _S_ −′ _i s_ −′ _i_ ∈ _S_ −′ _i_ (2) _[s] i_[ is not strictly dominated by a mixed strategy of Player ] _[i]_[ in the ] ′ ′ ′ ′ restriction of the game to the sets of pure strategies _S_ 1,..., _Si_ −1, _Si_ , _Si_ +1, _Sn_ . 

Given a finite strategic-form game with cardinal payoffs _G_ = _I_ ,( _Si_ ) _i_ ∈ _I_ ,(π _i_ ) _i_ ∈ _I_ we shall denote by _[S]_[ ∞] _i_[ the set of pure strategies of Player ] _[i ]_[that survive the ] iterated deletion of strictly dominated strategies (Definition 5.6, Chapter 5) and ∞ ∞ ∞ by _S_[∞] the corresponding set of strategy profiles (that is, _S_ = _S_ 1 ×...× _Sn_ ). 

**Proof of Theorem 9.1** . Consider a finite strategic-form game _G_ with cardinal payoffs and an epistemic model of _G_ . Let _w_ be a state in that model such that ∞ _w_ ∈ _CK_ _**R**_ . We want to show that σ( _w_ ) = (σ1( _w_ ),...,σ _n_ ( _w_ )) ∈ _S_ . We shall prove the stronger claim that, for every Player _i_ and for every _w_ ′∈ _ICK_ ( _w_ ) (recall that _ICK_ ( _w_ ) is the cell of the common knowledge partition that contains _w_ ) and for every _m_ ≥ 0, σ _i_ ( _w_ ′) ∉ _Dim_ , where _Dim_ ⊆ _Si_ is the set of pure strategies of Player _i_ that are strictly dominated in game _G m_ ( _G m_ is the subgame of _G_ obtained at step _m_ of the iterated deletion procedure; we define _G_ 0 to be _G_ itself). Note that this is equivalent to stating that, for every _w_ ′∈ _ICK_ ( _w_ ) , σ( _w_ ′) ∈ _S_ ∞ . Since _w_ ∈ _ICK_ ( _w_ ) , it follows from this that σ( _w_ ) ∈ _S_ ∞ . The proof is by induction. 

342 

GAME THEORY – Giacomo Bonanno 

1. BASE STEP ( _m_ = 0). Select an arbitrary _w_ ′∈ _ICK_ ( _w_ ) and an arbitrary Player _i_ . Since _w_ ∈ _CK_ _**R**_ , _ICK_ ( _w_ ) ⊆ _**R**_ and thus _w_ ′∈ _**R**_ ; furthermore, since _**R**_ ⊆ _**R** i_ , _w_ ′∈ _**R** i_ . Thus σ _i_ ( _[w]_ ′) is a best response to the beliefs of Player _i_ at state _w_ ′ . Hence, by Theorem 9.3, σ _i_ ( _w_ ′) ∉ _Di_ 0 . 2. INDUCTIVE STEP: assuming that the statement is true for all _k_ ≤ _m_ (for some _m_ ≥ 0)  we prove that it is true for _k_ +1. The hypothesis is that, for every Player _i_ and for every _w_ ′∈ _ICK_ ( _w_ ) , σ _i_ ( _w_ ′) ∉ _Dik_ ; that is, for every _w_ ′∈ _ICK_ ( _w_ ) , ′ _k_ +1 σ _i_ ( _[w]_ ) ∈ _S_ . Select an arbitrary _w_ ′∈ _ICK_ ( _w_ ) and an arbitrary Player _i._ Since ′ ′ _w_ ∈ _CK_ _**R**_ , _w_ ′∈ _**R** i_ and thus σ _i_ ( _[w]_ ) is a best reply to Player _i’_ s beliefs at _w_ which, by hypothesis, attach positive probability only to strategy profiles of the other players that belong to _S_ − _ki_[+] 1 (note that, since _w_ ′∈ _ICK_ ( _w_ ) , ′ _ICK_ ( _w_ ) = _ICK_ ( _w_ ) and, by definition of common knowledge partition, _Ii_ ( _w_ ′) ⊆ _ICK_ ( _w_ ′) ). By Theorem 9.3, it follows that σ _i_ ( _w_ ′) ∉ _Dik_ +1 . 

**Proof of Theorem 9.2** . Given a strategic-form game with cardinal payoffs _G_ = _I_ ,( _Si_ ) _i_ ∈ _I_ ,(π _i_ ) _i_ ∈ _I_ ,  construct the following epistemic model of _G_ : ′ ∞ ′ _W_ = _S_[∞] and, for every player _i_ and every _s_ ∈ _S_[∞] , _Ii_ ( _s_ ) = { _s_ ∈ _S_ : _si_ = _si_ } (that is, the information set of Player _i_ that contains _s_ consists of all the strategy profiles in _S_[∞] that have the same strategy of Player _i_ as in _s_ ); finally, let σ _i_ ( _s_ ) = _si_ . Select an arbitrary _s_ ∈ _S_[∞] and an arbitrary Player _i_ . By definition of _S_[∞] ,  it is not the case that _[s] i_[ is strictly dominated in the restriction of ] _[G ]_[to the ] sets of pure strategies _S_ 1∞ ,..., _Si_ ∞−1, _Si_ , _Si_ ∞−1, _Sn_ ∞ . Thus, by Theorem 9.3, there is a probability distribution over _S_ −[∞] _i_[ that makes ] _si_ = σ _i_ ( _s_ ) a best reply. Choose one such probability distribution and let that probability distribution give Player _i’_ s beliefs at _s._ Then _s_ ∈ _**R** i_ . Since _i_ was chosen arbitrarily, _s_ ∈ _**R**_ ; hence, since _s_ ∈ _S_[∞] was chosen arbitrarily, _**R**_ = _S_[∞] . It follows that _s_ ∈ _CK_ _**R**_ for every _s_ ∈ _S_[∞] . 

343 

GAME THEORY – Giacomo Bonanno 

## **Appendix 9.E: Exercises** 

## **9.E.1. Exercises for Section 9.1: Models of strategic-form games** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 9.1** . Consider the following game (where the payoffs are von Neumann-Morgenstern payoffs) 

**==> picture [209 x 117] intentionally omitted <==**

and the following model of this game 

|||||||||||||||||||||||||||||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||||||||||||||||||||||||||||||
|Player 1||||||1/2|||||1/2|||||||1/2||||||||1/2||||
|||||||||||||||||||||||||||||||
||||||_a_||||_b_||||||||_c_|||||||_d_||||||
|||||||||||||||||||||||||||||||
|||||||||||||||||||||||||||||||
|||||||||||||||||||||||||||||||
|Player 2|||||||||||1/2|||||||1/2||||||||||||
|||||||||||||||||||||||||||||||
||||||_a_|||||_b_|||||||_c_|||||||_d_||||||
|1's strategy:||||C|||||C|||||||A||||||||A||||||
|2's strategy:|||||M||||L|||||||L||||||||R||||||



- **(a)** Find the event _**R**_ 1  (that is, the set of states where Player 1 is rational). **(b)** Find the event _**R**_ 2 (that is, the set of states where Player 2 is rational). **(c)** Find the event _**R**_ (that is, the set of states where both players are rational). 

344 

GAME THEORY – Giacomo Bonanno 

**Exercise 9.2** . Consider  the following three-player game and model of it. 

|<br>**Player**<br>**_A_**<br>**1**<br>**_B_**|**Player 2**<br> <br>**_C_**<br>**_D_**<br>**2 ,3 , 2**<br>**1 ,0 , 4**<br>**_A_**<br>**3 ,6 , 4**<br>**0 ,8 , 0**<br>**_B_**|**Player 2**<br> <br>**_C_**<br>**_D_**<br>**2 ,3 , 2**<br>**1 ,0 , 4**<br>**_A_**<br>**3 ,6 , 4**<br>**0 ,8 , 0**<br>**_B_**|**Player 2**<br>**_C_**<br>**_D_**|**Player 2**<br>**_C_**<br>**_D_**|
|---|---|---|---|---|
||**2 ,3 , 2**|**1 ,0 , 4**|**0 ,0 , 3**|**2 ,9 , 7**|
||**3 ,6 , 4**|**0 ,8 , 0**|**2 ,1 , 3**|**0 ,3 , 1**|



**Player 3 chooses** _**E**_ 

**Player 3 chooses** _**F**_ 

**==> picture [325 x 309] intentionally omitted <==**

**----- Start of picture text -----**<br>
1: α  12        β 12        γ  23        δ 13        ε          ζ0 1<br>2: α 13         β 13         γ 13         δ 13         ε 13         ζ 13<br>3: α 14         β 12        γ 12        δ 14         ε  12        ζ<br>σ  : A          A           B          B           B           B<br>1<br>σ  : C          D           C          D           C           D<br>2<br>σ  :3 E          F           E          E           F           F<br>**----- End of picture text -----**<br>


**(a)** Find the event _**R**_ 1  (that is, the set of states where Player 1 is rational). **(b)** Find the event _**R**_ 2 (that is, the set of states where Player 2 is rational). **(c)** Find the event _**R**_ 3 (that is, the set of states where Player 3 is rational). **(d)** Find the event _**R**_ (that is, the set of states where all players are rational). 

345 

GAME THEORY – Giacomo Bonanno 

## **9.E.2. Exercises for Section 9.2: Common knowledge of rationality** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 9.3** . **(a)** For the game and model of Exercise 9.1 find the following events: **(** _i_ **)** _K_ 1 _**R**_ 2 , **(** _ii_ **)** _K_ 2 _**R**_ 1 , **(** _iii_ **)** _K_ 2 _K_ 1 _**R**_ 2 , **(** _iv_ **)** _K_ 1 _K_ 2 _**R**_ 1 , **(** _v_ **)** _CK_ _**R**_ 1 , **(** _vi_ **)** _CK_ _**R**_ 2 , **(** _vii_ **)** _CK_ _**R**_ . 

**(b)** Suppose that you found a model and a state _w_ in that model such that _w_ ∈ _CK_ _**R**_ . What strategy profile could you find at _w_ ? 

**Exercise 9.4** . **(a)** For the game and model of Exercise 9.2 find the following events: **(** _i_ **)** _K_ 1 _**R**_ , **(** _ii_ **)** _K_ 2 _**R**_ , **(** _iii_ **)** _K_ 3 _**R**_ , **(** _iv_ **)** _CK_ _**R**_ 3 , **(** _v_ **)** _CK_ _**R**_ . **(b)** Suppose that you found a model and a state _w_ in that model such that _w_ ∈ _CK_ _**R**_ . What strategy profile could you find at _w_ ? 

**Exercise 9.5** . For the game of Exercise 9.1 construct a model where there is a state at which there is common knowledge of rationality and the strategy profile played there is ( _C,L_ ). [Hints: (1) four states are sufficient, (2) it is easiest to postulate degenerated beliefs where a player assigns probability 1 to a particular state in his information set.] 

**Exercise 9.6** . For the game of Exercise 9.2 construct a model where there is a state at which there is common knowledge of rationality. [Hint: think carefully, you don’t need many states!] 

346 

GAME THEORY – Giacomo Bonanno 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

**Exercise 9.7** ( **Challenging Question)** . Consider the following extensive-form game (where _o_ 1, _o_ 2, _o_ 3 and _o_ 4 are the possible outcomes) 

**==> picture [307 x 208] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2 3<br>A a C<br>[o] 4<br>6<br>D d G<br>6<br>6<br>[o] 1 [o] 2 [o] 3<br>4 2 0 Player 1's payoff<br>4 2 0 Player 2's payoff<br>4 2 0 Player 3's payoff<br>**----- End of picture text -----**<br>


- **(a)** What is the backward-induction outcome? 

- **(b)** Write the strategic-form game associated with the extensive-form game and find all the outcomes that are supported by a pure-strategy Nash equilibrium. 

- **(c)** Considering models of the strategic form, what strategy profiles are compatible with common knowledge of rationality? 

- **(d)** Choose a strategy profile which is not a Nash equilibrium and construct a model of the strategic form where at a state there is common knowledge of rationality and the associated strategy profile is the one you selected. 

347 

GAME THEORY – Giacomo Bonanno 

## **Appendix 9.S: Solutions to exercises** 

**Exercise 9.1** . **(a)** _**R**_ 1 = { _a_ , _b_ } . At states _a_ and _b_ Player 1 believes that Player 2 is playing either _L_ or _M_ with equal probability. Thus his expected payoff from playing _A_ is 12 (3) + 12 (2) = 2.5 , from playing _B_ is 12 (5) + 12 (1) = 3 and from playing _C_ is 12 (9) + 12 (1) = 5 . Hence the best choice is _C_ and this is indeed his choice at those two states. Thus _a_ , _b_ ∈ _**R**_ 1 .  At states _c_ and _d_ Player 1 plays _A_ with an expected payoff of 12 (3) + 12 (2) = 2.5 but he could get a higher expected payoff with _C_ (namely 12 (9) + 12 (3) = 6 ); thus _c_ , _d_ ∉ _**R**_ 1 . Hence _**R**_ 1 = { _a_ , _b_ } . **(b)** _**R**_ 2 = { _a_ , _b_ , _c_ } . **(c)** _**R**_ = { _a_ , _b_ } . 

**Exercise 9.2** . **(a)** For each state let us calculate Player 1’s expected payoff (denoted by Eπ1 ) from playing _A_ and from playing _B_ . **At states α and β,** Eπ1( _A_ ) = 12 π1( _A_ , _C_ , _E_ ) + 12 π1( _A_ , _D_ , _F_ ) = 12 (2) + 12 (2) = 2 , Eπ1[(] _B_[)] = 12 π1( _B_ , _C_ , _E_ ) + 12 π1( _B_ , _D_ , _F_ ) = 12[(3)][ +] 12[(0)][ =][1.5. ] Thus _A_ is optimal and hence, since σ1(α) = σ1(β) = _A_ , α,β ∈ _**R**_ 1 . **At states γ and δ ,** Eπ1[(] _A_[)] = 23 π1( _A_ , _C_ , _E_ ) + 13 π1( _A_ , _D_ , _E_ ) = 23 (2) + 13 (1) = 53 and Eπ1( _B_ ) = 23 π1( _B_ , _C_ , _E_ ) + 13 π1( _B_ , _D_ , _E_ ) = 23 (3) + 13 (0) = 63 . Thus _B_ is optimal and hence, since σ1(γ) = σ1(δ) = _B_ , γ,δ ∈ _**R**_ 1 . **At states ε and ζ ,** Player 1 assigns probability 1 to ( _D,F_ ) against which _A_ is the unique best reply and yet σ1(ε) = σ1(ζ) = _B_ ; hence ε,ζ ∉ _**R**_ 1 . Thus _**R**_ 1 = {α,β,γ,δ}. 

**(b)** For each state let us calculate Player 2’s expected payoff (denoted by Eπ2 ) from playing _C_ and from playing _D_ . **At states α, γ and ε,** Eπ2 ( _C_ ) = 13 π2 ( _A_ , _C_ , _E_ ) + 13 π2 ( _B_ , _C_ , _E_ ) + 13 π2 ( _B_ , _C_ , _F_ ) = 13 (3) + 13 (6) + 13 (1) = 103 , Eπ2 ( _D_ ) = 13 π2 ( _A_ , _D_ , _E_ ) + 13 π2 ( _B_ , _D_ , _E_ ) + 13 π2 ( _B_ , _D_ , _F_ ) = 13 (0) + 13 (8) + 13 (3) = 113 . Thus _D_ is optimal and hence, since σ2 (α) = σ2 (γ) = σ2 (ε) = _C_ , α,γ,ε ∉ _**R**_ 2 . 

**At states β, δ and ζ,** 

Eπ2 ( _C_ ) = 13 π2 ( _A_ , _C_ , _F_ ) + 13 π2 ( _B_ , _C_ , _E_ ) + 13 π2 ( _B_ , _C_ , _F_ ) = 13 (0) + 13 (6) + 13 (1) = 73 , Eπ2 ( _D_ ) = 13 π2 ( _A_ , _D_ , _F_ ) + 13 π2 ( _B_ , _D_ , _E_ ) + 13 π2 ( _B_ , _D_ , _F_ ) = 13 (9) + 13 (8) + 13 (3) = 203 . Thus _D_ is optimal and hence, since σ2 (β) = σ2 (δ) = σ2 (ζ) = _D_ , β,δ,ζ∈ _**R**_ 2 . Thus _**R**_ 2 = {β,δ,ζ}. 

348 

GAME THEORY – Giacomo Bonanno 

**(c)** For each state let us calculate Player 3’s expected payoff (denoted by Eπ3 ) from playing _E_ and from playing _F_ . **At states α, γ and δ,** Eπ3( _E_ ) = 14 π3 ( _A_ , _C_ , _E_ ) + 12 π3 ( _B_ , _C_ , _E_ ) + 14 π3 ( _B_ , _D_ , _E_ ) = 14 (2) + 12 (4) + 14 (0) = 2.5 , Eπ3( _F_ ) = 14 π3( _A_ , _C_ , _F_ ) + 12 π3 ( _B_ , _C_ , _F_ ) + 14 π3( _B_ , _D_ , _F_ ) =, = 14 (3) + 12 (3) + 14 (1) = 2.5 . Thus both _E_ and _F_ are optimal and hence α,γ,δ ∈ _**R**_ 3 . 

**At states β and ε ,** 

Eπ3( _E_ ) = 12 π3( _A_ , _D_ , _E_ ) + 12 π3( _B_ , _C_ , _E_ ) = 12 (4) + 12 (4) = 4 , Eπ3( _F_ ) = 12 π3( _A_ , _D_ , _F_ ) + 12 π3( _B_ , _C_ , _F_ ) =, = 12 (7) + 12 (3) = 5 , Thus _F_ is optimal and hence, since σ3(β) = σ3(ε) = _F_ , β,ε ∈ _**R**_ 3 . **At state ζ** Player 3 knows that Players 1 and 2 play ( _B,D_ ) and she is best replying with _F_ . Thus ζ ∈ _**R**_ 3 .   Hence _**R**_ 3 = {α,β,γ,δ,ε,ζ} **(d)** _**R**_ = _**R**_ 1 ∩ _**R**_ 2 ∩ _**R**_ 3 = {β,δ} . 

**Exercise 9.3** . In Exercise 9.1 we determined that _**R**_ 1 = { _a_ , _b_ } , _**R**_ 2 = { _a_ , _b_ , _c_ } and _**R**_ = { _a_ , _b_ } . Thus **(a) (** _i_ **)** _K_ 1 _**R**_ 2 = { _a_ , _b_ } , **(** _ii_ **)** _K_ 2 _**R**_ 1 = { _a_ }, **(** _iii_ **)** _K_ 2 _K_ 1 _**R**_ 2 = { _a_ } , **(** _iv_ **)** _K_ 1 _K_ 2 _**R**_ 1 = ∅ .  The common knowledge partition consists of a single information set containing all the states. Thus **(** _v_ **)** _CK_ _**R**_ 1 = ∅ , **(** _vi_ **)** _CK_ _**R**_ 2 = ∅ , **(** _vii_ **)** _CK_ _**R**_ = ∅ . 

**(b)** By Theorem 9.1, at a state at which there is common knowledge of rationality one can only find a strategy profile that survives the iterated deletion of strictly dominates strategies. In this game, for Player 1 strategy _B_ is 

 _A C_  strictly dominated by the mixed strategy  1 1  ; after deleting _B_ , for Player  2 2  

 _L M_  2 strategy _R_ is strictly dominated by the mixed strategy  1 1  . Thus the  2 2  

iterated deletion of strictly dominated strategies yields the set of strategy profiles {( _A_ , _L_ ),( _A_ , _M_ ),( _C_ , _L_ ),( _C_ , _M_ )} . Hence at a state where there is common knowledge of rationality one could only find one of these four strategy profiles. 

349 

GAME THEORY – Giacomo Bonanno 

**Exercise 9.4** . **(a) (** _i_ **)** _K_ 1 _**R =**_ ∅ , **(** _ii_ **)** _K_ 2 _**R =**_ ∅ , **(** _iii_ **)** _K_ 3 _**R =**_ ∅ . The common knowledge partition consists of a single information set containing all the states. Thus **(** _iv_ **)** _CK_ _**R**_ 3 = {α,β,γ,δ,ε,ζ}, **(** _v_ **)** _CK_ _**R =**_ ∅ . 

**(b)** By Theorem 9.1, at a state at which there is common knowledge of rationality one can only find a strategy profile that survives the iterated deletion of strictly dominated strategies. Since in this game there are no strictly dominated strategies, at such a state one could find _any_ strategy profile. 

**Exercise 9.5** .   In the following model there is common knowledge of rationality at every state. At state α the strategy profile played is ( _C,L_ ). 

||||||||||||||||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|1:||α|<br>1||β|<br>0|||γ<br>1||||δ|0|||
||||||||||||||||||
||||||||||||||||||
||||||||||||||||||
||||||||||||||||||
|2:||α|<br>0||β|<br>1|||γ|<br>0|||δ|1|||
||||||||||||||||||
||||||||||||||||||
|1 :<br>σ||_C_|||_A_||||_A_||||_C_||||
|2 :<br>σ||_L_|||_L_||||_M_||||_M_||||



350 

GAME THEORY – Giacomo Bonanno 

**Exercise 9.6** .   Whenever a game has a Nash equilibrium in pure strategies, a one-state model where that Nash equilibrium is played is such that there is common knowledge of rationality at that state. Thus the following  model provides a possible answer: 

**==> picture [69 x 204] intentionally omitted <==**

**----- Start of picture text -----**<br>
1: α<br>2: α<br>α<br>3:<br>A<br>D<br>F<br>**----- End of picture text -----**<br>


**Exercise 9.7** (Challenging Question). 

- **(a)** The backward induction outcome is _[o]_ 4[, with associated strategy profile ] ( _A,a,C_ ) and payoffs (6,6,6). 

- **(b)** The strategic form is as follows (the Nash equilibria have been highlighted): 

|<br>**Player**<br>_D_<br>**1**<br>_A_|**Player 2**<br> <br>_d_<br>_a_<br>4  ,  4  ,  4<br>4  ,  4  ,  4<br>_D_<br>2  ,  2  ,  2<br>0  ,  0  ,  0<br>_A_|**Player 2**<br> <br>_d_<br>_a_<br>4  ,  4  ,  4<br>4  ,  4  ,  4<br>_D_<br>2  ,  2  ,  2<br>0  ,  0  ,  0<br>_A_|**Player 2**<br>_d_<br>_a_|**Player 2**<br>_d_<br>_a_|
|---|---|---|---|---|
||4  ,  4  ,  4|4  ,  4  ,  4|4  ,  4  ,  4|4  ,  4  ,  4|
||2  ,  2  ,  2|0  ,  0  ,  0|2  ,  2  ,  2|6  ,  6  ,  6|



**Player 3** chooses _G_ 

**Player 3** chooses _C_ 

351 

GAME THEORY – Giacomo Bonanno 

The Nash equilibria are: ( _D,d,G_ ), ( _D,a,G_ ), ( _D,d,C_ ) and ( _A,a,C_ ). Thus the[, with payoffs ] only two outcomes sustained by a Nash equilibrium are _[o]_ 1 (4,4,4), and _[o]_ 4[, with payoffs (6,6,6). ] 

- **(c)** By Theorem 9.1, the outcomes that are compatible with common knowledge of rationality are those associated with strategy profiles that survive the iterated deletion of strictly dominated strategies. Since no player has any strictly dominated strategies, all the outcomes are compatible with common knowledge of rationality. 

- **(d)** In the following model at state α the players choose ( _A, d, G_ ), which is not a Nash equilibrium; furthermore, there is no Nash equilibrium whose associated outcome is _[o]_ 2[ (with payoffs (2,2,2)). In this model][α][∈][ CK] **[R ]**[(in ] particular, Player 1’s choice of _A_ is rational, given his belief that Player 2 plays _d_ and _a_ with equal probability). 

**==> picture [174 x 279] intentionally omitted <==**

**----- Start of picture text -----**<br>
1: α 1/2 β 1/2<br>2:<br>α β<br>3:<br>α β<br>CK<br>α β<br>partition<br>σ : (A,d,G) (A,a,C)<br>**----- End of picture text -----**<br>


352 

GAME THEORY – Giacomo Bonanno 

## PART IV 

Advanced Topics II: Refinements of Subgame-Perfect Equilibrium 

353 

GAME THEORY – Giacomo Bonanno 

**==> picture [120 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>**----- End of picture text -----**<br>


**==> picture [120 x 100] intentionally omitted <==**

**----- Start of picture text -----**<br>
10<br>**----- End of picture text -----**<br>


## A First Attempt: Weak Sequential Equilibrium 

## **10.1 Assessments and sequential rationality** 

t the end of Chapter 6 (Section 6.3) we showed that, although the notion of subgame-perfect equilibrium is a refinement of Nash A equilibrium, it is not strong enough to eliminate all “unreasonable” Nash equilibria. One reason for this is that a subgame-perfect equilibrium σ  allows a player’s strategy to include a strictly dominated choice at an information set that is not reached by the play induced by σ. In order to eliminate such possibilities we need to define the notion of equilibrium for dynamic games in terms of a more complex object than merely a strategy profile. 

**Definition 10.1.** Given an extensive-form game _G_ , an _assessment_ for _G_ is a pair (σ,µ) , where σ  is a profile of behavioral strategies and µ is a list of probability distributions, one for every information set, over the nodes in that information set. We call µ a _system of beliefs_ . 

The system of beliefs µ  specifies, for every information set, the beliefs − about past moves − that the relevant player would have if informed that her information set had been reached. Consider, for example, the extensive-form game of Figure 10.1. 

354 

GAME THEORY – Giacomo Bonanno 

**==> picture [295 x 270] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>c<br>s t<br>a b d e<br>x 2 y w 3 z<br>f g f g h k h k<br>z z z z z z z z<br>1 2 3 4 5 6 7 8<br>0 4 0 1 3 1 0 1<br>3 6 3 0 1 3 2 1<br>0 4 0 1 3 1 0 1<br>**----- End of picture text -----**<br>


**Figure 10.1** 

A possible assessment for this game is (σ,µ) with  _a b c f g d e h k_   _x y w z_  σ =  1 3 4 1 0 3 1 1 4  and µ =  2 1 1 1  ; note that,  8 8 8 4 4 5 5   3 3 2 2  

typically, we will not bother to include in µ the trivial probability distributions 1 over singleton information sets. The interpretation of this assessment is that 1 3 Player 1 plans to play _a_ with probability 8[, ] _[b]_[ with probability ] 8[ and ] _[c]_[ with ] 4 probability 8[; Player 2 plans to play ] _[f]_[ if her information set ][{] _x_[,] _y_[}] is reached and to mix between _d_ and _e_ with probabilities 34[ and ] 14[, respectively, if her ] decision node _t_ is reached; Player 3 plans to mix between _h_ and _k_ with 1 4 probabilities 5[ and ] 5[, respectively, if his information set ][{] _w_[,] _z_[}] is reached. Furthermore, Player 2 − if informed that her information set { _x_ , _y_ } had been 

1  _s t x y w z_  A complete specification of µ would be µ = 1 1 23 13 12 12  where _s_ is the decision node of Player 1 (the root) and _t_ is the decision node of Player 2 following choice _c_ . 

355 

## GAME THEORY – Giacomo Bonanno 

2 reached − would attach probability 3[ to Player 1 having played ] _[a ]_[(node ] _[x]_[)][and ] probability 13[ to Player 1 having played ] _[b ]_[(node ] _[y]_[); Player 3 ][−][ if informed that ] 1 his information set { _w_ , _z_ } had been reached − would attach probability 2[ to ] 1 node _w_ (that is, to the sequence of moves _cd_ ) and probability 2[ to node ] _[z ]_[(that ] is, to the sequence of moves _ce_ ). 

In order for an assessment (σ,µ) to be considered “reasonable” we will impose two requirements: 

1. The choices specified by σ  should be optimal given the beliefs specified by µ. We call this requirement _sequential rationality_ . 

2. The beliefs specified by µ should be consistent with the strategy profile σ . We call this requirement _Bayesian updating_ . 

Before we give a precise definition of these concepts, we shall illustrate them  _a b c f g d e h k_  with reference to the above assessment σ =  1 3 4 1 0 3 1 1 4   8 8 8 4 4 5 5  

 _x y w z_  and µ =  2 1 1 1  for the game of Figure 10.1. This assessment fails to  3 3 2 2  satisfy sequential rationality, because, for example,  at Player 3’s information  _h k_  set { _w,_ z} the planned mixed strategy  1 4  yields Player 3 − given her beliefs  5 5   _w_ 1 _z_ 1  − an expected payoff of 12 15 (3) + 54 (1)+ 12 15 (0) + 54 (1) = 1011 while she  2 2  could get a higher expected payoff, namely 12 (3) + 12 (0) = 1510 , with the pure strategy _h_ . This assessment also fails the rule for belief updating (Definition 8.3, Chapter 8); for example, given σ,  the prior probability that node _x_ is reached is _P_ ( _x_ ) = 18 (it is the probability with which Player 1 plays _a_ ) and the prior probability that node _y_ is reached is _P_ ( _y_ ) = 83 (the probability with which Player 1 plays _b_ ), so that updating on information { _x_ , _y_ } one gets _P_ ( _x_ |{ _x_ , _y_ }) = _P_ ({ _Px_ (, _xy_ )}) = _P_ ( _xP_ ) +( _xP_ ) ( _y_ ) = 18 +18 83 = 14 and _P_ ( _y_ |{ _x_ , _y_ }) = 34 . Thus, in order to be consistent with the rule for belief updating, Player 2’s beliefs should  _x y_  be  1 3  .  4 4  

356 

GAME THEORY – Giacomo Bonanno 

Now we can turn to the formal definitions. First we need to introduce some notation. If σ  is a profile of behavior strategies and _a_ is a choice of Player _i_ (at some information set of Player _i_ ), we denote by σ( _a_ ) the probability that σ _i_ (the strategy of Player _i_ that is part of σ) assigns to _a_ .  For example, for the game of Figure 10.1, if σ =  _a_ 1 _b_ 3 _c_ 4 1 _f g_ 0 _d_ 3 _e_ 1 _h_ 1 _k_ 4  then σ( _b_ ) = 83 ,  8 8 8 4 4 5 5  σ( _g_ ) = 0 , σ( _d_ ) = 34 , etc. Similarly, if µ is a system of beliefs and _x_ is a decision node, then we denote by µ( _x_ ) the probability that the relevant part of  _s t x y w z_  µ  assigns to _x_ . For example, if µ = 1 1 2 1 1 1  or,  written more  3 3 2 2  succinctly,  µ =  _x_ 2 _y_ 1 _w_ 1 _z_ 1  then µ( _s_ ) = 1, µ( _y_ ) = 13 , µ( _w_ ) = 12 , etc.  3 3 2 2  

Recall that _Z_ denotes the set of terminal nodes and, for every Player _i_ , π _i_ : _[Z]_ → **R** is the payoff function of Player _i._ Given a decision node _x,_ let _Z_ ( _x_ ) ⊆ _Z_ be the set of terminal nodes that can be reached starting from _x_ . For example, in the game of Figure 10.1, _Z_ ( _t_ ) = { _z_ 5, _z_ 6, _z_ 7 , _z_ 8} . Given a behavior strategy profile σ and a decision node _x,_ let **P** _x_ ,σ be the probability distribution over _Z_ ( _x_ ) induced by σ, that is, if _z_ ∈ _Z_ ( _x_ ) and _a_ 1[,...,] _am_ is the sequence of choices that leads from _x_ to _z_ then **P** _x_ ,σ[(] _z_[)] is the product of the probabilities of those choices: **P** _x_ ,σ[(] _z_[)] = σ( _a_ 1) ×σ( _a_ 2 )×...×σ( _am_ ) . For example, in the game of  _a b c f g d e h k_  Figure 10.1, if σ is the strategy profile σ =  1 3 4 1 0 3 1 1 4  and  8 8 8 4 4 5 5  _t_ is Player 2’s decision node after choice _c_ of Player 1,  then **P** _t_ ,σ ( _z_ 5 ) = σ( _d_ )σ( _h_ ) = 34 ( 15 ) = 203 . If _H_ is an information set of Player _i_ we denoted by π _i_ ( _[H]_ | σ,µ) the expected payoff of Player _i_ starting from information set _H,_ given the beliefs specified by µ at _H_ and given the choices prescribed by σ at _H_ and at the information sets that come after _H_ , that is, 

**==> picture [226 x 36] intentionally omitted <==**

For example, in the game of Figure 10.1, if 

357 

GAME THEORY – Giacomo Bonanno 

**==> picture [307 x 35] intentionally omitted <==**

then (as we computed above) 

**==> picture [386 x 58] intentionally omitted <==**

Recall that if σ is a strategy profile and _i_ is a player, then σ − _i_ denotes the profile of strategies of the players other than _i_ and we often use (σ _i_ ,σ − _i_ ) as an alternative way of denoting σ ; furthermore, if[τ] _i_[ is a strategy of Player ] _[i¸]_[ we ] denote by (τ _i_ ,σ − _i_ ) the strategy profile obtained from σ  by replacing σ _i_ with[ (and leaving everything else unchanged). ][τ] _i_ 

**Definition 10.2.** Fix an extensive-form game and an _assessment_ (σ,µ) . We say that Player _i_ ’s behavior strategy σ _i_ is _sequentially rational_ if, for every information set _H_ of Player _i_ , 

π _i_ ( _H_ | (σ _i_ ,σ− _i_ ),µ) ≥ π _i_ ( _H_ | (τ _i_ ,σ− _i_ ),µ) ,[ of Player ] _[i]_[. ] for every behavior strategy[τ] _i_ 

We say that σ is _sequentially rational_ if,  for every Player _i_ , σ _i_ is sequentially rational. 

Note that for Player _i_ ’s strategy σ _i_ to be sequential rationality it is not sufficient (although it is necessary) that at every information set _H_ of Player _i_ the choice(s) at _H_ prescribed by σ _i_ be optimal (given the choices of the other players prescribed by σ − _i_ ): we need to check if Player _i_ could improve her payoff by changing her choice(s) at _H and possibly also at information sets of hers that follow H_ . To see this, consider the game of Figure 10.2 below. 

358 

GAME THEORY – Giacomo Bonanno 

**==> picture [223 x 248] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a b<br>c c<br>1 s 2 t 0<br>1 0<br>d d<br>2<br>x y<br>e f e f<br>2 0 0 2<br>0 2 1 0<br>**----- End of picture text -----**<br>


**Figure 10.2** 

Let (σ,µ) be the assessment where σ  is the pure-strategy profile ( _a_ ,( _c_ , _e_ )) and  _s t x y_  µ =   . For Player 2 _e_ is rational at information set { _x,y_ } because,  1 0 0 1  given her belief that she is making her choice at node _y_ , _e_ gives her a payoff of 1 while _f_ would give her a payoff of 0; furthermore, at information set { _s,t_ } − given her belief that she is making her choice at node _s and given her future choice of e at_ { _x,y_ } − choice _c_ is better than choice _d_ because the former gives her a payoff of 1 while the latter a payoff of 0. However, the _strategy_ ( _c,e_ ) (while sequentially rational at { _x,y_ }) is not sequentially rational at { _s,t_ } because − given her belief that she is making her choice at node _s_ − with ( _c,e_ ) she gets a payoff of 1 but if she switched to ( _d,f_ ) she would get a payoff of 2; in other words, Player 2 can improve her payoff by changing her choice at { _s,t_ } from _c_ to _d_ and also 2 changing her future planned choice at { _x,y_ } from _e_ to _f_ . Note that the pure- 

> 2 It is possible to impose restrictions on the system of beliefs µ such that sequential rationality as defined in Definition 10.2 is equivalent to the weaker condition that, at every information set _H,_ the corresponding player cannot increase her payoff by changing her choice(s) at _H_ only. We will not discuss this condition here. The interested reader is referred to Hendon _et al_ (1996) and Perea (2002). 

359 

GAME THEORY – Giacomo Bonanno 

> strategy profile ( _a_ ,( _c_ , _e_ )) is not a Nash equilibrium: for Player 2 the unique best reply to _a_ is ( _d,f_ ). An example of a sequentially rational assessment for the game of Figure 10.3 

**==> picture [351 x 288] intentionally omitted <==**

**----- Start of picture text -----**<br>
 L M R A B c d   x y u v w <br>below is σ =  0 0 1 12 12 1 0   and µ =  14 34 15 53 51  .<br>1 R<br>3<br>1<br>L M 1<br>x 2 y<br>A B A B<br>u v 3 w<br>4<br>5 c d c d c d<br>0<br>1 3 0 3 6 4<br>2 6 3 0 4 2<br>5 2 1 2 2 2<br>Figure 10.3<br>**----- End of picture text -----**<br>


Let us first verify sequential rationality of Player 3’s strategy. At her information set { _u_ , _v_ , _w_ } , given her beliefs, _c_ gives a payoff of 15 (5) + 35 (1) + 15 (2) = 2 , while _d_ gives a payoff of 15 (2) + 35 (2) + 15 (2) = 2 . Thus _c_ is optimal (as would be _d_ and any randomization over _c_ and _d_ ). Now consider Player 2: at his information set { _x_ , _y_ } , given his beliefs and given the strategy of Player 3, _A_ gives a payoff of 14 (5) + 43 (3) = 3.5 and _B_ gives a payoff of 14 (2) + 34 (4) = 3.5 ; thus any mixture of _A_ and _B_ is optimal, in particular, the  _A B_  mixture  1 1  is optimal.  Finally, at the root, _R_ gives Player 1 a payoff of 3,  2 2  _L_ a payoff of 12 (4) + 12 (1) = 2.5 and _M_ a payoff of 12 (0) + 12 (6) = 3 ; thus _R_ is optimal (as would be any mixture over _M_ and _R_ ). 

360 

GAME THEORY – Giacomo Bonanno 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 10.E.1 of Appendix 10.E at the end of this chapter. 

## **10.2 Bayesian updating at  reached information sets.** 

The second requirement for an assessment to be “reasonable” is that the beliefs encoded in µ  should be consistent with the behavior postulated by σ,  in the sense that the rule for belief updating (Definition 8.3, Chapter 8), should be used to form those beliefs, whenever it is applicable. We shall call this rule _Bayesian updating._ 

Let _x_ be a node that belongs to information set _H_ and let **P** _root_ ,σ[(] _x_[)] be the probability that node _x_ is reached (from the root of the tree) if σ  is 3 implemented. Let **P** _root_ ,σ ( _H_ ) = ∑ **P** _root_ ,σ ( _y_ ) be the probability that information _y_ ∈ _H_ 

set _H_ is reached (that is, the probability that some node in _H_ is reached). Then Bayesian updating requires that the probability that is assigned to _x_ given the information that _H_ has been reached be given by the conditional probability **P** _root_ ,σ ( _x_ | _H_ ) = **P[P]** _rootroot_ ,σ,σ(( _Hx_ )) ; of course, this conditional probability is well defined if and only if **P** _root_ ,σ[(] _H_ ) > 0 . 

**Definition 10.3.** Consider an extensive-form game and a behavioral strategy profile σ.  We say that an information set _H_ is _reached by_ σ  if **P** _root_ ,σ[(] _H_ ) > 0 . 

> 3 That is, if ( _a_ 1[,...,] _am_ ) is the sequence of choices that leads from the root to _x_ then **P** _root_ ,σ ( _x_ ) = σ( _a_ 1) ×...×σ( _am_ ) . 

361 

GAME THEORY – Giacomo Bonanno 

For example, in the game of Figure 10.1 partially reproduced below (we  _a b c f g d e h k_  omitted the payoffs), if σ =  1 2 0 1 0 3 1 1 0  then { _x_ , _y_ } is  3 3 4 4  4 reached by σ, while { _w_ , _z_ } is not. 

**==> picture [260 x 141] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>c<br>s t<br>a b d e<br>x 2 y w 3 z<br>f g f g h k h k<br>**----- End of picture text -----**<br>


**Definition 10.4.** Given an extensive-form game and an assessment (σ,µ) , we say that (σ,µ) satisfies _Bayesian updating at reached information sets_ if, for every information set _H_ and every node _x_ ∈ _H_ , if _H_ is  reached by σ  (that is, if **P** _root_ ,σ[(] _H_ ) > 0 )  then µ( _x_ ) = **P[P]** _rootroot_ ,σ,σ(( _Hx_ )) . 

For example, in the game of Figure 10.1 partially reproduced above, the  _a b c f g d e h k_   _x y w z_  assessment σ =  1 5 3 0 1 3 1 1 0  , µ =  1 5 3 1  satisfies  9 9 9 4 4   6 6 4 4  Bayesian updating at reached information sets. In fact, we have that **P** _root_ ,σ ( _x_ ) = 19 , **P** _root_ ,σ ( _y_ ) = 59 , **P** _root_ ,σ ({ _x_ , _y_ }) = 19 + 95 = 96 , **P** _root_ ,σ ( _w_ ) = 93 ( 34 ) = 369 , **P** _root_ ,σ ( _z_ ) = 93 ( 14 ) = 363 and **P** _root_ ,σ ({ _w_ , _x_ }) = 369 + 363 = 1236 . Thus 

> 4 **P** _root_ ,σ ( _x_ ) = 13 , **P** _root_ ,σ ( _y_ ) = 32 and thus **P** _root_ ,σ ({ _x_ , _y_ }) = 13 + 23 = 1; on the other hand, **P** _root_ ,σ ( _w_ ) = σ( _c_ )σ( _d_ ) = 0( 34 ) = 0 and **P** _root_ ,σ ( _z_ ) = σ( _c_ )σ( _e_ ) = 0( 14 ) = 0 , so that **P** _root_ ,σ[({] _w_[,] _z_[})] = 0 . 

362 

GAME THEORY – Giacomo Bonanno 

**==> picture [397 x 68] intentionally omitted <==**

**Remark 10.1.** Note that the condition “Bayesian updating at reached information sets” is trivially satisfied at every information set _H_ that is _not_ 5 reached by σ,  that is, at every information set _H_ such that **P** _root_ ,σ[(] _H_ ) = 0 . 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 10.E.2 of Appendix 10.E at the end of this chapter. 

## **10.3 Weak sequential equilibrium** 

Our objective is to find a refinement of subgame-perfect equilibrium that rules out “unreasonable” equilibria. Moving from strategy profiles to assessments allowed us to judge the rationality of a choice at an information set independently of whether that information set is reached by the strategy profile under consideration: the requirement of sequential rationality rules out choices that are strictly dominated at an information set. As a first attempt we define a notion of equilibrium based on the two requirements of sequential rationality and Bayesian updating at reached information sets. 

**Definition 10.5.** A _weak sequential equilibrium_ is an assessment (σ,µ) which satisfies two requirements: (1) sequential rationality and (2) Bayesian updating at reached information sets. 

> 5 In logic a proposition of the form “if _A_ then _B_ ” ( _A_ is called the _antecedent_ and _B_ is called the _consequent_ ) is false only when _A_ is true and _B_ is false. Thus, in particular, the proposition “if _A_ then _B_ ” is true whenever _A_ is false (whatever the truth value of _B_ ). In our case the 

> antecedent is  “ **P** _root_ ,σ[(] _H_ ) > 0 ”. 

363 

GAME THEORY – Giacomo Bonanno 

Before we discuss the properties of weak sequential equilibria we illustrate the type of reasoning that one needs to go through in order to find weak sequential equilibria. Consider first the game of Figure 10.4. 

**==> picture [310 x 262] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>1 3<br>4 4<br>a b<br>1 1<br>1 A s t D 2<br>2 1<br>B C<br>x 2 y<br>E F E F<br>2 0 3 0<br>0 3 1 0<br>**----- End of picture text -----**<br>


**Figure 10.4** 

Let us see if there is a weak sequential equilibrium (σ,µ) where Player 1’s strategy in σ  is a pure strategy. The set of pure strategies of Player 1 is 

_S_ 1 = {( _A_ , _C_ ),( _B_ , _D_ ),( _B_ , _C_ ),( _A_ , _D_ )} 

The strategy of Player 1 determines the beliefs of Player 2 at her information set { _x_ , _y_ } . Let us consider the four possibilities. 

- If Player 1’s strategy is ( _A,C_ ), then Player 2’s information set { _x_ , _y_ } is reached with positive probability and the only beliefs that are consistent  _x y_  

- with Bayesian updating are   , so that − by sequential rationality −  0 1  

- Player 2 must choose _E_ . However, if Player 2’s strategy is _E_ then at node _s_ it is not sequentially rational for Player 1 to choose _A_ . Thus there is no weak sequential equilibrium where Player 1’s strategy is ( _A,C_ ). 

364 

GAME THEORY – Giacomo Bonanno 

- If Player 1’s strategy is ( _B,D_ ), then Player 2’s information set { _x_ , _y_ } is reached with positive probability and the only beliefs that are consistent  _x y_  

- with Bayesian updating are   , so that − by sequential rationality −  1 0  

Player 2 must choose _F_ . However, if Player 2’s strategy is _F_ then at node _s_ it is not sequentially rational for Player 1 to choose _B_ . Thus there is no weak sequential equilibrium where Player 1’s strategy is ( _B,D_ ). 

• If Player 1’s strategy is ( _B,C_ ), then Player 2’s information set { _x_ , _y_ } is reached (with probability 1) and the only beliefs that are consistent with  _x y_  Bayesian updating are  1 3  . Given these beliefs, Player 2’s payoff from  4 4  playing _E_ is 14 (0) + 43 (1) = 43 and her payoff from playing _F_ is 14 (3) + 43 (0) = 43 . Thus any mixed strategy is sequentially rational for Player  _E F_  2, that is, for any _p_ ∈[0,1] ,  _p_ 1− _p_  is sequentially rational. At node _s_ 

choice _B_ is sequentially rational for Player 1 if and only if the expected payoff from playing _B_ is at least 1 (which is the payoff from playing _A_ ): 2 _p_ + 0(1− _p_ ) ≥ 1, that is, _p_ ≥ 12 . At node _t_ choice _C_ is sequentially rational for Player 1 if and only if the expected payoff from playing _C_ is at least 2 (which is the payoff from playing _D_ ): 3 _p_ + 0(1− _p_ ) ≥ 2 , that is, _p_ ≥ 23 . Hence, if _p_ ≥ 23 then both _B_ and _C_ are sequentially rational. Thus we have an infinite number of weak sequential equilibria at which Player 1’s strategy 2 is ( _B,C_ ):  for every _p_ ∈ 3[,1] [ , ][(] σ[,] µ[)] is a weak sequential equilibrium, where 

**==> picture [235 x 36] intentionally omitted <==**

365 

## GAME THEORY – Giacomo Bonanno 

• If Player 1’s strategy is ( _A,D_ ), then Player 2’s information set { _x_ , _y_ } is not reached and thus, according to the notion of weak sequential equilibrium,  _E F_  any beliefs are allowed there. Let  _p_ 1− _p_  be Player 2’s strategy. From previous calculations we have that both _A_ and _D_ are sequentially rational if and only if _p_ ≤ 12 . One possibility is to set _p_ = 0; this means that Player 2 chooses the pure strategy _F_ and this is sequentially rational if and only if her beliefs are  _qx_ 1− _yq_  with 3����� _q_ payoff from + 0(1− _Fq_ ) ≥ 0����� _q_ payoff from +1(1− _Eq_ )[ , that is, ] _q_ ≥ 14 . Thus we have an infinite number of weak sequential equilibria: (σ,µ) is a weak sequential equilibrium, where 

**==> picture [344 x 36] intentionally omitted <==**

Next consider the case where 0 < _p_ ≤ 12 , so that Player 2 uses a mixed strategy. This can be sequentially rational if and only if the payoff from _E_ is equal to the payoff from _F_ , that is (using the previous calculations) if and  _x y_  only if her beliefs are  1 3  . Thus  we have an infinite number of weak  4 4  sequential equilibria: (σ,µ) is a weak sequential equilibrium, where 

**==> picture [332 x 36] intentionally omitted <==**

Next we consider the more complex game shown in Figure 10.5. 

366 

## GAME THEORY – Giacomo Bonanno 

**==> picture [387 x 331] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>a c<br>1/5 3/5<br>b 1/5<br>r 1 s t pass<br>2<br>pass 3<br>pass 2<br>2 play play<br>2 3<br>32 play 2 x 2 y d 1<br>2<br>2<br>d e e<br>A G K<br>4 u 3 v 3 2 2<br>0 0 3 3<br>2 B A B F 1 H 2<br>w 2 z<br>0   4 5 L R L R<br>0 10 0<br>0   4 5<br>2 1 0 1<br>3 2 4 3<br>2 0 3 6<br>**----- End of picture text -----**<br>


**Figure 10.5** 

For simplicity, let us limit the search to pure-strategy weak sequential equilibria. How should we proceed? The first thing to do is to see if the game itself can be simplified; in particular, one should check if there are any information sets where there is a strictly dominant choice: if there is such a choice then, no matter what beliefs the relevant player has at that information set, sequential rationality requires that choice to be selected. In the game of Figure 10.5 there is indeed such an information set, namely information set { _w_ , _z_ } of Player 2: here _L_ is strictly better than _R_ for Player 2 at both nodes, that is, _R_ is strictly dominated by _L_ as a choice. Thus we can simplify the game by (1) removing this information set, (2) converting nodes _w_ and _z_ into terminal nodes and (3) assigning to these newly created terminal nodes the payoffs associated with choice _L_ . The simplified game is shown in Figure 10.6 below. 

367 

## GAME THEORY – Giacomo Bonanno 

**==> picture [388 x 316] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>a c<br>1/5 3/5<br>b 1/5<br>r 1 s t pass<br>2<br>pass 3<br>pass 2<br>2 play play<br>2 3<br>32 play 2 x 2 y d 1<br>2<br>2<br>d e e<br>A G K<br>4 u 3 v 3 2 2<br>0 0 3 3<br>2 B A B F 1 H 2<br>0   4 5 2 0<br>0 10 0 3 4<br>0   4 5 2 3<br>Figure 10.6<br>**----- End of picture text -----**<br>


Applying the same reasoning to the simplified game of Figure 10.6, we can delete the two singleton decision nodes of Player 3 and replace one with the payoff associated with choice _F_ and the other with the payoff associated with choice _H,_ thus obtaining the further simplification shown in Figure 10.7 below. In this game there are no more information sets with strictly dominant choices. Thus we have to proceed by trial and error. Note first that, at any weak sequential equilibrium, by Bayesian updating Player 1’s beliefs must be  _r s t_  .  1 1 3   5 5 5  

368 

## GAME THEORY – Giacomo Bonanno 

**==> picture [390 x 301] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>a c<br>1/5 3/5<br>b 1/5<br>r 1 s t pass<br>2<br>pass 3<br>pass 2<br>2 play play<br>2 3<br>32 play 2 x 2 y d 1<br>2<br>2<br>d e e<br>A<br>4 u 3 v<br>0 2 0<br>2 3 4<br>B A B<br>2 3<br>0   4 5<br>0 10 0<br>0   4 5<br>**----- End of picture text -----**<br>


**Figure 10.7** 

Let us see if in the simplified game of Figure 10.7 there is a pure-strategy weak sequential equilibrium where Player 1’s strategy is “play”. When Player 1 

- _x y_  

- chooses “play” then, by Bayesian updating, Player 2’s beliefs must be  1 3  .  4 4  

- Let us first try the hypothesis that there is a weak sequential equilibrium where (Player 1’s strategy is “play” and) Player 2’s strategy is _e_ . Then, by  _u v_  

- Bayesian updating, Player 3’s beliefs must be   , making _A_ the only  1 0  

- sequentially rational choice at information set { _u_ , _v_ }. However, if Player 3’s strategy is _A_ then Player 2, at her information set { _x_ , _y_ } , gets a payoff of 14 (10) + 34 (2) = 164 from playing _d_ and a payoff of 14 (3) + 43 (4) = 154 from 

- playing _e_ . Thus _e_ is not sequentially rational and we have reached a contradiction. 

369 

GAME THEORY – Giacomo Bonanno 

- Let us now try the hypothesis that there is a weak sequential equilibrium where (Player 1’s strategy is “play” and) Player 2’s strategy is _d_ . Then, by 

 _u v_  Bayesian updating, Player 3’s beliefs must be  1 1  ; hence Player 3’s  2 2  

expected payoff from playing _A_ is 12 (2) + 12 (4) = 3 and his expected payoff from playing _B_ is 12 (0) + 12 (5) = 2.5 . Thus _A_ is the only sequentially rational choice at information set { _u,v_ }. Hence, by the previous calculations for Player 2, _d_ is indeed sequentially rational for Player 2. Thus it only remains to check if Player 1 indeed wants to choose “play”. Given the strategies _d_ and _A_ of Players 2 and 3, respectively, Player 1 gets a payoff of 2 from “pass” and a payoff of 15 (4) + 15 (4) + 53 (1) = 115 > 2 from “play”. Thus “play” is indeed sequentially rational. Thus we have found a pure-strategy weak sequential equilibrium of the game of Figure 10.7, namely 

**==> picture [333 x 37] intentionally omitted <==**

This equilibrium can be extended to a weak sequential equilibrium of the original game of Figure 10.5 by adding the choices that led to the simplified game of Figure 10.7 and arbitrary beliefs at information set { _w,z_ }: 

**==> picture [295 x 79] intentionally omitted <==**

Are there any other pure-strategy weak sequential equilibria? This question is addressed in Exercise 10.7. 

We now explore the relationship between the notion of weak sequential equilibrium and other equilibrium concepts. 

**Theorem 10.1.** Given an extensive-form game with cardinal payoffs _G_ , if (σ,µ) is a weak sequential equilibrium of _G_ then σ is a Nash equilibrium of _G_ . 

370 

GAME THEORY – Giacomo Bonanno 

In general, not every Nash equilibrium can be part of a weak sequential equilibrium. To see this, consider the extensive-form game of Figure 10.8 that reproduces the game of Figure 6.12 (Chapter 6). The pure-strategy profile ( _b,f,d_ ) is a Nash equilibrium, but it cannot be part of any weak sequential equilibrium, because − no matter what beliefs Player 3 has at her information set − choice _d_ is not sequentially rational (it is strictly dominated by _c_ at both nodes in that information set). 

**==> picture [260 x 265] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>b f<br>1<br>1<br>a e 0<br>3<br>c d c d<br>2 0 2 0<br>2 0 2 0<br>2 0 2 0<br>Figure 10.8<br>**----- End of picture text -----**<br>


Thus weak sequential equilibrium is a strict refinement of Nash equilibrium. Does it also refine the notion of subgame-perfect equilibrium? Unfortunately, the answer is negative: it is possible for (σ,µ) to be a weak sequential equilibrium without σ being a subgame-perfect equilibrium. To see this, consider the game of Figure 10.9, which reproduces Figure 10.1. 

371 

GAME THEORY – Giacomo Bonanno 

**==> picture [281 x 285] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>c<br>s t<br>a b d e<br>x 2 y w 3 z<br>f g f g h k h k<br>z z z z z z z z<br>1 2 3 4 5 6 7 8<br>0 4 0 1 3 1 0 1<br>3 6 3 0 1 3 2 1<br>0 4 0 1 3 1 0 1<br>Figure 10.9<br>**----- End of picture text -----**<br>


 _x y w z_  The assessment σ = ( _b_ ,( _f_ , _e_ ), _h_ ) with µ =   is a weak sequential  0 1 1 0  equilibrium (the reader should verify this; in particular, note that information set { _w,z_ } is not reached and thus Bayesian updating allows for arbitrary beliefs at that information set). However, ( _b_ ,( _f_ , _e_ ), _h_ ) is not a subgame-perfect equilibrium, because the restriction of this strategy profile to the proper subgame that starts at note _t_ of Player 2, namely ( _e_ , _h_ ) , is not a Nash equilibrium of that subgame: _h_ is not a best reply to _e_ . 

The relationship between the three notions of Nash equilibrium, subgameperfect equilibrium and weak sequential equilibrium is illustrated in the Venn diagram of Figure 10.10. 

372 

## GAME THEORY – Giacomo Bonanno 

## **Nash equilibria** 

**==> picture [54 x 206] intentionally omitted <==**

**==> picture [275 x 199] intentionally omitted <==**

**----- Start of picture text -----**<br>
Subgame-perfect equilibria<br>Weak sequential<br>equilibria<br>**----- End of picture text -----**<br>


**Figure 10.10** 

- Every subgame-perfect equilibrium is a Nash equilibrium. However, there are games in which there is a subgame-perfect equilibrium that is not part of any weak sequential equilibrium. For example, in the game of Figure 10.8, ( _b_ , _f_ , _d_ ) is a Nash equilibrium which is also subgame-perfect (because there are no proper subgames); however, choice _d_ is strictly dominated and thus is not sequentially rational for Player 3, no matter what beliefs he has at his information set. Thus ( _b_ , _f_ , _d_ ) cannot be part of a weak sequential equilibrium. 

- Every weak sequential equilibrium is a Nash equilibrium. However, as shown in the example of Figure 10.9, there are games in which there is a weak sequential equilibrium whose strategy is not a subgame-perfect equilibrium. 

373 

GAME THEORY – Giacomo Bonanno 

As we will see in Chapter 11, every sequential equilibrium (Definition 11.2) is a weak sequential equilibrium (Remark 11.1) and every finite extensive-form game with cardinal payoffs has at least one sequential equilibrium (Theorem 11.2); hence the following theorem is a corollary of Remark 11.1 and Theorem 11.2. 

**Theorem 10.2.** Every finite extensive-form game with cardinal payoffs has at least one weak sequential equilibrium (possibly in mixed strategies). 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 10.E.3 of Appendix 10.E at the end of this chapter. 

374 

GAME THEORY – Giacomo Bonanno 

## **Appendix 10.E: Exercises** 

## **10.E.1. Exercises for Section 10.1: Assessments and sequential rationality** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**==> picture [400 x 361] intentionally omitted <==**

**----- Start of picture text -----**<br>
Exercise 10.1 . For the game of Figure 10.1, reproduced below, check whether<br> a b c h k d e f g   x y w z <br>the assessment  σ =  18 83 84 1 0 0 1 1 0  ,  µ =  13 23 12 12   is<br>sequentially rational.<br>1 2<br>c<br>s t<br>a b d e<br>x 2 y w 3 z<br>f g f g h k h k<br>z z z z z z z z<br>1 2 3 4 5 6 7 8<br>0 4 0 1 3 1 0 1<br>3 6 3 0 1 3 2 1<br>0 4 0 1 3 1 0 1<br>**----- End of picture text -----**<br>


375 

GAME THEORY – Giacomo Bonanno 

**Exercise 10.2** . Consider the following modification of the game of Figure 10.1 obtained by replacing Player 3 with Player 1 at information set { _w_ , _z_ } (note that in the game of Figure 10.1 the payoffs of Players 1 and 3 are identical): 

**==> picture [395 x 227] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>c 2<br>a b d e<br>x 2 y w 1 z<br>f g f g h k h k<br>0 4 0 1 3 1 0 1<br>3 6 3 0 1 3 2 1<br> a b c h k d e f g   x y w z <br>Is the assessment  σ =  18 83 84 1 0 0 1 1 0  ,  µ =  13 23 12 12 <br>sequentially rational?<br>**----- End of picture text -----**<br>


**Exercise 10.3** . Consider the following game: 

**==> picture [395 x 271] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 r<br>2<br>0<br>a b 0<br>c c<br>1 s 2 t 0<br>2 0<br>1 d d 2<br>x 3 y<br>e f e f<br>2 0 0 2<br>1 0 0 2.5<br>0 4 12 0<br> a b r c d e f   s t x y <br> Is  the  assessment  σ =  0 0 1 52 53 13 23  ,  µ =  12 12 34 14 <br>**----- End of picture text -----**<br>


sequentially rational? 

376 

GAME THEORY – Giacomo Bonanno 

## **10.E.2. Exercises for Section 10.2: Bayesian updating at reached information sets.** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**==> picture [400 x 69] intentionally omitted <==**

 _a b r c d e f_  **Exercise 10.5** .  In the following game, let σ =  2 1 7 1 0 1 2  . Find  10 10 10 3 3  

all the systems of beliefs which, combined with σ,  yield assessments that satisfy Bayesian updating at reached information sets. 

**==> picture [221 x 264] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>r<br>2<br>0<br>a b<br>0<br>c c<br>1 s 2 t 0<br>2 0<br>1 d d 2<br>x 3 y<br>e f e f<br>2 0 0 2<br>1 0 0 2.5<br>0 4 12 0<br>**----- End of picture text -----**<br>


377 

GAME THEORY – Giacomo Bonanno 

## **10.E.3. Exercises for Section 10.3: Weak Sequential Equilibrium.** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 10.6** .  Find all the pure-strategy weak sequential equilibria of the following game: 

**==> picture [241 x 203] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>1 1<br>2 2<br>a b<br>1 1<br>1 1<br>A s t D<br>1 1<br>B C<br>x 2 y<br>E F E F<br>1 0 2 1<br>2 0 0 0<br>**----- End of picture text -----**<br>


**Exercise 10.7** .  In the game of Figure 10.7, reproduced below, is there a purestrategy weak sequential equilibrium where Player 1 chooses “pass”? 

**==> picture [304 x 235] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>a c<br>1/5 3/5<br>b 1/5<br>r 1 s t pass<br>2<br>pass 3<br>pass 2<br>2 play play<br>2 3<br>32 play 2 x 2 y d 1<br>2<br>2<br>d e e<br>A<br>4 u 3 v<br>0 2 0<br>2 B A B 3 4<br>2 3<br>0   4 5<br>0 10 0<br>0   4 5<br>**----- End of picture text -----**<br>


378 

GAME THEORY – Giacomo Bonanno 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

## **Exercise 10.8** ( **Challenging Question)** . 

Player 1 can take action _C_ or _L_ and Player 2 can take action _c_ or _f_ . The von Neumann-Morgenstern payoffs are as follows: 

**==> picture [250 x 114] intentionally omitted <==**

The game, however, is more complex than the above strategic form. Player 1 moves first and chooses between _C_ and _L_ . He then sends an e-mail to Player 2 telling her truthfully what choice he made. However, it is commonly known between the two that a hacker likes to intercept e-mails and change the text. The hacker is a computer program that, with probability (1−ε), leaves the text unchanged and, with probability ε,  changes the sentence “I chose _C_ ” into the sentence “I chose _L_ ” and the sentence “I chose _L_ ” into the sentence “I chose _C_ ”. This is commonly known. The value of ε  is also commonly known. Assume 1 that ε ∈(0, 4 ) . 

## **(a)** Draw the extensive-form game. 

- **(b)** Find all the pure-strategy weak sequential equilibria. 

- **(c)** Are there any weak sequential equilibria (pure or mixed) in which Player 2, when he receives a message from Player 1 saying “I chose L” plays _f_ with probability 1? 

379 

GAME THEORY – Giacomo Bonanno 

## **Appendix 10.S: Solutions to exercises** 

**==> picture [343 x 35] intentionally omitted <==**

**==> picture [272 x 40] intentionally omitted <==**

**==> picture [400 x 62] intentionally omitted <==**

- at Player 2’s node _t,_ given Player 3’s strategy, _d_ gives Player 2 a payoff of  1 while _e_ gives a payoff of 2; thus _e_ is sequentially rational; 

- given µ,  at information set { _x,y_ }, _f_ gives Player 2 a payoff of 13 (3) + 32 (3) = 3 while _g_ gives 13 (6) + 32 (0) = 2 ; thus _f_ is sequentially rational; 

- given µ,  at information set { _w,z_ }, _h_ gives Player 3 a payoff of 12 (3) + 12 (0) = 1.5 , while _k_ gives 1; thus _h_ is sequentially rational. 

**Exercise 10.2** .  It might seem that the answer is the same as in the previous exercise, because the calculations at the various information sets remain the same; however, in this game checking sequential rationality at the root involves checking whether, given the strategy of Player 2 (namely ( _f,e_ )), Player 1 can increase his payoff by changing his _entire strategy_ , that is by changing his choices at both the root and at information set { _w,z_ }. Indeed, if Player 1  _a b c h k_   _a b c h k_  changes his strategy from  18 83 84 1 0  to  0 0 1 0 1  his payoff  _a b c h k_  increases from 0 to 1. Hence  1 3 4 1 0  is not sequentially rational at  8 8 8  the root. 

380 

GAME THEORY – Giacomo Bonanno 

**Exercise 10.3** .  The game under consideration is the following: 

**==> picture [346 x 246] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 r<br>2<br>0<br>a b 0<br>c c<br>1 s 2 t 0<br>2 0<br>1 d d 2<br>x 3 y<br>e f e f<br>2 0 0 2<br>1 0 0 2.5<br>0 4 12 0<br> a b r c d e f   s t x y <br>The assessment σ =  0 0 1 52 53 13 23  ,  µ =  12 12 34 14   is<br>**----- End of picture text -----**<br>


sequentially rational, as the following calculations show. 

- At Player 3’s information set { _x,y_ }, _e_ gives Player 3 a payoff of 34 (0) + 14 (12) = 3 and _f_ a payoff of 34 (4) + 14 (0) = 3 ; thus both _e_ and _f_ are  _e f_  

- optimal and so is any mixture of _e_ and _f_ ; in particular, the mixture  1 2  .  3 3  

- At Player 2’s information set { _s,t_ }, _c_ gives Player 2 a payoff of 12 (2) + 12 (0) = 1 and (given the strategy of Player 3) _d_ a payoff of 12 13 (1) + 23 (0)+ 12  13 (0) + 32 ( 25 ) = 1; thus both _c_ and _d_ are optimal and so is  _c d_  

- any mixture of _c_ and _d;_ in particular the mixture  2 3  .  5 5  

- At the root, _r_ gives Player 1 a payoff of 2 and (given the strategies of Players 2 and 3) _a_ gives a payoff of 52 (1) + 53 13 (2) + 23 (0) = 54 and _b_ a payoff of 52 (0) + 35 13 (0) + 32 (2) = 54 . Thus _r_ is sequentially rational. 

381 

GAME THEORY – Giacomo Bonanno 

## **Exercise 10.4** . The game under consideration is 

**==> picture [230 x 210] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>c<br>s t<br>a b d e<br>x 2 y w 3 z<br>f g f g h k h k<br>z z z z z z z z<br>1 2 3 4 5 6 7 8<br>0 4 0 1 3 1 0 1<br>3 6 3 0 1 3 2 1<br>0 4 0 1 3 1 0 1<br>**----- End of picture text -----**<br>


 _x y w z_  The system of beliefs is µ =  1 3 3 1  .  In fact, we have that  4 4 4 4  **P** _root_ ,σ ( _x_ ) = 18 , **P** _root_ ,σ ( _y_ ) = 83 , **P** _root_ ,σ ({ _x_ , _y_ }) = 18 + 83 = 84 , **P** _root_ ,σ ( _w_ ) = 84 ( 43 ) = 83 , **P** _root_ ,σ ( _z_ ) = 84 ( 14 ) = 81 and **P** _root_ ,σ ({ _w_ , _x_ }) = 83 + 18 = 84 . Thus 

**==> picture [149 x 176] intentionally omitted <==**

382 

GAME THEORY – Giacomo Bonanno 

**Exercise 10.5** .  The game under consideration is 

**==> picture [154 x 185] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 r<br>2<br>0<br>a b 0<br>c c<br>1 s 2 t 0<br>2 0<br>1 d d 2<br>x 3 y<br>e f e f<br>2 0 0 2<br>1 0 0 2.5<br>0 4 12 0<br>**----- End of picture text -----**<br>


 _a b r c d e f_  Let σ =  2 1 7 1 0 1 2  . Since only information set { _s_ , _t_ } is reached  10 10 10 3 3  by σ, no restrictions are imposed on the beliefs at information set { _x_ , _y_ } . Thus,  _s t x y_  for every _p_ such that 0 ≤ _p_ ≤ 1 ,  the system of beliefs µ =  2 1 −   3 3 _p_ 1 _p_  

combined with σ yields an assessment that satisfies Bayesian updating at reached information sets. 

**Exercise 10.6** . The game under consideration is 

**==> picture [252 x 213] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>1 1<br>2 2<br>a b<br>1 1<br>1 1<br>A s t D<br>1 1<br>B C<br>x 2 y<br>E F E F<br>1 0 2 1<br>2 0 0 0<br>**----- End of picture text -----**<br>


383 

GAME THEORY – Giacomo Bonanno 

We restrict attention to pure strategies. First of all, note that − for Player 1 − _A_ is sequentially rational no matter what strategy Player 2 chooses and, similarly, _C_ is sequentially rational no matter what strategy Player 2 chooses.  The strategy of Player 1 determines the beliefs of Player 2 at her information set { _x_ , _y_ } . Let us consider the four possibilities (recall that _S_ 1 = {( _A_ , _C_ ),( _B_ , _D_ ),( _B_ , _C_ ),( _A_ , _D_ )} ). 

- If Player 1’s strategy is ( _A,C_ ), then Player 2’s information set { _x_ , _y_ } is reached with positive probability and the only beliefs that are consistent  _x y_  

- with Bayesian updating are   , so that both _E_ and _F_ are sequentially  0 1  

- rational for Player 2. By our preliminary observation it follows that  _x y_  

- (( _A_ , _C_ ), _E_ ) with  beliefs   is a weak sequential equilibrium  and so is  0 1   _x y_  

- (( _A_ , _C_ ), _F_ ) with  beliefs   .  0 1  

- If Player 1’s strategy is ( _B,D_ ), then Player 2’s information set { _x_ , _y_ } is reached with positive probability and the only beliefs that are consistent  _x y_  

- with Bayesian updating are   , so that − by sequential rationality −  1 0  

Player 2 must choose _E_ . However, if Player 2’s strategy is _E_ then at node _t_ it is not sequentially rational for Player 1 to choose _D_ . Thus there is no purestrategy weak sequential equilibrium where Player 1’s strategy is ( _B,D_ ). 

• If Player 1’s strategy is ( _B,C_ ), then Player 2’s information set { _x_ , _y_ } is reached (with probability 1) and the only beliefs that are consistent with  _x y_  Bayesian updating are  1 1  . Given these beliefs, _E_ is the only  2 2  sequentially rational choice for Player 2 (her payoff from playing _E_ is 12 (2) + 12 (0) = 1 , while her payoff from playing _F_ is 0). Thus (( _B_ , _C_ ), _E_ ) with  _x y_  beliefs  1 1  is a weak sequential equilibrium.  2 2  

- If Player 1’s strategy is ( _A,D_ ), then Player 2’s information set { _x_ , _y_ } is not reached and thus, according to the notion of weak sequential equilibrium, any beliefs are allowed there. In order for _D_ to be sequentially rational for Player 1 it must be that Player 2’s pure strategy is _F._ In order for _F_ to be 

384 

GAME THEORY – Giacomo Bonanno 

**==> picture [382 x 33] intentionally omitted <==**

**==> picture [330 x 33] intentionally omitted <==**

Summarizing, there are four pure-strategy weak sequential equilibria: 

**==> picture [390 x 70] intentionally omitted <==**

**Exercise 10.7** .  The game under consideration is 

**==> picture [289 x 223] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>a c<br>1/5 3/5<br>b 1/5<br>r 1 s t pass<br>2<br>pass 3<br>pass 2<br>2 play play<br>2 3<br>32 play 2 x 2 y d 1<br>2<br>d e e 2<br>A<br>4 u 3 v<br>0 2 0<br>2 B A B 3 4<br>2 3<br>0   4 5<br>0 10 0<br>0   4 5<br>**----- End of picture text -----**<br>


When Player 1’s strategy is “pass” then it is much easier to construct a weak sequential equilibrium, because there are no restrictions on the beliefs at the  _x y_  information sets of Players 2 and 3. For example, we can choose beliefs    0 1  for Player 2, which make _e_ the only sequentially rational choice, and beliefs  _u v_    for Player 3, which make _B_ the only sequentially rational choice. It  0 1 only remains to check sequential rationality of “pass”: if Player 1 chooses “pass” 

385 

GAME THEORY – Giacomo Bonanno 

he gets a payoff of 2, while if he chooses “play” he gets a payoff of 15 (0) + 15 (2) + 53 (0) = 25 < 2 , so that “pass” is indeed the better choice. Thus we have found the following weak sequential equilibrium (note, however, that  _pass play d e A B_  there are several weak sequential equilibria): σ =   ,  1 0 0 1 0 1   _r s t x y u v_  µ =  1 1 3 0 1 0 1 .  5 5 5  

**Exercise 10.8** .  [Challenging question]. 

**(a)** The extensive form is as follows: 

**==> picture [331 x 245] intentionally omitted <==**

**----- Start of picture text -----**<br>
4 4<br>4 c Hacker c 4<br>C L<br>(1−ε) ε<br>6 f f 6<br>C<br>3 3<br>2 1 2<br>3<br>1 c L 3<br>c<br>1<br>C L<br>5 ε (1−ε)<br>f Hacker<br>2 f 5<br>2<br>**----- End of picture text -----**<br>


- **(b)** Let us consider the pure strategies of Player 1. If Player 1 plays _L_ then Player 2 assigns probability 1 to the bottom node of each information set and responds with _f_ with probability 1, but this makes Player 1 want to 6 

- deviate to _C_ to get a payoff of 6. Thus there is no pure-strategy sequential 

> 6 In other words, if Player 1 plays _L,_ then Bayesian updating requires Player 2 to assign probability 1 to the bottom node of each information set and then sequential rationality requires Player 2 to play _f_ at each information set, so that ( _L,_ ( _f,f_ )) is the only candidate for a weak sequential equilibrium where Player 1 plays _L._ But _L_ is not a best reply to ( _f,f_ ) and thus ( _L,_ ( _f,f_ )) is not a Nash equilibrium and hence cannot be part of a weak sequential equilibrium. 

386 

GAME THEORY – Giacomo Bonanno 

equilibrium where Player 1 plays _L_ . On the other hand, if Player 1 plays _C_ , then Player 2 assigns probability 1 to the top node of each information set and thus sequential rationality requires her to respond with _c_ at each information set, which makes playing _C_ optimal for Player 1. Thus ( _C,_ ( _c_ , _c_ )), with beliefs that assign probability one to the top node of each information set, is the only pure-strategy weak sequential equilibrium. 

- **(c)** Suppose that Player 2 plays _f_ after reading the message “I chose _L_ ”, that is, at her information set on the right. We know from the argument in part (b) that there are no equilibria of this kind in which Player 1 chooses a pure strategy, so Player 1 must be playing a mixed strategy. For him to be willing to do so, he must receive the same payoff from playing _C_ or _L_ . If we let _p_ be the probability with which Player 2 plays _c_ if she receives the message “I chose _C_ ”, then 1 is indifferent when (the symbol ⇔ stands for ‘if and only if’) 

**==> picture [334 x 35] intentionally omitted <==**

1 1 Since ε ∈(0, 4 ) , _p_ ∈( 2[,1] ) , so Player 2 randomizes after reading “I chose _C_ ”. For Player 2 to be willing to do this, she must be indifferent between _c_ and _f_ in this event. Let _q_ ∈ (0,1) be the probability with which Player 1 plays _C_ (so that 1− _q_ is the probability of _L_ ); then Bayesian updating (1− ε) _q_ requires that Player 2 assign probability to the top node (1− ε) _q_ + ε(1− _q_ ) ε(1− _q_ ) of her information set on the left and probability to the (1− ε) _q_ + ε(1− _q_ ) 

bottom node. Then, for Player 2, the expected payoff from playing _c_ at the information set on the left is 

(1− ε) _q_ ε(1− _q_ ) π2 ( _c_ ) = 4 + 1 and the expected payoff (1− ε) _q_ + ε(1− _q_ ) (1− ε) _q_ + ε(1− _q_ ) (1− ε) _q_ ε(1− _q_ ) from playing _f_ is π2 ( _f_ ) = 3 + 2 . Player 2 (1− ε) _q_ + ε(1− _q_ ) (1− ε) _q_ + ε(1− _q_ ) is indifferent if these two are equal, that is if 4 _q_ (1− ε) + (1− _q_ )ε = 3 _q_ (1− ε) + 2(1− _q_ )ε , which is true if and only if _q_ = ε . 

387 

GAME THEORY – Giacomo Bonanno 

We have now specified behavior at all information sets. To ensure that the specified behavior is an equilibrium, we need to check that _f_ is optimal for Player 2 if she receives the message “I chose _L_ ”. This will be true if 

**==> picture [216 x 60] intentionally omitted <==**

Since we have assumed that ε < 14 , Player 2 strictly prefers to play _f_ after receiving the message “I chose _L_ ”. Thus we have constructed the following weak sequential equilibrium: 

**==> picture [237 x 33] intentionally omitted <==**

**==> picture [359 x 62] intentionally omitted <==**

**==> picture [341 x 48] intentionally omitted <==**

- Player 2’s beliefs at the information set on the left assign ε(1− ε) = 1 1 

- probability 2 to the top node and probability 2 ε(1− ε) + ε(1− ε) 

- to the bottom node and her beliefs at the information set on the 2 

- ε 

- right assign probability ε2 + (1− ε)2 to the top node and (1− ε)2 

- probability ε2 + (1− ε)2 to the bottom node. 

388 

GAME THEORY – Giacomo Bonanno 

**==> picture [120 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>**----- End of picture text -----**<br>


**==> picture [120 x 100] intentionally omitted <==**

**----- Start of picture text -----**<br>
11<br>**----- End of picture text -----**<br>


## Sequential Equilibrium 

## **11.1 Consistent assessments** 

he stated goal at the beginning of Chapter 10 was to seek a refinement of the notion of subgame-perfect equilibrium that would rule out T strictly dominated choices at unreached information sets.  The notion of weak sequential equilibrium  achieved the goal of ruling out strictly dominated choices, but turned out not to be a refinement of subgame-perfect equilibrium. As shown at the end of Section 10.3 (Chapter 10), it is possible for the strategy profile in a weak sequential equilibrium  not to be a subgameperfect equilibrium. The reason for this is that the only restriction on beliefs that is incorporated in the notion of weak sequential equilibrium is Bayesian updating at reached information sets. At an information set that is not reached by the strategy profile under consideration any beliefs whatsoever are allowed, even if those beliefs are at odds with the strategy profile. 

To see this, consider the game of Figure 11.1 and the assessment consisting of the pure-strategy profile σ = ( _c_ , _d_ , _f_ ) (highlighted as double edges) and the  _s t u_  system of beliefs that assigns probability 1 to node _u_ :   .  0 0 1  

389 

GAME THEORY – Giacomo Bonanno 

**==> picture [260 x 328] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>c<br>1<br>0<br>b<br>a 2<br>2<br>d e<br>s 3 t u<br>f g g f g<br>f<br>0 0 0 2 2 0<br>0 0 1 0 0 1<br>0 1 0 1 1 0<br>**----- End of picture text -----**<br>


**Figure 11.1** 

Since Player 3’s information set { _s,t,u_ } is not reached by σ, Bayesian updating imposes no restrictions on beliefs at that information set. However, attaching probability 1 to node _u_ is at odds with σ, because in order for node _u_ to be reached the play must have gone through Player 2’s node and there, according to σ, Player 2 should have played _d_ with probability 1, making it impossible for node _u_ to be reached. 

Thus we need to impose some restrictions on beliefs to ensure that they are consistent with the strategy profile with which they are paired (in the assessment under consideration). At reached information sets this is achieved by requiring Bayesian updating, but so far we have imposed no restriction on beliefs at unreached information sets. We want these restrictions to be “just like Bayesian updating”. Kreps and Wilson (1982) proposed a restriction on beliefs that they called _consistency_ . To motivate it, note that if σ  is a _completely mixed_ strategy profile (in the sense that σ( _a_ ) > 0, for every choice _a_ ) then the issue 

390 

GAME THEORY – Giacomo Bonanno 

disappears, because every information set is reached with positive probability and Bayesian updating yields unique beliefs at every information set. For example, in the game of Figure 11.1, if Player 1 uses the completely mixed  _a b c_  strategy  _pa pb_ 1− _pa_ − _pb_  with _pa_ , _pb_ ∈ (0,1) and _pa_ + _pb_ < 1 and Player 2 

**==> picture [400 x 34] intentionally omitted <==**

**==> picture [400 x 61] intentionally omitted <==**

In the  case of a completely mixed strategy profile σ, it is clear what it means for a system of beliefs µ to be consistent with the strategy profile σ: µ must be the unique system of beliefs obtained from σ  by applying Bayesian updating. What about assessments (σ,µ) where σ  is such that some information sets are not reached? How can we decide, in such cases, whether µ is consistent with σ? Kreps and Wilson (1982) proposed the following criterion: the assessment (σ,µ) is consistent if there is a completely mixed strategy profile σ ′  which is ′ arbitrarily close to σ and whose associated unique system of beliefs µ (obtained by applying Bayesian updating) is arbitrarily close to µ _._ In mathematics “arbitrary closeness” is captured by the notion of limit. 

**Definition 11.1.** Given an extensive game, an assessment (σ,µ) is _consistent_ if there is a sequence of completely mixed strategy profiles σ1,σ2 ,...,σ _n_ ,... such that: 

(1) the sequence converges to σ as _n_ tends to infinity, that is, limσ _n_ = σ , and _n_ →∞ (2) letting µ _n_ be the unique system of beliefs obtained from σ _n_ by using Bayesian updating, the sequence µ1,µ2 ,...,µ _n_ ,... converges to µ as _n_ tends to infinity, that is, lim µ _n_ = µ. _n_ →∞ 

For example, consider the extensive form of Figure 11.2 below and the  _s t_  following assessment: σ = ( _c_ , _d_ , _f_ ), µ =  3 5  .  8 8  

391 

## GAME THEORY – Giacomo Bonanno 

**==> picture [230 x 233] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>c<br>b<br>a<br>2<br>e<br>d<br>s 3 t<br>f g f g<br>**----- End of picture text -----**<br>


**Figure 11.2** 

**==> picture [400 x 208] intentionally omitted <==**

392 

GAME THEORY – Giacomo Bonanno 

The notion of consistent assessment (σ,µ) was meant to capture an extension of the requirement of Bayesian updating that would apply also to information sets that have zero probability of being reached (when the play of the game is according to the strategy profile σ).  Definition 11.1 is rather technical and not easy to apply. Showing that an assessment is consistent requires displaying an appropriate sequence and showing that it converges to the given assessment. This is relatively easy as compared to the considerably more difficult task of proving that an assessment is _not_ consistent: this requires showing that every possible sequence that one could construct would not converge. To see the kind of reasoning involved, consider the extensive form of Figure 11.3. 

**==> picture [328 x 241] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a<br>d<br>b c<br>T T<br>r 2 s<br>B B<br>e<br>1<br>f<br>t u 3 v<br>L R L R L R<br>**----- End of picture text -----**<br>


**Figure 11.3** 

We want to show that the following assessment is _not_ consistent: 

 _a b c d T B e f L R_   _r s t u v_  σ = 1 0 0 0 1 0 0 1 1 0  , µ =  12 12 15 52 52  . Suppose that (σ,µ) is consistent. Then there must be a sequence σ _n n_ =1,2,... of completely mixed strategies that converges to σ , whose corresponding sequence of systems of beliefs µ _n n_ =1,2,... (obtained by applying Bayesian 

393 

GAME THEORY – Giacomo Bonanno 

updating) converges to µ _. L_ et the _n_ th term of this sequence of completely mixed strategies be: 

**==> picture [283 x 34] intentionally omitted <==**

Thus _pna_ + _pnb_ + _pnc_ + _pnd_ = _pnT_ + _pnB_ = _pne_ + _pnf_ = _pnL_ + _pnR_ = 1 , _[p] nx_[∈] (0,1) for all _x x x_ ∈{ _a_ , _b_ , _c_ , _d_ , _B_ , _T_ , _e_ , _f_ , _L_ , _R_ }, lim _pn_ = 0 for _x_ ∈{ _b_ , _c_ , _d_ , _B_ , _e_ , _R_ } and lim _pn_ = 1 _n_ →∞ _n_ →∞ for _x_ ∈{ _a_ , _T_ , _f_ , _L_ } . Let us compute the corresponding system of beliefs µ _n_ 

**==> picture [293 x 52] intentionally omitted <==**

**==> picture [403 x 288] intentionally omitted <==**

contradiction. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 11.E.1 of Appendix 11.E at the end of this chapter. 

394 

GAME THEORY – Giacomo Bonanno 

## **11.2 Sequential equilibrium** 

The notion of sequential equilibrium was introduced by Kreps and Wilson (1982). 

**Definition 11.2.** Given an extensive game, an assessment (σ,µ) is _a sequential equilibrium_ if it is consistent (Definition 11.1) and sequentially rational (Definition 10.2). 

For an example of a sequential equilibrium consider the extensive game of Figure 11.4 below. 

**==> picture [142 x 248] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 R<br>3<br>1<br>L M 1<br>x 2 y<br>A B A B<br>u v 3 w<br>4<br>5 c d c d c d<br>0<br>1 3 0 3 6 4<br>2 6 3 0 4 2<br>5 2 1 2 2 2<br>Figure 11.4<br>**----- End of picture text -----**<br>


Let us show  that the following assessment is a sequential equilibrium:  _L M R A B c d_   _x y u v w_  σ =  0 0 1 1 1 1 0  and µ =  1 3 1 3 3  .  Let us first verify  2 2   4 4 7 7 7  sequential rationality of Player 3’s strategy: at her information set { _u_ , _v_ , _w_ } , given her beliefs, _c_ gives a payoff of 17 (5) + 73 (1) + 73 (2) = 2 and _d_ gives a payoff of 17 (2) + 73 (2) + 73 (2) = 2 . Thus _c_ is optimal (as would be _d_ and any randomization over _c_ and _d_ ). For Player 2, at his information set { _x_ , _y_ } , given his beliefs and given the strategy of Player 3, _A_ gives a payoff of 14 (5) + 43 (3) = 3.5 and _B_ gives a payoff of 14 (2) + 43 (4) = 3.5 ; thus any mixture of 

395 

GAME THEORY – Giacomo Bonanno 

 _A B_  _A_ and _B_ is optimal, in particular, the mixture  1 1  is optimal.  Finally, at  2 2  

the root, _R_ gives Player 1 a payoff of 3, _L_ a payoff of 12 (4) + 12 (1) = 2.5 and _M_ a payoff of 12 (0) + 12 (6) = 3 ; thus _R_ is optimal (as would be any mixture of _M_ and _R_ ). 

Next we show consistency. Consider the sequence of completely mixed  _L M R A B c d_  strategies σ _n n_ =1,2,... where σ _n_ =  1 3 1− 4 1 1 1− 1 1  . Clearly  _n n n_ 2 2 _n n_  

lim _n_ →∞σ _n_ = σ . The corresponding sequence of systems of beliefs µ _n n_ =1,2,... is given by the following constant sequence, which obviously converges to µ: 

**==> picture [360 x 53] intentionally omitted <==**

We now turn to the properties of sequential equilibria. 

**Remark 11.1.** Since consistency implies Bayesian updating at reached information sets, every sequential equilibrium is a weak sequential equilibrium. 

**Theorem 11.1** (Kreps and Wilson, 1982). Given an extensive game, if (σ,µ) is a sequential equilibrium then σ  is a subgame-perfect equilibrium. 

**Theorem 11.2** (Kreps and Wilson, 1982). Every finite extensive-form game with cardinal payoffs has at least one sequential equilibrium . 

By Theorem 11.1, the notion of sequential equilibrium achieves the objective of refining the notion of subgame-perfect equilibrium. The relationship between the various solution concepts considered so far is shown in the Venn diagram of Figure 11.5. 

396 

GAME THEORY – Giacomo Bonanno 

**==> picture [209 x 204] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nash equilibria<br>Subgame-perfect equilibr ia<br>PY<br>DT<br>fT<br>fT<br>fT<br>fT<br>eepe ILES “aaa LL Lf ffxES LAVAVAAVAVAVAVAVAVAVAVAVAVAVAVAVA'A' ESE  f meen fff fp enema  ffffefieffefe ea camean nn 0fpf  cemeencecmme LLL  fff  LLLne ermLL.<br>VIIaAAAAA LLLLLLLLLLLLZL aaah LLL LLL LLLLLL L LMALMALMALMLM AAA Sequentialequilibria \VAVAVA),\VAVAVA)\VAVAVA)\VAVAVA)\VAVAVA)\VAVAVA) OLOLOLOLOLLLLL, OLOLOLOLOLLLLL, OLOLOLOLOLLLLL, OLYOLY,OLY LOLOLLLLL,LOLOLLLL,<br>VOLVAVAVA L V AD LLLLLL LLL<br> VOL A AAA AAA A AAA AAA A A AAL S ,<br>WY<br>Weak sequential equili b ria<br>**----- End of picture text -----**<br>


**Figure 11.5** 

= a This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 11.E.2 of Appendix 11.E at the end of this chapter. 

## **11.3 Is ‘consistency’ a good notion?** 

The notion of consistency (Definition 11.1) is unsatisfactory in two respects. 

From a practical point of view, consistency is computationally hard to prove, since one has to construct a sequence of completely mixed strategies, calculate the corresponding Bayesian beliefs and take the limit of the two sequences. The larger and more complex the game, the harder it is to establish consistency. 

From a conceptual point of view, it is not clear how one should interpret, or justify, the requirement of taking the limit of sequences of strategies and beliefs. Indeed, Kreps and Wilson themselves express dissatisfaction with their definition of sequential equilibrium: 

397 

GAME THEORY – Giacomo Bonanno 

“We shall proceed here to develop the properties of sequential equilibrium as defined above; however, we do so with some doubts of our own concerning what ‘ought’ to be the definition of a consistent assessment that, with sequential rationality, will give the ‘proper’ definition of a sequential equilibrium.” (Kreps and Wilson, 1982, p. 876.) 

In a similar vein, Osborne and Rubinstein (1994, p. 225) write 

“We do not find the consistency requirement to be natural, since it is stated in terms of limits; it appears to be a rather opaque technical assumption.” 

In the next chapter we will introduce a simpler refinement of subgame-perfect equilibrium which has a clear interpretation in terms of the AGM theory of belief revision: we call it Perfect Bayesian Equilibrium. We will also show that one can use this notion to provide a characterization of sequential equilibrium that does not require the use of limits of sequences of completely mixed strategies. 

We conclude this chapter by observing that while the notion of sequential equilibrium eliminates strictly dominated choices at information sets (even if they are reached with zero probability), it is not strong enough to eliminate _weakly_ dominated choices. To see this, consider the “simultaneous” game shown in Figure 11.6. 

**==> picture [141 x 160] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>A B<br>x 2 y<br>C D C D<br>0 2 1 1<br>0 2 3 3<br>**----- End of picture text -----**<br>


**Figure 11.6** 

398 

GAME THEORY – Giacomo Bonanno 

In this game there are two Nash (and subgame-perfect) equilibria: ( _A_ , _D_ ) and ( _B_ , _C_ ). However, _C_ is a weakly dominated strategy for Player 2. The only beliefs of Player 2 that rationalize choosing _C_ is that Player 1 chose _B_ with probability 1 (if Player 2 attaches any positive probability, no matter how small, to Player 1 choosing _A_ , then _D_ is the only sequentially rational choice). Nevertheless, both Nash equilibria are sequential equilibria. For example, it is straightforward to check that the “unreasonable” Nash equilibrium σ = ( _B_ , _C_ ), _x y_  when paired with beliefs µ[]   , constitutes a sequential equilibrium.  0 1  Consistency of this assessment is easily verified by considering the sequence  _A B C D_   _x y_  σ _n_ =  1 1− 1 1− 1 1  whose associated beliefs are µ _n_ =  1 1− 1  and  _n n n n_   _n n_  sequential rationality is clearly satisfied. 

Many game theorists feel that it is “irrational” to choose a weakly dominated strategy; thus further refinements beyond sequential equilibrium have been proposed. A stronger notion of equilibrium, which is a strict refinement of sequential equilibrium,  is the notion of _trembling-hand perfect equilibrium_ . This notion, due to Reinhardt Selten (who also introduced the notion of subgameperfect equilibrium) precedes chronologically the notion of sequential equilibrium (Selten, 1975). Trembling-hand perfect equilibrium does in fact eliminate weakly dominated strategies. This topic is outside the scope of this book.7 

> 7 The interested reader is referred to van Damme (2002). 

399 

GAME THEORY – Giacomo Bonanno 

## **Appendix 11.E: Exercises** 

## **11.E.1. Exercises for Section 11.1: Consistent** 

## **assessments** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 11.1** . Consider the following extensive form. 

**==> picture [307 x 168] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>c<br>a b<br>r 2 s<br>d e d e<br>t 3 u v x 3 y<br>**----- End of picture text -----**<br>


Consider the following (partial) behavior strategy profile 

 _a b c d e_  σ =  1 3 1 1 3  .  5 5 5 4 4  

Find the corresponding system of beliefs obtained by Bayesian updating. 

400 

GAME THEORY – Giacomo Bonanno 

**Exercise 11.2** . Consider the following game. 

**==> picture [361 x 222] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>L R t<br>0 x0 x1 1 player 1's payoff<br>10 1 player 2's payoff<br>W E b<br>x2 2 x3 -1<br>-1<br>l r l r<br>-1 0 -1 1<br>0 1 1 2<br>**----- End of picture text -----**<br>


- **(a)** Write the corresponding strategic form. 

- **(b)** Find all the pure-strategy Nash equilibria. 

- **(c)** Find all the pure-strategy subgame-perfect equilibria. 

- **(d)** Which of the pure-strategy subgame-perfect equilibria can be part of a consistent assessment? Give a proof for each of your claims. 

401 

GAME THEORY – Giacomo Bonanno 

## **11.E.2. Exercises for Section 11.2: Sequential equilibrium** 

**Exercise 11.3** . Consider the following extensive-form game. For each purestrategy Nash equilibrium determine whether it is part of an assessment which is a sequential equilibrium. 

**==> picture [303 x 325] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>R<br>x 0 1 player 1's payoff<br>0 player 2's payoff<br>0 player 3's payoff<br>L M<br>l<br>0 x 1 2 x 2<br>1<br>0<br>r l r<br>0<br>0<br>x 3 3 x 4<br>0<br>a b a b<br>0 0 2 0<br>1 1 2 0<br>1 0 1 0<br>**----- End of picture text -----**<br>


402 

GAME THEORY – Giacomo Bonanno 

**Exercise 11.4** .  Consider the following game: 

**==> picture [395 x 246] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>L<br>R<br>1<br>1 F 2 H<br>A B<br>1<br>2<br>x 2 y E G 2<br>C D C D<br>w 3 z<br>L M M<br>L<br>1 0 0 2<br>0 1 2 0<br>0 2 2 0 2 0 0 2<br>3 2 3 1<br>1 0 3 2<br>**----- End of picture text -----**<br>


- **(a)** Find three subgame-perfect equilibria. [Use pure strategies wherever possible.] 

- **(b)** For each of the equilibria you found in part (a),  explain if it can be written as part of a weak sequential equilibrium. 

- **(c)** Find a sequential equilibrium. [Use pure strategies wherever possible.] 

403 

GAME THEORY – Giacomo Bonanno 

**Exercise 11.5** .  An electric circuit connects two switches and a light. One switch is in Room 1, the second switch is in Room 2 and the light is in Room 3. Player 1 is in Room 1, Player 2 in Room 2 and Player 3 in Room 3. The two switches are now in the Off position. The light in Room 3 comes on if and only if **both** switches are in the On position. Players 1 and 2 act simultaneously and independently: each is allowed only two choices, namely whether to leave her switch in the Off position or turn it to the On position; these decisions have to be executed within one minute. If the light comes on in Room 3 then the game ends and Players 1 and 2 get $100 each while Player 3 gets $300. If the light in Room 3 stays off after one minute, then Player 3 (not knowing what the other players did) has to make a guess as to what Players 1 and 2 did (thus, for example, one possible guess is “both players left their respective switches in the Off position”). The payoffs are as follows: **(i)** if Player 3’s guess turns out to be correct then each player gets $200, **(ii)** if Player 3 makes one correct guess but the other wrong (e.g. he guesses that both Player 1 and Player 2 chose “Off” and, as a matter of fact, Player 1 chose “Off” while Player 2 chose “On”), then Player 3 gets $50, the player whose action was guessed correctly gets $100 and the remaining player gets nothing (in the previous example, Player 1 gets $100, Player 2 gets nothing and Player 3 gets $50) and **(iii)** if Player 3’s guess is entirely wrong then all the players get nothing. All the players are selfish and greedy (that is, each player only cares about how much money he/she gets and prefers more money to less) and risk neutral. 

- **(a)** Represent this situation as an extensive-form game. 

- **(b)** Write the corresponding strategic form, assigning the rows to Player 1, the columns to Player 2, etc. 

- **(c)** Find all the pure-strategy Nash equilibria. 

- **(d)** For at least one pure-strategy Nash equilibrium prove that it cannot be part of a sequential equilibrium. 

404 

GAME THEORY – Giacomo Bonanno 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

## **Exercise 11.6** . **(Challenging Question)** . 

A buyer and a seller are bargaining over an object owned by the seller. The value of the object to the buyer is known to her but not to the seller. The buyer is drawn randomly from a population with the following characteristics: the fraction λ value the object at $ _H_ while the remaining fraction value the object at $ _L_ , with _H_ > _L_ > 0. The bargaining takes place over two periods. In the first period the seller makes a take-it-or-leave-it offer (i.e. names the price) and the buyer accepts or rejects. If the buyer accepts, the transaction takes place and the game ends. If the buyer rejects, then the seller makes a new take-it-orleave-it offer and the buyer accepts or rejects. In either case the game ends. Payoffs are as follows: (1) if the seller’s offer is accepted (whether it was made in the first period or in the second period), the seller’s payoff is equal to the price agreed upon and the buyer’s payoff is equal to the difference between the value of the object to the buyer and the price paid; (2) if the second offer is rejected both players get a payoff of 0. Assume that both players discount period 2 payoffs with a discount factor δ ∈ (0,1), that is, from the point of view of period 1, getting $ _x_ in period 2 is considered to be the same as getting $δ _x_ in period 1. For example, if the seller offers price _p_ in the first period and the offer is accepted, then the seller’s payoff is _p_ , whereas if the same price _p_ is offered and accepted in the second period, then the seller’s payoff, viewed from the standpoint of period 1, is δ _p_ .  Assume that these payoffs are von NeumannMorgenstern payoffs. 

- **(a)** Draw the extensive form of this game for the case where, in both periods, the seller can only offer one of two prices: $10 or $12; assume further that _H_ = 20, _L_ = 10, δ = 34 and λ = 23[. ][Nature moves first and selects the value ] for the buyer; the buyer is informed, while the seller is not. It is common knowledge between buyer and seller that Nature will pick _H_ with probability λ and _L_ with probability (1−λ). 

- **(b)** For the game of part (a) find a pure-strategy  sequential equilibrium. Prove that what you suggest is indeed a  sequential equilibrium. 

405 

GAME THEORY – Giacomo Bonanno 

## **Appendix 11.S:  Solutions to exercises** 

**Exercise 11.1** .  The extensive form under consideration is 

**==> picture [264 x 144] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>c<br>a b<br>r 2 s<br>d e d e<br>t 3 u v x 3 y<br>**----- End of picture text -----**<br>


**==> picture [400 x 141] intentionally omitted <==**

**==> picture [156 x 33] intentionally omitted <==**

406 

GAME THEORY – Giacomo Bonanno 

**Exercise 11.2** .  The game under consideration is 

**==> picture [287 x 177] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>L R t<br>0 x0 x1 1 player 1's payoff<br>10 1 player 2's payoff<br>W E b<br>x2 2 x3 -1<br>-1<br>l r l r<br>-1 0 -1 1<br>0 1 1 2<br>**----- End of picture text -----**<br>


- **(a)** The corresponding strategic form is as follows: 

## Player 2 

|||Player|2||
|---|---|---|---|---|
|_L_<br>Player<br>_R_<br>1<br>_W_<br>_E_|_tl_|_tr_|_bl_|_br_|
||0,10|0,10|0,10|0,10|
||1 , 1|1 , 1|−1,−1|−1,−1|
||−1, 0|0 , 1|−1, 0|0 , 1|
||−1,1|1,2|−1,1|1,2|



- **(b)** The pure-strategy Nash equilibria are: ( _L, bl_ ),  ( _R, tl_ ),  ( _R, tr_ ),  ( _E, tr_ ),  ( _E, br_ ). 

- **(c)** There is only one proper subgame, namely the one that starts at node _x_ 1 ; in that subgame the unique Nash equilibrium is _t._ Thus only the following are subgame-perfect equilibria: ( _R, tl_ ),  ( _R, tr_ ),  ( _E, tr_ ). 

- **(c)** Each of the above subgame-perfect equilibria can be part of a consistent  _x_ 2 _x_ 3  

- assessment. Let σ = ( _R_ , _tl_ ), µ =  1 1  ; this assessment is consistent as the  2 2  

following sequences of completely mixed strategies and corresponding system of beliefs show ( _n_ = 1,2,... ): 

407 

GAME THEORY – Giacomo Bonanno 

**==> picture [381 x 50] intentionally omitted <==**

Clearly lim _n_ →∞ σ _n_ = σ and lim _n_ →∞ µ _n_ = µ. 

 _x_ 2 _x_ 3  Let σ = ( _R_ , _tr_ ), µ =  1 1  ; this assessment is consistent as the following  2 2  sequences of completely mixed strategies and corresponding system of  _L W E R b t l r_  beliefs show: σ _n_ =  1 1 1 1− 3 1 1− 1 1 1− 1  ,  _n n n n n n n n_  

**==> picture [360 x 51] intentionally omitted <==**

 _x_ 2 _x_ 3  Let σ = ( _E_ , _tl_ ), µ =   ; this assessment is consistent as the following  0 1  sequences of completely mixed strategies and corresponding beliefs show: 

**==> picture [381 x 51] intentionally omitted <==**

Clearly lim _n_ →∞ σ _n_ = σ and lim _n_ →∞ µ _n_ = µ. 

408 

GAME THEORY – Giacomo Bonanno 

**Exercise 11.3** .  The game under consideration is the following: 

**==> picture [222 x 239] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>R<br>x 0 1 player 1's payoff<br>0 player 2's payoff<br>0 player 3's payoff<br>L M<br>l<br>0 x 1 2 x 2<br>1<br>0<br>r l r<br>0<br>0<br>x 3 3 x 4<br>0<br>a b a b<br>0 0 2 0<br>1 1 2 0<br>1 0 1 0<br>**----- End of picture text -----**<br>


## **(a)** The corresponding strategic form is: 

**Player 2 Player 2** 

||**Player 2**<br>|**Player 2**<br>|**Player 2**|**Player 2**|
|---|---|---|---|---|
|_R_<br>**Player**_M_<br>**1**<br>_L_|_l_<br>_r_<br>**1  ,  0  ,  0**<br>1  ,  0  ,  0<br>_R_<br>0  ,  1  ,  1<br>**2  ,  2  ,  1**<br>_M_<br>0  ,  1  ,  0<br>0  ,  0  ,  0<br>_L_||_l_<br>_r_||
||**1  ,  0  ,  0**|1  ,  0  ,  0|**1  ,  0  ,  0**|**1  ,  0  ,  0**|
||0  ,  1  ,  1|**2  ,  2  ,  1**|0  ,  1  ,  0|0  ,  0  ,  0|
||0  ,  1  ,  0|0  ,  0  ,  0|0  ,  1  ,  0|0  ,  0  ,  0|



**Player 3** chooses _a_ 

**Player 3** chooses _b_ 

- **(b)** The pure-strategy Nash equilibria are: ( _R,l,a_ ), ( _M,r,a_ ), ( _R,l,b_ ) and ( _R,r,b_ ). They are all subgame perfect because there are no proper subgames.  ( _R,l,b_ ) and ( _R,r,b_ ) cannot be part of a sequential equilibrium because _b_ is a strictly dominated choice at Player 3’s information set and, therefore, ( _R,l,b_ ) and ( _R,r,b_ ) would violate sequential rationality (with any system of beliefs). On the other hand, both ( _R,l,a_ ) and ( _M,r,a_ ) can be part of an assessment which is a sequential equilibrium. 

409 

## GAME THEORY – Giacomo Bonanno 

First we show that σ = ( _R,l,a_ ) together with the system of beliefs  _x_ 1 _x_ 2 _x_ 3 _x_ 4  µ =  2 1 1 0  is a sequential equilibrium. Consider the sequence of  3 3  completely mixed strategy profiles whose _n_ th term is  _L M R l r a b_  σ _n_ =  2 1 1− 3 1− 1 1 1− 1 1  . Clearly lim _n_ →∞σ _n_ = σ . The  _n n n n n n n_  

th corresponding Bayesian system of beliefs has _n_ term 

**==> picture [347 x 57] intentionally omitted <==**

Clearly lim µ _n_ = µ. Thus the assessment is consistent (Definition 11.1). _n_ →∞ Sequential rationality is easily checked: given the strategy profile and the system of beliefs, (1) for Player 3, _a_ yields 1, while _b_ yields 0, (2) for Player 2, _l_ yields 1, while _r_ yields 23 (0) + 13 (2) = 32 and  (3) for Player 1, _R_ yields 1, while _L_ and M yield 0. 

 _x_ 1 _x_ 2 _x_ 3 _x_ 4  Next we show that σ = ( _M,r,a_ ) together with µ =   is a  0 1 0 1  sequential equilibrium. Consider the sequence of completely mixed strategy profiles whose _n_ th term is σ _n_ =  _L_ 1 1 _M_ − 1 _R_ 1 _l_ 1 1− _r_ 1 1− _a_ 1 _b_ 1  . Clearly  2 _n n_ 2 _n n n n n_  th limσ _n_ = σ . The corresponding Bayesian system of beliefs has _n_ term _n_ →∞ 

**==> picture [303 x 58] intentionally omitted <==**

Clearly lim µ _n_ = µ. Thus the assessment is consistent (Definition 11.1). _n_ →∞ Sequential rationality is easily checked: given the strategy profile and the system of beliefs, (1) for Player 3, _a_ yields 1, while _b_ yields 0, (2) for Player 2, _l_ yields 1, while _r_ yields 2 and  (3) for Player 1, _M_ yields 2, while _R_ yields 1 and _L_ yields 0. 

410 

GAME THEORY – Giacomo Bonanno 

**Exercise 11.4** .  The game under consideration is the following: 

**==> picture [324 x 202] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>L R<br>1<br>1 F 2 H<br>A B 1<br>2<br>x 2 y E G 2<br>C D C D w 3 z<br>L M L M<br>1 0 0 2<br>0 1 2 0<br>0 2 2 0 2 0 0 2<br>3 2 3 1<br>1 0 3 2<br>**----- End of picture text -----**<br>


**(a)** First we solve the subgame on the left, whose strategic form is: 

|_A_<br>_B_<br>Player<br>1|_C_<br>_D_<br>Player  2|_C_<br>_D_<br>Player  2|
|---|---|---|
||1,0|0,1|
||0,2|2,0|



There is no pure-strategy Nash equilibrium. Let _p_ be the probability of _A_ and _q_ the probability of _C_ . Then at a Nash equilibrium it must be that _q_ = 2(1− _q_ ) and  _A B C D_  − 2(1 _p_ ) = _p_ . Thus there is a unique Nash equilibrium given by  2 1 2 1   3 3 3 3  with an expected payoff of 23[ for both players.  ] 

Next consider the subgame on the right. In this subgame the following are pure-strategy Nash equilibria: ( _F,H,M_ ) (where Player 1’s payoff is 1), ( _E,L,H_ ) (where Player 1’s payoff is 2), and ( _E,L,G_ ) (where Player 1’s payoff is 2). Thus the following are subgame-perfect equilibria: 

**==> picture [243 x 37] intentionally omitted <==**

411 

GAME THEORY – Giacomo Bonanno 

**==> picture [246 x 86] intentionally omitted <==**

**==> picture [400 x 79] intentionally omitted <==**

**==> picture [376 x 37] intentionally omitted <==**

sequential equilibrium, because – given that Player 3 chooses _L_ − _H_ is not a sequentially rational choice for Player 2 at his singleton node. 

**==> picture [377 x 75] intentionally omitted <==**

**==> picture [400 x 91] intentionally omitted <==**

**==> picture [315 x 37] intentionally omitted <==**

**==> picture [365 x 34] intentionally omitted <==**

Sequential rationality is easily verified. 

412 

## GAME THEORY – Giacomo Bonanno 

**Exercise 11.5** . **(a)** The extensive form is as follows, where FF means 1Off-2Off, FN means 1Off-2On, etc. 

**==> picture [384 x 219] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>Off On<br>v 2 w<br>Off On Off On<br>x y 3 z<br>100<br>FF FN NF FF FN NF FF FN NF 100300<br>200 100 0 100 200 0 0 0 200<br>200 0 100 0 200 0 100 0 200<br>200 50 50 50 200 0 50 0 200<br>**----- End of picture text -----**<br>


## **(b)** The corresponding strategic form is as follows: 

|**_On_**<br>**_Off_**<br>**Player 1**|**_On_**<br>**_Off_**<br>**Player 2**|**_On_**<br>**_Off_**<br>**Player 2**|
|---|---|---|
||**100 ,100 ,300**|**200 ,200 ,200**|
||**0 ,0 ,0**|**0 ,100 ,50**|



**Player 3: 1On-2Off** 

|**_On_**<br>**_Off_**<br>**Player 1**|**_On_**<br>**_Off_**<br>**Player 2**|**_On_**<br>**_Off_**<br>**Player 2**|
|---|---|---|
||**100 ,100 ,300**|**0 ,0 ,0**|
||**200 ,200 ,200**|**100 ,0 ,50**|



**Player 3: 1Off-2On** 

|**_On_**<br>**_Off_**<br>**Player 1**|**_On_**<br>**_Off_**<br>**Player 2**|**_On_**<br>**_Off_**<br>**Player 2**|
|---|---|---|
||**100 ,100 ,300**|**0 ,100 ,100**|
||**100 ,0 ,50**|**200 ,200 ,200**|



**Player 3: both Off** 

413 

GAME THEORY – Giacomo Bonanno 

- **(c)** The Nash equilibria are highlighted in the strategic form: ( _On, Off,_ 1 _On-_ 2 _Off_ ), ( _Off, On,_ 1 _Off_ -2 _On_ ), ( _On, On, both-Off_ ) and ( _Off, Off, both-Off_ ). 

- **(d)** ( _On, On, both-Off_ ) cannot be part of a sequential equilibrium. First of all, for Player 3 ‘ _both-Off’_ is a sequentially rational choice only if Player 3 attaches (sufficiently high) positive probability to node _x._ However, consistency does not allow beliefs with µ( _x_ ) > 0. To see this, consider a sequence of completely mixed strategies { _pn_ , _qn_ } for Players 1 and 2, where[ is the probability with which Player 1 chooses ] _[On]_[ and ][ is ] _[p] n[q] n_ 

- the probability with which Player 2 chooses _On_ and lim _pn_ = lim _qn_ = 0 . _n_ →∞ _n_ →∞ 

- Then, by Bayesian updating, 

**==> picture [312 x 28] intentionally omitted <==**

**==> picture [364 x 146] intentionally omitted <==**

then repeat the above argument by dividing by _[q] n_[.] Thus a consistent ] assessment must assign zero probability to node _x_ . 

414 

GAME THEORY – Giacomo Bonanno 

**Exercise 11.6** (Challenging Question). **(a)** The game is as follows, with _p_ = $12 and _q_ = $10.: 

**==> picture [462 x 479] intentionally omitted <==**

**----- Start of picture text -----**<br>
δ q = 7.5 0 δ q = 7.5<br>δ( H − q ) = 7.5 0 δ( L − q ) = 0 00<br>yes no yes no<br>buyer<br>buyer<br>δ p = 9 yes q q yes δ p = 9<br>δ( H − p ) = 6 p p δ( L − p ) = −2.5<br>seller<br>buyer buyer<br>no no<br>0 no 0<br>no<br>0 0<br>q = 10 q =10<br>buyer buyer<br>H−q = 10 yes yes L− q = 0<br>NATURE<br>q = 10<br>q = 10<br>λ = 23 1− λ= 13<br>H=20 L=10<br>seller<br>p =12 p =12<br>yes yes<br>p = 12 p = 12<br>H−p = 8 buyer buyer L− p = − 2<br>no no<br>δ p = 9 yes yes δ p = 9<br>δ( H − p ) = 6 buyer p p buyer δ( L − p ) = −2.5<br>seller<br>no q q no<br>0 0<br>0 buyer buyer 0<br>yes no yes no<br>δ q = 7.5 0 δ q = 7.5 0<br>δ( H − q ) = 7.5 0 δ( L − q ) = 0 0<br>**----- End of picture text -----**<br>


415 

GAME THEORY – Giacomo Bonanno 

- **(b)** The following assessment (σ,µ) is a  sequential equilibrium. The purestrategy profile σ  is as follows: 

**The seller** offers _p_ = 12 in period 1 and, if his offer is rejected, he offers _q_ = 10 in period 2; furthermore, if the first-period offer had been _q_ = 10 and it had been rejected then he would have offered _q_ = 10 again in the second period. 

**The** _**H**_ **buyer** (that is, the buyer at information sets that follow Nature’s choice of _H_ ) always says yes to any offer of the seller. 

**The** _**L**_ **buyer** (that is, the buyer at information sets that follow Nature’s choice of _L_ ) always says no to an offer of _p_ and always says yes to an offer of _q._ 

The system of beliefs is as follows (where _TL_ means the left node of the top information set of the seller, _TR_ the right node of that information set, _ML_ means the left node of the middle information set of the seller, _MR_ the right node of that information set, _BL_ means the left node of the bottom information set of the seller, _BR_ the right node of that information set): 

**==> picture [192 x 37] intentionally omitted <==**

Let us first check sequential rationality. The seller’s payoff is ( 23 )12 + ( 13 )( 34 )10 = 636 which is greater than the payoff he would get if he offered _q_ = 10, namely a payoff of 10. The _H_ -type’s payoff is 20 −12 = 8, while if she said no to _p_ = 12 and then yes to _q_ = 10 in period 2 her payoff would be 34 (20 −10) = 152 = 7.5 . Furthermore, for the _H_ type, at every node 

of hers, saying yes is always strictly better than saying no. The _L_ -type’s payoff is 0, while if she said yes to _p_ = 12 then her payoff would be −2. At every node of the _L_ type after having been offered _p_ = 12 saying no is strictly better than saying yes and at every node  after having been offered _q_ = 10 saying no gives the same payoff as saying yes, namely 0. 

To check consistency, construct the following completely mixed strategy profile σ _n n_ =1,2,... : (1) for the seller and for the _L_ -buyer, any choice that has 1 zero probability in σ is assigned probability _n_[ in ] σ _n_ and any choice that has probability 1 in σ is assigned probability 1− 1 _n_ in σ _n_ , (2) for the _H_ - 

416 

GAME THEORY – Giacomo Bonanno 

1 buyer, any choice that has zero probability in σ is assigned probability _n_ 2 in σ _n_ and any choice that has probability 1 in σ is assigned probability 1− _n_ 12 in σ _n_ . Let us compute the corresponding beliefs µ _n_ at the top and at 1 1 the bottom information sets of the seller: µ _n_ ( _TL_ ) = 1 _n_ ( _n_ 12 _n_ )(+ _n_ 2 1 _n_ )( _n_ 1 ) = 1+1 _n_ and 

**==> picture [381 x 132] intentionally omitted <==**

417 

GAME THEORY – Giacomo Bonanno 

**==> picture [120 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>**----- End of picture text -----**<br>


**==> picture [120 x 100] intentionally omitted <==**

**----- Start of picture text -----**<br>
12<br>**----- End of picture text -----**<br>


## Perfect Bayesian Equilibrium 

## **12.1 Belief revision and** _**AGM**_ **consistency** 

ny attempt  to refine the notion of subgame-perfect equilibrium in extensive-form (or dynamic) games must deal with the issue of _belief_ A _revision_ : how should a player revise her beliefs when informed that she has to make a choice at an information set to which she initially assigned zero probability? As we saw in Chapter 11, Kreps and Wilson (1982) suggested the notion of a consistent assessment (Definition 11.1) to deal with this issue. From now on, we shall refer to the notion of consistency proposed by Kreps and Wilson, as _KW-consistency_ (KW stands for ‘Kreps-Wilson’), in order to distinguish it from a different notion of consistency, called _AGM-consistency,_ that will be introduced in this section. We shall make use of concepts introduced in Section 8.3 (Chapter 8): the reader might want to review that material before continuing. 

In this chapter it will be more convenient to use the so called “history-based” definition of extensive-form game, which is spelled out in Appendix 12.A. Essentially it boils down to identifying a node in the tree with the sequence of actions leading from the root to it. We call a sequence of actions starting from the root of the tree a _history._ For example, consider the extensive form of Figure 12.1. 

418 

GAME THEORY – Giacomo Bonanno 

**==> picture [299 x 318] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>s<br>x<br>0<br>z<br>1<br>a<br>b<br>2<br>x<br>1<br>c d<br>x 2 3 x 3<br>e f e f<br>x 4 4 x 5 x 6 4 x 7<br>z<br>2<br>g h g h m n m n<br>z z z z z z z z<br>3 4 5 6 7 8 9 10<br>Figure 12.1<br>**----- End of picture text -----**<br>


Node _[x]_ 0[ (the root of the tree) is identified with the null or empty history ][∅] _[, ]_ decision node[ with the history (or sequence of actions) ] _[adf]_[, terminal node ] _[x]_ 6 _[z]_ 8 with history _adfn_ , etc. Thus it will no longer be necessary to label the nodes of the tree, because we can refer to them by naming the corresponding histories. 

If _h_ is a decision history we denote by _A_ ( _h_ ) the set of actions (or choices) available at _h_ . For example, in the game of Figure 12.1, _A_ ( _a_ ) = { _c_ , _d_ }, _A_ ( _ac_ ) = { _e_ , _f_ }, _A_ ( _adf_ ) = { _m_ , _n_ }, etc. If _h_ is a history and _a_ is an action available at _h_ (that is _a_ ∈ _A_ ( _h_ ) ), then we denote by _ha_ the history obtained by appending _a_ to _h._ 

We saw in Chapter 8 (Section 8.3) that the AGM theory of belief revision (introduced by Alchourrón _et al.,_ 1985) is intimately linked to the notion of a plausibility order. This is what motivates the following definition.[ 8] 

> 8 For an explicit analysis of the connection between the AGM theory of belief revision and the notion of plausibility order introduced in Definition 12.1 see Bonanno (2011). 

419 

GAME THEORY – Giacomo Bonanno 

First recall that a _total pre-order_ on a set _H_ is a binary relation ≾ which is complete (for all _h_ , _h_ ′∈ _H_ , either _h_ ≾ _h_ ′ or _h_ ′ ≾ _h_ or both) and transitive (for all _h_ , _h_ ′, _h_ ′′ ∈ _H_ , , if _h_ ≾ _h_ ′ and _h_ ′ ≾ _h_ ′′ then _h_ ≾ _h_ ′′ ). We write _h_ ~ _h_ ′   as a shorthand for “ _h_ ≾ _h_ ′ and _h_ ′ ≾ _h_ ”  and _h_ ≺ _h_ ′ as a short-hand for “ _h_ ≾ _h_ ′ and _h_ ′ ≾/ _h_ ”. 

**Definition 12.1.** Given a finite extensive form, a _plausibility order_ is a total preorder ≾ on the finite set of histories _H_ that satisfies the following properties (recall that _D_ is the set of decision histories, _A_ ( _h_ ) is the set of actions available at decision history _h_ and _I_ ( _h_ ) is the  information set that contains decision history _h_ ):  for all _h_ ∈ _D_ , 

PL1. For all _a_ ∈ _A_ ( _h_ ) , _h_ ≾ _ha_ . 

PL2.  ( _i_ ) There exists an _a_ ∈ _A_ ( _h_ ) such that _h_ ~ _ha_ ,  and ′ ′ ( _ii_ ) for all _a_ ∈ _A_ ( _h_ ) ,  if _h_ ~ _ha_ then _h_ ~ _h a_ for all _h_ ′∈ _I_ ( _h_ ) , 

PL3.  if history _h_ is assigned to chance, then _h_ ~ _ha_ , for all _a_ ∈ _A_ ( _h_ ) . 

The interpretation of _h_ ≾ _h_ ′ is that history _h_ is _at least as plausible_ as history _h_ ′ ; thus _h_ ≺ _h_ ′ means that _h_ is _more plausible_ than _h_ ′ and _h_ ~ _h_ ′  means that _h_ is _just as plausible_ as _h_ ′ . An alternative reading of _h_ ≾ _h_ ′ is “ _h weakly precedes h_ ′ _in terms of plausibility”._ 

Property PL1 of Definition 12.1 says that adding an action to a decision history _h_ cannot yield a more plausible history than _h_ itself. Property PL2 says that at every decision history _h_ there is at least one action _a_ which is “plausibility preserving” in the sense that adding _a_ to _h_ yields a history which is as plausible as _h_ ; furthermore, any such action _a_ performs the same role with any other history that belongs to the same information set as _h_ . Property PL3 says that all the actions at a history assigned to chance are plausibility preserving. 

420 

GAME THEORY – Giacomo Bonanno 

**Definition 12.2.** Given an extensive-form, an assessment (σ,µ) is _AGM-consistent_ if there exists a plausibility order ≾ on the set of histories _H_ such that: ( _i_ ) the actions that are assigned positive probability by σ are precisely the plausibility-preserving actions: for all _h_ ∈ _D_ and for all _a_ ∈ _A_ ( _h_ ) , σ( _a_ ) > 0  if and only if  ~ _h ha_ (P1) 

( _ii_ ) the histories that are assigned positive probability by µ  are precisely those that are most plausible within the corresponding information set: for all _h_ ∈ _D_ , µ( _h_ ) > 0  if and only if _h_ ≾ _h_ ′, for all _h_ ′∈ _I_ ( _h_ ) .                   (P2) 

If ≾ satisfies properties P1 and P2 with respect to (σ,µ) , we say that ≾ _rationalizes_ (σ,µ) . 

In conjunction with sequential rationality, the notion of AGM-consistency is sufficient to rule out some subgame-perfect equilibria. Consider, for example, the extensive game of Figure 12.2 and the pure-strategy profile σ = ( _c_ , _d_ , _f_ ) (highlighted by double edges), which constitutes a Nash equilibrium of the game (and also a subgame-perfect equilibrium since there are no proper subgames). 

**==> picture [205 x 259] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>c<br>1<br>b 0<br>a 2<br>2<br>d e<br>a 3 bd be<br>f g f g f g<br>0 0 0 2 2 0<br>0 0 1 0 0 1<br>0 1 0 1 1 0<br>**----- End of picture text -----**<br>


**Figure 12.2** 

421 

GAME THEORY – Giacomo Bonanno 

Can σ be part of a sequentially rational AGM-consistent assessment (σ,µ) ? Since, for Player 3, choice _f_ can be chosen rationally only if the player assigns (sufficiently high) positive probability to history _be_ , sequential rationality requires that µ( _be_ ) > 0 ; however, any such assessment is _not_ AGM-consistent. In fact, if there were a plausibility order ≾ that satisfied Definition 12.2, then, 9 by P1, _b_ ~ _bd_ (sinceσ( _d_ ) = 1 > 0 ) and _b_ ≺ _be_ (since σ( _e_ ) = 0 ) and, by P2, _be_ ≾ _bd_ (since − by hypothesis − µ  assigns positive probability to _be_ ). By transitivity of ≾ , from _b_ ≺ _be_ and _b_ ~ _bd_ it follows that _bd_ ≺ _be_ , yielding a contradiction. 

On the other hand, the Nash equilibrium σ′( _c_ ) = 1, σ′( _d_ ) = σ′( _e_ ) = 12 , σ′( _f_ ) = σ′( _g_ ) = 12 together with beliefs µ′( _bd_ ) = µ′( _be_ ) = 12 forms a sequentially rational, AGM-consistent assessment: it can be rationalized by the plausibility order shown in Figure 12.3, where each row represents an equivalence class ( ∅ denotes the null history, that is, the root of the tree): 

**==> picture [221 x 51] intentionally omitted <==**

## **Figure 12.3** 

We use the following convention in representing a plausibility order: if the row to which history _h_ belongs is above the row to which _h_ ′ belongs, then _h_ ≺ _h_ ′ ( _h_ is more plausible than _h_ ′ ) and if _h_ and _h_ ′ belong to the same row then _h_ ~ _h_ ′ ( _h_ is as plausible as _h_ ′ ). 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 12.E.1 of Appendix 12.E at the end of this chapter. 

> 9 By PL1 of Definition 12.1, _b_ ≾ _be_ and, by P1 of Definition 12.2, it is not the case that _b_ ~ _be_ because _e_ is not assigned positive probability by σ . Thus _b_ ≺ _be_ . 

422 

GAME THEORY – Giacomo Bonanno 

## **12.2 Bayesian consistency** 

The definition of AGM-consistency deals with the supports of a given assessment, that is with the actions that are assigned positive probability by the strategy profile σ and the histories that are assigned positive probability by the system of beliefs µ. In this sense it is a _qualitative_ (as opposed to quantitative) property: how the probabilities are distributed on those supports is irrelevant for AGM-consistency. However, we also need to impose quantitative restrictions concerning the actual probabilities. The reason for this is that we want the given assessment to satisfy “Bayesian updating as long as possible”. By this we mean the following: 

- (1) when information causes no surprises, because the play of the game is consistent with the most plausible play(s) (that is, when information sets are reached that have positive prior probability), then beliefs should be formed using Bayesian updating (Definition 8.3, Chapter 8), and 

- (2) when information is surprising (that is, when an information set is reached that had zero prior probability) then new beliefs can be formed in an arbitrary way, but from then on Bayesian updating should be used to update those new beliefs, whenever further information is received that is consistent with those beliefs. 

The next definition captures the above requirements. 

**Definition 12.3.** Given a finite extensive form, let ≾ be a plausibility order that rationalizes the assessment (σ,µ) . We say that (σ,µ) is _Bayesian_ (or _Bayes consistent_ ) _relative to_ ≾ if for every equivalence class _E_ of ≾ that contains some decision history _h_ with µ( _h_ ) > 0 (that is, _E_ ∩ _D_ µ+ ≠∅ , + where _D_ µ = { _h_ ∈ _D_ :µ( _h_ ) > 0} ) there exists a probability distribution ν _E_ : _[H]_ → [0,1] (recall that _H_ is a finite set) such that: B1. ν _E_ ( _[h]_ ) > 0  if and only if _h_ ∈ _E_ ∩ _D_ µ+. 

- B2. If _h_ , _h_ ′∈ _E_ ∩ _D_ µ+ and _h_ ′ = _ha_ 1[...] _am_ (that is, _h_ is a prefix of _h_ ′ ) then ′ 

- ν _E_ ( _h_ ) =ν _E_ ( _h_ ) ×σ( _a_ 1) × ...  (×σ _am_ ) . 

**==> picture [400 x 40] intentionally omitted <==**

423 

GAME THEORY – Giacomo Bonanno 

Property B1 requires that ν _E_ ( _[h]_ ) > 0 if and only if _h_ ∈ _E_ and µ( _h_ ) > 0 . Property B2 requires ν _E_ to be consistent with the strategy profile σ  in the sense that if _h_ , _h_ ′∈ _E_ , µ( _h_ ) > 0 , µ( _h_ ′) > 0 and _h_ ′ = _ha_ 1[...] _am_ then the probability that ν _E_ assigns to _h_ ′  is equal to the probability that ν _E_ assigns to _h_ multiplied by the probabilities (according to σ)  of the actions that lead from _h_ to _h_ ′ .[10] Property B3 requires the system of beliefs µ  to satisfy the conditional probability rule in the sense that if _h_ ∈ _E_ and µ( _h_ ) > 0 (so that _E_ is the equivalence class of the most plausible elements of _I_ ( _h_ )) then, for every history _h_ ′∈ _I_ ( _h_ ) , µ( _h_ ′) (the probability assigned to _h_ ′  by µ) coincides with the probability of _h_ ′  conditional on _I_ ( _h_ ) using the probability distribution ν _E_ . As an example of an AGM-consistent and Bayesian consistent assessment, consider the extensive form of Figure 12.4 and the assessment  _a b c d e f g_   _ad ae b a bf bg_  σ =  0 0 1 1 0 1 2  , µ =  1 0 3 1 1 2  .  3 3   4 4 4 4 4  

**==> picture [265 x 210] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>c<br>a b<br>1 3<br>4 4<br>d e 2 f<br>g<br>3 1<br>0 4<br>1<br>2<br>4<br>4<br>f 13 23 g 13 f g 23 d e d e<br>**----- End of picture text -----**<br>


**Figure 12.4** 

> 10 Note that if _h_ , _h_ ′∈ _E_ and _h_ ′ = _ha_ 1[...] _am_ then σ( _[a] j_ ) > 0 for all _j_ = 1,…, _m._ In fact, since _h_ ∼ _h_ ′ , every action _[a] j_[  is plausibility preserving and thus, by Property P1 of Definition 12.2, ] σ( _[a] j_ ) > 0 . 

424 

GAME THEORY – Giacomo Bonanno 

 _a b c d e f g_   _ad ae b a bf bg_  The assessment σ =  0 0 1 1 0 1 2  , µ =  1 0 3 1 1 2   3 3   4 4 4 4 4  

is AGM consistent, since it is rationalized by the plausibility order shown in Figure 12.5 

**==> picture [248 x 52] intentionally omitted <==**

## **Figure 12.5** 

Furthermore, the assessment is Bayesian relative to this plausibility order. First + 11 of all, note that _D_ µ = {∅, _a_ , _ad_ , _b_ , _bf_ , _bg_ } . Let _E_ be the top equivalence class ( _E_ = {∅, _c_ }), _F_ the middle one ( _F_ = { _a_ , _b_ , _ad_ , _bf_ , _bg_ , _adf_ , _adg_ , _bfd_ , _bgd_ }) and _G_ the bottom one ( _G_ = { _ae_ , _aef_ , _aeg_ , _bfe_ , _bge_ } ). Then only _E_ and _F_ have a nonempty intersection with _D_ µ+  and thus, by Definition 12.3, we only need to specify two probability distributions: ν _E_ and ν _F_ . The first one is trivial, since + _D_ µ ∩ _E_ = {∅} and thus it must be ν _E_ (∅) = 1 (and ν _E_ ( _[h]_ ) = 0 for every other + history _h_ ) _._ Since _D_ µ ∩ _F_ = { _a_ , _ad_ , _b_ , _bf_ , _bg_ }, by B1 of Definition 12.3 it must be that ν _F_ ( _[h]_ ) > 0 if and only if _h_ ∈{ _a_ , _ad_ , _b_ , _bf_ , _bg_ }. Consider the following probability distribution: 

**==> picture [353 x 34] intentionally omitted <==**

Property B2 of Definition 12.3 is satisfied, because ν _F_ ( _ad_ ) = 18 × 1 , � � =ν _F_ ( _a_ ) σ( _d_ ) ν _F_ ( _bf_ ) = 83 × 13 and ν _F_ ( _bg_ ) = 83 × 23 .  To check that Property B3 of � � � � =ν _F_ ( _b_ ) σ( _f_ ) =ν _F_ ( _b_ ) σ( _g_ ) Definition 12.3 is satisfied, let _I_ 2 = { _a_ , _bf_ , _bg_ } be the information set of Player 2 and _I_ 3 = { _b_ , _ad_ , _ae_ } be the information set of Player 3. Then ν _F_ ( _I_ 2 ) =ν _F_ ( _a_ ) + ν _F_ ( _bf_ ) +ν _F_ ( _bg_ ) = 84 and ν _F_ ( _I_ 3) =ν _F_ ( _b_ ) +ν _F_ ( _ad_ ) +ν _F_ ( _ae_ ) = 83 + 18 + 0 = 84 . Thus 

> _def_ 

> 11 Recall that _D_ µ+ ={ _h_ ∈ _D_ :µ( _h_ ) > 0} . 

425 

GAME THEORY – Giacomo Bonanno 

**==> picture [375 x 77] intentionally omitted <==**

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 12.E.2 of Appendix 12.E at the end of this chapter. 

## **12.3 Perfect Bayesian equilibrium** 

By adding sequential rationality (Definition 10.2) to AGM-consistency (Definition 12.2) and Bayesian consistency (Definition 12.3) we obtain a new notion of equilibrium for extensive-form games. 

**Definition 12.4.** Given a finite extensive-form game, an assessment (σ,µ) is a _perfect Bayesian equilibrium_ if it is sequentially rational, it is rationalized by a plausibility order on the set of histories and is Bayesian relative to that plausibility order. 

For an example of a perfect Bayesian equilibrium, consider the game of Figure 12.6 (which is based on the frame of Figure 12.4) and the assessment considered in the previous section, namely 

**==> picture [308 x 34] intentionally omitted <==**

426 

GAME THEORY – Giacomo Bonanno 

**==> picture [240 x 273] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>c<br>2<br>0<br>a b<br>0<br>1 3<br>4 4<br>d e 2 f<br>g<br>3 1<br>0 4<br>1<br>4 2<br>4<br>f 13 23 g 13 f g 23 d e d e<br>1 0 1 3 1 3 2 3<br>2 2 3 3 2 0 2 1<br>0 3 1 2 1 2 0 1<br>Figure 12.6<br>**----- End of picture text -----**<br>


We showed in the previous section that the assessment under consideration is AGM and Bayesian consistent. Thus we only need to verify sequential rationality. For Player 3 the expected payoff from playing _f_ is ( 14 ) 0 + (0)1+ ( 43 )1 = 43 and the expected payoff from playing _g_ is ( 14 )3 + (0)2 + ( 34 ) 0 = 34 ; thus any mixture of _f_ and _g_ is sequentially rational, in  _f g_  particular the mixture  1 2  . For Player 2 the expected payoff from playing  3 3  _d_ is 14 ( 13 ) 2 + ( 23 ) 2 + ( 14 ) 2 + ( 24 ) 2 = 2 , while the expected payoff from playing _e_ is 14 ( 13 )3 + ( 32 )3 + ( 14 ) 0 + ( 24 )1 = 54 ; thus _d_ is sequentially rational. For Player 1, _c_ 1 5 gives a payoff of 2 while _a_ gives a payoff of 3[ and ] _[b]_[ a gives a payoff of ] 3[; thus ] _[c]_ is sequentially rational. 

We now turn to the properties of Perfect Bayesian equilibria. 

**Theorem 12.1** (Bonanno, 2013). Consider a finite extensive-form game and an assessment (σ,µ) . If (σ,µ) is a perfect Bayesian equilibrium then (1) σ is a subgame-perfect equilibrium and (2) (σ,µ) is a weak sequential equilibrium. 

427 

GAME THEORY – Giacomo Bonanno 

The example of Figure 12.2 (Section 12.1) showed that not every subgameperfect equilibrium can be part of a  perfect Bayesian equilibrium. Thus, by Theorem 12.1, the notion of subgame-perfect equilibrium is a strict refinement of the notion of subgame-perfect equilibrium. 

**Theorem 12.2** (Bonanno, 2013). Consider a finite extensive-form game and an assessment (σ,µ) . If (σ,µ) is sequential equilibrium then σ is a perfect Bayesian equilibrium. 

Not every  perfect Bayesian equilibrium is a sequential equilibrium. To see this, consider the game of Figure 12.7. 

**==> picture [240 x 254] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>c<br>1<br>0<br>a b<br>0<br>d d<br>0 [1] 2 [0] 0<br>1 0<br>0 e e 0<br>[0] 3 [1]<br>f g f g<br>2 0 0 1<br>2 0 1 1<br>1 0 0 1<br>**----- End of picture text -----**<br>


**Figure 12.7** 

A  perfect Bayesian equilibrium is given by the pure-strategy profile σ = ( _c_ , _d_ , _g_ ) (highlighted by double edges), together with the degenerate beliefs µ( _a_ ) = µ( _be_ ) = 1. In fact, (σ,µ) is sequentially rational and, furthermore, it is rationalized by the plausibility order shown in Figure 12.8 and is Bayesian relative to it (the probability distributions on the equivalence classes that contain histories _h_ with µ( _h_ ) > 0 are written next to the order): 

428 

GAME THEORY – Giacomo Bonanno 

**==> picture [231 x 123] intentionally omitted <==**

**----- Start of picture text -----**<br>
 ∅, c most plausible   ν{∅, c }(∅) = 1 <br> a , ad   ν{ a , ad }( a ) = 1 <br> b , bd   − <br> be , beg  ,        ν{ be , beg }( be ) = 1<br> ae , aeg   − <br>   <br>−<br> bef   <br>   − <br> aef least plausible   <br>**----- End of picture text -----**<br>


**Figure 12.8** 

The belief revision policy encoded in a perfect Bayesian equilibrium can be interpreted either as the point of view of an external observer or as a belief revision policy which is shared by all the players. For example, the perfect Bayesian equilibrium under consideration (for the game of Figure 12.7), namely σ = ( _c_ , _d_ , _g_ ) and µ( _a_ ) = µ( _be_ ) = 1, reflects the following belief revision policy: the initial beliefs are that Player 1 will play _c_ ; conditional on learning that Player 1 did not play _c_ , the observer would become convinced that Player 1 played _a_ (that is, she would judge _a_ to be strictly more plausible than _b_ ) and would expect Player 2 to play _d_ ; upon learning that Player 1 did not play _c_ and Player 2 did not play _d_ , the observer would become convinced that Player 1 played _b_ and Player 2 played _e_ , hence judging _be_ to be strictly more plausible than _ae_ , thereby reversing her earlier belief that _a_ was strictly more plausible than _b_ . Such a belief revision policy is consistent with the AGM rationality axioms (Alchourrón _et al.,_ 1985) but is incompatible with the notion of sequential equilibrium. In fact, (σ,µ) is not KW-consistent (Definition 11.1, 

Chapter 11). To see this, consider an arbitrary sequence σ _n n_ =1,2,... that  _a b c d e f g_  converges to σ : σ _n_ =  _pn qn_ 1− _pn_ − _qn_ 1− _rn rn tn_ 1− _tn_  with lim _n_ →∞ _pn_ = lim _n_ →∞ _qn_ = lim _n_ →∞ _rn_ = lim _n_ →∞ _tn_ = 0 . Then the corresponding sequence µ _n n_ =1,2,... of beliefs obtained by Bayesian updating is given by 

**==> picture [350 x 53] intentionally omitted <==**

429 

GAME THEORY – Giacomo Bonanno 

Thus, µ _n_ ( _a_ ) = µ _n_ ( _ae_ ) ; therefore if lim µ _n_ ( _a_ ) = µ( _a_ ) = 1 then _n_ →∞ lim µ _n_ ( _ae_ ) = 1 ≠ µ( _ae_ ) = 0 . _n_ →∞ 

By Theorem 11.2 (Chapter 11), every finite extensive-form game with cardinal payoffs has at least one sequential equilibrium and, by Theorem 12.2, every sequential equilibrium is a  perfect Bayesian equilibrium. Thus the following theorem follows as a corollary of these two results. 

**Theorem 12.3** . Every finite extensive-form game with cardinal payoffs has at least one perfect Bayesian equilibrium. 

The relationship among the different notions of equilibrium introduced so far (Nash equilibrium, subgame-perfect equilibrium, weak sequential equilibrium, perfect Bayesian equilibrium and sequential equilibrium) is shown in the Venn diagram of Figure 12.9. 

**==> picture [207 x 204] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nash equilibria<br>Subgame-perfect equilibria<br>Perfect Bayesian equilibria<br>Sequential<br>equilibria<br>Weak sequential equilibria<br>**----- End of picture text -----**<br>


**Figure 12.9** 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 12.E.3 of Appendix 12.E at the end of this chapter. 

430 

GAME THEORY – Giacomo Bonanno 

## **12.4 Adding independence** 

The notion of perfect Bayesian equilibrium imposes relatively mild restrictions on beliefs at information sets that are reached with zero probability. Those restrictions require consistency between the strategy profile σ  and the  system of belief µ, as well as the requirement of Bayesian updating “as long as possible” (that is, also after beliefs have been revised at unreached information sets). The example of Figure 12.7 showed that  perfect Bayesian equilibrium is compatible with a belief revision policy that allows a reversal of judgment concerning the behavior of one player after observing an unexpected move by a different player. One might want to rule out such forms of belief revision. In this section we introduce and discuss further restrictions on belief revision that incorporate some form of independence. 

Situations like the one illustrated in Figure 12.7 are ruled out by the following restriction on the plausibility order: if _h_ and _h_ ′  belong to the same information set ( _h_ ′∈ _I_ ( _h_ ) ) and _a_ is an action available at _h_ ( _a_ ∈ _A_ ( _h_ ) ), then 

**==> picture [284 x 14] intentionally omitted <==**

_IND_ 1 says that if _h_ is deemed to be at least as plausible as _h_ ′ , then the addition of any action _a_ must preserve this judgment, in the sense that _ha_ must be deemed to be at least as plausible as _h a_ ′ , and _vice versa_ . This restriction can be viewed as an independence condition, in the sense that observation of a new action cannot lead to a change in the relative plausibility of prior histories. Any plausibility order that rationalizes the assessment discussed for the game shown in Figure 12.7 violates _IND_ 1 , since it must be such that _a_ ≺ _b_ and also _be_ ≺ _ae_ . 

Another independence condition is the following, which says that if, conditional on history _h_ , action _a_ is implicitly judged to be at least as plausible as action _b_ then the same judgment must be made conditional on any other history that belongs to the same information set as _h_ :  if _h_ ′∈ _I_ ( _h_ ) and _a_ , _b_ ∈ _A_ ( _h_ ) , then 

**==> picture [274 x 14] intentionally omitted <==**

**Remark 12.1** . The two properties _IND_ 1 and _IND_ 2 are independent of each other, in the sense that there are plausibility orders that satisfy one of the two properties but not the other (see Exercises 12.7 and 12.8). 

431 

GAME THEORY – Giacomo Bonanno 

Property _IND_ 1 is a qualitative property, to which we can add a corresponding quantitative condition on the probabilities:  we call a system of beliefs µ _weakly independent_ if it satisfies the following condition (recall that + _D_ µ = { _h_ ∈ _D_ :µ( _h_ ) > 0} ): 

**==> picture [359 x 50] intentionally omitted <==**

The game illustrated in Figure 12.10 below shows that it is possible for an assessment (σ,µ) to satisfy Property _IND_ 1 even though µ  fails to satisfy Property _IND_ 3 . 

**==> picture [220 x 231] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>c<br>1<br>0<br>a b<br>0<br>d d<br>0 2 0<br>1 0<br>0 e e 0<br>3<br>f g f g<br>2 0 0 1<br>2 0 1 1<br>1 0 0 1<br>**----- End of picture text -----**<br>


**Figure 12.10** 

Consider the assessment consisting of the pure-strategy profile σ = ( _c_ , _d_ , _g_ )  _a b ae be_  (highlighted by double edges) and the system of beliefs µ =  1 1 1 3  .  2 2 4 4  This assessment is rationalized by the plausibility order 

432 

GAME THEORY – Giacomo Bonanno 

**==> picture [163 x 69] intentionally omitted <==**

which satisfies Property _IND_ 1 , since _a_ ∼ _b_ and _ad_ ∼ _bd_ and _ae_ ∼ _be_ . However, µ fails to satisfy Property _IND_ 3 since { _a_ , _b_ , _ae_ , _be_ } ⊆ _D_ µ+ and µµ(( _ba_ )) = 1 ≠ µµ(( _beae_ )) = 13 . 

**Definition 12.5.** Given a finite extensive-form game, an assessment (σ,µ) is an _independent perfect Bayesian equilibrium_ if it is a perfect Bayesian equilibrium that is rationalized by a plausibility order that satisfies properties _IND_ 1 and _IND_ 2 and, furthermore, µ  satisfies property _IND_ 3 . 

The following theorem is proved in Appendix 12.B at the end of this chapter, using a result given in the next section. 

**Theorem 12.4.** Consider a finite extensive-form game and an assessment (σ,µ) . If (σ,µ) is a sequential equilibrium then it is an _independent perfect Bayesian equilibrium._ 

Exercise 12.10 shows that not every independent perfect Bayesian equilibrium is a sequential equilibrium. Thus the notion of sequential equilibrium is a strict refinement of the notion of independent perfect Bayesian equilibrium, which − in turn −  is a strict refinement of perfect Bayesian equilibrium, as illustrated in the Venn diagram of Figure 12.11 below. 

433 

GAME THEORY – Giacomo Bonanno 

## **Perfect Bayesian equilibria** 

**==> picture [263 x 61] intentionally omitted <==**

**----- Start of picture text -----**<br>
Independent perfect Bayesian equilibria<br>Sequential<br>equilibria<br>**----- End of picture text -----**<br>


**Figure 12.11** 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 12.E.4 of Appendix 12.E at the end of this chapter. 

## **12.5 Filling the gap between perfect Bayesian equilibrium and sequential equilibrium** 

Besides sequential rationality, the notion of perfect Bayesian equilibrium (Definition 12.4) is based on two elements: (1) the qualitative notions of plausibility order and AGM-consistency and (2) the notion of Bayesian consistency relative to the plausibility order. In this section we will show that by strengthening these two conditions one obtains a characterization of sequential equilibrium. The strengthening of the first condition is that the plausibility order that rationalizes the given assessment has a “cardinal” numerical representation that can be interpreted as measuring the plausibility distance between histories in a way that is preserved by the addition of a common action. The strengthening of the second condition imposes uniform consistency on the conditional probability distributions on the equivalence classes of the plausibility order, by requiring that the relative probabilities of two decision histories in the same information set be preserved when a common action is added. 

434 

GAME THEORY – Giacomo Bonanno 

**Definition 12.6.** Given a finite extensive form and a plausibility order ≾ on the set of histories _H_ , a function _F_ : _H_ → ℕ (where ℕ denotes the set of nonnegative integers) is an _integer-valued representation_ of ≾ if, for all _h_ , _h_ ′∈ _H_ , 

**==> picture [180 x 13] intentionally omitted <==**

An integer-valued representation _F_ of a plausibility order is analogous to an _ordinal_ utility function for a preference relation: it is just a numerical representation of the order. Note that, in the case of a plausibility order, we find it more convenient to assign _lower_ values to _more_ plausible histories (while a utility function assigns higher values to more preferred alternatives or outcomes). 

**Remark 12.2.** If _F_ : _H_ → ℕ is an integer-valued representation of a plausibility order ≾ on the set of histories _H_ , without loss of generality we can assume that _F_ (∅) = 0 (recall that ∅ denotes the null history, which is always one of the most plausible histories).[12] **Remark 12.3.** Since _H_ is a finite set, an integer-valued representation of a plausibility order ≾ on _H_ always exists. A natural integer-valued representation is the following. Define 

_H_ 0 = { _h_ ∈ _H_ : _h_ ≾ _x_ , for all _x_ ∈ _H_ } 

(thus _H_ 0 is the set of most plausible histories in _H_ ), and 

**==> picture [212 x 13] intentionally omitted <==**

(thus _H_ 1 is the set of most plausible histories among the ones that remain after removing the set _H_ 0 from _H_ ) and, in general, for every integer _k_ ≥ 1 define _H k_ = { _h_ ∈ _H_ \ ( _H_ 0 ∪... ∪ _H k_ −1) : _h_ ≾ _x_ , for all _x_ ∈ _H_ \ ( _H_ 0 ∪... ∪ _H k_ −1)}. Since _H_ is finite, there is an _m_ ∈ ℕ such that { _H_ 0 ,..., _H m_ }  is a partition of _H_ and, for every _j_ , _k_ ∈ ℕ , with _j_ < _k_ ≤ _m_ , and for every _h_ , _h_ ′∈ _H_ , if _h_ ∈ _H j_ and _h_ ′∈ _H k_ ′ then _h_ ≺ _h_ . Define _F_[ˆ ] : _H_ → ℕ as follows: _F_[ˆ] ( _h_ ) = _k_ if and only if _h_ ∈ _H k_ ; then the function _F_[ˆ] so defined is an integer-valued representation of ≾ and 

> 12 Let _F_ : _H_ → ℕ be an integer-valued representation of a plausibility order ≾ and define _F_ : _H_ → ℕ as follows: _F_ ( _h_ ) = _F_ ( _h_ ) − _F_ (∅)[. Then ] _[F]_[ is also an integer-valued representation of ] ≾[ and ] _F_ (∅) = 0 . 

435 

GAME THEORY – Giacomo Bonanno 

**==> picture [55 x 15] intentionally omitted <==**

**Definition 12.7.** Given a finite extensive form, a plausibility order ≾ on the set of histories _H_ is _choice measurable_ if it has at least one integer-valued representation _F_ that satisfies the following property: for all _h_ ∈ _D_ , for all _h_ ′∈ _I_ ( _h_ ) and  for all _a_ ∈ _A_ ( _h_ ) ,[13] _F_ ( _h_ ) − _F_ ( _h_ ′) = _F_ ( _ha_ ) − _F_ ( _h a_ ′ ) .                           (CM) 

If we think of _F_ as measuring the “plausibility distance” between histories, then we can interpret _choice measurability_ (CM) as a distance-preserving condition: the plausibility distance between two histories in the same information set is preserved by the addition of the same action. 

For example, consider the extensive form of Figure 12.12. 

**==> picture [191 x 203] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a d<br>b c<br>2<br>e e<br>f f<br>Figure 12.12<br>**----- End of picture text -----**<br>


The assessment consisting of the pure-strategy profile σ = ( _a_ , _e_ ) (highlighted by  _b c_  double edges) and the system of beliefs µ =   (the grey node in Player 2’s  1 0  information set represents the history which is assigned zero probability) is rationalized by the plausibility order shown in Figure 12.13 below together with two integer-valued representations ( _F_[ˆ] is the one described in Remark 

> 13 Recall that _D_ is the set of decision histories, _I_ ( _h_ ) the information set that contains decision history _h_ and _A_ ( _h_ ) the set of actions available at decision history _h._ 

436 

GAME THEORY – Giacomo Bonanno 

ˆ 12.3). While _F_[ˆ] does not satisfy Property CM (since _F_[ˆ] ( _c_ ) − _F_ ( _b_ ) = 3 −=1 2 ˆ ˆ ≠ _F_ ( _cf_ ) − _F_ ( _bf_ ) = 5 − 2 = 3 ), _F_ does satisfy Property CM. Since there is at least one integer-valued representation that satisfies Property CM, by Definition 12.7 the plausibility order of Figure 12.13 is choice measurable. 

**==> picture [81 x 123] intentionally omitted <==**

## **Figure 12.13** 

On the other hand, the plausibility order shown in Figure 12.14 (which reproduces Figure 12.8 and refers to the game of Figure 12.7) is not choice measurable, because any integer-valued representation _F_ must be such that _F_ ( _b_ ) − _F_ ( _a_ ) > 0 while _F_ ( _be_ ) − _F_ ( _ae_ ) < 0 . 

**==> picture [47 x 123] intentionally omitted <==**

## **Figure 12.14** 

437 

GAME THEORY – Giacomo Bonanno 

Rationalizability by a choice measurable plausibility order is one of the two properties that are needed to fill the gap between perfect Bayesian equilibrium and sequential equilibrium. The second property is a strengthening of the notion of Bayesian consistency (Definition 12.3). 

To set the stage for the next definition, let (σ,µ) be an assessment which is rationalized by a plausibility order ≾ . As before, let _D_ µ+  be the set of decision + histories to which µ  assigns positive probability: _D_ µ = { _h_ ∈ _D_ :µ( _h_ ) > 0} . Let Eµ+ be the set of equivalence classes of ≾ that have a non-empty intersection with _D_ µ+ . Then Eµ+ is a non-empty, finite set. Suppose that (σ,µ) is Bayesian relative to ≾ (Definition 12.3) and let {ν _E_ } _E_ ∈Eµ+[ be a collection of probability ] distributions that satisfy the properties of Definition 12.3. We call a probability distribution ν : _D_ → (0,1] (recall that _D_ is the set of all decision histories) a _full-_ + _support common prior_ of {ν _E_ } _E_ ∈Eµ+[  if, for every] _[ E]_ ∈ Eµ , the probability distribution ν _E_ coincides with the distribution obtained by conditioning ν on + + + _def_ ν( _h_ ) the set _E_ ∩ _D_ µ , that is, for all _h_ ∈ _E_ ∩ _D_ µ , ν _E_ ( _h_ ) =ν( _h_ | _E_ ∩ _D_ µ) = ∑ ν( _h_ ′) . _h_ ′∈∩ _E D_ µ+ 

Note that a full support common prior ν assigns positive probability to _all_ decision histories, not only to those in _D_ µ+ . 

**Remark 12.4.** Since any two elements of Eµ+ are mutually disjoint, a full support common prior always exists; indeed, there is an infinite number of them. Furthermore, it can be shown (see Bonanno, 2015) that there always exists a full-support common prior ν that satisfies the following properties: if _a_ ∈ _A_ ( _h_ ) and _ha_ ∈ _D_ , then  (1) ν( _ha_ ) ≤ν( _h_ ) and (2) if σ( _a_ ) > 0 then ν( _ha_ ) =ν( _h_ ) ×σ( _a_ ) . 

The following definition requires that, among the many full-support common priors, there be one that, besides the properties of Remark 12.4, satisfies the additional property that the relative likelihood of any two histories in the same information set be preserved by the addition of the same action. 

438 

GAME THEORY – Giacomo Bonanno 

**Definition 12.8.** Consider an extensive form. Let (σ,µ) be an assessment that is rationalized by a plausibility order ≾ on the set of histories _H_ and is Bayesian relative to it and let {ν _E_ } _E_ ∈Eµ+[  be a collection of probability ] distributions that satisfy the properties of Definition 12.3. We say that (σ,µ) is _uniformly Bayesian relative to_ ≾ if there exists a full-support common prior ν : _D_ → (0,1] of {ν _E_ } _E_ ∈Eµ+[ that satisfies the following properties: ] UB1. If _a_ ∈ _A_ ( _h_ ) and _ha_ ∈ _D_ then (1) ν( _ha_ ) ≤ν( _h_ ) and (2) if σ( _a_ ) > 0 then ν( _ha_ ) =ν( _h_ ) ×σ( _a_ ) . UB2. If _a_ ∈ _A_ ( _h_ ) , _h_ and _h_ ′  belong to the same information set and _ha_ , _h a_ ′ ∈ _D_ ν( _h_ ) ν( _ha_ ) then = . ν( _h_ ′) ν( _h a_ ′ ) 

UB1 is the property of Remark 12.4, which can always be satisfied by an appropriate choice of a full-support common prior. UB2 requires that the relative probability, according to the common prior ν , of any two histories that belong to the same information set remain unchanged by the addition of the same action. 

Choice measurability and uniform Bayesian consistency are independent properties. For example, the perfect Bayesian equilibrium σ = ( _c_ , _d_ , _g_ ) and µ( _a_ ) = µ( _be_ ) = 1 of the game of Figure 12.7 is such that any plausibility order 14 that rationalizes it cannot be choice measurable and yet (σ,µ) is uniformly Bayesian relative to the plausibility order shown in Figure 12.8 that rationalizes 15 it. On the other hand, the perfect Bayesian equilibrium σ = ( _c_ , _d_ , _g_ ) ,  _a b ae be_  µ =  3 1 1 3  of the game of Figure 12.10 is rationalized by the choice  4 4 4 4  

- 14 Because, by P2 of Definition 12.2, any such plausibility order ≾ would have to satisfy _a_ ≺ _b_ and _be_ ≺ _ae_ , so that any integer-valued representation _F_ of it would be such that _F_ ( _b_ ) − _F_ ( _a_ ) > 0 and _F_ ( _be_ ) − _F_ ( _ae_ ) < 0 

- 15 As can be seen by taking ν to be the uniform distribution over the set _D_ = {∅, _a_ , _b_ , _ae_ , _be_ } (that is, ν( _h_ ) = 15[ for every ] _h_ ∈ _D_ ):   UB1 is clearly satisfied and UB2 is also satisfied, since νν(( _ba_ )) = 1515 = νν(( _beae_ )) . 

439 

GAME THEORY – Giacomo Bonanno 

**==> picture [400 x 70] intentionally omitted <==**

uniformly Bayesian relative to any plausibility order that rationalizes it.[16] 

We can now state the main result of this section, namely that choice measurability and uniform Bayesian consistency are necessary and sufficient for a perfect Bayesian equilibrium to be a sequential equilibrium. 

**Theorem 12.5** (Bonanno, 2015) **.** Consider a finite extensive-form game and an assessment (σ,µ) .  The following are equivalent: 

- (A) (σ,µ) is a sequential equilibrium, 

- (B) (σ,µ) is a  perfect Bayesian equilibrium that is rationalized by a choicemeasurable plausibility order and is uniformly Bayesian relative to it. 

Thus Theorem 12.5 provides a characterization (or understanding) of sequential equilibrium which is free of the questionable requirement of taking a limit of sequences of completely mixed strategies and associated systems of beliefs (see the remarks in Chapter 11, Section 11.3). 

Using Theorem 12.5 one can prove Theorem 12.4, namely that a sequential equilibrium is an independent perfect Bayesian equilibrium. The proof is given in Appendix B at the end of this chapter. 

As an application of Theorem 12.5, consider the extensive-form game of Figure 12.15 below. 

> 16 Because, by P2 of Definition 12.2, any such plausibility order would have to have the following equivalence classes: _E_ = { _a_ , _b_ , _ad_ , _bd_ } and _F_ = { _ae_ , _be_ , _aeg_ , _beg_ } (thus _E_ ∩ _D_ µ+ = { _a_ , _b_ } and _F_ ∩ _D_ µ+ = { _ae_ , _be_ } ). Hence, if ν  is any common prior then ν _E_ ( _a_ ) = ν( _a_ ν)(+ _a_ ν) ( _b_ ) and ν _E_ ( _b_ ) = ν( _a_ ν) (+ _b_ ν) ( _b_ ) . By B3 of Definition 12.3, µ( _a_ ) = ν _E_ ( _a_ ν) _E_ +( _a_ ν) _E_ ( _b_ ) and µ( _b_ ) = ν _E_ ( _b_ ) . Thus ν( _a_ ) = ν _E_ ( _a_ ) = µ( _a_ ) = 3 and, similarly, ν _E_ ( _a_ ) +ν _E_ ( _b_ ) ν( _b_ ) ν _E_ ( _b_ ) µ( _b_ ) 

> νν(( _beae_ )) = νν _FF_ (( _beae_ )) = µµ(( _beae_ )) = 13 , yielding a violation of UB2 of Definition 12.8. 

440 

GAME THEORY – Giacomo Bonanno 

**==> picture [275 x 241] intentionally omitted <==**

**----- Start of picture text -----**<br>
a 1<br>1<br>0<br>d<br>0<br>b c<br>T T<br>0 2 0<br>3 0<br>0 B B 0<br>e<br>1 1<br>1<br>f 1<br>3<br>L R L R L R<br>2 1 2 0 0 2<br>0 1 3 1 1 1<br>1 0 0 1 1 0<br>**----- End of picture text -----**<br>


**Figure 12.15** 

Using Theorem 12.5 let us show that the assessment (σ,µ) with  _b c bB cBf d_  σ = ( _a_ , _T_ , _f_ , _L_ ) and µ =  7 3 7 3 8  is a sequential equilibrium.  10 10 18 18 18  First we check sequential rationality. For Player 1 at the root the possible payoffs are: 1 with _a,_ 0 with _b_ , 0 with _c_ (more precisely, with either _ce_ or _cf_ ) and 0 with _d_ ; thus _a_ is sequentially rational. For Player 1 at history _cB_ the possible payoffs are: 1 with _e_ and 2 with _f_ ; thus _f_ is sequentially rational. For Player 2 the possible payoffs are: 107 (3) + 103 (0) = 1021 with _T_ and 107 (0) + 103 (3) = 109 with _B_ ; thus _T_ is sequentially rational. For Player 3 the possible payoffs are: 187 (1) + 183 (0) + 188 (1) = 1518 with _L_ and 187 (0) + 183 (1) + 188 (0) = 183 with _R_ ; thus _L_ is sequentially rational. By Theorem 12.5 it only remains to show that (σ,µ) is rationalized by a choice-measurable plausibility order and is uniformly Bayesian relative to it. Indeed, (σ,µ) is rationalized by the plausibility order shown in Figure 12.16 together with a choice-measurable integer-valued representation _F_ . 

441 

GAME THEORY – Giacomo Bonanno 

**==> picture [171 x 87] intentionally omitted <==**

## **Figure 12.16** 

To see that (σ,µ) is uniformly Bayesian relative to this plausibility order, let _E_ 1, _E_ 2 and _E_ 3 be the top three equivalence classes of the order and consider the following probability distributions, which satisfy the properties of Definition 12.3 (so that (σ,µ) is Bayesian relative to this plausibility order): ν _E_ 1[(] ∅[)] = 1 , 

**==> picture [400 x 34] intentionally omitted <==**

prior that satisfies the properties of Definition 12.8 is the one shown in Figure 12.17 below: 

**==> picture [182 x 34] intentionally omitted <==**

## **Figure 12.17** 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 12.E.5 of Appendix 12.E at the end of this chapter. 

442 

GAME THEORY – Giacomo Bonanno 

## **Appendix 12.A: History-based definition of extensive-form game** 

If _A_ is a set, we denote by _A_[∗] the set of finite sequences in _A_ . If _h_ = _a_ 1[,...,] _ak_ ∈ _A_[∗] and 1 ≤ _j_ ≤ _k_ , the sequence _h_ ′ = _a_ 1[,...,] _a j_ is called a _prefix_ of _h_ (a _proper prefix_ of _h_ if _j_ < _k_ ).  If _h_ = _a_ 1[,...,] _ak_ ∈ _A_[∗] and _a_ ∈ _A_ ,  we denote the sequence _a_ 1[,...,] _ak_ , _a_ ∈ _A_[∗] by _ha_ . A _finite extensive form_ is a tuple _A_ , _H_ , _N_ ,ι,{≈ _i_ } _i_ ∈ _N_ whose elements are: 

- A finite set of actions _A_ . 

- A finite set of histories _H_ ⊆ _A_[∗] which is closed under prefixes (that is, if _h_ ∈ _H_ and _h_ ′∈ _A_[∗] is a prefix of _h_ ,  then _h_ ′∈ _H_ ). The null (or empty) history . , denoted by ∅ , is an element of _H_ and is a prefix of every history (the null history ∅ represents the root of the tree). A history _h_ ∈ _H_ such that, for every _a_ ∈ _A_ , _ha_ ∉ _H_ , is called a _terminal history_ . The set of terminal histories is denoted by _Z_ . _D_ = _H_ \ _Z_ denotes the set of nonterminal or _decision histories_ . For every decision history _h_ ∈ _D_ , we denote by _A_ ( _h_ ) the set of actions available at _h_ , that is, _A_ ( _h_ ) = { _a_ ∈ _A_ : _ha_ ∈ _H_ }. 

- A finite set _N_ = {1,..., _n_ } of players. In some cases there is also an additional, fictitious, player called _chance_ . 

- A function ι: _D_ → _N_ ∪{ _chance_ } that assigns a player to each decision history. Thus ι( _h_ ) is the player who moves at history _h_ . A game is said to be _without chance moves_ if ι( _h_ ) ∈ _N_ for every _h_ ∈ _D_ . For every 1 

- _i_ ∈ _N_ ∪{ _chance_ } , let _Di_ = ι[−] ( _i_ ) be the set of histories assigned to Player _i_ . Thus { _Dchance_ , _D_ 1,..., _Dn_ } is a partition of _D_ . If history _h_ is assigned to chance (ι( _h_ ) = _chance_ ), then a probability distribution over _A_ ( _h_ ) is given that assigns positive probability to every _a_ ∈ _A_ ( _h_ ) . 

- For every player _i_ ∈ _N_ , ≈ _i_ is an equivalence relation on _Di_ . The interpretation of _h_ ≈ _i h_ ′ is that, when choosing an action at history _h_ ∈ _Di_ , Player _i_ does not know whether she is moving at _h_ or at _h_ ′ . The equivalence class of _h_ ∈ _Di_ is denoted by _[I] i_ ( _[h]_ )[ and is called an ] _[information ]_ ′ ′ 

- _set_ of Player _i_ ; thus _Ii_ ( _h_ ) = { _h_ ∈ _Di_ : _h_ ≈ _i h_ } . The following restriction ′ 

- applies: if _h_ ′∈ _Ii_ ( _h_ ) then _A_ ( _h_ ) = _A_ ( _h_ ) , that is, the set of actions available to a player is the same at any two histories that belong to the same 

443 

## GAME THEORY – Giacomo Bonanno 

information set of that player. 

- The following property, known as _perfect recall_ , is assumed: for every Player _i_ ∈ _N_ , if _h_ 1, _h_ 2 ∈ _Di_ , _a_ ∈ _A_ ( _h_ 1) and _[h a]_ 1[   is a prefix of ] _[h]_ 2[ then, for ] every _h_ ′∈ _Ii_ ( _h_ 2 ) , there exists an _h_ ∈ _Ii_ ( _h_ 1) such that _ha_ is a prefix of _h_ ′ . Intuitively, perfect recall requires a player to remember what she knew in the past and what actions she took previously. 

- Given an extensive form, one obtains an _extensive game_ by adding, for every Player _i_ ∈ _N_ , a _utility_ (or _payoff_ ) _function U i_ : _Z_ → ℝ (where ℝ denotes the set of real numbers; recall that _Z_ is the set of terminal histories). 

Figure 12.A.1 below shows an extensive form without chance moves where _A_ = { _a_ , _b_ , _s_ , _c_ , _d_ , _e_ , _f_ , _g_ , _h_ , _m_ , _n_ }, _D_ = {∅, _a_ , _b_ , _ac_ , _ad_ , _acf_ , _ade_ , _adf_ } (to simplify the notation we write _a_ instead of ∅, _a_ , _ac_ instead of ∅, _a_ , _c_ , etc.), _Z_ = { _s_ , _ace_ , _acfg_ , _acfh_ , _adeg_ , _adeh_ , _adfm_ , _adfn_ , _bm_ , _bn_ }, _H_ = _D_ ∪ _Z_ , _A_ (∅) = { _a_ , _b_ , _s_ } , _A_ ( _a_ ) = { _c_ , _d_ }, _A_ ( _ac_ ) = _A_ ( _ad_ ) = { _e_ , _f_ }, _A_ ( _acf_ ) = _A_ ( _ade_ ) = { _g_ , _h_ }, _A_ ( _adf_ ) = _A_ ( _b_ ) = { _m_ , _n_ } , ι(∅) = 1, ι( _a_ ) = 2 , ι( _ac_ ) = ι( _ad_ ) = 3 , ι( _acf_ ) = ι( _ade_ ) = ι( _adf_ ) = ι( _b_ ) = 4 , ≈=1[ {(] ∅∅[,][)}] , ≈=2 {( _a_ , _a_ )}, ≈=3 {( _ac_ , _ac_ ),( _ac_ , _ad_ ),( _ad_ , _ac_ ),( _ad_ , _ad_ )} and ≈=4 {( _acf_ , _acf_ ),( _acf_ , _ade_ ),( _ade_ , _acf_ ),( _ade_ , _ade_ ),( _adf_ , _adf_ ),( _adf_ , _b_ ),( _b_ , _adf_ ),( _b_ , _b_ )}. The information sets containing more than one history (for example, _I_ 4[(] _b_[)] = { _adf_ , _b_ } ) are shown as rounded rectangles. The root of the tree represents the null history ∅ . 

**==> picture [214 x 187] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>s<br>a<br>b<br>2<br>c d<br>3<br>e f e f<br>4 4<br>g h g h m n m n<br>**----- End of picture text -----**<br>


**Figure 12.A.1** 

444 

GAME THEORY – Giacomo Bonanno 

If _h_ and _h_ ′ are decision histories not assigned to chance, we write _h_ ′∈ _I_ ( _h_ ) as a short-hand for _h_ ′∈ _I_ ι( _h_ )[(] _h_[)] . Thus _h_ ′∈ _I_ ( _h_ ) means that _h_ and _h_ ′ belong to the same information set (of the player who moves at _h_ ). If _h_ is a history assigned to chance, we use the convention that _I_ ( _h_ ) = { _h_ } . Given an extensive form, a _pure strategy_ of Player _i_ ∈ _N_ is a function that associates with every information set of Player _i_ an action at that information set, that is, a function _si_ : _Di_ → _A_ such that (1) _[s] i_ ( _[h]_ ) ∈ _A_ ( _h_ ) and (2) if _h_ ′∈ _Ii_ ( _h_ ) ′ then _si_ ( _h_ ) = _si_ ( _h_ ) . For example, one of the pure strategies of Player 4 in the extensive form illustrated in Figure 12.A.1 is _s_ 4 ( _acf_ ) = _s_ 4 ( _ade_ ) = _g_ and _s_ 4 ( _adf_ ) = _s_ 4 ( _b_ ) = _m_ . A _behavior strategy_ of player _i_ is a collection of probability distributions, one for each information set, over the actions available at that information set; that is, a function σ _i_ : _Di_ →∆( _A_ ) (where ∆( _A_ ) denotes the set of probability distributions over _A_ ) such that (1) σ _i_ ( _[h]_ ) is a probability ′ distribution over _A_ ( _h_ ) and (2) if _h_ ′∈ _Ii_ ( _h_ ) then σ _i_ ( _h_ ) = σ _i_ ( _h_ ) . If the game does not have chance moves, we define a behavior strategy _profile_ as an _n_ -tuple σ = (σ1,...,σ _n_ ) where, for every _i_ ∈ _N_ , σ _i_ is a behavior strategy of Player _i_ . If the game has chance moves then we use the convention that a behavior strategy profile is an ( _n_ +1)-tuple σ = (σ1,...,σ _n_ ,σ _chance_ ) where, if _h_ is a history assigned to chance and _a_ ∈ _A_ ( _h_ ) , then σ _chance_ ( _[h]_ )( _[a]_ ) is the probability associated with _a_ . When there is no risk of ambiguity (e.g. because no action is assigned to more than one information set) we shall denote by σ( _a_ ) the probability assigned to 17 action _a_ by the relevant component of the strategy profile σ . Note that a pure strategy is a special case of a behavior strategy where each probability distribution is degenerate. A behavior strategy is _completely mixed at history h_ ∈ _D_ if, for every _a_ ∈ _A_ ( _h_ ) , σ( _a_ ) > 0 .  For example, in the extensive form of  _a b s_  Figure 12.A.1 a possible behavior strategy for Player 1 is   , which  0 0 1 can be more simply denoted by _s_ (and which coincides with a pure strategy of  _c d_  Player 1) and a possible behavior strategy of Player 2 is  1 2  (which is a  3 3  completely mixed strategy). 

> 17 If _h_ ∈ _Di_ and σ _i_ is the _ith_ component of σ , then σ _i_ ( _[h]_ ) is a probability distribution over _A_ ( _h_ ) ; thus if _a_ ∈ _A_ ( _h_ ) then σ _i_ ( _[h]_ )( _[a]_ ) is the probability assigned to action _a_ by σ _i_ ( _[h]_ ) :  we denote σ _i_ ( _[h]_ )( _[a]_ ) more succinctly by σ( _a_ ) . 

445 

GAME THEORY – Giacomo Bonanno 

## **Appendix 12.B: Proof of Theorem 12.4 using Theorem 12.5** 

We prove Theorem 12.4, namely that a sequential equilibrium is an independent perfect Bayesian equilibrium, using Theorem 12.5. To simplify the notation, we will assume that no action is available at more than one information set, that is, that if _a_ ∈ _A_ ( _h_ ) ∩ _A_ ( _h_ ′) then _h_ ′∈ _I_ ( _h_ ) (this is without loss of generality, because we can always rename some of the actions). 

> Let (σ,µ) be a sequential equilibrium. First we show that Property _IND_ 1 is satisfied. By Theorem 12.5 there is a choice measurable plausibility order ≾ that rationalizes (σ,µ) . Let _F_ be an integer-valued representation of ≾ that satisfies Property CM of Definition 12.6 and let _h_ ′∈ _I_ ( _h_ ) and _a_ ∈ _A_ ( _h_ ) . Suppose that _h_ ≾ _h_ ′ ; then _F_ ( _h_ ) ≤ _F_ ( _h_ ′) , that is, _F_ ( _h_ ) − _F_ ( _h_ ′) ≤ 0 and thus, by CM, _F_ ( _ha_ ) − _F_ ( _h a_ ′ ) ≤ 0 , that is, _F_ ( _ha_ ) ≤ _F_ ( _h a_ ′ ) , which implies that _ha_ ≾ _h a_ ′ ; conversely, if _ha_ ≾ _h a_ ′ then _F_ ( _ha_ ) − _F_ ( _h a_ ′ ) ≤ 0 and, by Property CM, _F_ ( _h_ ) − _F_ ( _h_ ′) ≤ 0 , which implies that _h_ ≾ _h_ ′ . Thus Property _IND_ 1 is satisfied. Next we shows that Property CM is equivalent to the following property: 

if _h_ ′∈ _I_ ( _h_ ) and _a_ , _b_ ∈ _A_ ( _h_ ) then _F_ ( _hb_ ) − _F_ ( _ha_ ) = _F_ ( _h b_ ′ ) − _F_ ( _h a_ ′ ) (♦) Let ≾ be a plausibility order on the set of histories _H_ and let _F_ : _H_ → ℕ be an integer-valued representation of ≾ that satisfies Property CM of Definition 12.6. Without loss of generality (see Remark 12.2), we can assume that _F_ (∅) = 0 . For every decision history _h_ and action _a_ ∈ _A_ ( _h_ ) , define λ( _a_ ) = _F_ ( _ha_ ) − _F_ ( _h_ ) .  The function λ: _A_ → ℕ is well defined,  since, by assumption, no action is available at more than one information set and, by CM, if _h_ ′∈ _I_ ( _h_ ) then _F_ ( _h a_ ′ ) − _F_ ( _h_ ′) = _F_ ( _ha_ ) − _F_ ( _h_ ) . Then, for every history _m h_ = _a_ 1, _a_ 2 ,..., _am_ , _F_ ( _h_ ) = ∑ λ( _ai_ ) . In fact, _i_ =1 

**==> picture [317 x 35] intentionally omitted <==**

(recall that _F_ (∅) = 0 ).  Thus, for every _h_ ∈ _D_ and _a_ ∈ _A_ ( _h_ ) , _F_ ( _ha_ ) = _F_ ( _h_ ) + λ( _a_ ) . Hence, _F_ ( _hb_ ) − _F_ ( _ha_ ) = _F_ ( _h_ ) + λ( _b_ ) − ( _F_ ( _h_ ) + λ( _a_ )) = λ( _b_ ) − λ( _a_ ) and _F_ ( _h b_ ′ ) − _F_ ( _h a_ ′ ) = _F_ ( _h_ ′) + λ( _b_ ) − ( _F_ ( _h_ ′) + λ( _a_ )) = λ( _b_ ) − λ( _a_ ) so that _F_ ( _hb_ ) − _F_ ( _ha_ ) = _F_ ( _h b_ ′ ) − _F_ ( _h a_ ′ ) . Thus we have shown that CM implies (♦). Now we show the converse, namely that (♦) implies (CM). Let ≾ be a 

446 

GAME THEORY – Giacomo Bonanno 

plausibility order on the set of histories _H_ and let _F_ : _H_ → ℕ be an integervalued representation of ≾ that satisfies (♦). Select arbitrary _h_ ′∈ _I_ ( _h_ ) and _a_ ∈ _A_ ( _h_ ) . Let _b_ ∈ _A_ ( _h_ ) be a plausibility-preserving action at _h_ (there must be at least one such action: see Definition 12.1); then, _h_ ~ _hb_ and _h_ ′ ~ _h b_ ′ . Hence, ′ ′ since _F_ is a representation of ≾ , _F_ ( _hb_ ) = _F_ ( _h_ ) and _F_ ( _h b_ ) = _F_ ( _h_ ) so that _F_ ( _h_ ′) − _F_ ( _h_ ) = _F_ ( _h b_ ′ ) − _F_ ( _hb_ ) .  By (♦), _F_ ( _h b_ ′ ) − _F_ ( _hb_ ) = _F_ ( _h a_ ′ ) − _F_ ( _ha_ ) . From the last two equalities it follows that _F_ ( _h_ ′) − _F_ ( _h_ ) = _F_ ( _h a_ ′ ) − _F_ ( _ha_ ) , that is, CM holds. Since Property CM is equivalent to Property (♦) and the latter implies Property _IND_ 2 , we have also proved that a sequential equilibrium satisfies _IND_ 2 . 

**==> picture [400 x 374] intentionally omitted <==**

447 

GAME THEORY – Giacomo Bonanno 

## **Appendix 12.E: Exercises** 

## **12.E.1. Exercises for Section 12.1: Belief revision and** _**AGM**_ **consistency** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 12.1** . Consider the following game: 

**==> picture [280 x 315] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>s<br>2<br>a 0<br>b 1<br>2 0<br>c d<br>3<br>e f e f<br>4<br>1<br>1 g h g h g h g h<br>3<br>3<br>2 1 3 3 1 3 3 2<br>0 1 0 1 1 0 0 0<br>2 1 0 1 3 1 1 2<br>2 1 0 3 2 1 3 2<br>**----- End of picture text -----**<br>


Determine if  there is a plausibility order that rationalizes the following assessment (Definition 12.2): 

**==> picture [367 x 37] intentionally omitted <==**

448 

GAME THEORY – Giacomo Bonanno 

**Exercise 12.2** . Consider again the game of Exercise 12.1. Find all the assessments that are rationalized by the following plausibility order: 

**==> picture [231 x 87] intentionally omitted <==**

## **12.E.2. Exercises for Section 12.2: Bayesian consistency** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 12.3** . Consider the game of Figure 12.4, reproduced below, and the 

**==> picture [395 x 36] intentionally omitted <==**

which is rationalized by the plausibility order 

**==> picture [256 x 51] intentionally omitted <==**

**==> picture [214 x 219] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>c<br>2<br>0<br>a b<br>0<br>1 3<br>4 4<br>d e 2 f<br>g<br>3 1<br>0 4<br>1<br>4 2<br>4<br>f 13 23 g 13 f g 23 d e d e<br>1 0 1 3 1 3 2 3<br>2 2 3 3 2 0 2 1<br>0 3 1 2 1 2 0 1<br>**----- End of picture text -----**<br>


449 

GAME THEORY – Giacomo Bonanno 

Let _F_ = { _a_ , _ad_ , _adf_ , _adg_ , _b_ , _bf_ , _bg_ , _bfd_ , _bgd_ } be the middle equivalence class of the plausibility order.  It was shown in Section 12.2 that the probability  _a ad b bf bg_  distribution ν _F_ =  1 1 3 1 2  satisfies the properties of Definition  8 8 8 8 8  12.3. Show that there is no other probability distribution on _F_ that satisfies those properties. 

**==> picture [400 x 233] intentionally omitted <==**

**----- Start of picture text -----**<br>
Exercise 12.4 . Consider the following extensive-form and the assessment<br>  L R ℓ r    a b c d e <br>σ =  f , A , 1 1 1 4 , D  , µ =  0 1 2 3 1  .<br>  2 2 5 5    3 3 4 4 <br>1 2 A<br>f<br>B<br>e<br>a b c d<br>[0] 2 [1/3] [2/3] [3/4] 2 [1/4]<br>L R L R L R ℓ r ℓ r<br>1 1 1 1 1 1 1 4 1 4<br>2 2 2 2 2 2 5 5 5 5<br>3<br>D<br>C<br>**----- End of picture text -----**<br>


- **(a)** Verify that the given assessment is rationalized by the plausibility order 

**==> picture [210 x 51] intentionally omitted <==**

- **(b)** Let _E_ be the top equivalence class of the plausibility order: _E_ = {∅, _f_ , _fA_ } . Show that there is a unique probability distribution ν _E_ on _E_ that satisfies the properties of Definition 12.3. 

**==> picture [400 x 92] intentionally omitted <==**

450 

GAME THEORY – Giacomo Bonanno 

## **12.E.3. Exercises for Section 12.3: Perfect Bayesian equilibrium** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 12.5** . Consider the following extensive-form game: 

**==> picture [276 x 344] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a b<br>2 2<br>0<br>c d 1<br>3<br>e e<br>f f<br>1<br>1<br>h h h<br>1 g g g<br>3<br>3 1 3 3 1 3<br>0 1 0 1 1 0<br>2 1 0 1 3 1<br>**----- End of picture text -----**<br>


Find two  perfect Bayesian equilibria (σ,µ) and (σ′,µ′) where both σ and σ ′ are pure-strategy profiles and σ ≠ σ ′ . 

451 

GAME THEORY – Giacomo Bonanno 

**Exercise 12.6** . Consider the following game: 

**==> picture [260 x 293] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>s<br>3<br>a 0<br>b 1<br>2 0<br>c d<br>3<br>e f e f<br>4<br>1<br>2 g h g h g h g h<br>2<br>3<br>2 1 3 3 1 3 3 2<br>2 2 0 6 2 1 0 0<br>3 1 0 4 1 3 1 2<br>2 3 0 2 2 3 3 2<br>**----- End of picture text -----**<br>


Prove that the following assessment is a  perfect Bayesian equilibrium: 

**==> picture [349 x 37] intentionally omitted <==**

## **12.E.3. Exercises for Section 12.4:  Adding independence** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 12.7** . Draw an extensive form where Player 1 moves first and Player 2 moves second without being informed of Player 1’s choice. Player 1 chooses between _a_ and _b,_ while Player 2’s choices are _c, d_ and _e._ Find an assessment (σ,µ) which is rationalized by a plausibility order that satisfies Property _IND_ 1 but fails Property _IND_ 2 . 

452 

GAME THEORY – Giacomo Bonanno 

**Exercise 12.8** . Find an extensive form and an assessment (σ,µ) which is rationalized by a plausibility order that violates Properties _IND_ 1 but satisfies Property _IND_ 2 and, furthermore,  µ  satisfies Property _IND_ 3 . 

## **12.E.1. Exercises for Section 12.5:  Filling the gap between perfect Bayesian equilibrium and sequential equilibrium** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 12.9** . Consider the following (partial) extensive form: 

**==> picture [395 x 310] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a<br>b e<br>c d<br>b 2 c d 2 e<br>h<br>g h g r s r s<br>3 dr<br>bg<br>ch 3 es<br>bh 3 ds<br>cg 3 er<br>**----- End of picture text -----**<br>


Using Theorem 12.5, prove that there is no sequential equilibrium (σ,µ) where σ = ( _a_ , _g_ , _r_ ,...) (that is, σ assigns probability 1 to _a, g_ and _r_ ), µ( _c_ ) = µ( _e_ ) = µ( _ch_ ) = 0 and µ( _h_ ) > 0 for every other decision history _h_ . [Hint: consider all the possible plausibility orders that rationalize (σ,µ) .] 

453 

GAME THEORY – Giacomo Bonanno 

## **Exercise 12.10** . Consider the game of Figure 12.4, reproduced below: 

**==> picture [252 x 219] intentionally omitted <==**

**----- Start of picture text -----**<br>
a 1<br>1<br>0<br>d<br>0 b c<br>T T<br>0 2 0<br>3 0<br>0 B B 0<br>e<br>1 1<br>1<br>f 1<br>3<br>L R L R L R<br>2 1 2 0 0 2<br>0 1 3 1 1 1<br>1 0 0 1 1 0<br>**----- End of picture text -----**<br>


Let (σ,µ) be an assessment with σ = ( _a_ , _T_ , _f_ , _L_ ) (highlighted by double edges; note that σ  is a subgame-perfect equilibrium), µ( _b_ ) > 0 and µ( _c_ ) > 0 . **(a)** Prove that (σ,µ) can be rationalized by a choice-measurable plausibility order only if µ  satisfies the following condition: µ( _bB_ ) > 0 if and only if µ( _cBf_ ) > 0 

- **(b)** Prove that if,  besides from being rationalized by a choice-measurable plausibility order ≾ , (σ,µ) is also uniformly Bayesian relative to ≾ (Definition 12.8), then µ  satisfies the following condition: 

**==> picture [187 x 28] intentionally omitted <==**

454 

GAME THEORY – Giacomo Bonanno 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

## **Exercise 12.11** . **(Challenging Question)** .  Consider the following game: 

**==> picture [353 x 373] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>L R<br>M<br>2<br>r<br>ℓ ℓ r ℓ r<br>m m<br>m<br>0 1<br>0 1<br>0 0<br>3 1<br>a 1<br>a b<br>b 1<br>1 0<br>0 1 0 1<br>1 1<br>1 0<br>0 1<br>3<br>c d c d<br>1 0 3 1 0<br>1 0 1 0<br>1 0 e f e f 0 1<br>0 1 0 0<br>0 1 0 1<br>0 1 1 0<br>**----- End of picture text -----**<br>


> Let (σ,µ) be the following assessment: σ = ( _M_ , ℓ, _a_ , _c_ , _e_ ) (highlighted by  _L M R L_ ℓ _Mr Lm Rr Mm R_ ℓ  double edges) and µ =   (the  0 1 0 0 1 1 0 0 1  decision histories _h_ such that µ( _h_ ) = 1 are denoted by large black dots and the decision histories _h_ such that µ( _h_ ) = 0 are denoted by small grey dots). 

- **(a)** Prove that (σ,µ) is an independent perfect Bayesian equilibrium (Definition 12.5). 

- **(b)** Using Theorem 12.5 prove that (σ,µ) is not a sequential equilibrium. [Hint: prove that (σ,µ) cannot be rationalized by a choice-measurable plausibility order (Definition 12.7).] 

455 

GAME THEORY – Giacomo Bonanno 

## **Appendix 12.S: Solutions to exercises** 

**Exercise 12.1** .  From σ we get that the plausibility preserving actions are _a, s, d, e, f_ and _g_ . Thus _ade_ is as plausible as _adf_ (by transitivity, since each of them is as plausible as _ad_ ) and each of them is more plausible than both _acf_ [since (1) _ad_ is more plausible than _ac_ , (2) _ade_ and _adf_ are as plausible as _ad_ and (3) _acf_ is as plausible as _ac_ ] and _b_ [since (1) _a_ is more plausible than _b_ and (2) _ade_ and _adf_ are as plausible as _ad_ , which in turn is as plausible as _a_ ]. Hence the most plausible histories in Player 4’s information set are _ade_ and _adf_ . It follows that it must be that µ( _ade_ ) > 0 , µ( _adf_ ) > 0 , µ( _acf_ ) = 0 and µ( _b_ ) = 0 . Hence the given assessment cannot be rationalized by a plausibility order. 

**Exercise 12.2** .  The plausibility-preserving actions are _s, c, d, e_ and _g._ Thus the  _a b s c d e f g h_  strategy profile must be of the form σ =  0 0 1 _p_ 1− _p_ 1 0 1 0  with 0 < _p_ < 1. At Player 3’s information set _ac_ and _ad_ are equally plausible and at Player 4’s information set _ade_ and _b_ are equally plausible and each is more plausible than _acf_ and _adf_ . Thus the system of beliefs must be of the form  _ac ad acf ade adf b_  µ =  _q_ 1− _q_ 0 _r_ 0 1− _r_  with 0 < _q_ < 1 and 0 < _r_ < 1. 

+ **Exercise 12.3** .  Since _D_ µ ∩ _F_ = { _a_ , _ad_ , _b_ , _bf_ , _bg_ }, Property B1 of Definition 12.3 requires that ν _F_ ( _[h]_ ) > 0 if and only if _h_ ∈{ _a_ , _ad_ , _b_ , _bf_ , _bg_ }. Let ν _F_ ( _[d]_ ) = _p_ ∈ (0,1) and ν _F_ ( _[b]_ ) = _q_ ∈ (0,1) . The, by Property B2 of Definition 12.3, ν _F_ ( _[ad]_ ) = ν _F_ ( _[a]_ ) ×σ( _d_ ) = _p_ ×1 = _p_ , ν _F_ ( _bf_ ) =ν _F_ ( _b_ ) ×σ( _f_ ) = _q_ × 13 and ν _F_ ( _[bg]_ ) = . ν _F_ ( _[b]_ ) ×σ( _g_ ) = _q_ × 23 Thus ν _F_ =  _a ad b bf_ 1 _bg_ 2  and the sum of these  _p p q_ 3 _q_ 3 _q_  probabilities must be 1: 2 _p_ + 2 _q_ = 1 , that is _p_ + _q_ = 12 .  let _I_ 2 = { _a_ , _bf_ , _bg_ } be the information set of Player 2 and _I_ 3 = { _b_ , _ad_ , _ae_ } the information set of Player 3. Then ν _F_ ( _I_ 2 ) =ν _F_ ( _a_ ) +ν _F_ ( _bf_ ) +ν _F_ ( _bg_ ) = _p_ + 13 _q_ + 32 _q_ = _p_ + _q_ = 12 and ν _F_ ( _I_ 3) =ν _F_ ( _b_ ) + ν _F_ ( _ad_ ) +ν _F_ ( _ae_ ) = _q_ + _p_ + 0 = 12 . Thus νν _FF_ (( _Ia_ 2)) = _p_ 12 = 2 _p_ and, by Property B3, we need this to be equal to µ( _a_ ) = 14 ; solving 2 _p_ = 14 we get _p_ = 18 . Similarly, νν _FF_ (( _Ib_ 3)) = _q_ 12 = 2 _q_ and, by  Property B3, we need this to be 

456 

GAME THEORY – Giacomo Bonanno 

equal to µ( _b_ ) = 34 ; solving 2 _q_ = 34 we get _q_ = 83 (alternatively, we could have derived _q_ = 83 from _p_ = 18 and _p_ + _q_ = 12 ). 

**Exercise 12.4** . **(a)** The plausibility-preserving actions are _f_ , _A_ , _L_ , _R_ , ℓ, _r_ and _D_ and these are precisely the actions that are assigned positive probability by σ. Furthermore, the most plausible actions in information set { _a,b,c_ } are _b_ and _c_ and the two actions in information set { _d,e_ } are equally plausible. This is + consistent with the fact that _D_ µ = {∅, _f_ , _b_ , _c_ , _d_ , _e_ , _er_ } . Thus the properties of Definition 12.2 are satisfied. 

**(b)** By Property B1 of Definition 12.3 the support of ν _E_ must be + _D_ µ ∩ _E_ = {∅, _f_ } and by Property B2 it must be that ν _E_ ( _f_ ) =ν _E_ (∅) ×σ( _f_ ) =ν _E_ (∅) ×1 =ν _E_ (∅). Thus the only solution is ν _E_ (∅) =ν _E_ ( _[f]_ ) = 12 . 

+ **(c)** Since _D_ µ ∩ _F_ = { _b_ , _c_ , _d_ , _e_ , _er_ } , by Property B1 of Definition 12.3 the support of the probability distribution must coincide with the set { _b_ , _c_ , _d_ , _e_ , _er_ } , which ˆ is indeed true for both ν _F_ and ν _F_ . By Property B2, the probability of _er_ must be equal to the probability of _e_ times σ( _r_ ) = 45 and this is indeed true for both ˆ ν _F_ and ν _F_ . By Property B3, the conditional probability ν _F_ ( _a_ ) +νν _FF_ (( _bb_ )) +ν _F_ ( _c_ ) = 0 + 1322013220 + 13240 = 13 must be equal to µ( _b_ ) and this is indeed 

**==> picture [400 x 30] intentionally omitted <==**

be equal to µ( _d_ ) and this is also true. Similar computations show that ˆ νˆˆ _F_ ( _b_ ) ˆ = µ( _b_ ) and ˆ νˆ _F_ ( _d_ ˆ) = µ( _d_ ) . ν _F_ ( _a_ ) +ν _F_ ( _b_ ) +ν _F_ ( _c_ ) ν _F_ ( _d_ ) +ν _F_ ( _e_ ) 

457 

GAME THEORY – Giacomo Bonanno 

**Exercise 12.5** .  The game under consideration is: 

**==> picture [168 x 210] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a b<br>2 2<br>0<br>c d 1<br>3<br>e f e f<br>1<br>1<br>1 g h g h g h<br>3<br>3 1 3 3 1 3<br>0 1 0 1 1 0<br>2 1 0 1 3 1<br>**----- End of picture text -----**<br>


One perfect Bayesian equilibrium  is 

**==> picture [254 x 36] intentionally omitted <==**

Let us first verify sequential rationality. For Player 1, at the root, _b_ gives a payoff of 2, while _a_ gives a payoff of 1; thus _b_ is sequentially rational. For Player 2, _c_ gives a payoff of 1 and _d_ a payoff of 0; thus _c_ is sequentially rational. For Player 3, _e_ gives a payoff of 3, while _f_ gives a payoff of 2; thus _e_ is sequentially rational. For Player 1 at his bottom information set, _g_ gives a payoff of ( 12 ) 3 + ( 12 )3 = 3 and _h_ gives a payoff of ( 12 )1+ ( 12 )3 = 2 ; thus _g_ is sequentially rational. 

The following plausibility order rationalizes the above assessment: 

**==> picture [203 x 87] intentionally omitted <==**

Name the equivalence classes of this order _E_ 1, _E_ 2,..., _E_ 5 (with _E_ 1 being the top one and _E_ 5 the bottom one). Then the following probability distributions on the sets _[E] i_ ∩ _D_ µ+ ( _i_ =1,2,3: note _[E] i_ ∩ _D_ µ+ ≠∅ if and only if _i_ ∈{1,2,3} , since 

458 

GAME THEORY – Giacomo Bonanno 

**==> picture [403 x 54] intentionally omitted <==**

Another perfect Bayesian equilibrium  is: 

**==> picture [255 x 36] intentionally omitted <==**

Sequential rationality is easily verified. The assessment is rationalized by: 

 ∅, _a_ , _ad_ , _ade_ , _adeh_ most plausible     _b_ , _ac_ , _ace_ , _adf_ , _adfh_   _acf_ , _acfh_ , _adeg_     _acfg_ , _adfg_ least plausible  Only the top equivalence class _E_ 1 = {∅, _a_ , _ad_ , _ade_ , _adeh_ } has a non-empty + intersection with _D_ µ = {∅, _a_ , _ad_ , _ade_ } . The following probability distribution  ∅ _a ad ade_  satisfies the properties of Definition 12.3: ν _E_ 1 =  1 1 1 1  .  4 4 4 4  

**Exercise 12.6** .  The game under consideration is: 

**==> picture [218 x 246] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>s<br>3<br>a 0<br>b 1<br>2 0<br>c d<br>3<br>e f e f<br>4<br>1<br>2 g h g h g h g h<br>2<br>3<br>2 1 3 3 1 3 3 2<br>2 2 0 6 2 1 0 0<br>3 1 0 4 1 3 1 2<br>2 3 0 2 2 3 3 2<br>**----- End of picture text -----**<br>


459 

GAME THEORY – Giacomo Bonanno 

**==> picture [353 x 50] intentionally omitted <==**

First we verify sequential rationality. For Player 1 the possible payoffs are: 

**==> picture [328 x 53] intentionally omitted <==**

Thus _s_ is sequentially rational.      For Player 2 the possible payoffs are: 

from _c_ : 13 (2) + 23 (2) = 2 .  Thus both _c_ and _d_ are from _d_ : 13 [ 12 (0) + 12 (6)] + 32 [ 12 (2) + 12 (1)] = 2 sequentially rational and so is any mixture of the two, in particular the mixture  _c d_  .  1 1   2 2  

For Player 3 the possible payoffs are: 

from _e_ : 12 (2) + 12 [ 12 (0) + 12 (4)] = 2 from _f_ : 12 [ 12 (3) + 12 (1)] + 12 [ 12 (1) + 12 (3)] = 2 .   Thus both _e_ and _f_ are sequentially rational and so is any mixture of the two, in particular the mixture  _e f_  .  1 2   3 3  

For Player 4 the possible payoffs are as follows: From _g_ : 112 (2) + 111 (0) + 112 (2) + 116 (3) = 1126 and from _h_ : 112 (3) + 111 (2) + 112 (3) + 116 (2) = 1126 . Thus both _g_ and _h_ are rational and so is any mixture of the two, in particular  _g h_  the mixture  1 1  .  2 2  

For AGM consistency, note that all of the actions, except _a_ and _b_ , are plausibility preserving and, furthermore, all decision histories are assigned positive probability by µ. Thus there is only one plausibility order that rationalizes the given assessment, namely the one that has only two equivalence classes: the top one being {∅, _s_ } and the other one consisting of all the remaining histories. For Bayesian consistency, the probability distribution for the top equivalence class is the trivial one that assigns probability 1 to the null history ∅ . Let _E_ = _H_ \{∅, _s_ } be the other equivalence class and note that 

460 

GAME THEORY – Giacomo Bonanno 

+ _E_ ∩ _Dm_ = { _a_ , _ac_ , _ad_ , _acf_ , _ade_ , _adf_ , _b_ } . In order for a probability distribution ν _E_ to satisfy the properties of Definition 12.3, the support of ν _E_ must be the set { _a_ , _ac_ , _ad_ , _acf_ , _ade_ , _adf_ , _b_ } (Property B1). Let ν _E_ ( _[a]_ ) = _p_ ; then by Property B2 it must be that ν _E_ ( _ac_ ) =ν _E_ ( _ad_ ) = 2 _p_ (since σ( _c_ ) = σ( _d_ ) = 12 ), ν _E_ ( _acf_ ) =ν _E_ ( _adf_ ) = 3 _p_ (since σ( _c_ ) ×σ( _f_ ) = σ( _d_ ) ×σ( _f_ ) = 12 × 32 = 13 ) and ν _E_ ( _[ade]_ ) = 6 _p_ (since σ( _d_ )×σ( _e_ ) = 12 × 13 = 16 ). Thus ν _E_ must be of the form  _a acp adp acfp adep adfp b_  with the sum equal to 1, that is, 176 _p_ + _q_ = 1.  _p_ 2 2 3 6 3 _q_  Furthermore, by Property B3, it must be that 

**==> picture [400 x 86] intentionally omitted <==**

**==> picture [210 x 33] intentionally omitted <==**

Thus we have shown that the given assessment is AGM- and Bayes-consistent and sequentially rational, hence a  perfect Bayesian equilibrium . 

**Exercise 12.7** .  The extensive form is as follows: 

**==> picture [400 x 215] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a b<br>2<br>c d e c d e<br> a b c d e   a b <br>Let  σ =   ,  µ =   . This assessment is rationalized by the<br> 1 0 1 0 0   1 0 <br>following plausibility order:<br>**----- End of picture text -----**<br>


461 

GAME THEORY – Giacomo Bonanno 

**==> picture [125 x 106] intentionally omitted <==**

which satisfies Property _IND_ 1 (since _a_ ≺ _b_ and _ac_ ≺ _bc_ , _ad_ ≺ _bd_ , _ae_ ≺ _be_ ) but fails Property _IND_ 2 since _b_ ∈ _I_ ( _a_ ) and _ad_ ≺ _ae_ (implying that, conditional on _a_ , _d_ is more plausible than _e_ ) but _be_ ≺ _bd_ (implying that, conditional on _b_ , _e_ is more plausible than _d_ ). 

**Exercise 12.8** .  The game of Figure 12.7, reproduced below, provides such an example: 

1 _c_ 1 0 _a b_ 0 _d d_ 0 [1] 2 [0] 0 1 0 0 _e e_ 0 [0] 3 [1] _f g f g_ 2 0 0 1 2 0 1 1 1 0 0 1 Consider the assessment σ = ( _c_ , _d_ , _g_ ) (highlighted by double edges), together  _a b ae be_  with the system of beliefs µ =   . This assessment is rationalized  1 0 0 1   ∅, _c_ most plausible    _a_ , _ad_    _b_ , _bd_  by the plausibility order  _be_ , _beg_  which violates Property  _ae_ , _aeg_     _bef_     _aef_ least plausible  

462 

GAME THEORY – Giacomo Bonanno 

_IND_ 1 , since _a_ ≺ _b_ and _be_ ≺ _ae_ . On the other hand, the above plausibility order satisfies Property _IND_ 2 since (1) _ad_ ≺ _ae_ and _bd_ ≺ _be_ and (2) _aeg_ ≺ _aef_ and _beg_ ≺ _bef_ . Furthermore, µ satisfies Property _IND_ 3 : trivially, since _a_ , _be_ ∈ _D_ µ+ but _ae_ , _b_ ∉ _D_ µ+ . 

## **Exercise 12.9** .  The game under consideration is the following: 

**==> picture [340 x 266] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>a<br>b e<br>c d<br>b 2 c d 2 e<br>h<br>g h g r s r s<br>bg 3 dr<br>ch 3 es<br>bh 3 ds<br>cg 3 er<br>**----- End of picture text -----**<br>


Consider an arbitrary assessment of the form (σ,µ) where σ = ( _a_ , _g_ , _r_ ,...) , µ( _c_ ) = µ( _e_ ) = µ( _ch_ ) = 0 and µ( _h_ ) > 0 for every other decision history _h_ . There are plausibility orders that rationalize (σ,µ) , for example the following: 

**==> picture [342 x 106] intentionally omitted <==**

First we show that any plausibility order ≾ that rationalizes (σ,µ) must satisfy the following properties: 

463 

GAME THEORY – Giacomo Bonanno 

- _c_ ∼ _e_ [because, by P2 of Definition 12.2, _cg_ ∼ _er_ (since _cg_ ∈ _I_ ( _er_ ) , µ( _cg_ ) > 0 and µ( _er_ ) > 0 ) and, by P1 of Definition 12.2, _c_ ∼ _cg_ and _e_ ∼ _er_ (since both _g_ and _r_ are plausibility preserving) and thus, by transitivity, _c_ ∼ _e_ ], 

- • _es_ ≺ _ch_ [this follows from P2 of Definition 12.2, since _es_ and _ch_ belong to the same information set and µ( _es_ ) > 0 , while µ( _ch_ ) = 0 ], 

- • _b_ ∼ _d_ [because, by P2 of Definition 12.2, _bg_ ∼ _dr_ (since _bg_ ∈ _I_ ( _dr_ ) , µ( _bg_ ) > 0 and µ( _dr_ ) > 0 ) and, by P1 of Definition 12.2, _b_ ∼ _bg_ and _d_ ∼ _dr_ (since both _g_ and _r_ are plausibility preserving) and thus, by transitivity, _b_ ∼ _d_ ], 

- _bh_ ∼ _ds_ [by P2 of Definition 12.2, because _bh_ ∈ _I_ ( _ds_ ) , µ( _bh_ ) > 0 and µ( _ds_ ) > 0 . 

- Next we show that no plausibility order that rationalizes (σ,µ) is choice measurable. Select an arbitrary plausibility order that rationalizes (σ,µ) and let _F_ be an integer valued representation of it. Then the following must be true: (1) _F_ ( _e_ ) − _F_ ( _es_ ) > _F_ ( _c_ ) − _F_ ( _ch_ ) (because _c_ ∼ _e_ , implying that _F_ ( _c_ ) = _F_ ( _e_ ) , and _es_ ≺ _ch_ , implying that _F_ ( _es_ ) < _F_ ( _ch_ ) ), 

- (2) _F_ ( _b_ ) − _F_ ( _bh_ ) = _F_ ( _d_ ) − _F_ ( _ds_ ) (because _bh_ ∼ _ds_ , implying that _F_ ( _bh_ ) = _F_ ( _ds_ ) , and _b_ ∼ _d_ , implying that _F_ ( _b_ ) = _F_ ( _d_ ) ), 

Thus if, as required by choice measurability, _F_ ( _c_ ) − _F_ ( _ch_ ) = _F_ ( _b_ ) − _F_ ( _bh_ ) then, by (1) and (2), _F_ ( _e_ ) − _F_ ( _es_ ) > _F_ ( _d_ ) − _F_ ( _ds_ ) , which violates choice measurability. It follows from Theorem 12.5 that, since any plausibility ordering that rationalizes (σ,µ) is not choice measurable, (σ,µ) cannot be a sequential equilibrium. 

464 

GAME THEORY – Giacomo Bonanno 

**Exercise 12.10** .  The game under consideration is the following: 

**==> picture [226 x 198] intentionally omitted <==**

**----- Start of picture text -----**<br>
a 1<br>1<br>0<br>d<br>0 b c<br>T T<br>0 2 0<br>3 0<br>0 B B 0<br>e<br>1 1<br>1<br>f 1<br>3<br>L R L R L R<br>2 1 2 0 0 2<br>0 1 3 1 1 1<br>1 0 0 1 1 0<br>**----- End of picture text -----**<br>


Let (σ,µ) be an assessment with σ = ( _a_ , _T_ , _f_ , _L_ ) , µ( _b_ ) > 0 and µ( _c_ ) > 0 . **(a)** We have to prove that (σ,µ) can be rationalized by a choice-measurable plausibility order only if µ  satisfies the following condition: µ( _bB_ ) > 0 if and only if µ( _cBf_ ) > 0 . 

Let ≾ be a choice measurable plausibility order that rationalizes (σ,µ) and let _F_ be an integer-valued representation of ≾ that satisfies choice measurability. Since µ( _b_ ) > 0 and µ( _c_ ) > 0 , by P2 of Definition 12.2, _b_ ~ _c_ and thus _F_ ( _b_ ) = _F_ ( _c_ ) ; by choice measurability, _F_ ( _b_ ) − _F_ ( _c_ ) = _F_ ( _bB_ ) − _F_ ( _cB_ ) and thus _F_ ( _bB_ ) = _F_ ( _cB_ ) , so that _bB_ ~ _cB_ . Since σ( _f_ ) > 0 , by P1 of Definition 12.2, _cB_ ~ _cBf_ and therefore, by transitivity of ≾ , _bB_ ~ _cBf_ . Hence if µ( _bB_ ) > 0 then, by P2 of Definition 12.2, _bB_ ∈ _Min_ ≾{ _bB_ , _cBf_ , _d_ } (for any set _S_ ⊆ _H_ , _Min_ ≾ _S_ ={ _h_ ∈ _S_ : _h_ ≾ _h_ ′, for all _h_ ′∈ _S_ } ) and thus _cBf_ ∈ _Min_ ≾{ _bB_ , _cBf_ , _d_ } so that, by P2 of Definition 12.2, µ( _cBf_ ) > 0 . The proof that if µ( _cBf_ ) > 0 then µ( _bB_ ) > 0 is analogous. 

465 

GAME THEORY – Giacomo Bonanno 

**(b)** We have to prove that if,  besides from being rationalized by a choicemeasurable plausibility order ≾ , (σ,µ) is also uniformly Bayesian relative to ≾ (Definition 12.8), then µ  satisfies the following condition: 

**==> picture [187 x 29] intentionally omitted <==**

Suppose that µ( _b_ ) > 0 , µ( _c_ ) > 0 (so that _b_ ~ _c_ ) and µ( _bB_ ) > 0 . Let ν be a fullsupport common prior that satisfies the properties of Definition12.8. Then, by ν( _c_ ) ν( _cB_ ) UB2, = and, by UB1, since σ( _f_ ) = 1 , ν( _b_ ) ν( _bB_ ) ν( _cBf_ ) =ν( _cB_ ) ×σ( _f_ ) =ν( _cB_ ) .  Let _E_ be the equivalence class that contains _b_ . Then _E_ ∩ _D_ µ+ = { _b_ , _c_ }. Since ν _E_ ( )⋅=ν(  | ⋅ _E_ ∩ _D_ µ+ ) , by B3 of Definition 12.3, µ( _b_ ) = ν( _b_ ) and µ( _c_ ) = ν( _c_ ) , so that µ( _c_ ) = ν( _c_ ) .  Let _G_ be the ν( _b_ ) +ν( _c_ ) ν( _b_ ) +ν( _c_ ) µ( _b_ ) ν( _b_ ) equivalence class that contains _bB_ .  Then, since − by hypothesis − µ( _bB_ ) > 0 , it + follows from the condition proved in part (a) that  either _G_ ∩ _D_ µ = { _bB_ , _cBf_ } or _G_ ∩ _D_ µ+ = { _bB_ , _cBf_ , _d_ } .  Since ν _G_ ( )⋅=ν(  | ⋅ _G_ ∩ _D_ µ+ ) , by B3 of  Definition 12.3, in ν( _bB_ ) ν( _cBf_ ) the former case µ( _bB_ ) = and µ( _cBf_ ) = and in ν( _bB_ ) +ν( _cBf_ ) ν( _bB_ ) +ν( _cBf_ ) ν( _bB_ ) the latter case µ( _bB_ ) = and ν( _bB_ ) +ν( _cBf_ ) +ν( _d_ ) = ν( _cBf_ ) µ( _cBf_ ) = ν( _cBf_ ) µ( _cBf_ ) ; thus in both cases . Hence, ν( _bB_ ) +ν( _cBf_ ) +ν( _d_ ) µ( _bB_ ) ν( _bB_ ) µ( _cBf_ ) ν( _cB_ ) since ν( _cBf_ ) =ν( _cB_ ) , = and,  therefore, since (as shown above) µ( _bB_ ) ν( _bB_ ) ν( _cB_ ) = ν( _c_ ) ν( _c_ ) = µ( _c_ ) µ( _cBf_ ) = µ( _c_ ) and , we have  that . ν( _bB_ ) ν( _b_ ) ν( _b_ ) µ( _b_ ) µ( _bB_ ) µ( _b_ ) 

466 

GAME THEORY – Giacomo Bonanno 

## **Exercise 12.11** (Challenging Question).  The game under consideration is: 

**==> picture [400 x 493] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>L R<br>M<br>2<br>r<br>ℓ ℓ r ℓ r<br>m m<br>m<br>0 1<br>0 1<br>0 0<br>3 1<br>a a b 1<br>b 1<br>1 0<br>0 1 0 1<br>1 1 1 0<br>0 1<br>3<br>c d c d<br>1 0 3 1 0<br>1 0 1 0<br>1 0 e f e f 0 1<br>0 1 0 0<br>0 1 0 1<br>0 1 1 0<br> L M R L ℓ Mr Lm Rr Mm R ℓ <br>Let  σ = ( M , ℓ, a , c , e )  and µ =   .<br> 0 1 0 0 1 1 0 0 1 <br>(a)  We have to show that  (σ,µ)  is an independent perfect Bayesian<br>equilibrium. Sequential rationality is straightforward to verify. It is also<br>straightforward to verify that the following plausibility order rationalizes<br>(σ,µ) :<br>**----- End of picture text -----**<br>


467 

GAME THEORY – Giacomo Bonanno 

|<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>|,<br>,<br>,<br>,<br>,<br>,<br>,<br>,<br>,<br>,<br>_M M_<br>_R R_<br>_R e_<br>_Mm Mme_<br>_Mr Mra_<br>_L L_<br>_L a_<br>_Rm_<br>_Lm Lmc_<br>_Rr Rrc_<br>_Lr_<br>_R f_<br>_Mmf_<br>_Lmd_<br>_Rrd_<br>_Mrb_<br>_L b_<br>ℓ<br>ℓ<br>ℓ<br>ℓ<br>ℓ<br>ℓ<br>ℓ<br>∅|most plausible<br>least plausible|<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>|
|---|---|---|---|



Let us check that the above plausibility order satisfies properties _IND_ 1 and _IND_ 2 . For _IND_ 1 first note that there are no two decision histories _h_ and _h_ ′  that belong to the same information set and are such that _h_ ∼ _h_ ′ ; thus we only need to check that if _h_ and _h_ ′  belong to the same information set and _h_ ≺ _h_ ′ then _ha_ ≺ _h a_ ′ for every _a_ ∈ _A_ ( _h_ ) . This is indeed true: (1) _M_ ≺ _R_ and _M_ ℓ≺ _R_ ℓ , _Mm_ ≺ _Rm_ and _Mr_ ≺ _Rr_ , (2) _M_ ≺ _L_ and _M_ ℓ≺ _L_ ℓ , _Mm_ ≺ _Lm_ and _Mr_ ≺ _Lr_ , (3) _Mr_ ≺ _L_ ℓ and _Mra_ ≺ _L_ ℓ _a_ and _Mrb_ ≺ _L_ ℓ _b_ , (4) _Lm_ ≺ _Rr_ and _Lmc_ ≺ _Rrc_ and _Lmd_ ≺ _Rrd_ , (5) _R_ ℓ≺ _Mm_ and _R_ ℓ≺ _e Mme_ and _R_ ℓ≺ _f Mmf_ . For _IND_ 2 first note that there is no decision history _h_ that _ha_ ∼ _hb_ for _a_ , _b_ ∈ _A_ ( _h_ ) with _a_ ≠ _b_ ; thus we only need to show that if _ha_ ≺ _hb_ and _h_ ′∈ _I_ ( _h_ ) then _h a_ ′ ≺ _h b_ ′ . This is indeed true: (1) _M_ ℓ≺ _Mm_ and _L_ ℓ≺ _Lm_ and _R_ ℓ≺ _Rm_ , (2) _Mm_ ≺ _Mr_ and _Lm_ ≺ _Lr_ and _Rm_ ≺ _Rr_ , and the rest is trivial, since at the other information sets there are only two actions, one of which is plausibility preserving and the other is not. 

Finally, µ satisfies _IND_ 3 trivially since at each information set only one history is assigned positive probability by µ.  Thus we have shown that (σ,µ) is an independent perfect Bayesian equilibrium. 

468 

## GAME THEORY – Giacomo Bonanno 

**(b)** To prove that (σ,µ) is not a sequential equilibrium it would not be sufficient to prove that the plausibility order given above is not choice measurable (although it is indeed true that it is not choice measurable), because in principle there could be another plausibility order which is choice measurable and rationalizes (σ,µ) . Thus we need to show that _any_ plausibility order that rationalizes (σ,µ) is not choice measurable. Let ≾ be a plausibility order that rationalizes (σ,µ) ; then it must satisfy the following properties: 

- _Lm_ ≺ _Rr_ (because they belong to the same information set and µ( _Lm_ ) > 0 

- while µ( _Rr_ ) = 0 ). Thus if _F_ is any integer-valued representation of ≾ it must be that 

   - _F_ ( _Lm_ ) < _F_ ( _Rr_ ) .                                           (1) 

- _Mr_ ≺ _L_ ℓ∼ _L_ (because _Mr_ and _L_ ℓ belong to the same information set and µ( _Mr_ ) > 0 while µ( _L_ ℓ) = 0 ; furthermore, ℓ is a plausibility-preserving action since σ(ℓ) > 0 ). Thus if _F_ is any integer-valued representation of ≾ it must be that 

   - _F_ ( _Mr_ ) < _F_ ( _L_ ) .                                           (2) 

- _R_ ∼ _R_ ℓ≺ _Mm_ (because ℓ is a plausibility-preserving action, _R_ ℓ and _Mm_ 

- belong to the same information set and µ( _R_ ℓ) > 0 while µ( _Mm_ ) = 0 ). Thus if _F_ is any integer-valued representation of ≾ it must be that 

**==> picture [228 x 13] intentionally omitted <==**

Now suppose that ≾ is choice measurable and let _F_ be an integer-valued representation of it that satisfies choice measurability (Property CM of Definition 12.7). From (1) and (2) we get that 

**==> picture [259 x 13] intentionally omitted <==**

and by choice measurability 

**==> picture [259 x 13] intentionally omitted <==**

It follows from (4) and (5) that 

_F_ ( _Lm_ ) − _F_ ( _L_ ) < _F_ ( _R_ ) − _F_ ( _M_ ) (6) _F_ ( _R_ ) − _F_ ( _M_ ) < _F_ ( _Mm_ ) − _F_ ( _M_ ) .                            (7) 

Subtracting _F_ ( _M_ ) from both sides of (3) we obtain 

It follows from (6) and (7) that _F_ ( _Lm_ ) − _F_ ( _L_ ) < _F_ ( _Mm_ ) − _F_ ( _M_ ) , which can be written as _F_ ( _M_ ) − _F_ ( _L_ ) < _F_ ( _Mm_ ) − _F_ ( _Lm_ ) , yielding a contradiction, because choice measurability requires that _F_ ( _M_ ) − _F_ ( _L_ ) = _F_ ( _Mm_ ) − _F_ ( _Lm_ ) . 

469 

GAME THEORY – Giacomo Bonanno 

## PART V 

## Advanced Topics III: 

Incomplete Information 

470 

GAME THEORY – Giacomo Bonanno 

**==> picture [120 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>**----- End of picture text -----**<br>


**==> picture [120 x 100] intentionally omitted <==**

**----- Start of picture text -----**<br>
13<br>**----- End of picture text -----**<br>


## Incomplete Information: Static Games 

## **13.1 Interactive situations with incomplete information** 

n implicit assumption in game theory is that the game being played is common knowledge among the players. The expression “incomplete A information” refers to situations where some of the elements of the game (e.g. the actions available to the players, the possible outcomes, the players’ preferences, etc.) are _not_ common knowledge. In such situations the knowledge and beliefs of the players about the game need to be made an integral part of the description of the situation. Pioneering work in this direction was done by John Harsanyi (1967, 1968), who (together with John Nash and Reinhard Selten) was the recipient of the 1994 Nobel prize in economics. Harsanyi suggested a method for converting a situation of incomplete information into an extensive game with imperfect information (this is the so-called _Harsanyi transformation_ ). The theory of games of incomplete information has been developed for the case of von NeumannMorgenstern payoffs and the solution concept proposed by Harsanyi is _Bayesian Nash equilibrium,_ which is merely Nash equilibrium of the imperfectinformation game that is obtained by applying the Harsanyi transformation. 

Although the approach put forward by Harsanyi was in terms of  “types” of players and of probability distributions over types, we shall develop the theory using the so-called “state-space” approach, which makes use of the interactive knowledge-belief structures developed in Chapter 8. In Chapter 15 we will explain the “type-space” approach and show how to convert one type of structure into the other. 

471 

GAME THEORY – Giacomo Bonanno 

The distinction between complete and incomplete information is not at all the same as that between perfect and imperfect information. To say that a game (in extensive form) has _imperfect_ information is to say that there is at least one player who may have to make a choice in a situation where she does not know what choices were made previously by other players.  To say that there is _incomplete_ information is to say that there is at least one player who does not quite know what game she is playing. Consider, for example, the players’ preferences. In some situations it is not overly restrictive to assume that the players’ preferences are common knowledge: for instance, in the game of chess, it seems quite plausible to assume that it is common knowledge that both players prefer winning to either drawing or losing (and prefer drawing to losing). But think of a contractual dispute. Somebody claims that you owe him a sum of money and threatens to sue you if you don’t pay. We can view this situation as a two-player game: you have two strategies, “pay” and “not pay”, and he has two strategies, “sue (if no payment)” and “not sue (if no payment)”. In order to determine your best choice, you need to know how he will respond to your refusal to pay. A lawsuit is costly for him as well as for you; if he is the “tough” type he will sue you; if he is the “soft” type he will drop the dispute. If you don’t know what type he is, you are in a situation of incomplete information. 

As explained above, we have a situation of incomplete information whenever at least one of the players does not know some aspects of the game: it could be the preferences of her opponents, the choices available to her opponents or the set of possible outcomes. We shall focus almost exclusively on the case where the uncertainty concerns the preferences of the players, while everything else will be assumed to be common knowledge (for an exception see Exercise 13.2). Harsanyi argued that every situation can be reduced to this case. For example, he argued, if Player 1 does not know whether Player 2 has available only choices _a_ and _b_ or also choice _c_ , we can model this as a situation where there are two possible “states of the world” in both of which Player 2 has three choices available, _a_ , _b_ and _c_ , but in one of the two states choice _c_ gives an extremely low payoff to Player 2, so that she would definitely not choose _c_ . 

The interactive knowledge-belief structures developed in Chapter 8 are sufficiently rich to model situations of incomplete information. The states in these structures can be used to express any type of uncertainty. In Chapter 9 we interpreted the states in terms of the actual choices of the players, thus expressing uncertainty in the mind of a player about the behavior of another player. In that case the game was assumed to be common knowledge among the players (that is, it was the same game at every state) and what varied from one 

472 

GAME THEORY – Giacomo Bonanno 

state to another was the choice of at least one player. If we want to represent a situation where one player is not sure what game she is playing, all we have to do is interpret the states in terms of games, that is, assign different games to different states. 

We shall begin with games in strategic form with cardinal payoffs where only one player is uncertain about what game is being played. We shall use the expression “one-sided incomplete information” to refer to these situations _._ 

## **13.2 One-sided incomplete information** 

Let us model the following situation: the game being played is the one shown in Figure 13.1;  call this the “true” game. 

**==> picture [111 x 115] intentionally omitted <==**

**----- Start of picture text -----**<br>
2<br>L R<br>T 6 , 3 0 , 9<br>1<br>B 3 , 3 3 , 0<br>**----- End of picture text -----**<br>


**Figure 13.1** 

Player 1 knows that she is playing this game, while Player 2 is uncertain as to whether she is playing this game or a different game, shown in Figure 13.2, where the payoffs of Player 1 are different: 

**==> picture [111 x 115] intentionally omitted <==**

**----- Start of picture text -----**<br>
2<br>L R<br>T 0 , 3 3 , 9<br>1<br>B 3 , 3 0 , 0<br>**----- End of picture text -----**<br>


**Figure 13.2** 

For convenience, let us refer to the “true game” of Figure 13.1 as the game where Player 1 is of type _b_ and the game of Figure 13.2 as the game where 

473 

GAME THEORY – Giacomo Bonanno 

2 Player 1 is of type _a_ .  Suppose that Player 2 assigns probability 3[ to Player 1 ] 1 being of type _a_ and probability 3[ to Player 1 being of type ] _[b]_[. The description is ] not complete yet, because we need to specify whether Player 1 has any uncertainty concerning the beliefs of Player 2; let us assume that the beliefs of Player 2 are common knowledge. We also need to specify whether Player 2 is uncertain about the state of mind of Player 1; let us assume that it is common knowledge that Player 2 knows that Player 1 knows what game is being played. This is a long verbal description! A picture is worth a thousand words and indeed the simple knowledge-belief structure shown in Figure 13.3 captures all of the above. There are two states, α  and β: α  is interpreted as a (counterfactual) state where the game of Figure 13.2 is played, while β  is interpreted as the state where the “true” game of Figure 13.1 is played. We capture the fact that latter is the “true” game, that is, the game which is actually played, by designating state β  as  “the true state”.1 

**==> picture [254 x 195] intentionally omitted <==**

**----- Start of picture text -----**<br>
2 2<br>L R L R<br>T 0 , 3 3 , 9 T 6 , 3 0 , 9<br>1 1<br>B 3 , 3 0 , 0 B 3 , 3 3 , 0<br>1 is of type  a 1 is of type  b<br>1: α β<br>2 1<br>α<br>2: 3 3 β<br>**----- End of picture text -----**<br>


true state 

**Figure 13.3** 

It is easy to check that, in the knowledge-belief structure of Figure 13.3,  at state β all of the elements of the verbal description given above are true. Anything 

> 1 This is something that is almost never done in the literature, but it is an important element of a description of a situation of incomplete information: what is the actual state of affairs? 

474 

GAME THEORY – Giacomo Bonanno 

that is constant across states is common knowledge: thus the payoffs of Player 2 α β are common knowledge, the beliefs of Player 2, namely  2 1  , are common  3 3  knowledge and the fact that if the game being played is the one of Figure 13.2 (associated with state α) then Player 1 knows that they are playing that game and that if the game being played is the one of Figure 13.1 (associated with state β) then Player 1 knows that they are playing that game, that is, Player 1 knows what game is being played. Note, however, that, at the true state β,  Player 1 knows more than Player 2, namely which of the two games is actually being played. 

**Remark 13.1.** In the situation illustrated in Figure 13.3, at every state each player knows his/her own payoffs. It may seem natural to make this a requirement of rationality: shouldn’t a rational player know her own preferences? The answer is Yes for preferences and No for payoffs: a rational player should know how she ranks the possible outcomes (her preferences over outcomes); however, it is perfectly rational to be uncertain about what outcome will follow a particular action and thus about one’s own payoff. For example, you know that you prefer accepting a wrapped box containing a thoughtful gift (payoff of 1) to accepting a wrapped box containing an insulting − gift (payoff of 1): you know your preferences over these two outcomes. However, you may be uncertain about the intentions of the gift-giver and thus you are uncertain about what outcome will follow if you accept the gift: you − don’t know if your payoff will be 1 or 1. Thus, although you know your payoff _function,_ you may be uncertain about what your _payoff_ will be if you accept the gift. This example is developed in Exercise 13.2. 

Figure 13.3 illustrates a situation that has to do with games, but is not a game. Harsanyi’s insight was that we can transform that situation into an extensiveform game with imperfect information, as follows. We start with a chance move, where Nature chooses the state; then Player 1 is informed of Nature’s choice and makes her decision between _T_ and _B_ ; Player 2 then makes his choice between _L_ and _R_ , without being informed of Nature’s choice (to capture her uncertainty about the game) and without being informed of Player 1’s choice (to capture the simultaneity of the game). The game is shown in Figure 13.4 below. 

475 

## GAME THEORY – Giacomo Bonanno 

**==> picture [435 x 217] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>Player 1 is Player 1 is<br>of type a of type b<br>1 1<br>2/3 1/3<br>T B T B<br>2<br>L R L R L R L R<br>0 3 3 0 6 0 3 3 Player 1's payoff<br>3 9 3 0 3 9 3 0 Player 2's payoff<br>**----- End of picture text -----**<br>


**Figure 13.4** 

The reduction of the situation illustrated in Figure 13.3 to the extensive-form game of Figure 13.4 is called the _Harsanyi transformation._ Once a game has been obtained by means of the Harsanyi transformation, it can be solved using, for example, the notion of Nash equilibrium. The Nash equilibria of a game corresponding to a situation of incomplete information are called _Bayesian Nash equilibria._ Note that these are nothing more than Nash equilibria: the extra term ‘Bayesian’ is merely a hint that the game being solved is meant to represent a situation of incomplete information. 

Note that the Harsanyi transformation involves some loss of information: in particular, in the resulting game one can no longer tell what the true state is, that is, what the actual game being played is. 

To find the Bayesian Nash equilibria of the game of Figure 13.4 we can construct the corresponding strategic-form game, which is shown in Figure 13.5 below.2 

> 2 Recall that, when constructing the strategic-form game associated with an extensive-form game with chance moves, payoffs are _expected_ payoffs: see Chapter 6. 

476 

GAME THEORY – Giacomo Bonanno 

**==> picture [295 x 231] intentionally omitted <==**

**----- Start of picture text -----**<br>
Player 2<br>L  R<br>T  if type  a<br>2 , 3  2 , 9<br>T  if type  b<br>Player T  if type  a 1 , 3  3 , 6<br>B  if type  b<br>:<br>1  B  if type  a 4 , 3  0 , 3<br>T  if type  b<br>B  if type  a<br>3 , 3  1 , 0<br>B  if type  b<br>a<br>**----- End of picture text -----**<br>


**Figure 13.5** 

> There are two pure-strategy Bayesian Nash equilibria: (( _T_ , _B_ ), _R_ ) and (( _B_ , _T_ ), _L_ ) . How should we interpret them? 

> Let us consider, for example, the Bayesian Nash equilibrium (( _T_ , _B_ ), _R_ ) . This is a Nash equilibrium of the game of Figure 13.4; however, we assumed that the true state was β, where Player 1 is of type _b_ and thus, in the actual game (the one associated with state β ), the actual play is ( _B,R_ ), which is not a Nash equilibrium of that game (because, while _B_ is a best reply to _R, R_ is not a best reply to _B_ ). This is not surprising, since Player 1 knows that she is playing that game, while Player 2 attaches only probability 13[ to that game being the actual ] game. Thus the first observation is that a Bayesian Nash equilibrium of a “game of incomplete information” does not imply that the players play a Nash equilibrium in the actual (or “true”) game. The second observation has to do with Player 1’s strategy. By definition, Player 1’s strategy in the game of Figure 13.4 consists of a pair of choices, one for the case where she is informed that her type is _a_ and the other for the case where she is informed that her type is _b_ : in the Bayesian Nash equilibrium under consideration, Player 1’s strategy ( _T,B_ ) means “Player 1 plays _T_ if of type _a_ and plays _B_ if of type _b_ ”. However, Player 1 _knows_ that she is of type _b_ : she knows what game she is playing. Why, then, should she formulate a plan on how she would play in a counterfactual world 

477 

GAME THEORY – Giacomo Bonanno 

where her type was _a_ (that is, in a counterfactual game)? The answer is that Player 1’s strategy ( _T,B_ ) is best understood not as a contingent plan of action formulated by Player 1, but as a complex object that incorporates (1) the actual choice (namely to play _B_ ) made by Player 1 in the game that she knows she is playing and (2) a belief in the mind of Player 2 about what Player 1 would do in the two games that, as far as Player 2 knows, are actual possibilities. 

An alternative (and easier)  way to find the Bayesian Nash equilibria of the game of Figure 13.4 is to use the notion of weak sequential equilibrium for that game. For example, to verify that (( _B_ , _T_ ), _L_ ) is a Nash equilibrium we can reason as follows: If the strategy of Player 1 is ( _B,T_ ), then Bayesian updating requires Player 2 to have the following beliefs: probability 23[ on the second ] node from the left and probability 13[ on the third node from the left. Given ] these beliefs, playing _L_ yields him an expected payoff of 23 (3) + 13 (3) = 3 while playing _R_ yields him an expected payoff  of 23 (0) + 13 (9) = 3; thus any strategy (pure or mixed) is sequentially rational: in particular _L_ is sequentially rational. If Player 2 plays _L_ then at her left node Player 1 gets 0 with _T_ and 3 with _B_ , so that _B_ is sequentially rational; at her right node Player 1 gets 6 with _T_ and 3 with _B_ , so that _T_ is sequentially rational. Hence (( _B_ , _T_ ), _L_ ) with the stated beliefs is a weak sequential equilibrium, implying that (( _B_ , _T_ ), _L_ ) is a Nash equilibrium (Theorem 10.1, Chapter 10). 

**Definition 13.1.** In a “game of one-sided incomplete information” a purestrategy Bayesian Nash equilibrium where the “informed” player makes the same choice at every singleton node is called a _pooling equilibrium_ , while a purestrategy Bayesian Nash equilibrium where the “informed” player makes different choices at different nodes is called a _separating equilibrium._ 

Thus in the game of Figure 13.4 there are no pooling equilibria: all the purestrategy Bayesian Nash equilibria are separating equilibria. 

478 

GAME THEORY – Giacomo Bonanno 

**Remark 13.2.** Although we have only looked at the case of two players, situations of one-sided incomplete information can involve any number of players, as long as only one player is uncertain about the game being played (while all the other players are not). An example of a situation of one-sided incomplete information with three players will be given in the next chapter with reference to Selten’s chain-store game (which we studied in Chapter 2, Section 2.4). 

We conclude this section with an example of a situation of one-sided incomplete information involving a two-player game where each player has an infinite number of strategies. This is an incomplete-information version of Cournot’s game of competition between two firms (Chapter 1, Section 1.7). This example involves the use of calculus and some readers might want to skip it. 

Consider a Cournot duopoly (that is, an industry consisting of two firms, which compete in output levels) with inverse demand given by 

**==> picture [79 x 12] intentionally omitted <==**

where _Q_ = _q_ 1 + _q_ 2 is total industry output ( _[q]_ 1[ is the output of Firm 1 and ] _[q]_ 2[ is ] the output of Firm 2). It is common knowledge between the two firms that Firm 1’s cost function is given by: 

**==> picture [59 x 14] intentionally omitted <==**

Firm 2’ s cost function is 

**==> picture [64 x 14] intentionally omitted <==**

Firm 2 knows this, while Firm 1 believes that Firm 2’s cost function is _C_ 2( _q_ 2) = 9 _q_ 2 with probability 13[and] _[C]_ 2[(] _[q]_ 2[) = 3] _[q]_ 2[with probability] 23[(Firm 2 ] could be a new entrant to the industry using an old technology, or could have just invented a new technology). Firm 1 knows that Firm 2 knows its own cost function. Everything that Firm 1 knows is common knowledge between the two firms. Thus we have the situation of one-sided incomplete information illustrated in Figure 13.6. 

479 

GAME THEORY – Giacomo Bonanno 

**==> picture [321 x 148] intentionally omitted <==**

**----- Start of picture text -----**<br>
1's cost function: C 1( q 1) = 6 q 1 C 1( q 1) = 6 q 1<br>2's cost function: C 2 ( q 2 ) = 3 q 2 C 2 ( q 2 ) = 9 q 2<br>Firm 1: 2/3 1/3<br>L H<br>Firm 2:<br>**----- End of picture text -----**<br>


**==> picture [80 x 23] intentionally omitted <==**

**----- Start of picture text -----**<br>
true state<br>**----- End of picture text -----**<br>


**Figure 13.6** 

Let us find a Bayesian Nash equilibrium of the game obtained by applying the Harsanyi transformation to this situation of incomplete information and compare it to the Nash equilibrium of the complete information game where Firm 2’s cost function is common knowledge. 

In the complete information case where it is common knowledge that Firm 2’s cost function is _C_ 2( _q_ 2) = 9 _q_ 2, the profit (= payoff)  functions of the two firms are given by: 

**==> picture [170 x 39] intentionally omitted <==**

The Nash equilibrium is given by the solution to the following pair of equations: 

**==> picture [161 x 65] intentionally omitted <==**

The solution is _q_ 1 = 313 = 10.33  and  q2 = 223 = 7.33 . 

480 

GAME THEORY – Giacomo Bonanno 

Next we go back to the incomplete-information situation illustrated in Figure 13.6. Although it is not possible to draw the extensive-form game that results from applying the Harsanyi transformation (because of the infinite number of possible output levels) we can nevertheless sketch the game as  shown in Figure 13.7 (where _H_ means “high cost” and _L_ “low cost”): 

**==> picture [287 x 189] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>1/3 2/3<br>H<br>L<br>Firm 2 Firm 2<br>q q<br>2 2<br>Firm 1<br>q 1 q 1<br>**----- End of picture text -----**<br>


**Figure 13.7** 

To find a Bayesian Nash equilibrium it is easiest to think in terms of weak ˆ _H_ ˆ _L_ ˆ sequential equilibrium: if the strategy profile (( _q_ 2 , _q_ 2 ) , _q_ 1) is part of a weak sequential equilibrium,[3] then − by sequential rationality − _q_[ˆ] _[ H]_ 2 must maximize the expression [(34 − _q_ ˆ1 − _q_ 2 _H_ ) _q_ 2 _H_ − 9 _q_ 2 _H_ ] and _q_[ˆ] _[ L]_ 2 must maximize the expression [(34 − _q_ ˆ1 − _q_ 2 _L_ ) _q_ 2 _L_ − 3 _q_ 2 _L_ ] **;** furthermore, by Bayesian updating, Firm 1 must 1 2 assign probability 3[ to the node following choice ] _q_[ˆ] _[ H]_ 2 and probability 3[ to the ] node following choice _q_[ˆ] _[ L]_ 2 so that _[q]_[ˆ] 1[ must maximize the expression ] 13 [(34 − _q_ 1 − _q_ ˆ2 _H_ ) _q_ 1 − 6 _q_ 1] + 23 [(34 − _q_ 1 − _q_ ˆ2 _L_ ) _q_ 1 − 6 _q_ 1]. Thus (( _q_ ˆ2 _H_ , _q_ ˆ2 _L_ ) , _q_ ˆ1) must be a solution to the following system of three equations: 

> 3 _q_[ˆ] _[ H]_ 2[ is the output chosen by Firm 2 at the left node, where its cost is high, and ] _q_[ˆ] _[ L]_ 2[ is the output ] chosen by Firm 2 at the right node, where its cost is low. 

481 

GAME THEORY – Giacomo Bonanno 

**==> picture [293 x 100] intentionally omitted <==**

There is a unique solution given by 

**==> picture [120 x 14] intentionally omitted <==**

Since the true state is where Firm 2’s cost is high, the actual output levels are _H q_[ˆ] 1 = 9 for Firm 1 and _q_[ˆ] 2 = 8 for Firm 2. Thus in the incomplete information case Firm 2’s output is higher than in the complete information case and Firm 1’s output is lower than in the complete information case. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 13.E.2 of Appendix 13.E at the end of this chapter. 

## **13.3 Two-sided incomplete information** 

Let us now consider a situation involving two players, both of whom face some uncertainty. Such a situation is called a _two-sided incomplete-information situation._ Note that for such a situation to arise, it is not necessary that both players are uncertain about some “objective” aspect of the game (such as the preferences of the opponent): one of the two players might simply be uncertain about the beliefs of the other player. A situation of this sort is illustrated in Figure 13.8. Let _G_ be the game associated with states α and β  (it is the same game) and _G_ ′ the game associated with state γ. Suppose that the true state is α. Then all of the following are true at state α: 

- 1) both Player 1 and Player 2 know that they are playing game _G_ (that is, neither player has any uncertainty about the objective aspects of the game), 

- 2) Player 1 knows that Player 2 knows that they are playing game _G_ , 

482 

GAME THEORY – Giacomo Bonanno 

- 3) Player 2 is uncertain as to whether Player 1 knows that they are playing _G_ (which is the case if the actual state is α) or whether Player 1 is uncertain (if the actual state is β ) between the possibility that they are playing game _G_ and the possibility that they are playing game _G_ ′ and considers the two possibilities equally likely; furthermore, Player 2 attaches probability 23[ to the first case (where Player 1 knows that they ] are playing game _G_ ) and probability 13[ to the second case (where Player ] 1 is uncertain between game _G_ and game _G_ ′ ), 

- 4) Player 1 knows the state of uncertainty of Player 2 (concerning Player 1, as described in point 3 above), 

- 5) The payoffs of Player 1 are common knowledge; furthermore, it is common knowledge that Player 2 knows his own payoffs. 

**==> picture [355 x 221] intentionally omitted <==**

**----- Start of picture text -----**<br>
2 2 2<br>C D C D C D<br>A 1,3 0,1 A 1,3 0,1 A 1,0 0,2<br>1 1 1<br>B 0,0 3,1 B 0,0 3,1 B 0,0 3,1<br>1/2 1/2<br>1:<br>α β γ<br>2/3 1/3<br>2:<br>**----- End of picture text -----**<br>


**Figure 13.8** 

In principle, the Harsanyi transformation can be applied also to situations of twosided incomplete information. However, in such cases there is an issue concerning the probabilities with which Nature chooses the states. In the case of one-sided incomplete information we can take those probabilities to be the beliefs of the uninformed player, but in the case of two-sided incomplete information we have two uninformed players and thus two sets of beliefs. For example, if we look at state β in Figure 13.8, we have two different probabilities assigned to that state: 12 

483 

GAME THEORY – Giacomo Bonanno 

by Player 1 and 13[ by Player 2. Which of the two should we take as Nature’s ] probability for state β ? The answer is: neither of them. What we should take as Nature’s probabilities is a probability distribution over the set of states {α,β,γ} that reflects the beliefs of _both_ players: we have encountered such a notion before, in Chapter 8: it is the notion of a _common prior_ (Definition 8.10). A common prior is a probability distribution over the set of states that yields the players’ beliefs upon conditioning on the information represented by a cell of an information partition. For example, in the situation illustrated in Figure 13.8 we are seeking a probability distribution ν :{α,β,γ} → [0,1] such that ν(β|{β,γ}) = ν(β) = 12 , ν(α |{α,β}) = ν(α) = 23 (and, of course, ν(α) +ν(β) + ν(β) +ν(γ) ν(α) +ν(β) ν(γ) = 1). In this case a common prior exists and is given by ν(α) = 24 and (ν β) =ν(γ) = 14 . Using this common prior to assign probabilities to Nature’s choices we obtain the imperfect-information game shown in Figure 13.9. 

**==> picture [366 x 313] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>1<br>s 1 t<br>A B A B A B<br>u v 2 w x y 2 z<br>C D C D C D C D C D C D<br>1 0 0 3 1 0 0 3 1 0 0 3<br>3 1 0 1 3 1 0 1 0 2 0 1<br>γ<br>β<br>α<br>2/4 1/4<br>1/4<br>**----- End of picture text -----**<br>


**Figure 13.9** 

484 

GAME THEORY – Giacomo Bonanno 

The following pure-strategy profile is Bayesian Nash equilibrium of the game of Figure 13.9: Player 1’s strategy is _AB_ (that is, he plays _A_ if informed that the state is α and plays _B_ if informed that the state is either β or γ) and Player 2’s strategy is _CD_ (that is, she plays _C_ at her information set on the left and _D_ at her information set on the right). To verify that this is a Bayesian Nash equilibrium it is easier to verify that it is a weak sequential equilibrium together with the following system of belief, obtained by using Bayesian updating (note that every information set is reached by the strategy profile): 

**==> picture [162 x 34] intentionally omitted <==**

Let us check sequential rationality. We begin with Player 1: (1) at the singleton node on the left, _A_ gives Player 1 a payoff of 1 (given Player 2’s choice of _C_ ) while _B_ gives him a payoff of 0, hence _A_ is sequentially rational; (2) at the information set on the right, given his beliefs and given Player 2’s strategy _CD_ , choosing _A_ gives him an expected payoff of 12 1+ 12 0 = 12 while _B_ gives him an expected payoff of 12 0 + 12 3 = 32 , hence _B_ is sequentially rational. Now consider Player 2: (1) at her information set on the left, given her beliefs, _C_ gives her an expected payoff of 23 3 + 13 0 = 2 while _D_ gives her an expected payoff of 23 1+ 131 = 1 , hence _C_ is sequentially rational; (2) at her information set on the right, given her beliefs, _C_ gives her a payoff of 0 while _D_ gives her a payoff of 1, hence _D_ is sequentially rational. 

The existence of a common prior is essential in order to be able to apply the Harsanyi transformation to a situation of two-sided incomplete information. In some cases a common prior does _not_ exist (see Exercise 13.6) and thus the Harsanyi transformation cannot be carried out. 

**Remark 13.3.** Besides the conceptual issues that arise in general with respect to the notion of Nash equilibrium, the notion of Bayesian Nash equilibrium for games with incomplete information raises the further issue of how one should understand or justify the notion of a common prior. This issue is not a trivial one and has been the object of debate in the literature.4 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 13.E.3 of Appendix 13.E at the end of this chapter. 

> 4 See, for example, Bonanno and Nehring (1999), Gul (1998) and Morris (1995). 

485 

GAME THEORY – Giacomo Bonanno 

## **13.4 Multi-sided incomplete information** 

So far we have only considered strategic-form games with two players. However, the analysis extends easily to games involving more than two players. If there are _n_ ≥ 3 players and only one player has uncertainty about some aspects of the game, while the others have no uncertainty whatsoever, then we have a situation of one-sided incomplete information; if two or more players have uncertainty (not necessarily all about the game but some possibly about the beliefs of other players) then we have a _multi-sided incomplete-information situation_ (the two-sided case being a special case). We will consider an example of this below. Let _G_ 1 and _G_ 2 be the three-player games in strategic form (with cardinal payoffs) shown in Figure 13.10. 

|Let<br>1<br>_G_ and<br>2<br>_G_ be the three-player games in strategic f<br>s) shown in Figure 13.10.|Let<br>1<br>_G_ and<br>2<br>_G_ be the three-player games in strategic f<br>s) shown in Figure 13.10.|
|---|---|
|||
|**A**<br>**B**<br>**A**<br>**B**<br>**Player  1**<br>**Player  1**|**C**<br>**D**<br>**4**<br>**1**<br>**0**<br>**2**<br>**4**<br>**2**<br>**4**<br>**1**<br>**0**<br>**0**<br>**0**<br>**0**<br>**C**<br>**D**<br>**2**<br>**0**<br>**2**<br>**0**<br>**1**<br>**0**<br>**0**<br>**0**<br>**0**<br>**0**<br>**2**<br>**0**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>1<br>_GAME G_|
|||
|**A**<br>**B**<br>**A**<br>**B**<br>**Player  1**<br>**Player  1**|**C**<br>**D**<br>**4**<br>**4**<br>**0**<br>**2**<br>**1**<br>**2**<br>**4**<br>**4**<br>**0**<br>**0**<br>**1**<br>**0**<br>**C**<br>**D**<br>**2**<br>**1**<br>**2**<br>**0**<br>**0**<br>**0**<br>**0**<br>**2**<br>**0**<br>**0**<br>**0**<br>**0**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>2<br>_GAME G_|



**Figure 13.10** 

486 

GAME THEORY – Giacomo Bonanno 

Consider the multi-sided situation of incomplete information illustrated in Figure 13.11, where with each state is associated one of the two games of Figure 13.10. 

**==> picture [394 x 289] intentionally omitted <==**

**----- Start of picture text -----**<br>
g a m e g a m e g a m e g a m e<br>G G G G<br>1 1 2 1<br>1 : α β 12 12 γ δ<br>2 : α 13 23 β γ 34 14 δ<br>3 : α 3 β γ 2 δ<br>5 5<br>tr u e<br>s t a t e<br>**----- End of picture text -----**<br>


**Figure 13.11** 

At the true state α, all of the following are true: 

- all three players know that they are playing game _G_ 1 , 

- Player 1 knows that Players 2 and 3 know that the actual game is _G_ 1 ; 

- Player 2 knows that Player 3 knows that the actual game is _G_ 1 , but is uncertain as to whether Player 1 knows or is uncertain; furthermore, Player 2 assigns probability 23[ to Player 1 being uncertain; ] 

- Player 3 knows that Player 1 knows that the actual game is _G_ 1 , but is uncertain as to whether Player 2 knows or is uncertain; furthermore, Player 3 assigns probability 52[ to Player 2 being uncertain; ] 

- The payoffs of Players 1 and 3 are common knowledge. 

487 

GAME THEORY – Giacomo Bonanno 

The beliefs of the players in the situation illustrated in Figure 13.11 are compatible with each other, in the sense that there exists a common prior. In α β γ δ  fact the following is a common prior: ν =  3 6 6 2  . Thus we can apply  17 17 17 17  the Harsanyi transformation and obtain the game shown in Figure 13.12. 

**==> picture [406 x 371] intentionally omitted <==**

**----- Start of picture text -----**<br>
4 0 0 0 4 2 2 0 4 2 2 0 4 0 0 0<br>1 0 0 2 1 0 4 1 1 0 4 1 1 0 0 2<br>0 0 0 0 0 2 2 0 0 2 2 0 0 0 0 0<br>E F E F E F E F E F E F E F E F<br>3<br>C D C D C D C D<br>A A<br>1<br>1<br>2 B 173 α δNature172 B 2<br>6 6<br>A 17 β γ 17 A<br>1<br>B<br>C B<br>D D<br>D<br>C C C<br>D<br>3<br>3<br>E F E F E F E F E F E F E F E F<br>4 2 2 0 4 0 0 0 4 0 0 0 4 2 2 0<br>1 0 4 1 1 0 0 2 4 2 1 0 4 1 1 0<br>0 2 2 0 0 0 0 0 0 0 0 0 0 2 2 0<br>**----- End of picture text -----**<br>


**Figure 13.12** 

The task of finding Bayesian Nash equilibria for the game of Figure 13.12 is left as an exercise (see Exercise 13.7). 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 13.E.4 of Appendix 13.E at the end of this chapter. 

488 

GAME THEORY – Giacomo Bonanno 

## **Appendix 13.E: Exercises** 

## **13.E.2. Exercises for Section 13.2: One-sided  incomplete information.** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 13.1** . Albert and Bill play a Game of Chicken.  Each player can choose “swerve” or “don’t swerve.”  Choices are made simultaneously.  If a player swerves then he is a chicken.  If he does not swerve, then he is a rooster if the other player swerves, but he gets injured if the other player does not.  A player can be a “normal” type or a “reckless” type.  A “normal” type gets a payoff of 100 from being a rooster, 85 from being a chicken, and zero from being injured. A “reckless” type thinks being a rooster is worth 100, being injured is worth 50, but being a chicken is worth zero!  As a matter of fact, both Albert and Bill are normal; it is common knowledge between them that Bill is normal, but Bill thinks that there is a 20% chance that Albert is reckless (and an 80% chance that Albert is normal). Bill knows that Albert knows whether he (= Albert) is reckless or normal. Everything that Bill knows is common knowledge between Albert and Bill. 

- **(a)** Construct an interactive knowledge-belief structure that represents the situation of incomplete information described above. 

- **(b)** Apply the Harsanyi transformation to obtain an extensive-form game. 

- **(c)** Construct the strategic-form associated with the extensive-form game of part (b). 

- **(d)** Find the pure-strategy Bayesian Nash equilibria and classify them as either pooling or separating. 

**Exercise 13.2** . Bill used to be Ann’s boyfriend. Today it is Ann’s birthday. Bill can either not give a gift to Ann or give her a nicely wrapped gift. If offered a gift, Ann can either accept or reject. This would be a pretty simple situation, if it weren’t for the fact that Ann does not know if Bill is still a friend or has become an enemy. If he is a friend, she expects a nice present from him. If Bill is an enemy, she expects to find a humiliating thing in the box (he is known to have given dead frogs to his “not so nice friends” when he was in third grade!). 

489 

GAME THEORY – Giacomo Bonanno 

The preferences are as follows: Bill’s favorite outcome (payoff = 1) occurs when he offers a gift and it is accepted (in either case: if he is a friend, he enjoys seeing her unwrap a nice present, and if he is an enemy, he revels in the cruelty of insulting Ann with a humiliating “gift”). Whether he is a friend or an enemy, Bill prefers having not extended a gift (payoff = 0) to enduring the humiliation − of a rejected gift (payoff = 1). Ann prefers accepting a gift coming from a friend (payoff = 1) to refusing a gift (payoff = 0); the worst outcome for her − (payoff = 1) is one where she accepts a gift from an enemy. Ann attaches probability _p_ (with 0 < _p_ < 1) to the event that Bill is a friend (and 1 − _p_ to Bill being an enemy); however, Ann knows that Bill knows whether he is a friend or an enemy. Everything that Ann knows is common knowledge between Ann and Bill. As a matter of fact, Bill is a friend. 

- **(a)** Construct an interactive knowledge-belief structure that represents the situation of incomplete information described above. 

- **(b)** Apply the Harsanyi transformation to obtain an extensive-form game. 

- **(c)** Construct the strategic-form associated with the extensive-form game. 

- **(d)** Find all the pure-strategy Bayesian Nash equilibria and classify them as either pooling or separating. 

- 1 

- = 

- **(e)** Suppose that _p_ 4[.  Is the outcome associated with a pure-strategy ] Bayesian Nash equilibrium Pareto efficient? 

## **13.E.3. Exercises for Section 13.2: Two-sided incomplete information.** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 13.3** . Consider the situation of two-sided incomplete information illustrated below (where the true state is α). 

490 

GAME THEORY – Giacomo Bonanno 

**==> picture [282 x 188] intentionally omitted <==**

**----- Start of picture text -----**<br>
2 2 2<br>L R L R L R<br>T 6,3 0,9 T 0,3 3,9 T 0,1 3,2<br>1 1 1<br>B 3,3 3,0 B 3,3 0,0 B 3,4 0,3<br>3/4 1/4<br>1:<br>α β γ<br>1/3 2/3<br>2:<br>**----- End of picture text -----**<br>


Use the Harsanyi transformation to represent this incomplete-information situation as an extensive-form game. Be explicit about how you calculated the probabilities for Nature. 

**Exercise 13.4** . Consider the following congestion situation (a variant of the so called El Farol Bar Problem).[5] Two students at a college are simultaneously deciding between going to a bar and going home. The bar is extremely small and it gets congested when more than one person is there. In principle, there are two types of students. One type, call it the _b_ type, prefers going to the bar if he is the only customer there (in which case he gets a utility of 20) but dislikes − congestion and gets a utility of 20 if he goes to the bar and is not the only customer there; furthermore, for the _b_ type, the utility of being at home is 0. The other type of student, call him the _not-b_ type, prefers being at home (in which case his utility is 20) to being at the bar; being at the bar alone gives him a utility of 0 but being at the bar with other customers is very stressful and gives him a utility of − 40. Let _G_ ( _b_ 1, _b_ 2 ) be the game where both players are _b_ types, _G_ ( _b_ 1,not- _b_ 2 ) the game where Player 1 is a _b_ type and Player 2 a _not-b_ type, etc. Assume that all payoffs are von Neumann-Morgenstern payoffs. 

**(a)** Write the four possible strategic-form games. 

> 5 See https://en.wikipedia.org/wiki/El_Farol_Bar_problem 

491 

## GAME THEORY – Giacomo Bonanno 

- **(b) (b.1)** For each of the games of part (a) find the pure-strategy Nash equilibria. **(b.2)** For game _G_ ( _b_ 1, _b_ 2 ) find also a mixed-strategy equilibrium where each choice is made with positive probability. 

- **(c)** Assume now that, as a matter of fact, both players are _b_ types. However, it is a situation of incomplete information where it is common knowledge that each player knows his own type but is uncertain about the type of the other player and assigns probability 15[ to the other player being the same ] type as he is and probability 54[ to the other player being of the opposite ] type. Draw an interactive knowledge-belief structure that represents this situation of incomplete information. 

- **(d)** Use the Harsanyi transformation to represent the above situation of incomplete information as an extensive-form game. 

- **(e)** For the game of part (d), pick one strategy of Player 1 and explain in words what it means. 

- **(f)** For the game of part (d), write the corresponding strategic-form game. 

- **(g)** Find a pure-strategy Bayesian Nash equilibrium of the game of part (d). 

- **(h)** For the Bayesian Nash equilibrium of part (g), find **(h.1)** where the players are actually going and **(h.2)** the actual payoffs of the players in the game they are actually playing (that is, at the true state). **(h.3)** Do their actual choices yield a Nash equilibrium of the game that they are actually playing? 

- **(i)** If you didn’t know what the true state was but you knew the game of part (d), what probability would you assign to the event that the players would end-up making actual choices that constitute a Nash equilibrium of the true game that they are playing? 

492 

GAME THEORY – Giacomo Bonanno 

**Exercise 13.5** . Consider the situation of two-sided incomplete information illustrated below (where the true state is α). 

**==> picture [357 x 177] intentionally omitted <==**

**----- Start of picture text -----**<br>
2 2 2 2<br>L R L R L R L R<br>T 4,4 0,0 T 0,4 4,0 T 0,4 4,0 T 4,4 0,0<br>1 1 1 1<br>B 2,0 2,2 B 2,0 0,2 B 2,0 0,2 B 2,0 2,2<br>1/2 1/2<br>1:<br>α β γ δ<br>2: 1/4 3/4 1/4 3/4<br>**----- End of picture text -----**<br>


- **(a)** Use the Harsanyi transformation to represent this situation as an extensiveform game. Be explicit about how you calculated the probabilities for Nature. 

- **(b)** Write down all the pure strategies of Player 1 and all the pure strategies of Player 2. 

- **(c)** Consider the following pure-strategy profile: Player 1 plays _T_ always and Player 2 plays _L_ always. What belief system, paired with this strategy profile, would satisfy Bayesian updating? 

493 

GAME THEORY – Giacomo Bonanno 

## **13.E.4. Exercises for Section 13.4: Multi-sided incomplete information.** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 13.6** . Consider the multi-sided situation of incomplete information shown below (what games _G_ 1 and _G_ 2 are  is irrelevant to the following question). For what values of _p_ can the Harsanyi transformation be carried out? 

**==> picture [320 x 221] intentionally omitted <==**

**----- Start of picture text -----**<br>
game game game game<br>G G G G<br>1 2 2 1<br>1: α 15 54 β        23 γ       13 δ<br>2: α         β 13 23 γ        δ<br>−<br>3: α         β         γ        δ p 1 p<br>**----- End of picture text -----**<br>


**Exercise 13.7** . Find a pure-strategy Bayesian Nash equilibrium of the game of Figure 13.12. 

494 

GAME THEORY – Giacomo Bonanno 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

## **Exercise 13.8** : **Challenging Question** . 

Consider the following situation. It is common knowledge between Players 1 and 2 that tomorrow one of three states will occur: _a, b_ or _c_ . It is also common knowledge between them that (1) if state _a_ materializes, then Player 1 will only know that either _a_ or _b_ occurred and Player 2 will only know that either _a_ or _c_ occurred, (2) if state _b_ materializes, then Player 1 will only know that either _a_ or _b_ occurred and Player 2 will know that _b_ occurred, (3) if state _c_ materializes, then Player 1 will know that _c_ occurred while Player 2 will only know that either _a_ or _c_ occurred. Tomorrow they will play the following _simultaneous_ game: each will report, confidentially, one of her two possible states of information to a third party (for example, Player 1 can only report { _a_ , _b_ } or { _c_ }). Note that lying is a possibility: for example, if the state is _a_ Player 1 can choose to report { _c_ } . Let _R_ 1  be the report of Player 1 and _R_ 2 the report of Player 2. The third party, who always knows the true state, then proceeds as follows: 

(1) if the reports are compatible, in the sense that _R_ 1 ∩ _R_ 2 ≠∅ , then he gives the players the following sums of money: 

|If the true state is|If the true state is|If the true state is|If the true state is|If the true state is|If the true state is|If the true state is|_a_||If the true state is|If the true state is|If the true state is|If the true state is|If the true state is|If the true state is|If the true state is|_b_||If the true state is|If the true state is|If the true state is|If the true state is|If the true state is|If the true state is|If the true state is|_c_|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|1<br>2<br>_R_<br>_R_<br>∩|=||_a_||_b_||_c_||1<br>2<br>_R_<br>_R_<br>∩|=||_a_||_b_||_c_||1<br>2<br>_R_<br>_R_<br>∩|=||_a_||_b_||_c_|
|||||||||||||||||||||||||||
|1 gets|||5||4||6||1 gets|||5||4||4||1 gets|||0||1||1|
|2 gets|||5||6||4||2 gets|||0||1||1||2 gets|||5||4||4|



- (2) if the reports are incompatible ( _R_ 1 ∩ _R_ 2 = ∅ ) then he gives the players the following sums of money: 

|patible (<br>1<br>2<br>_R_<br>_R_<br>∩<br>= ∅) the<br>y:|patible (<br>1<br>2<br>_R_<br>_R_<br>∩<br>= ∅) the<br>y:|patible (<br>1<br>2<br>_R_<br>_R_<br>∩<br>= ∅) the<br>y:|patible (<br>1<br>2<br>_R_<br>_R_<br>∩<br>= ∅) the<br>y:|
|---|---|---|---|
|5<br>4<br>1<br>5<br>1<br>4<br>_a_<br>_b_<br>_c_<br>The true state is<br>1 gets<br>2 gets||||
||5<br>5|4<br>1|1<br>4|



- **(a)** Represent this situation of incomplete information by means of an interactive knowledge structure (for the moment do not worry about beliefs). 

- **(b)** Apply the Harsanyi transformation to the situation represented in part (a) to obtain an extensive-form frame (again, at this stage, do not worry about probabilities). 

495 

GAME THEORY – Giacomo Bonanno 

- **(c)** Suppose first that both players have no idea what the probabilities of the states are and are not willing to form subjective probabilities. It is common knowledge that each player is selfish (i.e. only cares about how much money she herself gets) and greedy (i.e. prefers more money to less) and ranks sets of outcomes according to the worst outcome, in the sense that she is indifferent between sets _X_ and _Y_ if and only if the worst outcome in _X_ is equal to the worst outcome in _Y_ and prefers _X_ to _Y_ if and only if the worst outcome in _X_ is better than the worst outcome in _Y_ . 

**(c.1)** Write the normal-form (or strategic-form) of the game of Part (a). 

**(c.2)** Find all the pure-strategy Nash equilibria of this game. 

- **(c.3)** Among the Nash equilibria, is there one where each player tells the truth? 

**(d)** Suppose now that it is common knowledge between the players that there  _a b c_  are objective probabilities for the states as follows:  2 1 2  . This time  5 5 5  

assume that it is common knowledge that both players are selfish, greedy and risk-neutral. (Thus ignore now the preferences described in part c.) 

**(d.1)** Suppose that Player 2 expects Player 1 to report truthfully. Is it rational for Player 2 to also report truthfully? 

**(d.2)** Is “always lying” for each player part of a pure-strategy weak sequential         equilibrium? Prove your claim. 

496 

GAME THEORY – Giacomo Bonanno 

## **Appendix 13.S: Solutions to exercises** 

**Exercise 13.1** . **(a)** The structure is as follows ( _s_ means “swerve”, _ds_ means “don’t swerve”): 

**==> picture [293 x 221] intentionally omitted <==**

**----- Start of picture text -----**<br>
Bill Bill<br>s ds s ds<br>s 0 ,85 0 ,100 s 85 ,85 85 ,100<br>Albert Albert<br>ds 100,85 50 ,0 ds 100 ,85 0 , 0<br>Albert is reckless Albert is normal<br>α<br>1: β<br>α 0.2 0.8<br>2: β<br>**----- End of picture text -----**<br>


true state 

- **(b)** The Harsanyi transformation yields the following game: 

**==> picture [50 x 10] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>**----- End of picture text -----**<br>


**==> picture [411 x 179] intentionally omitted <==**

**----- Start of picture text -----**<br>
reckless normal<br>0.2 0.8<br>Albert Albert<br>s ds s ds<br>BILL<br>s ds s ds s ds s ds<br>0 0 100 50 85 85 100 0 Albert's payoff<br>85 100 85 0 85 100 85 0 Bill's payoff<br>**----- End of picture text -----**<br>


497 

GAME THEORY – Giacomo Bonanno 

## **(c)** The corresponding strategic-form game is as follows: 

**Bill** 

||**Bill**|**Bill**|
|---|---|---|
|s, s<br>s, ds<br>ds, s<br>ds, ds<br>**A**<br>**l**<br>**b**<br>**e**<br>**r**<br>**t**|s<br>ds||
||(0.8)85 =**68 , 85**|(0.8)85 =**68 , 100**|
||(0.8)100 =**80 , 85**|**0 ,**(0.2)100 = **20**|
||(0.8)85 +(0.2)100 =**88 , 85**|(0.8)85 + (0.2)50 =**78 ,**(0.8)100 = **80**|
||**100 , 85**|(0.2)50 =**10 , 0**|



- **(d)** There is only one pure-strategy Bayesian Nash equilibrium, namely (( _ds,ds_ ), _s_ ) and it is a pooling equilibrium. 

**Exercise 13.2** . **(a)** The structure is as follows ( _g_ means “gift”, _ng_ means “no gift”, _a_ means “accept” and _r_ means “reject”): 

**==> picture [304 x 273] intentionally omitted <==**

**----- Start of picture text -----**<br>
Ann Ann<br>a r a r<br>g 1 , 1 −1 , 0 g 1 , −1 −1 , 0<br>Bill Bill<br>ng 0 , 0 0 , 0 ng 0 , 0 0 , 0<br>Bill is a friend Bill is an enemy<br>1: α β<br>α p 1 −  p<br>2: β<br>true state<br>**----- End of picture text -----**<br>


498 

GAME THEORY – Giacomo Bonanno 

- **(b)** The Harsanyi transformation yields the following game: 

**==> picture [291 x 230] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>p 1− p<br>Bill Bill<br>g ng g<br>ng<br>Ann<br>a r a r<br>1 −1 0 1 −1 0<br>1 0 0 −1 0 0<br>friend enemy<br>**----- End of picture text -----**<br>


- **(c)** The corresponding strategic-form game is as follows: 

**Ann** 

|_g, g_<br>_g, ng_<br>_ng, g_<br>_ng, ng_<br>**B**<br>**i**<br>**l**<br>**l**|_a_<br>_r_|_a_<br>_r_|
|---|---|---|
||**1  ,  2****_p_** **−1**|**−1  ,  0**|
||**_p   ,   p_**|**−****_p_** **,  0**|
||**1−****_p  ,  p_** **−1**|**_p_** **−1****_,_0**|
||**0  ,  0**|**0  ,  0**|



- **(d)** If _p_ ≥ 12[ then there are two pure-strategy Bayesian Nash equilibria: ((] _[g,g]_[), ] _[a]_[) ] 1 

- and (( _ng,ng_ ) _, r_ ). Both of them are pooling equilibria.  If p < 2[ then there is ] only one Bayesian -Nash equilibrium:  (( _ng,ng_ ) _, r_ ) (a pooling equilibrium). 

- 1 

- **(e)** If _p_ = 4[ the only Bayesian-Nash equilibrium is  ((] _[ng,ng]_[)] _[, r]_[) and the outcome ] is that Bill does not offer a gift to Ann. This outcome is Pareto inefficient in the true game because, given that the true state of affairs is one where Bill is a friend, a Pareto superior outcome would be one where Bill offers a gift and Ann accepts. 

499 

GAME THEORY – Giacomo Bonanno 

**Exercise 13.3** . **(a) and (b.1)** : 

## **Player 2** 

||**Player 2**|**Player 2**|
|---|---|---|
|1<br>2<br>( ,<br>):<br>_G b b_<br>_B_<br>_H_<br>**Player 1**|_B_<br>_H_||
||**−20**<br>**−20**|**20**<br>**0**|
||**0**<br>**20**|**0**<br>**0**|



Nash equilibria: (H,B) and (B,H) 

**Player 2** 

||**Player 2**|**Player 2**|**Player 2**|**Player 2**|
|---|---|---|---|---|
|1<br>2<br>( ,not-<br>)<br>_G b_<br>_b_<br>:<br>_B_<br>_H_<br>**Player 1**<br>Nash equilibrium: (B,H)<br>1<br>2<br>(not- ,<br>)<br>_G_<br>_b b_<br>:<br>_B_<br>_H_<br>**Player 1**<br>Nash equilibrium: (H,B)<br>1<br>2<br>(not- ,not-<br>)<br>_G_<br>_b_<br>_b_<br>:<br>**Player 1**|**−20**<br>**−40**<br>**20**<br>**20**<br>**0**<br>**0**<br>**0**<br>**20**<br>_B_<br>_H_<br>**−40**<br>**−20**<br>**0**<br>**0**<br>**20**<br>**20**<br>**20**<br>**0**<br>**Player 2**<br>_B_<br>_H_<br>_B_<br>**−40**<br>**−40**<br>**0**<br>**20**<br>_H_<br>**20**<br>**0**<br>**20**<br>**20**<br>**Player 2**<br>_B_<br>_H_||||
||**−40**<br>**−20**||**0**<br>**0**||
||**20**<br>**20**||**20**<br>**0**||
||_B_<br>_H_||||
|||**−40**<br>**−40**||**0**<br>**20**|
|||**20**<br>**0**||**20**<br>**20**|



Nash equilibrium: (B,H) 

Nash equilibrium: (H,B) 

Nash equilibrium: (H,H). 

500 

GAME THEORY – Giacomo Bonanno 

**(b.2)** Let _p_ be the probability that Player 1 plays _B_ and _q_ the probability that Player 2 plays _B_ . Then the mixed-strategy equilibrium is given by the solution to −20 _q_ + 20(1− _q_ ) = 0 and − 20 _p_ + 20(1− _p_ ) = 0 , which is _p_ = _q_ = 12 . 

## **(c)** The structure is as follows: 

**==> picture [407 x 95] intentionally omitted <==**

**----- Start of picture text -----**<br>
1/5 4/5 4/5<br>1: 1/5<br>b ,b1 2 b ,1 not-b2 not-b ,b1 2 not-b ,1 not-b2<br>4/5<br>2: 1/5 4/5 1/5<br>**----- End of picture text -----**<br>


true state 

## **(d)** First of all, note that the common prior is 

**==> picture [227 x 48] intentionally omitted <==**

Thus the extensive form is as follows: 

501 

## GAME THEORY – Giacomo Bonanno 

**==> picture [393 x 304] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>1<br>1<br>B H B H B H<br>B H<br>2<br>2<br>H<br>B<br>B H<br>B H B H B H B H B H B H<br>−20 20 0 0 −20 20 0 0 −40 0 20 20 −40 0 20 20<br>−20 0 20 0 −40 20 0 20 −20 0 20 0 −40 20 0 20<br>b1,b2<br>1/10 not-b1,not-b2<br>1/10<br>4/10<br>b1,not-b2<br>not-b1,b24/10<br>**----- End of picture text -----**<br>


**(e)** One possible strategy for Player 1 is ( _B,H_ ) which means “if I am the _b_ type then I go to the bar and if I am the _not-b_ type then I go home”. 

**(f)** The strategic form is as follows: 

|_B,B_<br>**Player**<br>_B,H_<br>**1**<br>_H,B_<br>_H,H_|_B,B_|**Player**<br>_B,H_|**2**<br>_H,B_|_H,H_|
|---|---|---|---|---|
||−30, −30|−10 , 0|−10 , −20|10, 10|
||0, −10|16, 16|4 , −16|20, 10|
||−20 , −10|−16 , 4|−4 , −4|0, 10|
||10 , 10|10 , 20|10 , 0|10 , 10|



502 

GAME THEORY – Giacomo Bonanno 

**(g)** There is a unique pure-strategy Nash equilibrium, namely (( _B_ , _H_ ),( _B_ , _H_ )) where each player goes to the bar if he is a _b_ type and goes home if he is a _not-b_ type. This can be found either the long way, by filling in all the payoffs in the above matrix, or by reasoning as follows. For each player, going home is strictly better than going to the bar if the player is of type _not-b_ , no matter what she anticipates the other player doing (in other words, _H_ strictly dominates _B_ at the information set where not- _bi_ holds). Thus the question is what to do if you are of type _b_ . You know that the other player is going home if he is of type _not-b_ , thus you only need to consider his choice if he is of type _b_ ; if his plan is to go home also in that case, then _B_ gives you 20 for sure and _H_ gives you 0 for sure, hence _B_ is better; if his plan is to go to the bar, then _H_ 

 −20 20 gives you 0 for sure while _B_ gives you the lottery  1 4  , that is, an  5 5  expected payoff of 12; hence _B_ is better in that case too. **(h)** At the true state, both players prefer going to the bar, thus **(h.1)** they both end up going to the bar and **(h.2)** get a payoff of −20. **(h.3)** ( _B,B_ ) is not a Nash equilibrium of the game that they are actually playing (game _G_ ( _b_ 1, _b_ 2 ) ). 

**(i)** If the true game is _G_ ( _b_ 1, _b_ 2 ) they end up playing ( _B,B_ ) which is not a Nash equilibrium of that game, if the true game is _G_ ( _b_ 1,not- _b_ 2 ) they end up playing ( _B,H_ ) which is a Nash equilibrium of that game, if the true game is _G_ (not- _b_ 1, _b_ 2 ) they end up playing ( _H,B_ ) which is a Nash equilibrium of that game and if the true game is _G_ (not- _b_ 1,not- _b_ 2 ) they end up playing ( _H,H_ ) which is a Nash equilibrium of that game. Since the probability of _G_ ( _b_ 1, _b_ 2 ) is 101[, the ] probability that they end-up playing a Nash equilibrium of the actual game is 9 10[.] 

503 

GAME THEORY – Giacomo Bonanno 

**Exercise 13.4** .  The game is as follows: 

**==> picture [357 x 260] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>3/11 2/11<br>α 6/11 β γ<br>1<br>1<br>T B T B T B<br>2 2<br>L R L R L R L R L R L R<br>6 0 3 3 0 3 3 0 0 3 3 0<br>3 9 3 0 3 9 3 0 1 2 4 3<br>Nature’s probabilities are obtained by solving p α = 13 ,  p β = 34 and<br>p α + p β p β + p γ<br>**----- End of picture text -----**<br>


Nature’s probabilities are obtained by solving 

**==> picture [80 x 14] intentionally omitted <==**

**Exercise 13.5** . **(a)** The game is as follows: 

**==> picture [353 x 193] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>α δ<br>1/16 β γ 9/16<br>3/16 3/16<br>1 1<br>1<br>T B T B T B T B<br>2 2<br>L R L R L R L R L R L R L R L R<br>4 0 2 2 0 4 2 0 0 4 2 0 4 0 2 2<br>0 0 0 2 4 0 0 2 4 0 0 2 0 0 0 2<br>**----- End of picture text -----**<br>


504 

GAME THEORY – Giacomo Bonanno 

Nature’s probabilities are obtained solving the following equations: 

**==> picture [307 x 29] intentionally omitted <==**

- **(b)** Player 1 has 8 strategies: _TTT, TTB, TBT, TBB, BTT, BTB, BBT, BBB_ . Player 2 has four strategies: _LL, LR, RL, RR._ 

- **(c)** Player 1’s beliefs must be 21[ at the left node and ] 21[ at the right node of his ] middle information set.  Player 2’s beliefs at her information set on the left must be: 1 3 4[ at the left-most node and ] 4[ at the third node from the left. The ] 

- same is true for the other information set of Player 2. 

**Exercise 13.6** .  The Harsanyi transformation requires that there be a common prior. Thus we need a probability distribution ν :{α,β,γ,δ} → (0,1) such that: 

**==> picture [309 x 62] intentionally omitted <==**

From (1) we get ν(β) = 4ν(α) , from (2) we get ν(γ) = 2ν(δ) and from (3) we get ν(γ) = 2ν(δ) ; these three equalities, together with α + β+γ + δ = 1 yield a α β γ δ  unique solution, namely ν =  1 4 8 4  . This is a common prior if and  17 17 17 17  1 only if _p_ = ν(αν)(+αν)(δ) = 171 17+ 174 = 15 . Thus _p_ = 15 is the only value that makes it possible to apply the Harsanyi transformation. 

**Exercise 13.7** .  The game under consideration is reproduced below, with the equilibrium described below highlighted in red.  Given the complexity of the game, it is definitely not a good idea to construct the corresponding strategic form. It is best to think in terms of weak sequential equilibrium. Consider the assessment (σ,µ) , highlighted in the figure above, where σ = ( _BBB_ , _CC_ , _EEE_ ) (that is, σ  is the pure-strategy profile where Player 1 chooses _B_ at each of his three information sets, Player 2 chooses _C_ at each of her two information sets and Player 3 chooses _E_ at each of her three information sets) and µ is the following system of beliefs: Player 1 attaches probability 12[ to each node in his ] bottom information set; Player 2, at her information set on the left, attaches 

505 

## GAME THEORY – Giacomo Bonanno 

probability 13[ to the second node from the top and probability ] 23[ to the bottom ] node and,  at her information set on the right, attaches probability 13[ to the ] second node from the top and probability 23[ to the bottom node; Player 3, at ] her top information set, attaches probability 35[ to the left-most node and ] probability 52[ to the second node from the right and,  at her bottom-left ] information set, attaches probability 1 to the third node from the left and, at her bottom-right information set, attaches probability 1 to the left-most node. 

**==> picture [373 x 343] intentionally omitted <==**

**----- Start of picture text -----**<br>
4 0 0 0 4 2 2 0 4 2 2 0 4 0 0 0<br>1 0 0 2 1 0 4 1 1 0 4 1 1 0 0 2<br>0 0 0 0 0 2 2 0 0 2 2 0 0 0 0 0<br>E F E F E F E F E F E F E F E F<br>[3/5] 3 [2/5]<br>C D C D C D C D<br>A A<br>1 1<br>[1/3]<br>[1/3]<br>2 B 173 α δNature172 B 2<br>6 6<br>A 17 β γ 17 A<br>[1/2] 1 [1/2]<br>[2/3] [2/3]<br>C B B<br>D D<br>D<br>C C D C<br>3 [1] [1] 3<br>E F E F E F E F E F E F E F E F<br>4 2 2 0 4 0 0 0 4 0 0 0 4 2 2 0<br>1 0 4 1 1 0 0 2 4 2 1 0 4 1 1 0<br>0 2 2 0 0 0 0 0 0 0 0 0 0 2 2 0<br>**----- End of picture text -----**<br>


Let us verify that (σ,µ) is a weak sequential equilibrium. The beliefs described above are obtained from σ using Bayesian updating. Thus we only need to check sequential rationality. 

For Player 1: (1) at the top-left node, both _A_ and _B_ give the same payoff (namely, 4), thus _B_ is sequentially rational; (2) the same is true at the top- 

506 

GAME THEORY – Giacomo Bonanno 

right node; (3) at the bottom information set both _A_ and _B_ give an expected payoff of 12 (4) + 12 (4) = 4 , thus _B_ is sequentially rational. 

- For Player 2: (1) at the left information set _C_ gives an expected payoff of 13 (1) + 32 (1) = 1 while _D_ gives 13 (0) + 32 (0) = 0 , thus _C_ is sequentially rational; 

- (2) at the information on the right _C_ gives an expected payoff of 13 (1) + 32 (4) = 3 while _D_ gives an expected payoff of 13 (0) + 23 (1) = 23 , thus _C_ is 

- sequentially rational. 

- For Player 3: (1) at the top information set both _E_ and _F_ give an expected payoff of 35 (0) + 25 (0) = 0 , thus _E_ is sequentially rational; (2) at the bottomleft information set both _E_ and _F_ give a payoff of 0, thus _E_ is sequentially rational; (3) the same is true at the bottom-right information set. 

**Exercise 13.8** (Challenging Question). **(a)** The structure is as follows: 

**==> picture [278 x 135] intentionally omitted <==**

**----- Start of picture text -----**<br>
Player 1: a b c<br>Player 2: a b c<br>**----- End of picture text -----**<br>


**(b)** The game is as follows: 

507 

GAME THEORY – Giacomo Bonanno 

**==> picture [428 x 453] intentionally omitted <==**

**----- Start of picture text -----**<br>
5 4 4 4<br>0 1 1 1<br>{ a,c } { b } { a,c } { b }<br>2<br>{ a,b } { c }<br>1<br>a b<br>{ a,b } Nature c<br>{ c }<br>1<br>{ a,b } { c }<br>2<br>{ a,c } { b } { a,c } { b } { a,c } { b } { a,c } { b }<br>5 4 6 5 0 1 1 1<br>5 6 4 5 5 4 4 4<br>**----- End of picture text -----**<br>


**(c)  (c.1)** The strategic form is as follows (where the strategy ( _x_ , _y_ ) for Player 1 means _x_ if { _a_ , _b_ } and _y_ if { _c_ } and the strategy ( _z_ , _w_ ) for Player 2 means _z_ if { _a_ , _c_ } and _w_ if { _b_ }). Inside each cell the sets of outcomes are given: 

508 

GAME THEORY – Giacomo Bonanno 

||(<br>)<br>{ , },{ , }<br>_a c_<br>_a c_|(<br>)<br>Player<br>{ , },{ }<br>_a c_<br>_b_|(<br>)<br>2<br>{ },{ , }<br>_b_<br>_a c_|(<br>)<br>{ },{ }<br>_b_<br>_b_|
|---|---|---|---|---|
|(<br>) <br>{ , },{ , }<br>_a b_<br>_a b_|{<br>} <br>(5,5),(5,0),(0,5)|{<br>} <br>(5,5),(4,1),(0,5)|{<br>} <br>(4,6),(5,0),(1,4)|{<br>}<br>(4,6),(4,1),(1,4)|
|(<br>)<br>Pl<br>{ , },{ }<br>_a b_<br>_c_|{<br>}<br>(5,5),(5,0),(1,4)|{<br>}<br>(5,5),(4,1),(1,4)|{<br>}<br>(4,6),(5,0),(1,4)|(4,6),(4,1),(1,4<br>{<br>}<br>)|
|(<br>)<br>1<br>{ },{ , }<br>_c_<br>_a b_|{<br>} <br>(6,4),(4,1),(0,5)|{<br>}<br>(6,4),(4,1),(0,5)|{<br>}<br>(5,5),(4,1),(1,4)|{<br>}<br>(5,5),(4,1),(1,4)|
|(<br>)<br>{ },{ }<br>_c_<br>_c_|{<br>}<br>(6,4),(4,1),(1,4)|{<br>}<br>(6,4),(4,1),(1,4)|{<br>}<br>(5,5),(4,1),(1,4)|{<br>}<br>(5,5),(4,1),(1,4)|



Taking as payoffs the smallest sum of money in each cell (for the corresponding player) the game can be written as follows: 

||(<br>)<br>{ , },{ , }<br>_a c_<br>_a c_|(<br>)<br>Player<br>{ , },{ }<br>_a c_<br>_b_|(<br>)<br>2<br>{ },{ , }<br>_b_<br>_a c_|(<br>)<br>{ },{ }<br>_b_<br>_b_|
|---|---|---|---|---|
|(<br>)<br>{ , },{ , }<br>_a b_<br>_a b_|0  ,  0|0  ,  1|1  ,  0|1  ,  1|
|(<br>)<br>Pl<br>{ , },{ }<br>_a b_<br>_c_|1  ,  0|1  ,  1|1  ,  0|1  ,  1|
|(<br>)<br>1<br>{ },{ , }<br>_c_<br>_a b_|0  ,  1|0  ,<br>1|1<br>,  1|1  ,  1|
|(<br>)<br>{<br>},{ }<br>_c_<br>_c_|1  ,  1|1  ,  1|1  ,  1|1  ,  1|
||||||



**(c.2)** There are 9 Nash equilibria which are highlighted in red. 

**(c.3)** Truth telling is represented by the strategy profile (({ _a_ , _b_ },{ _c_ }),({ _a_ , _c_ },{ _b_ })) and it is one of the Nash equilibria. **(d)  (d.1)** No. If the state is _b_ then it is a good idea for Player 2 to report truthfully because { _a_ , _c_ } yields her 0 while { _b_ } yields her 1. But if the state is 1 either _a_ or _c_ then, by Bayesian updating, Player 2 must assign probability 2[ to ] the left-most node and probability 21[ to the right-most node of her bottom ] information set; thus her expected payoff from reporting { _a_ , _c_ } is 12 (5) + 12 (4) = 4.5 while the expected payoff from reporting { _b_ } is 12 (6) + 12 (4) = 5 . **(d.2)** Yes. “Always lie” corresponds to the strategy profile (({ _c_ },{ _a_ , _b_ }),({ _b_ },{ _a_ , _c_ })) . By Bayesian updating the corresponding beliefs must be: for Player 1 ( 23[,] 13 ) and for Player 2 (0, 12 , 12 ,0) at the bottom information set and (0,1) at the top information set. Sequential rationality is then satisfied at every information set: **for Player 1** at the top information set { _c_ } gives an expected payoff of 23 (5) + 13 (4) = 143 while { _a,b_ } gives 23 (4) + 13 (5) = 133 and at the singleton node on the right { _a,b_ } gives 1 and so does { _c_ }; **for Player 2** at the bottom information set { _b_ } gives an expected payoff of 12 (5) + 12 (4) = 4.5 and { _a,c_ } gives 12 (4) + 12 (5) = 4.5 and at the top information set both { _a,c_ } and { _b_ } give 1. 

509 

GAME THEORY – Giacomo Bonanno 

**==> picture [120 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>**----- End of picture text -----**<br>


**==> picture [120 x 100] intentionally omitted <==**

**----- Start of picture text -----**<br>
14<br>**----- End of picture text -----**<br>


## Incomplete Information: Dynamic Games 

## **14.1 One-sided incomplete information** 

t the conceptual level, situations of incomplete information involving dynamic (or extensive-form) games are essentially the same as A situations involving static games: the only difference in the representation is that one would associate with every state a dynamic game instead of a static game.[6] As in the case of static games, we will distinguish between one-sided and multi-sided incomplete information. In this section we will go through two examples of the former, while the latter will be discussed in Section 14.2. 

**==> picture [190 x 143] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2<br>T A<br>2<br>?<br>B D<br>1 0<br>? ?<br>**----- End of picture text -----**<br>


**Figure 14.1** 

> 6 The reader might have noticed that in Exercise 13.2 we “sneaked in” a dynamic game (where Bill moved first and decided whether or not to offer a gift and Ann − if offered a gift − decided whether or not to accept it) .  However, the game could also have been written as a simultaneous game, where Ann decided whether or not to accept before knowing whether Bill would offer a gift (without knowing Ann’s decision). 

510 

GAME THEORY – Giacomo Bonanno 

Consider the perfect-information frame shown in Figure 14.1, where the question marks in place of Player 2’s payoffs indicate that her payoffs are not common knowledge between the two players. Suppose that, on the other hand, Player 1’s payoffs _are_ common knowledge. Furthermore, Player 1 is uncertain between the two possibilities shown in Figure 14.2 and assigns probability 13[ to ] the one on the left and probability 23[ to the one on the right. The thick edges ] represent the backward-induction solutions of the two games. 

**==> picture [401 x 139] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 2 1 2<br>T A T A<br>2 2<br>1 2<br>B D B D<br>1 0 1 0<br>0 2 0 1<br>**----- End of picture text -----**<br>


**Figure 14.2** 

Thus if Player 1 knew that he was playing the game on the left, then he would choose _B,_ while if he knew that he was playing the game on the right then he would choose _T._ If we assume that Player 1’s beliefs are common knowledge between the players, then we have the situation of one-sided incomplete information shown in Figure 14.3. Assume that state α  is the true state. 

**==> picture [287 x 194] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 T 2 A 1 T 2 A<br>2 2<br>1 2<br>B D B D<br>1 0 1 0<br>0 2 0 1<br>1: 1/3 2/3<br>α β<br>2:<br>**----- End of picture text -----**<br>


**Figure 14.3** 

511 

GAME THEORY – Giacomo Bonanno 

Using the Harsanyi transformation we can convert the situation illustrated in Figure 14.3 into the extensive-form game shown in Figure 14.4. 

NATURE 

**==> picture [311 x 209] intentionally omitted <==**

**----- Start of picture text -----**<br>
1/3 2/3<br>B B<br>1<br>1 1<br>0 T T 0<br>2 2<br>D A D A<br>0 2 0 2<br>2 1 1 2<br>**----- End of picture text -----**<br>


**Figure 14.4** 

The solution concept used for the case of static games was Bayesian Nash equilibrium (that is, Nash equilibrium). In the case of dynamic games this is no − longer an appropriate solution concept, since as we know from Chapter 3 − it allows a player to “choose” a strictly dominated action at an unreached information set. To see this, consider the strategic-form game associated with the game of Figure 14.4, shown in Figure 14.5. 

**Player  2** 

Player 1 

||**Player  2**|**Player  2**|**Player  2**|**Player  2**|
|---|---|---|---|---|
|_B_<br>_T_|_DD_<br>_DA_<br>_AD_<br>_AA_||||
||1<br>**0**|1<br>**0**|1<br>**0**|1<br>**0**|
||0<br>**4/3**|4/3<br>**2**|2/3<br>**1**|2<br>**5/3**|



**Figure 14.5** 

The Nash equilibria of the strategic-form game shown in Figure 14.5 (and thus the Bayesian Nash equilibria of the game shown in Figure 14.4) are: ( _B , DD_ ), ( _B, AD_ ) and ( _T, DA_ ). Of these only ( _T,DA_ ) is a subgame-perfect equilibrium. 

512 

GAME THEORY – Giacomo Bonanno 

Thus from now on we shall use either the notion of subgame-perfect equilibrium or the notion of weak sequential equilibrium (in the game of Figure 14.4 the two notions coincide). Thus we will take ( _T,DA_ ) to be the solution of the game of Figure 14.4  Since we postulated that the true game was the one associated with state α, as a matter of fact the players end up playing ( _T,D_ ) which is not the backward induction solution of the true game. This is not surprising in light of what was already pointed out in Chapter 13. 

Next we consider a more complex example, built on Selten’s Chain-Store Game analyzed in Chapter 2 (Section 2.4). Recall that the story is as follows (we will consider the special case where _m_ , the number of towns and thus of potential entrants, is 2). A chain store is a monopolist in an industry. It owns stores in two different towns. In each town the chain store makes $5 million if left to enjoy its privileged position undisturbed. In each town there is a businesswoman who could enter the industry in that town, but earns $1 million if she chooses not to enter; if she decides to enter, then the monopolist can either fight the entrant, leading to zero profits for both the chain store and the entrant in that town, or it can accommodate entry and share the market with the entrant, in which case both players make $1.5 million in that town. Thus, in each town the interaction between the incumbent monopolist and the potential entrant is as illustrated in Figure 14.6 below. 

**==> picture [285 x 167] intentionally omitted <==**

**----- Start of picture text -----**<br>
Potential<br>Incumbent<br>entrant in<br>1.5<br>share<br>1.5<br>out fight<br>1 0<br>5 0<br>**----- End of picture text -----**<br>


**Figure 14.6** 

Decisions are made sequentially, as follows. At date _t_ ( _t_ = 1,2) the businesswoman in town _t_ decides whether or not to enter and if she enters then the chain store decides whether or not to fight in that town. What happens in town _t_ (at date _t_ ) becomes known to everybody. Thus the businesswoman in town 2 at date 2 knows what happened in town 1 at date 1 (either that there 

513 

GAME THEORY – Giacomo Bonanno 

was no entry or that entry was met with a fight or that entry was accommodated). Intuition suggests that in this game the threat by the Incumbent to fight early entrants might be credible, for the following reason. The Incumbent could tell Businesswoman 1 the following: 

“It is true that, if you enter and I fight, I will make zero profits, while by accommodating your entry I would make $1.5 million and thus it would seem that it cannot be in my interest to fight you. However, somebody else is watching us, namely Businesswoman 2. If she sees that I have fought your entry then she might fear that I would do the same with her and decide to stay out, in which case in town 2  I would make $5 million, so that my total profits in towns 1 and 2 would be $(0+5) = $5 million. On the other hand, if I accommodate your entry, then she will be encouraged to entry herself and I will make $1.5 million in each town, for a total profit of $3 million. Hence, as you can see, it is indeed in my interest to fight you and thus you should stay out.” 

We showed in Chapter 2 that the notion of backward induction does not capture this intuition. In the game depicting the entire interaction (Figure 2.10, Chapter 2) there was a unique backward-induction solution whose corresponding outcome was that both businesswomen entered and the Incumbent accommodated entry in both towns. The reason why the backwardinduction solution did not capture the “reputation” argument outlined above was explained in Chapter 2. We remarked there that, in order to capture the reputation effect, one would need to allow for some uncertainty in the mind of some of the players. This is what we will show below. 

Suppose that, in principle, there are two types of incumbent monopolists: the rational type and the hotheaded type. The payoffs of a rational type are as shown in Figure 14.6, while a hotheaded type enjoys fighting; Figure 14.8 summarizes the payoffs for the two types of Incumbent (while there is only one type of potential entrant, whose payoffs are as shown earlier). 

514 

GAME THEORY – Giacomo Bonanno 

## : _**If the Incumbent is rational**_ 

|**_e Incumbent is rationa_**|**_l_**:|**_l_**:|
|---|---|---|
|Incumbent<br>fight<br>share|potential entrant<br>in<br>out||
||0 ,0|5 ,1|
||1.5 ,1.5|5 ,1|



## : _**If the Incumbent is hotheaded**_ 

|**_Incumbent is hothea_**|**_ded_**:|**_ded_**:|
|---|---|---|
|Incumbent<br>fight<br>share|potential entrant<br>in<br>out||
||2 ,0|5 ,1|
||1.5 ,1.5|5 ,1|



**Figure 14.7** 

Thus a hotheaded Incumbent enjoys fighting entry (he considers a fight to be as good as getting $2 million!). 

Consider the following situation of one-sided incomplete information. As a matter of fact, the Incumbent is rational and this fact is common knowledge between the Incumbent and Potential Entrant 1 (from now on denoted by PE1). However, Potential Entrant 2 (PE-2) is uncertain whether the Incumbent is rational or hotheaded and attaches probability _p_ to the latter case. The beliefs of PE-2 are common knowledge as are the payoffs of PE-1 and PE-2. This situation can be illustrated with the knowledge-belief structure of Figure 14.8 below. 

515 

GAME THEORY – Giacomo Bonanno 

**==> picture [202 x 216] intentionally omitted <==**

**----- Start of picture text -----**<br>
I is  I is<br>rational hotheaded<br>I: α                 β<br>PE-1: α                 β<br>−<br>PE-2: α                 β(1 p ) p<br>true<br>state<br>**----- End of picture text -----**<br>


**Figure 14.8** 

Applying the Harsanyi transformation to the situation depicted in Figure 14.8 yields the extensive-form game shown in Figure 14.9 below. We want to see if this situation of one-sided incomplete information can indeed capture the reputation effect discussed above; in particular, we want to check if there is a weak sequential equilibrium of the game of Figure 14.9 where the Incumbent’s strategy would be to fight PE-1’s entry in order to scare off PE-2 and, as a consequence, PE-1 decides to stay out and so does PE-2. 

516 

## GAME THEORY – Giacomo Bonanno 

**==> picture [363 x 356] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>p 1− p<br>PE-1<br>PE-1<br>I<br>I out<br>fight share PE-2 out 1     PE-1<br>1     PE-2<br>PE-2 in out in 10    I<br>I out in out I 11 fight I fight 10<br>1.5 1.5 10 share 5<br>1 1<br>6.5 I 6.5<br>1 1<br>1.5 0 1<br>1.5 1.5 6.5 7 1.5<br>1.5 0 6.5<br>3 3.5<br>1.5 1.5<br>1.5 0<br>3 1.5<br>PE-2<br>in out in out<br>I I<br>0 0<br>1 1<br>7 5<br>0 0 0 0<br>1.5 0 1.5 0<br>3.5 4 1.5 0<br>in<br>share<br>hotheaded<br>incumbent<br>rational<br>incumbent<br>in<br>in<br>share<br>fight<br>out<br>fight fight<br>share<br>share share<br>share fight<br>fight<br>**----- End of picture text -----**<br>


**Figure 14.9** 

Using the notion of weak sequential equilibrium allows us to simplify the game, by selecting the strictly dominant choice for the Incumbent at each of his singleton nodes followed only by terminal nodes. It is straightforward to check that at such nodes a hotheaded Incumbent would choose “fight” while a rational Incumbent would choose “share”. Thus we can delete those decision nodes and replace them with the payoff vectors associated with the optimal choice. The simplified game is shown in Figure 14.10 below. 

517 

## GAME THEORY – Giacomo Bonanno 

**==> picture [386 x 327] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>p 1− p<br>PE-1<br>PE-1<br>I<br>I out<br>out<br>share [p] PE-2 [1 − p] 1     PE-1<br>fight 1     PE-2<br>[0] PE-2 [1] in out in 10    I<br>out out<br>in 1<br>1 1 fight 1<br>1.5 1.5 0 10 1.5<br>1 1 7<br>1.5 6.5<br>6.5 6.5<br>0<br>3.5<br>1.5<br>1.5<br>3<br>[1] PE -2 [0]<br>in out in out<br>0 0 0 0<br>0 1 1.5 1<br>4 7 1.5 5<br>in<br>share<br>hotheaded<br>incumbent<br>rational<br>incumbent<br>in<br>in<br>out<br>**----- End of picture text -----**<br>


**Figure 14.10** 

Consider the following pure-strategy profile, call it σ, for the simplified game of Figure 14.10 (it is highlighted in dark pink in Figure 14.10): 

- (1) PE-1’s strategy is “out” at both nodes, 

- (2) PE-2’s strategy is “out” at the top information set (after having observed that PE-1 stayed out), “in” at the middle information set (after having observed that PE-1’s entry was followed by the Incumbent sharing the market with PE-1) and “out” at the bottom information set (after having observed that PE-1’s entry was followed by the Incumbent fighting against PE-1), 

- (3) the Incumbent’s strategy is to fight entry of PE-1 in any case (that is, whether the Incumbent himself is hotheaded or rational). 

We want to show that σ, together with the system of beliefs µ shown in Figure 14.10 (where at her top information PE-2 assigns probability _p_ to the Incumbent being hotheaded, at her middle information set she assigns 

518 

GAME THEORY – Giacomo Bonanno 

probability 1 to the Incumbent being rational and at her bottom information set she assigns probability 1 to the Incumbent being hotheaded) constitutes a weak sequential equilibrium for any value of _p_ ≥ 13 . Bayesian updating is satisfied at PE-2’s top information set (the only information set reached by σ), and at the other two information sets of PE-2 any beliefs are allowed by the notion of weak sequential equilibrium. Sequential rationality also holds: 

- For PE-1, at the left node “in” yields 0 and “out” yields 1, so that “out” is sequentially rational; the same is true at the right node. 

- For the Incumbent, at the left node “fight” yields 7 and “share” yields 3.5, so that “fight” is sequentially rational; at the right node “fight” yields 5 and “share” yields 3, so that “fight” is sequentially rational. 

- For PE-2, at the top information set “in” yields an expected payoff of _p_ (0) + (1− _p_ )(1.5) and “out” yields 1, so that “out” is sequentially rational as 

- long as _p_ ≥ 13 ; at the middle information set, given her belief that _I_ is rational,  “in” yields 1.5 and “out” yields 1, so that “in” is sequentially rational; at the bottom information set, given her belief that _I_ is hotheaded, “in” yields 0 and “out” yields 1, so that “out” is sequentially rational. 

Thus the equilibrium described above captures the intuition suggested in − Chapter 2, namely that even though it is common knowledge between the Incumbent and PE-1 that the Incumbent is rational and thus would suffer a loss of 1.5 by fighting PE-1’s entry − it is still credible for the Incumbent to threaten to fight PE-1’s entry because it would influence the beliefs of PE-2 and induce her to stay out; understanding the credibility of this threat, it is optimal for PE-1 to stay out. 

The above argument exploits the fact that the notion of weak sequential equilibrium allows for any beliefs whatsoever at unreached information sets. However, the beliefs postulated for PE-2 at her middle and bottom information sets seem highly plausible. Indeed, as shown in Exercise 14.2, the assessment described above is also a sequential equilibrium. 

We now turn to an example that deals with the issue of labor-management negotiations and the inefficiency of  strikes. It is not uncommon to observe a firm and a union engaging in unsuccessful negotiations leading to a strike by the workers, followed by renewed negotiations and a final agreement. Strikes are costly for the workers, in terms of lost wages, and for the firm, in terms of lost production. Why, then, don’t the parties reach the agreement at the very 

519 

GAME THEORY – Giacomo Bonanno 

beginning, thus avoiding the inefficiency of a strike? The answer in many cases has to do with the fact that there is incomplete information on the side of the labor union and enduring a strike is the only credible way for the firm to convince the union to reduce its demands. We shall illustrate this in a simple example of one-sided incomplete information. 

Consider the following game between a new firm and a labor union. The union requests a wage (either high, _wH_ , or low, _wL_ ) and the firm can accept or reject. If the union’s request is accepted, then a contract is signed and production starts immediately. If the request is rejected, then the union goes on strike for one period and at the end of that period makes a second, and last, request to the firm, which the firm can accept or reject. If the firm rejects, then it cannot enter the industry. When no agreement is signed, both parties get a payoff of 0. Both firm and union have a discount factor of δ, with 0 < δ < 1, which means that $1 accrued one period into the future is considered to be equivalent to $δ at the present time (this captures the cost of waiting and thus the desirability of avoiding a strike). The extensive-form game is shown in Figure 14.11, where π denotes the firm’s profit (gross of labor costs). 

520 

## GAME THEORY – Giacomo Bonanno 

**==> picture [465 x 305] intentionally omitted <==**

**----- Start of picture text -----**<br>
Union<br>wH wL<br>Yes Yes<br>wH Firm Firm wL<br>π − wH π − wL<br>No<br>No<br>Union Union<br>wH wL wH wL<br>Yes Yes<br>δδ w (π H − wH ) Firm Firm Firm Firm δ wL<br>Yes No Yes No No δ(π − wL )<br>No<br>0 δ wL 0 δ wH 0 0<br>0 δ(π − wL ) 0 δ(π − wH ) 0 0<br>**----- End of picture text -----**<br>


**Figure 14.11** 

Suppose, however, that the union does not know the firm’s expected profit π (gross of labor costs). It is not unlikely that the management will know what profits to expect, while the union will not (because, for example, the union does not have enough information on the intensity of competition, the firm’s non-labor costs, etc.). Suppose we have a one-sided incomplete information situation where the union believes that π can have two values: π _H_ (high) and π _L_ (low) and assigns probability α to πH and (1−α) to πL. This situation of one-sided incomplete information is illustrated in Figure 14.12. 

521 

GAME THEORY – Giacomo Bonanno 

The game The game with π = π _H_ with π = π _L_ − Union: α 1 α 

**==> picture [57 x 29] intentionally omitted <==**

**----- Start of picture text -----**<br>
Firm:<br>**----- End of picture text -----**<br>


**Figure 14.12** 

Let π _H_ > π _L_ > 0 and _wH_ > _wL_ > 0 (so that _H_ indeed means “high” and _L_ indeed means “low”). We also assume that π _H_ − _wH_ > 0 (so that the high-profit firm could in fact afford to pay a high wage), π _L_ − _wL_ > 0 (that is, the low wage is sufficiently low for the low-profit firm to be able to pay it) and π _L_ − _wH_ < 0 (that is, the low-profit firm cannot afford to pay a high wage). Finally we assume that the true state is the one where π = π _L_ , that is, the firm’s potential profits are in fact low. These assumptions imply that it is in the interest of both the firm and the union to sign a contract (even if the firm’s profits are low). 

Using the Harsanyi transformation we can convert the situation shown in Figure 14.12 into the extensive-form game shown in Figure 14.13. 

522 

## GAME THEORY – Giacomo Bonanno 

**==> picture [431 x 463] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>πH πL<br>α 1−α<br>Union<br>wH wL wH wL<br>FIRM<br>FIRM FIRM<br>FIRM<br>accept reject accept accept accept<br>reject reject reject<br>w w<br>w L H w<br>H L<br>πH − wH πH − wL πL − wH πL − wL<br>Union<br>w<br>H<br>FIRM wL wH wL<br>FIRM<br>FIRM FIRM<br>accept reject reject<br>accept accept reject accept reject<br>δ (πδH −wHwH) 00 δ (πδ Hw−L wL) 00 δ (πδLw −HwH) 00 δ (δπwL −L wL) 00<br>Union<br>w<br>H<br>FIRM wL wH wL<br>FIRM FIRM FIRM<br>accept reject reject<br>accept accept reject accept reject<br>δ (πδH w− HwH) 00 δ (πδHw−L wL) 00 δ (πδLw −HwH) 00 δ (δπwL −L wL) 00<br>**----- End of picture text -----**<br>


**Figure 14.13** 

523 

GAME THEORY – Giacomo Bonanno 

Let us find conditions under which the following strategy profile is part of a separating weak sequential equilibrium: 

- (1) The union requests a high wage in the first period. 

- (2) The high-profit firm accepts while the low-profit firm rejects. 

- (3) After rejection of the first-period high-wage offer the union requests a low wage and the firm accepts. 

That is, we want an equilibrium where the low-profit firm endures a strike to signal to the union that its expected profits are low and cannot afford to pay a high wage. The union reacts to the signal by lowering its demand. Of course, we need to worry about the fact that the high-profit firm might want to masquerade as a low-profit firm by rejecting the first-period offer (that is, by sending the same signal as the low-profit firm). 

First of all, we can simplify the game by eliminating the second-period choice of the firm (under our assumptions any second-period offer will be accepted, except for _wH_ by the low firm). The simplified game is shown in Figure 14.14. 

**==> picture [299 x 318] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>πH πL<br>α 1−α<br>Union<br>wH wL wH wL<br>FIRM<br>FIRM FIRM FIRM<br>accept reject accept accept accept<br>reject reject reject<br>wH wL wH wL<br>πH − wH π H − wL πL − wH π L − wL<br>Union<br>wH<br>wL wH wL<br>δ (πδH w− HwH) δ (δπ Hw−L wL) 00 δ (δπwL −L wL)<br>Union<br>wH<br>wL wH wL<br>δ wH<br>δ (πH − wH) δ wL 0 δ wL<br>δ (π H − wL) 0 δ (πL − wL)<br>**----- End of picture text -----**<br>


**Figure 14.14** 

524 

## GAME THEORY – Giacomo Bonanno 

In order for a low-wage offer to be optimal for the union in Period 2 it is necessary for the union to assign sufficiently high probability to the firm being a low-profit one: if _p_ is this probability, then we need δ _wL_ ≥ (1− _p_ )δ _wH_ , that is, 

_p_ ≥−1 _wL_ (for example, _p_ = 1 would be fine). For the high-profit firm not to _wH_ have an incentive to send the same signal as the low-profit firm it is necessary that π _H_ − _wH_ ≥ δ(π _H_ − _wL_ ) , that is δ ≤ ππ _HH_ −− _wwHL_ . If this condition is satisfied, then the high-profit firm will accept _wH_ in period 1, the low-profit firm will reject and Bayesian updating requires the union to assign probability 1 to the right node of its middle information set (that is, to the firm being a low-profit type), in which case adjusting its demand to _wL_ is sequentially rational. On the other hand, requesting a low wage in period 1 will lead to both types of the firm accepting immediately. So in order for a high-wage offer to be optimal for the union in period 1 it is necessary that _wL_ ≤ α _wH_ + (1−α)δ _wL_ , which will be 

true if α is sufficiently large, that is, if α ≥ (1− δ) _wL_ . Finally, given the above _wH_ −δ _wL_ equilibrium choices, the notion of weak sequential equilibrium  imposes no restrictions on the beliefs (and hence choice) of the union at the bottom information set. 

For example, all the above inequalities are satisfied if: π _H_ = 100, π _L_ = 55, _wH_ = 60, _wL_ = 50,  α = 0.7,   δ = 0.6.  Then  π _H_ − _wH_ = 40 > δ (π _H_ − _wL_ ) = 0.6 (50) = 30, _wL_ = 50  < α _wH_ + (1−α) δ _wL_ = (0.7) 60 + 0.3 (0.6) 50 = 51. 

We conclude this section with one more example that has to do with the effectiveness of truth-in-advertising laws. 

Consider the case of a seller and a buyer. The seller knows the quality _x_ of his product, while the buyer does not, although she knows that he knows. The buyer can thus ask the seller to reveal the information he has. Suppose that there is a truth-in-advertising law which imposes harsh penalties for false claims in advertising. This is not quite enough, because the seller can tell the truth without necessarily revealing all the information. For example, if _x_ is the octane content of gasoline and _x_ = 89, then the following are all true statements: 

“the octane content of this gasoline is at least 70” 

“the octane content of this gasoline is at least 85” 

525 

GAME THEORY – Giacomo Bonanno 

“the octane content of this gasoline is at most 89” 

“the octane content of this gasoline is exactly 89” 

etc. 

Other examples are: (1) the fat content of food (the label on a package of ground meat might read “not more than 30% fat”),  (2) fuel consumption for cars (a car might be advertised as yielding “at least 35 miles per gallon”),  (3) the label on a mixed-nut package might read “not more than 40% peanuts”, etc. 

An interesting question is: Would the seller reveal all the information he has or would he try to be as vague as possible (while being truthful)? In the latter case, will the buyer be in a worse position than she would be in the case of complete information? 

Milgrom and Roberts (1986) consider the following game (resulting from applying the Harsanyi transformation to the situation of one-sided incomplete information described above). First Nature selects the value of _x_ , representing the seller’s information, from a finite set _X_ ; as usual, the probabilities with which Nature chooses are a reflection of the buyer’s beliefs. The seller “observes” Nature’s choice and makes an assertion _A_ to the buyer; _A_ is a subset of _X_ . The seller is restricted to make true assertions, that is, we require that _x_ ∈ _A_ . The buyer observes the seller’s claim _A_ and then selects a quantity _q_ ≥ 0 to buy. Milgrom and Roberts show that (under reasonable hypotheses), if the buyer  adopts a skeptical view concerning the seller’s claim, that is, she always interprets the seller’s claim in a way which is least favorable to the seller (for example “not more than 30% fat” is interpreted as “exactly 30% fat”), then there is an equilibrium where the outcome is the same as it would be in the case of complete information. We shall illustrate this phenomenon by means of a simple example. 

Suppose that there are three possible quality levels for the good under consideration: low ( _l_ ), medium ( _m_ ) and high ( _h_ ); thus _X_ = { _l,m,h_ }. The buyer believes that the three quality levels are equally likely. The buyer has to choose whether to buy one unit or two units. The seller can only make truthful claims. For example, if the quality is _l,_ the seller’s possible claims are { _l_ } (full revelation) or vague claims such as { _l,m_ }, { _l,h_ }, { _l,m,h_ }. The extensive-form game is shown in Figure 14.15. 

526 

## GAME THEORY – Giacomo Bonanno 

**==> picture [385 x 286] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>l (1/3) h<br>SELLER (1/3)<br>(1/3) m SELLER<br>SELLER<br>{l,m,h}<br>{l} {l,h} {m} {l,m,h} {l,h} {l,m,h}<br>{l,m} {l,m} {h}<br>B BUYER<br>B<br>1 2 1 2 1 2 {m,h} {m,h}<br>1 2<br>BUYER<br>91 180 91 180 1 2 B 1 2 5 10<br>1 2 6 12 3 6<br>2 3<br>9 18 5 10<br>1 0 6 12 3 6<br>2 3<br>BUYER<br>1<br>1 2 1 2<br>2 6 12<br>2 3<br>9 18 BUYER 5 10<br>1 0 3 6<br>1 2 1 2<br>6 12 5 10<br>2 3 3 6<br>**----- End of picture text -----**<br>


**Figure 14.15** 

It is straightforward to check that the following is a weak sequential equilibrium: 

- The seller claims { _l_ } if Nature chooses _l,_ { _m_ } if Nature chooses _m_ and { _h_ } if Nature chooses _h_ (that is, the seller reveals the whole truth by choosing not to make vague claims) _._ 

- The buyer buys one unit if told { _l_ }, two units if told { _m_ } or if told { _h_ }; furthermore, the buyer adopts beliefs which are least favorable to the seller: if told { _l,m_ } or  { _l,h_ } or { _l,m,h_ } she will believe _l_ with probability one and buy one unit, if told { _m,h_ } she will believe _m_ with probability one and buy two units. All these beliefs are admissible because they concern information sets that are not reached in equilibrium and therefore Bayesian updating does not apply. 

527 

GAME THEORY – Giacomo Bonanno 

On the other hand, as shown in Exercise 14.4, if the buyer is naïve then there is an equilibrium where the seller chooses to make vague claims. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 14.E.1 of Appendix 14.E at the end of this chapter. 

## **14.2 Multi-sided incomplete information** 

The case of situations of multi-sided incomplete information involving dynamic games is conceptually the same as the case of multi-sided situations of incomplete information involving static games. In this section we shall go through one example. 

Consider the following situation of two-sided incomplete information. A seller (player _S_ ) owns an item that a buyer (player _B_ ) would like to purchase. The seller’s reservation price is _s_ (that is, she is willing to sell if and only if the price paid by the buyer is at least _s_ ) and the buyer’s reservation price is _b_ (that is, he is willing to buy if and only if the price is less than or equal to _b_ ). It is common knowledge between the two that (1) both _b_ and _s_ belong to the set {1,2,…, _n_ }, (2) the buyer knows the value of _b_ and the seller knows the value of _s_ , (3) both the buyer and the seller attach equal probability to all the possibilities among which they are uncertain. 

Buyer and Seller play the following game. First the buyer makes an offer of a price _p_ ∈{1,..., _n_ } to the seller. If _p_ = _n_ the game ends and the object is exchanged for $ _p_ . If _p_ < _n_ then the seller either accepts (in which case the game ends and the object is exchanged for $ _p_ ) or makes a counter-offer of _p_ ′ > _p_ , in which case either the buyer accepts (and the game ends and the object is ′ exchanged for $ _p_ ) or the buyer rejects, in which case the game ends without an exchange. Payoffs are as follows: 

**==> picture [235 x 33] intentionally omitted <==**

528 

GAME THEORY – Giacomo Bonanno 

**==> picture [355 x 52] intentionally omitted <==**

where ε > 0 is a measure of the buyer’s “hurt feelings” for seeing his initial offer rejected.  These are von Neumann-Morgenstern payoffs. 

Let us start by focusing on the case _n_ = 2. First we represent the situation described above by means of an interactive knowledge-belief structure. A possible state can be written as a pair ( _b_ , _s_ ) , where _b_ is the reservation price of the buyer and _s_ that of the seller. Thus when _n_ = 2 the possible states are (1,1), (1,2), (2,1) and (2,2). Figure 14.16 below represents this two-sided situation of incomplete information. 

**==> picture [185 x 236] intentionally omitted <==**

**----- Start of picture text -----**<br>
(1,1)               (1,2)<br>1 1<br>2 2<br>BUYER:<br>(2,1)               (2,2)<br>1 1<br>2 2<br>(1,1)               (1,2)<br>1 1<br>2 2<br>SELLER:<br>(2,1)               (2,2)<br>1 1<br>2 2<br>**----- End of picture text -----**<br>


**Figure 14.16** 

Next we apply the Harsanyi transformation to the situation illustrated in Figure 14.16. For each state there is a corresponding extensive-form game. The four possible games are shown in Figure 14.17 below (the top number is the Buyer’s payoff and the bottom number the Seller’s payoff). 

529 

## GAME THEORY – Giacomo Bonanno 

**==> picture [408 x 530] intentionally omitted <==**

**----- Start of picture text -----**<br>
State (1,1)  :  State (1,2)  :<br>p  = 2 p  = 2<br>Buyer −1 Buyer −1<br>1 0<br>p  = 1 p  = 1<br>Yes Yes<br>Seller 0 Seller 0<br>0 −1<br>p ′ = 2 p ′ = 2<br>No No<br>Buyer 0 Buyer 0<br>0 0<br>Yes Yes<br>−1−ε −1−ε<br>1 0<br>State (2,1)  :  State (2,2)  :<br>p  = 2 p  = 2<br>Buyer 0 Buyer 0<br>1 0<br>p  = 1 p  = 1<br>Yes Yes<br>Seller 1 Seller 1<br>0 −1<br>p ′ = 2 p ′ = 2<br>No No<br>Buyer 0 Buyer 0<br>0 0<br>Yes Yes<br>−ε −ε<br>1 0<br>**----- End of picture text -----**<br>


**Figure 14.17** 

530 

## GAME THEORY – Giacomo Bonanno 

The extensive-form game that results from applying the Harsanyi transformation to the situation illustrated in Figure 14.16 is shown in Figure 14.18 below. 

**==> picture [409 x 318] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>(1,1) (2,2)<br>1/4 1/4<br>(1,2) (2,1)<br>1/4 1/4<br>BUYER BUYER<br>p=2<br>p=2<br>p=2 p=2<br>p=1 p=1 p=1 p=1<br>−1 0 0<br>−1 0 1 0<br>1<br>SELLER<br>Yes Yes<br>p'=2<br>p'=2<br>0<br>1<br>−1<br>−1<br>SELLER<br>Yes Yes<br>p'=2<br>p'=2<br>1<br>0 0<br>0 BUYER BUYER<br>Yes No Yes No Yes No Yes No<br>−1−ε 0 −1−ε 0 −ε 0 −ε 0<br>1 0 0 0 1 0 0 0<br>**----- End of picture text -----**<br>


**Figure 14.18** 

Let us find all the pure-strategy weak sequential equilibria of the game of Figure 14.18. First of all, note that at the bottom information sets of the Buyer, “Yes” is strictly dominated by “No” and thus a weak sequential equilibrium  must select “No”. Hence the game simplifies to the one shown in Figure 14.19 below. 

531 

GAME THEORY – Giacomo Bonanno 

**==> picture [360 x 238] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>(1,1) (2,2)<br>1/4 1/4<br>(1,2) (2,1)<br>1/4 1/4<br>BUYER BUYER<br>p=2<br>p=2<br>p=2 p=2<br>p=1 p=1 p=1 p=1<br>−1 0 0<br>−1 0 1 0<br>1<br>SELLER<br>Yes p'=2 Yes<br>p'=2<br>0<br>1<br>−1<br>−1<br>SELLER<br>Yes Yes<br>p'=2<br>p'=2<br>1<br>0 0<br>0<br>0 0 0 0<br>0 0 0 0<br>**----- End of picture text -----**<br>


**Figure 14.19** 

In the game of Figure 14.19, at the middle information of the Seller, making a counteroffer of _p_ ′ = 2 strictly dominates “Yes”. Thus the game can be further simplified as shown in Figure 14.20. 

**==> picture [361 x 200] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>(1,1) (2,2)<br>1/4 1/4<br>(1,2) (2,1)<br>1/4 1/4<br>BUYER BUYER<br>p=2<br>p=2<br>p=2 p=2<br>p=1 p=1 p=1 p=1<br>−1 0 0<br>−1 0 1 0<br>1<br>0 0<br>0 0<br>SELLER<br>Yes p'=2 Yes p'=2<br>0 0 1 0<br>0 0 0 0<br>**----- End of picture text -----**<br>


**Figure 14.20** 

In the game of Figure 14.20 at the left information set of the Buyer _p_ = 1 strictly dominates _p_ = 2. At the right information set the Buyer’s beliefs must 

532 

GAME THEORY – Giacomo Bonanno 

be 1 2[ on each node so that if the Seller’s strategy is to say Yes, then ] _[p]_[ = 1 is the ] only sequentially rational choice there, otherwise both _p_ = 1 and _p_ = 2 are sequentially rational. Thus the pure-strategy weak sequential equilibria of the reduced game shown in Figure 14.20 are as follows: 

- (1) (( _p_ = 1, _p_ = 1), _Yes_ ) with beliefs given by  probability ½  on each node at every information set. 

- ′ 

- (2) (( _p_ = 1, _p_ = 1), _p_ = 2) with beliefs given by  probability ½  on each node at every information set. 

- ′ 

- (3) (( _p_ = 1, _p_ = 2), _p_ = 2) with beliefs given by ( _i_ )  probability ½  on each node at both information sets of the Buyer and ( _ii_ ) probability 1 on the left node at the information set of the Seller. 

These equilibria can be extended to the original game of Figure 14.18 as follows: 

- ′ 

- (1) (( _p_ = 1, _p_ = 1, _No_ , _No_ ),( _p_ = 2, _Yes_ )) with beliefs given by ( _i_ )  probability ½  on each node at both information sets of the Buyer at the top and at both information sets of the Seller and ( _ii_ ) probability 1 on right node at both information sets of Buyer at the bottom. The corresponding payoffs are: ¼  for the Buyer and 0 for the Seller. 

- ′ ′ 

- (2) (( _p_ = 1, _p_ = 1, _No_ , _No_ ) ,( _p_ = 2, _p_ = 2)) with beliefs given by probability ½  on each node at every information set. The corresponding payoffs are 0 for both Buyer and Seller. 

- ′ ′ 

- (3) (( _p_ = 1, _p_ = 2, _No_ , _No_ ),( _p_ = 2, _p_ = 2)) with beliefs given by ( _i_ ) probability  ½  on each node at both information sets of the Buyer at the top and at the lower left information set of the Buyer, ( _ii_ ) any beliefs at the lower right information set of the Buyer and ( _iii_ ) probability 1 on the left node at each information set of the Seller. The corresponding payoffs are: 0 for the Buyer and ¼ for the Seller. 

533 

GAME THEORY – Giacomo Bonanno 

Now let us consider the case _n_ = 100. Drawing the interactive knowledge-belief structure and the corresponding extensive-form game (obtained by applying the Harsanyi transformation) is clearly not practical. However, one can still reason about what could be a pure-strategy Bayesian Nash equilibrium of that game. As a matter of fact, there are many Bayesian Nash equilibria. One of them is the following: ( _i_ ) each type of the Buyer offers a price equal to his reservation price, ( _ii_ ) the Seller accepts if, and only if, that price is greater than or equal to her reservation price, (iii) at information sets of the Seller that are not reached the Seller rejects and counteroffers $100, ( _iv_ ) at information sets of the Buyer that are not reached the Buyer says “No”. The reader should convince himself/herself that this is indeed a Nash equilibrium. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 14.E.2 of Appendix 14.E at the end of this chapter. 

534 

GAME THEORY – Giacomo Bonanno 

## **Appendix 14.E: Exercises** 

## **14.E.1. Exercises for Section 14.1: One-sided  incomplete information** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 14.1** .  Consider the following situation of one-sided incomplete information. Players 1 and 2 are playing the extensive-form game shown below (where _z_ 1, _z_ 2 , etc. are outcomes and the question mark stands for either outcome _z_ 5 or outcome _z_ 6 ). The outcome that is behind the question mark is actually outcome _[z]_ 5[ and Player 1 knows this, but Player 2 does not know. ] Player 2 thinks that the outcome behind the question mark is either _z_ 5 or _z_ 6[ and probability 75% to it being ][. ] and assigns probability 25% to it being _[z]_ 5 _[z]_ 6 Player 2 also thinks that whatever the outcome is, Player 1 knows (that is, if it is[, then Player 1 knows that it is ][, and if it is ][ then Player 1 knows that ] _[z]_ 5 _[z]_ 5 _[z]_ 6 it is[). The beliefs of Player 2 are common knowledge between the two ] _[z]_ 6 players. 

**==> picture [140 x 162] intentionally omitted <==**

**----- Start of picture text -----**<br>
A 1<br>[z] 1<br>B C<br>2<br>D E D E<br>[z] 2 [z] 3 [z] 4 ?<br>**----- End of picture text -----**<br>


- **(a)** Represent this situation of incomplete information using an interactive knowledge-belief structure. 

- **(b)** Apply the Harsanyi transformation to transform the situation represented in part (a) into an extensive-form frame. [Don’t worry about payoffs for the moment.] 

From now on assume that the following is common knowledge: (1) both players have von Neumann-Morgenstern preferences, (2) the ranking of Player 

535 

GAME THEORY – Giacomo Bonanno 

1 is  _best_ second _worst_  and he is indifferent between _[z]_ 1[ for sure and the ]  _z_ 4, _z_ 6 _z_ 1 _z_ 2, _z_ 3, _z_ 5  lottery  _z_ 6 _z_ 5  ,  (3) the ranking of player 2 is  _best_ second third _worst_  and      0.5 0.5  _z_ 6 _z_ 4 _z_ 2, _z_ 5 _z_ 1, _z_ 3  she is indifferent between _[z]_ 4[ for sure and the lottery ]  _z_ 6 _z_ 3  and she is also  0.5 0.5 indifferent between _[z]_ 2[ for sure and the lottery ]  _z_ 6 _z_ 3  .  0.25 0.75 

- **(c)** Calculate the von Neumann-Morgenstern normalized utility functions for the two players. 

- **(d)** Is there a weak sequential equilibrium of the game of part (b) where Player 1 always plays _A_ (thus a pooling equilibrium)? Explain your answer. 

- **(e)** Is there a weak sequential equilibrium of the game of part (b) where player 1 always plays _C_ (thus a pooling equilibrium)? Explain your answer. 

- **(f)** Is there a pure-strategy weak sequential equilibrium of the game of part (b) where Player 1 does not always choose the same action (thus a separating equilibrium)? 

**Exercise 14.2** . Show that the assessment highlighted in the following figure, which reproduces Figure 14.10, is a sequential equilibrium as long as _p_ ≥ 13[.] 

**==> picture [310 x 263] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>p 1− p<br>PE -1<br>PE -1<br>I I out<br>out<br>share [p] PE-2 [1 − p] 1     PE-1<br>fight 1     PE-2<br>[0] PE-2 [1] in out in 10    I<br>out out<br>in 1<br>1 1 fight 1<br>1.5 1.5 0 10 1.5<br>1.5 1 1 7 6.5<br>0 6.5 6.5<br>3.5 1.5<br>1.5<br>3<br>[1] PE -2 [0]<br>in out in out<br>0 0 0 0<br>0 1 1.5 1<br>4 7 1.5 5<br>in<br>share<br>incumbent<br>fanatic incumbent<br>rational<br>in<br>in<br>out<br>**----- End of picture text -----**<br>


536 

GAME THEORY – Giacomo Bonanno 

**Exercise 14.3** . **(a)** For the case where _p_ ≤ 13 , find a pure-strategy weak sequential equilibrium of the game shown in Exercise 14.1 (which reproduces Figure 14.10) where PE-1 stays out but PE-2 enters; furthermore, the Incumbent would fight PE-1 if she entered. Prove that what you propose is a weak sequential equilibrium. 

**(b)** Either prove that the weak sequential equilibrium of part (a) is a sequential equilibrium or prove that it is not a sequential equilibrium. 

**Exercise 14.4** . Show that in the “truth-in-advertising” game of Figure 14.15 there is a weak sequential equilibrium  where the seller makes vague claims (that is, does not reveal the whole truth). 

**Exercise 14.5** . Consider a simpler version of the “truth-in-advertising” game, where there are only two quality levels: _L_ and _H_ . The payoffs are as follows: 

- If the quality is _L_ and the buyer buys one unit, the seller’s payoff is 9 and the buyer’s payoff is 1, 

- If the quality is _L_ and the buyer buys two units, the seller’s payoff is 18 and the buyer’s payoff is 0, 

- If the quality is _H_ and the buyer buys one unit, the seller’s payoff is 6 and the buyer’s payoff is 2, 

- If the quality is _H_ and the buyer buys two units, the seller’s payoff is 12 and the buyer’s payoff is 3, 

Let the buyer’s initial beliefs be as follows: the good is of quality _L_ with probability _p_ ∈ (0,1) (and of quality _H_ with probability 1 − _p_ ). 

- **(a)** Draw the extensive-form game that results from applying the Harsanyi transformation to this one-sided situation of incomplete information. 

- **(b)** Find the pure-strategy subgame-perfect equilibria of the game of part (a) for every possible value of _p_ ∈ (0,1) . 

537 

GAME THEORY – Giacomo Bonanno 

## **14.E.2. Exercises for Section 14.2: Multi-sided incomplete information.** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 14.6** . Consider the following situation of two-sided incomplete information. Players 1 and 2 are having dinner with friends and during dinner Player 2 insinuates that Player 1 is guilty of unethical behavior. Player 1 can either demand an apology ( _D_ ) or ignore ( _I_ ) Player 2’s remark; if Player 1 demands an apology, then Player 2 can either apologize ( _A_ ) or refuse to apologize ( _not-A_ ); if Player 2 refuses to apologize, Player 1 can either concede ( _C_ ) or start a fight ( _F_ ). Thus the extensive form is as follows (where _z_ 1,..., _z_ 4 are the possible outcomes): 

**==> picture [214 x 206] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>I D 2<br>A<br>[z] 3<br>[z] 1<br>not A<br>1<br>C F<br>[z] 2 [z] 4<br>**----- End of picture text -----**<br>


I= ignore,   D = demand apology A = apologize, not A = not apologize C = concede, F = fight 

Let _Ui_ be the von Neumann-Morgenstern utility function of Player _i_ ( _i_ = 1,2). The following is common knowledge between Players 1 and 2: 

_U_ 1( _z_ 1) = 4, _U_ 1( _z_ 2 ) = 2, _U_ 1( _z_ 3 ) = 6 

**==> picture [231 x 12] intentionally omitted <==**

538 

## GAME THEORY – Giacomo Bonanno 

The only uncertainty concerns the value of _U_ 1( _z_ 4 ) . As a matter of fact, _U_ 1( _z_ 4 ) = 0 ; Player 1 knows this, but Player 2 does not. It is common knowledge between Players 1 and 2 that Player 2 thinks that either _U_ 1( _z_ 4 ) = 0 or _U_ 1( _z_ 4 ) = 3 . Furthermore, as a matter of fact, Player 2 assigns probability 14 to _U_ 1( _z_ 4 ) = 0 and probability 34[ to ] _U_ 1( _z_ 4 ) = 3 ; Player 1 is uncertain as to  _U_ 1( _z_ 4 ) = 0 _U_ 1( _z_ 4 ) = 3  _U_ 1( _z_ 4 ) = 0  whether Player 2’s beliefs are  14 43  or  1  and he attaches probability 12[ to each.  ] 

- **(a)** Construct a three-state interactive knowledge-belief structure that captures all of the above. 

- **(b)** Draw the extensive-form game that results from applying the Harsanyi transformation to the situation of part (a). 

- **(c)** Find the pure-strategy weak sequential equilibria of the game of part (b). 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

## **Exercise 14.7** : **Challenging Question** . 

There are two parties to a potential lawsuit: the owner of a chemical plant and a supplier of safety equipment. The chemical plant owner, from now on called the _plaintiff_ , alleges that the supplier, from now on called the _defendant,_ was negligent in providing the safety equipment. The defendant knows whether or not he was negligent, while the plaintiff does not know; the plaintiff believes that there was negligence with probability _q_ . These beliefs are common knowledge between the parties. The plaintiff has to decide whether or not to sue. If she does not sue then nothing happens and both parties get a payoff of 0. If the plaintiff sues then the defendant can either offer an out-of-court settlement of $ _S_ or resist. If the defendant offers a settlement, the plaintiff can either accept (in which case her payoff is _S_ and the defendant’s payoff is – _S_ ) or go to trial. If the defendant resists then the plaintiff can either drop the case (in which case both parties get a payoff of 0) or go to trial. If the case goes to trial then legal costs are created in the amount of $ _P_ for the plaintiff and $ _D_ for the defendant. Furthermore (if the case goes to trial), the judge is able to determine if there was negligence and, if there was, requires the defendant to pay $ _W_ to the plaintiff (and each party has to pay its own legal costs), while if there was 

539 

## GAME THEORY – Giacomo Bonanno 

no negligence the judge will drop the case without imposing any payments to either party (but each party still has to pay its own legal costs). It is common knowledge that each party is “selfish and greedy” (that is, only cares about its own wealth and prefers more money to less) and is risk neutral. 

Assume the following about the parameters: 

0 < _q_ < 1,    0 < _D_ < S,    0 < _P_ <  S < _W_ − _P_ . 

- **(a)** Represent this situation of incomplete information by means of an interactive knowledge-belief structure (the only two players are the plaintiff and the defendant). 

- **(b)** Apply the Harsanyi transformation to represent the situation in part (a) as an extensive-form game.  [Don’t forget to subtract the legal expenses from each party’s payoff if the case goes to trial.] 

- **(c)** Write down all the strategies of the plaintiff. 

- **(d)** Prove that there is no pure-strategy weak sequential equilibrium which (1) is a separating equilibrium and (2) involves suing. 

- **(e)** For what values of the parameters ( _q, S, P, W, D_ ) are there pure-strategy weak sequential equilibria which (1) are pooling equilibria and (2) involve suing? Consider all types of pooling equilibria and prove your claim. 

- **(f)** For the case where _q_ = 121[,] _P_ = 70, _S_ = 80, _W_ = 100 find all the pure-strategy weak sequential equilibria which (1) are pooling equilibria and (2) involve suing. [Note that here we have dropped the assumption that S < _W_ − _P_ .] 

540 

GAME THEORY – Giacomo Bonanno 

## **Appendix 14.S: Solutions to exercises** 

**Exercise 14.1** . **(a)** Let G1 be the game with outcome _[z]_ 5[ and G] 2[ the game with ] outcome _[z]_ 6[. Then the structure is as follows, with ] _q_ = 14 . The true state is _a_ . 

**==> picture [171 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
G G<br>1 2<br>**----- End of picture text -----**<br>


1: 

2: 

**==> picture [143 x 47] intentionally omitted <==**

**----- Start of picture text -----**<br>
q (1− q )<br>**----- End of picture text -----**<br>


**==> picture [159 x 19] intentionally omitted <==**

**----- Start of picture text -----**<br>
α<br>β<br>**----- End of picture text -----**<br>


## **(b)** The extensive form is as follows: 

**==> picture [376 x 237] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>α β<br>1 1 3 1<br>A 4 4 A<br>[z] 1 [z] 1<br>B C B C<br>x y 2 w z<br>D E D E D E D E<br>[z] 2 [z] 3 [z] 4 [z] 5 [z] 2 [z] 3 [z] 4 [z] 6<br>**----- End of picture text -----**<br>


541 

GAME THEORY – Giacomo Bonanno 

**==> picture [227 x 52] intentionally omitted <==**

Adding these payoffs to the extensive form we obtain the following game: 

**==> picture [393 x 248] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>α β<br>1 1 3 1<br>A 4 4 A<br>0.5 [z] 1 [z] 1 0.5<br>0 B C B C 0<br>x y 2 w z<br>D E D E D E D E<br>[z] 2 [z] 3 [z] 4 [z] 5 [z] 2 [z] 3 [z] 4 [z] 6<br>0 0 1 0 0 0 1 1<br>0.25 0 0.5 0.25 0.25 0 0.5 1<br>**----- End of picture text -----**<br>


**(d)** No, because at the right node of Player 1, _C_ gives a payoff of 1 no matter what Player 2 does and thus Player 1 would choose _C_ rather than _A_ (which only gives him a payoff of 0.5). 

**(e)** If Player 1 always plays _C_ (that is, his strategy is _CC_ ), then − by Bayesian − 1 3 updating Player 2 should assign probability 4[ to node ] _[y]_[ and probability ] 4[ to ] node _z_ , in which case _D_ gives her a payoff of 0.5 while _E_ gives her a payoff of 14 (0.25) + 43 (1) = 0.8125 ; hence she must choose _E_ . But then at his left node Player 1 with _C_ gets 0 while with _A_ he gets 0.5. Hence choosing _C_ at the left node is not sequentially rational. **(e)** Yes, the following is a weak sequential equilibrium: σ = ( _AC_ , _E_ ) with  _x y w z_  beliefs µ =   . It is straightforward to verify that sequential  0 0 0 1  rationality and Bayesian updating are satisfied. 

542 

GAME THEORY – Giacomo Bonanno 

**Exercise 14.2** .  Sequential rationality was verified in Section 14.1. Thus we only need to show that the highlighted pure-strategy profile together with the  _s t u v x w_  following system of beliefs µ =  _p_ 1− _p_ 0 1 1 0  (for the names of the nodes refer to the following figure) constitutes a consistent assessment (Definition 11.1, Chapter 11). Let σ _n n_ =1,2,... be the sequence of completely mixed strategies shown in the following figure. 

**==> picture [413 x 340] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>p 1− p<br>1 n PE -1 n [1] 2 PE-1<br>I 1− 1 n 1 n I out 1− n [1] 2 1− 1 n<br>out<br>n [1] 3 s PE -2 t 1     PE-1<br>fight 1     PE-2<br>1− n [1] 3 u PE -2 v in out1− 1 n in 10    I<br>1− 1 n out1 n in out1 n 1 n 1 11 1fight− 1 n 1 n 1<br>1.51 1− 1 n 1.51 0 7 10 1.5<br>1.5 6.5<br>6.5 6.5<br>0<br>3.5<br>1.5<br>1.5<br>3<br>x PE-2 w<br>in 1 n out 1− 1 n in 1 n out1− 1 n<br>0 0 0 0<br>0 1 1.5 1<br>4 7 1.5 5<br>share in<br>incumbent<br>fanatic<br>incumbent<br>rational<br>in<br>in<br>out<br>share<br>**----- End of picture text -----**<br>


It is clear that limσ _n_ = σ . Let us calculate the system of beliefs µ _n_ obtained _n_ →∞ from σ _n_ by using Bayesian updating: µ _n_ ( _s_ ) = _p_ (1− _n_ 1 ) _p_ +((11−− 1 _np_ ))(1− _n_ 12 ) and 

543 

GAME THEORY – Giacomo Bonanno 

**==> picture [400 x 161] intentionally omitted <==**

**Exercise 14.3** . **(a)** Consider the following pure-strategy profile, call it σ, which is highlighted in dark pink in the figure below: 

(1) PE-1’s strategy is “out” at both nodes, 

(2) PE-2’s strategy is “in” at the top information set (after having observed that PE-1 stayed out), “in” at the middle information set (after having observed that PE-1’s entry was followed by the Incumbent sharing the market with PE-1) and “out” at the bottom information set (after having observed that PE-1’s entry was followed by the Incumbent fighting against PE-1), 

(3) the Incumbent’s strategy is to fight entry of PE-1 in any case (that is, whether the Incumbent himself is hotheaded or rational). 

We want to show that σ, together with the system of beliefs µ shown in the Figure below (where at her top information PE-2 assigns probability _p_ to the Incumbent being hotheaded, at her middle information set she assigns probability 1 to the Incumbent being rational and at her bottom information set she assigns probability 1 to the Incumbent being hotheaded) constitutes a weak sequential equilibrium for any value of _p_ ≤ 13 . Bayesian updating is satisfied at PE-2’s top information set (the only non-singleton information set reached by σ), and at the other two information sets of PE-2 any beliefs are allowed by the notion of weak sequential equilibrium. Sequential rationality also holds: 

- For PE-1, at the left node “in” yields 0 and “out” yields 1, so that “out” is sequentially rational; the same is true at the right node. 

- For the Incumbent, at the left node “fight” yields 7 and “share” yields 3.5, so that “fight” is sequentially rational; at the right node “fight” yields 5 and “share” yields 3, so that “fight” is sequentially rational. 

544 

GAME THEORY – Giacomo Bonanno 

- For PE-2, at the top information set “in” yields an expected payoff of _p_ (0) + (1− _p_ )(1.5) = (1− _p_ )(1.5) and “out” yields 1, so that “in” is 

- sequentially rational as long as _p_ ≤ 13 ; at the middle information set  “in” yields 1.5 and “out” yields 1, so that “in” is sequentially rational; at the bottom information set “in” yields 0 and “out” yields 1, so that “out” is sequentially rational. 

**==> picture [395 x 325] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>p 1− p<br>I 1 n PE-1 1− 1 n 1 n I n [1] 2 out PE-1 1− n [1] 2 1− 1 n<br>out<br>n [1] 3 s [ p ] PE-2 [1 − p ] t 1     PE-1<br>fight 1     PE-2<br>PE-2 v out<br>1− n [1] 3 [0] u [1] in 1− 1 n in 10    I<br>1− 1 n out1 n in out1 n 1 n 1 11 1fight− 1 n 1 n 1<br>1.51 1− 1 n 1.51 0 7 10 1.5<br>1.5 6.5<br>6.5 6.5<br>0<br>3.5<br>1.5<br>1.5<br>3<br>x [1] PE-2 [0] w<br>in 1 n out 1− 1 n in 1 n out1− 1 n<br>0 0 0 0<br>0 1 1.5 1<br>4 7 1.5 5<br>share in<br>incumbent<br>fanatic<br>incumbent<br>rational<br>in<br>in<br>out<br>share<br>**----- End of picture text -----**<br>


- **(b)** The assessment described in part (a) is in fact a sequential equilibrium. This can be shown using the sequence of completely mixed strategies marked in the figure above, which coincides with the sequences of mixed strategies considered in Exercise 14.2; thus the calculations to show consistency are identical to the ones carried out in Exercise 14.2. 

545 

GAME THEORY – Giacomo Bonanno 

**Exercise 14.4** .  The game under consideration is the following (which reproduces Figure 14.15): 

**==> picture [356 x 263] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>l (1/3) h<br>SELLER (1/3)<br>(1/3) m SELLER<br>SELLER<br>{l,m,h}<br>{l} {l,h} {m} {l,m,h} {l,h} {l,m,h}<br>{l,m} {l,m} {h}<br>B BUYER<br>B<br>1 2 1 2 1 2 {m,h} {m,h}<br>1 2<br>BUYER<br>91 180 91 180 1 2 B 1 2 5 10<br>1 2 6 12 3 6<br>2 3<br>9 18 5 10<br>1 0 6 12 3 6<br>2 3<br>BUYER<br>1<br>1 2 1 2<br>2 6 12<br>2 3<br>9 18 BUYER 5 10<br>1 0 1 2 1 2 3 6<br>6 12 5 10<br>2 3 3 6<br>**----- End of picture text -----**<br>


Let the buyer be naïve, in the sense that at every unreached information set she assigns equal probability to each node; furthermore, let the buyer’s strategy be as follows:  if told { _l_ } buy one unit, in every other case buy two units. Let the seller’s strategy be as follows: if Nature chooses _l_ or _m_ claim { _l,m_ } and if Nature chooses _h_ then claim { _h_ }. Let us verify that this assessment constitutes a weak sequential equilibrium. The only non-singleton information set that is reached by the strategy profile is the top information set (where the buyer hears the claim { _l,m_ }) and Bayesian updating requires the buyer to assign equal probability to each node. Every other non-singleton information set is not reached and thus the notion of weak sequential equilibrium  allows any beliefs: in particular beliefs that assign probability 12[ to each node. Now we check ] 

sequential rationality. Let us start with the buyer. At the singleton node following claim { _l_ }, buying one unit is optimal and at the singleton nodes following claims { _m_ } and { _h_ } buying two units is optimal. At the top information set (after the claim { _l,m_ }) choosing one unit gives an expected payoff of 12 (1) + 12 (2) = 1.5 and choosing two units yields 12 (0) + 12 (3) = 1.5 , thus buying two units is sequentially rational. At the information set following claim { _l,h_ } choosing one unit gives an expected payoff of 12 (1) + 12 (3) = 2 while 

546 

GAME THEORY – Giacomo Bonanno 

choosing two units yields 12 (0) + 12 (6) = 3 , thus buying two units is sequentially rational. At the information set following claim { _l,m,h_ } choosing one unit gives an expected payoff of 13 (1) + 13 (2) + 13 (3) = 2 while choosing two units yields 13 (0) + 13 (3) + 13 (6) = 3 , thus buying two units is sequentially rational. Finally, at the information set following claim { _m,h_ } choosing one unit gives an expected payoff of 12 (2) + 12 (3) = 2.5 while choosing two units yields 12 (3) + 12 (6) = 4.5 , thus buying two units is sequentially rational. Now let us check sequential rationality for the seller’s strategy. At the left node (after Nature chooses _l_ ) claiming { _l_ } yields a payoff of 9, while every other claim yields a payoff of 18. Thus { _l,m_ } is sequentially rational. At the other two nodes, the seller is indifferent among all the claims, because they yield the same payoff (12 at the node after Nature chooses _m_ and 10 at the node after Nature chooses _h_ ) thus the postulated choices are sequentially rational. 

**Exercise 14.5** . **(a)** The extensive form is as follows: 

NATURE 

**==> picture [368 x 190] intentionally omitted <==**

**----- Start of picture text -----**<br>
L<br>H<br>SELLER<br>Probability p p Probability 11− p −p SELLER<br>{L} {H}<br>{L,H} {L,H}<br>B<br>B<br>BUYER<br>1 2<br>1 2 1 2 1 2<br>6 12<br>2 3<br>9 18 9 18<br>1 0 1 0<br>6 12<br>2 3<br>**----- End of picture text -----**<br>


- **(b)** At any subgame-perfect equilibrium,  the buyer buys one unit at the singleton information set on the left and two units at the singleton information set on the right. Thus we can simplify the game by replacing the buyer’s node on the left with the payoff vector (9,1) and the buyer’s node on the right with the payoff vector (12,3). The strategic form corresponding to the simplified game is as follows (the buyer’s strategy refers to the buyer’s only information set that has remained, where he is told _LH_ ): 

547 

GAME THEORY – Giacomo Bonanno 

|_L, LH_<br>**Seller**<br>_L, H_<br>_LH, LH_<br>_LH,H_|**Buyer**<br>Buy1 unit<br>Buy2 units|**Buyer**<br>Buy1 unit<br>Buy2 units|
|---|---|---|
||9p+ 6(1−p),<br>p+ 2(1−p)|18p+ 12(1−p), 3(1−p)|
||9p+ 12(1−p),<br>p+ 3(1−p)|9p+ 12(1−p),<br>p+ 3(1−p)|
||9p+ 6(1−p),<br>p+ 2(1-p)|18p+ 12(1-p),<br>3(1−p)|
||9p+ 12(1-p),<br>p+ 3(1-p)|18p+ 12(1-p),<br>3(1−p)|



simplifying: 

|_L, LH_<br>**Seller**<br>_L, H_<br>_LH, LH_<br>_LH,H_|Buy1 unit<br>Buy2 units|Buy1 unit<br>Buy2 units|
|---|---|---|
||6 + 3p,<br>2−p<br>|12 + 6p,<br>3−3p<br>|
||12−3p,<br>3−2p|12−3p,<br>3−2p|
||6 + 3p,<br>2− p|12 + 6p,<br>3−3p|
||12−3p,<br>3−2p|12 + 6p,<br>3−3p|



Since _p_ < 1,  12−3 _p_ > 6 + 3 _p_ .  Thus (( _LH,H_ ),1) and (( _L,H_ ),1) are always Nash 1 equilibria for every value or _p_ . Note that 2− _p_ > 3− 3 _p_ if and only if _p_ > 2 ; thus if _p_ > 12 then there are no other pure-strategy Nash equilibria. On the other hand, if _p_ ≤ 12 then the following are also Nash equilibria: (( _L,LH_ ),2) and (( _LH,LH_ ),2). To sum up, the pure-strategy Nash equilibria of this normal form, _which correspond to the pure-strategy subgame-perfect equilibria of the reduced extensive form,_ are as follows: 

- If _p_ > 12 ,  (( _LH,H_ ),1) and (( _L,H_ ),1); 

- If _p_ ≤ 12 , (( _LH,H_ ),1), (( _L,H_ ),1), (( _L,LH_ ),2) and (( _LH,LH_ ),2). 

548 

GAME THEORY – Giacomo Bonanno 

**Exercise 14.6** . **(a)** Let _G_ 1 and _G_ 2 be the following perfect-information games (whose backward induction solution has been highlighted in dark pink): 

**==> picture [370 x 241] intentionally omitted <==**

**----- Start of picture text -----**<br>
1 1<br>D D<br>I 2 A I 2 A<br>6 6<br>2 2<br>not A not A<br>4 4<br>6 1 6 1<br>C F C F<br>2 0 2 3<br>8 0 8 0<br>Game G Game G<br>1 2<br>**----- End of picture text -----**<br>


The interactive knowledge-belief structure is as follows: 

**==> picture [313 x 267] intentionally omitted <==**

**----- Start of picture text -----**<br>
game game game<br>G G G<br>1 2 1<br>1 1<br>1: α  2                     β                        γ 2<br>1 3<br>2: α  4 4  β                        γ<br>true<br>state<br>**----- End of picture text -----**<br>


549 

GAME THEORY – Giacomo Bonanno 

**==> picture [400 x 498] intentionally omitted <==**

**----- Start of picture text -----**<br>
α β γ <br>(b)  The common prior is given by   1 3 1  . The Harsanyi transformation<br> 5 5 5 <br>yields the following game:<br>Nature<br>α γ<br>15 β 3 15<br>5<br>I I<br>4 u 1 v 4<br>6 D D 6<br>1 I<br>4<br>D 6<br>2<br>A x 2 y A 6 A<br>n-A 2<br>n-A n-A<br>6 6<br>1<br>2 2<br>C F<br>2 3<br>A<br>8 0<br>1<br>C F C F<br>2 0 2 0<br>8 0 8 0<br>**----- End of picture text -----**<br>


**(c)** At the bottom information set of Player 1, _C_ strictly dominates _F_ and thus we can replace the two nodes in that information set with the payoff vector (2,8). At the bottom singleton node of Player 1, _F_ strictly dominates _C_ and thus we can replace that node with the payoff vector (3,0). Thus, by appealing to sequential rationality, the game can be reduced to the following: 

550 

## GAME THEORY – Giacomo Bonanno 

**==> picture [352 x 590] intentionally omitted <==**

**----- Start of picture text -----**<br>
Nature<br>α γ<br>15 β 3 15<br>5<br>I I<br>4 u 1 v 4<br>6 D D 6<br>1 I<br>4<br>D 6<br>2<br>A x 2 y A 6 A<br>2<br>n-A n-A n-A<br>6 6<br>2 2<br>3<br>0<br>2 2<br>8 8<br>Now at the bottom-right node of Player 2,  n-A  strictly dominates  A<br>we can replace that node with the payoff vector (2,8) and further simplify the<br>Nature<br>α γ<br>15 β 3 15<br>5<br>I I<br>4 u 1 v 4<br>6 D D 6<br>1 I<br>4<br>D 6<br>x 2 y 6<br>A A<br>n-A n-A 2 2<br>6 8<br>2<br>3<br>0<br>2<br>8<br>**----- End of picture text -----**<br>


Now at the bottom-right node of Player 2, _n-A_ strictly dominates _A_ and thus we can replace that node with the payoff vector (2,8) and further simplify the game as follows: 

551 

GAME THEORY – Giacomo Bonanno 

The following are the pure-strategy weak sequential equilibria of the reduced game (which can be extended into weak sequential equilibria of the original game by adding the choices that were selected during the simplification process): 

**==> picture [322 x 87] intentionally omitted <==**

**==> picture [233 x 37] intentionally omitted <==**

**Exercise 14.7 (Challenging Question)** . **(a)** Let _G_ 1 and _G_ 2 be the following games (in _G_ 1 the defendant is negligent and in _G_ 2 he is not): 

**==> picture [394 x 243] intentionally omitted <==**

**----- Start of picture text -----**<br>
GAME  G 1 GAME  G 2<br>(defendant is negligent) (defendant is not negligent)<br>not sue<br>not sue<br>0 PLAINTIFF<br>0 PLAINTIFF<br>0<br>0<br>sue<br>sue<br>DEFENDANT<br>DEFENDANT<br>offer<br>resist offer<br>resist<br>PLAINTIFF<br>PLAINTIFF PLAINTIFF PLAINTIFF<br>drop trial settle trial drop trial settle trial<br>0 W−P S W−P 0 −P S −P<br>0 −W− D −S −W−D 0 −D −S −D<br>**----- End of picture text -----**<br>


Then the situation can be represented as follows (at state α is the defendant is negligent and at state β the defendant is not negligent): 

552 

## GAME THEORY – Giacomo Bonanno 

**==> picture [193 x 128] intentionally omitted <==**

**----- Start of picture text -----**<br>
G G<br>1 2<br>1:<br>−<br>2: q (1 q )<br>α<br>     β<br>**----- End of picture text -----**<br>


## **(b)** The extensive-form game is as follows: 

**==> picture [403 x 348] intentionally omitted <==**

**----- Start of picture text -----**<br>
NATURE<br>negligent not negligent<br>not q 1− q not<br>sue sue<br>PLAINTIFF<br>0 0<br>0 0<br>sue sue<br>DEFENDANT DEFENDANT<br>offer<br>offer<br>resist resist<br>PLAINTIFF<br>settle trial settle trial<br>S W− P S −P<br>−S −W−D −S −D<br>PLAINTIFF<br>drop trial drop trial<br>0 W− P 0 −P<br>0 −W−D 0 −D<br>**----- End of picture text -----**<br>


553 

## GAME THEORY – Giacomo Bonanno 

- **(c)** Plaintiff’s strategies: (1) (sue; if offer settle; if resist drop), (2) (sue; if offer settle; if resist go to trial), (3) (sue; if offer go to trial; if resist drop), (4) (sue; if offer go to trial; if resist go to trial), (5) (not sue; if offer settle; if resist drop), (6) (not sue; if offer settle; if resist go to trial), (7) (not sue; if offer go to trial; if resist drop), (8) (not sue; if offer go to trial; if resist go to trial). 

- **(d)** There are two possibilities for a separating equilibrium: (1) the defendant’s strategy is “resist if negligent and offer if not negligent” and (2) the defendant’s strategy is “offer if negligent and resist if not negligent”. In both cases we assume that the plaintiff’s strategy involves suing with probability 1. 

   - **Consider Case 1 first.** By Bayesian updating, at the bottom information set the plaintiff must attach probability 1 to the negligent type and thus, by sequential rationality, must choose “trial” (because _W_ − _P_ > 0). Similarly, by Bayesian updating, at the middle information set the plaintiff must attach probability 1 to the non-negligent type and thus by sequential rationality must choose “settle”. But then the negligent type of the defendant gets −( _W_ + _D_ ) by resisting and would get − _S_ by offering. Since, by assumption, _S_ < _W_ (< _W_ + _D_ ), the choice of resisting is not sequentially rational. 

   - **Consider now Case 2** . By Bayesian updating, at the bottom information set the plaintiff must attach probability 1 to the non-negligent type and thus by sequential rationality must choose “drop”. But then the negligent type of the defendant gets a negative payoff by offering, while he would get 0 by resisting.  Hence the choice of offering is not sequentially rational. 

- **(e)** There are two candidates for a pure-strategy pooling equilibrium: (1) both types of the defendant choose “offer” and (2) both types of the defendant choose “resist”. 

   - **Consider Case 1 first** (both types of the defendant choose “offer”). In order for “offer” to be sequentially rational for the non-negligent type, it cannot be that the plaintiff’s strategy involves “settle” at the middle information set (the non-negligent type would get either 0 or − _D_ by resisting and both payoffs are greater than − _S_ ) and/or “drop” at the bottom information set. That is, **it must be that the plaintiff chooses “trial” at both information sets.** By Bayesian updating, at the middle information set the plaintiff must − 

   - attach probability _q_ to the negligent type and probability (1 _q_ ) to the nonnegligent type. Hence at the middle information set “trial” is sequentially rational if and only if _qW_ − _P_ ≥ _S_ , that is, _q_ ≥ _SW_ + _P_ . In order for “trial” to be sequentially rational at the bottom information set, the plaintiff must attach 

554 

GAME THEORY – Giacomo Bonanno 

sufficiently high probability (namely _p_ ≥ _WP_ ) to the negligent type. This is allowed by weak sequential equilibrium because the bottom information set is not reached. Finally, in order for “sue” to be sequentially rational it must be that _qW_ − _P_ ≥ 0, that is, _q_ ≥ _WP_ , which is implied by _q_ ≥ _SW_ + _P_ . Thus 

there is a pooling equilibrium with ((sue,trial,trial),(offer,offer) ) _S_ + _P_ if and only if _q_ ≥ . _W_ 

**Now consider Case 2** (both types of the defendant choose “resist”). [Note: since in part (f) the restriction _S_ < _W_ − _P_ does not hold, we will carry out the analysis below at first without imposing the restriction.]  If the plaintiff’s strategy involves “drop” at the bottom information set, then it is indeed sequentially rational for both types of the defendant to choose “resist”. Furthermore, “drop” is sequentially rational in this case if, and only if, _qW_ − _P_ ≤ 0, that is, _q_ ≤ _WP_ . Then “sue” is also sequentially rational, since the Plaintiff’s payoff is 0 no matter whether he sues or does not sue. Thus 

**==> picture [353 x 122] intentionally omitted <==**

Since it is assumed that _W_ > _S_ + _P_ , we can conclude that 

**==> picture [361 x 95] intentionally omitted <==**

555 

GAME THEORY – Giacomo Bonanno 

If, on he other hand, _q_ ≥ _WP_ , then “trial” is sequentially rational at the bottom information set. Then, in order for the non-negligent type of the defendant to choose “resist” it must be that the plaintiff’s strategy involves “trial” also at the middle information set, for which we need him to assign probability _p_ ≥ _SW_ + _P_ to the negligent type (which is possible, since the middle information set is not reached); of course, this requires _W_ ≥ _S_ + _P_ . Thus, 

|((sue,trial,trial),(resist,resist)) is|an equilibrium if and only if|
|---|---|
|_P_<br>_q_<br>_W_<br>≥<br>with|<br>_S_<br>_P_<br>_p_<br>_W_<br>+<br>≥<br>.|



- **(f)** Note that here the restriction _W_ − _P_ > _S_ does **not** hold. In this case, _q_ < _SW_ + _P_ = 80100+70 = 32 and thus, by the previous analysis, there is no pooling equilibrium of type (1), that is, ((sue,trial,trial),(offer,offer)) is not an equilibrium. 

Also, since _S_ + _P_ > _W_ there is no pooling equilibrium of type (2), that is, neither ((sue,trial,trial),(resist,resist)) nor ((sue,trial,drop),(resist,resist)) is an equilibrium. 

However, there is a pooling equilibrium of type (2) with ((sue,settle,drop),(resist,resist)) with any beliefs at the middle information set, since “settle” strictly dominates “trial” there (and, of course, belief 1 _q_ = 12[ on the left node of the bottom information set). ] 

556 

GAME THEORY – Giacomo Bonanno 

**==> picture [120 x 25] intentionally omitted <==**

**----- Start of picture text -----**<br>
Chapter<br>**----- End of picture text -----**<br>


**==> picture [120 x 100] intentionally omitted <==**

**----- Start of picture text -----**<br>
15<br>**----- End of picture text -----**<br>


## Incomplete Information: The Type-Space Approach 

## **15.1 Types of players** 

s noted in Chapter 13, the theory of “games of incomplete information” 7 was pioneered by John Harsanyi (1967-68). Harsanyi’s A approach was developed using a different approach from the one we employed in Chapters 13 and 14, which is based on the interactive knowledgebelief structures introduced in Chapter 8. The interactive knowledge structures of Chapter 8 are in fact a special case of the more general notion of _interactive Kripke structure,_ named after the philosopher and logician Saul Kripke, whose work on this goes back to 1959 and was written while he was still an undergraduate.[8] Although well known among logicians and computer scientists, these structures were not known to game theorists. Perhaps, if Harasnyi had been aware of Kripke’s work he might have developed his theory using those structures. We find the interactive Kripke structures more natural and elegant and thus prefer to explain the “theory of games of incomplete information” using those structures. In this chapter we will explain the “typespace” approach developed by Harsanyi and show that the two approaches are equivalent. We will limit ourselves to situations of incomplete information 

> 7 We use quotation marks because, strictly speaking, there is no such thing as a game of incomplete information. There are _situations_ of incomplete information involving the playing of a game and what Harsanyi did was to suggest a way of transforming such situations into extensive-form games with imperfect information. Once the so-called “Harsanyi transformation” has been applied, the resulting game is a game of _complete_ information. Thus the “theory of games of incomplete information” is a theory on how to represent a situation of incomplete information concerning the playing of a game and how to transform it into a dynamic game with imperfect, but complete, information. 

> 8 Kripke (1959, 1963). For further details the reader is referred to van Ditmarsch et al. (2015). 

557 

GAME THEORY – Giacomo Bonanno 

involving _static_ games. We will begin in the next section with a simpler special case, which is often all that one finds in game-theory textbooks, and then explain the general case in Section 15.3. 

## **15.2 Types that know their own payoffs** 

We take as a starting point the case of incomplete information concerning a 9 strategic-form game-frame _I_ ,( _S_ 1,.., _S n_ ), _O_ , _f_ . In the special case considered in this section, any uncertainty Player _i_ has (if any) concerns either the von Neumann-Morgenstern utility function _U j_ : _O_ → **R** ( _j_ ≠ _i_ ) of another player (or several other players) or the beliefs of the other player(s) (or both). Within the approach of Chapter 13, we would represent such a situation with an 10 interactive knowledge-belief structure, by associating with every state ω  a 11 game based on the given game-frame. Let _U i_ ,ω[:] _O_ → **R** be the utility function of Player _i_ at state ω. The assumption that every player knows her own payoffs is captured by the following restriction: 

**==> picture [223 x 15] intentionally omitted <==**

An example of such a situation of incomplete information is given in Figure 15.1, which reproduces Figure 13.3.12 

9 Recall (Definition 1.1, Chapter 1) that the elements of _I_ ,( _S_ 1,..., _Sn_ ), _O_ , _f_ are as follows: _I_ = {1,…, _n_ } is a set of players, (2) _Si_ is the set of _strategies_ of Player _i_ ∈ _I_ (and _S_ = _S_ 1 ×[...] × _Sn_ is the set of _strategy profiles_ ), _O_ is a set of _outcomes_ and _f_ : _S_ → _O_ is a function that associates with every strategy profile _s_ an outcome _f_ ( _s_ ) ∈ _O_ . 

- 10 Recall that an interactive knowledge-belief structure consists of a set of states Ω _, n_ partitions I1[,...,] I _n_ of Ω and a collection of probability distributions on Ω, one for each information set of each partition, whose support is a subset of that information set. Recall also that, for every state ω∈ Ω, we denote by _[I] i_ ([ω] )[ the information set of Player ] _[i]_[ (that is, the element of the ] partition[I] _i_[) that contains state ][ω][. ] 

- 11 Recall that, given a game-frame _I_ ,( _S_ 1,..., _Sn_ ), _O_ , _f_ , a game based on it is obtained by specifying, for every Player _i_ , a von Neumann-Morgenstern utility function _Ui_ : _O_ → **R** on the set of outcomes. 

- 12 In this case the game-frame is given by: _I_ = {1,2}, _S_ 1 = { _T,B_ }, _S_ 2 = { _L,R_ } (so that _S_ = {( _T,L_ ), ( _T,R_ ), ( _B,L_ ), ( _B,R_ )}), _O_ = { _o_ 1, _o_ 2, _o_ 3, _o_ 4} , _f_ (( _T_ , _L_ )) = _o_ 1, _f_ (( _T_ , _R_ )) = _o_ 2, _f_ (( _B_ , _L_ )) = _o_ 3 , 

558 

GAME THEORY – Giacomo Bonanno 

**==> picture [373 x 286] intentionally omitted <==**

**----- Start of picture text -----**<br>
2 2<br>L R L R<br>T 0 , 3 3 , 9 T 6 , 3 0 , 9<br>1 1<br>B 3 , 3 0 , 0 B 3 , 3 3 , 0<br>1 is of type  a 1 is of type  b<br>α<br>1: β<br>2 1<br>α<br>2: 3 3 β<br>**----- End of picture text -----**<br>


**==> picture [114 x 32] intentionally omitted <==**

**----- Start of picture text -----**<br>
true state<br>**----- End of picture text -----**<br>


**Figure 15.1** 

In the “type-space” approach the situation illustrated in Figure 15.1 would be represented using _types_ of players: each type of  Player _i_ represents a utility function of Player _i_ as well as Player _i_ ’s beliefs about the types of the other players. The formal definition is as follows. 

**==> picture [390 x 55] intentionally omitted <==**

559 

GAME THEORY – Giacomo Bonanno 

**Definition 15.1.** A _static Bayesian game of incomplete information with knowledge of one’s own payoffs_ consists of the following elements: 

- a set _I_ ={1,…, _n_ } of players; 

- for every Player _i_ ∈ _I,_ a set _Si_ of strategies (as usual, we denote by _S_ the set of strategy profiles); 

- for every Player _i_ ∈ _I,_ a set _Ti_ of possible types; we denote by _T_ = _T_ 1 ×[...] × _Tn_ the set of profiles of types and by _T_ − _i_ = _T_ 1 ×...× _Ti_ −1 × _Ti_ +1 ×...× _Tn_ the set of profiles of types for the players other than _i_ ; 

- for every Player _i_ and for every type _ti_ ∈ _Ti_ of Player _i_ ,  a utility (or payoff) function _U i_ , _ti_[:] _S_ → **R** ; 

- for every Player _i_ and for every type _ti_ ∈ _Ti_ of Player _i,_ a probability distribution _Pi_ , _ti_[:] _T_ − _i_ → [0,1] representing the beliefs of type _[t] i_[ about the ] types of the other players. 

The beliefs of all the types are said to be _Harsanyi consistent_ if there exists a _common prior_ , that is, a probability distribution _P_ : _T_ → [0,1] such that, for every Player _i_ and for every type _ti_ ∈ _Ti_ of Player _i_ , _Pi_ , _ti_ coincides with the probability distribution obtained from _P_ by conditioning on the event { _ti_ }, 

**==> picture [350 x 42] intentionally omitted <==**

**==> picture [400 x 160] intentionally omitted <==**

560 

GAME THEORY – Giacomo Bonanno 

**==> picture [400 x 76] intentionally omitted <==**

Before we explain in detail how to transform a “state-space” structure into a “type-space” structure and _vice versa_ , we give one more example in which there is double-sided incomplete information. Consider the situation illustrated in Figure 15.2, which reproduces Figure 13.8. The true state is α. 

**==> picture [355 x 221] intentionally omitted <==**

**----- Start of picture text -----**<br>
2 2 2<br>C D C D C D<br>A 1,3 0,1 A 1,3 0,1 A 1,0 0,2<br>1 1 1<br>B 0,0 3,1 B 0,0 3,1 B 0,0 3,1<br>1/2 1/2<br>1:<br>α β γ<br>2/3 1/3<br>2:<br>**----- End of picture text -----**<br>


**Figure 15.2** 

In this case we have that each player has two types: we can identify a type of a player with a cell of the player’s information partition. Thus we have that 

**==> picture [399 x 110] intentionally omitted <==**

561 

GAME THEORY – Giacomo Bonanno 

**==> picture [400 x 81] intentionally omitted <==**

From the last example it should be clear how to transform a “state-space” model into a “type-space” model. First of all, for every Player _i_ , create one type for every cell of Player _i_ ’s partition, making sure that different cells are associated with different types. In this way we have identified each state with a profile of types. Since there is a probability distribution over each information set of Player _i_ , that probability distribution will give us a probability distribution for the associated type of Player _i_ over some set of type-profiles for the other players. Finally, since our hypothesis (to be relaxed in the next section) is that each player knows her own utility function (that is, the utility function of a player does not vary from state to state within the same information set of that player), with each type _[t] i_[ of Player ] _[i ]_[is associated a ] unique utility function _U i_ , _ti_ . 

Conversely, we can convert a “type-space” structure into a “state-space” structure as follows. Let the set of states be the set _T_ of profile of types. For every Player _i_ and for every two states _t_ , _t_ ′∈ _T_ , let _t_ and _t_ ′ belong to the same information set of Player _i_ (that is, to the same cell of Player _i_ ’s partition) if and ′ ′ only if Player _i_ ’s type is the same in _t_ and _t_ : _t_ ′∈ _Ii_ ( _t_ ) if and only if _ti_ = _ti_ . The beliefs of each type of Player _i_ then yield a probability distribution over the information set of Player _i_ corresponding to that type. An example of this transformation is given in Exercise 15.2. 

This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 15.E.2 of Appendix 15.E at the end of this chapter. 

562 

GAME THEORY – Giacomo Bonanno 

## **15.3 The general case** 

As pointed out in Remark 13.1 (Chapter 13), it may very well be the case that a rational player does not know her own payoffs (for example, because she is uncertain about what outcomes might occur if she chooses a particular action). Uncertainty about a player’s own payoffs is compatible with the player knowing her own preferences (that is, how she ranks the outcomes that she considers possible). Definition 15.1 is not general enough to encompass such possibilities. The following, more general, definition allows the utility function of a player to depend not only on the player’s own type but also on the types of the other players. Definition 15.2 is identical to Definition 15.1 except for the fourth and fifth bulleted items, which have been highlighted in bold red characters, and the additional part in the last bulleted item, which is also highlighted in bold red characters. 

**Definition 15.2.** A _static Bayesian game of incomplete information_ consists of the following elements: 

- a set _I_ ={1,…, _n_ } of players; 

- for every Player _i_ ∈ _I,_ a set _Si_ of strategies (as usual we denote by _S_ the set of strategy profiles); 

- for every Player _i_ ∈ _I,_ a set _Ti_ of possible types; we denote by _T_ = _T_ 1 ×[...] × _Tn_ the set of profiles of types and by _T_ − _i_ = _T_ 1 ×...× _Ti_ −1 × _Ti_ +1 ×...× _Tn_ the set of profiles of types for the players other than _i_ ; 

- **a set** _Y_ ⊆ _T_ **of relevant profiles of types;** 

- **for every Player** _**i**_ **and for every profile of types** _t_ ∈ _Y_ **,  a utility (or payoff) function** _U i_ , _t_[:] _S_ → **R ;** 

- for every Player _i_ and for every type _ti_ ∈ _Ti_ of Player _i,_ a probability distribution _Pi_ , _ti_[:] _T_ − _i_ → [0,1] representing the beliefs of type _[t] i_[ about the ] types of the other players **satisfying the restriction that if** _Pi_ , _ti_[(] _t_ − _i_ ) > 0 **then** ( _ti_ , _t_ − _i_ )[∈] _Y_ **.** 

As in the special case considered in the previous section, also in the general case one can transform a “state-space” structure into a “type-space” structure and _vice versa._ 

563 

GAME THEORY – Giacomo Bonanno 

**==> picture [403 x 441] intentionally omitted <==**

564 

GAME THEORY – Giacomo Bonanno 

**==> picture [395 x 433] intentionally omitted <==**

**----- Start of picture text -----**<br>
Ann Ann<br>a r a r<br>g 1 , 1 −1 , 0 g 1 , −1 −1 , 0<br>Bill Bill<br>ng 0 , 0 0 , 0 ng 0 , 0 0 , 0<br>PL<br>Bill is a friend Bill is an enemy<br>1: α β<br>0 60<br>α p 1 −  p<br>2: β<br>—<br>true state<br>Figure 15.3<br>Conversely, we can convert a “type-space” structure into a “state-space”<br>structure as follows. Let the set of states be the set  Y  of relevant profiles of<br>types. For every Player  i  and for every two states  t , t ′∈ Y , let  t   and  t ′  belong<br>to the same information set of Player  i  (that is, to the same cell of Player  i ’s<br>partition) if and only if Player  i ’s type is the same in   t   and  t ′ :  t ′∈ Ii ( t )  if and<br>′<br>only if  ti = ti . The beliefs of each type of Player  i  then yield a probability<br>distribution over the information set of Player  i  corresponding to that type.<br>An example of this transformation is given in Exercise 15.3.<br>**----- End of picture text -----**<br>


This is a good time to test your understanding of the concepts introduced in this section, by going through the exercises in Section 15.E.3 of Appendix 15.E at the end of this chapter. 

565 

GAME THEORY – Giacomo Bonanno 

## **Appendix 15.E: Exercises** 

## **15.E.2. Exercises for Section 15.2: Types that know their own payoffs** 

The answers to the following exercises are in Appendix S. 

**Exercise 15.1** .  Transform the following situation of incomplete information into a “type-space” structure. 

|α β γ   δ<br>α   β                        γ   δ<br>2:<br>3:<br>1<br>3<br>2<br>3<br>G<br>1<br>game<br>G<br>1<br>game<br>G<br>2<br>game<br>G<br>2<br>game<br>1:<br>α                        β   γ                        δ<br>2<br>3<br>1<br>3<br>7<br>9<br>7<br>9<br>2<br>9<br>2<br>9<br>1<br>2<br>1<br>2<br>**C**<br>**D**<br>**A**<br>**4**<br>**1**<br>**0**<br>**2**<br>**4**<br>**2**<br>**B**<br>**4**<br>**1**<br>**0**<br>**0**<br>**0**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**0**<br>**2**<br>**0**<br>**1**<br>**0**<br>**B**<br>**0**<br>**0**<br>**0**<br>**0**<br>**2**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>1<br>_GAME G_<br>**C**<br>**D**<br>**A**<br>**4**<br>**4**<br>**0**<br>**2**<br>**1**<br>**2**<br>**B**<br>**4**<br>**4**<br>**0**<br>**0**<br>**1**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**1**<br>**2**<br>**0**<br>**0**<br>**0**<br>**B**<br>**0**<br>**2**<br>**0**<br>**0**<br>**0**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>2<br>_GAME G_|α β γ   δ<br>α   β                        γ   δ<br>2:<br>3:<br>1<br>3<br>2<br>3<br>G<br>1<br>game<br>G<br>1<br>game<br>G<br>2<br>game<br>G<br>2<br>game<br>1:<br>α                        β   γ                        δ<br>2<br>3<br>1<br>3<br>7<br>9<br>7<br>9<br>2<br>9<br>2<br>9<br>1<br>2<br>1<br>2<br>**C**<br>**D**<br>**A**<br>**4**<br>**1**<br>**0**<br>**2**<br>**4**<br>**2**<br>**B**<br>**4**<br>**1**<br>**0**<br>**0**<br>**0**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**0**<br>**2**<br>**0**<br>**1**<br>**0**<br>**B**<br>**0**<br>**0**<br>**0**<br>**0**<br>**2**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>1<br>_GAME G_<br>**C**<br>**D**<br>**A**<br>**4**<br>**4**<br>**0**<br>**2**<br>**1**<br>**2**<br>**B**<br>**4**<br>**4**<br>**0**<br>**0**<br>**1**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**1**<br>**2**<br>**0**<br>**0**<br>**0**<br>**B**<br>**0**<br>**2**<br>**0**<br>**0**<br>**0**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>2<br>_GAME G_|α β γ   δ<br>α   β                        γ   δ<br>2:<br>3:<br>1<br>3<br>2<br>3<br>G<br>1<br>game<br>G<br>1<br>game<br>G<br>2<br>game<br>G<br>2<br>game<br>1:<br>α                        β   γ                        δ<br>2<br>3<br>1<br>3<br>7<br>9<br>7<br>9<br>2<br>9<br>2<br>9<br>1<br>2<br>1<br>2<br>**C**<br>**D**<br>**A**<br>**4**<br>**1**<br>**0**<br>**2**<br>**4**<br>**2**<br>**B**<br>**4**<br>**1**<br>**0**<br>**0**<br>**0**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**0**<br>**2**<br>**0**<br>**1**<br>**0**<br>**B**<br>**0**<br>**0**<br>**0**<br>**0**<br>**2**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>1<br>_GAME G_<br>**C**<br>**D**<br>**A**<br>**4**<br>**4**<br>**0**<br>**2**<br>**1**<br>**2**<br>**B**<br>**4**<br>**4**<br>**0**<br>**0**<br>**1**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**1**<br>**2**<br>**0**<br>**0**<br>**0**<br>**B**<br>**0**<br>**2**<br>**0**<br>**0**<br>**0**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>2<br>_GAME G_|α β γ   δ<br>α   β                        γ   δ<br>2:<br>3:<br>1<br>3<br>2<br>3<br>G<br>1<br>game<br>G<br>1<br>game<br>G<br>2<br>game<br>G<br>2<br>game<br>1:<br>α                        β   γ                        δ<br>2<br>3<br>1<br>3<br>7<br>9<br>7<br>9<br>2<br>9<br>2<br>9<br>1<br>2<br>1<br>2<br>**C**<br>**D**<br>**A**<br>**4**<br>**1**<br>**0**<br>**2**<br>**4**<br>**2**<br>**B**<br>**4**<br>**1**<br>**0**<br>**0**<br>**0**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**0**<br>**2**<br>**0**<br>**1**<br>**0**<br>**B**<br>**0**<br>**0**<br>**0**<br>**0**<br>**2**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>1<br>_GAME G_<br>**C**<br>**D**<br>**A**<br>**4**<br>**4**<br>**0**<br>**2**<br>**1**<br>**2**<br>**B**<br>**4**<br>**4**<br>**0**<br>**0**<br>**1**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**1**<br>**2**<br>**0**<br>**0**<br>**0**<br>**B**<br>**0**<br>**2**<br>**0**<br>**0**<br>**0**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>2<br>_GAME G_|α β γ   δ<br>α   β                        γ   δ<br>2:<br>3:<br>1<br>3<br>2<br>3<br>G<br>1<br>game<br>G<br>1<br>game<br>G<br>2<br>game<br>G<br>2<br>game<br>1:<br>α                        β   γ                        δ<br>2<br>3<br>1<br>3<br>7<br>9<br>7<br>9<br>2<br>9<br>2<br>9<br>1<br>2<br>1<br>2<br>**C**<br>**D**<br>**A**<br>**4**<br>**1**<br>**0**<br>**2**<br>**4**<br>**2**<br>**B**<br>**4**<br>**1**<br>**0**<br>**0**<br>**0**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**0**<br>**2**<br>**0**<br>**1**<br>**0**<br>**B**<br>**0**<br>**0**<br>**0**<br>**0**<br>**2**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>1<br>_GAME G_<br>**C**<br>**D**<br>**A**<br>**4**<br>**4**<br>**0**<br>**2**<br>**1**<br>**2**<br>**B**<br>**4**<br>**4**<br>**0**<br>**0**<br>**1**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**1**<br>**2**<br>**0**<br>**0**<br>**0**<br>**B**<br>**0**<br>**2**<br>**0**<br>**0**<br>**0**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>2<br>_GAME G_|α β γ   δ<br>α   β                        γ   δ<br>2:<br>3:<br>1<br>3<br>2<br>3<br>G<br>1<br>game<br>G<br>1<br>game<br>G<br>2<br>game<br>G<br>2<br>game<br>1:<br>α                        β   γ                        δ<br>2<br>3<br>1<br>3<br>7<br>9<br>7<br>9<br>2<br>9<br>2<br>9<br>1<br>2<br>1<br>2<br>**C**<br>**D**<br>**A**<br>**4**<br>**1**<br>**0**<br>**2**<br>**4**<br>**2**<br>**B**<br>**4**<br>**1**<br>**0**<br>**0**<br>**0**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**0**<br>**2**<br>**0**<br>**1**<br>**0**<br>**B**<br>**0**<br>**0**<br>**0**<br>**0**<br>**2**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>1<br>_GAME G_<br>**C**<br>**D**<br>**A**<br>**4**<br>**4**<br>**0**<br>**2**<br>**1**<br>**2**<br>**B**<br>**4**<br>**4**<br>**0**<br>**0**<br>**1**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**1**<br>**2**<br>**0**<br>**0**<br>**0**<br>**B**<br>**0**<br>**2**<br>**0**<br>**0**<br>**0**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>2<br>_GAME G_|α β γ   δ<br>α   β                        γ   δ<br>2:<br>3:<br>1<br>3<br>2<br>3<br>G<br>1<br>game<br>G<br>1<br>game<br>G<br>2<br>game<br>G<br>2<br>game<br>1:<br>α                        β   γ                        δ<br>2<br>3<br>1<br>3<br>7<br>9<br>7<br>9<br>2<br>9<br>2<br>9<br>1<br>2<br>1<br>2<br>**C**<br>**D**<br>**A**<br>**4**<br>**1**<br>**0**<br>**2**<br>**4**<br>**2**<br>**B**<br>**4**<br>**1**<br>**0**<br>**0**<br>**0**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**0**<br>**2**<br>**0**<br>**1**<br>**0**<br>**B**<br>**0**<br>**0**<br>**0**<br>**0**<br>**2**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>1<br>_GAME G_<br>**C**<br>**D**<br>**A**<br>**4**<br>**4**<br>**0**<br>**2**<br>**1**<br>**2**<br>**B**<br>**4**<br>**4**<br>**0**<br>**0**<br>**1**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**1**<br>**2**<br>**0**<br>**0**<br>**0**<br>**B**<br>**0**<br>**2**<br>**0**<br>**0**<br>**0**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>2<br>_GAME G_|α β γ   δ<br>α   β                        γ   δ<br>2:<br>3:<br>1<br>3<br>2<br>3<br>G<br>1<br>game<br>G<br>1<br>game<br>G<br>2<br>game<br>G<br>2<br>game<br>1:<br>α                        β   γ                        δ<br>2<br>3<br>1<br>3<br>7<br>9<br>7<br>9<br>2<br>9<br>2<br>9<br>1<br>2<br>1<br>2<br>**C**<br>**D**<br>**A**<br>**4**<br>**1**<br>**0**<br>**2**<br>**4**<br>**2**<br>**B**<br>**4**<br>**1**<br>**0**<br>**0**<br>**0**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**0**<br>**2**<br>**0**<br>**1**<br>**0**<br>**B**<br>**0**<br>**0**<br>**0**<br>**0**<br>**2**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>1<br>_GAME G_<br>**C**<br>**D**<br>**A**<br>**4**<br>**4**<br>**0**<br>**2**<br>**1**<br>**2**<br>**B**<br>**4**<br>**4**<br>**0**<br>**0**<br>**1**<br>**0**<br>**C**<br>**D**<br>**A**<br>**2**<br>**1**<br>**2**<br>**0**<br>**0**<br>**0**<br>**B**<br>**0**<br>**2**<br>**0**<br>**0**<br>**0**<br>**0**<br>**Player  1**<br>**Player  1**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>2<br>_GAME G_|
|---|---|---|---|---|---|---|---|
||**A**<br>**B**<br>**A**<br>**B**<br>**Player  1**<br>**Player  1**|**C**<br>**Player**||||||
|||**4**|**1**|**0**|**2**|**4**|**2**|
|||**4**|**1**|**0**|**0**|**0**|**0**|
|||||||||
||**A**<br>**B**<br>**A**<br>**B**<br>**Player  1**<br>**Player  1**|**C**<br>**D**<br>**4**<br>**4**<br>**0**<br>**2**<br>**1**<br>**2**<br>**4**<br>**4**<br>**0**<br>**0**<br>**1**<br>**0**<br>**C**<br>**D**<br>**2**<br>**1**<br>**2**<br>**0**<br>**0**<br>**0**<br>**0**<br>**2**<br>**0**<br>**0**<br>**0**<br>**0**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>**Player 3 chooses  F**<br>2<br>_GAME G_||||||



566 

GAME THEORY – Giacomo Bonanno 

**Exercise 15.2** .  Consider the following Bayesian game of incomplete information: 

**==> picture [393 x 195] intentionally omitted <==**

- **(a)** Are the beliefs of the types consistent (that is, is there a common prior)? 

- **(b)** Transform this type-space structure into an interactive knowledge-belief structure. 

## **15.E.3. Exercises for Section 15.3: The general case** 

The answers to the following exercises are in Appendix S at the end of this chapter. 

**Exercise 15.3** .  Consider the following Bayesian game of incomplete information. 

**==> picture [399 x 148] intentionally omitted <==**

567 

## GAME THEORY – Giacomo Bonanno 

**==> picture [327 x 344] intentionally omitted <==**

- **(a)** Are the beliefs of the types consistent (that is, is there a common prior)? 

- **(b)** Transform this type-space structure into an interactive knowledge-belief structure. 

568 

GAME THEORY – Giacomo Bonanno 

## ◊◊◊◊◊◊◊◊◊◊◊◊ 

## **Exercise 15.4** : **Challenging Question** . 

Consider the following Bayesian game of incomplete information: 

**==> picture [365 x 165] intentionally omitted <==**

- **(a)** Transform the situation described above into an interactive knowledge- _A_ 

- belief structure. Assume that the true state is where Player 1 is of type _t_ 1 and Player 2 is of type _t_ 2 _a_ . 

- **(b)** Apply the Harsanyi transformation to obtain an extensive-form game. 

- **(c)** Write the strategic-form game corresponding to the game of part (b). 

- **(d)** Find all the pure-strategy Bayesian Nash equilibria. Does any of these yield a Nash equilibrium in the true game being played? 

- **(e)** Of the pure-strategy Bayesian Nash equilibria select one where Player 1 is uncertain about Player 2’s choice of action. For this equilibrium complete the structure of part (a) by turning it into a model (that is, associate with each state an action - not a strategy - for each player) and verify that at the true state there is common knowledge of rationality. 

569 

GAME THEORY – Giacomo Bonanno 

## **Appendix 15.S: Solutions to exercises** 

**==> picture [400 x 335] intentionally omitted <==**

The common prior is given by 

_P_ =  _t_ 1 _at_ 1272 _at_ 3 _a t_ 1 _at_ 02 _at_ 3 _b t_ 1 _at_ 02 _bt_ 3 _a t_ 1 _at_ 02 _bt_ 3 _b t_ 1 _bt_ 02 _at_ 3 _a t_ 1 _bt_ 1222 _at_ 3 _b t_ 1 _bt_ 1222 _bt_ 3 _a t_ 1 _bt_ 02 _bt_ 3 _b t_ 1 _ct_ 02 _at_ 3 _a t_ 1 _ct_ 02 _at_ 3 _b t_ 1 _ct_ 02 _bt_ 3 _a t_ 1 _ct_ 1212 _bt_ 3 _b_  

**Exercise 15.2** . **(a)** Yes, the following is a common prior: 

**==> picture [400 x 93] intentionally omitted <==**

570 

GAME THEORY – Giacomo Bonanno 

**==> picture [392 x 157] intentionally omitted <==**

**----- Start of picture text -----**<br>
2 2 2 2 2<br>C D C D C D C D C D<br>A 4 , 2 1 , 1 A 4 , 2 1 , 1 A 0 , 2 0 , 1 A 0 , 2 0 , 1 A 0 , 0 0 , 2<br>1 1 1 1 1<br>B 0 , 2 2 , 3 B 0 , 2 2 , 3 B 2 , 2 1 , 3 B 2 , 2 1 , 3 B 2 , 2 1 , 0<br>1: α 14 34 β γ 134 133 δ 136 ε<br>2: α 1 β 23 2 γ δ 13 ε<br>3 3<br>**----- End of picture text -----**<br>


## **Exercise 15.3** . **(a)** Yes: the following is a common prior: 

_a a a b a b b b a b b b P_ =  _t_ 1 _t_ 12 _t_ 3 _t_ 1 _t_ 12 _t_ 3 _t_ 1 _t_ 12 _t_ 3 _t_ 1 _t_ 12 _t_ 3  and _P_ ( _t_ ) = 0 for every other _t_ ∈ _T_ .  2 5 5 10  

## **(b)** First define the following games: 

|**A**<br>**B**<br>**A**<br>**B**<br>**Player  1**<br>**Player  1**|**C**<br>**Player**|**C**<br>**Player**|**C**<br>**Player**|**D**<br>**2**|**D**<br>**2**|**2**<br>**0**<br>**0**<br>**0**|**2**<br>**0**<br>**0**<br>**0**|**A**<br>**B**<br>**A**<br>**B**<br>**Player  1**<br>**Player  1**|**A**<br>**B**<br>**A**<br>**B**<br>**Player  1**<br>**Player  1**|**A**<br>**B**<br>**A**<br>**B**<br>**Player  1**<br>**Player  1**|**A**<br>**B**<br>**A**<br>**B**<br>**Player  1**<br>**Player  1**|**C**<br>**D**<br>**1**<br>**4**<br>**3**<br>**2**<br>**1**<br>**2**<br>**0**<br>**4**<br>**0**<br>**0**<br>**1**<br>**1**<br>**C**<br>**D**<br>**1**<br>**1**<br>**1**<br>**0**<br>**0**<br>**2**<br>**0**<br>**2**<br>**2**<br>**1**<br>**0**<br>**0**<br>**Player 3 chooses  F**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>2<br>_GAME G_|**C**<br>**D**<br>**1**<br>**4**<br>**3**<br>**2**<br>**1**<br>**2**<br>**0**<br>**4**<br>**0**<br>**0**<br>**1**<br>**1**<br>**C**<br>**D**<br>**1**<br>**1**<br>**1**<br>**0**<br>**0**<br>**2**<br>**0**<br>**2**<br>**2**<br>**1**<br>**0**<br>**0**<br>**Player 3 chooses  F**<br>**Player 2**<br>**Player 2**<br>**Player 3 chooses  E**<br>2<br>_GAME G_|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||**2**|**2**|**0**|**2**|**4**|**2**||||||||
||**3**|**2**|**0**|**0**|**0**|**0**||||||||
||**Player 3 chooses  E**|||||||||||||
||**C**<br>**Player**|||**D**<br>**2**||||||||||
||**0**|**0**|**2**|**0**|**1**|**0**||||||||
||**1**|**0**|**0**|**1**|**2**|**0**||||||||
||**Player 3 chooses  F**<br>1<br>_GAME G_|||||||||||||
||**A**<br>**B**<br>**A**<br>**B**<br>**Player  1**<br>**Player  1**|||||**C**<br>**Player**||||||||
|||||||**0**|**4**||**1**|**0**|**3**||**2**|
|||||||**2**|**1**||**0**|**1**|**2**||**1**|



571 

GAME THEORY – Giacomo Bonanno 

_a a a b b a b a b b b b_ Then, letting α = ( _t_ 1 , _t_ 2 , _t_ 3 ), β = ( _t_ 1 , _t_ 2 , _t_ 3 ), γ = ( _t_ 1 , _t_ 2 , _t_ 3 ), δ = ( _t_ 1 , _t_ 2 , _t_ 3 ) , the interactive knowledge-belief structure is as follows: 

**==> picture [317 x 203] intentionally omitted <==**

**----- Start of picture text -----**<br>
game game game game<br>G G G G<br>1 2 3 2<br>1: α                        β  25                      γ   52 15   δ<br>2: α  75                      β  23                     γ   72 13  δ<br>3: α  75 72  β                        γ   23 13 δ<br>**----- End of picture text -----**<br>


**Exercise 15.4** (Challenging Question) **(a)** The interactive knowledge-belief _A a A b B a B b_ structure is as follows, where α = ( _t_ 1 , _t_ 2 ) , β = ( _t_ 1 , _t_ 2 ) , γ = ( _t_ 1 , _t_ 2 ) , δ = ( _t_ 1 , _t_ 2 ) : 

**==> picture [400 x 251] intentionally omitted <==**

**----- Start of picture text -----**<br>
2 2 2 2<br>L R L R L R L R<br>T 6, 3 0, 9 T 6, 3 0, 9 T 0, 3 3, 9 T 0, 3 3, 9<br>1 1 1 1<br>B 3, 3 3, 0 B 3, 3 3, 0 B 3, 3 0, 0 B 3, 3 0, 0<br>types: 1A & 2a types: 1A & 2b types: 1B & 2a types: 1B & 2b<br>1: 1/2 1/2 3/5 2/5<br>δ<br>α β γ<br>2/3<br>1/3 3/4<br>2: 1/4<br>α β γ δ<br>(b)  First of all, there is a common prior:   1 1 3 2  . The extensive-form<br> 7 7 7 7 <br>**----- End of picture text -----**<br>


game is as follows: 

572 

## GAME THEORY – Giacomo Bonanno 

## NATURE 

**==> picture [387 x 279] intentionally omitted <==**

**----- Start of picture text -----**<br>
1<br>1<br>T B T B T B<br>T B<br>2<br>2<br>R R R R R R<br>L L L L L L R L R<br>L<br>R<br>6 0 3 3 6 0 3 3 0 3 3 0 0 3 3 0<br>3 9 3 0 3 9 3 0 3 9 3 0 3 9 3 0<br>1a & 2a<br>1/7<br>1b & 2b<br>2/7<br>1/7<br>1a & 2b 1b & 2a 3/7<br>**----- End of picture text -----**<br>


**(c)** The strategy profiles give rise to the following lotteries: 

573 

GAME THEORY – Giacomo Bonanno 

|T  if type 1A<br>T if type 1B<br>**Player**<br>T  if type 1A<br>B if type 1B<br>**1**<br>B  if type 1A<br>T if type 1B<br>B  if type 1A<br>B if type 1B|L  if type 2a<br>L if type 2b|**Player**<br>L  if type 2a<br>R if type 2b|**2**<br>R  if type 2a<br>L if type 2b|R  if type 2a<br>R if type 2b|
|---|---|---|---|---|
||3<br>3<br>3<br>3<br>0<br>0<br>6<br>6<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_TL_<br>_TL_<br>_TL_<br>_TL_|9<br>3<br>9<br>3<br>3<br>0<br>0<br>6<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_TR_<br>_TL_<br>_TR_<br>_TL_|3<br>9<br>3<br>9<br>0<br>3<br>6<br>0<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_TL_<br>_TR_<br>_TL_<br>_TR_|9<br>9<br>9<br>9<br>3<br>3<br>0<br>0<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_TR_<br>_TR_<br>_TR_<br>_TR_|
||3<br>3<br>3<br>3<br>3<br>3<br>6<br>6<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_BL_<br>_BL_<br>_TL_<br>_TL_|0<br>3<br>9<br>3<br>0<br>3<br>0<br>6<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_BR_<br>_BL_<br>_TR_<br>_TL_|3<br>0<br>3<br>9<br>3<br>0<br>6<br>0<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_BL_<br>_BR_<br>_TL_<br>_TR_|0<br>0<br>9<br>9<br>0<br>0<br>0<br>0<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_BR_<br>_BR_<br>_TR_<br>_TR_|
||3<br>3<br>3<br>3<br>0<br>0<br>3<br>3<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_TL_<br>_TL_<br>_BL_<br>_BL_|9<br>3<br>0<br>3<br>3<br>0<br>3<br>3<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_TR_<br>_TL_<br>_BR_<br>_BL_|3<br>9<br>3<br>0<br>0<br>3<br>3<br>3<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_TL_<br>_TR_<br>_BL_<br>_BR_|9<br>9<br>0<br>0<br>3<br>3<br>3<br>3<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_TR_<br>_TR_<br>_BR_<br>_BR_|
||3<br>3<br>3<br>3<br>3<br>3<br>3<br>3<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_BL_<br>_BL_<br>_BL_<br>_BL_|0<br>3<br>0<br>3<br>0<br>3<br>3<br>3<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_BR_<br>_BL_<br>_BR_<br>_BL_|3<br>0<br>3<br>0<br>3<br>0<br>3<br>3<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_BL_<br>_BR_<br>_BL_<br>_BR_|0<br>0<br>0<br>0<br>0<br>0<br>3<br>3<br>7<br>/<br>2<br>7<br>/<br>3<br>7<br>/<br>1<br>7<br>/<br>1<br>_BR_<br>_BR_<br>_BR_<br>_BR_|



Thus the strategic form is as follows: 

|T if type 1A<br>T if type 1B<br>**Player**<br>T if type 1A<br>B if type 1B<br>**1**<br>B if type 1A<br>T if type 1B<br>B if type 1A<br>B if type 1B|L<br>L|if type 2a<br>if type 2b|**Player**<br>L if type 2a<br>R if type 2b|**Player**<br>L if type 2a<br>R if type 2b|**2**<br>R if type 2a<br>L if type 2b|R<br>R|if type 2a<br>if type 2b|
|---|---|---|---|---|---|---|---|
|||12<br>7<br>3<br>,|12<br>7<br>39<br>7<br>,||15<br>7<br>45<br>7<br>,||15<br>7<br>9<br>,|
|||27<br>7<br>3<br>,||15<br>7<br>3<br>,|12<br>7<br>18<br>7<br>,||0 18<br>7<br>,|
|||6<br>7<br>3<br>,|12<br>7<br>30<br>7<br>,||15<br>7<br>36<br>7<br>,||3<br>45<br>7<br>,|
|||3 3<br>,|15<br>7<br>12<br>7<br>,||12<br>7<br>9<br>7<br>,||6<br>7<br>0<br>,|



574 

GAME THEORY – Giacomo Bonanno 

- **(d)** The pure-strategy Nash equilibria are: ( _TB,LL_ ), ( _TB,LR_ ) and ( _BT,RR_ ).  None of them yields a Nash equilibrium of the game associated with state α, since neither ( _T,L_ ) nor ( _B,R_ ) are Nash equilibria of that game. 

- **(e)** The only pure-strategy equilibrium where Player 1 is uncertain of Player 2’s choice is ( _TB,LR_ ). The corresponding model is: 

**==> picture [420 x 297] intentionally omitted <==**

**----- Start of picture text -----**<br>
2 2 2 2<br>L R L R L R L R<br>T 6, 3 0, 9 T 6, 3 0, 9 T 0, 3 3, 9 T 0, 3 3, 9<br>1 1 1 1<br>B 3, 3 3, 0 B 3, 3 3, 0 B 3, 3 0, 0 B 3, 3 0, 0<br>types: 1A & 2a types: 1A & 2b types: 1B & 2a types: 1B & 2b<br>1/2 1/2 3/5<br>1: 2/5<br>δ<br>α β γ<br>2/3<br>1/3 3/4<br>2: 1/4<br>1's choice T T B B<br>2's choice L R L R<br>**----- End of picture text -----**<br>


## true state 

There is common knowledge of rationality because at every state both players are rational. In fact, at states α and β Player 1 has an expected payoff of 3 from both _T_ and _B_ (thus _T_ is a best reply) and at states γ and δ Player 1 has an expected payoff of 95[  from  ] _[B]_[ and  ] 65[ from  ] _[T]_[ (thus ] _[B]_[ is a best reply).][At states][α][and][γ][Player 2 has an ] expected payoff of 3 from _L_ and 94[  from ] _[R]_[ (thus ] _[L]_[ is a best reply) and at states][β][and] δ Player 2 has an expected payoff of 3 from both _L_ and _R_ (thus _R_ is a best reply). 

575 

## References 

- Alchourrón, Carlos, Peter Gärdenfors, and David Makinson.  On the logic of theory change: partial meet contraction and revision functions. _Journal of Symbolic Logic_ , 1985, 50: 510– 530. 

Aumann, Robert. Agreeing to disagree, _Annals of Statistics_ , 1976, 4: 1236-1239. 

- Aumann, Robert. What is game theory trying to accomplish? In: Kenneth Arrow and Seppo Honkapohja, eds, _Frontiers in economics_ , Basil Blackwell, 1985, 28–76. 

- Battigalli, Pierpaolo and Giacomo Bonanno. Recent results on belief, knowledge and the epistemic foundations of game theory. _Research in Economics_ , 1999, 53: 149-225. 

- Bonanno, Giacomo. Rational choice and AGM belief revision. _Artificial Intelligence_ , 2009, 173: 1194-1203. 

- Bonanno, Giacomo. AGM belief revision in dynamic games, in: K. R. Apt (ed.), _Proceedings of the 13th conference on theoretical aspects of rationality and knowledge_ (TARK XIII), ACM, New York, 2011, 37-45. 

- Bonanno, Giacomo. A doxastic behavioral characterization of generalized backward induction, _Games and Economic Behavior_ , 2014, 88: 221-241. 

- Bonanno, Giacomo. Epistemic foundations of game theory, in: H. van Ditmarsch, J.Y. Halpern, W. van der Hoek and B. Kooi (eds), _Handbook of Logics for Knowledge and Belief_ , College Publications, 2015, pp. 411–450. 

- Bonanno, Giacomo.. AGM-consistency and perfect Bayesian equilibrium. Part I: definition and properties, _International Journal of Game Theory_ , 2013, 42: 567-592. 

- Bonanno, Giacomo.. AGM-consistency and perfect Bayesian equilibrium. Part II: from PBE to sequential equilibrium, 2015 (forthcoming in _International Journal of Game Theory_ ). 

- Bonanno, Giacomo. Reasoning about strategies and rational play in dynamic games, in: J. van Benthem, S. Ghosh, and R. Verbrugge (eds.), _Modeling strategic reasoning_ , Texts in Logic and Games, Springer, forthcoming. 

- Bonanno, Giacomo and Klaus Nehring. How to make sense of the common prior assumption under incomplete information, _International Journal of Game Theory_ , 1999, 28: 409-434. 

576 

- Camerer, Colin. _Behavioral game theory: experiments in strategic interaction_ . Princeton University Press, 2003. 

Clarke, Edward H. Multipart pricing of public goods. _Public Choice_ , 1971, 11: 17–33. 

- Gerstung, Moritz, Hani Nakhoul, and Niko Beerenwinkel. Evolutionary games with affine fitness functions: applications to cancer. _Dynamic Games and Applications_ , 1, 2011, 370– 385. 

- Grove, Adam. Two modellings for theory change. _Journal of Philosophical Logic_ , 1988, 17: 157170. 

Gul, Faruk. A comment on Aumann’s Bayesian view, _Econometrica_ , 1998, 66: 923-927. 

- Harsanyi, John. Games with incomplete information played by “Bayesian players”, Parts I-III, _Management Science_ , 8, 1967-68,  pp. 159-182, 320-334, 486-502. 

- Hendon, Ebbe, Jørgen Jacobsen and Brigitte Sloth, The one-shot-deviation principle for sequential rationality, _Games and Economic Behavior_ , 1996, 12: 274-282. 

Kreps, David and Robert Wilson. Sequential equilibrium. _Econometrica_ , 1982, 50: 863–894. 

- Kripke, Saul. A Completeness Theorem in Modal Logic, _Journal of Symbolic Logic_ , 1959, 24: 1–14. 

- Kripke, Saul. Semantical analysis of modal logic I. Normal modal propositional calculi, _Zeitschrift für Mathematische Logik und Grundlagen der Mathematik_ , 1963, 9: 67–96. 

- Milgrom, Paul and John Roberts. Relying on the information of interested parties, _The RAND Journal of Economics_ , 1986, 17: 18-32. 

- Morris, Stephen. The common prior assumption in economic theory. _Economics and Philosophy_ , 1995, 11: 227-53. 

Osborne, Martin J.  and Ariel Rubinstein (1994). _A course in game theory_ . MIT Press. 

- Perea, Andrés. A note on the one-deviation property in extensive form games, _Games and Economic Behavior,_ 2002, 40: 322-338. 

- Perea, Andrés. _Epistemic game theory: reasoning and choice_ , Cambridge University Press, 2012. 

- Selten, Reinhard. Spieltheoretische Behandlung eines Oligopolmodells mit Nachfrageträgheit, _Zeitschrift für die gesamte Staatswissenschaft_ 121, 1965, Teil I, pp. 301–324, Teil II, pp. 667– 689. 

577 

Selten, Reinhard. The chain store paradox, _Theory and Decision_ , 1978, 9: 127–159 

- Selten, Reinhard. Re-examination of the perfectness concept for equilibrium points in extensive games, _International Journal of Game Theory_ , 1975, 4: 25-55. 

- Shapley, Lloyd. A Value for n-person Games. In: H.W. Kuhn and A.W. Tucker, eds., _Contributions to the Theory of Games,_ Volume II, 1953. 

- Shapley, Lloyd. Stochastic Games. _Proceedings of National Academy of Science_ s, Vol. 39, 1953, 1095–1100. 

- Shoham,  Yoav and Kevin Leyton-Brown. _Multiagent systems: algorithmic, game theoretic, and logical foundations_ . Cambridge University Press, 2008. 

Smith, John Maynard. _Evolution and the theory of games_ . Cambridge University Press, 1982. 

- Nash, John. Equilibrium Points in N-person Games. _Proceedings of the National Academy of Sciences_ , 1950, 36: 48–49. 

Nash, John. Non-cooperative Games. _Annals of Mathematics_ , 1951, 54: 286–95. 

van Damme, Eric. _Stability and perfection of Nash equilibria._ Springer, 2002. 

- van Ditmarsch, Hand, Joseph Halpern, Wiebe van der Hoek and Barteld Kooi (eds), _Handbook of Logics for Knowledge and Belief_ , College Publications, 2015. 

- Vickrey, William, Counterspeculation, auctions, and competitive sealed tenders. _The Journal of Finance,_ 1961, 16: 8–37. 

von Neumann, John (1928a). Sur la theorie des jeux. _Comptes Rendus de l’Academie des Sciences_ ,  1928, 186.25: 1689–1691. 

von Neumann, John (1928b). Zur Theorie der Gesellschaftsspiele Mathematische Annalen, 100, 1928: 295–320. 

- von Neumann, John and Oscar Morgenstern. _Theory of games and economic behavior_ . Princeton University Press, 1944. 

- Zermelo, Ernst. Über eine Anwendung der Mengenlehre auf die Theorie des Schachspiels, Proc. Fifth Int. Congress of Mathematicians, National University of Singapore, 1913, pp. 501–504. The English translation “On an application of set theory to the theory of the game of chess” can be found in Eric Rasmusen, ed., _Readings in games and information_ , Wiley-Blackwell, 2001, 79−82. 

578 

