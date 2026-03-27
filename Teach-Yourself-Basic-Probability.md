## Teach Yourself 

## Basic Probability 

Engineering Tripos Part 1A **P 4** / **9** 

This document is intended as a simple introduction to the subject for those who have not met probability theory as part of their previous maths studies. Probability theory is one of those mathematical topics which is best learnt from seeing and performing a large number of examples. Each new topic covered here is illustrated by a number of worked examples. If the material is new to you, these should be followed carefully and then the corresponding basic exercises attempted. Worked solutions for these exercises are included in a later section (Appendix A). 

Further worked solutions are provided in Appendix B (which can also be used as exercises). 

should be prepared for a supervision in the normal manner. 

Those who have studied probability before may it sufficient to move straight to the examples sheet. 

**N.B.** _x_ !, _nCr_ , _nPr_ , _mean_ and _sample standard deviation_ appear as buttons on standard calculators. 

## **Contents** 

|**nts**||
|---|---|
|Probability of an Event ......................................................|1|
|Addition of Probabilities ...................................................|3|
|Multiplication of Probabilities ..........................................|5|
|Conditional Probability .....................................................|7|
|Independence ....................................................................|8|
|Permutations .....................................................................|9|
|Combinations ....................................................................|11|
|Mean, Variance and Standard Deviation ..........................|14|
|Sample ..............................................................................|15|
|Discrete Probability Distribution ......................................|16|
|Continuous Probability Distribution ................................|17|
|Continuous Normal Probability Distribution ...................|19|
|Appendix A: Solutions to Exercises .................................|21|
|Appendix B: Further Worked Examples ...........................|24|
|Appendix C: Examples Paper 10 ......................................|28|



## **Recommended books** 

’Statistics for Advanced Level’ by Jane Miller, published by C.U.P. (Second Edition 1989) Probability Theory pp 54 – 76 Permutations and Combinations pp 83 – 88 

’Mathematics - The Core Course for A-level’ by L. Bostock and S. Chandler, published by Stanley Thornes (Publishers) Ltd. (1981) Permutations and Combinations Chapter 14 

’Modern Engineering Mathematics’ by Glyn James published by Addison-Wesley (Fourth Edition 2008) Probability Theory pp 973 – 1035 

’Advanced Engineering Mathematics’ by Erwin Kreyszig, published by John Wiley (Eighth Edition 1999) Probability and Statistics pp 1049 – 1155 

## **P** robability of an **E** vent 

When tossing an unbiased coin, it is fairly obvious what we mean by ‘the probability of getting heads is 50%’. This is a statement that, if we were to toss a coin a large number of times, then the proportion of tosses which result in heads will approach one half. This intuitive notion of probability as the relative frequency of something is a good starting point. 

## **Example 1** 

Toss a coin three times, what is the probability of at least two heads ? 

## _Answer_ 

There are 8 possible outcomes which, if the coin is unbiased, should all be equally likely:- 

**==> picture [226 x 48] intentionally omitted <==**

Two or more heads result from the 4 outcomes which are ringed. 

The probability of two or more heads is, therefore: 

**==> picture [96 x 25] intentionally omitted <==**

We solved this problem by enumerating the set of possible outcomes, known as the **Sample Space** , and then by deciding which of these outcomes satisfied the criterion of containing ‘two or more heads’. A particular subset of outcomes such as ’two or more heads’ is conventionally known as an **event** and denoted A, with the probability of the event A denoted **P** ( **A** ). In this case _P_ ( _A_ ) = 0.5 or 50%. 

## **Example 2** 

A bag containing lettered Scrabble pieces has the following letter distribution 

**==> picture [262 x 53] intentionally omitted <==**

Find the probability that it is: (i) an E; (ii) in the first half of the alphabet; (iii) in the second half of the alphabet; (iv) a vowel; (v) a consonant; (vi) the only one of its kind. 

## _Answer_ 

The total number of pieces in the bag is (by simple addition) 98. (i) 12 are E’s, giving _P_ ( _E_ ) =[12] 

98 

1 

(ii) By addition, the total number of pieces with A to M is 53, hence _P_ (1st half) =[53] 98 

98 - 53 = 45 corresponding to the second half. Hence _P_ (2nd half) =[45] 98 

(iv) Number of vowels = 9 + 12 + 9 + 8 + 4 = 42 ⇒ _P_ (vowel) =[42] 

98 

(v) Number of consonants = 98 - 42 = 56 ⇒ _P_ (consonant) =[56] 98 

(v) Letter must be one of J, K, Q, X or Z ⇒ _P_ (only one of kind) =[5] 98 

In general, then, probability is relative frequency: 

Possible outcomes = _N_ Number of outcomes for which A happens = _n_ ( _A_ ) 

**==> picture [94 x 25] intentionally omitted <==**

A number of intuitively reasonable properties follow immediately from this The is that 

**==> picture [62 x 11] intentionally omitted <==**

and as expected of a measure of how likely an event is to happen: 

**==> picture [185 x 26] intentionally omitted <==**

In solving example 2, part (ii), we reduced the labour of counting by making use of the fact that a letter was either in the first half of the alphabet or the second. This line of reasoning was used again in part (iv) when deciding that a letter was either a vowel or a consonant. In formal terms this can be stated as:- 

If ’not A’ is denoted by _A_[¯] , the complement of A in the sample space, then between them A and ’not A’ cover all cases 

**==> picture [77 x 13] intentionally omitted <==**

Now try the following exercises. You should, in general, try to complete the exercises as they appear in the text, before moving on to the next section. Written solutions for all exercises appear in Appendix A (page 15). 

## **Exercise 1** 

One card is drawn from a standard pack of 52 playing cards. What is the probability of (a) picking a red card (b) picking a king (c) picking a diamond ? 

2 

## **Exercise 2** 

What is the probability of throwing a total score of 6 with two dice ? 

## **A** ddition of **P** robabilities 

A further glance at Example 2 indicates that, in deciding on the probability of a vowel, we reasoned that 

vowel = A or E or I or O or U 

and thus 

_n_ (vowels) = _n_ ( _A_ ) + _n_ ( _E_ ) + _n_ ( _I_ ) + _n_ ( _O_ ) + _n_ ( _U_ ) _P_ (Vowel) = _P_ ( _A_ ) + _P_ ( _E_ ) + _P_ ( _I_ ) + _P_ ( _O_ ) + _P_ ( _U_ ) 

so probabilities of different events simply add. Or do they ? 

## **Example 3** 

What is the probability of drawing an ace or a spade from a well-shuffled pack of cards ? 

## _Answer_ 

There are 4 aces so _P_ (ace) =[4] There are 13 spades: _P_ ( _spade_ ) =[13] 52[.] 52[.] It follows that the probability of an ace or a spade =[4][+][13] =[17] 52 52[.] 

This is, in fact, incorrect . The problem is that the ace of spades has been counted twice, once as an ace and once as a spade. 

The correct answer is[4][+][13][−][1] =[16][4] 52 52[=] 13 

## The FirĆ Great Pitfall 

The temptation to add probabilities for different events without checking for double counting is a common error. A number of pictorial ways of guarding against making this mistake are useful. ’Tree’ or ’branching’ diagrams are probably the foremost of these. 

## **Example 4** 

Around 0.8% of men are blue-green colour-blind (the is slightly different for women) and roughly 1 in 5 men is left-handed. Assuming these characteristics are inherited independently, calculate the probability that a man chosen at random will: 

- (i) be both colour-blind and left-handed 

- (ii) be colour-blind and not left-handed 

(iii) be colour-blind or left-handed 

- (iv) be neither colour-blind nor left-handed. 

3 

## _Answer_ 

The tree diagram indicates the way the male population is divided. First of all into left-handed (L) and right-handed (R) groups which contain 20% and 80% respectively. The left-handed group then divides into colour-blind (CB) and not ( _CB_[¯] ) comprising 0.8% and 99.2% of the left-handed group. The right-handed group divides in a similar manner. 

**==> picture [282 x 170] intentionally omitted <==**

**----- Start of picture text -----**<br>
CB A<br>C 0.8%<br>L<br>20%<br>99.2% CB E<br>Whole<br>Population<br>CB B<br>0.8%<br>80%<br>R<br>99.2% CB D<br>**----- End of picture text -----**<br>


(i) the percentage of those colour-blind and left-handed are those ending up at A. There are 0.008 × 0.2 = 0.0016 of the population in this category. i.e Required probability = 0.0016 . (ii) This is group B. _P_ ( _B_ ) = 0.008 × 0.8 = 0.0064 . 

(iii) This is group C plus group B. Required probability = 0.0064 + 0.2 

- (N.B. there are no individuals in both B & C - all branches of a tree should be exclusive) 

(iv) This is group D. _P_ ( _D_ ) = 0.992 × 0.8 = 0.7936 . 

Note that we could deduce the probability of group E now, as 1 − _P_ ( _A_ ) − _P_ ( _B_ ) − _P_ ( _D_ ) . 

Since events are sets of outcomes, Venn diagrams are also occasionally useful. This is particularly the case in deriving general formulae: 

**==> picture [199 x 150] intentionally omitted <==**

**----- Start of picture text -----**<br>
A B<br>A B<br>**----- End of picture text -----**<br>


If A and B represent two events (i.e. two sets of outcomes), when considering outcomes which are either in A or in B (or both), that is A ∪ B, if we add the outcomes in A to those in B, we have counted those in both (i.e. A ∩ B ) twice. The general rule for addition of probabilities is:- 

4 

## _P_ ( _A_ ∪ _B_ ) = _P_ ( _A_ ) + _P_ ( _B_ ) − _P_ ( _A_ ∩ _B_ ) 

Probabilities can safely be added for events A and B that cannot both happen, i..e. are A B **mutually exclusive Exclusive events** _P_ ( _A_ ∪ _B_ ) = _P_ ( _A_ ) + _P_ ( _B_ ) _A_ ∪ _B_ = ∅ _P_ ( _A_ ∩ _B_ ) = 0 

## **Exercise 3** 

100 cars are entered for a road-worthiness test which is in two parts, mechanical and electrical. A car passes only if it passes both parts. Half the cars fail the electrical test and 62 pass the mechanical. 15 pass the electrical but fail the mechanical test. Find the probability that a car chosen at random 

(i) passes overall (ii) fails on one test only 

(iii) given that it has failed, failed the mechanical test only . 

## **M** ultiplication of **P** robabilities 

In example 4 above, to calculate the proportion of the male population who were both left handed and colour-blind (those in group A), we reasoned that 0.2 of the population were left-handed and of this group of left-handers 0.008 were blue-green colour-blind. In terms of probabilities, this translates to:proportion left-handed and colour-blind = proportion left-handed × proportion colour-blind 

**==> picture [131 x 11] intentionally omitted <==**

and, in an identical manner, for those right-handed and colour-blind (in group B) 

**==> picture [118 x 11] intentionally omitted <==**

It seems clear then that to calculate the probability of two events both happening we simply multiply the separate probabilities that each happens. 

There was, however, a crucial further piece of information used in this reasoning. This was that _“these characteristics are inherited independently”_ . We were thus able to say that the proportion of left-handers who are colour-blind is the same (0.008) as in the total male population (as it also is for right-handers). If the two genetic traits, handedness and colour-blindness, are _not_ inherited independently, then this reasoning is flawed and we can progress no further without some knowledge of the dependence. 

5 

For **independent** events A and B though we are safe in saying 

_P_ ( _A_ ∩ _B_ ) = _P_ ( _A_ ) _P_ ( _B_ ) 

## **Exercise 4** 

_The probability of throwing a 6 on a fair die_ = _1_ / _6. Therefore the probability of throwing at least one six in six tosses of the die is 1_ / _6_ + _1_ / _6_ + _1_ / _6_ + _1_ / _6_ + _1_ / _6_ + _1_ / _6_ = _1 so it is a certainty._ 

## The Second Great Pitfall 

Multiplying probabilities of events is such an intuitively natural, and often correct, thing to do that it is easy to lose sight of the fact that not all events are independent. This is the second commonest mistake in calculating probabilities. 

## **Example 5** 

Suppose 0.01% of the population have a rare genetic disorder. A test is designed which can detect the condition, if it is present, with 95% probability. The test gives the occasional false positive reading amongst people without the disorder, with a probability of 0.05%. 

Find the probability that a person has the disorder given that the result of the test is positive. 

## _Answer_ 

Let D = has the disorder (with _D_[¯] representing does not have it) and let R = positive result (so that _R_[¯] is a negative result). The statistics for the percentage of the population with the disorder imply _P_ ( _D_ ) = 0.0001 and _P_ ( _D_[¯] ) = 0.9999. If we use a tree diagram, the population divides as shown. We can then represent the results of the test applied to each group separately by the second level of branches. 

**==> picture [282 x 176] intentionally omitted <==**

**----- Start of picture text -----**<br>
R F<br>0.95<br>P(D)=<br>D<br>0.0001<br>0.05 R<br>Whole<br>Population<br>0.0005 R G<br>0.9999<br>D<br>0.9995 R<br>**----- End of picture text -----**<br>


6 

The proportion of those with the disorder (D) who test positive has been marked as 0.95, meaning that 0.05 of this group, although having the disorder, do not test positive. Those free of the disorder test positive and negative with probability 0.0005 and 1 - 0.0005 = 0.9995 respectively. 

If a positive result is obtained, then on the diagram it is in branch F or G. Now, if the whole population were tested, the proportion of tests ending in group F would be 0.0001 × 0.95 = 0.000095 and that in group G 0.9999 × 0.0005 = 0.00049995 . 

The required probability, which is the proportion of all those testing positive who actually have the disorder, is thus 

**==> picture [259 x 27] intentionally omitted <==**

(Despite the relatively high accuracy and small rate of false positives, this test is useless since 5 out of every 6 who test positive are, in fact, clear of the disorder.) 

## **C** onditional **P** robability 

Example 5 is relatively straightforward once we realise that we have to distinguish between the probability of testing positive amongst those who do and those who do not have the disease. The technical term for doing this is _conditional probability_ . This is defined as the “probability of event A given that event B is _known to have happened_ ”, denoted **P** ( **A** | **B** ) and usually abbreviated to the ”probability of A given B”. 

In terms of conditional probabilities, the various pieces of information given in example 5 can be written as follows: _P_ ( _D_ ) = 0.0001 ; _P_ ( _R_ | _D_ ) = 0.95 & _P_ ( _R_ | _D_[¯] ) = 0.0005, and the purpose of the exercise is to find _P_ ( _D_ | _R_ ). 

If we label the branching diagram with the various conditional probabilities, with, at each stage, a branch being labelled with the probability of taking that branch, then we obtain 

**==> picture [282 x 176] intentionally omitted <==**

**----- Start of picture text -----**<br>
P(R|D) R F<br>D<br>P(D)<br>P(R|D) R<br>Whole<br>Population<br>P(R|D) R<br>P(D)<br>D<br>P(R|D) R<br>**----- End of picture text -----**<br>


7 

The probability of ending up in group F is precisely _P_ ( _R_ ∩ _D_ ) and it is clear from the branching diagram that conditional probabilities multiply 

**==> picture [358 x 49] intentionally omitted <==**

A number of valid chains of reasoning also become apparent. For example, from the branching diagram it is easy to see that 

**==> picture [165 x 13] intentionally omitted <==**

**==> picture [119 x 13] intentionally omitted <==**

If you see enough examples these rules will begin to seem perfectly natural. For the moment, I would not bother committing them (other than the ones boxed) to memory but would draw a quick sketch of the branching diagram where necessary. 

## **Exercise 5** 

Four suppliers provide 10%, 20%, 30% and 40% of the bolts sold by a hardware shop and the rate of defects in their products are 1%, 1.5%, 2% and 3% respectively. Calculate the probability of a given defective bolt coming from supplier 1. 

## **I** ndependence 

We noted above that probabilities for independent events A and B could be multiplied to the probability of both happening. This is not, however, a working definition of independence. A more natural definition of independence is in terms of conditional probabilities. Two events A and B are independent if the probability that A happens is not influenced by whether or not B happens, 

**==> picture [83 x 13] intentionally omitted <==**

There is, moreover, no need to distinguish either of these conditional probabilities from P(A). 

Remember, if A and B are independent then 

**==> picture [102 x 11] intentionally omitted <==**

and _not otherwise_ . 

## **Example 6** 

A biased coin falls with heads showing with probability p. The coin is tossed three times. Find the probability of obtaining:- 

- (i) three heads (ii) two heads and one tail. 

8 

_Answer_ 

(i) It is reasonable to assume that the tosses are independent and the probability of getting a head on any one is _p_ . Obtaining a head on the three tosses are three independent events and we multiply the three probabilities, giving _p_[3] . 

(ii) This can occur as HHT HTH or THH . The probability of throwing tails is 1 − _p_ , and so the − probability of throwing each of these combinations is _p_[2] (1 _p_ ). These three sequences can not occur together (i.e. they are exclusive) and hence required probability is 

**==> picture [51 x 15] intentionally omitted <==**

## **Exercise 6** 

The two events _A_ and _B_ have _P_ ( _A_ ) =[1] 2[,] _[ P]_[(] _[B]_[)][ =][1][2] 3[,] _[ P]_[(] _[A]_[∪] _[B]_[)][ =] 3[.] Are the events _A_ and _B_ (i) independent (ii) mutually exclusive ? 

## **P** ermutations 

The calculation of a probability often reduces to working out the number of ways it is possible to produce a certain event. In earlier examples, e.g. Example 1, this was accomplished by simply listing all the possible outcomes and counting. This is not feasible when the number of outcomes becomes large and some other general methods are needed. 

## **Example 7** 

ace of hearts, and the third the ace of clubs? 

## _Answer_ 

Of all the possible deals, only one results in this hand. The required probability is thus 

**==> picture [154 x 26] intentionally omitted <==**

and it only remains for us to calculate the total number of possible deals. 

To do this, we note that the number of diff = 52. For _each choice of first card_ , the number of different possibilities for the second = 51 and then, for _each pair of choices for the first two cards_ , the number of different outcomes for the third = 50. The total number of distinct deals = 52 × 51 × 50 

1 and probability of the required deal = 52 × 51 × 50[=][ 7][.][54][×][10][−][6][.] 

9 

It is quite important, I think, to come to grips with this type of reasoning and it is worth spending some time thinking about this example, following through the reasoning making concrete the choice of deal. Suppose the first card dealt is the 6♦, there are 51 cards left. Suppose the second is the 3♥, ♦ and there are now 50 cards left and hence 50 possible deals in which the first and second cards are 6 3♥. There is, however, nothing special about the 6♦ and the 3♥ and there will be 50 deals for any particular choice of the first two. 

There are in example 7 the seeds of a general rule. 

## **Example 8** 

_n_ runners enter a cross-country race. _r_ ways can the prizes be distributed ? 

## _Answer_ 

= _n_ For each winner, the number of choices for second = _n_ − 1 etc. Finally, for each set of 1 to _r_ − 1’th prize winners there are _n_ − _r_ + 1 choices for the _r_ ’th. The total number of ways the prizes can be distributed is thus 

**==> picture [130 x 11] intentionally omitted <==**

This repeated product of integers one smaller than the last occurs regularly in this business and it is much more convenient to work in _factorial_ notation. With ”n factorial”, denoted _n_ ! , defined as 

**==> picture [145 x 11] intentionally omitted <==**

**==> picture [369 x 27] intentionally omitted <==**

**==> picture [46 x 28] intentionally omitted <==**

i.e. The number of ways of distributing r prizes to n runners is 

**==> picture [34 x 27] intentionally omitted <==**

## **Exercise 7** 

Write in factorial notation 

**==> picture [323 x 26] intentionally omitted <==**

and show that 

**==> picture [110 x 26] intentionally omitted <==**

10 

**Exercise 8** The letters of the word CHEMISTRY are re-arranged at random. Find the number of arrangements which end with the letter T. 

## The Third Great Pitfall 

_r_ prize winners from the n runners and is thus the number of ways of choosing _r_ objects from a group of _n_ . Or is it ? 

The answer to this question is _sometimes_ . The prizes for a race are _all di_ ff _erent_ with the prize of greater value than the second which is greater than the third, etc. The _order_ in which the _r_ prize winners are chosen from the n runners clearly matters, and an order of merit consisting of the _same set of r_ but in a _di_ ff _erent order_ would be regarded as a different way of distributing the prizes. This is in contrast, for example, to the number of ways a shortlist of _r_ job applicants can be chosen from a field of _n_ . All orderings of the shortlist would, in advance of interview, be regarded as the same. It is extremely easy to forget whether or not the order matters when calculating “the number of ways of choosing _r_ objects from _n_ ”. 

**When the order matters** , we usually refer to the “number of ways of **permuting** _r_ objects from _n_ ”, and each selection is referred to as a **permutation** of _r_ objects from _n_ . 

The number of ways of permuting (i.e. choosing such that order matters) _r_ objects from a total of _n_ is denoted **nPr** or **[n] Pr** and 

**==> picture [66 x 27] intentionally omitted <==**

When order doesn’t matter, we refer to the “number of ways of **combining** _r_ objects from _n_ ”, and each selection is referred to as a **combination** of _r_ objects from _n_ . 

We will see, from looking at a number of examples, that combinations are used more often than permutations and the term ”choosing” usually refers to “combining”. 

## **C** ombinations 

## **Example 9** 

What is the probability of being dealt a three card hand which consists of the aces of hearts, spades and clubs ? 

## _Answer_ 

This is essentially the same as example 7, but this time the order in which the aces are dealt _does not matter_ . 

The separate deals which result in the required hand are 

11 

HSC HCS SHC SCH CHS CSH 

i.e. There are 6 which result in this hand. The probability of getting this hand 

**==> picture [131 x 26] intentionally omitted <==**

Rather than listing all the possible deals which lead to the required hand, a more instructive way of calculating the number is to note that 

= 3 

= 2 

and then 1 for the third 

Giving 3 × 2 × 1 = 3! = 6 ways of ordering the three aces. 

(The number of ways of arranging 3 objects amongst themselves in which the order matters is, in fact, 3 _[P]_ 3[.][This is consistent with the definition] 

**==> picture [92 x 27] intentionally omitted <==**

provided we interpret 0! as 1 (N.B. _not_ 0) 

## **Example 10** 

Find the number of ways of combining _r_ objects from _n_ . 

## _Answer_ 

The easiest way of doing this is to generalise the argument used in example 9. 

_r_ objects can be arranged amongst themselves (i.e. ordered) in _r_ ! ways (there are _r_ choices for the first , _r_ − 1 for the second, etc) 

Each separate _combination_ of r objects thus corresponds to _r_ ! different permutations. Hence the number of different ways of combining _r_ articles from _n_ , denoted **nCr** or **[n] Cr** , is given by 

**==> picture [107 x 27] intentionally omitted <==**

_n n[C] r_[is also denoted] . _r_ � � 

Returning to example 9, we could have argued that: 

Total number of different hands (ignoring the order in which the cards are dealt) =52 _C_ 3. 

**==> picture [281 x 28] intentionally omitted <==**

12 

## **Example 11** 

What is the probability of being dealt a three card hand consisting of three aces ? 

## _Answer_ 

Number of ways of selecting three aces (from the four in the pack) =4 _C_ 3 

**==> picture [121 x 27] intentionally omitted <==**

A special, but very common, case of the order of objects not being important (so that it is combinations we use rather than permutations) is when objects are identical and it is not possible to distinguish, never mind order, them! 

## **Example 12** 

There are 10 balls in a bag, 6 red and 4 green. If 3 are picked out at random, what is the probability of 1 red and 2 greens ? 

## _Answer_ 

Total no of ways of picking 3 balls from 10 (regardless of colour) in which the order doesn’t matter 

**==> picture [103 x 25] intentionally omitted <==**

Outcomes: 3 reds 2 reds, 1 green 1 red, 2 greens 3 greens The outcome we seek, 1 red and 2 greens, contains any 1 of the 6 reds and any 2 of the 4 greens. The number of ways it can come about is (since order doesn’t matter) 

**==> picture [144 x 63] intentionally omitted <==**

As an exercise, we can check this by calculating the number of ways that the other outcomes can come about. (The total number, according to our answer, should be 120) 

**==> picture [295 x 83] intentionally omitted <==**

Total = 36 + 20 + 60 + 4 = 120 

13 

## **Exercise 9** 

A mother takes her three young sons on a ride on the Severn Valley Railway. They get into an empty compartment with 3 forward-facing and 3 rearward-facing seats. 

(i) In how many different ways can they be seated ? 

(ii) In how many ways will two particular boys be seated directly opposite each other ? 

## **Exercise 10** 

Three dice are thrown. Find the probability of obtaining 

(i) at least two sixes (ii) no sixes (iii) different scores on all the dice. 

Despite the small number of principles in the basic theory of probability, comparatively simplelooking problems can involve considerable subtlety in their solution. There is no substitute for experience and practice. 

## **M** ean **, V** ariance and **S** tandard **D** eviation 

Imagine a pack of cards with all the jokers and picture cards removed. We are only concerned with the numerical value of the cards. We have four each of all the numbers from one to ten so the pack contains 40 cards. 

The average value, or arithmetic mean, of the numbers on the cards is given by adding them all up and dividing by the total number of cards. Let _xi_ be the number on the _i_ th card and let _N_ be the number of cards. 

**==> picture [205 x 29] intentionally omitted <==**

The arithmetic mean is a parameter of the set of numbers on the cards and it is normally referred to using the symbol µ. It is one measure of the _central tendency_ or _middle value_ of the numbers on the cards. 

Another thing we might want to know is the _spread_ of the values on the cards. One way to measure this is to calculate average of the squared differences between each value and the mean. This is called the variance. 

**==> picture [207 x 29] intentionally omitted <==**

The standard deviation is another measure of spread. It is simply the square root of the variance. It is useful because it has the same dimensions as the original variable (i.e. the numbers on the cards). 

**==> picture [291 x 38] intentionally omitted <==**

14 

## **Example 13** 

It can be shown that for any set of data, at least �1 − 1/ _k_[2][�] × 100% of the data lies within _k_ standard deviations of the mean. 

For the population of numbers on the cards as described in the section above, check that this rule holds for _k_ = 1.2 

## _Answer_ 

For _k_ = 1.2 we have 1 − 1/ _k_[2][�] = 0.3056 so we need to check that at least 30.56% of the data � lies within 1.2 standard deviations of the mean. 

In the previous section we calculated that the mean µ = 5.5 and the standard deviation σ = 2.8723. The range within 1.2 standard deviations of the mean is therefore from 2.0533 to 8.9467, i.e. the numbers from 3 to 8 inclusive. This accounts for 24 cards, or 60% of the data. So more than the required 30.56% of the cards lie within 1.2 standard deviations of the mean. 

## **Exercise 11** 

or explain why it cannot be achieved. 

- (i) 

- (ii) The mean is less than the standard deviation. 

- (iii) The mean is greater than the standard deviation. 

- (iv) The standard deviation is above the variance. 

## **S** ample 

Until now we have assumed that we can see all the cards at once. Now we are going to change the game. Imagine that someone else is holding the cards and allowing us to pick one at random, note its value and then replace it. Using this pick-and-replace process we can view a _sample_ of the cards. This sample can be of any size as the cards are picked at random and replaced. Let us assume that the sample size is _n_ . 

The challenge is to estimate the mean, variance and standard deviation of the original numbers on the cards based only on what we see in the sample. Here are the formulae that enable us to do this. 

**==> picture [346 x 106] intentionally omitted <==**

Notice that the formula for the mean is that same as that used in the previous section to calculate the mean of complete data set, however the formula to estimate the standard deviation is different. There is an _n_ − 1 in the denominator rather than the _N_ we had before. This is because we don’t have the real mean, µ available so we have to use the _estimate_ of the mean based on the sample, i.e. _m_ . This is likely to be slightly better centred in the sample than the true mean (µ) of all the card values, hence the sum of the terms of the form ( _xi_ − _m_ )[2] will be slightly too small. The reduction in the denominator 

15 

from _n_ to _n_ − 1 compensates for this. year course.) 

There is a convenient formula for calculating the estimate of the standard deviation based on the sample. 

**==> picture [236 x 42] intentionally omitted <==**

In the literature, _s_ , the standard deviation of the underlying population estimated from a sample is called the _“sample standard deviation”_ . 

## **Example 14** 

Ten cards are selected individually, noted and replaced in the pack (that has no picture cards, as described above). This gives a sample size _n_ = 10. The values of the cards are: 

**==> picture [85 x 24] intentionally omitted <==**

Estimate the mean and standard deviation of the values in the complete pack based on this sample. 

_Answer_ 

**==> picture [431 x 75] intentionally omitted <==**

## **D** iscrete **P** robability **D** istribution 

Consider again the pack of cards with all the picture-cards removed. There are 40 cards each with an integer value in the range from one to ten. If we consider picking a card, noting its value and then replacing it in the pack we can compute the probability of picking each of the possible values. This 

**==> picture [282 x 169] intentionally omitted <==**

**----- Start of picture text -----**<br>
Probability<br>of value on<br>card<br>P(x)<br>0.1<br>x<br>1 2 3 4 5 6 7 8 9 10<br>Value on the card<br>**----- End of picture text -----**<br>


is a probability distribution. In this case it is a _discrete_ distribution because the cards can only carry certain integer values. Notice that the sum of all the histogram bars is 10 × 0.1 = 1. There are ten possible outcomes and they each have a probability of 1/10. This is called a _uniform_ distribution. 

16 

We can rearrange the formulae for the mean, variance and standard deviation, from the earlier section, to express these parameters in terms of the probability distribution, _P_ ( _x_ ). 

Note that the probability distribution is a property of the population of the numbers on the cards. Knowing the complete probability distribution enables us to calculate the mean µ and the standard deviation σ exactly. Let _x j_ represent each of the _di_ ff _erent_ values that are printed on the cards and _M_ equal the number of these different values. In our example _M_ = 10. 

**==> picture [217 x 128] intentionally omitted <==**

## **Example 15** 

Calculate the standard deviation of the numbers on the cards (as previously discussed), using the formulae based on the probability distribution. 

## _Answer_ 

First we need to calculate the mean. We can see from the histogram that _P_ ( _x j_ ) = 0.1 for all the values on the cards (i.e. for all _j_ ). In this particular case, the values _x j_ are the same numerically as the index _j_ , so we can substitute _x j_ = _j_ . Hence 

**==> picture [162 x 38] intentionally omitted <==**

Now we use this value of µ in the formula for standard deviation. 

**==> picture [275 x 45] intentionally omitted <==**

## **C** ontinuous **P** robability **D** istribution 

We have seen how the diagram of the discrete probability distribution describes the probability of picking each value of card. There were 10 possible values so there were ten bars on the histogram. 

Suppose however we had an random variable with 46 possible outcomes in the range 1–10. In this case we might get a discrete probability distribution such as that shown at the top of the next page on the left. 

This histogram could perhaps describe the probability of being able to buy a particular electronic component at price of _x_ pence, over a period of years when the cost of raw materials has varied. We can see that the manufacturers only choose prices which are multiples of 0.2 pence. The total area in all the histogram bars sums to 1. If we want to work out the probability that we might have got a price between 6 and 7 pence, we just have to add up the area of the histogram bars between 6 and 7. 

17 

**==> picture [481 x 143] intentionally omitted <==**

**----- Start of picture text -----**<br>
Probability  Probability<br>of value  density function<br>P(x) f(x)<br>x x<br>1 2 3 4 5 6 7 8 9 10 1 2 3 4 5 6 7 8 9 10<br>Value Value<br>**----- End of picture text -----**<br>


Suppose that the manufacturers of our electronic component did not choose to keep their prices as multiples of 0.2 pence and were happy to price them at any value. This would result in histogram bars that were so thin and close together that they would form a continuum. This leads to a continuous probability distribution. See the diagram above on the right. 

Here the total area under the curve must be 1 and the probability of _x_ taking a value in the range from (say) 6 to 7 is given by the integral (i.e. area) between 6 and 7. More generally: 

**==> picture [209 x 30] intentionally omitted <==**

It is also possible to calculate the mean (µ) and standard deviation (σ) of a continuous distribution from its probability density function. 

**==> picture [268 x 37] intentionally omitted <==**

## **Example 16** 

**==> picture [438 x 102] intentionally omitted <==**

**----- Start of picture text -----**<br>
Probability<br>Consider a machine that makes widgets which are density function<br>supposed to be a particular length. Unfortunately, f(x)<br>the machine often makes widgets that are slightly too 0.2<br>long; it never makes widgets that are too short. The<br>graph on the right shows the probability density func-<br>tion for the number of millimetres that a widget is too 0.0 x<br>0 1 2 3 4 5 6 7 8 9 10<br>long. Value<br>**----- End of picture text -----**<br>


Calculate the mean and standard deviation of the excess length. What is the probability that a widget is produced with an excess length within one standard deviation from the mean. 

## _Answer_ 

For 0 ≤ _x_ ≤ 10 we can see that _f_ ( _x_ ) = 0.2 − 0.02 _x_ , hence: 

**==> picture [424 x 37] intentionally omitted <==**

So we wish to calculate the probability of an excess length in the range 3.33 − 2.36 to 3.33 + 2.36, which is given by: 

**==> picture [276 x 31] intentionally omitted <==**

18 

## **C** ontinuous **N** ormal **P** robability **D** istribution 

**==> picture [313 x 208] intentionally omitted <==**

**----- Start of picture text -----**<br>
Gaussian or Normal Probability Distribution<br>with zero mean and unit standard deviation<br>0.4<br>0.35<br>0.3<br>0.25<br>0.2<br>0.15<br>0.1<br>0.05<br>0<br>−4 −3 −2 −1 0 1 2 3 4<br>Value: z<br>Probability density: P(z)<br>**----- End of picture text -----**<br>


The Normal distribution is a symmetric distribution with two parameters, its mean µ and standard deviation σ. An example is illustrated here. It is a continuous distribution and the total area under the curve is 1. The formula for this curve is 

**==> picture [161 x 84] intentionally omitted <==**

It is difficult to evaluate integrals of the sort we did in Example 16 using the probability density function of the Normal distribution. Tables are therefore available and functions are built into Matlab and Octave to perform these calculations. 

In general, if you add together a sufficient number (say 30), of independent random variables that are identically distributed, the sum will conform to the Normal distribution. This is called the “central limit theorem”. 

## **Important application: experimental data analysis** 

Consider a laboratory experiment that results in a single real output _x_ , each time that we perform it. In theory, it should produce the same output each time but in practice _x_ varies slightly because of noise in the measurement system. 

If we repeat the experiment _n_ times and average the result ( _x_ = _m_ =[�] _[n] i_ =1 _[x][i]_[/] _[n]_[) then this average,] _x_ , is itself a single sample from a random distribution. (If we ran the experiment a further _n_ times then the average of these results would give us a second sample of _x_ which would not, in general, be the same as the first.) We can say the following things about the distribution of _x_ : 

- Provided _n_ > 30 it is reasonable to assume that _x_ is Normally distributed. 

- The standard deviation of _x_ will be a factor of[√] _n_ less than the standard deviation of the original experimental data. Hence: 

**==> picture [389 x 83] intentionally omitted <==**

19 

If it is fair to assume that the error in the original experimental data is unbiased, then the standard deviation of _x_ gives us useful information about the error it is likely to contain. Let _s_ ( _x_ )[be our estimate] of the standard deviation of _x_ . 

50% of the time, _x_ will lie within 0.67 _s_ ( _x_ ) of the true value. 68% of the time, _x_ will lie within _s_ ( _x_ ) of the true value. 95% of the time, _x_ will lie within 2 _s_ ( _x_ ) of the true value. 99.73% of the time, _x_ will lie within 3 _s_ ( _x_ ) of the true value. 

We can thus use the value of _s_ ( _x_ )[to calculate a range within which the true experimental result will] lie with a particular probability, for example P(true result in range _x_ ± 2 _s_ ( _x_ )[)][ =][ 0][.][95.] 

## **Example 17** 

An experiment is performed and a sequence of 30 readings are recorded. 

|2.8479|2.8613|3.2563|2.8381|2.7526|3.0429|3.4022|3.0051|3.0617|2.8124|
|---|---|---|---|---|---|---|---|---|---|
|3.3348|3.0250|3.1060|2.8096|3.1708|3.0778|2.7688|3.0079|2.9099|3.0218|
|2.9499|2.9620|2.7934|2.9353|3.1533|3.3489|2.7679|3.4755|3.3052|3.0337|



The experimental error is believed to be unbiased. Calculate your best estimate of the true outcome of the experiment. Estimate the range within which there is a 95% chance that the true experimental result will lie. 

## _Answer_ 

Our estimate of the experimental outcome is the mean of these values _x_ = 3.0279. 

Our estimate of the standard deviation of the experimental data is 0.2036, hence our estimate of the standard deviation of _x_ is given by 0.2036/ √30 = 0.0372. 

We would expect the true experimental result to have a 95% chance of lying within two standard deviations from the mean, i.e. in the range 2.9536 to 3.1023. 

## **Exercise 12** 

For the data in Example 17, estimate the range within which there is a 50% chance that the true experimental result will lie. 

The remaining sections of this document are:- 

Appendix A Solutions to the exercises in the text Appendix B Further Worked Examples Appendix C Questions to be done for supervision (there are no solutions to these in this document). 

20 

## **A** ppendix **A S** olutions to exercises in the text 

**N.B.** _x_ !, _nCr_ and _nPr_ appear as buttons on standard calculators. 

**==> picture [305 x 74] intentionally omitted <==**

## 2. Outcomes are best listed as a table:- 

**==> picture [264 x 82] intentionally omitted <==**

There are 36 outcomes and 5 ( 5 1, 4 2, 3 3, 2 4, 1 5 ) result in a total of 6. _P_ (total = 6) =[5] 

36[.] 

3. Let _E_ = _set_ which pass the electrical and _M_ = _pass mechanical_ 

**==> picture [214 x 230] intentionally omitted <==**

**----- Start of picture text -----**<br>
M<br>a<br>E<br>50<br>15<br>M<br>100<br>M<br>b<br>50<br>E<br>c<br>M<br>(i) This is  a . Prob = [35]<br>100<br>**----- End of picture text -----**<br>


The data given is displayed on the branching diagram. Since there are 50 cars in group E, 35 must take branch _a_ . Since 62 pass the mechanical test, then the number taking branch _b_ = 62 − 35 = 27. Finally the number taking branch _c_ = 50 − 27 = 23. 

**==> picture [230 x 25] intentionally omitted <==**

(iii) Number failed = 50 (all of _E_[¯] ) + 15 ( _M_ ∩ _E_[¯] ) = 65 . If a car has failed, it is one of these 65. 15 of these fail the mechanical test only. Therefore, required probability =[15][3] 65[=] 13[.] 

21 

4. The events - obtain a six on die _n_ - are _not exclusive_ and instances of 6’s occuring on more than one dice are counted (at least) twice by simply adding the probabilities. Since Consider the probability of throwing a 6 with the first two dice. 

**==> picture [165 x 12] intentionally omitted <==**

**==> picture [455 x 38] intentionally omitted <==**

The correct argument is: 

P( at least one 6 ) = 1 - P(no sixes) 

and throwing no six on each of the dice are _independent events_ (probabilities multiply). 6 5 So P(no six on 1) =[5] 6[⇒][P(no sixes) on 6][ =] 6 = 0.335. P(at least one) = 0.665. � � 5. 

**==> picture [484 x 215] intentionally omitted <==**

**==> picture [332 x 26] intentionally omitted <==**

**==> picture [350 x 45] intentionally omitted <==**

**==> picture [264 x 108] intentionally omitted <==**

**==> picture [221 x 26] intentionally omitted <==**

22 

8. The letters of CHEMISTRY form 9 distinct letters. rangements of CHEMISRY ⇒ Number = 8! (8 choices for first, 7 for second, ...) 

9. (i) 4 people to be arranged on 6 seats. The order matters, therefore, number =6 _P_ 4 = 360 . (ii) 1 brother has 6 choices of seat. The position of the other one is then fixed. The remaining two members of the family select 2 from 4 (in which the order matters). The number of ways to do this is 4 _P_ 2 = 12. 

The total number of ways of seating the family in this manner = 6 × 12 = 72. 

10. (i) P(at least 2 sixes) = P(2 sixes) + P(3 sixes). 

**==> picture [130 x 33] intentionally omitted <==**

- P(2 sixes) = no of ways of choosing the dice which isn’t the six 

   - × probability it isn’t a six × probability other 2 are sixes 

2 1 = 3 ×[5] 6[×] 6 = 0.0694 � � 

- So P(at least two sixes) = 0.074 Aliter: 

Number of ways of throwing three sixes = 1 

Number of ways of throwing 2 sixes = 

Number of ways of choosing the die which is not 6 

- × Number of choices for a number which isn’t six 

= 3 × 5 

Total Number of Throws = 6[3] . Required Probability =[1][+][3][×][5] . 6[3] 

**==> picture [304 x 72] intentionally omitted <==**

- 11(i) In this case we need four small numbers and a single large number to give a high overall mean. For example: 1, 1, 1, 1, 46 which have a mean of 10. 

- (ii) The mean can take on any value, large or small, because the numbers can be negative. The population: −3, −1, 0, 1, 3 has a mean of zero and a standard deviation of 2. 

- (iii) We can produce a population with a mean greater than the standard deviation by using the answer to the previous part and adding 3 to each number. This will result in a mean of 0 + 3 = 3 and the same standard deviation as before. The answer is therefore: 0, 2, 3, 4, 6 which has µ = 3 and σ = 2. 

- (iv) The standard deviation is the square root of the variance and both are always non-negative. To get σ > σ[2] we require σ < 1. A suitable population is therefore: −1, −1, 0, 1, 1 which has variance σ[2] = 0.8 and standard deviation σ = 0.8944. 

12. For the data in Example 17 the standard deviation of the distribution of _x_ is given by _s_ ( _x_ )[=] 0.0372. For 50% of the time, the true value will be within 0.67 _s_ ( _x_ )[of the mean] _x_ = 3.0279. Hence we want the range _x_ − 0.67 _s_ ( _x_ )[to] _x_ + 0.67 _s_ ( _x_ )[which works out to be 3.0030 to 3.0528.] 

23 

## **A** ppendix **B** 

## **F** urther **W** orked **E** xamples 

The questions in this section can be used as worked examples, in which case you should read through them carefully. They can also be used as a set of further exercises, in which case attempt each question, or at least think about how you would go about solving it, before working through the solution. 

**N.B.** _x_ !, _nCr_ and _nPr_ appear as buttons on standard calculators. 

1. A well shuffled pack of 52 playing cards is dealt out to four players, each receiving thirteen cards. Show that the probability that a particular player receives the four aces is 0.0026. How many deals are necessary in order that the probability of a particular player receiving all four aces at least once exceeds 0.5 ? 

_Answer_ 

**==> picture [355 x 50] intentionally omitted <==**

Player with 4 aces has 9 cards from amongst the other 48. 

**==> picture [153 x 28] intentionally omitted <==**

The probability of not getting the 4 aces in one deal is 1 − 0.00264 = 0.99736 Probability of not getting 4 aces in N deals (considered independent) = 0.99736 _[N]_ Probability of getting 4 aces at least once in N deals = 1 − 0.99736 _[N]_ To ensure that this is greater than 0.5, we need 

**==> picture [91 x 12] intentionally omitted <==**

**==> picture [265 x 12] intentionally omitted <==**

2. Find how many teams of two pairs (1st and 2nd), each pair consisting of a man and a woman, can be chosen to represent a club at a badminton match, if these pairs are chosen from five men and three women. 

_Answer_ 

The team is _M_ 1 _W_ 1 : _M_ 2 _W_ 2 . 

To select the men, we need to select _order matters_ . This can be done in 5 _P_ 2 ways. The women can similarly be selected in 3 _P_ 2. If the selection of men and women is independent, then the total number of ways of selecting the team is 

**==> picture [119 x 12] intentionally omitted <==**

24 

3. My parents are celebrating their golden wedding anniversary and we are going to have a big family dinner for them at home. The dining-table will seat only 12, but there are 17 members of the family (including us) who live near enough to be invited. Ignoring any restrictions on choice, in how many ways can I invite 12 members of the family? 

Of course, I must invite my parents, and my brother and I must be there; in how many ways can I now invite 12 ? 

Two of the 17 are the dreaded Aunty Joyce and her husband Reg. If I invite her, I must invite him also. Taking this into account, in how many ways can I now invite everyone ? 

round dinner table. I have to be seated nearest to the kitchen. In how many ways can we all sit down to dinner? 

After much debate we have decided to invite Reg and Joyce. They are such a nuisance that it would be best to sit them down together (but Reg must not be next to me!). In how many ways can the party now be seated ? 

## _Answer_ 

Order doesn’t matter. Therefore 12 can be invited in 17 _C_ 12 = 6188. 

Four individuals are determined and 8 from the other 13 can come. Number of ways =13 _C_ 8 = 1287. 

11 _C_ 6 = 462. 

11 _C_ 8 = 165. Thus total = 462 + 165 = 627 

Table is round. I sit nearest to the kitchen. The other 11 can be seated in 11! ways (order matters). Some people would say[11!] 2[(if mirror image seating plans are counted as the same).] 

My seat determined, 9 choices for UR, 2 choices for AJ, then 9! ways for the rest. i.e. 18 × 9! (or 9 × 9! if mirror images not counted as different). 

4. In a game of bridge the pack of 52 cards is shared equally between four players. What is the probability that a particular player has no picture cards (Jacks, Queens, Kings )? 

## _Answer_ 

The total number of hands that the player can hold = the number of ways of choosing 13 cards from 52 (in which the order does not matter) =52 _C_ 13. 

Now 

**==> picture [357 x 34] intentionally omitted <==**

If the player has no picture cards then the cards dealt must all be chosen from the group of 40. This can be done in 40 _C_ 13 ways. The probability that a particular player has no picture cards is thus 

**==> picture [313 x 29] intentionally omitted <==**

25 

5. I have a box of chocolates with 10 different chocolates in it. Of these, there are 6 which I particularly like. However, I intend to offer my three friends one chocolate each before I eat the rest. How many different selections of chocolates can I be left with after my friends have chosen ? Show that 36 of these selections leave me with exactly 5 chocolates which I particularly like. How many selections leave me with (i) all 6; (ii) exactly 4; and (iii) exactly 3 of the chocolates which I particularly like? 

Assuming that my friends choose at random, what is the most likely outcome and what is the probability of that outcome? 

## _Answer_ 

After friends have chosen, there are 7 out of the original 10 left. Order doesn’t matter. Therefore the number of selections =10 _C_ 7 = 120. 

**==> picture [474 x 31] intentionally omitted <==**

**----- Start of picture text -----**<br>
7 = 3 I like + 4 or 4 I like + 3 or 5 I like + 2 or 6 I like + 1<br>**----- End of picture text -----**<br>


Number of ways of choosing these are 

**==> picture [388 x 84] intentionally omitted <==**

6 A multiple-choice exam has 10 questions. Each question has 3 possible ’answers’ of which only 1 is correct. A candidate attempts the exam using pure guesswork. Find the probabilities that the candidate obtains 

(i) exactly 2 correct answers, (ii) not more than 2 correct answers. What is the most likely number of correct answers and the probability that the candidate just achieves this number ? 

## _Answer_ 

(i) The 2 correct questions can be chosen from the 10 in 10 _C_ 2 ways. 

2 1 The probability that these two questions will be answered correctly = 3 � � 

**==> picture [288 x 32] intentionally omitted <==**

2 8 1 2 The probability of getting these 2 right and the other 8 wrong, therefore, = assuming the 3 3 � � � � guesses for the answers are made independently (hence multiply the probabilities). This probability is appropriate for each possible selection of two questions (and each selection is an exclusive event, therefore add the probabilities). The required probability is, therefore, 

**==> picture [193 x 32] intentionally omitted <==**

(ii) If not more than 2 are answered correctly, number correct can be 0, 1 or 2. Required probability is, by exactly similar reasoning, 

**==> picture [369 x 32] intentionally omitted <==**

26 

_r_ 10− _r_ 1 2 (iii) Probability of getting _r_ correct = _P_ ( _r_ ) =10 _Cr_ 3 3 � � � � 

This increases with r all the time that _P_ ( _r_ + 1) > _P_ ( _r_ ). 

**==> picture [385 x 73] intentionally omitted <==**

1 Thus _P_ ( _r_ + 1) > _P_ ( _r_ ) until[10][−] _[r]_[10][−] _[r]_[ <][ 2] _[r]_[ +][2][ ⇒] _[r]_[ >][ 2][.][67.] _r_ + 1 2[<][ 1 i.e.] Thus _P_ (2 + 1) > _P_ (2), but _P_ (3 + 1) < _P_ (3). _r_ = 3 is thus most likely. 

**==> picture [332 x 32] intentionally omitted <==**

27 

**A** ppendix **C** 

**FIRST YEAR** 

## **Engineering** 

## **Part 1A Paper 4: Mathematics** 

## **Examples Paper 9 - Probability** 

(Elementary exercises are marked †, problems of Tripos standard ∗ ) 

**N.B.** _x_ !, _nCr_ and _nPr_ appear as buttons on standard calculators. 

- 1† Find the number of integers between 1000 and 4000 which can be formed using the digits 1,2,3,4 

      - (i) if each digit may be used only once, 

      - (ii) if each digit may be used more than once. 

- 2† How many odd numbers can be formed from the digits 2,3,4,5,6 and 7 using each digit once and once only ? 

- 3† The probability that a January night will be icy in Cambridge is 0.25. On an icy night the probability of an accident on Castle Hill is 0.04, and 0.01 on non-icy nights. What is the probability that 

      - (i) 13th January will be icy and there will be an accident on Castle Hill 

      - (ii) there will be an accident on 13th January. 

- 4 Show that the probability that a point, selected at random along a line of unit length, is closer to the centre of the line than to either of the ends is[1][[.]] 

         - 2[[.]] 

   - Show that the probability that a point, selected at random inside a circle, is closer to the centre of the circle than to the circumference is[1] 4[.] 

Points are selected at random inside the circle until a point is closer to the centre than to the circumference. What is the probability that 

- (a) exactly three points are selected 

- (b) no more than three points are selected ? 

How many points need to be selected so that there is a probability of at least 0.85 that at least one point is closer to the centre than to the circumference ? 

- 5 In Camelot it never rains on Friday, Saturday, Sunday or Monday. The probability that it rains on a given Tuesday is[1][For][each][of][the][remaining][two][days,][Wednesday][and][Thursday,] 5[.] 

- the conditional probability that it rains, given that it rained the previous day, is α, and the conditional probability that it rains, given that it did not rain the previous day, is β . (a) Show that the (unconditional) probability of rain on a given Wednesday is[1] �α + 4β�, and 5 

- find the probability of rain on a given Thursday. 

   - (b) If X is the event that, in a randomly chosen week, it rains on Thursday, Y is the event that it rains on Tuesday, and _Y_[¯] is the event that it does not rain on Tuesday, show that 

_P_ ( _X_ | _Y_ ) − _P_ ( _X_ | _Y_[¯] ) = (α − β)[2] . 

28 

   - (c) Explain the implications of the case α = β . 

- 6 For the game of bridge each of 4 players gets 13 cards from a pack of 52. Taking account of the different ways in which the hands can be distributed amongst the 4 players, how many different deals are there ? 

- 7 Show that the probability of drawing 13 cards at random from a pack of 52 and having no spades in that hand is 0.0128. Explain why the probability of having at least one suit missing is approximately 4 times this. 

- 8† They while away their time waiting for a lecture by tossing them all once. What is the probability that they will both toss the same number of tails ? 

- 9† In a well-known game you have to decide which your opponent is going to choose: ’Paper’, ’Stone’ or ’Scissors’. If you guess entirely at random, what is the probability that you are right exactly 5 times out of 15 ? 

10 A coin is tossed ten times. 

- (i) What is the probability of it coming down heads 5 times and tails 5 times ? 

- (ii) Which is the more likely: exactly 7 heads or more than 7 heads ? 

Verify your answers by tossing a coin ten times and counting the number of heads. Repeat the experiment 100000 times and record the frequencies of the various numbers of heads. If you do not have time for 100000 repetitions, you could alternatively write a Matlab/Octave program to simulate the experiments.[1] 

- 11 A certain strain of rabbit produces offspring in equal ratio male to female. One third of the male offspring and one half of the female offspring are black. In a litter of 5 offspring, what is the probability that 

   - (i) exactly 2 offspring will be male; 

   - (ii) less than 4 offspring will be female; 

In a litter of 4 offspring, what is the probability that there will be exactly 2 male offspring which are not black ? 

- 12∗ A bag P contains 3 red balls. A second bag Q contains 2 red balls and 3 black balls. 

   - (a) A bag is chosen at random and one ball is withdrawn. Find the probability that this ball is red. 

This ball remains outside the bag. 

- (b) A bag is again chosen at random (it is not known whether this is the same bag as before or not) and one ball is withdrawn. Find the joint 

probability that both this ball and the one previously withdrawn are red. 

> 1Hint: code for doing this can be downloaded from http://mi.eng.cam.ac.uk/˜rwp/Maths/eg. The code comes in a file called q10.m. Save this in a folder somewhere, start Matlab/Octave from the same folder (or use the “cd” command to navigate to that folder), then type “q10” to run the code. Use a text editor to change the number of experiments near the top of the file q10.m, then run the code again. 

29 

(c) If they are both red, what is the probability that bag P was used on both occasions ? 

- 13 Consider a special pack of ten cards contains the following values: one ace, two twos, three threes and four fours. 

   - (i) What is the mean value of this population of ten values? 

   - (ii) What is the standard deviation of this population of ten values? 

   - (iii) Twelve times I pick a card randomly from this pack, note its value and replace it. I get the following values: 3, 4, 4, 2, 3, 1, 3, 3, 4, 4, 3, 4. Use this sample to estimate the mean and standard deviation of the population of values on the cards. 

- 14 An experiment is performed 100 times and separate values _xi_ are recorded for _i_ equals 1 to 100. The researcher reports that[�][100] _i_ =1 _[x][i]_[ =][ 25][,][545][.][1678 and][ �][100] _i_ =1 _[x]_[2] _i_[=][ 6][,][530][,][839][.][6114] Estimate a range in which you are 99.73% sure that the true experimental result lies. 

## **Answers** 

- 1 (i) 18 (ii) 192 2 360 3 (i) 0.01 (ii) 0.0175 4 (a)[9] (b)[37] 7 points 64 64 

- 5 (a) β +[(][α][−][β][)(][α][+][4][β][)] 5 

- 6 5.4 × 10[28] 7 

- 8 32 

- 9 0.214 10 (i) 0.246 (ii) 7 heads 11 (i) 0.31 (ii) 0.81 0.30 12 (a)[7] (b)[19] (c)[10] 10 40 19 

- 13 (i) 3, (ii) 1, (iii) 3.1667, 0.9374 

- 14 253.26 to 257.64. 

30 

