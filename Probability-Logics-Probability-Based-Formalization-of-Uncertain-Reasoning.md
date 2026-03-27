## Zoran Ognjanović · Miodrag Rašković Zoran Marković 

# Probability Logics Probability-Based Formalization of Uncertain Reasoning 

Probability Logics 

## Zoran Ognjanović • Miodrag Rašković Zoran Marković 

Probability Logics Probability-Based Formalization of Uncertain Reasoning 

123 

Zoran Ognjanović Mathematical Institute of the Serbian Academy of Sciences and Arts Belgrade Serbia 

Zoran Marković Mathematical Institute of the Serbian Academy of Sciences and Arts Belgrade Serbia 

Miodrag Rašković Mathematical Institute of the Serbian Academy of Sciences and Arts Belgrade Serbia 

ISBN 978-3-319-47011-5 ISBN 978-3-319-47012-2 (eBook) DOI 10.1007/978-3-319-47012-2 

Library of Congress Control Number: 2016953324 

© Springer International Publishing AG 2016 

This work is subject to copyright. All rights are reserved by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed. 

The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use. 

The publisher, the authors and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, express or implied, with respect to the material contained herein or for any errors or omissions that may have been made. 

Printed on acid-free paper 

This Springer imprint is published by Springer Nature The registered company is Springer International Publishing AG The registered company address is: Gewerbestrasse 11, 6330 Cham, Switzerland 

## Preface 

The problems of representing, and working with, uncertain knowledge are ancient problems dating, at least, from Leibnitz, and later explored by a number of dis— tinguished scholars Jacob Bernoulli, Abraham de Moivre, Thomas Bayes, Johann Heinrich Lambert, Pierre-Simon Laplace, Bernard Bolzano, Augustus De Morgan, George Boole, just to name a few of them. In the last decades there is a growing interest in the field connected with applications to computer science and artificial intelligence. Researchers from those areas have studied uncertain reasoning using different tools, and have used many methods for reasoning about uncertainty: Bayesian network, non-monotonic logic, Dempster–Shafer Theory, possibilistic logic, rule-based expert systems with certainty factors, argumentation systems, etc. 

Some of the proposed formalisms for handling uncertain knowledge are based on probability logics. The present book grew out a sequence of papers on probability logics written by the authors since 1985. Also, some of our papers, from 2001 onwards, were coauthored by (in alphabetical order): Branko Boričić, Tatjana Davidović, Dragan Doder, Radosav Đorđević, Silvia Ghilezan, John Grant, Nebojša Ikodinović, Angelina Ilić Stepić, Jelena Ivetić, Dejan Jovanović, Ana KaplarevićMališić, Ioannis Kokkinis, Jozef Kratica, Petar Maksimović, Bojan Marinković, Uroš Midić, Miloš Milovanović, Miloš Milošević, Nenad Mladenović, Aleksandar Perović, Nenad Savić, Tatjana Stojanović, Thomas Studer, Siniša Tomović. Two chapters in this book, five and six, are written in collaboration with Aleksandar Perović, Dragan Doder, Angelina Ilić Stepić, and Nebojša Ikodinović. 

Although the earliest of those papers were motivated by the work of H.J. Keisler on probability quantifiers, our focus in this book is on latter results about probability logics with probability operators. The aim of this book is to provide an introduction to probability logic-based formalization of uncertain reasoning. So, our primary interest is related to mathematical techniques for infinitary probability logics used to obtain results about proof-theoretical and model-theoretical issues: axiomatizations, completeness, compactness, decidability, etc., including solutions of some problems from literature. This text might serve as a base for further research projects and as a reference text for researchers wishing to use probability 

v 

vi 

Preface 

logic, but also as a textbook for graduate logic courses. An extensive bibliography is provided to point to related works. 

The authors would like to thank to all collaborators and also to acknowledge the support obtained from the Ministry of science, Ministry of Science, Technology and Development, and Ministry of Education, Science and Technological Development of the Republic of Serbia that provided us with partial funding under grants ON0401A and ON04M02 (1996–2000), ON1379 (2002–2005), ON144013 (2006–2010), ON174026 and III044006 (2011–2016). 

Belgrade, Serbia 

Zoran Ognjanović Miodrag Rašković Zoran Marković 

## Contents 

|1|Introduction. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|Introduction. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|1|
|---|---|---|---|
||1.1|What Is this Book About: Consequence Relations||
|||and Other Logical Issues . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|1|
||1.2|Finiteness Versus Infniteness. . . . . . . . . . . . . . . . . . . . . . . . . . . . .|3|
|||1.2.1<br>ω-rule . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|4|
|||1.2.2<br>Infnitary Languages . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|5|
|||1.2.3<br>Hyperfnite Numbers and Infnitesimals . . . . . . . . . . . . . . .|5|
|||1.2.4<br>Admissible Sets. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|7|
|||1.2.5<br>Ranges of Probability Functions . . . . . . . . . . . . . . . . . . . . .|9|
||1.3|Modal Logics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|9|
||1.4|Kolmogorov’s Axiomatization of Probability||
|||and Probability Logics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|11|
||1.5|An Overview of the Book . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|12|
||References. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .||14|
|2|History. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .||19|
||2.1|Pre-leibnitzians. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|20|
||2.2|Leibnitz . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|21|
||2.3|Jacob Bernoulli. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|24|
||2.4|Probability and Logic in the Eighteenth Century . . . . . . . . . . . . . .|29|
|||2.4.1<br>Abraham de Moivre . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|29|
|||2.4.2<br>Thomas Bayes. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|31|
|||2.4.3<br>Johann Heinrich Lambert . . . . . . . . . . . . . . . . . . . . . . . . . .|33|
||2.5|Laplace and Development of Probability and Logic||
|||in the Nineteenth Century. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|35|
|||2.5.1<br>Laplace. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|35|
|||2.5.2<br>Bernard Bolzano, Augustus de Morgan,||
|||Antoine Cournot. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|37|
|||2.5.3<br>George Boole . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|40|
|||2.5.4<br>J. Venn, H. MacColl, C. Peirce, P. Poretskiy . . . . . . . . . . .|43|



vii 

viii 

Contents 

||2.6|Rethinking the Foundations of Logic and Probability||
|---|---|---|---|
|||in the Twentieth Century . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|47|
|||2.6.1<br>Logical Interpretation of Probability . . . . . . . . . . . . . . . . . .|48|
|||2.6.2<br>Subjective Approach to Probability. . . . . . . . . . . . . . . . . . .|51|
|||2.6.3<br>Objective Probabilities as Relative Frequencies||
|||in Infnite Sequences. . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|54|
|||2.6.4<br>Measure-Theoretic Approach to Probability . . . . . . . . . . . .|56|
|||2.6.5<br>Other Ideas . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|60|
||2.7|1960s: And Finally, Logic . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|62|
|||2.7.1<br>Probabilities in First-Order Settings. . . . . . . . . . . . . . . . . . .|63|
|||2.7.2<br>Probability Quantifers. . . . . . . . . . . . . . . . . . . . . . . . . . . . .|64|
|||2.7.3<br>Probabilities in Modal Settings . . . . . . . . . . . . . . . . . . . . . .|66|
|||2.7.4<br>Probabilistic Logical Entailment . . . . . . . . . . . . . . . . . . . . .|68|
||References. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .||69|
|3|LPP2, a Propositional Probability Logic Without Iterations|||
||of Probability Operators. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .||77|
||3.1|Syntax and Semantics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|78|
|||3.1.1<br>Syntax. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|78|
|||3.1.2<br>Semantics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|79|
|||3.1.3<br>Atoms. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|81|
||3.2|Complete Axiomatization. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|82|
||3.3|Non-compactness . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|84|
||3.4|Soundness and Completeness. . . . . . . . . . . . . . . . . . . . . . . . . . . . .|86|
|||3.4.1<br>Soundness. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|86|
|||3.4.2<br>Completeness . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|87|
|||3.4.3<br>The Role of the Infnitary Rule. . . . . . . . . . . . . . . . . . . . . .|94|
|||3.4.4<br>Completeness for Other Classes of Models. . . . . . . . . . . . .|95|
||3.5|Decidability and Complexity . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|97|
||3.6|A Heuristic Approach to the LPP2;Meas-Satisfability||
|||Problem PSAT . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|98|
|||3.6.1<br>Other Heuristics for PSAT and Similar Problems. . . . . . . .|107|
||References. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .||107|
|4|Probability Logics with Iterations of Probability Operators . . . . . . .||109|
||4.1|Introduction . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|110|
||4.2|Syntax and Semantics of LFOP1 . . . . . . . . . . . . . . . . . . . . . . . . . .|110|
|||4.2.1<br>Syntax. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|110|
|||4.2.2<br>Semantics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|111|
||4.3|Axiom System AxLFOP1. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|113|
||4.4|Soundness and Completeness. . . . . . . . . . . . . . . . . . . . . . . . . . . . .|114|
|||4.4.1<br>Semantical Consequences . . . . . . . . . . . . . . . . . . . . . . . . . .|116|
|||4.4.2<br>Completeness for Other Classes of Measurable||
|||First-Order and Propositional Models . . . . . . . . . . . . . . . . .|117|



ix 

Contents 

||4.5|Modal Logics Versus Probability Logics . .|. . . .|. . . . . . . . . . . . . .|118|
|---|---|---|---|---|---|
||4.6|(Un)decidability . . . . . . . . . . . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|121|
|||4.6.1<br>The First-Order Case. . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|121|
|||4.6.2<br>The Propositional Case. . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|122|
||4.7|A Discrete Linear-Time Probabilistic Logic|. . . .|. . . . . . . . . . . . . .|125|
|||4.7.1<br>Semantics . . . . . . . . . . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|126|
|||4.7.2<br>Axiomatization . . . . . . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|127|
||References. . . . . . . . . . . . . . . . . . . . . . . . . . . . . .||. . . .|. . . . . . . . . . . . . .|130|
|5|Extensions of the Probability Logics LPP2 and||LFOP1 . . . . . . . . . . .||133|
||5.1|Generalization of the Completeness-Proof Technique. . . . . . . . . . .|||134|
||5.2|Logic LPPFrðnÞ<br>2<br>. . . . . . . . . . . . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|135|
||5.3|Logic LPPA;ω1;Fin<br>2<br>. . . . . . . . . . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|137|
||5.4|Probability Operators of the Form QF . . . .|. . . .|. . . . . . . . . . . . . .|141|
|||5.4.1<br>Complete Axiomatization . . . . . . . .|. . . .|. . . . . . . . . . . . . .|141|
|||5.4.2<br>Decidability. . . . . . . . . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|142|
|||5.4.3<br>The Lower and the Upper Hierarchy. . . .||. . . . . . . . . . . . . .|143|
|||5.4.4<br>Representability. . . . . . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|144|
|||5.4.5<br>The Upper Hierarchy . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|147|
|||5.4.6<br>The Lower Hierarchy . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|149|
||5.5|Qualitative Probabilities . . . . . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|151|
||5.6|An Intuitionistic Probability Logic . . . . . . .|. . . .|. . . . . . . . . . . . . .|152|
|||5.6.1<br>Semantics . . . . . . . . . . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|153|
|||5.6.2<br>Axiomatization, Completeness, Decidability . . . . . . . . . . . .|||154|
||5.7|Logics with Conditional Probability Operators. .||. . . . . . . . . . . . . .|156|
|||5.7.1<br>A Logic LPCP<br>½0;1�QðεÞ;�<br>2<br>with Approximate||Conditional||
|||Probabilities . . . . . . . . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|156|
|||5.7.2<br>Axiomatization . . . . . . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|157|
||5.8|Polynomial Weight Formulas. . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|158|
||5.9|Logics with Unordered or Partially Ordered|Ranges. . . . . . . . . . . .||159|
|||5.9.1<br>A Logic for Reasoning About p-adic Valued||||
|||Probabilities . . . . . . . . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|160|
||5.10|Other Extensions . . . . . . . . . . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|162|
||References. . . . . . . . . . . . . . . . . . . . . . . . . . . . . .||. . . .|. . . . . . . . . . . . . .|162|
|6|Some Applications of Probability Logics. . . . .||. . . .|. . . . . . . . . . . . . .|165|
||6.1|Nonmonotonic Reasoning and Probability Logics . . . . . . . . . . . . .|||165|
|||6.1.1<br>System P and Rational Monotonicity . . .||. . . . . . . . . . . . . .|165|
|||6.1.2<br>Modeling Defaults in LPCP<br>½0;1�QðεÞ;�<br>2|. . . .|. . . . . . . . . . . . . .|166|
|||6.1.3<br>Approximate Defaults and LPCP<br>½0;1�QðεÞ;�<br>2||. . . . . . . . . . . . . .|173|
||6.2|Logic for Reasoning About Evidence. . . . .|. . . .|. . . . . . . . . . . . . .|175|
|||6.2.1<br>Evidence. . . . . . . . . . . . . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|175|
|||6.2.2<br>Axiomatizing Evidence. . . . . . . . . .|. . . .|. . . . . . . . . . . . . .|178|



Contents 

x 

||6.3<br>Formalization of Human Thinking Processes in LQp. . . . . . . . . . . .|180|
|---|---|---|
||6.4<br>Other Applications . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|183|
||References. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|184|
|7|Related Work . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|187|
||7.1<br>Papers on Completeness of Probability Logics. . . . . . . . . . . . . . . .|187|
||7.2<br>Papers on (Infnitary) Modal Logics. . . . . . . . . . . . . . . . . . . . . . . .|194|
||7.3<br>Papers on Temporal Probability Logics . . . . . . . . . . . . . . . . . . . . .|194|
||7.4<br>Papers on Applications of Probability Logics. . . . . . . . . . . . . . . . .|195|
||7.5<br>Books About Probability Logics. . . . . . . . . . . . . . . . . . . . . . . . . . .|196|
||References. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|197|
|Appendix A: General Notions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .||201|
|Index . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .||209|



## General Notations and Conventions 

N The set of all natural numbers 0, 1, 2, … Z The set of all integers 0, 1, 2, –1, 2, –2, … Q The set of all rational numbers R The set of all real numbers C The set of all complex numbers �N The nonstandard set of natural numbers �R The set of hypereal numbers QðεÞ Hardy field ½0; 1�Q The unit interval of rational numbers ð0; 1ÞQ The open unit interval of rational numbers ½0; 1�QðεÞ The unit interval of Hardy field PðWÞ The power set of the set W jWj The cardinality of the set W SubfðΦÞ The set of all subformulas of the formula Φ T � Φ The formula Φ is a semantical consequence of the set of formulas T T ‘ Φ The formula Φ is a syntactical consequence of the set of formulas T iff If and only if wrt. With respect to 

xi 

## **Chapter 1 Introduction** 

**Abstract** This introduction gives an overview of some fields of mathematical logic and underlying principles ( _ω_ -rule, _Lω_ 1 _ω_ , nonstandard analysis, admissible sets, modal logics) that are used in the rest of the book. Particularly, it provides motivation for various applications of infinitary means in obtaining the presented results. A comparison between the mainstream approach to mathematical theory of probability based on Kolmogorov’s axioms and probability logics is given. Finally, the organization of the book is presented. 

## **1.1 What Is this Book About: Consequence Relations and Other Logical Issues** 

A significant part of mathematical logic explores consequence relations, i.e., derivations of some formulas from other formulas. In that business, it is assumed that mathematical logic should be as reliable as possible. In the first place, it means that a precise definition of a symbolic language in which formulas are formed should be given. Furthermore, semantics should be associated to the language, giving the meaning to building blocks of formulas: atomic formulas, logical connectives, and quantifiers. One can, as suitable instruments, introduce the notions of models and satisfiability relations so that a formula _A_ is a semantical consequence of a (possibly empty) set of formulas _T_ if _A_ is satisfied (in a model, or, alternatively, in a world from a model) whenever all formulas from _T_ are satisfied (in that model, or in that world). Simultaneously, inferences can be studied by means of an axiom system (consisting of axioms and inference rules) where the notion of proof should be determined yielding the notion of syntactical consequence. 

A bridge which connects those semantical and syntactical approaches can be established by the soundness and completeness theorems. The usual forms of those theorems are: 

- the weak (or simple) completeness: a formula is consistent iff it is satisfiable (i.e., a formula is valid iff it is provable), or 

© Springer International Publishing AG 2016 Z. Ognjanovi´c et al., _Probability Logics_ , DOI 10.1007/978-3-319-47012-2_1 

1 

1 Introduction 

2 

- the strong (or extended) completeness: a set of formulas is consistent iff it is satisfiable (a formula is a syntactical consequence of a set of formulas iff it is a semantical consequence of that set). 

While the former statement follows trivially from the latter, the opposite direction is not straightforward. In classical propositional and first-order logics these theorems are equivalent, thanks to a significant property formulated as: 

- the compactness theorem: a set of formulas is satisfiable iff every finite subset of 

But, there are logics where compactness fails which complicates their analysis. 

In our approach to probability logics, we extend the classical (intuitionistic, temporal, …), propositional or first-order calculus with expressions that speak about probability, while formulas remain true or false. Thus, one is able to make statements of the form (in our notation) _P_ ≥ _sα_ with the intended meaning “the probability of _α_ is at least _s_ ”. Such probability operators behave like modal operators and the corresponding semantics consists of special types of Kripke models (possible worlds) with addition of probability measures defined over the worlds. We will explain in details in Sect. 3.3 that for probability logics compactness generally does not hold, and discuss some consequences of that property. For example, it is possible to construct sets of formulas that are unsatisfiable and consistent[1] with respect to finitary axiomatizations (for the notion of finitary axiom systems see Appendix 1.1.2). That can be a good reason for a logician to investigate possibilities to overcome the mentioned obstacle. On the other hand, from the point of view of applications, one can argue that, since propositional probability logics are generally decidable, all we need is an efficient implementation of a decision procedure which could solve real problems. However, as we know, propositional logic is of rather limited expressivity and in many (even real life) situations first order logic is a must. It was proved that the sets of valid formulas in probabilistic extensions of first-order logic are not recursively enumerable, so that no complete finitary axiomatization is possible at all (see Chap. 4). Hence, there are no finitary tools that allow us to adequately model reasoning in this framework. We believe that this is not only of theoretical interest, which has motivated us to investigate alternative model-theoretic and proof-theoretic methods appropriate for providing strongly complete axiomatizations for the studied systems. The main part of this book is devoted to those issues. 

As one of the distinctive characteristics of our approach in exploring relationship between logic and probability,[2] we have used different aspects of infiniteness which has proved to be a powerful tool in this endeavor. At the same time, we will try to accomplish it with tools as weak as possible, i.e., to limit the use of infinitary means: we generally use countable object languages and finite formulas, while only proofs 

> 1Contradiction cannot be deduced from the set of formulas. 

> 2Actually, in Chap. 2 we will present some evidences about common roots of these two important branches of mathematics. 

1.1 What Is this Book About: Consequence Relations … 

3 

Other important problems which will be addressed in the book are related to decidability and complexity of probability logics. We will also describe our attempts to develop heuristically-based methods for the probability logic satisfiability problem, PSAT. 

The main contribution of our work presented in this book concerns development of a new technique for proving strong completeness for non-compact probability logics which combines Henkin style procedures for classical and modal logics and which works with infinitary proofs. This method enabled us to solve some open problems, e.g., strong completeness for real-valued probabilities in the propositional and first-order framework and for polynomial weight formulas (see the Chaps. 3, 4, 5, 7). It was also applied to other non-compact logics, for example to linear and branching discrete time logics [3, 4, 31, 37, 39, 46], and logics with probability functions with partially ordered ranges, etc. 

## **1.2** 

Standard courses of mathematical logic, usually encompassing classical propositional and first-order logic, assume that axiom systems are finitary. Such a system is presented by a finite list of axiom schemas and inference rules (each rule with a finite number of hypothesis and one conclusion). It might create an impression that all axiom systems are finitary in the above sense. Nevertheless, infiniteness can play an important role and significantly expand expressive power of formal systems. It can be traced back to an extremely important period of development of mathematical logic, i.e., to 1930s.[3] These years brought many significant results in mathematical logic and, what we call today, theoretical computer science. One of the most prominent among them, the first Gödel’s incompleteness theorem [10], says that for any consistent first order formal system, expressive enough to represent finite proofs about natural numbers, there is no recursive (finitary) complete axiomatization. It suggests that some kind of infiniteness should be involved into formal systems to study the standard model of arithmetics. Indeed, several such approaches were introduced before 1940. 

The seminal work of Gerhard Gentzen [9] showed that, by associating ordinals to derivations, the consistency of the first-order arithmetic is provable in a theory with the principle of transfinite induction up to the infinite ordinal _ε_ 0. 

In his Ph.D. Thesis [60] Alan Turing considered a formal system _T_ 0 powerful enough to represent arithmetics, and a sequence of logical theories (each theory _Ti_ +1 obtained from the preceding one by adding the assertion about consistency of _Ti_ , _Tω_ = ∪ _Ti_ , and further iterated into the transfinite). He asked whether one of the logics indexed with denumerable ordinals is complete with respect to statements true in the standard model of natural numbers. Although Turing established that _Tω_ +1 proves an important subclass of true formulas (all valid _�_ 1 sentences, i.e., sentences 

> 3It is pointed out in Chap. 2 that already Leibnitz discussed infinitary proofs. 

1 Introduction 

4 

of the form _(_ ∀ _x)A(x)_ , where _A_ is a recursive predicate), later on it was showed in [7] that this progression is not complete (already for true ∀∃ sentences). 

Finally (and more relevant to this text), some well-known logicians (Tarski, Hilbert, Carnap) introduced _ω_ -rule to overcome the limitations of finitary formal systems of arithmetic [24, 59]. 

In Gödel’s analysis of undecidability, the role of recursive ( _�_ 0) and recursively enumerable ( _�_ 1) sets (arithmetical predicates, formulas) is important. Informally speaking, a _�_ 0-formula (or a bounded formula) is a formula whose all quantifiers are bounded,whilea _�_ 1-formulais,uptoequivalence,intheformofablockofexistential quantifiers applied on a _�_ 0-formula, i.e., if _α_ is a _�_ 0-formula, then ∃ _x_ 1 _. . ._ ∃ _xnα_ is a _�_ 1-formula. More precisely, a _�_ 0-formula is inductively defined as follows: 

- Any quantifier free formula is a _�_ 0-formula; 

- Boolean combination of _�_ 0-formulas is a _�_ 0-formula; 

- If _α_ is a _�_ 0-formula, then ∀ _x(x_ ≤ _t_ → _α)_ and ∃ _x(x_ ≤ _t_ ∧ _α)_ are _�_ 0 formulas. 

In investigation presented in this book, we will be using different manifestations of infinity: 

- infinitary proofs, 

- infinitary formulas, 

- infinitary ranges of probability functions with an infinitary property ( _σ_ -additivity), 

- ranges of probability functions containing infinitely small values,[4] and 

- admissible sets, 

but also, where possible, their finitary counterparts will be discussed. 

## _**1.2.1 ω-rule**_ 

The basic form of this rule in the language of arithmetic {+ _,_ · _, S,_ 0} is 

- from _A(_ 0 _)_ , _A(_ 1 _)_ , _A(_ 2 _)_ …, infer _(_ ∀ _x)A(x)_ 

where 1 = _S_ 0, 2 = _SS_ 0, …, are numerals. When one adds this rule to a usual axiom system of arithmetics ( _PA_ or Robinson arithmetic _Q_ ), a complete logic allowing proofs of infinite length is obtained [8, 58]. More recently, some versions of _ω_ - rule (with the additional assumption that proofs of all premises _A(n)_ are recursive) suitable for effective implementation in automated deduction environments have been considered [1]. 

In axiom systems presented in this book several inference rules with infinite number of premisses and one conclusion, related to different aspects of probability, will be used. 

4 

5 

1.2 

## _**1.2.2 Infinitary Languages**_ 

Probably the simplest infinitary logic is _Lω_ 1 _ω_ which admits at most countable conjunctions and disjunctions, and finite blocks of quantifiers [25]. 

Note that the increased expressivity enables formal syntactical description of any countable first-order structure. For instance, the additive group ⟨Z _,_ +⟩ of integers can be formally coded by the following _Lω_ 1 _ω_ -sentence: 

**==> picture [260 x 32] intentionally omitted <==**

The underlying first-order language _L_ Z contains one binary function symbol ∗ and countably many constants { _cn_ : _n_ ∈ Z}. It is easy to see that an _L_ Z-structure ⟨ _M,_ ∗ _M_ ⟩ is a model of _φ_ Z iff it is isomorphic to the group ⟨Z _,_ +⟩. 

However, the increased expressiveness comes with the price: the compactness theorem is not true for the _Lω_ 1 _ω_ . Indeed, using the same language _L_ Z as in the previous example, the following set of _L_ Z-sentences 

**==> picture [181 x 37] intentionally omitted <==**

is finitely satisfiable, but it is not satisfiable. 

As a formal theory, _Lω_ 1 _ω_ extends classical first-order logic in the following way: 

- _Lω_ 1 _ω_ admits infinitary formulas, 

- _Lω_ 1 _ω_ has three additional axioms: 

–[�] _i_ ∈N _[α][i]_[→] _[α][k]_[, for every] _[ k]_[∈][N] – ¬[�] _i_ ∈N _[α][i]_[↔][�] _i_ ∈N[¬] _[α][i]_ – ¬[�] _i_ ∈N _[α][i]_[↔][�] _i_ ∈N[¬] _[α][i]_[,] 

- _Lω_ 1 _ω_ has an additional infinitary inference rule 

- From { _β_ → _αi_ : _i_ ∈ N} infer _β_ →[�] _i_ ∈N _[α][i]_[.] 

For _Lω_ 1 _ω_ strong completeness fails, and only weak completeness can be proved. 

In Chap. 5 a fragment of _Lω_ 1 _ω_ will be used in characterization of probability functions with arbitrary finite ranges. 

## _**1.2.3 Hyperfinite Numbers and Infinitesimals**_ 

The nonstandard analysis was introduced by Abraham Robinson (1918–1974) in 1961 [57]. He successfully applied the compactness theorem in order to perform the 

6 

1 Introduction 

so-called rational reconstruction of the Leibnitz’s differential and integral calculus. The key feature of Robinson’s theory was consistent foundation of infinitesimals and hyperfinite numbers. 

Suppose that _S_ is an arbitrary set. A superstructure on _S_ is the set 

**==> picture [113 x 22] intentionally omitted <==**

where _V_ 0 _(S)_ = _S_ and _Vn_ +1 _(S)_ = P _(Vn(S))_ . If _S_ = ∅, then _V (S)_ = _Vω_ = _HF_ , i.e., _V (_ ∅ _)_ coincides with the set _HF_ of hereditary finite[5] sets. For the nonstandard analysis the most interesting case is _S_ ⊆ R. Anyhow, _S_ should be large enough to include all relevant objects within the scope of the underlying problem. 

A nonstandard universe on _S_ is a pair ⟨[∗] _V (S),_ ∗⟩, where[∗] _V (S)_ is a proper superset of the standard universe _V (S)_ and ∗ is so-called lifting function ∗: _V (S)_ −→[∗] _V (S)_ such that 

**==> picture [66 x 10] intentionally omitted <==**

for all _s_ ∈ _S_ . 

A set _X_ ∈ _V (_[∗] _S)_ is: 

- internal, iff there is _A_ ∈ _V (S)_ such that _X_ ∈[∗] _A_ ; 

- external, iff it is not internal; 

- standard, iff _X_ =[∗] _A_ for some _A_ ∈ _V (S)_ . 

For example,[∗] N is a standard set,[6] sin _(Hx)_ is an internal set for any _H_ ∈[∗] N \ N, while _S_ and N are external sets. 

In particular, elements of the set[∗] N\N are called hyperfinite numbers. An internal set _A_ is called hyperfinite iff there are a hyperfinite number _H_ and an internal bijection _f_ : _H_ −→ _A_ . 

So, the notion of a hyperfinite set is a direct generalization of the notion of the finite set. Of special significance for applications of nonstandard analysis in probability theory and probability logic is the so-called hypertime interval 

**==> picture [143 x 20] intentionally omitted <==**

Note that, in terms of the nonstandard universe, _T_ is a hyperfinite set since it has _H_ elements. However, _T_ is not only an infinite set, but its cardinality is equal to continuum since there is a bijection between _T_ and the real unit interval [0 _,_ 1]. This 

> 5A recursive definition of _HF_ goes as follows: 

- ∅∈ _HF_ ; 

> • _X_ ∈ _HF_ iff _X_ is finite and all its elements are also hereditary finite. 

> By axiom of regularity, there is no sequence of sets ⟨ _xn_ : _n_ ∈ _ω_ ⟩ such that _xn_ +1 ∈ _xn_ for all _n_ , so our definition is correct. In particular, ∅ is the simplest hereditary finite set. 

> 6 It is also a proper superset of N, provided the usual restriction N ∈ _/ S_ . 

1.2 

7 

fact was used by Peter Loeb to define the Loeb measure and to establish a natural correspondence between the counting measure and the Lebesgue measure (so called Loeb construction or Loeb process) [30]. Thus, the notion of hyperfinite is a bridge between discrete and continuous. 

An infinitesimal is any _ε_ ∈[∗] R such that 

**==> picture [54 x 22] intentionally omitted <==**

for all _n_ ∈ N \ {0}. For example, if _H_ is a hyperfinite number, then _H_[1][is a positive] 

Some of the key features of the nonstandard analysis are listed below: 

- **Internal definition principle** . A set _X_ ∈ _V (_[∗] _S)_ is internal iff 

**==> picture [158 x 9] intentionally omitted <==**

where _α_ is a _�_ 0-formula and _A_ , _A_ 1 _, . . . , An_ are internal sets; 

- **Standard definition principle** . A set _X_ ∈ _V (_[∗] _S)_ is internal iff 

**==> picture [158 x 10] intentionally omitted <==**

where _α_ is a _�_ 0-formula and _A_ , _A_ 1 _, . . . , An_ are standard sets; 

- _ω_ 1 **-saturatedness** . If { _An_ : _n_ ∈ N} is a countable descending family of internal nonempty sets (i.e., _An_ +1 ⊆ _An_ for all n), then[�] _n_ ∈N _[A][n]_[̸= ∅][;] 

- **Congruence** . For any _A_ ∈ _S_ , _x_ ∈ _A_ iff[∗] _x_ ∈[∗] _A_ . Similarly,[∗] _(A_ ∪ _B)_ =[∗] _A_ ∪[∗] _B_ , ∗ _(A_ × _B)_ = ∗ _A_ × ∗ _B_ , ∗ _(A_ \ _B)_ = ∗ _A_ \ ∗ _B_ etc.; 

- **Overspill** . If _A_ is an internal set and N ∩ _A_ is infinite, then _A_ contains at least one hyperfinite number; 

- **Underspill** . If an internal set _A_ contains arbitrary small hyperfinite numbers (i.e., for all hyperfinite _H_ ∈ _A_ exists a hyperfinite _K_ ∈ _A_ such that _K < H_ ), then _A_ ∩ N ̸= ∅. 

Nonstandard notions and techniques are used in the Chaps. 5 and 6 to obtain a complete axiomatization and to prove decidability of a logic with approximate conditional probabilities. 

## _**1.2.4 Admissible Sets**_ 

The theory of admissible sets was introduced by Kenneth Jon Barwise (1942–2000) [2] in order to provide a minimal formal framework for the study of recursion theory. The notion of finiteness is generalized by so-called admissible countability or A-finiteness for the given admissible set A. 

1 Introduction 

8 

Admissible set theory is a fragment of Zermelo–Fraenkel set theory with the following axioms: 

- **Extensionality** . _A_ = _B_ iff they have the same elements; 

- **Empty set** . ∅=def { _x_ : _x_ ̸= _x_ } is a set; 

- **Pair** . If _A_ and _B_ are sets, then { _A, B_ } =def { _x_ : _x_ = _A_ ∨ _x_ = _B_ } is also a set; 

- **Union** . If _A_ is a set, then[�] _A_ =def { _x_ : _(_ ∃ _a_ ∈ _A)x_ ∈ _a_ } is also a set; 

- _�_ 0 **-separation** . If _A_ is a set and _α_ is a _�_ 0-formula, then { _x_ : _x_ ∈ _A_ ∧ _α_ } is also a set; 

- _�_ 0 **-collection.** Suppose that _α(x, y)_ is a _�_ 0-formula such that for any set _X_ there is a set _Y_ such that _α(X, Y )_ holds. Then, for any set _A_ there is a set _B_ such that _(_ ∀ _a_ ∈ _A)(_ ∃ _b_ ∈ _B)α(a, b)_ is true; 

- **Regularity** . The membership relation ∈ is regular, i.e., each set has ∈-minimal element. More precisely, for any set _A_ exists _a_ ∈ _A_ such that _a_ ∩ _A_ = ∅; 

- **Infinity** .[7] There exists set _A_ such that ∅∈ _A_ and _a_ ∪{ _a_ } ∈ _A_ for all _a_ ∈ _A_ . 

The most notable difference between the admissible set theory and _ZFC_ is the absence of axioms of choice and the powerset axiom. Hence, the admissible set theory cannot be used for the study of infinitary combinatorics due to the fact that one cannot establish the hierarchy of infinite cardinals. It can be shown that certain important mathematical concepts, such as ordered pair and Cartesian product, can be coded by means of the admissible set theory. 

An admissible set is any set A such that the pair ⟨A _,_ ∈⟩ is a model of the admissible set theory. For the study and development of probability logic, the most important example of the admissible set is the set _HC_ of all hereditary countable sets. Similarly to the set _HF_ of hereditary finite sets, the set _HC_ is inductively defined as follows: 

- _HF_ ⊆ _HC_ ; 

- _X_ ∈ _HC_ iff _X_ is at most countable and _x_ ∈ _HC_ for all _x_ ∈ _X_ . 

As before, the axiom of regularity provides the correctness of the above definition. 

The main technical aspect of the set _HC_ of all hereditary countable sets is the fact that the admissible fragment _L_ A of the infinitary logic _Lω_ 1 _ω_ can be effectively coded in _HC_ by means of the admissible set theory. For example, suppose that _F_ = { _αi_ : _i_ ∈ _I_ } is a countable admissible set of formulas and that _f_ : _F_ −→ _HC_ is an admissible coding of _F_ . If _k_ ∈ _HC_ is a Gödel number (effective or recursive code) of a conjunction, then ⟨ _k, f_ ⟩∈ _HC_ is a Gödel number of the infinitary _L_ A-formula � _i_ ∈ _I[α][i]_[.] 

In other words, recursive infinitary logical constructions (formula formations, proofs, completion technique) can be represented as sets and set operations in the admissible set theory. 

In particular, the elements of an admissible set A are called A-finite. The most important technical tool of the admissible set theory is the Barwise compactness theorem that connects consistency with A-finitness: 

7This axiom is optional, i.e., some authors do not include it in the system. 

1.2 

9 

**Barwise compactness theorem** . Suppose that A is a countable admissible set and that _T_ is a _�_ 1-definable[8] set of _L_ A-sentences. Then, _T_ is satisfiable iff each A-finite subset of _T_ 

An admissible fragment of a probabilistic counterpart of _Lω_ 1 _ω_ is constructed in Chap. 5 to completely axiomatize probability functions with arbitrary finite ranges. 

## _**1.2.5 Ranges of Probability Functions**_ 

For our basic logics, in the Chaps. 3 and 4, we develop completion and decidability techniques wrt. the standard real-valued probability functions. However, real-valued probabilities are proved to be inadequate to model different types of uncertainty, as it is the case in default reasoning. For this purpose we consider other kinds of probability functions with various ranges: 

- the finite set {0 _, n_[1] _[,]_[2] _n[, . . . ,][n]_[−] _n_[1] _[,]_[ 1][}][,] 

- the unit interval of rational numbers [0 _,_ 1]Q, or some other recursive subsets of [0 _,_ 1], 

- the unit interval of Hardy field [0 _,_ 1]Q _(ε)_ , 

- some partially ordered countable commutative monoid with the least element 0, e.g., [0 _,_ 1]Q × [0 _,_ 1]Q, and 

- a closed ball in the field Q _p_ of _p_ -adic numbers. 

As expected, different types of ranges impose numerous challenges in axiomatizations. In this book we provide appropriate methodology to resolve those issues. 

## **1.3 Modal Logics** 

Motivated by paradoxes of material implication (see Sect. 2.5.4), development of modal logics at first evolved in a pure syntactical framework. Clarence Irving Lewis (1883–1964) published a number of papers since 1912 and proposed several formal systems to axiomatize strict implication[9] understood as “it is impossible that the antecedent is true, while the consequent is false”, or equivalently as “it is necessary that if the antecedent is true, then so is the consequent” [13, 29]. There are numerous modal logics, but the most studied between them are so-called normal modal logics. The simplest normal modal logic, denoted _K_ , is axiomatized using the axiom schemata: 

> 8There is a _�_ 1-formula _α_ such that ⟨A _,_ ∈⟩|= _T_ = { _x_ : _α_ } _._ 

> 9In modern notation the formal language of modal logics extends the classical propositional language with the unary necessity operator □. Then, the strict implication is written as □ _(α_ → _β)_ . 

1 Introduction 

10 

1. all substitutional instances of the classical propositional tautologies, and 

2. (Axiom _K_ ) □ _(α_ → _β)_ → _(_ □ _α_ → □ _β)_ , 

and the inference rules: 

1. Modus ponens, and 

2. (Necessitation) if _α_ , then □ _α_ . 

Other normal modal systems extend _K_ with additional axioms that determine properties of the modal operator □. 

Today the most widely accepted semantics for modal logics was proposed in the late 1950s by Saul Kripke (1940) [28]. The semantics is based on the idea of possible worlds equipped with a relation which represents visibility or accessibility between worlds. A Kripke model for propositional modal logics is a structure **M** = ⟨ _W, R, v_ ⟩ such that: 

- _W_ is a nonempty set of objects called worlds, 

- _R_ ⊂ _W_ × _W_ is an accessibility relation between worlds, 

- _v_ : _W_ × _φ_ →{ _true, false_ } provides for each world _w_ ∈ _W_ a two-valued valuation of the set _φ_ of primitive propositions, 

while a formula _α_ is satisfied in a world _w_ (denoted _w_ |= _α_ ): 

- if _α_ ∈ _φ_ , _w_ |= _α_ iff _v(w)(α)_ = _true_ , 

- if _α_ = ¬ _β_ , _w_ |= _α_ iff _w_ ̸|= _β_ , 

- if _α_ = _β_ ∧ _γ_ , _w_ |= _α_ iff _w_ |= _β_ and _w_ |= _γ_ , and 

- if _α_ = □ _β_ , _w_ |= _α_ iff for every _u_ ∈ _W_ , if _wRu_ , then _u_ |= _β_ . 

Note that, since the truth value of □ _α_ in a world _w_ depends on _R_ , i.e., on worlds accessible from _w_ , modal logics are not truth-functional. Modal models without particular requirements for _R_ characterize the system _K_ . For stronger systems, additional axioms correspond to particular properties of _R_ , for example: 

- (T) □ _α_ → _α_ corresponds to reflexivity, 

- (4) □ _α_ → □□ _α_ corresponds to transitivity, 

- (B) _α_ → □¬□¬ _α_ , etc. 

The operator □ can be interpreted in many ways: 

- temporal: □ _α_ is read “ _α_ always holds” [50], 

- epistemic: □ _α_ is read “an agent knows _α_ ” [12], 

- proof-theoretical: □ _α_ is read “ _α_ is provable” [11], etc., 

which is of great importance in applications. Therefore, modal logics are today accepted as formal bases for many systems in computer science and artificial intelligence. 

One of the consequences of similarities between Kripke modal models and probability models (see the Definitions 3.2 and 4.1; instead of accessibility relations those models involve probability spaces) is that probability operators are not truthfunctional. Since the semantics of □ is given using universal quantification over 

1.3 Modal Logics 

11 

possible worlds, probability operators can be seen as a sort of softening of the necessity operator which gives additional expressivity and inspires possible mixing of the modal and probability languages. 

## **1.4 Kolmogorov’s Axiomatization of Probability and Probability Logics** 

Although there are several other proposals, the axiomatization of probability based on measure-theoretic notions given by Andrei Nikolaevich Kolmogorov (1903–1987) (see Sect. 2.6.4) is generally accepted as a standard. One can legitimately ask whether it is a logic, or what is its relationship with probability logics. To clarify that questions, one should be aware of the methodology which is used in mathematical logic. As we emphasize at the beginning of this Chapter and in Appendix, mathematical logic distinguishes between: 

- syntax and semantics, 

- object language and meta language, and 

- object level and meta-level of reasoning. 

While ordinary mathematicians often do not recognize these levels and mix them into one, the primary interest of mathematical logic is to formulate and prove (at the meta-level) statements _about_ syntactical and semantical notions from the object level of reasoning (e.g., object-level theorems, valid formulas and so on). So, this methodological difference forces that many questions that are in the focus of probability logics (consequence relations, completeness, compactness, decidability, complexity, etc.) are not of huge importance in probability theory.[10] For instance, we do not expect that a probabilist would be too much interested whether optimal bounds of probabilities for consequences of some uncertain premisses are effectively computable. 

In that sense, we do not consider Kolmogorov’s axiomatization as a logic. Kolmogorov’s axiomatization is used as a basis for semantics for some of the probability logics presented in this book, but, other approaches to probability are also studied: non-real-valued probabilities, probabilities with partially ordered ranges, coherent probabilities, etc. 

Finally, we would like to point out that investigations in the field of probability logics can be useful in proving new theorems about probability: e.g., Keisler in [26, 27] proves existence theorems for some stochastic differential equations which are not proved by classical methods. 

10And vice versa—probability logics do not carefully study some of the issues in probability theory. 

1 Introduction 

12 

## **1.5 An Overview of the Book** 

We present a number of probability logics. The main differences between the logics are: 

- some of the logics are infinitary, while the others are finitary, 

- the corresponding languages contain different kinds of probabilistic operators, both for unconditional and conditional probability, 

- some of the logics are propositional, while the others are based on first-order logic, 

- for most of the logics we start from classical logic, but in some cases the basic logic can be intuitionistic or temporal, 

- in some of the logics iterations of probabilistic operators are not allowed, 

- for some of the logics, restrictions of the following kinds are used: only probability measures with fixed finite range are allowed in models; ranges of probability functions are rational numbers, or complex numbers, or _p_ -adic numbers, or domains of monoids; only one probability measure on sets of possible worlds is allowed in a model; the measures are allowed to be finitely additive. 

For all these logics we give the corresponding axiomatizations, prove completeness, and discuss their decidability. More precisely, we consider the following logics: 

- _LPP_ 1 ( _L_ for logic, the first _P_ for propositional, and the second _P_ for probability), probability logic which starts from classical propositional logic, with iterations of the probability operators and real-valued probability functions [38, 38, 42, 52], 

- _LPP_ 1[Fr] _[(][n][)]_ and _LPP_ 1 _[S]_[propositional][probability][logics][with][probability][functions] restricted to have ranges {0 _,_ 1 _/n, . . . , (n_ − 1 _)/n,_ 1} and _S_ , respectively [38, 40, 42, 52], 

- _LPP_ 1 _[A][,ω]_[1] _[,]_[Fin] , propositional probability logic with probability functions restricted to have arbitrary finite ranges [5, 52], 

- _LPP_ 1[LTL] , probability logic similar to _LPP_ 1, but the basic logic is discrete linear time logic LTL [37–39], and _LPP_ 1[BTL] , propositional discrete probabilistic branching time logic [3, 46], 

- _LPP_ 2, _LPP_ 2[Fr] _[(][n][)]_ , _LPP_ 2 _[A][,ω]_[1] _[,]_[Fin] , and _LPP_ 2 _[S]_[, probability logics without iterations of the] probability operators [38, 42, 51, 52, 52], 

- _LPP_ 2 _,P,Q,O_ , probability logic which extends _LPP_ 2 by having a new kind of probabilistic operators of the form _QF_ , with the intended meaning “the probability belongs to the set _F_ ” [18, 41], 

- _LPP_ 2 _,_ ⪯ and _LPP_ 2[Fr] _,_ ⪯ _[(][n][)]_[, probability logics similar to] _[ LPP]_[2][ and] _[ LPP]_ 2[Fr] _[(][n][)]_ , but allowing reasoning about qualitative probabilities [45, 47], 

- _LPP_ 2 _[I]_[, probability logics similar to] _[ LPP]_[2][, but the basic logic is propositional intu-] itionistic logic [32–34], 

- _LFOP_ 1, _LFOP_ 1[Fr] _[(][n][)]_ , _LFOP_ 1 _[A][,ω]_[1] _[,]_[Fin] , _LFOP_ 1 _[S]_[and] _[ LFOP]_[2][, the first-order counterparts] of the above logics [42, 53], 

- several Kolmogorov’s style-conditional probability propositional and first-order logic, with or without iterations of the probability operators, with real valued 

1.5 An Overview of the Book 

13 

- probability functions, or probability functions with the range [0 _,_ 1]Q _(ε)_ that can express approximate probabilities [14, 35, 36, 43, 44, 54–56], 

- _LPCP_ 2[Chr][,][propositional][conditional][probability][logic,][which][corresponds][to][de] Finetti’s view on coherent conditional probabilities [14, 15], 

- _LPG_ 2, _LCOMPB_ , _LCOMPS_ , _CPL_ ZQ _p_ , _CPL_ Q _[fin] p_[, propositional probability logics with] monoid-valued (complex-valued, _p_ -adic-valued) probability functions [16, 17, 19–23], 

- _LWF_ and _PWF_ , propositional probability logics with linear and polynomial weight formulas (introduced in [6]) with[∗] R-valued probability functions [47– 49]. 

The parts of the book can be described as follows. 

Chapter 2 introduces readers to a fascinating story about interactions between mathematical logic and probability which is full of great ideas and discoveries. We will particularly try to emphasize topics that motivated our research. 

The key concepts (syntax and semantics, an infinitary axiomatization, the corresponding strong completeness, decidability and complexity) of _LPP_ 2 are presented in Chap. 3. As the semantics, we introduce a class of models that combine properties of Kripke models and probabilities defined on sets of possible worlds. We consider the class of so-called measurable models (which means that all sets of possible worlds definable by classical formulas are measurable) and some of its subclasses: in the first case all subsets of worlds are measurable, then probabilities are required to be _σ_ -additive, while models in the last subclass satisfy that only empty set has the zero probability. The proposed axiomatization is infinitary, i.e., there is an inference rule with countably many premisses and one conclusion: 

**==> picture [299 x 14] intentionally omitted <==**

The rule corresponds to the following property of real numbers: if the probability is arbitrary close to _s_ , it is at least _s_ . Thus, proofs with countably many formulas are allowed. We give full details of the proof of strong completeness, so that it can be, with the corresponding modifications, used as a template for the other completeness proofs presented in the book. Decidability of PSAT, the satisfiability problem for _LPP_ 2, is proved by a reduction to linear programming problem. Since the related linear systems can be of exponential sizes, we describe some heuristic approaches to the probabilistic satisfiability problem. 

Chapter 4 investigates the first-order probability logic _LFOP_ 1 which allows iterations of probability operators, so that it is possible to formalize reasoning about higher order probabilities. Since validity is not even recursively enumerable in that first-order framework, the presented infinitary axiom system, obtained by adding the probability axioms and inference rules (introduced in Chap. 3) to the classical axiomatization, is a reasonable tool for formalization of the logic. We also discuss relationship between _LFOP_ 1 and modal logics by analyzing some properties of firstorder modal models (constant domains, rigidness of terms) from the perspective of probability logics. Then we prove (un)decidability of (some fragments of) _LFOP_ 1. Finally, a logic which combines temporal and probability reasoning is introduced. 

1 Introduction 

14 

Chapter 5 covers various probability logics, i.e., variants of _LPP_ 2 and _LFOP_ 1 obtained by putting restrictions on (or by extending) ranges of probability functions and/or on the used formal languages. We consider new types of probabilistic operators: 

- the conditional probability operators _CP_ ≥ _s_ , _CP_ ≤ _s_ , 

- the probability operators that express imprecise probabilities _P_ ≈ _s_ , _CP_ ≈ _s_ , 

- the qualitative probability operator ⪯, 

- the probability operators of the form _QF_ with the intended meaning “the probability belongs to the set _F_ ”. 

and alternative ranges of probability functions: finite, countable, with infinitesimals, or partially ordered. We consider inference rules that help us to syntactically define ranges of probability functions. Also, we describe the logic _LPP_ 2 _[I]_[which][extends] propositional intuitionistic logic. 

Chapter 6 deals with applications. In the case of _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈, the range is the unit interval of a recursive non-Archimedean field which makes it possible to express statements about approximate probabilities: _CP_ ≈ _s(α, β)_ which means “the conditional probability of _α_ given _β_ is approximately _s_ ”. Formulas of the form _CP_ ≈1 _(α, β)_ can be used to model defaults, i.e., expressions of the form “if _β_ , then generally _α_ ”. So, we relate _LPCP_ 2[[][0] _[,]_[1][]][Q] _[(ε)][,]_[≈] with the well-known system P which forms the core of default reasoning. We also discuss other applications to, for example, reasoning about evidence, modeling of the process of human thinking based on _p_ - adic numbers, etc. 

A limited number of related papers published between the 1980s and 2010s are discussed in Chap. 7. 

Finally, Appendix provides an overview of some general concepts in mathematical logic (formal systems, syntax, semantics, axiom systems, proofs, completeness, etc.) and probability theory (( _σ_ -) algebras, ( _σ_ -) additive measures, the usual and coherent concepts of probability, etc.) which could help less experienced readers to follow the rest of the text. 

Each chapter ends with the list of relevant references. The book concludes with an index. 

## **References** 

1. Baker, S.: Automated Deduction in Arithmetic with the Omega Rule. AAAI Technical Report FS-93-01 (1993) 

2. Barwise, K.J.: Admissible Sets and Structures. Springer, Berlin (1975) 

3. Doder, D.: Primene infinitarnih logika u verovatnosno-temporalnom rezonovanju i teoriji modela Ph.D. thesis (in Serbian). University of Belgrade (2011). http://elibrary.matf.bg.ac. rs/bitstream/handle/123456789/2467/docddFR.pdf?sequence=1 

4. Doder, D., Ognjanovi´c, Z., Markovi´c, Z.: An axiomatization of a first-order branching time temporal logic. J. Univers. Comput. Sci. **16** (11), 1439–1451 (2010) 

15 

References 

5.[-] Dor devi´c, R., Raškovi´c, M., Ognjanovi´c, Z.: Completeness theorem for propositional proba-[-] bilistic models whose measures have only finite ranges. Arch. Math. Logic **43** , 557–563 (2004) 

6. Fagin, R., Halpern, J., Megiddo, N.: A logic for reasoning about probabilities. Inf. Comput. **87** (1–2), 78–128 (1990) 

7. Feferman, S.: Transfinite recursive progressions of axiomatic theories. J. Symb. Logic **27** , 259–316 (1962) 

8. Franzén, T.: Transfinite progressions: a second look at completeness. Bull. Symb. Logic **10** (3), 367–389 (2004) 

9. Gentzen, G.: Die Widerspruchsfreiheit der reinen Zahlentheorie. Mathematische Annalen **112** , 493–565 (1936) 

10. Gödel, K.: Über formal unentscheidbare Sätze der Principia Mathematica und verwandter Systeme. I. Monatshefte für Mathematik und Physik **38** , 173–198 (1931) 

11. Gödel, K.: Eine Interpretation des Intuitionistischen Aussagenkalküls. Ergebnisse eines Mathematischen Kolloquiums **4** , 39–40 (1933) 

12. Hintikka, J.: Knowledge and Belief: An Introduction to the Logic of the Two Notions. Cornell University Press, New York (1962) 

13. Hughes, G.E., Cresswell, M.J.: A New Introduction to Modal Logic. Routledge, Abingdonon-Thames (1996) 

14. Ikodinovi´c, N.: Some Probability and Topological Logics. Ph.D. thesis (in Serbian). University of Kragujevac (2005). http://elibrary.matf.bg.ac.rs/bitstream/handle/123456789/194/ phdNebojsaIkodinovic.pdf?sequence=1 

15. Ikodinovi´c, N., Ognjanovi´c, Z.: A logic with coherent conditional probabilities. In: Godo, L. (ed.), Proceedings of the 8th European Conference Symbolic and Quantitative Approaches to Reasoning with Uncertainty ECSQARU 2005. Lecture Notes in Computer Science (Subseries: Lecture Notes in Artificial Intelligence), Barcelona, Spain, July 6–8, 2005, vol. 3571, pp. 726–736. Springer, Heidelberg (2005) 

16. Ikodinovi´c, N., Raškovi´c, M., Markovi´c, Z., Ognjanovi´c, Z.: Measure logic. In: Proceedings of the 9th European Conference Symbolic and Quantitative Approaches to Reasoning with Uncertainty ECSQARU-2007. Lecture Notes in Computer Science (Subseries: Lecture Notes in ArtificialIntelligence),Hammamet,Tunisia2007,vol.4724,pp.128–138.Springer,Heidelberg (2007) 

17. Ikodinovi´c, N., Raškovi´c, M., Markovi´c, Z., Ognjanovi´c, Z.: Logics with generalized measure operators. J. Multiple Valued Logic Soft Comput. **20** (5–6), 527–555 (2013) 

18. Ikodinovi´c, N., Ognjanovi´c, Z., Raškovi´c, M., Perovi´c, A.: Hierarchies of probabilistic logics. Int. J. Approx. Reason. **55** (9), 1830–1842 (2014) 

19. Ili´c Stepi´c, A.: O formalizaciji p-adskih, kvalitativnih i uslovnih verovatno´ca. Ph.D. thesis (in Serbian). University of Belgrade (2013). http://elibrary.matf.bg.ac.rs/bitstream/handle/ 123456789/2466/docangFR.pdf?sequence=1 

20. Ili´c Stepi´c, A., Ognjanovi´c, Z.: Complex valued probability logics. Publications de l’Institut Mathematique, n.s. tome **95** (109), 73–86 (2014). http://elib.mi.sanu.ac.rs/files/journals/publ/ 115/n109p073.pdf 

21. Ili´c Stepi´c, A., Ognjanovi´c, Z.: Logics for reasoning about processes of thinking with information coded by p-adic numbers. Studia Logica **103** , 145–174 (2015) 

22. Ilic-Stepi´c, A., Ognjanovi´c, Z., Ikodinovi´c, N., Perovi´c, A.: A p-adic probability logic. Math. Logic Q. **58** (4–5), 263–280 (2012) 

23. Ili´c-Stepi´c, A., Ognjanovi´c, Z., Ikodinovi´c, N.: Conditional p-adic probability logic. Int. J. Approx. Reason. **55** (9), 1843–1865 (2014) 

24. Isaacson, D.: Some considerations on arithmetical truth and the _ω_ -rule. In: Detlefsen, M. (ed.), Proof, Logic and Formalization, pp. 94–138. Routledge, New York (1992) 

25. Jerome Keisler, H.: Model Theory for Infinitary Logic. North-Holland (1971) 

26. Jerome Keisler, H.: An infinitesimal approach to stochastic analysis. In: Memoirs of the American Mathematical Society, vol. 48 (1984) 

16 

1 Introduction 

27. Jerome Keisler, H.: Stochastic differential equations with extra properties. In: Arkeryd, L., Cutland, N., Henson, W. (eds.), Proceedings of the NATO Advanced Study Institute on Nonstandard Analysis and its Applications, Nonstandard Analysis: Theory and Applications, Edinburgh, UK, June 30 July 13 (1996). (NATO ASI Ser., Ser. C, Math. Phys. Sci. 493, 259–277, 1997) 

28. Kripke, S.: A completeness theorem in modal logic. J. Symbol. Logic **24** , 1–14 (1959) 

29. Lewis, C.I., Langford, C.H.: Symbolic Logic. Dover (1932) 

30. Loeb, P.: Conversion from nonstandard to standard measure spaces and applications in probability theory. Trans. Am. Math. Soc. **211** , 113–122 (1975) 

31. Marinkovi´c, B., Ognjanovi´c, Z., Doder, D., Perovi´c, A.: A propositional linear time logic with time flow isomorphic to _ω_[2] . J. Appl. Logic **12** (2), 208–229 (2014) 

32. Markovi´c, Z., Ognjanovi´c, Z., Raškovi´c, M.: A probabilistic extension of intuitionistic logic. Math. Logic Q. **49** , 415–424 (2003) 

33. Markovi´c, Z., Ognjanovi´c, Z., Raškovi´c, M.: An intuitionistic logic with probabilistic operators. Publications de L’Institute Matematique, n.s. **73** (87), 31–38 (2003). http://elib.mi.sanu.ac.rs/ files/journals/publ/93/n087p031.pdf 

34. Markovi´c, Z., Ognjanovi´c, Z., Raškovi´c, M.: What is the proper propositional base for probabilistic logic? In: Zadeh, L.A. (ed.), Proceedings of the Information Processing and Management of Uncertainty in Knowledge-Based Systems Conference IPMU 2004, July, 4–9, pp. 443–450. Perugia, Italy (2004) 

35. Miloševi´c, M., Ognjanovi´c, Z.: A first-order conditional probability logic. Logic J. Interest Gr. Pure and Appl. Logics **20** (1), 235–253 (2012) 

36. Miloševi´c, M., Ognjanovi´c, Z.: A first-order conditional probability logic with iterations. Publications de L’Institute Matematique, n.s. **93** (107), 19–27 (2013). http://elib.mi.sanu.ac.rs/files/ journals/publ/113/n107p019.pdf 

37. Ognjanovi´c, Z.: A logic for temporal and probabilistic reasoning. In: Workshop on Probabilistic Logic and Randomised Computation, ESSLLI 1998, Saarbruecken, Germany (1998) 

38. Ognjanovi´c, Z.: Some probability logics and their applications in computer sciences. Ph.D. thesis (in Serbian). University of Kragujevac (1999). http://elibrary.matf.bg.ac.rs/bitstream/ handle/123456789/197/phdZoranOgnjanovic.pdf?sequence=1 

39. Ognjanovi´c, Z.: Discrete linear-time probabilistic logics: completeness, decidability and complexity. J. Logic Comput. **16** (2), 257–285 (2006) 

40. Ognjanovi´c, Z., Raškovi´c, M.: A logic with higher order probabilities. Publications de L’Institute Matematique, n.s. **60** (74), 1–4 (1996). http://elib.mi.sanu.ac.rs/files/journals/publ/ 80/n074p001.pdf 

41. Ognjanovi´c, Z., Raškovi´c, M.: Some probability logics with new types of probability operators. J. Logic Comput. **9** (2), 181–195 (1999) 

42. Ognjanovi´c, Z., Raškovi´c, M.: Some first-order probability logics. Theor. Comput. Sci. **247** (1– 2), 191–212 (2000) 

43. Ognjanovi´c, Z., Markovi´c, Z., Raškovi´c, M.: Completeness theorem for a Logic with imprecise and conditional probabilities. Publications de L’Institute Matematique Ns. **78** (92), 35–49 (2005). http://elib.mi.sanu.ac.rs/files/journals/publ/98/n092p035.pdf 

44. Ognjanovi´c,Z.,Ikodinovi´c,N.: Alogic withhigherorderconditional probabilities.Publications de L’Institute Matematique (Beograd), ns. **82** (96) 141–154 (2007). http://elib.mi.sanu.ac.rs/ files/journals/publ/102/n096p141.pdf 

45. Ognjanovi´c, Z., Perovi´c, A., Raškovi´c, M.: Logics with the qualitative probability operator. Logic J. IGPL **16** (2), 105–120 (2008) 

46. Ognjanovi´c, Z., Doder, D., Markovi´c, Z.: A branching time logic with two types of probability operators. In: Benferhat, S., Grant, J. (eds.), Fifth International Conference on Scalable Uncertainty Management SUM-2011. Lectuer notes in computer science, October 10–12, 2011, Dayton, Ohio, USA, vol. 6929, pp. 219–232. Springer, Heidelberg (2011) 

47. Perovi´c, A.: Some applications of the formal method in set theory, model theory, probabilistic logics and fuzzy logics. Ph.D. thesis (in Serbian). University of Belgrade (2008). http://elibrary. matf.bg.ac.rs/bitstream/handle/123456789/100/phdAleksandarPerovic.pdf?sequence=1 

References 

17 

48. Perovi´c, A., Ognjanov´c, Z., Raškovi´c, M., Markovi´c, Z.: How to restore compactness into probabilistic logics? In: Proceedings of the 11th European Conference. JELIA 2008. Lecture Notes in Computer Science, Dresden, Germany, September 28–October 1, 2008, vol. 5293, pp. 338–348. Springer, Heidelberg (2008) 

49. Perovi´c, A., Ognjanov´c, Z., Raškovi´c, M., Markovi´c, Z.: A probabilistic logic with polynomial weight formulas. In: Hartmann, S., Kern-Isberner, G. (eds.), Proceedings of the Fifth International Symposium Foundations of Information and Knowledge Systems, FoIKS 2008. Lecture Notes in Computer Science, Pisa, Italy, February 11–15, 2008, vol. 4932, pp. 239–252. Springer, Heidelberg (2008) 

50. Prior, A.N.: Time and Modality. Oxford University Press, Oxford (1957) 

51. Raškovi´c, M.: Classical logic with some probability operators. Publications de l’Institut Mathématique n.s. **53** (67), 1–3 (1993). http://elib.mi.sanu.ac.rs/files/journals/publ/73/n067p001.pdf 

52. Raškovi´c, M., Ognjanovi´c, Z.: Some propositional probabilistic logics. In: Kovaˇcevi´c-Vujiˇci´c, V., Mijajlovi´c, Ž. (eds.), Proceedings of the Kurepa’s Symposium 1996, Belgrade, Scientific Review 19–20, pp. 83–90 (1996) 

53. Raškovi´c, M., Ognjanovi´c, Z.: A first order probability logic, _LPQ_ . Publications de L’Institute Matematique, ns. **65** (79), 1–7 (1999). http://elib.mi.sanu.ac.rs/files/journals/publ/ 85/n079p001.pdf 

54. Raškovi´c, M., Ognjanovi´c, Z., Markovi´c, Z.: A probabilistic approach to default reasoning. In: Proceeding of the NMR ’04, pp. 335–341 (2004) 

55. Raškovi´c, M., Ognjanovi´c, Z., Markovi´c, Z.: A logic with conditional probabilities. In Proceedings of the JELIA’04, Lecture Notes in Computer Science, vol. 3229, pp. 226–238. Springer, Heidelberg (2004) 

56. Raškovi´c, M., Markovi´c, Z., Ognjanovi´c, Z.: A logic with approximate conditional probabilities that can model default reasoning. International. J. Approx. Reason. **49** (1), 52–66 (2008) 

57. Robinson, A.: Non-standard Analysis. North-Holland, Amsterdam (1966) 

58. Shoenfield, J.R.: On a restricted _ω_ -rule. Bull. Acad. Sc. Polon. Sci., Ser. des sc. Math., Astr. et Phys. **7** , 405–407 (1959) 

59. Sundholm, G.: Proof theory: a survey of the omega-rule. D.Phil. thesis. University of Oxford (1983) 

60. Turing, A.: Systems of logic based on ordinals (Ph.D. thesis). Princeton University (1938) 

## **Chapter 2 History** 

**Abstract** Wegiveasurveyoftherelationshipthroughhistorybetweenmathematical logic and probability theory. Actually, these two branches of science were strongly connected and intertwined since the appearances of the first treatises on probability in the second half of the seventeenth century, while probability theory was often considered as an extension of logic. However, in these early days and even in the first century and a half of development, the basic notions of probability theory, like probability itself, conditional probability, independence, etc., were not standardized, or their meanings were quite different from the modern ones, which allows several (sometimes opposite) interpretations of original statements. Where appropriate, we give such apparently contrary opinions of modern commentators. Thanks to numerous digital repositories, many of the old original writings are now at public disposal. In this chapter, we extensively quote these source texts to illustrate how their authors created one of the most exiting scientific fields and developed the main concepts in probability theory. In this way, the reader is offered the insight into the spirit of those great minds and their times, but it is also left to her/him to grasp the ideas in their original forms, so that she/he can assess what the authors wanted to say. The chapter covers very ambitiously the period from Aristotle and Plato until the middle of 1980s, but most of the materials were selected to emphasize the original ideas that motivated or, at least, that are somehow related to contemporary research in the field of probability logic (which also involves some results of the authors of this book). Far more extensive historical and philosophical studies can be found for example in Devlin, The unfinished game: Pascal, Fermat and the seventeenth-century letter that made the world modern, 2008, [45], Hailperin, Sentential probability logic, origins, development, current status and technical applications, 1996, [63], Shafer, Arch Hist Exact Sci, (19):309–370, 1978, [152], Shafer, Stat Sci, (21):70–98, 2006, [151], Styazhkin, History of mathematical logic from Leibnitz to Peano, 1969, [159], while the early surveys by Pierre-Simon Laplace and Isaac Todhunter in Laplace, Essai philosophique sur les probabilities, 1902, [88], and Todhunter, A History of the mathematical theory of probability, 1865, [164] might be particularly interesting. 

© Springer International Publishing AG 2016 Z. Ognjanovi´c et al., _Probability Logics_ , DOI 10.1007/978-3-319-47012-2_2 

19 

2 History 

20 

## **2.1 Pre-leibnitzians** 

Many mathematical stories begin in ancient times, and this one is no exception. The invention of probable or, better said, plausible reasoning was attributed, in Plato’s Phaedrus and Aristotle’s Rhetoric, to legendary sophists Corax and Tisias in the fifth century B.C. [80]. To argue about legal, medical or political questions, as the main tool, they used the notion of eikos ( _εικ_ ó _ς_ ). Plato understood eikos in terms of likeliness, i.e., weaker than and inferior to truth, while Aristotle interpreted it as either something subjectively acceptable or what usually happened. Here we can perceive early signs of subjective—objective duality in epistemic—statistical interpretations of probability. The following example from [2, Book II, 24] illustrates Aristotle’s approach (translation from [80]): 

If the accused is not open to the charge, for instance if a weakling be tried for violent assault, the defence is that he was not likely to do such a thing. 

Greek tradition did not associate numerical quantities to uncertain assumptions and conclusions, so we can hardly consider the eikos-arguments as something we today call formal reasoning about probabilities. In our opinion, these can be seen as early examples of default reasoning (see Sect. 6.1). 

Following the template very common in Western tradition, after a number of centuries and the period of dark ages, new ideas about uncertainty appeared in the fifteenth and sixteenth centuries inspired by practical and profitable issues in gambling. For example, fra Luca Bartolomeo de Pacioli (1445–1517), Gerolamo Cardano (1501–1576), Niccolo Tartaglia (1499–1559) and others dealt with the division problem in games of chance, i.e., how to split the prize of a game between players,[1] if the first and the second player won _a_ and _b_ rounds, respectively, and the game did not finish. The deliberations and studies of such issues lead to well-known correspondence (1654–1660) between Pierre de Fermat (1601–1665) and Blaise Pascal (1623–1662), and Christiaan Huygens’ (1629–1695) treatise De ratiociniis in ludo aleae [72, 138]. Fermat and Pascal had different approaches to solving the division problem: while Fermat analyzed the complete list of all possible outcomes of a game, Pascal introduced some kind of recursion procedure so that, relying on his arithmetical triangle, he was able to express and calculate more complex cases using simpler ones [45]. Huygens in [72] tried to produce rigorous mathematical proofs for 14 propositions, and in that way justify his solutions to gambling problems. He used (in the Latin version of the text) the word _expectatio_ to denote a notion which he did not define, but which could be interpreted in the framework of a game of chance as a player’s share of the stake if the game is not played [142] or as the price for a ticket in a fair lottery [60]. For example, he proved (translation from [73]): 

Proposition I. If I expect _a_ or _b_ , and have an equal chance of gaining either of them, my Expectation is worth _[a]_[+] 2 _[b]_[.] 

> 1We cannot resist to mention here Tartaglia’s view that such a question is more legal than mathematical [150, 163]. 

2.1 Pre-leibnitzians 

21 

Proposition III. If the number of Chances I have to gain _a_ , be _p_ , and the number of Chances I have to gain _b_ , be _q_ . Supposing the Chances equal; my Expectation will then be worth _ap_ + _bq p_ + _q_[.] 

Before all these seventeenth century’s achievements, probability was perceived, following old Greek philosophers, as something epistemic and related to arguments and opinions. Therefore, some authors [45, 60, 152] particularly emphasize Pascal’s contribution to emergence of the new approach to conjecturing and uncertainty reasoning[2] based on similarities with calculus and concepts established to analyze games of chance. In the well-known Pascal’s wager [3, 114], using aleatory calculus he explained that rational persons should believe in the existence of God since that choice offers infinite gain of salvation. 

In 1662 appeared a book [3] known as Port-Royal Logic, or Ars Cogitandi, which had a great and long-term influence. This seems to be the first text that explicitly suggests that probability (in the epistemic sense) can be numerically quantified and calculated using methods designed for games of chance. To consider possible gains andlosses,itissaid,oneshouldtakeintoaccountnotonlythecorrespondingamounts, but also probabilities that they could occur (translation from [4]): 

There are certain games in which ten persons lay down a crown each, and where one only gains the whole, and all the others lose; thus, each of the players has only the chance of losing a crown, and of gaining nine by it. If we consider only the gain and loss in themselves, it might appear that all have the advantage of it; but it is necessary to consider, further, that if each may gain nine crowns, and there is only the hazard of losing one, it is also nine times more probable, in relation to each, that he will lose his crown, and not gain the nine. Thus each has for himself nine crowns to hope for, one to lose, nine degrees of probability of losing a crown, and only one of gaining the nine, which puts the matter on a perfect equality. 

## **2.2 Leibnitz** 

There are somewhat different assessments [60, 63, 141] of the significance of Gottfried Wilhelm Leibnitz[3] (1646–1716) in creation and development of probability logic.[4] Some authors, e.g. [152], regard his influence as minor and justify such view by the fact that a big part of his work remained unpublished long after his death. However, as Leibnitz was one of the most famous bloggers[5] of the age, for us there is no doubt that his impact on the state of the collective scientific mind was very important. Anyway, the following are certainly true: 

> 2Although Fermat, Pascal, Huygens, and their predecessors did not use the word probability (or an equivalent) in the contemporary sense, nor did they use that concept to quantitatively measure beliefs or uncertainty. 

3Or: Lubeniecz, Leibniz. 

> 4Or: probability theory, since for Leibnitz these two were synonymous. 

5Or: one of the main nodes in the seventeenth century research communication network. Leibnitz exchanged more than 15000 letters with more than 1000 persons [101]. 

2 History 

22 

- In his dissertation [90] from 1665 Leibnitz used numbers from the interval [0 _,_ 1] to represent legal conditional rights, so that 0 and 1 denote non-existence of rights and absolute rights, respectively, and fractions stand for different degrees of certainty.[6] 

- Leibnitz used the word probability and advocated the concept of numerical quantification of probable. Having probability conclusions as conditional, i.e., as subjective and relative to the existing knowledge, he tried to measure knowledge [97]. 

- Leibnitz gave a definition of probability, relaying on equally possible cases, as the ratio of favorable cases to the total number of cases [93]. 

- Leibnitz understood moral certainty as something that is “infinitely probable” [98] (see the interpretation of _C P_ ≈1 in Sect. 5.7). 

- Leibnitz established a program for development of probability logic and had a huge impact on its realization. 

- Probability, or better said probability logic, had the central role in his attempts to create a powerful universal calculus. 

In his great opus Leibnitz particularly focused on analogies between the processes of thinking and computation. Already in [92], even before he started deep study in mathematics, Leibnitz emphasized the combinatorial nature of cognitive processes (translation from [82]): 

ThomasHobbes,everywhereaprofoundexaminerofprinciples,rightlystatedthateverything done by our mind is a computation. 

Starting from his thesis [90] Leibnitz publicized ideas to develop a doctrine—or a new kind of logic—of _de gradibus probabilitatis_ (degrees of probability)[7] [98, 140, 141]. Leibnitz spent several years (1672–1676) in Paris and taught by Huygens became familiar with his and Pascal’s works. Leibnitz recognized that their techniques were suitable for realization of his plan. His work in this field was motivated and always concerned with jurisprudence, so he used the new ideas in a debate about inheritance of throne of Poland in 1669 [60] and to justify Huygens’ method by principles of jurisprudence [152]. Leibnitz’s position was clearly described in his New Essays on Human Understanding finished in 1704 (translations from [63, 100, 161]): 

(66) As for the inevitability of the result, and degrees of probability, we do not yet possess the branch of logic that would let them be estimated. 

(372) Perhaps opinion based on likelihood also deserves the name of knowledge; otherwise, nearly all historical knowledge will collapse, and a good deal more …probability or likelihood is broader: it must be drawn from the nature of things; and the opinion of weighty authorities is one of the things which can contribute to the likelihood of an opinion, but it does not produce the entire likelihood by itself. 

(464) The entire form of judicial procedures is, in fact, nothing but a kind of logic, applied to legal questions. 

> 6According to Keynes [78], Leibnitz in [91] used 0 for impossibility and 1 for certainty, while variable intermediate degrees of probability were denoted by 2[1][.] 

> 7Friedrich Nitzsche (1645–1702) in a letter from 1670 suggested Leibnitz to realize these ideas. Schneider emphasized in [140] that Leibnitz was not able to provide numerical methods to calculate probabilities, and that, following Skeptics who had a continuum of possible modalities, considered qualitative gradation of the probable. 

2.2 Leibnitz 

23 

(466) I have said more than once that we need a new kind of logic, concerned with degrees of probability, since Aristotle in his Topics couldn’t have been further from it. He is satisfied with arranging a few familiar rules according to common patterns; these could serve on the occasion when one is concerned with amplifying a discourse so as to give it some likelihood. No effort is made to provide a balance necessary to weight the likelihoods in order to obtain a firm judgement. Anyone wanting to deal with this question would do well to pursue the investigation of games of chance. In general, I wish that some skilful mathematician were interested in producing a detailed study of all kinds of games, carefully reasoned and with full particulars. This would be of great value in improving discovery techniques, since the human mind appears to better advantage in games than in the most serious pursuits. 

Once realized, all these ideas would lead to a formal system—universal language and a powerful logical calculus—which could be the basis for all sciences and replace arguments by formal computation [95] (translation from [101]): 

If this is done, whenever controversies arise, there will be no more need for arguing among two philosophers than among two mathematicians. For it will suffice to take pens into the hand and to sit down by the abacus, saying to each other (and if they wish also to a friend called for help): Let us calculate! 

Since calculations can be considered as proofs in a logical framework so important in Leibnitz’s work, it is interesting to consider the following passage from [99] (translation from [166]): 

And here is discovered the inner distinction between necessary and contingent truths, which no one will easily understand unless he has some tincture of Mathematics namely, that in necessary propositions one arrives, by an analysis continued to some point, at an identical equation (and this very thing is to demonstrate a truth in geometrical rigor); but in contingent propositions the analysis proceeds to infinity by reasons of reasons, so that indeed one never has a full demonstration, although there is always, underneath, a reason for the truth, even if, it is perfectly understood only by God, who along goes through an infinite series in one act of the mind. 

There are different opinions on success [58, 59] or failure [166] of Leibnitz’s concept of infinitary proofs, but nevertheless an interesting analogy can be driven between this idea and some of the notions (infinitary rules and inferences) presented in this book. 

Leibnitz distinguished between forward and backward calculations of probabilities, namely calculations of probabilities of consequences given probabilities of causes on the one hand, and calculations of probabilities of causes given probabilities of consequences, on the other [159]. He was concerned with the latter, which he explained in letters exchanged with Jacob Bernoulli (see Sect. 2.3). 

Finally, we should mentioned that in analyzing the nature of continuum and developing the differential and integral calculi [94, 96] Leibnitz extensively used another concept we employ in this book—infinitesimal numbers. For Leibnitz, infinitesimals were ideal entities, positive but smaller than every _n_[1][. His Law of Continuity ensured] that infinitesimals were governed by the same arithmetic laws as the real numbers, except that they obviously violate Archimedes’ principle.[8] 

8Every number can be reached by adding (finitely many times) 1’s. 

2 History 

24 

## **2.3 Jacob Bernoulli** 

The significance of the book Ars Conjectandi [8] is such that it earned its author Jacob Bernoulli (1654–1705) the title of the founder of probability theory [141]. Some of his achievements are the following: 

- He placed the notion of probability, understood as degree of certainty, in the very 

- He introduced two notions of probability: a priori, in the absence of prior knowledge of an event, and a posteriori probabilities, with such knowledge taken into account. 

- He also distinguished between another two notions of probability: subjective and objective probability. 

- He improved and generalized existing techniques for calculating probabilities of compound events from probabilities of their constituents. 

- He stated and proved his Golden theorem (also known as the (Weak) Law of large numbers, or just Bernoulli’s Theorem). 

- He realized an important part of Leibnitz’s program for developing a new, probability logic, etc. 

According to Bernoulli’s scientific diary, Meditationes, he studied probability in the 1680s under the influence of Pascal, Port-Royal Logic[9] and Huygens, and developed most of his important results at that time. A very illustrative example Bernoulli discussed in Meditationes was related to a problem concerning a marriage contract between Titius and Caja. Bernoulli analyzed how, under the assumption that the married couple had children and the wife died before the husband, a division of the estate could be realized between Titius and the children depending on whether married couple’s fathers died or not before Caja. Bernoulli provided a discussion on chances that one of those three lived longer than the others. To do so, he listed all possible orders of death and, taking into account that Caja was younger and considering experiences from real-life examples, evaluated her certainty to die first, second and third as[1] 5[, i.e., (translation from [][139][]):] 

One probability, five of which make the entire certainty, 

154[and] 158[, respectively. Then he explained the concept of a posteriori probabilities] (translation from [141]): 

The reason that in card and dice games which are governed solely by chance the expectation can be precisely and scientifically determined is that we can perceive actually and clearly the number of cases in which gain or loss must follow infallibly and that these cases behave indifferently and can each occur with equal facility or when one is more probable than another we can at least determine scientifically by how much it is more probable. But what mortal, I pray you, counts the number of cases, diseases or other circumstances to which 

9EventhenameArsConjectandiwasreminiscenceofArscogitandi.InChap.IVofPartIV,Bernoulli wrote (translation from [10]) “the celebrated author of the Ars cogitandi, a man of great insight and intelligence”. Another translations can be found in [9, 11]. 

25 

2.3 Jacob Bernoulli 

now the old men, now the young men are made subject, and knows whether or not these will be overtaken by death, and determines how much more probable is that one will be taken unawares than another, since all these depend on causes that are completely hidden and beyond our knowledge. 

Generally in civic and moral affaires things are to be understood, in which we of course know that the one thing is more probable, better or more advisable than another; but by what degree of probability or goodness they exceed others we determine only according to probability, not exactly. The surest way of estimating probabilities in these cases is not a priori, that is by cause, but a posteriori, that is, from the frequently observed event in similar examples. 

Bernoulli wrote a good part of Ars Conjectandi in the 1680s. He was never fully satisfied with the text and the book, which he was constantly changing and improving but failed to finish in his lifetime, was printed by his nephew Nicholas only eight years after Jacob’s death. In the book, Bernoulli transformed several particular approaches useful for calculating chances in gambling games to a mathematical calculus applicable to uncertain reasoning in many real-life fields and to a large extent realized what Leibnitz dreamed of. Ars Conjectandi had four parts: 

- In the first part, Bernoulli revised Huygens’ text [72] offering new annotations, numerous comments and generalizations, and provided solutions to problems from Huygens’ text. 

- The second part presented results about theory of permutations and combinations like, for example, the first proof of the binomial theorem for positive integral powers.[10] 

- In the third part Bernoulli solved 24 problems related to games of chances. 

- Finally, the forth part, The use and applications of the previous study to civil, moral, and economic problems, was the most innovative and important part of the book. 

While in the first three parts Bernoulli followed the approach of Huygens, in the last part he changed his language and wrote about probabilities. In Chap.I of Part IV, Bernoulli introduced the main notions and, following Leibnitz, defined probabilities using equally possible cases and explicitly mentioned the subjective and objective conceptions of probabilities (translation from [11]): 

Certainty of some thing is considered either objectively and in itself and means none other than its real existence at present or in the future; or subjectively, depending on us, and consists in the measure of our knowledge of this existence …As to probability, this is the degree of certainty, and it differs from the latter as a part from the whole. Namely, if the integral and absolute certainty, which we designate by letter _α_ or by unity 1, will be thought to consist, for example, of five probabilities, as though of five parts, three of which favor the existence or realization of some event, with the other ones, however, being against it, we will say that this event has 3 _/_ 5 _α_ , or 3 _/_ 5, of certainty. …Possible is that which has at least a low degree of certainty whereas the impossible has either no, or an infinitely small certainty …Morally certain is that whose probability is almost equal to complete certainty so that the difference 

> 10Particular cases of the Binomial Theorem, _(a_ + _x)n_ =[�] _[n] k_ =0 � _nk_ � _a[n]_[−] _[k] x[k]_ , were known from ancient times, while in a more general form, with fractional powers, Theorem was stated without proof in 1676 by Isaac Newton in letters to Leibnitz. 

26 

2 History 

is insensible …Necessary is that, which cannot fail to exist at present, in the future or past …[Contingent] is that which can either exist or not exist at present, in the past or future …what seems to be contingent to one person at a certain moment, will be thought necessary to someone else (or even to the same person) at another time after the causes become known. And so, contingency mainly depends on our knowledge … 

In the next two chapters, Bernoulli introduced some notions that one would expect today in formal logical systems. This great novelty, as Hailperin noted in [63], has not been properly recognized by later commentators. Bernoulli first emphasized that making conjectures meant art of measuring, as exactly as possible, probabilities of things using numbers and weights[11] of arguments (dis)proving those things. 

Since the corresponding notions and techniques were not fully developed at the time, it is not quite clear how Bernoulli understood arguments. Hailperin gave two possible interpretations for an argument [63]: 

- it is a statement which, in the cases when it is true, justifies the conclusion, and 

- it is a pair of two statements, so that there is a deduction from the former to the latter. 

In the sequel Bernoulli listed general postulates[12] about applying arguments. For example (translation from [11]): 

We ought to consider not only the arguments which prove a thing but also all those which can lead to a contrary conclusion, so that, after duly discussing the former and the latter, it will become clear which of them have more weight. It is asked, with respect to a friend very long absent from his fatherland, may we declare him dead? The following arguments favor an answer in the affirmative: During the entire twenty years, in spite of all efforts, we have been unable to find out anything about him; the lives of travelers are exposed to very many dangers from which those remaining at home are exempted …[we should] oppose them by the following supporting the contrary …Perhaps Barbarians held him captive so that he was unable to write …many people are known to have returned unharmed after having been absent even longer … 

However, since complete certitude can only seldom be attained, necessity and custom desire that that, which is only morally certain, be considered as absolutely certain. Therefore, it would be helpful if the authorities determine certain boundaries for moral certainty …so that a judge, unable to show preference to either side, will always have firm indications to conform with when pronouncing a sentence. 

He concluded this discussion by saying (formulated in modern terms) that he was aware that the list of axioms was not complete. 

To calculate probabilities generated by arguments (he called them also “degrees of certainty”), Bernoulli used ideas from the former parts of the book, i.e., the methods proposed by Huygens. He supposed that all cases are equally possible, while if they are not, more frequent cases should be reduced to simpler, equally possible, cases. It seems that Bernoulli somehow assumed that those equipossible cases were mutually exclusive, but he did not mention that explicitly. Bernoulli distinguished arguments that: 

> 11The weight was understood as “the force of the proof”. 

> 12He called them rules or axioms. 

2.3 Jacob Bernoulli 

27 

- exist necessarily and provide evidences contingently, 

- exist contingently and provide evidences necessarily, and 

- exist and provide evidences contingently, 

and illustrated them in the following way. The situation that his brother did not write him for a long time could be caused by brother’s laziness, busyness, or even death. The first argument exists necessarily (since he knows the brother), but provides the evidence contingently (laziness does not prevent writing); the next one exists and provides evidence contingently (the brother could have or haven’t a job), while the last one obviously exists contingently and provides evidence necessarily. It should be noted that later authors, for example, Lambert, Bolzano, and De Morgan, usually considered only necessary inferences. Furthermore, an argument can be: 

- pure, which means that in some cases it proves a thing, while in the other case it does not prove anything, or 

- mixed, if in some cases it proves a thing, while in the other case it proves the contrary. 

In the simplest case, if there are _a_ = _b_ + _c_ cases, and an argument exists contingently (i.e., in _b_ cases) and necessarily provides evidence for a thing (he denoted that by 1), while it does not exist in _c_ cases when it fails to provide anything (denoted by 0): 

Which is, by Coroll. I, Prop. III of the first part, worth _[b]_[·][1][+] _a[c]_[·][0] = _a[b]_[, so that such argument] proves _a[b]_[of the thing, or of the certainty of the thing.] 

After that he proceeded to more complicated situations, including combinations of two or more arguments that can be contingent and mixed [63, 152]. For example, let there be two arguments, and: 

- _b_ and _e_ be the numbers of cases in which the first and the second argument prove a thing, 

- _c_ and _f_ be the numbers of cases in which the first and the second argument prove nothing, or prove the opposite of the thing, and 

- _a_ = _b_ + _c_ , and _d_ = _e_ + _f_ , 

then the weight of the combination of two arguments is calculated as: 

**==> picture [220 x 22] intentionally omitted <==**

In such a complex setting, Shafer pointed in [152], there are situations in which probabilities might be non-additive (i.e., the sum of probabilities of a thing and its opposite is not 1). Indeed, it was written in [8] (translation from [10]): 

But if besides the proofs which serve to prove the thing other pure proofs offer themselves, proofs by which the opposite of the thing is advised, the proofs of both kinds must be weighed separately according to the preceding rules in order that there then may exist a ratio between the probability of the thing and the probability of the opposite of the thing. Whence it must be noted that if the proofs adduced for each side are strong enough, it can happen that the absolute probability of each side notably exceeds half the certainty; i.e., that each of the 

2 History 

28 

alternatives is rendered probable, although relatively speaking one is less probable than the other. And so it can happen that a thing has 2 _/_ 3 certainty and its opposite possesses 3 _/_ 4 certainty … 

As a picturesque example, Bernoulli considered whether a document was antedated. He stated a denying argument that the document was signed by a notary and that between 50 notaries only one might be engaged in fraud. On the other hand, the affirmative arguments were that the public reputation of the notary who signed the document was bad, and that he could expect benefit from the possible cheat. Bernoulli derived that the probability that the document was valid could be estimated as 49/50 of certainty, while 999/1000 of certainty valued the opposite. He concluded that, since he knew that the notary was dishonest, the former possibility could be dismissed. In Hailperin’s interpretation [63] the probabilities of the conclusion “the document is antedated” and its negation are not absolute but conditional. Since the corresponding conditions are different[13] he does not see it as an issue. 

Chapter 4, similarly as in the quotation from Meditationes, distinguished between things for which the number of (un)favorable cases could be determined “by the production of nature or the free will of people” and those depending on hidden causes for which the number of (un)favorable cases could not be discovered a priori. Bernoulli emphasized that in the latter circumstances the corresponding probability could be estimated a posteriori from repeated observations as the ratio between the number of favorable cases and the number of all cases. Those estimations would be contained in intervals with boundaries that could be brought closer and closer by increasing the number of experiments and in this process moral certainty could be reached. In Chap. 5 Bernoulli proved the result,[14] he was developing for 20 years and which he highly appreciated (translation from [11]): 

Both its novelty and its very great usefulness, coupled with its just as great difficulty, can exceed in weight and value all the remaining chapters of this thesis … 

Main Theorem: Finally, the theorem follows upon which all that has been said is based, but whose proof now is given solely by the application of the lemmas stated above. In order that I may avoid being tedious, I will call those cases in which a certain event can happen successful or fertile cases; and those cases sterile in which the same event cannot happen. Also, I will call those trials successful or fertile in which any of the fertile cases is perceived; and those trials unsuccessful or sterile in which any of the sterile cases is observed. Therefore, let the 

> 13More formally, the probabilities are of the forms _P(C_ | _H_ 1 _)_ and _P(_ ¬ _C_ | _H_ 2 _)_ , where _C_ , _H_ 1, and _H_ 2 are the conclusion and hypothesis, respectively. 

14Later called the (Weak) Law of large numbers by Poisson (1781–1840). In modern notation, the statement can be formulated as: Let _p_ be the probability of an event, _ε_ a small positive number, and _c_ a large positive number, then _n_ can be calculated such that 

**==> picture [88 x 21] intentionally omitted <==**

where _Sn_ is the number of success in _n_ binomial trials. 

As an additional argument that Bernoulli did not consider non-additive probabilities, Hailperin argues that using this theorem a posteriori probabilities are obtained from frequencies and that the sum of the relative frequencies of an event and its complement is 1. 

2.3 Jacob Bernoulli 

29 

number of fertile cases to the number of sterile cases be exactly or approximately in the ratio _r_ to _s_ , and hence the ratio of fertile cases to all the cases will be _r_ + _r s_[or] _[r] t_[; which is within the] limits _[r]_[+] _t_[1] and _[r]_[−] _t_[1][. It must be shown that so many trials can be run such that it will be more] probable than any given times (e.g., _c_ times) that the number of fertile observations will fall within these limits rather than outside these limits—i.e., it will be _c_ times more likely than not that the number of fertile observations to the number of all the observations will be in a ratio neither greater than _[r]_[+] _t_[1] nor less than _[r]_[−] _t_[1][.] 

Bernoulli believed that from this celebrated theorem a solution for the inverse problem[15] would follow. In several letters exchanged with Bernoulli, Leibnitz expressed his concerns whether contingent events determined by infinitely many conditions could be properly characterized by finite numbers of experiments, while Bernoulli wrote (translation from [60]): 

I can already determine how many observations must be made in order that it is 100 times, 1000 times, 10000 times, etc., more likely than not—and this is moral certainty—that the ratio between the number of cases which I estimate is legitimate and genuine. 

However, as Hacking pointed out in [60], this is not the case, namely the theorem only enables to compute a conditional probability[16] that the probability _p_ of an event would be within some experimentally determined limits, given the probability _p_ . 

## **2.4 Probability and Logic in the Eighteenth Century** 

Many famous mathematicians in one way or another continued Bernoulli’s work on probability theory: the members of his family—Nicolaus I (1687–1759), Nicolaus II (1695–1726) and Daniel Bernoulli (1700–1782), Pierre Rémond de Montmort (1678–1719),[17] Leonhard Euler (1707–1783), Joseph-Louis Lagrange (1736–1813), Nicolas de Condorcet (1743–1794), Johann Carl Friedrich Gauss (1777–1855), etc. 

## _**2.4.1 Abraham de Moivre**_ 

A pearl amongst outstanding eighteenth century achievements in the field was Abraham de Moivre’s (1667–1754) book The Doctrine of Chances: a method of calculating the probabilities of events in play [38]. In the 1738 edition de Moivre included the chapter “A method of approximating the sum of the terms of the binomial _a_ + _b_ ~~_n_~~ expanded into a series, from whence are deduced some practical rules to estimate the degree of assent which is to be given to experiments” that introduced the concept of the normal distribution as an approximation of the binomial distribution 

> 15To determine probabilities a posteriori from samples. 

> 16More formally: _P( p_ ∈[ _Sn_ ± _ε_ ]| _p)_ . 

> 17Montmort published in 1708 a book, Essay d’analyse sur les jeux de hasard [39], which accelerated the appearance of Jacob Bernoulli’s Ars Conjectandi. 

2 History 

30 

and was the first example of what would later be called the central limit theorem.[18] De Moivre, inspired by Jacob Bernoulli’s approach to determine probabilities from observations, realized that as a result of great importance (all quotations are from the 1756 edition): 

…I’ll take the liberty to say, that this is the hardest Problem that can be proposed on the subject of chance, for which reason I have reserved it for the last, but I hope to be forgiven if my solution is not fitted to the capacity of all readers; however I shall derive from it some conclusions that may be of use to every body …Altho’ the solution of problems of chance often requires that several terms of the binomial _(a_ + _b)[n]_ be added together, nevertheless in veryhighpowersthethingappearssolaborious,andofsogreatdifficulty,thatfewpeoplehave undertaken that task; for besides James and Nicolas Bernoulli, two great Mathematicians, I know of no body that has attempted it; in which, tho’ they have shewn very great skill, and have the praise which is due to their industry, yet some things were farther required; for what they have done is not so much an approximation as the determining very wide limits, within which they demonstrated that the sum of the terms was contained. 

and, similarly as Jacob Bernoulli, believed that it could also be used to solve the inverse problem: 

As, upon the supposition of a certain determinate law according to which any event is to happen, we demonstrate that the ratio of happenings will continually approach to that law, as the experiments or observations are multiplied: so, conversely, if from numberless observations we find the Ratio of the events to converge to a determinate quantity, as to the ratio of _P_ to _Q_ ; then we conclude that this ratio expresses the determinate law according to which the event is to happen …Again, as it is thus demonstrable that there are, in the constitution of things, certain laws according to which events happen, it is no less evident from observation, that those laws serve to wise, useful and beneficent purposes; to preserve the stedfast order of the universe, to propagate the several species of beings, and furnish to the sentient kind such degrees of happiness as are suited to their state …And hence, if we blind not ourselves with metaphysical dust, we shall be led, by a short and obvious way, to the acknowledgment of the great maker and governour of all. 

Under the impression of importance of de Moivre’s result, which gave mathematical formulation to an empirical phenomenon of statistical regularity, it has been usually forgotten that his book offered other original insights that established directions for further researchers. The book began with basic definitions and rules that illustrated de Moivre’s understanding of reasoning about chances. Following Bernoulli, de Moivre defined probability as a ratio: 

Wherefore, if we constitute a fraction whereof the numerator be the number of chances whereby an event may happen, and the denominator the number of all the chances whereby it may either happen or fail, that fraction will be a proper designation of the probability of happening. 

and considered it the primary notion of his theory. Undoubtedly, for de Moivre probabilities were additive: 

> 18It seems that this name was introduced by György Pölya in 1920 [74]. It means that the limit theorem is of central importance in probability. 

2.4 Probability and Logic in the Eighteenth Century 

31 

The fractions which represent the Probabilities of happening and failing, being added together, their sum will always be equal to unity, since the sum of their numerators will be equal to their common denominator: now it being a certainty that an event will either happen or fail, it follows that certainty, which may be conceived under the notion of an infinitely great degree of probability, is fitly represented by unity. These things will easily be apprehended, if it be considered, that the word probability includes a double idea; first, of the number of chances whereby an event may happen; secondly, of the number of chances whereby it may either happen or fail. 

## Expectation was not the primary notion, but a defined one: 

In all cases, the expectation of obtaining any sum is estimated by multiplying the value of the sum expected by the fraction which represents the probability of obtaining it. Thus, if I have 3 chances in 5 to obtain 100 _[L]_ I say that the present value of my expectation is the product of 100 _[L]_ by the fraction[3] 5[, and consequently that my expectation is worth 60] _[L]_[.] 

## De Moivre was the first who considered (in)dependent events: 

Two events are independent, when they have no connexion one with the other, and that the happening of one neither forwards nor obstructs the happening of the other. Two events are dependent, when they are so connected together as that the probability of either’s happening is altered by the happening of the other. 

and gave the multiplication rule to calculate probabilities of compound events: 

Suppose there is a heap of 13 cards of one colour, and another heap of 13 cards of another colour, what is the probability that taking a card at a venture out of each heap, I shall take 1 the two aces? The Probability of taking the ace out of the first heap is 13[:][now][it][being] very plain that the taking or not taking the ace out of the first heap has no influence in the taking or not taking the ace out of the second; it follows, that supposing that ace taken out, the probability of taking the ace out of the second will also be 13[1][; and therefore, those two Events] being independent, the probability of their both happening will be 13[1][×] 13[1][=] 1691[…From] whence it may be inferred, that the probability of the happening of two events dependent, is the product of the probability of the happening of one of them, by the probability which the other will have of happening, when the first is considered as having happened[19] ; and the same rule will extend to the happening of as many events as may be assigned. 

In the above quotation, as Hailperin pointed in [63], de Moivre was the first to consider the notion of conditional probability, although he did not name it. 

## _**2.4.2 Thomas Bayes**_ 

Still without a name, conditional probabilities[20] influenced to a great extent another prominent milestone in development of probability theory—Bayes’ rule. The paper 

> 19In modern notation: _P(A_ ∧ _B)_ = _P(A)_ · _P(B_ | _A)_ . Hailperin noted in [63] that this rule can be also applied to independent events since in that case _P(B_ | _A)_ = _P(B)_ , and _P(A_ ∧ _B)_ = _P(A)_ · _P(B_ | _A)_ = _P(A)_ · _P(B)_ . 

> 20It seems that George Boole in [14] was the first who used this name. According to Shafer [149], Harold Jeffreys introduced the notation _P(A_ | _B)_ only in 1931. 

2 History 

32 

entitled “An essay towards solving a problem in the doctrine of chances” [7] written by Thomas Bayes (1701–1761) was posthumously published, and may have been even repaired[21] by Richard Price (1723–1791). Bayes’ aim was to discuss: 

PROBLEM: Given the number of times in which an unknown event has happened and failed: Required the chance that the probability of its happening in a single trial lies somewhere between any two degrees of probability that can be named. 

that can be seen as a version of the inverse problem. Assuming uniform a priori probabilities, he proposed how to modify initial beliefs by obtaining new information from experiments. In the introduction to the paper Price emphasized great importance ofthatresultanddifferencesbetweenitandwhatBernoullianddeMoivrediscovered: 

These observations prove that the problem enquired after in this essay is no less important than it is curious. It may be safely added, I fancy, that it is also a problem that has never before been solved. Mr De Moivre, indeed, the great improver of this part of mathematics, has in his Laws of Chance, after Bernoulli, and to a greater degree of exactness, given rules to find the probability there is, that if a very great number of trials be made concerning any event, the proportion of the number of times it will happen, to the number of times it will fail in those trials, should differ less than by small assigned limits from the proportion of the probability of its happening to the probability of its failing in one single trial. But I know of no person who has shewn how to deduce the solution of the converse problem to this; namely, ‘the number of times an unknown event has happened and failed being given, to find the chance that the probability of its happening should lie somewhere between any two named degrees of probability’. 

Bayes did not follow Leibnitz, Bernoulli, and de Moivre, but defined: 

The probability of any event is the ratio between the value at which an expectation depending on the happening of the event ought to be computed, and the value of the thing expected upon it’s happening. 

As proper terminology and techniques were not fully developed at the time, Bayes had a lot of trouble formulating and proving statements that are today treated as elementary.[22] For example: 

Prop. 3: The probability that two subsequent events will both happen is a ratio compounded of the probability of the 1st, and the probability of the 2nd on supposition the 1st happens …COROLLARY. Hence if of two subsequent events the probability of the 1st be _a/N_ , and the probability of both together be _P/N_ , then the probability of the 2nd on supposition the 1st happens is _P/a_ . 

Prop. 4: If there be two subsequent events to be determined every day, and each day the probability of the 2nd is _b/N_ and the probability of both _P/N_ , and I am to receive _N_ if both the events happen the first day on which the 2nd does; I say, according to these conditions, the probability of my obtaining _N_ is _P/b_ . …COR. Suppose after the expectation given me in the foregoing proposition, and before it is at all known whether the 1st event has happened or not, I should find that the 2nd event has happened; from hence I can only infer that the event is determined on which my expectation depended, and have no reason to esteem the value of my expectation either greater or less than it was before. 

> 21At least Price withdrew the original introduction and wrote his own, added some remarks and Appendix. 

> 22If properly understood. 

2.4 Probability and Logic in the Eighteenth Century 

33 

Prop. 5 If there be two subsequent events, the probability of the 2nd _b/N_ and the probability of both together _P/N_ , and it being first discovered that the 2nd event has happened, from hence I guess that the 1st event has also happened, the probability I am in the right is _P/b_ .[23] 

It is interesting to mention here that Shafer writes in [149] that these statements show that Bayes mixed the concepts of time and probability in the notion of subsequent events, which is absent from the contemporary timeless understanding of conditional probability. 

The last proposition in the paper provided a solution to the presented problem and estimated, using geometrical approach in terms of the ratio of areas of some rectangles, the chance that the unknown prior probability _x_ of an event which happened _p_ times in _p_ + _q_ experiments belonged to the interval [ _x_ 1 _, x_ 2]. In modern notation, it can be written as in [35]: 

**==> picture [216 x 33] intentionally omitted <==**

Ironically, one cannot find Bayes’ rule[24] in Bayes’ paper. His work was further developed by Laplace. 

## _**2.4.3 Johann Heinrich Lambert**_ 

Jacob Bernoulli’s work on combinations of arguments was further enhanced in the chapter Von dem Wahrscheinlichen from Neues organon [83] written by Johann Heinrich Lambert (1728–1777). Lambert was particularly interested in probabilities of propositions and probabilities inferred from them, which is quite close to the modern approach formalized in probability logics. His work is deeply analyzed in [63, 152]. 

23Richard Price’s remark: What is proved by Mr Bayes in this and the preceding proposition is the same with the answer to the following question. What is the probability that a certain event, when it happens, will be accompanied with another to be determined at the same time? In this case, as one of the events is given, nothing can be due for the expectation of it; and, consequently, the value of an expectation depending on the happening of both events must be the same with the value of an expectation depending on the happening of one of them. In other words; the probability that, when one of two events happens, the other will, is the same with the probability of this other. Call _x_ then the probability of this other, and if _b/N_ be the probability of the given event, and _p/N_ the probability of both, because _p/N_ = _(b/N )_ × _x_ , _x_ = _p/b_ = the probability mentioned in these propositions. 

24A common formulation is 

**==> picture [120 x 28] intentionally omitted <==**

where { _A j_ } is a partition of the sample space. 

2 History 

34 

Lambert considered propositions of the form 

## _A_ is _B_ 

where _A_ and _B_ are predicates. _B_ can be characterized by an argument _C_ ,[25] where _C_ can be a predicate or a combination (conjunction) of predicates. Then, if _A_ is _C_ is necessary, it follows necessarily that _A_ is _B_ . However, if _C_ does not characterize _B_ , i.e., something different from _B_ can be also _C_ , by enumeration or calculation one can find a ratio of the number of favorable cases to the number of all cases, which is the corresponding degree of probability. To determine probabilities, Lambert used an analogy between his descriptions of problems and aleatory calculus. 

For example, suppose that there are several not characterizing arguments of _B_ , i.e., the premises of the form _B_ is _Ci_ are contingent, while _A_ is _Ci_ is necessary. An argument _Ci_ is modeled by a heap of tickets, where each marked ticket denotes a particularly favorable case for _Ci_ is _B_ , and similarly unmarked tickets symbolize unfavorable cases. For every argument for _B_ there is a separate heap and one takes a ticket from each heap. The probability that only unmarked tickets are chosen corresponds to the case that all arguments do not imply _B_ . Assuming independence of arguments, which Lambert did explicitly, the probability that arguments do not prove _B_ is calculated as the product _p_ of the individual probabilities of unmarked tickets, while 1 − _p_ is the degree of probability that the arguments prove[26] _A_ is _B_ . Lambert discussed probabilistic propositions of the forms 4[3] _[A]_[ are] _[B]_[,] _[ C]_[2] 3[is] _[D]_[ and] _E_ is[1][that mean][3] _[A]_[ are also] _[B]_[, the probability that] _[ C]_[is] _[D]_[is] 2 _[F]_ 4[of objects that are] 23[and] _[E]_[has] 2[1][attributes of] _[F]_[. Then, an uncertain inference is] 

**==> picture [71 x 51] intentionally omitted <==**

where _C_ appears to be a typical member of _A_ , i.e., that _A_ has a uniform distribution. In a more complex example, Lambert considered inferences of the form 

**==> picture [204 x 81] intentionally omitted <==**

> 25In modern notation: _B_ ↔ _C_ . 

> 26Hailperin objects that the calculated probability of the form _P(_[�] _i[(][C][i]_[is] _[B][))]_[is][only][the][lower] bound for the probability that _A_ is _B_ . 

35 

2.4 Probability and Logic in the Eighteenth Century 

where _a_ , _e_ ,and _u_ stand for affirmative, negative and undetermined cases, respectively. So, _(_[2] 3 _[a]_[ +][1] 4 _[e]_[ +] 12[1] _[u][)]_[ in the first row means that][2] 3[of objects that are] _[A]_[ are certainly] _B_ , that 4[1][of objects that are] _[A]_[ are certainly not] _[B]_[, while the status of] 121[of objects] that are _A_ is not determined. Hailperin’s interpretation of this inference is 

**==> picture [142 x 72] intentionally omitted <==**

where the undetermined cases are added to both the affirmative and negative cases which produces inequalities. 

Shaferin[152]emphasizedthatLambert,similarlytoBernoulli,usednon-additive probabilities as can be illustrated by: 

**==> picture [191 x 38] intentionally omitted <==**

and (translation from [152]): 

§193. …Thus the probability that the syllogism’s conclusion is negative is[1] 6[, whereas the] probability that it is affirmative is 2[1][. Both probabilities together yield][1] 6[+] 2[1][=][2] 3[…] 

while, similarly as above, Hailperin does not agree with Shafer’s explanation and offers another interpretation where the conclusions are 

**==> picture [245 x 22] intentionally omitted <==**

respectively, which is the same as 

**==> picture [264 x 22] intentionally omitted <==**

## **2.5 Laplace and Development of Probability and Logic in the Nineteenth Century** 

## _**2.5.1 Laplace**_ 

For almost half a century Pierre–Simon Laplace (1749–1827) was the leading developer of probability theory, from 1774 and his first paper Mémoire sur la probabilité 

36 

2 History 

des causes par les événements [84, 111, 158] to 1824, when he added the last supplement to his monumental book[27] Théorie Analytique des Probabilités [87]. The book comprised 40 years of his numerous contributions to probability theory, particularly to: 

- the inverse problem, where he gave the “Bayes’ formula” for a nonuniform distribution of causes, and 

- the central limit theorem, where he generalized de Moivre’s result on the asymptotic normality of the binomial distributions to the case of sums of random variables with the same distributions. 

Laplace’s epistemic approach to probability was clearly formulated already in [85] (translation from [110]): 

We owe to the frailty of the human mind one of the most delicate and ingenious of mathematical theories, namely the science of chance or probabilities. 

His point of view was elaborated in a series of principles in Essai philosophique sur les probabilités [86, 88], a popular introduction to the second edition of Théorie Analytique des Probabilités. Laplace, following his great ancestors, first states that probability is the ratio of the number of favorable cases to the number of all possible cases, assuming that all cases are equipossible. If they are not, one has to carefully determine possible cases, so that probabilities of complex cases will be the appropriate sums of probabilities of mutually exclusive simpler cases. Then he emphasizes importance of the notion of (in)dependent events (the next four translations from [88]): 

One of the most important points of the theory of probabilities and that which lends the most to illusions is the manner in which these probabilities increase or diminish by their mutual combination. If the events are independent of one another, the probability of their combined existence is the product of their respective probabilities. Thus the probability of throwing one ace with a single die is[1] 6[; that of throwing two aces in throwing two dice at the same time] is 36[1][…We cannot better compare this diminution of the probability than with the extinction] of the light of objects by the interposition of several pieces of glass. A relatively small number of pieces suffices to take away the view of an object that a single piece allows us to perceive in a distinct manner. The historians do not appear to have paid sufficient attention to this degradation of the probability of events when seen across a great number of successive generations; many historical events reputed as certain would be at least doubtful if they were submitted to this test. In the purely mathematical sciences the most distant consequences participate in the certainty of the principle from which they are derived. In the applications of analysis to physics the results have all the certainty of facts or experiences. But in the moral sciences, where each inference is deduced from that which precedes it only in a probable manner, however probable these deductions may be, the chance of error increases with their number and ultimately surpasses the chance of truth in the consequences very remote from the principle. 

Without the proper notation, Laplace expresses in words the standard definition for conditional probabilities, i.e., _P(B_ | _A)_ = _P(PA(_ ∩ _A)B)_[,][that][for][two][mutually][depended] 

> 27“…the most influential book on probability and statistics ever written”, claims Anders Hald in [67]. 

2.5 Laplace and Development of Probability … 

37 

events the probability of the compound event is _P(A_ ∩ _B)_ = _P(A)P(B_ | _A)_ , and finally Bayes’ rule in the contemporary form: 

Each of the causes to which an observed event may be attributed is indicated with just as much likelihood as there is probability that the event will take place, supposing the event to be constant. The probability of the existence of any one of these causes is then a fraction whose numerator is the probability of the event resulting from this cause and whose denominator is the sum of the similar probabilities relative to all the causes; if these various causes, considered á priori, are unequally probable, it is necessary, in place of the probability of the event resulting from each cause, to employ the product of this probability by the possibility of the cause itself. This is the fundamental principle of this branch of the analysis of chances which consists in passing from events to causes. 

This principle gives the reason why we attribute regular events to a particular cause. Some philosophers have thought that these events are less possible than others and that at the play of heads and tails, for example, the combination in which heads occurs twenty successive times is less easy in its nature than those where heads and tails are mixed in an irregular manner. But this opinion supposes that past events have an influence on the possibility of future events, which is not at all admissible. The regular combinations occur more rarely only because they are less numerous. If we seek a cause wherever we perceive symmetry, it is not that we regard a symmetrical event as less possible than the others, but, since this event ought to be the effect of a regular cause or that of chance, the first of these suppositions is more probable than the second. 

An important part of Laplace’s work was devoted to applications of uncertain reasoning. He considered problems in demography (for example to o determine the size of the French population), astronomical observations, jurisprudence. Concerning mistakes of witnesses and juries Laplace estimated chances that accused persons were wrongly judged and concluded: 

The impossibility of amending these errors is the strongest argument of the philosophers who have wished to proscribe the penalty of death. 

## _**2.5.2 Bernard Bolzano, Augustus de Morgan, Antoine Cournot**_ 

Bernard Bolzano (1781–1848) described probability as a part of logic in Wissenschaftslehre [13]. He discussed a notion[28] called validity (in [63]), and satisfiability (in [136]), of propositions. In fact, those propositions were predicates with one free variable. The degree of validity of a proposition _A(x)_ can be seen as its absolute probability, i.e., as the usual ratio of favorable cases to the total number of cases | _x_ ∈ _U_ | _U_ : _A_ | _(x)_ | , for the corresponding set _U_ of objects. Probability was used to measure a relation (relative validity in [63], and comparative satisfiability in [136]) between propositions. The relative validity of a proposition _M_ with respect to a set of propositions _A_ , _B_ , _C_ ,…was actually the conditional probability _P(M_ | _A_ ∧ _B_ ∧ _C_ ∧ _. . .)_ . To calculate the degree of probability of _M_ wrt. _A_ , _B_ , _C_ , …, Bolzano divided _U_ into 

28Güiltigkeit. 

2 History 

38 

equipossible mutually exclusive _K_ 1, _K_ 2, …, _Kk_ , and counted the number _m_ of _K_ ’s which validated _M_ ∧ _A_ ∧ _B_ ∧ _C_ ∧ _. . ._ , and the number _k_ of _K_ ’s which validated _A_ ∧ _B_ ∧ _C_ ∧ _. . ._ . Then, the sought degree of probability was _[m] k_[. He considered an] inference rule of the form (translation from [63]): 

For if we accept propositions _A_ , _B_ , _C_ , _D_ , …then this proposition tells us whether we should also accept _M_ . If _M_ becomes true in more than half the cases in which _A_ , _B_ , _C_ , _D_ , …are true, the truth of _A_ , _B_ , _C_ , _D_ , …entitles us to accept _M_ as well, otherwise not. 

which Hailperin interpreted as 

If _P(M_ | _A_ ∧ _B_ ∧ _C_ ∧ _. . .)_ ≈ 1 and _A_ ∧ _B_ ∧ _C_ ∧ _. . ._ , therefore accept _M_ , 

understanding “more than half” as “practically all”. Bolzano formulated some theorems about conditional probability (i.e., about relative validity), given below in modern notation: 

- _P(M_ | _A_ ∧ _B_ ∧ _C_ ∧ _. . .)_ ≤ 1, 

- _P(_ ¬ _M_ | _A_ ∧ _B_ ∧ _C_ ∧ _. . .)_ = 1 − _P(M_ | _A_ ∧ _B_ ∧ _C_ ∧ _. . .)_ , etc. 

Hailperin found several mistakes in those statements, like, for example, in 

- _P(M_ ∧ _N_ | _A_ ∧ _B_ ∧· · · ∧ _D_ ∧ _E_ ∧ _. . .)_ = _P(M_ | _A_ ∧ _B_ ∧ _. . .)_ · _P(N_ | _D_ ∧ _E_ ∧ _. . .)_ 

which is valid only under the restricted assumption about independence of propositions. On the other hand, he emphasized that Bolzano recognized another common error in the contemporary methods in uncertain reasoning that the probability of a conclusion is equal to the product of the probabilities of the corresponding premises, namely that: 

- If _M_ follows from _A_ , _B_ , …, _C_ , then _P(M)_ = _P(A)_ · _P(B)_ · · · _P(C)_ 

which is due to two causes. First, the probability of _M_ is only bounded from below by the probability of the conjunction of the premises. That issue will be addressed by a generalization of the modal axiom _K_ in Sect. 3.4 (Lemma 3.1(1)). And second, without independence of the premises, the product of the probabilities of the premises would not be equal to the probability of the conjunction of the premises. 

Augustus De Morgan (1806–1871) devoted a significant part of his work to analyzing relationships between logic and probability. He had important influence on Isaac Todhunter (1820–1884), who published extensive History of the Mathematical Theory of Probability from the Time of Pascal to that of Laplace [164], and on George Boole. De Morgan’s Theory of Probabilities [40] was the first review on probability theory and its applications in English. He gave in [41, 42, 175] an exposition of Laplacian theory of probability concluding that: 

If we can make a few reflecting individuals understand, that, be the theory of probabilities true or false, valuable or useless, its merits must be settled by reference to something more than the consideration of a few games at cards, we shall have done all which we ventured to propose to ourselves. 

2.5 Laplace and Development of Probability … 

39 

De Morgan had a subjective, epistemic approach to probability (quotations from his Formal logic, or, the calculus of inference, necessary and probable [43]): 

We have lower grades of knowledge, which we usually call degrees of beliefs but they are really degrees of knowledge …It may seem a strange thing to treat knowledge as a magnitude, in the same manner as length, or weight, or surface. This is what all writers do who treat of probability, and what all their readers have done, long before they ever saw a book on the subject. But it is not customary to make the statement so openly as I now do: and I consider that some justification of it is necessary. By degree of probability we really mean, or ought to mean, degree of belief …I will take it then that all the grades of knowledge, from knowledge of impossibility to knowledge of necessity, are capable of being quantitatively conceived, 

and shared with Bolzano the view that numerical probability. i.e., probabilistic inference, is a part of formal logic: 

The old doctrine of modals is made to give place to the numerical theory of probability. Many will object to this theory as extralogical …I cannot understand why the study of the effect which partial belief of the premises produces with respect to the conclusion, should be separated from that of the consequences of supposing the former to be absolutely true, 

which was elaborated in chapters On the numerically definite syllogism, On probability and On probable inference of [43]. Since De Morgan conceived probability as a measure of knowledge, he had to justify the basic principles of probability. For example: 

Now, whether we shall proceed, or stop short at this point, depends upon our acceptance or non-acceptance of the following POSTULATE:- 

When any number of events are disjunctively possible, so that one of them may happen, but not more than one, the measure of our belief that one out of any some of them will happen, ought to be the amount of the measures of our separate beliefs in each one of those some. I mean that any one would say, _A_ , _B_ , _C_ , being things of which not more than one can happen, my belief that one of the three will happen is the sum of my separate beliefs in _A_ , and in _B_ , and in _C_ . This is the postulate on which the balance depends; and there is a similar postulate before we can use the physical balance. The only difference (and that but apparent) is that we are to speak of weights collectively, and of events disjunctively. The weight of the (conjunctive) mass is the sum of the weights of its parts: the credibility of the (disjunctive) event is the sum of the credibilities of its components …The laws of matter and mind being both what they are, the connexion between physical collection and mental summation is, I grant, necessary: the simplest of manual, and the simplest of mental, operations, are and, with us, must be, concomitants … 

He discussed uncertain reasoning with necessary valid inferences (he called them arguments) and probable premises (testimonies) by analyzing some examples. Hailperin in [63] noticed some systematical failures in the work of De Morgan: disregarding of (in)dependence of components of compound events, proclaiming the probability of premises which necessarily imply a conclusion to be the probability of the conclusion, etc. 

Problem 3. Arguments being supposed logically good, and the probabilities of their proving their conclusions (that is, of all their premises being true) being called their validities, let there be a conclusion for which a number of arguments are presented, of validities _a_ , _b_ , _c_ , &c. Required the probability that the conclusion is proved …Testimonies are all true together or all false together: but one of the arguments may be perfectly sound, though all the rest 

2 History 

40 

be preposterous. The question then is, what is the chance that one or more of the arguments proves its conclusion. That all shall fail, the probability is[29] _a_[′] _b_[′] _c_[′] _. . ._ that all shall not fail, the probability is 1 − _a_[′] _b_[′] _c_[′] _. . ._ 

By denoting the conclusion, premises, their probabilities and arguments as _C_ , _Ai_ , _P(Ai )_ = _ai_ , and _Ai_ → _C_ , respectively, Hailperin pointed out that De Morgan’s result is correct if _P(_ ∧ _i_ ¬ _Ai )_ = _Πi P(_ ¬ _Ai )_ , i.e. if the premises are independent. 

Problem 6. Given an assertion, _A_ , which has the probability _a_ ; what does that probability become, when it is made known that there is the probability _m_ that _B_ is a necessary consequence of _A_ , _B_ having the probability _b_ ? And what does the probability of _B_ then become? 

Hailperin translated this as: if _P(A)_ = _a_ , _P(B)_ = _b_ , what are the conditional probabilities _P(A_ | _P(A_ → _B)_ = _m)_ and _P(B_ | _P(A_ → _B)_ = _m)_ ? Again, under the assumption of independence which was not mentioned, De Morgan represented events (with probabilities that should be found) as conjunctions of other possibly negated events with known probabilities and calculated odds _P(A)_ : _P(_ ¬ _A)_ = _(a(_ 1 − _mb_[′] _))/a_[′] , and _P(B)_ : _P(_ ¬ _B)_ = _b/(b_[′] _(_ 1 − _ma))_ . 

Antoine Cournot (1801–1877) in [31] laid the foundation for frequentism in probability by stating (translation from [151]): 

The physically impossible event is therefore the one that has infinitely small probability, and only this remark gives substance—objective and phenomenal value—to the theory of mathematical probability. 

Later, in the twentieth century, Lévy wrote that the principle combined with Bernoulli’s theorem gives objective probabilities of events [102], while Kolmogorov and Borel understood it as the principle which connects the mathematical theory of probability with the real world [151]. 

## _**2.5.3 George Boole**_ 

The design of the following treatise is to investigate the fundamental laws of those operations of the mind by which reasoning is performed; to give expression to them in the symbolical language of a Calculus, and upon this foundation to establish the science of Logic and construct its method; to make that method itself the basis of a general method for the application of the mathematical doctrine of Probabilities; and, finally, to collect from the various elements of truth brought to view in the course of these inquiries some probable intimations concerning the nature and constitution of the human mind …The general doctrine and method of Logic above explained form also the basis of a theory and corresponding method of Probabilities …Hence the subject of Probabilities belongs equally to the science of Number and to that of Logic. 

wrote George Boole (1815–1864) in An investigation of the laws of thought [14] where almost half of the text was devoted to the relationship between logic and 

> 29 _a_ ′ means 1 − _a_ . 

2.5 Laplace and Development of Probability … 

41 

probability. Boole’s understanding of probability was that it is founded upon partial knowledge about the relative frequency of occurrences of events. Instead of considering the numerical probability of the occurrence of an event, Boole often expressed it as the probability of the truth of the proposition declaring that the event will occur. Hailperin argued in [62] that, although the other authors—as, for example, Lambert and Bolzano—shared the same approach, Boole’s development of logical calculus was the enabling technology providing advantages of that substitution. Boole listed seven principles as the basis for the above mentioned doctrine. The principles, mostly taken from Laplace, corresponded to additivity of probabilities, probabilities of (in)dependent events, Bayes’ theorem for a priori equally probable causes, etc. For example, Principle 4 defined conditional probability, but provided neither the name nor the proper symbolism: 

4th. The probability that if an event, _E_ , take place, an event, _F_ , will also take place, is equal to the probability of the concurrence of the events _E_ and _F_ , divided by the probability of the occurrence of _E_ . 

Boole asserted the relative sufficiency of the principles, namely that by combining these principles one can calculate the probability of a compound event that depends on a set of independent events with known probabilities. He worked with conditional propositions of the form: if the proposition _X_ is true, the proposition _Y_ is true, and calculated their probabilities, which he called (but in only one place in the book) conditional probabilities. 

Already in the introduction Boole stated one of his main goals: 

…it is not clear that any advance has been made toward the solution of what may be regarded as the general problem of the science, viz.: Given the probabilities of any events, simple or compound, conditioned or unconditioned: required the probability of any other event equally arbitrary in expression and conception. In the statement of this question it is not even postulated that the events whose probabilities are given, and the one whose probability is sought, should involve some common elements, because it is the office of a method to determine whether the data of a problem are sufficient for the end in view, and to indicate, when they are not so, wherein the deficiency consists. This problem, in the most unrestricted form of its statement, is resolvable by the method of the present treatise … 

Boole’s method constitutes essentially the decision procedure for probability logic.[30] The method basically consisted of two phases: 

- first, using his algebraic laws written in the symbolical language of the logical calculus, Boole expressed the event with the unknown probability as a combination of other events, and 

- second, he constructed a function of known probabilities to calculate the desired probability. 

The following example[31] was used to illustrate the method: 

> 30That would, more than one century later, be rediscovered independently several times [69]. 

> 31In the example, and elsewhere in the book, Boole used the notations of the form: 

- 1 to indicate that all the elements of the class must be taken, 

2 History 

42 

Ex. 1. The probability that it thunders upon a given day is _p_ , the probability that it both thunders and hails is _q_ , but of the connexion of the two phænomena of thunder and hail, nothing further is supposed to be known. Required the probability that it hails on the proposed day. Let _x_ represent the event—It thunders. Let _y_ represent the event —It hails. Then _xy_ will represent the event—It thunders and hails; and the data of the problem are 

Prob _., x_ = _p,_ Prob _., xy_ = _q._ 

There being here but one compound event _xy_ involved, assume, according to the rule, 

**==> picture [180 x 9] intentionally omitted <==**

Our data then become 

**==> picture [204 x 10] intentionally omitted <==**

and it is required to find Prob., _y_ . Now (1) gives 

**==> picture [191 x 20] intentionally omitted <==**

Hence (XVII. 17) we find 

**==> picture [133 x 8] intentionally omitted <==**

**==> picture [135 x 8] intentionally omitted <==**

and the equations of the General Rule, viz., 

**==> picture [68 x 47] intentionally omitted <==**

become, on substitution, and observing that _A_ = _ux_ , _C_ = _(_ 1− _u)(_ 1− _x)_ , and that _V_ reduces to _x_ + _(_ 1 − _u)(_ 1 − _x)_ , 

**==> picture [119 x 43] intentionally omitted <==**

from which we readily deduce, by elimination of _x_ and _u_ , 

**==> picture [198 x 10] intentionally omitted <==**

(Footnote 31 continued) 

- 0, on the other hand, means that elements of the class must not be taken, 

- 0 

- • 0[to represent an indefinite class, i.e., that all, some, or none of the elements of the class must] be taken, and 1 

- • 0[, as the algebraic symbol of infinity, implies that the corresponding class is 0.] 

Thus, according to Hailperin, the form 

**==> picture [92 x 19] intentionally omitted <==**

can be interpreted as _w_ = _A_ + _νC_ , and _D_ = 0, where _ν_ is indefinite. 

2.5 Laplace and Development of Probability … 

43 

In this result _c_ represents the unknown probability that if the event _(_ 1− _xy)(_ 1− _x)_ happen, the event _y_ will happen. Now _(l_ − _u)(l_ − _x)_ = _(l_ − _xy)(_ 1 − _x)_ = 1 − _x_ , on actual multiplication. Hence _c_ is the unknown probability that if it do not thunder, it will hail. 

The general solution (2.3) may therefore be interpreted as follows: The probability that it hails is equal to the probability that it thunders and hails, _q_ , together with the probability that it does not thunder, 1 − _p_ , multiplied by the probability _c_ , that if it does not thunder it will hail. And common reasoning verifies this result. 

If _c_ cannot be numerically determined, we find, on assigning to it the limiting values 0 and 1, the following limits of Prob., _y_ , viz.: 

Inferior limit = _q._ Superior limit = _q_ + 1 − _p._ 

On a more fine-grained level, the method was not completely correct. It was critically analyzed already by Alexander Macfarlane [62, 107] in 1879, and Platon Sereyevich Poretskiy in 1887 [159]. Much later, a systematic consideration was given in [61, 62], where Hailperin discussed the appropriate interpretations and corrections using the linear programming approach, and presented the best possible probability boundaries for logical functions of events. Hailperin criticized Boole for: 

- restricting disjunction to be exclusive, so that he could apply additivity to calculate probabilities of disjunctively compound events, and 

- assuming that all events can be expressed as combinations of simple stochastically independent events, he obtained probabilities of conjunctively compound events as products of probabilities of their constituents. 

Furthermore, Hailperin noted that Boole did not fully distinguish conditional probabilities from probabilities of conditionals (in modern notation _P(B_ | _A)_ and _P(B_ → _A)_ , respectively). Still, Hailperin and many others recognized the full worth of Boole’s ideas and confirmed that The laws of thought was the most successful followup of the idea about probability logic for almost 200 years since Leibnitz announced the challenging program. 

## _**2.5.4 J. Venn, H. MacColl, C. Peirce, P. Poretskiy**_ 

John Venn (1834–1923) in [167] examined laws according to which beliefs (acquired by inferences based on induction or analogy, that depend on testimonies or memories) of different strengths could be obtained. While rejecting the subjective view of probability and promoting the frequentism (citations from [167]): 

The probability is nothing but that proportion, and is unquestionably in this case derived from no other source but the statistics themselves … 

Venn proposed logical treatment of probability: 

With what may be called the Material view of Logic as opposed to the Formal or Conceptualist, with that which regards it as taking cognisance of laws of things and not of the laws of our own minds in thinking about things, I am in entire accordance. Of the province of 

2 History 

44 

Logic, regarded from this point of view, and under its widest aspect, Probability may, in my opinion, be considered to be a portion. The principal objects of this Essay are to ascertain how great a portion it comprises, where we are to draw the boundary between it and the contiguous branches of the general science of evidence, what are the ultimate foundations upon which its rules rest, what the nature of the evidence they are capable of affording, and to what class of subjects they may most fitly be applied. 

One of the main problems in Venn’s approach [167, 168] was to properly introduce theconceptofinfiniteseriesofthingsoreventswithcontinuallyincreasinguniformity whilehavingonlyarbitrarilylong,butstillfinite,series.Thatissuewaslateraddressed by Hans Reichenbach [159]. 

Charles S. Peirce (1839–1887) first, like Venn, had an objectivist approach to probability, but in his latter days he proposed some kind of propensity interpretation of probability. He assigned probability to an argument, with premises and a conclusion, rather than to a proposition or an event, and in that sense all probabilities are conditional probabilities [20]. Peirce introduced a symbol for conditional probability,[32] considered its properties, for example[33] : 

- _aba_ = _bab_ 

- _(_ 1 − _b)a_ = 1 − _ba_ , 

clearly distinguished conditional probability from probability of conditional [63], while in calculations did not generally assume independence of events, as Boole did. Among his numerous contributions to logic, Peirce analyzed Boole’s work on logic and probability, and noticed several mistakes and limitations. For example, in [115], he wrote: 

It being known what would be the probability of _Y_ , if _X_ were to happen, and what would be the probability of _Z_ , if _Y_ were to happen; what would be the probability of _Z_ , if _X_ were to happen? But even this problem has been wrongly solved by him. For, according to his solution, where _p_ = _Y_ [ _X_ ], _q_ = _Z_ [ _Y_ ], _r_ = _Z_ [ _X_ ], _r_ must be at least as large as the product of _p_ and _q_ . But if _X_ be the event that a certain man is a negro, _Y_ the event that he is born in Massachusetts, and _Z_ the event that he is a white man, then neither _p_ nor _q_ is zero, and yet _r_ vanishes. 

Peirce distinguished: 

- deduction, 

- induction, and 

- retroduction (abduction) 

as fundamentally different kinds of reasoning [26]: 

Deduction is that mode of reasoning which examines the state of things asserted in the premisses, forms a diagram of that state of things, perceives in the parts of that diagram relations not explicitly mentioned in the premisses, satisfies itself by mental experiments upon the diagram that these relations would always subsist, or at least would do so in a certain proportion of cases, and concludes their necessary, or probable, truth. 

> 32 _ba_ denotes the frequency of _b_ ’s among the _a_ ’s. 

> 33In modern notation: _P(A)P(B_ | _A)_ = _P(B)P(A_ | _B)_ and _P(_ ¬ _B_ | _A)_ = 1 − _P(B_ | _A)_ . 

2.5 Laplace and Development of Probability … 

45 

Induction is that mode of reasoning which adopts a conclusion as approximate, because it results from a method of inference which must generally lead to the truth in the long run. For example, a ship enters port laden with coffee. I go aboard and sample the coffee. Perhaps I do not examine over a hundred beans, but they have been taken from the middle, top, and bottom of bags in every part of the hold. I conclude by induction that the whole cargo has approximately the same value per bean as the hundred beans of my sample. All that induction can do is to ascertain the value of a ratio. 

Retroduction is the provisional adoption of a hypothesis, because every possible consequence of it is capable of experimental verification, so that the persevering application of the same method may be expected to reveal its disagreement with facts, if it does so disagree. For example, all the operations of chemistry fail to decompose hydrogen, lithium, glucinum, boron, carbon, nitrogen, oxygen, fluorine, sodium, …gold, mercury, thallium, lead, bismuth, thorium, and uranium. We provisionally suppose these bodies to be simple; for if not, similar experimentation will detect their compound nature, if it can be detected at all. 

which could be illustrated by: 

- by induction, from the hypothesis that beans are from this bag, and the result that these beans are white, the rule that all the beans from this bag are white is obtained, while 

- by retroduction, from the rule that all the beans from this bag are white, and the result that these beans are white, the hypothesis that these beans are from this bag is formulated. 

Hediscriminatedbetweenthedifferentkindsofimperfection—probability,verisimilitude or likelihood, and plausibility and associated them with deduction, induction and abduction, respectively [116]: 

By Plausible, I mean that a theory that has not yet been subjected to any test, although more or less surprising phenomena have occurred which it would explain if it were true, is in itself of such a character as to recommend it for further examination or, if it be highly plausible, justify us in seriously inclining toward belief in it, as long as the phenomena be inexplicable otherwise. 

I call that theory likely which is not yet proved but is supported by such evidence that if the rest of the conceivably possible evidence should turn out upon examination to be of a similar character, the theory would be conclusively proved. 

Hugh MacColl (1837–1909), independently of Peirce, provided a symbol for conditional probability and investigated the corresponding properties. He attached probabilities to propositions and not to arguments [63]: 

The symbol _xa_ denotes the chance that the statement _x_ is true on the assumption that the statement _a_ is true. 

Besides the standard truth values he suggested, with probabilistic motivation, the modalities certain, impossible and variable, and classified statements in pure logic as[34] (the next two citations from [104]): 

34He mixed here syntax and semantics. 

46 

2 History 

In pure or abstract logic statements are represented by single letters, and we classify them according to attributes as true, false, certain, impossible, variable, respectively denoted by the five Greek letters _τ_ , _ι_ , _ϵ_ , _η_ , _θ_ …The symbol _A[τ]_ only asserts that _A_ is true in a particular case or instance. The symbol _A[ϵ]_ asserts more than this: it asserts that _A_ is certain, that _A_ is always true (or true in every case) within the limits of our data and definitions, that its probability is 1 …The symbol _A[η]_ asserts more than this; it asserts that _A_ contradicts some datum or definition, that its probability is 0 …The symbol _A[θ]_ ( _A_ is a variable) is equivalent to _A_[−] _[η] A_[−] _[ϵ]_ ; it asserts that _A_ is neither impossible nor certain, that is, that _A_ is possible but uncertain. In other words, _A[θ]_ asserts that the probability of _A_ is neither 0 nor 1, but some proper fraction between the two …The symbol _A[B]_ : _C[D]_ is called an implication, and means _(A[B] C_[−] _[D] )[η]_ , or its synonym _(A_[−] _[B]_ + _C[D] )[ϵ]_ …Let the symbol _π_ temporarily denote the word possible, let _p_ denote probable, let _q_ denote improbable, and let _u_ denote uncertain …We shall then, by definition, have _(A[π]_ = _A_[−] _[η] )_ and _(A[u]_ = _A_[−] _[ϵ] )_ while _A[p]_ and _A[q]_ will respectively assert that the chance of _A_ is greater than 2[1][, that it is less than] 2[1][.] 

MacColl contributed both to classical and to non-classical modal logic but for long time his achievements were often forgotten and attributed to others. His interpretation of syllogisms as inferences defined in terms of implication, for example: 

Barbara asserts that “If every _X_ is _Y_ , and every _Y_ is _Z_ , then every _X_ is _Z_ ”, which is equivalent to _(S[X]_ : _S[Y] )(S[Y]_ : _S[Z] )_ : _(S[X]_ : _S[Z] )_ . 

allowed him to develop, contemporaneously with Frege, propositional logic as a branch of logic independent of the class calculus or term logic of the traditional syllogisms [159]. MacColl was the first who discussed the paradoxes of material implication [105]: 

For nearly thirty years I have been vainly trying to convince them that this assumed invariable equivalence between a conditional (or implication) and a disjunctive is an error …Take the two statements “He is a doctor” and “He is red-haired”, each of which, is a variable, because it may be true or false. Is it really the fact that one of these statements implies the other? Speaking of any Englishman taken at random out of those now living, can we truly say of him “If he is a doctor he is red-haired”, or “if he is red-haired he is a doctor?” 

This dissatisfaction with the material implication led to the notion of the strict implication [106, 121]: 

…with Mr Russell the proposition _A_ implies _B_ means _(AB_[′] _)[ι]_ , whereas with me it means[35] _(AB_[′] _)[η]_ . 

While Rescher listed MacColl as one of the founders of many-valued logics in [134], Simons argued against that, and understood it as a modal probability logic [154]. Platon Sergeyevich Poretskiy (1846–1907) in [120] tried 

…to give scientific form to Boole’s deep, but vague and unproved, idea of applying mathematical logic to the theory of probability. 

He developed a calculus of logical equations and applied it to problems in the probability theory [159]. In Russia, in the second half of the nineteenth century and the first decades of the twentieth century, the research related to the probability theory 

> 35In modern terms: _A_ and ¬ _B_ is false, _A_ and ¬ _B_ is impossible, respectively. 

2.5 Laplace and Development of Probability … 

47 

was focused on other issues [22, 147]: Pafnuty Lvovich Chebyshev (1821–1894) and his students and followers[36] generalized Laplace’s and Poisson’s law of large numbers [12, 27–29, 109, 165], gave the central limit theorem [28], introduced and analyzed sequences of random variables in which the future variable is determined by the present variable only, i.e., Markov chains [108], but their great achievements are out of the scope of this text. 

## **2.6 Rethinking the Foundations of Logic and Probability in the Twentieth Century** 

The second half of nineteenth and the beginning of twentieth century were marked by significant efforts to establish foundations of mathematics. These efforts were caused by three crises in mathematics in nineteenth century, which for the first time opened a question of the nature of mathematical truth and reliability of mathematical knowledge. The first crisis was in Analysis, resulting from careless use of infinitesimals, for which there was no firm foundation and this resulted in suspicions or incorrect proofs. The second crisis was the discovery of non-Euclidean geometries (and proofs of their equiconsistency with Euclidean geometry), which brought an end to the general belief that Euclidean geometry is “The Truth” about space. The third developed toward the end of nineteenth century. Just as the set theory started looking not only as a powerful tool but also as a good candidate for the foundations of mathematics, numerous paradoxes started appearing. While the first crisis seemed to be resolved by replacing infinitesimals by epsilon-delta technique, and by defining real numbers from rationals using Cauchy sequences or Dedekind cuts, the second and especially the third crisis demanded more radical solutions. 

Gottlob Frege (1848–1925) criticized mathematicians, who were mostly satisfied with deriving real numbers from natural numbers, and embarked on an ambitious project of deriving the whole of mathematics from some elementary logical principles, inventing in the process the predicate (quantifier) logic [52]. Frege introduced binary, ternary, etc., relations, which enabled him to introduce the second, third, etc., quantifiers, bringing thus logic out of the dead end into which Aristotle’s syllogisms stranded it. Namely, already scholastics realized that the main task in the development of logic should be to somehow introduce the “second generality”, i.e., the second quantifier, into syllogisms. However, the influence of Aristotle’s analysis of language and his assertion that the basic element to which all language can be reduced is “subject-predicate”, meaning that all language is based on unary predicates, was so strong that nobody, even such great minds as Leibnitz, did dare think out of that box. It seems incredible that such a simple and obvious step was sufficient to bring logic out of more than 2000 years of virtual standstill, but Frege was the first 

> 36Andrei Andreevich Markov (1856–1922), Alexander Alexandrovich Chuprov (1874–1926), Sergei Natanovich Bernstein (1880–1968), Yakov Viktorovich Uspenski (1883–1947), just to mentioned some of them. 

2 History 

48 

who dared make it. His second step was even bolder: he derived the set theory (and from it the arithmetic of natural numbers) from just two obvious logical axioms. One was that two sets are equal just in case they have the same members and the other was that for every property, there is the set of all objects having that property. As Frege’s book was being printed, a Ph.D. student Bertrand Russell derived a paradox from the second axiom—so-called Russell’s paradox, destroying thus the Frege’s dream. On the other hand Russell popularized Frege’s predicate calculus (which had been mostly ignored, due to his awkward two-dimensional notation) and published, with Whitehead, immensely influential Principia Mathematica [172] which tried to resurrect the Frege’s program and which played very significant role in the rise of mathematical logic in the first decades of twentieth century, culminating with Kurt Gödel’s (1904–1977) proof of completeness of first order logic [57]. 

It is interesting that from the viewpoint of this book, which is devoted to connections between logic and probability, Frege’s influence might be considered as negative. Namely, Frege’s interest being in founding mathematics, and mathematical truths being necessary (not contingent), there was no room for probability in his approach. He considered propositions to be names for truth or falsity and those truth values had a special status that had nothing to do with probabilities. Ironically, a century after Frege, towards the end of twentieth century, “proofs with probability” appeared in mathematics. Some statements in number theory were shown to be true—with very high probability, e.g., Robert Solovay and Volker Strassen developed a probabilistic test to check if a number is composite, or (with high probability) prime [156, 157]. The rapid development of logic in the first half of the twentieth century was the development of logic of necessary mathematical truth, and its elegance and effectiveness completely eclipsed the probability logic despite the efforts of Keynes, Reichenbach, Carnap and others that continued Boole’s approach connecting probability and logic. 

At the same time, beside the classical definition where the probability of an event is the quotient of the numbers of the favorable and all possible outcomes, some alternative views were proposed: frequency, logical, and subjective interpretations, etc. Particularly, influential was the measure-theoretical approach which resulted in Andrei Nikolaevich Kolmogorov’s axiomatic system for probability. Since those works the mainstreams of mathematical logic and probability theory were almost completely separated until the middle of the 1960s. 

## _**2.6.1 Logical Interpretation of Probability**_ 

In this context probability logic can be seen as a generalization of deductive logic which formalizes a broader notion of inference based on the notion of confirmation[37] which one set of propositions, i.e., evidences or premises, brings to another set of propositions, conclusions. 

> 37Viewed as a generalization of the notion of classical implication. 

2.6 Rethinking the Foundations of Logic … 

49 

John Maynard Keynes (1883–1946), following Leibnitz,[38] conceived of probability as a part of logic, i.e., as a relation between propositions which represents an objective estimation of non-personal knowledge (citations from [78]): 

The Theory of Probability is concerned with that part [of our knowledge] which we obtain by argument, and it treats of the different degrees in which the results so obtained are conclusive or inconclusive …The Theory of Probability is logical, therefore, because it is concerned with the degree of belief which it is rational to entertain in given conditions, and not merely with the actual beliefs of particular individuals, which may or may not be rational. Given the body of direct knowledge which constitutes our ultimate premisses, this theory tells us what further rational beliefs, certain or probable, can be derived by valid argument from our direct knowledge. This involves purely logical relations between the propositions which embody our direct knowledge and the propositions about which we seek indirect knowledge …Let our premisses consist of any set of propositions _h_ , and our conclusion consist of any set of propositions _a_ , then, if a knowledge of _h_ justifies a rational belief in _a_ of degree _α_ , we say that there is a probability-relation of degree _α_ between _a_ and _h_[39] …Between two sets of propositions, therefore, there exists a relation, in virtue of which, if we know the first, we can attach to the latter some degree of rational belief. This relation is the subject-matter of the logic of probability. 

For Keynes, there exists a unique rational probability relation between sets of premises and conclusions, so that from valid premises, one could in a rational way obtain a belief in the conclusion. It means that the conclusion sometimes, or even very often, only partially follows from its premises. Thus probability extends classical logic. In the same time he did not limit himself to give only numerical meaning to probabilities and that arbitrary probabilities must be comparable.[40] He stated that, although each probability is on a path between impossibility and certainty, different probabilities can lie on different paths: 

I believe, therefore, that the practice of underwriters weakens rather than supports the contention that all probabilities can be measured and estimated numerically …It is usually held that each additional instance increases the generalisation’s probability. A conclusion, which is based on three experiments in which the unessential conditions are varied, is more trustworthy than if it were based on two. But what reason or principle can be adduced for attributing a numerical measure to the increase? …We can say that one thing is more like a second object than it is like a third; but there will very seldom be any meaning in saying that it is twice as like. Probability is, so far as measurement is concerned, closely analogous to similarity. …Some sets of probabilities we can place in an ordered series, in which we can say of any pair that one is nearer than the other to certainty, that the argument in one case is nearer proof than in the other, and that there is more reason for one conclusion than for the other. But we can only build up these ordered series in special cases. If we are given two distinct arguments, there is no general presumption that their two probabilities and certainty can be placed in an order. 

38At the very beginning of the book, Keynes quoted Leibnitz’s demand for new logic which involves probability reasoning. 

> 39This will be written _a/ h_ = _α_ . 

> 40Namely, he believed that probabilities of events or propositions in its widest sense cannot be always associated with numbers from the unit interval of reals. 

50 

2 History 

Incomparable probabilities can arise from uncertainty that can be estimated by overlapping intervals that are not mutually comparable, or when uncertainty is evaluated in terms of vectors: 

Is our expectation of rain, when we start out for a walk, always more likely than not, or less likely than not, or as likely as not …If the barometer is high, but the clouds are black, it is not always necessary that one should prevail over another in our minds … 

Keynes saw probability between sets of propositions as an undefined primitive concept and tried to formalize it. He presented a system of axioms, e.g., 

- Provided that _a_ and _h_ are propositions or conjunctions of propositions or disjunctions of propositions, and that _h_ is not an inconsistent conjunction, there exists one and only one relation of probability _P_ between _a_ as conclusion and _h_ as premiss. Thus any conclusion _a_ bears to any consistent premiss _h_ one and only one relation of probability. 

- Axiom of equivalence: If _(a_ ≡ _b)/ h_ = 1, and _x_ is a proposition, _x/ah_ = _x/bh_ . 

- ~~_(_~~ _aa_ ≡ _a)/ h_ = 1. 

- _ab/ h_ + _ab/ h_ = _a/ h_ . 

- _ab/ h_ = _a/bh_ × _b/ h_ = _b/ah_ × _a/ h_ , etc., 

and then proved a number of theorems about probabilities, for example: 

- _a/ h_ + _a_ ~~_/_~~ _h_ = 1. 

- If _a/ h_ = 1, then _a/bh_ = 1 if _bh_ is not inconsistent. 

Hailperin objects to this formal framework [63]. He explains that Keynes’ formalization does not fulfill modern requirements, i.e., that there is no well defined syntax, that there are no inference rules, that some definitions are not eliminable, etc. Furthermore, the axioms do not allow iterations of probabilities, namely it is not possible to write something like _(a/b_ = _c/d)/e_ . Finally, while some authors interpret Keynes’ concept as degree of confirmation, his axioms do not seem strong enough to characterize notions wider than conditional probabilities. 

Rudolf Carnap’s (1891–1970) work on logical foundations of probability was also an attempt to develop a pure logical concept of probability [25]. He was among the first researchers who clearly acknowledged that there are two distinct concepts of probability (citation from [24]): 

Among the various meanings in which the word ‘probability’ is used in everyday language, in the discussion of scientists, and in the theories of probability, there are especially two which must be clearly distinguished. We shall use for them the terms ‘probability1’ and ‘probability2’. Probability1 is a logical concept, a certain logical relation between two sentences (or, alternatively, between two propositions); it is the same as the concept of degree of confirmation. I shall write briefly “ _c_ ” for “degree of confirmation”, and “ _c(h, e)_ ” for “the degree of confirmation of the hypothesis _h_ on the evidence _e_ ”, the evidence is usually a report on the results of our observations. On the other hand, probability2 is an empirical concept; it is the relative frequency in the long run of one property with respect to another. The controversy between the so-called logical conception of probability, as represented e.g. by Keynes, and Jeffreys, and others, and the frequency conception, maintained e.g. by v. Mises and Reichenbach, seems to me futile. These two theories deal with two different probability concepts which are both of great importance for science. Therefore, the theories are not 

51 

2.6 Rethinking the Foundations of Logic … 

incompatible, but rather supplement each other. In a certain sense we might regard deductive logic as the theory of L-implication (logical implication, entailment). And inductive logic may be construed as the theory of degree of confirmation, which is, so to speak, partial L-implication. “ _e_ L-implies _h_ ” says that _h_ is implicitly given with _e_ , in other words, that the whole logical content of _h_ is contained in _e_ . On the other hand, “ _c(h, e)_ = 3 _/_ 4” says that _h_ is not entirely given with _e_ but that the assumption of _h_ is supported to the degree 3 _/_ 4 by the observational evidence expressed in _e_ …Inductive logic is constructed out of deductive logic by the introduction of the concept of degree of confirmation. 

In the framework of probability1, Carnap connected the concepts of inductive reasoning, probability, and confirmation and considered that _c_ -functions should obey the generally accepted properties of confirmation [63], so that if some _c_ -values are given, some others can be derived. Carnap fixed a finitary unary first order language _L N_ with constants _a_ 1, _a_ 2,… _aN_ to express _h_ and _e_ . He considered an arbitrary nonnegative measure _m_ on conjunctions of possible negated ground atomic formulas, with the only constraint that their sum is 1, and then, using additivity, extended it to all sentences. Then, if _m(e)_ ̸= 0, _c(h, e)_ is defined as _m(e.h)/m(e)_ , while _m_ - and _c_ -values for infinitary system are determined as limits of the values for finite systems. Carnap studied properties of _c_ , for example how degrees of confirmation decrease in chains of inferences, or: 

- If _c(h, e)_ = 1 and _c(i, e) >_ 0, then _c(h, e.i)_ = 1. 

In Appendix of the first edition of [25], he announced: 

In Volume II a quantitative system of inductive logic will be constructed, based upon an explicit definition of a particular _c_ -function _c_[∗] and containing theorems concerning the various kinds of inductive inference and especially of statistical inference in terms of _c_[∗] . 

The idea was to, out of an infinite number of _c_ -functions, choose one particular function adequate as a concept of degree of confirmation which would enable us to compute the _c_[∗] -value for every given sentence. However, later he abandoned that idea [63]. 

Even though Carnap’s work was not completely successful, it stimulated a line of research on probabilistic first-order logics with more expressive languages than Carnap’s [53, 54, 144, 160]. 

## _**2.6.2 Subjective Approach to Probability**_ 

In [18], Émil Borel (1871–1956) criticized Keynes’ approach, and and argued for the existence of different meanings of probability depending on the context. Borel, as a subjectivist, allowed that different persons with the same knowledge could evaluate probabilities differently, and proposed betting as a means to measure someone’s subjective degree of belief (translation from [55]): 

…exactly the same characteristics as the evaluation of prices by the method of exchange. If one desires to know the price of a ton of coal, it suffices to offer successively greater and 

52 

2 History 

greater sums to the person who possesses the coal; at a certain sum he will decide to sell it. Inversely if the possessor of the coal offers his coal, he will find it sold if he lowers his demands sufficiently. 

On the other hand, following Henri Poincaré’s (1854–1912) ideas [171], he accepted also objective probabilities in science, where probabilities could be identified with statistically stable frequencies (translation from [19]): 

There is no difference in nature between objective and subjective probability, only a difference of degree. A result in the calculus of probabilities deserves to be called objective, when the probability is sufficiently large to be practically equivalent to certainty. It matters little whether one is predicting future events or reviewing past events; one may equally aver that a probabilistic law will be, or has been, confirmed. 

Frank Plumpton Ramsey (1903–1930) in [122] regarded probability theory as a part of logic of partial belief and inconclusive argument. He did not reduce probability to logic and admitted that the meaning of probability in other fields could be different. Ramsey was a student of Keynes, but did not accept Keynes’ objective approach to probability and doubted existence of his probability relations. Ramsey insisted that he does not perceive probability relations. For example, he argued that there is no relation of that kind between propositions “This is red” and “This is blue”. The focus of his examination was on probabilities comprehended as partial subjective beliefs, and on the logic of partial belief. One of the main issues in this approach was how to regard beliefs quantitatively so that they could be appropriately related to probability. To develop a theory of quantities of beliefs, Ramsey assumed that a person acts in the way she/he thinks most likely to realize her/his desires, and used betting to measure beliefs (citations from [122]): 

The old-established way of measuring a person’s belief is to propose a bet, and see what are the lowest odds which he will accept …We thus define degree of belief in a way which presupposes the use of the mathematical expectation …By proposing a bet on _p_ we give the subject a possible course of action from which so much extra good will result to him if _p_ is true and so much extra bad if _p_ is false. Supposing, the bet to be in goods and bads instead of in money, he will take a bet at any better odds than those corresponding to his state of belief; in fact his state of belief is measured by the odds he will just take … 

which might be seen as reminiscence of Huygens’ approach and Bayes’ definition of probability. Ramsey showed that consistent degrees of belief must follow the laws of probability [122], e.g.: 

(1) Degree of belief in _p_ + degree of belief in _p_ = 1 

… (4) Degree of belief in _( p_ ∧ _q)_ + degree of belief in _( p_ ∧ _q_ ~~_)_~~ = degree of belief in _p_ . …We find, therefore, that a precise account of the nature of partial belief reveals that the laws of probability are laws of consistency, an extension to partial beliefs of formal logic, the logic of consistency. 

Defining probability along the lines of Ramsey’s approach, Bruno de Finetti (1906–1985) emphasized his subjective interpretation of probability [37]: 

53 

2.6 Rethinking the Foundations of Logic … 

According to whether an individual evaluates _P(E_[′] | _E_[′′] _)_ as greater than, smaller than, or equal to _P(E_[′] _)_ , we will say that he judges the two events to be in a positive or negative correlation, or as independent: it follows that the notion of independence or dependence of two events has itself only a subjective meaning, relative to the particular function P which represents the opinion of a given individual … 

In what precedes I have only summarized …what ought to be understood, from the subjectivistic point of view, by “logical laws of probability” and the way in which they can be proved. These laws are the conditions which characterize coherent opinions (that is, opinions admissible in their own right) and which distinguish them from others that are intrinsically contradictory. The choice of one of these admissible opinions from among all the others is not objective at all and does not enter into the logic of the probable … 

that all probabilities are conditional, existing only as someone’s description of an uncertain world.[41] Then, the role of probability theory is to coherently manage opinions [30], which is analogous to the satisfiability checking problem in probability logic (see Sect. 3.5). In de Finetti’s view, this offered more freedom than the objectivistic approach, since for him it was possible to evaluate the probability over any set of events, while objectivists needed an unnecessarily complex mathematical structure in the background (citations from [36]): 

Concerning a known evaluation of probability, over any set of events whatsoever, and interpretable as the opinion of an individual, real or hypothetical, we can only judge whether, or not, it is coherent …Such a condition of coherence should, therefore, be the weakest one if we want it to be the strongest in terms of absolute validity. In fact, it must only exclude the absolutely inadmissible evaluations; i.e. those that one cannot help but judge contradictory. 

Another de Finetti’s distinguishing characteristic was his strong support of finite additivity of probability. He posed the question whether it is possible to give zero probability to all the events in an infinite partition. The first answer was negative, i.e., probability is _σ_ -additive, so in every infinite partition there must be an at most countable number of events with positive probabilities and the sum of those probabilities is 1. Here the zero probability may or may not mean impossibility. A more general view allows uncountable partitions, in which case the sum of an uncountable many zeroes can be positive. However, de Finetti had the following opinion: 

A: Yes. Probability is finitely additive. The union of an infinite number of incompatible events of zero probability can always have positive probability, and can even be the certain event …Let me say at once that the thesis we support here is that of A, finite additivity; explicitly, the probability of a union of incompatible events is greater than or equal to the supremum of the sums of a finite number of them. 

> 41This has an interesting consequence: a conditioning event can have the zero probability, which is not possible in the standard approach, where conditional probabilities are defined as quotients of absolute probabilities. 

54 

2 History 

## _**2.6.3 Objective Probabilities as Relative Frequencies in Infinite Sequences**_ 

Based on Cournot’s principle about events with infinitely small probabilities, and Bernoulli’s theorem, the frequency interpretation seems to be an objective way to determinethemeaningofprobabilityvaluesaslimitsofrelativefrequenciesininfinite sequences of events [102, 151]. Still it opens many questions, and not the least of them concerns estimation of limits by finite sequences. Richard von Mises (1883– 1953) restricted the types of sequences that would be appropriate to characterize probabilities to random sequences in which it would not be possible to acquire gains by betting on the next item given the previous outcomes [169, 170]. However, his notion of collectives, infinite sequences of outcomes with warranted limiting values of the relevant frequencies and invariance of limits in subsequences, just shifted the existing issue to another one: the existence of collectives. 

HansReichenbach(1891–1953)consideredabroaderclassoftheso-callednormal sequences [132] but his definition was far from being precise [56], and we will not give it here, since for this text what is relevant is that Reichenbach used probabilities to replace the standard truth values in a logic where inferences should be represented axiomatically (citations from [132]): 

It will be shown that the analysis of probability statements referring to physical reality leads into an extension of logic, into a _probability logic_ , that can be constructed by a transcription of the calculus of probability; and that statements that are merely probable cannot be regarded as assertions in the sense of classical logic, but occupy an essentially different logical position. Within this wider frame, transcending that of traditional logic, the problem of probability finds its ultimate solution …This …has a mathematical advantage in that it presents the content of the mathematical discipline of probability in a logically ordered form. 

which is similar to Keynes’ logical approach, but here probabilities assigned to propositions are limiting frequencies of events (that correspond to propositions) in sequences. For example, let _A_ and _B_ denote the classes (i.e., sequences) of events “the die is thrown” and “1 is obtained”, respectively. Then: 

Probability statements therefore have the character of an implication; they contain a first term, and a second term, and the relation of probability is asserted to hold between these terms. This relation may be called _probability implication_ …the probability implication expresses statements of the kind “if _a_ is true, then _b_ is probable to the degree _p_ ”. 

Then for the events _xi_ ∈ _A_ , and _yi_ ∈ _B_ , the probability statement is written[42] as 

**==> picture [322 x 13] intentionally omitted <==**

while _P(A)_ denotes the probability of _A_ . Reichenbach proposed a formal system with four groups of axioms[43] : 

> 42Meaning: for all _xi_ and all _yi_ , if _xi_ ∈ _A_ , then _yi_ ∈ _B_ with probability _p_ . 

> 43We give the axioms in the original form, i.e., _A_ ⊃ _B_ , _A_ , _A.B_ , _A_ ≡ _B_ denote _A_ → _B_ , ¬ _A_ , _A_ ∧ _B_ , and _A_ ↔ _B_ , respectively. 

55 

2.6 Rethinking the Foundations of Logic … 

I Univocality 

**==> picture [150 x 13] intentionally omitted <==**

II Normalization 

**==> picture [156 x 13] intentionally omitted <==**

**==> picture [109 x 13] intentionally omitted <==**

III Theorem of addition 

**==> picture [269 x 13] intentionally omitted <==**

IV Theorem of multiplication 

**==> picture [210 x 13] intentionally omitted <==**

These axioms say that the probability values are unique[44] (I), from the real unit interval (II), that probabilities are finitely additive (III), while the axiom IV correspond to the rule _P(C B_ | _A)_ = _P(C_ | _B A)P(B_ | _A)_ [56]. 

The truth-table for Reichenbach’s logic: 

**==> picture [333 x 24] intentionally omitted <==**

with the constraints: 

- _P(A, A)_ = 1 and 

• _p_ + _q_ −1 ≦ _u_ ≦ _[q] p p_ 

means that the logic is not truth-functional. For example, _P(A_ ∨ _B)_ depends on the values _P(A)_ and _P(B)_ , but also on the third value _u_ that is not determined uniquely by the probabilities of _A_ and _B_ . 

Reichenbach’s position was that probability is reducible to frequency. To bridge the gap between his deductive system and the frequency-based approach to probability, Reichenbach added to the axiomatic system: 

Rule of induction. If an initial section of _n_ elements of a sequence _xi_ is given, resulting in the frequency _f[n]_ , and if, furthermore, nothing is known about the probability of the second level for the occurrence of a certain limit _p_ , we posit that the frequency _f[i]_ ( _i > n_ ) will approach a limit _p_ within _f[n]_ ± _δ_ when the sequence is continued. 

The rule might seem in spirit of the law of large numbers, but the crucial difference between the two is that Rule of induction relies on finite sequences. Reichenbach 

44 _A_ is an empty class (denoted by _A_ ), if _B_ follows from _A_ with two different probabilities. 

56 

2 History 

tried to justify it using a strong assumption about existence of the so-called higher order probabilities that guarantee that the limiting relative frequency of an event is in a small interval and represents the true probability. Anyhow, Rule of induction was seen as a part of the meta-level which could not be mixed with the object language: 

When we use the logical concept of probability, the rule of induction must be regarded as a rule of derivation, belonging in the metalanguage. The rule enables us to go from given statements about frequencies in observed initial sections to statements about the limit of the frequencies for the whole sequence. It is comparable to the rule of inference of deductive logic, but differs from it in that the conclusion is not tautologically implied by the premisses. The inductive inference, therefore, leads to something new; it is not empty like the deductive inference, but supplies an addition to the content of knowledge. 

Besides numerous philosophical objections about [48, 56, 65]: accessibility of the truth in the real world, possibility to reduce different forms of uncertainty to only one kind of probability, problematic assumption of existence of limits of relative frequencies, dependability of limits upon the arrangement of events ordered in sequences, etc., there is logically founded criticism, too. Eberhardt and Glymour in [56] and Hailperin in [63] point out that: 

- Reichenbach’s axiomatization is neither strong enough to characterize _σ_ -additive probabilities nor sets of limiting relative frequencies satisfy countable additivity [56], 

- the syntax is not precisely specified, for example it is not clear whether iterations of the probability implication is allowed, i.e., what is the meaning of , 

- no definition of the consequence relation is given, etc. 

## _**2.6.4 Measure-Theoretic Approach to Probability**_ 

Theory of measure and integration was initiated by Émil Borel [15] and Henri Lebesgue (1875–1941) [89] and further developed by Constantine Carathéodory (1873–1950), Johann Radon (1887–1956), Maurice Fréchet (1878–1973), Otto Nikodym (1887–1974), Percy Daniell (1889–1946), etc. Their results, following the analogy of events and their probabilities with sets of real numbers and their measures, provided important tools for probability theory. For example, it became possible to analyze limiting behaviors of relative frequencies. 

In [15, 16] a countably additive extension of length of intervals,[45] today named afterBorel,wasintroduced.[46] Themeasurablesetsweredefinedtobeclosedintervals, their complements and at most countable unions, while the measure of a countable union of pairwise disjoint closed intervals was the sum of the lengths of the intervals. 

> 45Countably additive probabilities were discussed for the first time by Anders Wiman (1865–1959) [47] in [174]. 

> 46It was not without criticism. Arthur Schoenflies (1853–1928) in [143] objected that Borel’s approach to measurability was ad hoc, while _σ_ -additivity was introduced by a definition, and motivated only to achieve a specific goal (translation from [47]): 

57 

2.6 Rethinking the Foundations of Logic … 

In [16] Borel used Lebesgue’s integral to prove that the event of randomly choosing a rational number in [0 _,_ 1] has the zero probability. However, at the time, he was not fully satisfied with applications of measure theory to probability, so in [17] he did not have a measure-theoretical approach, and used limits to obtain probabilities of events in infinite sequences of trials [151]. That seminal paper, although considered as the transition point between classical and modern probability theory, caused a disagreement in interpretations of Borel’s way of reasoning and proving statements [5, 64, 146]. Borel introduced denumerable probabilities as a reasonable generalization of finite probabilities which avoids the continuous case (translation from [5]): 

The cardinality of denumerable sets alone being what we may know in a positive manner, the latter alone intervenes effectively in our reasonings …I believe that …the continuum will prove to have been a transitory instrument, whose present-day utility is not negligible (we shall supply examples at once), but it will come to be regarded only as a means of studying denumerable sets, which constitute the sole reality that we are capable of attaining. 

He also considered probabilities that are only finitely additive[47] and was in principle not against them, but concluded that (translation from [171]): 

…such a hypothesis does not seem logically absurd to me, but I have not encountered circumstances where its introduction would have been advantageous. 

Borel analyzed countably long sequences of Bernoulli trials,[48] and formulated three questions [64]: 

- What is the probability that the case of success never occurs? 

- What is the probability of exactly _k_ successes? 

- What is the probability that success occurs an infinite number of times? 

In the first problem he extended, to the countable version, the classical rule of compound probability for independent events 

**==> picture [106 x 31] intentionally omitted <==**

and justified it by analyzing convergence of the infinite sum[�] _i_[∞] =1 _[P][(][A][i][)]_[:] 

- if the sum is finite, the sought probability is well defined and belongs to _(_ 0 _,_ 1 _)_ , and 

(Footnote 46 continued) 

Above all, it only has the nature of a postulate because we cannot decide if a property which can be verified by a finite sum, can be extended over an infinite number of terms by an axiom, but by deep examination alone. 

47For example: for every natural number the probability to be picked out from the set of all natural numbers is 0, and the probability of the whole set is 1. 

> 48Independent trials, each trial _Ai_ with exactly two possible outcomes, with the respective probabilities _P(Al )_ = _pl_ and _P(_ ¬ _Al )_ = 1 − _pl_ of success and of failure in the _l_ th trial, respectively. 

58 

2 History 

- if the sum is divergent, the infinite product tends towards 0, which is the value given to the sought probability, but Borel understood that in that case the corresponding event is not impossible. 

The second problem required generalization of the principle of total probability to infinite case of countable additivity 

**==> picture [105 x 31] intentionally omitted <==**

Borel laconically justified this by an analogy to the previous case. Regarding the third problem, Borel concluded[49] that the probability of infinite number of successes is 1 if[�] _i_[∞] =1 _[p][i][<]_[∞][, while if the sum is divergent, the probability is 0. This result] was applied to prove that almost all real numbers from the unit interval are normal, i.e., that in the corresponding binary expansions the proportion of 1s converges to 1 _/_ 2. Generally, Borel used the notion of an almost sure probabilistic occurrence as a proof of existence. 

Although Borel himself was not interested in formalization of probability, his paper motivated other authors to try to apply measure theory in establishing an axiomatic foundation of probability theory, e.g., Ugo Broggi (1880–1965), Sergei Bernstein (1880–1968), Evgeny Slutsky (1880–1948), Hugo Steinhaus (1887–1972), Stanisław Ulam (1909–1984), etc. [151]. It culminated with the famous Foundations of the theory of probability by Andrei Nikolaevich Kolmogorov (citations from [79]): 

The purpose of this monograph is to give an axiomatic foundation for the theory of probability. The author set himself the task of putting in their natural place, among the general notions of modern mathematics, the basic concepts of probability theory–concepts which until recently were considered to be quite peculiar. This task would have been a rather hopeless one before the introduction of Lebesgue’s theories of measure and integration. However, after Lebesgue’s publication of his investigations, the analogies between measure of a set and probability of an event, and between integral of a function and mathematical expectation of a random variable, became apparent. 

Kolmogorov started with elementary theory of probability which deals with a finite number of events only. He defined an abstract structure such that the corresponding relations on its elements are determined by a set of axioms: 

Let _E_ be a collection of elements _ξ_ , _η_ , _ζ_ , …, which we shall call elementary events, and F a set of subsets of _E_ ; the elements of the set F will be called random events. 

> 49This is known as Borels zero-one law, or Borel–Cantelli lemma in recognition of the independent proof (for general independently and identically distributed random variables) by Francesco Cantelli (1875–1966) [23]. This lemma is about almost sure convergence (except for a set of sequence of the probability zero) and can be seen as the initial version of the strong law of large numbers. 

59 

2.6 Rethinking the Foundations of Logic … 

- I. F is a field[50] of sets. 

- II. F contains the set _E_ . 

- III. To each set _A_ ∈ F is assigned a non-negative real number _P(A)_ . This number _P(A)_ is called the probability of the event _A_ . 

- IV. _P(E)_ equals 1. 

- V. If _A_ and _B_ have no element in common, then 

**==> picture [96 x 8] intentionally omitted <==**

A system of sets, F, together with a definite assignment of numbers _P(A)_ , satisfying Axioms I-V, is called a field of probability. 

and proved its consistency by considering a singleton _E_ , F = { _E,_ ∅}, and _P(E)_ = 1, _P(_ ∅ _)_ = 0, that satisfy the axioms. He also defined the conditional probability of the event _B_ under the condition _A_ that has a positive probability: 

**==> picture [75 x 23] intentionally omitted <==**

and then proved a number of theorems, for example Multiplication theorem,[51] Theorem on total probability,[52] Bayes’ theorem,[53] etc. Then Kolmogorov considered the infinitary case: 

The field F is called a Borel field, if all countable sums of the sets _An_ from F belong to F …A field of probability is a Borel field of probability if the corresponding field F is a Borel field …Given a field of probability _(_ F _, P)_ . As is known, there exists a smallest Borel field _B_ F containing F. 

and introduced the additional Axiom of Continuity: 

VI. For a decreasing sequence of events _A_ 1 ⊃ _A_ 2 ⊃ _. . ._ ⊃ _An_ ⊃ _. . ._ of F for which _A_ 1 _A_ 2 · · · = 0, the following holds: 

**==> picture [100 x 8] intentionally omitted <==**

which implies generalized addition theorem, i.e., that the probability _P(A)_ is a completely additive set function on F: 

If _A_ 1, _A_ 2, …, _An_ , …and _A_ belong to F, then from _A_ = _A_ 1 + _A_ 2 + _. . ._ + _An_ + _. . ._ follows the equation _P(A)_ =[�] _n[P][(][A][n][)]_ 

50Cf. Hausdorff, Mengenlehre, 1927, p. 78. A system of sets is called a field if the sum, product, and difference of two sets of the system also belong to the same system. Every nonempty field contains the null set 0. Using Hausdorff’s notation, we designate the product of _A_ and _B_ by _AB_ ; the sum by _A_ + _B_ in the case where _AB_ = 0; and in the general case by _A_ ∔ _B_ ; the difference of _A_ and _B_ by _A_ − _B_ . The set _E_ − _A_ , which is the complement of _A_ , will be denoted by _A_ …. 51 _P(A_ 1 _A_ 2 _. . . An)_ = _P(A_ 1 _)PA_ 1 _(A_ 2 _)PA_ 1 _A_ 2 _(A_ 3 _) . . . PA_ 1 _A_ 2 _...An_ −1 _(An)_ . 52For mutually exclusive _A_ 1, _A_ 2, …, _An_ such that _A_ 1 + _A_ 2 + _. . ._ + _An_ = _E_ , and an arbitrary _X_ : _P(X )_ = _P(A_ 1 _)PA_ 1 _(X )_ + _P(A_ 2 _)PA_ 2 _(X )_ + · · · + _P(An)PAn (X )_ . 53For _A_ 1 + _A_ 2 + · · · + _An_ = _E_ and an arbitrary _X_ : _PX (Ai )_ = _P(Ai )PAi (X ) P(A_ 1 _)PA_ 1 _(X )_ + _P(A_ 2 _)PA_ 2 _(X )_ +···+ _P(An )PAn (X )_[.] 

60 

2 History 

Kolmogorov explained that he adopted this extension as an ideal, but useful generalization: 

Since the new axiom is essential for infinite fields of probability only, it is almost impossible to elucidate its empirical meaning …For, in describing any observable random process we can obtain only finite fields of probability. Infinite fields of probability occur only as idealized models of real random processes. We limit ourselves, arbitrarily, to only those models which satisfy Axiom VI … 

Only in the case of Borel fields of probability do we obtain full freedom of action, without danger of the occurrence of events having no probability …Even if the sets (events) _A_ of F can be interpreted as actual and (perhaps only approximately) observable events, it does not, of course, follow from this that the sets of the extended field _B_ F reasonably admit of such an interpretation. Thus there is the possibility that while a field of probability _(_ F _, P)_ may be regarded as the image (idealized, however) of actual random events, the extended field of probability _(B_ F _, P)_ will still remain merely a mathematical structure. Thus sets of _(B_ F _, P)_ are generally merely ideal events to which nothing corresponds in the outside world. However, if reasoning which utilizes the probabilities of such ideal events leads us to a determination of the probability of an actual event of F, then, from an empirical point of view also, this determination will automatically fail to be contradictory. 

Kolmogorov’s understanding of applicability of the theory of probability to the world of actual events was motivated by von Mises’ frequentist approach. Kolmogorov explained the relationship between probability and the real world using a (finite) system capable of unlimited repetition of trials, for example, of flipping a coin. Then the ratio between a large number _n_ of repetitions of the experiment and _m_ , the number of occurrences of the sought event _A_ , could be used for empirical deduction of the axioms I–V. Thus it is possible to use it as a practical estimation of _P(A)_ , the probability of _A_ . Finally, he noticed that: 

…it does not follow that in a very large number of series of _n_ tests each, in each the ratio _m/n_ will differ only slightly from _P(A)_ . 

…To an impossible event (an empty set) corresponds, in accordance with our axioms, the probability _P(_ ∅ _)_ = 0, but the converse is not true: _P(A)_ = 0 does not imply the impossibility of _A_ …all we can assert is that …event _A_ is practically impossible. It does not at all assert, however, that in a sufficiently long series of tests the event _A_ will not occur. 

In the decades that followed the appearance of [79], Kolmogorov’s axiomatic approach has become standard and established modern probability theory, where the probability is determined by the above axioms. 

## _**2.6.5 Other Ideas**_ 

There are plenty of authors whose approaches to probability are more or less compatible with the above mentioned ones. In [75], Harold Jeffreys (1891–1989) developed Bayesian statistics based on the idea that uncertainty can be described by statements about probabilities, with the central role of Bayes’s rule in knowledge updating. 

2.6 Rethinking the Foundations of Logic … 

61 

Richard Cox (1898–1991) in [32, 34] tried to formulate rules that guarantee that probabilities are measurable, and that some probable inferences are more convincing than the others. Starting from such intuitively plausible principles, for example (citation from [34]): 

The probability of an inference on given evidence determines the probability of its contradictory on the same evidence. 

he provided the foundation for logical interpretation of probability by proving that there is a measure, i.e., a function of propositions, which satisfies the usual probability axioms [153]. 

György Pólya (1887–1985) discussed qualitative conditions for plausible reasoning (citation from [117]): 

We have here a pattern of plausible inference: 

**==> picture [59 x 28] intentionally omitted <==**

and investigated the relationship between plausible reasoning and the calculus of probability. 

Edwin Jaynes (1922–1998), influenced by the results of Cox and Pólya, strongly defended the principle of (citation from [74]): 

…assigning probabilities by logical analysis of incomplete information. 

Leonard Savage (1917–1971) constructed probabilities from subjective preferences and then developed applications to decision theory [66, 137]. 

Karl Popper (1902–1994) promoted a kind of objective approach to probability called propensity interpretation[54] [66, 118, 119]. For him probability represents an experiment’s tendency to produce given types of outcomes, e.g., the probability of an outcome is a propensity of the corresponding experiment to generate a sequence of outcomes of a particular type with a limiting relative frequency. For example, the properties of a coin (it is homogeneous, with a head and a tail) have the effect that the limit of the relative frequencies of heads and tails in long sequences are one half. 

Patrick Suppes (1922–2014) in [160] considered two instances of the so-called statistical syllogism: 

- if _P(A_ | _B)_ = _r_ and _B_ is true, then _P(A)_ = _r_ , and 

- if _P(A_ | _C)_ = _s_ and _C_ is true, then _P(A)_ = _s_ , 

which makes a paradoxical conclusion, if _r_ ̸= _s_ . While the classical approach to resolve the problem relied on the concept of total evidence, i.e., that total available evidence has to be used in making the conclusion, Suppes proposed a more general rule in probabilistic inference (citations from [160]): 

> 54Reference [60] indicates that Peirce, in the last period of his work, adopted a similar opinion. Also, similarities between Popers’s propensity approach and ideas formulated by Cardano and Galileo Galilei’s (1564–1642) are discussed. 

62 

2 History 

**==> picture [55 x 35] intentionally omitted <==**

which, in combination with the theorem on total probability implies that from the premises _P(A_ | _B)_ = _r_ , _P(B)_ = _ρ_ , _P(A_ | _C)_ = _s_ , _P(C)_ = _σ_ , one concludes _P(A)_ ≥ max{ _rρ, sσ_ }. Then he proved validity of other similar rules, e.g.: 

**==> picture [221 x 35] intentionally omitted <==**

which he generalized to: 

Theorem 1. If _P(A)_ ≧ 1 − _ε_ and _A_ logically implies _B_ then _P(B)_ ≧ 1 − _ε_ . 

Theorem 2. If each of the premises _A_ 1, …, _An_ has probability of at least 1 − _ε_ and these premises logically imply _B_ then _P(B)_ ≧ 1 − _nε_ . Moreover, in general the lower bound 1 − _nε_ cannot be improved on, i.e., equality holds in some cases whenever1 _nε_ ≧ 0. 

As all that is not enough, in [65] another approaches are listed: 

- Terrence Fine (1939) proposed comparative probabilities [50], 

- David Cox (1924) used complex valued probabilities [33], 

- Alfréd Rényi (1921–1970) allowed ∞ to be between possible values of probabilities [133], 

- Paul Dirac (1902–1984) and Eugene Wigner (1902–1995) considered negative probabilities [46, 173], 

- David Lewis (1941–2001) and Brian Skyrms (1938) pointed out that infinitesimal probabilities are essential [103, 155], 

- Arthur Dempster (1929) and Glenn Shafer (1946) promoted non-additive probabilities [44, 148], 

- Ernest Adams (1926–2009) considered entailments with probabilities almost 1 [1], etc. 

## **2.7 1960s: And Finally, Logic** 

Most of the previously described ideas about probability logic had very little in common with the contemporary advances in mathematical logic, i.e., with the prooftheoretical and model-theoretical results of Gödel, Alfred Tarski (1901–1983), Leon Henkin (1921–2006) Abraham Robinson, Saul Kripke, Kenneth Jon Barwise, and other big names in the field [6, 57, 70, 81, 135, 162]. However, this situation started changing with the papers by Gaifman, Hailperin, and Scott and Krauss that appeared in 1960s, and particularly with, a little bit latter, Keisler’s work. Also, several authors, e.g., Charles Hamblin, John Burgess, and Krister Segerberg discussed probability in the framework of modal logics. 

2.7 1960s: And Finally, Logic 

63 

## _**2.7.1 Probabilities in First-Order Settings**_ 

HaimGaifmanin[53]introducedtheso-calledprobabilitymodelsoftheform ⟨ _U, m_ ⟩, where _U_ is a nonempty domain containing all constant symbols from a first-order calculus B, and _m_ satisfies, for all quantifier free formulas without free variables: 

- _m(φ)_ ∈[0 _,_ 1], 

- if _φ_ is a theorem, i.e., ⊢ _φ_ , then _m(φ)_ = 1, and 

- if ⊢¬ _(φ_ ∧ _ψ)_ , then _m(φ_ ∨ _ψ)_ = _m(φ)_ + _m(ψ)_ . 

One can understand _m(φ)_ as a measure of the set of models of _φ_ , or as an extension of a usual assignment of truth values to an assignment of a probabilistic truth values to _φ_ . However, since in the above definition _m_ determines [0 _,_ 1]-values only for a limited set of sentences, it has to be extended to the set of all sentences: 

- (Gaifman condition) for every probability model ⟨ _U, m_ ⟩ there is a unique extension _m_[∗] of _m_ to the set of all sentences such that _m_[∗] _(_ ∃ _xφ(x))_ = sup{ _m_[∗] _(φ(ai )_ : _ai_ ∈ _U_ }, the supremum taken over all finite subsets of _U_ . 

Geifman analyzed properties of probability models and, for example, proved the existence of certain subclasses of probability models, e.g., of symmetric models that satisfy _m(φ(a_ 1 _, . . . , an)_ = _m(φ(π(a_ 1 _), . . . , π(an))_ for every formula _φ_ and every permutation _π_ . 

Motivated by Gaifman’s paper [53] Dana Scott (1932) and Peter Krauss wrote (citations from [144]): 

In this paper we wish to investigate how probabilities behave on statements, where to be definite we take the word “statement” to mean “formula of a suitable formalized logical calculus” …It would be fair to say that our position is midway between that of Carnap and that of Kolmogorov. In fact, we hope that this investigation can eventually make clear the relationships between the two approaches …The main task we have set ourselves in this paper is to carry over the standard concepts from ordinary logic to what might be called probability logic. Indeed ordinary logic is a special case: the assignment of truth values to formulas can be viewed as assigning probabilities that are either 0 (for false) or 1 (for true). 

They used the first-order infinitary language _L ω_ 1 _ω_ , which allows countable conjunctions and disjunctions, and finite quantification, while in semantics they considered strictly positive probabilities[55] defined on Boolean _σ_ -algebras representing values of sentences. As a consequence they obtained countably additive probability models. Scott and Krauss proved the generalization of the Gaifman condition for the infinitary language and introduced several model-theoretic concepts, e.g.: 

- a probability assertion _Ψ_ is a tuple 

⟨ _�, φ_ 1 _, . . . φN_ ⟩ 

> 55 _m(a)_ = 0 iff _a_ is 0 in the Boolean algebra. 

64 

2 History 

where _�_ is a formula in the first order language of algebra of real numbers (with _N_ free variables) which speaks about probabilities of the sentences _φi_ from the initial language, 

- a probability system ⟨ _T, m_ ⟩ is a probability model of ⟨ _�, φ_ 1 _, . . . φN_ ⟩ if the _n_ -tuple of reals ⟨ _m(φ_ 1 _), . . . m(φN )_ ⟩ satisfies _�_ in ⟨R _,_ ≤ _,_ + _,_ · _,_ 0 _,_ +1 _,_ 1⟩, 

- the probability assertion _Ψ_ is a probability consequences of the set of probability assertions _�_ if all probability models of _�_ are models of _Ψ_ , which introduced probability consequences as a generalization of the consequence relation in classical logic, and 

- a probability assertion _Ψ_ is a probability law if _Ψ_ is a probability consequence of the empty set. 

It was proved that every countable consistent set of sentences has a countable probability model. Regarding the existence of a method of deductively generating probability consequences Scott and Krauss were pessimists. On the other hand, they proved somehow restricted goal for probability laws: 

Theorem 6.7. Let ⟨ _�, ϕ_ 0 _, . . . ϕn_ −1⟩ be a probability assertion such that the freee variables of _�_ are _λ_ 0, …, _λn_ −1; further ⊢¬ _(ϕi_ ∧ _ϕ j )_ if _i_ ̸= _j_ , and ⊢∨ _i<nϕi_ . Let _I_ = { _i < n_ :⊢¬ _ϕi_ }. Then ⟨ _�, ϕ_ 0 _, . . . ϕn_ −1⟩ is a probability law iff the sentence 

**==> picture [260 x 8] intentionally omitted <==**

is a theorem of real algebra. 

Using Tarski’s result about decidability of theorems of real algebra, this theorem guarantees that for a class of probability assertions it can be decided whether the corresponding sentences in real algebra are theorems. 

## _**2.7.2 Probability Quantifiers**_ 

The most important advancement in probability logic, after work of Leibnitz and Boole, was made by Howard Jerome Keisler (1936). The purpose of his famous paper [76] was to develop, within Robinson’s nonstandard infinitesimal analysis [135], model theory appropriate for studying and classifying probability models that arise in applied mathematics, e.g., in analyzing infinitesimal Poisson processes, and Brownian motion. While, Gaifman, Scott and Krauss defined probabilities on sentences, Keisler considered probability distributions on domains of first-order structures. Instead of classical universal and existential quantifiers, he introduced probability quantifiers, for example _Px > r_ . The formula _(Px > r )φ(x)_ means that the probability of the set { _x_ : _φ(x)_ } is greater than _r_ . Keisler studied both finitary ( _L ω P_ ) and infinitary ( _L ω_ 1 _P_ , i.e., with countably infinite conjunctions and disjunctions) languages. Examples of _L ω P_ -valid formulas are: 

- nonnegativity: |= _(Px_ ≥ 0 _)ϕ_ 

- monotonicity: |= _(Px > r )ϕ_ → _(Px > s)ϕ_ , for _r > s_ , 

65 

2.7 1960s: And Finally, Logic 

- additivity:|= [ _(Px > r )(ϕ_ ∧ _ψ)_ ∧ _(Px > s)(ϕ_ ∧¬ _ψ)_ ] → _(Px > r_ + _s)ϕ_ , etc. 

Mixing of ordinary ∀ and ∃ and probability quantifiers in this _σ_ -additive framework is still an open problem [77]. In [76], Keisler focused on model-theoretic approach and proved a number of results analogous to the statements from the standard model theory. 

Axiomatizations for Keisler-like logics _L ω P_ , _L ω_ 1 _P_ and[56] _L_ A _P_ = _L ω_ 1 _P_ ∩ A, with real-valued _σ_ -additive probabilities were given by Douglas Hoover [71]. In this framework, a probability model is a structure 

**==> picture [71 x 10] intentionally omitted <==**

such that: 

- A = ⟨ _A, Ri , f j , ck_ ⟩ _i, j,k_ is a model in the sense of first-order logic, 

- each _μn_ , _n < ω_ , is a _σ_ -additive probability measure on _A[n]_ , and the sequence of measures ⟨ _μn_ : _n < ω_ ⟩ satisfies the Fubini property,[57] and 

- every set of elements of _A[n]_ satisfying an atomic formula with _n_ free variables is measurable with respect to _μn_ . 

The satisfiability relation fulfills the usual requirements, and additionally: 

- _M_ |= _P_ ~~_(_~~ _y_ ≥ _r )ϕ(x_ ~~_,_~~ _y)_ [ _a_ ~~]~~ iff _μn_ { _b_ ∈ _A[n]_ : _M_ |= _ϕ_ [ _a_ ~~_,_~~ _b_ ]} ≥ _r_ . 

The following examples illustrate expressivity of the mentioned logics: 

- there are no singletons of positive probability: _(Px_ ≥ 1 _)(Py_ ≥ 1 _)x_ ̸= _y_ , 

- there is a countable set of probability 1: _(Px_ ≥ 1 _)(Py >_ 0 _)x_ = _y_ , 

- (in _L ω_ 1 _P_ ) almost everywhere convergence of a sequence of random variables _X m_ → _X_ : _(Px_ ≥ 1 _)(_ ∧ _n_ ∨ _m_ ∧ _q_ ∈Q _(_ [ _X (x) > q_ ] ↔[ _X m(x) > q_ − _n_[1][]] _[))]_[.] 

Some of the axioms and rules presented in the paper are: 

- monotonicity: _(Px_ ≥ 1 _)(ϕ(x)_ → _ψ(x))_ → _((Px_ ≥ _r )ϕ(x)_ → _(Px_ ≥ _r )ψ(x))_ 

- necessitation: 

**==> picture [108 x 22] intentionally omitted <==**

- continuity at 0: 

**==> picture [170 x 34] intentionally omitted <==**

In the infinitary logics, the continuity rule implies a formula expressing the Archimedean property: 

> 56A is a countable admissible set [6]. 

> 57Informally, the Fubini property means that the sequence ⟨ _μn_ : _n < ω_ ⟩ behaves like a sequence of product measures ⟨ _μ[n]_ : _n < ω_ ⟩. 

66 

2 History 

**==> picture [186 x 25] intentionally omitted <==**

while in the finitary logic it corresponds to the rule 

**==> picture [191 x 24] intentionally omitted <==**

Hoover’s completeness proofs consist of two steps. First he proved that every consistent set of formulas _T_ is satisfiable in a weak model, which is a probability model with finitely additive probabilities. Then, by applying the Loeb process, he obtained the strong, i.e., _σ_ -additive, model which satisfies _T_ . 

In the following years, Keisler and Hoover made very important contributions in the field. They proved completeness theorems for various kinds of models (probability, graded, analytic, hyperfinite, etc.) and many other model-theoretical theorems. The development of probability model theory has engendered the need for the study of logics with greater expressive power than that of the logic _L_ A _P_ . The logic _L_ A _I_ , introduced in [77] as an equivalent of the logic _L_ A _P_ , allows us to express many properties of random variables in an easier way. In this logic the quantifiers � _. . . dx_ are incorporated instead of the quantifiers _Px > r_ . Since the logic _L_ A _I_ is not rich enough to express probabilistic notions involving conditional expectations of random variables with respect to _σ_ -algebras, such as martingale, Markov process, Brownian motion, stopping time, optional stochastic process, etc., [77] also introduced the logics _L_ A _E_ and _L ad_ that are appropriate for the study of random variables and stochastic processes. Keisler’s paper finished with a list of research problems. Miodrag Raškovi´c and his co-authors solved some of them in [124, 126, 130, 131]. For example, [124] presented a new method of using Barwise compactness theorem [6] in proving completeness theorem for absolutely continuous measures, while in [123] a new _L_ A _M_ logic with [0 _,_ +∞]-valued measures was introduced. Some efforts to combine ordinary ∀ and ∃, and probability quantifiers have been made in [125, 127–129]. 

Comprehensive overviews of work in the field of logics with probability quantifiers are [49, 130]. 

## _**2.7.3 Probabilities in Modal Settings**_ 

Charles Hamblin (1922–1985) combined probability and modal logic [68]. He introduced an additional unary modal operator, denoted _P_ , so that _Pp_ ( _p_ is probable) was understood as the probability of _p_ is greater than or equal to _x_ . Hamblin considered a finite language, i.e., a language with a finite number of propositional letters _p_ 1, _p_ 2, …, _pn_ , while formulas were restricted to be without nesting of the modal operators. The corresponding models contain 2 _[n]_ possible worlds, each world characterized by 

2.7 1960s: And Finally, Logic 

67 

a state description,[58] i.e., a conjunction which contains, for every _pi_ , either _pi_ or ¬ _pi_ . Probabilities are attached to the possible worlds, probabilities of statements are sums of probabilities of possible worlds so that the corresponding state descriptions satisfy the statements, while formulas of the form _Pp_ are valid if they are true in every model for any _x_ ∈[ 2[1] _[,]_[ 1][]][.][Hamblin][proposed][an][axiom][system][containing,] besides the standard axioms for the modal system _T_ , for example[59] : 

- _P_ ¬ _p_ →¬ _Pp_ , 

- □ _p_ → _Pp_ , and 

- □ _( p_ → _q)_ → _(Pp_ → _Pq)_ . 

Hamblin also considered an alternative system in which he used the unary operator _Q_ to express plausibility. Instead of probabilities, numbers that measure plausibility are associated to sets of possible worlds so that in every model at least one of those numbers must be 1, while, instead of the additivity rule, the plausibility of an union of possible worlds is equal to the largest of the plausibilities of those worlds. In both systems, truth does not imply probability, or plausibility, i.e., _p_ → _Pp_ and _p_ → _Qp_ are not theorems. Finally, Hamblin gave an alternative definition of probable, as something more plausible then its negation, and formalized it as: 

- ¬ _(Q_ ¬ _p_ → _Pp)_ . 

John Burgess (1948) investigated in [21] the system _S_ 5 _U_ , which is the modal _S_ 5 extended by the probability operator denoted _U_ . He decided to add the axiom 

## • _Up_ → □ _Up_ 

i.e., what is probable is necessarily probable, to the probability axioms from [68]. He defined the corresponding class of algebraic models, and proved weak completeness of the axiom system and decidability. To study the notion of numerical probabilities, Burgess used Hamblin’s approach interpreting _Up_ to mean probability of _p_ is greater than _x_ , for all rational _x_ from [ 2[1] _[,]_[ 1] _[)]_[.][He][proved][that][for][all][such][different] _x_ and _y_ there is an _x_ -valid formula which is not _y_ -valid. Finally, Burgess studied a relationship between his modal logic and an extended first-order framework in which □ corresponds to ∀, while _U_ corresponds to a new quantifier “for most _x_ ”. 

Krister Segerberg considered qualitative probabilities in [145]. He introduced a binary model operator ≳ so that 

- _A_ ≳ _B_ 

means _A_ is at least as probable as _B_ . He extended the notion of Kripke models so that every possible world _x_ is associated by a _σ_ -algebra _Bx_ of subsets of accessible worlds and a probability measure _Mx_ defined on _Bx_ . Then, _A_ ≳ _B_ is satisfied in a world _x_ if the probability of _A_ in _x_ is not less than the probability of _B_ in _x_ , i.e.: 

> 58 Called atom in Sect. 3.1.1. 

> 59Actually, Hamblin, as well as Burgess, used Polish notation, so the first axiom in the list was written as _C PNpN Pp_ . 

68 

2 History 

- _Mx_ { _y_ : _y_ is accessible from _x, y_ |= _A_ } ⩾ _Mx_ { _y_ : _y_ is accessible from _x, y_ |= _B_ }. 

He provided an axiom system _PK_ containing the modal system _K_ and some axioms characterizing ≳, for example: 

- [□ _(A_ ↔ _A_[′] _)_ ∧ □ _(B_ ↔ _B_[′] _)_ ] →[ _(A_ ≳ _B)_ → _(A_[′] ≳ _B_[′] _)_ ], and 

- ⊥ ≳ ⊥. 

Furthermore, if 

- _A_ 1 _. . . Am_ E _B_ 1 _. . . Bm_ denotes □ _(C_ 0 ∨· · ·∨ _Cm)_ , and for every integer _p_ ∈[0 _, m_ ], _C p_ is the disjunction of all conjunctions 

**==> picture [165 x 9] intentionally omitted <==**

such that exactly _p_ of the _δ_ ’s and _p_ of _ϵ_ ’s are empty strings, and the rest of them are the negation sign,[60] 

another Segerberg’s axiom is: 

- _(A_ 1 _. . . Am_ E _B_ 1 _. . . Bm)_ →[ _(A_ 1 ≳ _B_ 1 ∧· · · ∧ _Am_ ≳ _Bm)_ → _(B_ 1 ≳ _A_ 1 ∧· · · ∧ _Bm_ ≳ _Am)_ ], for every _m_ ⩾ 1. 

Segerberg proved completeness and decidability of the system _PK_ . 

## _**2.7.4 Probabilistic Logical Entailment**_ 

Theodore Hailperin (1916–2014) extended Boole’s and Fréchet’s results [14, 51], and derived an effective procedure to obtain the best possible bounds for probabilities of propositional formulas _φ(A_ 1 _, . . . , An)_ , when the probabilities of subformulas, i.e., _P(A_ 1 _)_ , …, _P(An)_ , are known [61]. His approach, like Boole’s, was based on methods of linear programming. 

Since the middle of 1980s, the interest in probability logics started growing because of development of many fields of application of representation of and reasoning about uncertain knowledge (in economics, artificial intelligence, computer science, philosophy, etc.) resulting in numerous publications. The first of those papers was Nils Nilsson’s [112] inspired by the work on developing the PROSPECTOR expert system in geology. PROSPECTOR used Bayes’ rule to calculate probabilities of hypotheses given geological evidence about ore deposits. Nilsson tried to give a semantical generalization of classical logic such that the truth values of sentences are replaced by their probabilities. He analyzed the probabilistic entailment, i.e., how to calculate the probability of a sentence given a set of sentences with the corresponding 

> 60In other words, _A_ 1 _. . . Am_ E _B_ 1 _. . . Bm_ holds in a world _x_ if in every accessible world _y_ exactly the same number of _Ai_ ’s and _B j_ ’s hold. 

2.7 1960s: And Finally, Logic 

69 

probabilities such that the obtained value is independent from any assumptions relative to specific probability models. It turned out that Nilsson’s approach was already presented by Hailperin, but the timing of [112] was much better and it caused numerous reactions [113]. For us, particularly interesting between them are papers about proof-theoretic methods that will be analyzed in Sect. 7. 

The reduction to linear programming problem in Hailperin’s and Nilsson’s works means, in fact, that they use modal models, even though they do not explicitly mention it.Inthatsense,[61, 112]arerelatedtothepapersofHamblin,BurgessandSegerberg. 

## **References** 

1. Adams, E.W.: The logic of Conditional. Reidel, Dordrecht (1975) 

2. Aristotle, R.: Translated by W.R. Roberts, University of Adelaide (2015). https://ebooks. adelaide.edu.au/a/aristotle/a8rh/ 

3. Arnauld, A., Nicole, P.: La logique, ou l’art de penser (Port-Royal Logic, Logique de PortRoyal, Ars cogitandi). Paris (1662) 

4. Arnauld, A., Nicole, P.: Logic; or, the art of thinking: in which besides the common, are contain’d many excellent new rules, very profitable for directing of reason, and acquiring of judgment, in things as well relating to the instruction of a mans self, as of others La logique, ou l’art de penser (Port-Royal Logic, Logique de Port-Royal, Ars cogitandi). English translation of [4] “by several hands”. Printed by T. B. for John Taylor, London (1693). https://archive. org/details/logicorartofthin00arnaiala 

5. Barone, J., Novikoff, A.: A history of the axiomatic formulation of probability from Borel to Kolmogorov: Part I. Arch. Hist. Exact Sci. **18** (2), 123–190 (1978) 

6. Barwise, K.J.: Admissible Sets and Structures. Springer, Berlin (1975) 

7. Bayes, T.: An Essay towards solving a Problem in the Doctrine of Chances (1763). http:// www.jstor.org/stable/2333180 

8. Bernoulli, J.: Ars conjectandi (1713). https://books.google.rs/books?id=kD4PAAAAQAAJ& printsec=frontcover&source=gbs_ge_summary_r&cad=0&q&f=falseBasel 

9. Bernoulli, J.: Ars conjectandi. An English translation of Part II. London (1795). http://books. google.rs/books?id=B05LAAAAMAAJ&dq=doctrine+of+permutations&pg=PP9&redir_ esc=y&q&f=false 

10. Bernoulli, J.: Ars conjectandi. An English translation of Part IV (chapters I to V) by Bing Sung. Technical report No. 2 of the Department of Statistics of Harvard University (1966). http://cerebro.xu.edu/math/Sources/JakobBernoulli/ars_sung/ars_sung.html 

11. Bernoulli, J.: Ars conjectandi. An English translation of Part IV (chapters I to V) by Oscar Sheynin (2005). www.sheynin.de/download/bernoulli.pdf 

12. Bernstein, S.N.: Teoria Veroiatnosti. Mosva-Leningrad (1927) 

13. Bolzano, B.: Wissenschaftslehre (1837) 

14. Boole, G.: An investigation of the laws of thought on which are founded the mathematical theories of logic and probabilities. London (1854). http://archive.org/details/ investigationofl00boolrich 

15. Borel, E.: Leçons sur la théorie des fonctions. Gauthier-Villars, Paris (1898) 

16. Borel, E.: Remarques sur certaines questions de probabilité. Bulletin de la Société Mathématique de France, p. 33 (1905), . http://archive.numdam.org/article/BSMF_1905__33__123_ 1.pdf 

17. Borel, E.: Les probabilités dénombrables et leurs applications arithmétiques. Rendiconti del Circolo Matematico di Palermo **27** , 247–270 (1909) 

2 History 

70 

18. Borel, E.: A propos d’un traité de probabilitiés (Apropos of a treatise on probability). Revue philosophique 98, 321 – 326. Also In: Kyburg, H., Smokler, H. (eds.) Studies in Subjective Probability, pp. 46–60. John Wiley and Sons (1964. 1924) 

19. Bru, B.: Émile Borel. In: Heyde, C., Seneta, E. (eds.), Statisticians of the Centuries, pp. 287–291. Springer (2001) 

20. Burch, R.: Charles Sanders Peirce. In: Edward N.Z. (ed.) The Stanford Encyclopedia of Philosophy (2014). http://plato.stanford.edu/archives/win2014/entries/peirce/ 

21. Burgess, J.: Probability logic. J. Symb. Logic **34** , 264–274 (1969). http://www.jstor.org/stable/ 2271103 

22. Burton, D.M.: The History of Mathematics: An Introduction, 7th edn. McGraw Hill, New York (2011) 

23. Cantelli, F.P.: Sulla probabilitá come limite della frequenza. Rendiconti della R. Accademia dei Lincei. Classe di Scienze Fisiche Matematiche e Naturali, Série 5a, vol. 26, pp. 39–45 (1917) 

24. Carnap, R.: On inductive logic. Philos. Sci. **12** (2), 72–97 (1945). http://www.jstor.org/stable/ 184280 

25. Carnap, R.: Logical Foundations of Probability, 2nd edn. The University of Chicago Press, Chicago (1962). (1st edition 1950) 

26. Charles, S.P.: Collected Papers of Charles Sanders Peirce. Kinds of reasoning. Principles of philosophy, vol. I. Harvard University Press, Cambridge (1931) 

27. Chebyshev, Pafnuty: Démonstration élémentaire d’une proposition générale de la théorie des probabilités. Journal für die reine und angewandte Mathematik (Crelles Journal) **33** , 259–267 (1846) 

28. Chebyshev, P.: Sur deux théorémes relatifs aux probabilités (On two theorems of probability). Bulletin physico-mathématique de l’Académie Impériale des Sciences St. Pétersbourg , vol. 55(6) (1887) 

29. Churpov, A.A.: Essays on the Theory of Statistics (1909) 

30. Coletti, G., Scozzafava, R.: Probabilistic Logic in a Coherent Setting. Kluwer Academic Press, Dordrecht (2002) 

31. Cournot, A.: Exposition de la théorie des chances et des probabilités. Paris (1843) 

32. Cox, R.: Probability, frequency and reasonable expectation. Am. J. Phys. **14** , 1–13 (1946) 

33. Cox, D.: A use of complex probabilities in the theory of stochastic processes. Math. Proc. Camb. Philos. Soc. **51** , 313–319 (1955) 

34. Cox, R.: The Algebra of Probable Inference. John Hopkins Press, Baltimore (1961) 

35. Dale, A.L.: A History of Inverse Probability From Thomas Bayes to Karl Pearson, 2nd edn. Springer, Berlin (1999) 

36. de Finetti, B.: Theory of Probability, vol. 1. Wiley, New York (1974) 

37. de Finetti, B.: La Prévision: Ses Lois Logiques, Ses Sources Subjectives (Foresight. Its Logical Laws, Its Subjective Sources). Annales de l’Institut Henri Poincaré, **7** , 1–68 (1937). (Also in: Kyburg, H., Smokler, H. (eds.) Studies in Subjective Probability, pp. 53–118 (1980)) 

38. de Moivre, A.: The Doctrine of Chances: or a method for calculating the probabilities of events in play, London (1711) (the first edition in Latin), 1718, 1738, 1756 (in English). https://archive.org/details/doctrineofchance00moiv 

39. de Montmort, P.-R.: Essay d’analyse sur les jeux de hasard, Paris, 1708 (1713). https:// books.google.fr/books?id=DIM_AAAAcAAJ&printsec=frontcover&hl=fr&source=gbs_ ge_summary_r&cad=0#v=onepage&q&f=false 

40. De Morgan, A.: A Treatise on the Theory of Probabilities. W. Clowes and Sons, London (1837). (Reprinted in Encyclopaedia Metropolitana, vol. 2, 393–490 (1845)) 

41. De Morgan, A.: Théorie Analytique des Probabilités. Par M. le Marquis de Laplace, 3éme edition. Paris 1820. (Reviewed by AdM). Part I. Dublin. Review **2** , 338–354 (1837) 

42. De Morgan, A.: Théorie Analytique des Probabilités. Par M. le Marquis de Laplace, 3éme edition. Paris 1820. (Reviewed by AdM). Part II. Dublin. Review **3** , 237–248 (1838) 

43. De Morgan, A.: Formal logic, or, The calculus of inference, necessary and probable. Taylor and Walton, London (1847). https://archive.org/details/formallogicorthe00demouoft 

References 

71 

44. Dempster, A.: Upper and lower probabilities induced by a multivalued mapping. Ann. Math. Stat. **38** (2), 325–339 (1967) 

45. Devlin, K.: The Unfinished Game: Pascal, Fermat, and the Seventeenth-Century Letter that Made the World Modern. Basic Books, New York (2008) 

46. Dirac, P.: The physical interpretation of quantum mechanics. Proc. R. Soc. A: Math. Phys. Eng. Sci. **180** (980), 1–39 (1942) 

47. Durand, A., Mazliak. L.: Volterra’s Prolusione as a source for Borel’s interest in probability (2010). https://www.researchgate.net/publication/47648802_Volterra’s_Prolusione_as_a_ source_for_Borel’s_interest_in_probability 

48. Eberhardt, F., Glymour, C.: Hans Reichenbach’s probability logic. In: Gabbay, D.M., Hartmann, S., Woods, J. (eds.), Handbook of the History of Logic, vol. 10. pp. 357– 388 (2011) 

49. Fajardo, S., Keisler, J.: Model Theory of stochastic processes. Lecture Notes in Logic, Association for Symbolic Logic (2002) 

50. Fine, T.: Theories of Probability. Academic Press, Cambridge (1973) 

51. Fréchet, M.: Généralizations du théoréme des probabilités totales. Fundamenta mathematicae **25** , 379–387 (1935) 

52. Frege, G.: Begriffsschrift: eine der arithmetischen nachgebildete Formelsprache des reinen Denkens. Halle (1879) 

53. Gaifman, H.: Concerning measures in first order calculi. Isr. J. Math. **2** , 1–18 (1964) 

54. Gaifman, H., Snir, M.: Probabilities over rich languages, testing and randomness. J. Symb. Logic **47** (3), 495–548 (1982) 

55. Galavotti, M.C.: The moder epistemic interpretations of probability: logicism and subjectivism. In: Gabbay, D.M., Hartmann, S., Woods, J. (eds.), Handbook of the History of Logic, Inductive logic. vol. 10, p. 153 (2011) 

56. Glymour,C,Eberhardt,F.,Reichenbach,H.,In:EdwardN.Z.(ed.),TheStanfordEncyclopedia of Philosophy (2014). http://plato.stanford.edu/archives/fall2014/entries/reichenbach/ 

57. Gödel, K.: Über die Vollstandigkeit des Logikkalkulus. Ph.D. thesis. University of Viena(1929) 

58. Hacking, I.: Leibniz and descartes: proof and eternal truths. In: Proceedings of the British Academy, vol. 59, pp. 175–188 (1973). http://www.britac.ac.uk/pubs/proc/files/59p175.pdf 

59. Hacking, I.: Infinite analysis. Studia Leibnitiana **6** (1), 126–130 (1974) 60. Hacking, I.: Emergence of Probability. A philosophical study of earlu ideas about probability induction and statistical ineference. Cambridge University Press, Cambridge (2006) 

61. Hailperin, T.: Best possible inequalities for the probability of a logical function of events. Am. Math. Mon. **72** (4), 343–359 (1965) 

62. Hailperin, T.: Booles Logic and Probability, 2nd edn. North-Holland, Amsterdam (1986) 

63. Hailperin, T.: Sentential Probability Logic. Origins, development, current status and technical applications. Lehigh univeristy press, Bethlehem (1996) 

64. Hailperin, T.: Logic with a Probability Semantics. Lehigh univeristy press, Bethlehem (2011) 

65. Hájek, A.: Probability, Logic, and Probability Logic. In: Goble, L. (ed.), The Blackwell Companion to Logic, pp. 362–384. Blackwell (2001) 

66. Hájek, A.: In: Edward N. Zalta (ed.) Interpretations of Probability in The Stanford Encyclopedia of Philosophy (Winter 2012 Edition) (2012). http://plato.stanford.edu/archives/win2012/ entries/probability-interpret/ 

67. Hald, A.: A History of Parametric Statistical Inference from Bernoulli to Fisher, 1713 to 1935. Springer, Berlin (2007) 

68. Hamblin, C.: The modal probably. Mind **68** , 234–240 (1959). http://www.jstor.org/stable/ 2251572 

69. Hansen, P., Jaumard, B.: Probabilistic satisfiability. In: Gabbay, D., Smets, P. (eds.) Handbook of Defeasible Reasoning and Uncertainty Management Systems, vol.5, pp. 321–367. Springer (2000) 

70. Henkin, L.: The completeness of the first-order functional calculus. J. Symb. Logic **14** , 159– 166 (1949) 

71. Hoover, D.N.: Probability logic. Ann. Math. logic **14** , 287–313 (1978) 

2 History 

72 

72. Huygens, C.: De ratiociniis in ludo aleae (On Reasoning in Games of Chance). Appendix to the book: Frans van Schooten, Exercitationum Mathematicarum Libri Quinque. Leiden (1657). http://doi.library.cmu.edu/10.1184/OCLC/01297338 

73. Huygens, C.: Libellus de ratiociniis in ludo aleae, or, The Value of all chances in games of fortune; Cards, dice, wagers, lotteries, &c. Mathematically Demonstrated. London, Printed by S. Keimer for T. Woodward, near the Inner-Temple-Gate in Fleetstreet (1714) 

74. Jaynes, E.T.: Probability Theory: The Logic of Science. Cambridge university press, Cambridge (2003) 

75. Jeffreys, H.: The Theory of Probability. Oxford (1939) 

76. Keisler, H.J.: Hyperfinite model theory. In: Gandy, R.O., Hyland, J.M.E. (eds.), Logic Colloquim, vol. 76, pp. 5–110. North-Holland (1977) 

77. Keisler, H.J.: Probability quantifiers. In: Barwise, J., Feferman, S. (eds.) Model Theoretic Logics, pp. 509–556. Springer, Berlin (1985) 

78. Keynes, J.M.: Treatise on Probability. Macmillan & Co, London (1921). http://central. gutenberg.org/articles/a_treatise_on_probability 

79. Kolmogorov, A.N.: Grundbegriffe der Wahrscheinlichkeitsrechnung (English edition: Foundations of the Theory of Probability, New York, 1950), Springer, Berlin (1933). https://archive. org/details/foundationsofthe00kolm 

80. Kraus, M.: Early Greek Probability Arguments and Common Ground in Dissensus. In: Ontario Society for the Study of Argumentation (OSSA) Proceedings, OSSA Conference Archive (2007). http://scholar.uwindsor.ca/ossaarchive/OSSA7/papersandcommentaries/92 

81. Kripke, S.: A completeness theorem in modal logic. J. Symb. Logic **24** , 1–14 (1959) 

82. Kulstad, M., Carlin. L.: Leibniz’s philosophy of mind. In: Edward N.Z. (ed.), The Stanford Encyclopedia of Philosophy (2013). http://plato.stanford.edu/archives/win2013/entries/ leibniz-mind/ 

83. Lambert, J.H.: Neues organon oder gedanken über die erforschung und bezeichnung des wahren und der unterscheidung von irrtum und schein (Novum Organon) (1764). http://www. deutschestextarchiv.de/book/view/lambert_organon02_1764?p=5 

84. Laplace, P.-S.: Mémoire sur la probabilité des causes par les événements (Memoir on the probability of causes of events). Mémoires de l’Académie royale des Sciences de Paris, vol. 6, pp. 621–656 (1774) 

85. Laplace, P.-S.: Sur le principe de la gravitation universelle et sur les inégalits séculaires des planets qui en dependent. OC (8), 20178 (1776) 

86. Laplace, P.-S.: Essai philosophique sur les probabilités (1814). https://books.google.rs/ books?id=rDUJAAAAIAAJ&dq=Essai+philosophique+sur+les+Probabilit%C3%A9s&pg= PP12&redir_esc=y#v=onepage&q&f=false 

87. Laplace, P.-S.: Théorie analytique des probabilités (1812, 1814, 1820). https://archive.org/ details/theorieanaldepro00laplrich 

88. Laplace, P.-S.: Essai philosophique sur les probabilités (An English translation by Truscott, F.W., Emory, F.L.) J. Wiley, Chapman & Hall (1902). https://archive.org/details/ philosophicaless00lapliala 

89. Lebesgue, H.: Sur une généralisation de l’intégrale définie. Comptes rendus des Séances de l’Académie des Sciences **132** , 1025–1028 (1901) 

90. Leibnitz, G.: De Conditionibus. Bachelor thesis. Leipzig (1665) 

91. Leibnitz, G.: Specimen certitudinis seu demonstrationum in jure, exhibitum in doctrina conditionum (1665) 

92. Leibnitz, G.: Dissertatio de arte combinatoria. Leipzig (1666) 

93. Leibnitz, G.: De incerti aestimatione (1678) 

94. Leibnitz, G.: Nova Methodus pro Maximis et Minimis, Itemque Tangentibus, qua nec Fractas nec Irrationales Quantitates Moratur, et Singulare pro illi Calculi Genus (New Method for the Greatest and the Least). Acta Eruditorum X, pp. 467–473 (1684). http://www.maa.org/book/ export/html/641727 

95. Leibnitz, G.: The Art of Discovery (1685) 

References 

73 

96. Leibnitz, G.: De geometria recondita et analysi indivisibilium atque infinitorum (On a hidden geometry and analysis of indivisibles and infinites). Acta Eruditorum VI, 292–300. http:// www.maa.org/book/export/html/641727, 1686 

97. Leibnitz, G.: Die philosophischen Schriften. In: von Leibniz, G.W., Gerhardt, C.I. (eds.) Berlin (1875–1890) 

98. Leibnitz, G.: Sädmtliche Schriften und Briefen. Preussischen Akademie der Wissenschaften (1923) 

99. Leibnitz, G.: In: Grua, G. (ed.), Textes inédits. Paris (1948) 

100. Leibnitz, G.: New Essays on Human Understanding. Cambridge University Press, Cambridge (1981). Translated by Peter Remnant and Jonathan Bennett 

101. Lenzen, W.: Leibniz’s logic. In: Gabbay, D.M., Woods, J. (eds.) The Rise of Modern Logic: From Leibniz to Frege, pp. 1–83. Elsevier, Amsterdam (2004) 

102. Lévy, P.: Calcul des probabilités. Gauthier-Villars, Paris (1925) 

103. Lewis, D.: Subjectivists guide to objective chance. In: Jeffrey, R. (ed.), Studies in Inductive Logic and Probability, Vol. II, pp. 263–293. University of California Press (1980) 

104. MacColl, H.: Symbolic Logic and its Applications. Longmans. Green and Co., London (1906). https://archive.org/details/symboliclogicand00maccuoft 

105. MacColl, H.: If and Imply. Mind **17** , 151–152 (1908) 

106. MacColl, H.: If and Imply. Mind **17** , 453–455 (1908) 

107. Macfarlane, A.: Principles of the Algebra of Logic, With Examples. Edinburg (1879). https:// archive.org/details/cu31924031227386 

108. Markov, A.A.: Generalization of the law of large numbers to dependet quantities. Izvestia fiziko-matematiˇceskogo obschestva pri Kazanskom Universitete, ser. 2, tom 15, pp. 135–156 (1906) 

109. Markov, A.A.: Ischislenie Verovatnostei (The calculus of probability) (1913). (other editions: 1900, 1908, 1924) 

110. McGrayne, S.B.: The Theory That Would Not Die: How Bayes Rule Cracked the Enigma Code, Hunted Down Russian Submarines, and Emerged Triumphant from Two Centuries of Controversy. Yale University Press, New Haven (2011) 

111. Molina, E.C.: The theory of probability: some comments on Laplace’s théorie analytique. Bull. Am. Math. Soc. **36** (6), 369–392 (1930) 

112. Nilsson, N.: Probabilistic logic. Artif. Intell. **28** , 71–87 (1986) 

113. Nilsson, N.: Probabilistic logic revisited. Artif. Intell. **59** , 39–42 (1993) 

114. Pascal, B.: Pensées de M. Pascal sur la religion, et sur quelques autres sujets (Thoughts of M. Pascal on religion, and on some other subjects) (1669) 

115. Peirce, C.S.: On an improvement in Booles calculus of logic. In: Proceedings of the American Academy of Arts and Sciences, vol. 7, pp. 250–261 (In: Collected Papers of Charles Sanders Peirce, vol. III Exact Logic, Harvard University Press (1933)) (1867) 

116. Peirce, C.S.: Notes on the doctrine of chances. In: Collected Papers of Charles Sanders Peirce. Elements of logic, vol. II. Harvard University Press (1932) 

117. Pölya, G.: Mathematics and Plausible Reasoning (volumes I and II). Princeton University Press, New York (1954). https://archive.org/details/Patterns_Of_Plausible_Inference_2_ 

118. Popper, K.: The propensity interpretation of the calculus of probability and the quantum theory. In: Körner, S. (ed.), Observation and Interpretation: A Symposium of Philosophers and Physicists: Proceedings of the Ninth Symposium of the Colston Research Society, pp. 65–70 (1957) 

119. Popper, K.: The propensity interpretation of probability. Br. J. Philos. Sci. **10** , 25–42 (1959) 

120. Poretskiy, P.S.: Solution to the General Problem of the Theory of Probability by Using Mathematical Logic. Kazan (1887) 

121. Rahman, S., Redmond, J.: Hugh MacColl and the birth of logical pluralism. In: Gabbay, D.M., Woods, J. (eds.), Handbook of the History of Logic, vol. 4, pp. 533–604 (2008) 

122. Ramsey, F.P.: Truth and probability. In: Braithwaite, R.B., Ramsey, F.P. (eds.) The Foundations of Mathematics and other Logical Essays, Ch. VII, 156–198, 1931, 1999 electronic edition. Harcourt, Brace and Company, London: Kegan, Paul, Trench, Trubner & Co., New York (1926). https://core.ac.uk/download/pdf/7048428.pdf 

2 History 

74 

123. Raškovi´c, M.: Model theory for _L AM_ logic. Publications de L’Institut Mathematique **37** (51), 17–22 (1985). http://elib.mi.sanu.ac.rs/files/journals/publ/57/n051p017.pdf 

124. Raškovi´c, M.: Completeness theorem for biprobability models. J. Symb. Logic **51** (3), 586–590 (1986) 

125. Raškovi´c, M.: Weak completeness theorem for _L AP_ ∀. Zbornik radova PMF Kragujevac **8** , 69–72 (1987) 

126. Raškovi´c, M.: Completeness theorem for singular biprobability models. Proc. Am. Math. Soc. **102** , 389–392 (1988) 

127. Raškovi´c, M.: Completeness theorem for a monadic logic with both ordinary first-order and probabilityquantifiers.PublicationsdeL’InstitutMathematiqueNs. **47** (61),1–4(1990). http:// elib.mi.sanu.ac.rs/files/journals/publ/67/n061p001.pdf 

128. Raškovi´c, M.: A completeness theorem for an infinitary intuitionistic logic with both ordinary and probability quantifiers. Publications de L’Institut Mathematique Ns **50** (64), 7–13 (1991). http://elib.mi.sanu.ac.rs/files/journals/publ/70/n064p007.pdf 

129. Raškovi´c, M.,[-] Dor devic,[-] R.: Second order probability logic. Math. Balkanica **6** , 105–108 (1992) 

130. Raškovi´c, M., Dordevic, R.: Probability Quantifiers and Operators. VESTA, Beograd (1996). http://elibrary.matf.bg.ac.rs/bitstream/handle/123456789/189/phdRadosavSDjordjevic.pdf? sequence=1 

131. Raškovi´c, M., Živaljevi´c, R.: Barwise completeness theorem for some biprobability logics. Zeitschrift für mathematische Logik und Grundlagen der Mathematik **31** , 133–135 (1986) 

132. Reichenbach, H.: The theory of probability. An Inquiry into the Logical and Mathematical Foundations of the Calculus of Probability (the first edition: Reichenbach, H.: Wahrscheinlichkeitslehre. Eine Untersuchung über die Logischen nd Mathematischen Grundlagen der Wahrscheinlichkeitsrechnung, Leiden (1935)). University of California Press (1949) 

133. Rényi, A.: Foundations of Probability. Holden-Day, Boca Raton (1970) 

134. Rescher, N.: Many-Valued Logic. McGraw-Hill, New York (1969) 

135. Robinson, A.: Non-standard Analysis. North-Holland, Amsterdam (1966) 

136. Rusnock, P., George, R.: Bolzano as logician. In: Gabbay, D.M., Woods, J. (eds.) The Rise of Modern Logic: From Leibniz to Frege, pp. 3–177. Elsevier, Amsterdam (2004) 

137. Savage, L.: Foundations of Statistics. Wiley, New York (1954) 

138. Schneider, I.: Christiaan Huygens (version 3). In: StatProb: The Encyclopedia Sponsored by Statistics and Probability Societies. http://statprob.com/encyclopedia/ChristiaanHUYGENS. html 

139. Schneider, I.: Jakob Bernoulli (version 3). In: StatProb: The Encyclopedia Sponsored by Statistics and Probability Societies. http://statprob.com/encyclopedia/JakobBERNOULLI.html 

140. Schneider, I.: Leibniz on the probable. In: Joseph W. D. (ed.), Mathematical Perspectives. Essays on Mathematics and its Historical Development, pp. 201–219. Elsevier Inc, Academic Press (1981) 

141. Schneider, I.: The role of Leibniz and of Jakob Bernoulli for the development of probability theory. LLULL, Boletin de la Sociedad Espa¨nola de Historia de las. Ciencias **7** , 68–89 (1984) 

142. Schneider, I.: Christiaan Huygens’ non-probabilistic approach to a calculus of games of chance. De Zeventiende Eeuw **12** (1), 171–185 (1996) 

143. Schoenflies, A.: Die Entwickelung der Lehre von den Punktmannigfaltigkeiten. Jahresbericht der Deutschen Mathematiker-Vereinigung **8** , 1–250 (1900). http://gdz.sub.uni-goettingen.de/ dms/resolveppn/?PPN=GDZPPN002116928 

144. Scott, D., Krauss, P.: Assigning probabilities to logical formulas. In: Hintikka, J., Suppes, P. (eds.), Aspects of Inductive Logic, pp. 219– 264. North-Holland (1966) 

145. Segerberg, K.: Qualitative probability in a modal setting. In: Fenstad, E. (ed.) Proceedings 2nd Scandinavian Logic Symposium, pp. 341–352. North-Holland, Amsterdam (1971) 

146. Seneta, E.W.: On the history of the strong law of large numbers and Boole’s inequality. Historia Mathematica **19** , 24–39 (1992) 

147. Seneta, E.W.: A tricentenary history of the law of large numbers. Bernoulli **19** (4), 1088–1121 (2013) 

75 

References 

148. Shafer, G.: A Mathematical Theory of Evidence. Princeton University Press, New Jersey (1976) 

149. Shafer, G.: Bayes’s two arguments for the rule of conditioning. Ann. Stat. **10** (4), 1075–1089 (1982) 

150. Shafer, G.: In: Grattan-Guinness, I. (ed.) The Early Development of Mathematical Probability in Encyclopedia of the History and Philosophy of the Mathematical Sciences. Routledge, London (1991) 

151. Shafer, G., Vovk, V.: The sources of Kolmogorovs Grundbegriffe. Stat. Sci. **21** (1), 70–98 (2006). www.probabilityandfinance.com/articles/04.pdf 

152. Shafer, G.: Non-additive probabilities in the work of Bernoulli and Lambert. Archive for History of Exact Sciences, vol. 19, pp. 309–370 (1978). (Reprinted as Chapter 6 of Classic Works of the Dempster-Shafer Theory of Belief Function, Yager, R., Liping L. (eds.) Springer (2008)) 

153. Šiki´c, Z.: What is probability and why does it matter. Eur. J. Anal. Philos. **10** (1), 21–43 (2014) 

154. Simons, P.: MacColl and many-valued logic: an exclusive conjunction. Nordic J. Philos. Logic **3** (1), 85–90 (1999). http://www.hf.uio.no/ifikk/forskning/publikasjoner/tidsskrifter/ njpl/vol3no1/manyval.pdf 

155. Skyrms, B.: Causal Necessity. Yale University Press, New Haven (1980) 

156. Solovay, R.M., Strassen, V.: A fast Monte–Carlo test for primality. SIAM J. Comput. **6** , 8–85 (1977) 

157. Solovay, R.M., Strassen, V.: Erratum: a fast Monte–Carlo test for primality. SIAM J. Comput. **7** (1), 118 (1978) 

158. Stigler, S.M.: Laplace’s 1774 memoir on inverse probability. Stat. Sci. **1** (3), 359–363 (1986). http://www.jstor.org/stable/2245475 

159. Styazhkin,N.I.:HistoryofMathematicalLogicfromLeibnitztoPeano.MITPress,Cambridge (1969) 

160. Suppes, P.: Probabilistic inference and the concept of total evidence. In: Hintikka, J., Suppes , P. (eds.), Aspects of Inductive Logic, pp. 49–65. North-Holland (1966) 

161. Sylla, E.: The emergence of mathematical probability from the perspective of the Leibniz– Jacob Bernoulli correspondence. Perspect. Sci. **6** (1 & 2), 41–76 (1998) 

162. Tarski, A.: Logic, Semantics, Metamathematics: Papers from 1923 to 1938. Clarendon Press, Oxford (1956) 

163. Tartaglia, N.F.: Generale Trattato di numeri, et misure (General Treatise). (1556–1560) 

164. Todhunter, I.: A History of the Mathematical Theory of Probability. Macmillan, London (1865) 

165. Uspenski, Y.V.: Introduction to Mathematical Probability. McGraw-Hill, New York (1937) 

166. Velasco, J.: The Failure of Leibniz’s Infinite Analysis view of Contingency. http://philpapers. org/go.pl?id=VELTFO&proxyId=&u=http%3A%2F%2Fjoelvelasco.net%2FPapers% 2FVelascoLeibnizcontingency.pdf 

167. Venn, J.: The Logic of Chance, 3rd edn. McMillan, London (1888). https://archive.org/details/ logicofchance029416mbp (1866, 1876) 

168. Venn, J.: The Principles of Empirical or Inductive Logic, 3rd edn. McMillan, London (1889). https://archive.org/details/principlesempir00venngoog 

169. von Mises, R.: Grundlagen der Wahrscheinlichkeitsrechnung (The Foundations of Probability). Mathematische Zeitschrift **5** , 52–99 (1919) 

170. von Mises, R.: Wahrscheinlichkeit, statistik und wahrheit (Probability, Statistics and Truth), 2nd edn. Dover, New York (1981). Springer, 1928 

171. von Plato, J.: Creating Modern Probability. Physics and Philosophy in Historical Perspective. Cambridge University Press, Cambridge (1994). Its Mathematics 

172. Whitehead, A.N., Russell, B.: Principia Mathematica. Cambridge University Press, Cambridge (1910,1912,1913). (in 3 volumes) 

173. Wigner, E.: On the quantum correction for thermodynamic equilibrium. Phys. Rev. **40** (5), 749–759 (1932) 

76 

2 History 

174. Wiman, A.: Über eine Wahrscheinlichkeitsaufgabe bei Kettenbruchentwicklungen. Öfversigt af Kongliga Vetenskaps-Akademiens Förhandlingar. Femtiondesjunde Årgången **57** (7), 829– 841 (1900) 

175. Zabell, S.: De Morgan and Laplace: A tale of two cities. Electron. J. Hist. Probab. Stat. **8** (2012). www.jehps.net 

## **Chapter 3 LPP2, a Propositional Probability Logic Without Iterations of Probability Operators** 

**Abstract** The probability logic denoted _LPP_ 2 is described with the aim to give a clear, step-by-step introduction to the field and the main proof techniques that will be used elsewhere in the book. The logic enriches propositional calculus with probabilistic operators of the form _P_ ≥ _s_ with the intended meaning “probability is at least _s_ ”. In _LPP_ 2 the operators are applied to propositional formulas, while iterations of probability operators are not allowed. Possible world semantics with a finitely additive probability measure on sets of worlds definable by formulas is defined, so that formulas remain true or false. The corresponding axiomatization is provided. The axiom system is infinitary. It contains an infinitary rule with countable many premisses and one conclusion. The rule is related to the Archimedean property of real numbers. The logic _LPP_ 2 is not compact: there are unsatisfiable sets of formulas that are finitely satisfiable. Some of the consequences of non-compactness are described. Then, soundness and strong completeness of the logic is proved with respect to several classes of probability models. This is followed by a proof of decidability of PSAT, the satisfiability problem for _LPP_ 2, which is NP-complete. Finally, a heuristic approach to PSAT is presented. This Chapter covers some results from Ikodinovi´c et al., Int J Approx Reason, (55):1830–1842, 2014, [3], Jovanovi´c et al., Variable neighborhood search for the probabilistic satisfiability problem, 2007, [4], Kokkinis et al., Logic J. IGPL, (23):662–687, 2015, [5], Ognjanovi´c, J. Logic Comput, (9):181–195, 1999, [6], Ognjanovi´c et al., Theor Comput Sci, (247):191– 212, 2000, [7], Ognjanovi´c et al., A genetic algorithm for satisfiability problem in a probabilistic logic, 2001, [8],Ognjanovi´c et al., A Genetic Algorithm for Probabilistic SAT Problem, 2004, [9], Ognjanovi´c et al., A Hybrid Genetic and Variable Neighborhood Descent for Probabilistic SAT Problem, 2005, [10], Ognjanovi´c et al., Zbornik Radova, Subseries Logic in Computer Science, 2009, [11], Raškovi´c and Ognjanovi´c, Some propositional probabilistic logics, 1996, [12], Raškovi´c and Ognjanovi´c, A first order probability logic, _LPQ_ , 1999, [13], Stojanovi´c et al., Appl Soft Comput, (31):339–347, 2015, [14]. 

© Springer International Publishing AG 2016 Z. Ognjanovi´c et al., _Probability Logics_ , DOI 10.1007/978-3-319-47012-2_3 

77 

3 LPP2, a Propositional Probability Logic Without Iterations … 

78 

## **3.1 Syntax and Semantics** 

## _**3.1.1 Syntax**_ 

Let [0 _,_ 1]Q be the set of all rational numbers from the real unit interval [0 _,_ 1]. The symbols of the language of _LPP_ 2 are 

- primitive propositions from the denumerable set _φ_ = { _p, q, r, . . ._ }, 

- classical propositional connectives ¬, and ∧, and 

- a list of probability operators _P_ ≥ _s_ for every _s_ ∈[0 _,_ 1]Q. 

The set For _C_ of all classical propositional formulas over the set _φ_ is the smallest set 

- containing all primitive propositions, i.e., _p_ ∈ For _C_ , for every _p_ ∈ _φ_ , and 

- closed under the formation rules: if _α_ , _β_ ∈ For _C_ , then ¬ _α_ , _α_ ∧ _β_ ∈ For _C_ . 

The formulas from the set For _C_ will be denoted by _α_ , _β_ , …, indexed if necessary. Probability formulas are defined as follows: 

**Definition 3.1** If _α_ ∈ For _C_ and _s_ ∈[0 _,_ 1]Q, then 

_P_ ≥ _sα_ 

## is a _basic probability formula_ . 

The set For _P_ of all probability formulas is the smallest set 

- containing all basic probability formulas, and 

- closed under the formation rules: if _A, B_ ∈ For _P_ , then ¬ _A_ , _A_ ∧ _B_ ∈ For _P_ . 

The set of all _LPP_ 2-formulas is For _LPP_ 2 = For _C_ ∪ For _P_ . ■ 

The intended meaning of _P_ ≥ _sα_ is “the probability of _α_ is at least _s_ .” The formulas from the sets For _P_ and For _LPP_ 2 will be denoted by _A_ , _B_ , …, and _ϕ_ , _ψ_ , …, respectively, and indexed if necessary. 

We use the usual abbreviations for the other classical connectives, and also denote 

- ¬ _P_ ≥ _sα_ by _P<sα_ , 

- _P_ ≥1− _s_ ¬ _α_ by _P_ ≤ _sα_ , 

- ¬ _P_ ≤ _sα_ by _P>sα_ , 

- _P_ ≥ _sα_ ∧ _P_ ≤ _sα_ by _P_ = _sα_ , and 

- both _α_ ∧¬ _α_ and _A_ ∧¬ _A_ by ⊥, letting the context determine the meaning. 

As it can be seen from Definition 3.1, neither mixing of pure propositional formulas and probability formulas, nor nested probability operators are allowed in _LPP_ 2. Thus 

- _α_ ∧ _P_ ≥ _sβ_ and 

- _P_ ≥ _sP_ ≥ _rα_ 

do not belong to For _LPP_ 2 . It means that in _LPP_ 2 we can formally reason about probabilities of formulas, but cannot express higher order probabilities, i.e., probabilities of probabilities of formulas. 

3.1 Syntax and Semantics 

79 

## _**3.1.2 Semantics**_ 

The semantics for For _LPP_ 2 will be based on the possible world approach. 

**Definition 3.2** An _LPP_ 2 _-model_ is a structure **M** = ⟨ _W, H, μ, v_ ⟩ where: 

- _W_ is a nonempty set of objects called worlds, 

- _H_ is an algebra of subsets of _W_ , 

- _μ_ is a finitely additive probability measure, _μ_ : _H_ →[0 _,_ 1], and 

- _v_ : _W_ × _φ_ →{ _true, false_ } provides for each world _w_ ∈ _W_ a two-valued valuation of the primitive proposition. ■ 

For each world _w_ ∈ _W_ , the truth valuation _v(w,_ · _)_ is extended to all classical propositional formulas from For _C_ as usual. 

If **M** is an _LPP_ 2-model and _α_ ∈ For _C_ , the set of all worlds in which _α_ is true, { _w_ : _v(w, α)_ = _true_ }, is denoted by [ _α_ ] **M** . We will omit the subscript **M** from [ _α_ ] **M** and write [ _α_ ] if **M** is clear from the context. Instead of _v(w, α)_ = _true_ and _v(w, α)_ = _false_ , we will occasionally write _w_ |= _α_ , and _w_ ̸|= _α_ , respectively. 

**Definition 3.3** An _LPP_ 2-model **M** = ⟨ _W, H, μ, v_ ⟩ is _measurable_ if [ _α_ ] **M** ∈ _H_ for every formula _α_ ∈ For _C_ . The class of all measurable _LPP_ 2-models is denoted by _LPP_ 2 _,_ Meas. ■ 

In this book we focus on the class of measurable models. 

_Example 3.1_ Let us consider the a finite set of primitive propositions _φ_ = { _p, q, r_ } and the following structure **M** = ⟨ _W, H, μ, v_ ⟩: 

- _W_ = { _u, t, w_ }, 

- _H_ is the power set P _(W )_ , 

- _μ(_ ∅ _)_ = 0, _μ(u)_ = _μ(t)_ =[2] 5[,] _[ μ(][t][)]_[=][1] 5[,] _[ μ(]_[{] _[u][,][ t]_[}] _[)]_[=][4] 5[,] _[ μ(]_[{] _[u][,][ w]_[}] _[)]_[=] _[μ(]_[{] _[t][,][ w]_[}] _[)]_[=] 3 5[, and] _[ μ(][W][)]_[ =][ 1, and] 

- _v(u, p)_ = _v(u, q)_ = _v(u,_ ¬ _r)_ = _true_ , _v(t, p)_ = _v(t,_ ¬ _q)_ = _v(t, r)_ = _true_ , and _v(w, p)_ = _v(w, q)_ = _v(w, r)_ = _true_ . 

The reader can easily check that **M** is an _LPP_ 2-model. Moreover, since _μ_ is defined for all subsets of _W_ , for every _α_ ∈ For _C_ , the corresponding set [ _α_ ] is measurable, so **M** is an _LPP_ 2 _,_ Meas-model. ■ 

**Definition 3.4** _The satisfiability relation_ |=⊆ _LPP_ 2 _,_ Meas × For _LPP_ 2 fulfills the following conditions for every _LPP_ 2 _,_ Meas-model **M** = ⟨ _W, H, μ, v_ ⟩: 

- if _α_ ∈ For _C_ , **M** |= _α_ iff for every _w_ ∈ _W_ , _v(w, α)_ = _true_ , 

- if **M** |= _P_ ≥ _sα_ iff _μ(_ [ _α_ ] _)_ ≥ _s_ , 

- if _A_ ∈ For _P_ , **M** |= ¬ _A_ iff **M** ̸|= _A_ , 

- if _A, B_ ∈ For _P_ , **M** |= _A_ ∧ _B_ iff **M** |= _A_ and **M** |= _B_ . ■ 

3 LPP2, a Propositional Probability Logic Without Iterations … 

80 

Concerning expressiveness of our formal language, note that it is not possible to directly say that the probabilities of two formulas are equal. If the probabilities of those formulas is the same rational number, we can write for example _P_ = _sα_ ↔ _P_ = _sβ_ , but, since our formal language is countable, it is not possible to do that for irrational probabilities. However, those equal probabilities can be described using a set of formulas 

**==> picture [183 x 11] intentionally omitted <==**

Similarly, we can say that the probability of a formula is not lesser, or not greater, than the probability of another formula. On the other hand, our strong hypothesis is that the predicate _Pr(α) < Pr(β)_ cannot be represented as an _LPP_ 2-theory. 

Now, we introduce the notions of satisfiable and valid formulas, and satisfiable sets of formulas. 

**Definition 3.5** A formula _ϕ_ ∈ For _LPP_ 2 is _satisfiable_ if there is an _LPP_ 2 _,_ Meas-model **M** such that **M** |= _ϕ_ ; _ϕ_ is _valid_ (denoted |= _ϕ_ ) if for every _LPP_ 2 _,_ Meas-model **M** , **M** |= _ϕ_ . 

A set _T_ of For _LPP_ 2 -formulas is satisfiable if there is an _LPP_ 2 _,_ Meas-model **M** such that **M** |= _ϕ_ for every _ϕ_ ∈ _T_ (denoted **M** |= _T_ ). ■ 

If **M** |= _ϕ_ , we say that **M** is a model of _ϕ_ . 

_Example 3.2_ Let us consider the model **M** described in Example 3.1. We can see, for example, that the following holds: 

- _u_ |= _p_ and _u_ |= ¬ _r_ , so _u_ |= _p_ ∧¬ _r_ , 

- _t_ |= _p_ and _t_ |= _r_ , so _t_ |= _p_ ∧ _r_ and _t_ ̸|= _p_ ∧¬ _r_ , 

since _u_ |= _p_ ∧¬ _r_ , and _t_ ̸|= _p_ ∧¬ _r_ , we have that _M_ ̸|= _p_ ∧¬ _r_ . 

- Thus, _M_ |= _P_ ≥1 _p_ , and _M_ ̸|= _P_ ≥1 _(p_ ∧¬ _r)_ . 

The reader can also check that, for example, since [ _p_ ∧ _r_ ] = { _t, w_ }, we have that _M_ |= _P_ = 35 _[(][p]_[ ∧] _[r][)]_[. Similarly, since][ [] _[q]_[] = {] _[u][,][ w]_[}][, and][ [] _[p]_[ ∧¬] _[q]_[] = {] _[t]_[}][:] 

- _M_ |= _P<_ 45 _[q]_ 

- • _M_ ̸|= _P>_ 25 _[(][p]_[ ∧¬] _[q][)]_[, etc.] ■ 

Note that the classical formul as do not behave in the usual way. 

- For some _α_ , _β_ ∈ For _C_ and an _LPP_ 2 _,_ Meas-model **M** it can be **M** |= _α_ ∨ _β_ , but that neither **M** |= _α_ , nor **M** |= _β_ . 

- It can be simultaneously **M** ̸|= _α_ and **M** ̸|= ¬ _α_ . 

Nevertheless, the set of all classical formulas that are valid with respect to the above given semantics and the set of all classical valid formulas coincide, because every world from an arbitrary _LPP_ 2 _,_ Meas-model can be seen as a classical propositional interpretation. 

_Example 3.3_ Let us consider the model **M** = ⟨{ _u, w_ } _,_ {∅ _,_ { _u_ } _,_ { _w_ } _,_ { _u, w_ }} _, μ, v_ ⟩ such that 

3.1 Syntax and Semantics 

81 

• _μ(_ { _u_ } _)_ = _μ(_ { _w_ } _)_ = 2[1][, and] 

• _u_ |= _p_ , and _w_ |= ¬ _p_ , for a _p_ ∈ _φ_ . 

Then, it is easy to see that: _M_ ̸|= _p_ (since _w_ |= ¬ _p_ ), and _M_ ̸|= ¬ _p_ (since _u_ |= _p_ ), while obviously _M_ |= _p_ ∨¬ _p_ . ■ 

**Definition 3.6** A formula _ϕ_ ∈ For _LPP_ 2 is a _(semantical) consequence_ of a set _T_ of For _LPP_ 2 -formulas, denoted 

**==> picture [28 x 10] intentionally omitted <==**

if every model of _T_ is a model of _ϕ_ . 

■ 

In the sequel we will also consider the following classes of _LPP_ 2-models 

- _LPP_ 2 _,_ Meas _,_ All, 

- _LPP_ 2 _,_ Meas _,σ_ and 

- _LPP_ 2 _,_ Meas _,_ Neat. 

A model **M** = ⟨ _W, H, μ, v_ ⟩ belongs to the first class if _H_ = P _(W )_ , i.e., if every subset of _W_ is _μ_ -measurable. A model **M** belongs to the second class if it is a _σ_ - additive measurable model, i.e., if _μ_ is a _σ_ -additive probability measure. Finally, a model **M** belongs to the third class if it is a measurable model such that _μ(H_ 1 _)_ = 0 iff _H_ 1 = ∅, i.e., if only the empty set has the zero probability. 

## _**3.1.3 Atoms**_ 

Let _ϕ_ ∈ For _LPP_ 2 be a formula and { _p_ 1 _, . . . , pn_ } be the set of all primitive propositions that appear in _ϕ_ . An _atom a_ of _ϕ_ is a conjunction ± _p_ 1 ∧ _. . ._ ∧± _pn_ , where ± _pi_ is either _pi_ , or ¬ _pi_ , i.e., an atom contains, for every _pi_ , either _pi_ itself or its negation. The set of all atoms of _ϕ_ is denoted by Atoms _(ϕ)_ . Note that 

- |Atoms _(ϕ)_ | = 2 _[n]_ ≤ 2[len] _[(ϕ)]_ . 

- Different atoms are mutually exclusive, i.e., for _a_ , _b_ ∈ Atoms _(ϕ)_ , if _a_ and _b_ are different, then |= ¬ _(a_ ∧ _b)_ . 

- Every classical propositional formula _α_ ∈ For _C_ is equivalent to its complete disjunctive normal form CDNF _(α)_ , i.e., to a disjunction of some atoms from Atoms _(α)_ . 

When we analyze a classical propositional formula _α_ ∈ For _C_ in a world _w_ of a model **M** = ⟨ _W, H, μ, v_ ⟩, _w_ is completely specified by an atom _aw_ ∈ Atoms _(α)_ which contains all _pi_ ’s from _α_ such that _w_ |= _pi_ , and all ¬ _pj_ ’s such that _w_ ̸|= _pj_ . Then, _w_ |= _α_ iff _aw_ ∈ CDNF _(α)_ . In other words: 

- [ _α_ ] = ∪ _a_ ∈CDNF _(α)_ [ _a_ ], 

- if _a_ , _b_ ∈ Atoms _(α)_ are different, then [ _a_ ] ∩[ _b_ ] = ∅, and 

- _μ(_ [ _α_ ] _)_ =[�] _a_ ∈CDNF _(α)[μ(]_[[] _[a]_[]] _[)]_[.] 

3 LPP2, a Propositional Probability Logic Without Iterations … 

82 

Later in this text we will describe probability models by specifying probabilities of the sets of the form [ _a_ ], where _a_ is an atom, with the condition that the sum of those probabilities is 1. 

## **3.2 Complete Axiomatization** 

The set of all _LPP_ 2 _,_ Meas-valid formulas can be characterized by the following set of axiom schemata: 

1. all For _C_ -substitutional instances and all For _P_ -substitutional instances of the classical propositional tautologies 

2. _P_ ≥0 _α_ 

3. _P_ ≤ _rα_ → _P<sα_ , _s > r_ 

4. _P<sα_ → _P_ ≤ _sα_ 

5. _(P_ ≥ _rα_ ∧ _P_ ≥ _sβ_ ∧ _P_ ≥1 _(_ ¬ _(α_ ∧ _β)))_ → _P_ ≥min _(_ 1 _,r_ + _s)(α_ ∨ _β)_ 

6. _(P_ ≤ _rα_ ∧ _P<sβ)_ → _P<r_ + _s(α_ ∨ _β)_ , _r_ + _s_ ≤ 1 

and inference rules: 

1. From _ϕ_ and _ϕ_ → _ψ_ infer _ψ_ . 

2. From _α_ infer _P_ ≥1 _α_ . 

3. From _A_ → _P_ ≥ _s_ − 1 _k[α]_[, for every integer] _[ k]_[≥][1] _s_[, and] _[ s][ >]_[ 0, infer] _[ A]_[ →] _[P]_[≥] _[s][α]_[.] 

We denote this axiom system by _AxLPP_ 2 . 

Let us now discuss the above axioms and rules. First note that, by Axiom 1, the classical propositional logic is a sublogic of _LPP_ 2, i.e., all classical propositional tautologies are _LPP_ 2 _,_ Meas-valid. 

The axioms 2–6 concern the probabilistic aspect of _LPP_ 2. Axiom 2 announces that every formula is satisfied by a set of worlds of the measure at least 0. By substituting ¬ _α_ for _α_ in the axiom, the formula _P_ ≥0¬ _α_ is obtained. According to our definition of the operator _P_ ≤1, we have the following instance of Axiom 2: 

2[′] _.P_ ≤1 _α_ (= _P_ ≥1− _s_ ¬ _α_ , for _s_ = 1). It forces that every formula is satisfied by a set of worlds of the measure at most 1, and gives the upper bound for probabilities of formulas in _LPP_ 2 _,_ Meas-models. In a similar way, the axioms 3 and 4 are equivalent to 

3[′] _.P_ ≥ _tα_ → _P>sα_ , _t > s_ 

4[′] _.P>sα_ → _P_ ≥ _sα_ respectively. The axioms 5 and 6 correspond to the additivity of measures. Suppose that _α_ and _β_ are disjoint. By Axiom 5, the lower bound of _μ_ [ _α_ ∨ _β_ ] cannot be lesser than _μ_ [ _α_ ]+ _μ_ [ _β_ ], while by Axiom 6, the upper bound of _μ_ [ _α_ ∨ _β_ ] cannot be greater than _μ_ [ _α_ ] + _μ_ [ _β_ ]. 

Rule 1 is classical Modus Ponens. Rule 2 can be considered as the rule of necessitation in modal logics, but, since iterations of probability operators are not allowed, it can be applied on the classical propositional formulas only. 

3.2 Complete Axiomatization 

83 

**==> picture [353 x 48] intentionally omitted <==**

**Fig. 3.1** Tree-like representations of the inference rules from _AxLPP_ 2 

Rule 3 is the only infinitary inference rule in the system, i.e., it has a countable set of assumptions and one conclusion. It corresponds to the Archimedean axiom for real numbers and intuitively says that if the probability is arbitrary close to _s_ , then it is at least _s_ . An equivalent form of Rule 3 is 1 3[′] _._ From _A_ → _P_ ≤ _s_ + 1 _k[α]_[, for every integer] _[ k]_[≥] 1− _s_[, infer] _[ A]_[ →] _[P]_[≤] _[s][α]_[.] 

The axioms and rules about probability are similar to those given by Keisler and Hoover (see Sect. 2.7.2), but instead of first order probability quantifiers, we use probability operators, so the corresponding proofs are quite different: while in Keisler–Hoover’s approach first order models are considered, our framework relies on Kripke-like modal models. 

Since there is an infinitary inference rule in _AxLPP_ 2 , the classical notion of deduction should be modified accordingly. 

**Definition 3.7** A formula _ϕ_ is _deducible from a set T_ of formulas[1] (denoted by _T_ ⊢ _ϕ_ ) if there is a sequence _ϕ_ 0 _, ϕ_ 1 _, . . . , ϕλ_ +1 ( _λ_ is a finite or countable ordinal[2] ) of For _LPP_ 2 -formulas, such that 

- _ϕλ_ +1 = _ϕ_ , and 

- every _ϕi_ , _i_ ≤ _λ_ +1, is an axiom-instance, or _ϕi_ ∈ _T_ , or _ϕi_ is derived by an inference rule applied on some previous members of the sequence. 

A _proof_ for _ϕ_ from _T_ is the corresponding sequence of formulas. A formula _ϕ_ is a _theorem_ (denoted by ⊢ _ϕ_ ) if it is deducible from the empty set. ■ 

It is easy to see that every _LPP_ 2-proof consists of two parts (one of them may be empty). In the first one only classical formulas are involved, while the second one uses formulas from For _P_ . Two parts are separated by some applications of Rule 2. There is no inverse rule, so we can pass from the classical to the probability level, but we cannot come back. It follows that _LPP_ 2-logic is a conservative extension of the classical propositional logic. 

Definition 3.7 introduces proofs as (possibly countable) linear sequences of formulas. Alternatively, we can represent a proof as a (possibly countable) tree where predecessors of nodes imply by inference rules their successors. Since we have an infinitary rule, some nodes can have countably many predecessors. This is illustrated in the Figs. 3.1 and 5.1. 

> 1 _ϕ_ is a syntactical consequence of _T_ . 

> 2In other words, the length of a proof is an at most countable successor ordinal. 

3 LPP2, a Propositional Probability Logic Without Iterations … 

84 

**Definition 3.8** A set _T_ of formulas is _consistent_ if there are at least a formula from For _C_ , and at least a formula from For _P_ that are not deducible from _T_ , otherwise _T_ is _inconsistent_ . 

A consistent set _T_ of formulas is said to be _maximal consistent_ if the following holds: 

- for every _α_ ∈ For _C_ , if _T_ ⊢ _α_ , then _α_ ∈ _T_ and _P_ ≥1 _α_ ∈ _T_ , and 

- for every _A_ ∈ For _P_ , either _A_ ∈ _T_ or ¬ _A_ ∈ _T_ . 

A set _T_ of formulas is _deductively closed_ if for every _ϕ_ ∈ For _LPP_ 2 , if _T_ ⊢ _ϕ_ , then _ϕ_ ∈ _T_ . ■ 

Alternatively, we can say that _T_ is inconsistent iff _T_ ⊢⊥. Also, note that classical and probability formulas are handled in different ways in Definition 3.8: it is not required that for every classical formula _α_ , either _α_ or ¬ _α_ belongs to a maximal consistent set, as it is done for formulas from For _P_ . 

## **3.3 Non-compactness** 

Let _T_ be the set 

**==> picture [114 x 10] intentionally omitted <==**

for a primitive proposition _p_ . In every finite subset _T_[′] of _T_ , there is the largest _k_ ∈ N such that _P<_ 1 _/kp_ ∈ _T_[′] . It is easy to see that there is an _LPP_ 2 _,_ Meas-model **M** _T_[′] such that _μ_ [ _p_ ] = _k_ +1 1 _[>]_[0, and that all formulas from] _[ T]_[ ′][are satisfied in] **[ M]** _[T]_[ ′][. However,] there is no _LPP_ 2 _,_ Meas-model **M** which satisfies all formulas from _T_ , since for every _c >_ 0, if _μ_ [ _p_ ] = _c_ , there is a _k_ ∈ N, such that[1] _k[<][ c]_[, and] **[ M]**[ ̸|=] _[ P][<]_[1] _[/][k][p]_[. If] _[ μ]_[[] _[p]_[] =][ 0,] then **M** ̸|= ¬ _P_ =0 _p_ . Thus: 

- Although every finite subset of _T_ is _LPP_ 2 _,_ Meas-satisfiable, the set _T_ itself is not 

So, the compactness theorem 

**Theorem 3.1** _A set of formulas is satisfiable iff every finite subset of it is satisfiable. Does not hold for LPP_ 2 _,_ Meas _._ 

If we have a finitary axiomatization, and if compactness holds, the strong completeness is a consequence of the weak completeness. Let us suppose that a set _T_ of formulas is unsatisfiable. By the compactness theorem, there is a finite subset _T_[′] ⊂ _T_ which is also unsatisfiable. Since _T_[′] is finite, by the weak completeness we have that _T_[′] ⊢⊥, which implies _T_ ⊢⊥. Hence, any unsatisfiable set of formulas is inconsistent, or equivalently: every consistent set of formulas is satisfiable. To conclude 

- Starting with a finitary axiom system, we cannot hope for the strong completeness theorem for _LPP_ 2 _,_ Meas. 

85 

3.3 Non-compactness 

It means that for every finitary, weakly complete, axiomatization there are consistent _LPP_ 2 _,_ Meas-unsatisfiable sets of formulas. If we carefully examine the above introduced set _T_ = {¬ _P_ =0 _p_ } ∪{ _P<_ 1 _/np_ : _n_ ∈ N} which illustrated non-compactness, we can notice 

- No finitary proof (in the context _LPP_ 2 _,_ Meas) can prove inconsistency of _T_ , since only finite number of members of _T_ can be used in such a proof, while every finite subset of _T_ 

- The set _T_ is satisfiable if infinitesimals belong to the range of probability functions. Let _ε_ be a positive infinitesimal, and let _μ_ [ _p_ ] = _ε_ in a model **M** . Then, it is easy to verify that **M** |= _T_ . 

- The set _T_ is unsatisfiable if the range of probability functions is a finite set of the form {0 _,_[1] _k[,]_[2] _k[, . . . ,][k]_[−] _k_[1] _[,]_[ 1][}][, but in that case it is possible to give a finitary strongly] complete axiomatization such that _T_ is inconsistent. 

While logics with finite ranges and with non-standard valued probabilities will be discussed later in Chap. 5, in this chapter we will address the first issue, where Rule 3 guarantees that _T_ is inconsistent: 

1. _T_ ⊢¬ _P_ =0 _p_ , since ¬ _P_ =0 _p_ ∈ _T_ 

2. _T_ ⊢ _P<_ 1 _/np_ , since _P<_ 1 _/np_ ∈ _T_ , for every _n_ ∈ N 

3. _T_ ⊢ _P_ ≤1 _/np_ , by Axiom 4 and Modus Ponens, for every _n_ ∈ N 

4. _T_ ⊢ _P_ ≤0 _p_ , by Rule 3 from (3) 

5. _T_ ⊢ _P_ =0 _p_ , by Axiom 2 and definition of _P_ =0 

6. _T_ ⊢⊥ from (1) and (5). 

In this way Rule 3 eliminates non-Archimedean-valued probability functions. 

The reader can observe that the range of probability functions in _LPP_ 2 _,_ Meas, the unit interval [0 _,_ 1] of reals, is a unique, concrete set. Usually, when we have to characterize such a concrete set, we can expect troubles. In terminology of model theory, [0 _,_ 1] is not saturated with respect to the considered logical language, i.e., we can define in [0 _,_ 1] a non-isolated type.[3] To achieve strong completeness, such a non-isolated type should be omitted, i.e., we have to provide logical instruments which allow us to prove inconsistency of non-isolated types. In the logic _LPP_ 2 that aim is achieved by Rule 3. However, the similar situation appears in other cases, too. In next chapters we will consider other ranges of probability functions: for example [0 _,_ 1]Q, the unit intervals of Q _(ε)_ or some other countable sets, etc. In those cases, other rules will be given instead of Rule 3 to overcome the problem. To summarize, we will consider ranges of probability functions that are 

- uncountable, with everywhere dense subsets (e.g., [0 _,_ 1] and [0 _,_ 1]Q), in which case rules similar to Rule 3 are used to prove inconsistency of non-Archimedean[4] types, 

> 3A set of formulas, a theory, which is finitely satisfiable, but not realized (satisfiable). 

> 4Which in the case of _LPP_ 2 coincides with non-isolated types. 

86 

LPP2, a Propositional Probability Logic Without Iterations … 

3 

- countable (e.g., [0 _,_ 1]Q or the [0 _,_ 1]Q _(ε)_ ), in which cases we represent the ranges in syntax, i.e., for every element _s_ from a range, _P_ = _s_ is a probability operator, and formulate infinitary rules of the form: if _A_ → _P_ ̸= _sα_ , for every _s_ in the range, then infer _A_ →⊥, that guarantee that probabilities of formulas are in the specified range, and 

- finite, in which cases we provide infinitary strongly complete axiomatizations. 

As we stated in the introduction, we will try to limit the use of infinitary means. While proofs can be infinite, we keep them countable. In our approach infinitary formulas are not necessary to obtain completeness, for example infinite conjunctions are represented by sets of formulas. Wherever appropriate, we use recursive object languages and finite formulas, so that decidability could be achieved. 

Finally, we note that compactness is obviously related to classes of models that can be connected via completeness to axiom systems. Is possible that a system axiomatizes valid formulas in two distinct classes of models, and that for one of those classes compactness holds, while it fails for the second class. So it is not impossible that, for an axiom system strong completeness for the former class is proved, while only weak completeness can be shown for the latter. 

## **3.4 Soundness and Completeness** 

## _**3.4.1 Soundness**_ 

Soundness of our system follows from the soundness of classical propositional logic, as well as from the properties of probabilistic measures, so we give only a sketch of a straightforward but tedious proof. 

**Theorem 3.2** (Soundness) _The axiom system AxLPP_ 2 _is sound with respect to the class of LPP_ 2 _,_ Meas _-models._ 

_Proof_ We can show that every instance of axiom schemata holds in every model, while the inference rules preserve the validity. For example, let us consider Axiom 5. Suppose that _P_ ≥ _rα_ , _P_ ≥ _sβ_ , and _P_ ≥1¬ _(α_ ∨ _β)_ hold in a model **M** = ⟨ _W, H, μ, v_ ⟩. It means that _μ(_ [ _α_ ] _)_ ≥ _r_ , _μ(_ [ _β_ ] _)_ ≥ _s_ , and that [ _α_ ] and [ _β_ ] are disjoint sets. By the definition of finitely additive measures, the measure of [ _α_ ] ∪[ _β_ ] (which is [ _α_ ∨ _β_ ]) is _μ(_ [ _α_ ] _)_ + _μ(_ [ _β_ ] _)_ . Hence, **M** |= _P_ ≥min _(_ 1 _,r_ + _s)(α_ ∨ _β)_ , and Axiom 5 holds in _M_ . The other axioms can be proved to be valid in a similar way. 

Rule 1 is validity-preserving for the same reason as in classical logic. Consider Rule 2 and suppose that a formula _α_ ∈ For _C_ is valid. Then, for every model **M** = ⟨ _W, H, μ, v_ ⟩, [ _α_ ] = _W_ , and _μ(_ [ _α_ ] _)_ = 1. Hence, _P_ ≥1 _α_ is valid too. Rule 3 preserves validity because of the properties of the set of real numbers. ■ 

3.4 Soundness and Completeness 

87 

## _**3.4.2 Completeness**_ 

In the proof of the completeness theorem we adapt the Henkin style procedure and the strategy developed for proving completeness for modal logics. So, the proof consists of the following main steps: 

- We start with a form of Deduction theorem (Theorem 3.3) and some other auxiliary statements (the Lemmas 3.1, 3.2 and 3.3). 

- Then, we prove Lindenbaum’s theorem, i.e., we show how to extend a consistent set _T_ of formulas to a maximal consistent set _T_[∗] (Theorem 3.4). 

- Finally, the canonical model **M** _T_ is constructed using the set _T_[∗] (Theorem 3.5) such that **M** _T_ |= _ϕ_ iff _ϕ_ ∈ _T_[∗] (Theorem 3.6). 

The next formulation of Deduction theorem takes into account that the formal language is restricted so that iterations of probability operators are not allowed. 

**Theorem 3.3** (Deduction theorem) _If T is a set of formulas and ϕ, ψ_ ∈ For _C or ϕ, ψ_ ∈ For _P, then_ 

**==> picture [117 x 10] intentionally omitted <==**

_Proof_ The implication from right to left can prove exactly in the same way as in the classical propositional case. For the other direction we use the transfinite induction on the length of the proof of _ψ_ from _T_ ∪{ _ϕ_ }. The cases when either ⊢ _ψ_ or _ϕ_ = _ψ_ or _ψ_ is obtained by application of Modus Ponens (Rule 1) are standard. 

Thus, let us consider the case where _ψ_ = _P_ ≥1 _α_ is obtained from _T_ ∪{ _ϕ_ } by an application of Rule 2, and _ϕ_ ∈ For _P_ . In that case 

_T , ϕ_ ⊢ _α T , ϕ_ ⊢ _P_ ≥1 _α_ by Rule 2. 

However, since _α_ ∈ For _C_ , and _ϕ_ ∈ For _P_ , _ϕ_ does not affect the proof of _α_ from _T_ ∪{ _ϕ_ }, and we have 

_T_ ⊢ _α_ 

_T_ ⊢ _P_ ≥1 _α_ by Rule 2 

_T_ ⊢ _P_ ≥1 _α_ → _(ϕ_ → _P_ ≥1 _α) T_ ⊢ _ϕ_ → _P_ ≥1 _α_ by Rule 1. 

Next, let us consider the case where _ψ_ = _A_ → _P_ ≥ _sα_ is obtained from _T_ ∪{ _ϕ_ } by an application of Rule 3, and _ϕ_ ∈ For _P_ . Then 

1. _T , ϕ_ ⊢ _A_ → _P_ ≥ _s_ − 1 _k[α]_[, for every integer] _[ k]_[≥][1] _s_ 

2. _T_ ⊢ _ϕ_ → _(A_ → _P_ ≥ _s_ − 1 _k[α)]_[, for] _[ k]_[≥][1] _s_[, by the induction hypothesis] 

3. _T_ ⊢ _(ϕ_ ∧ _A)_ → _P_ ≥ _s_ − 1 _k[α]_[, for] _[ k]_[≥][1] _s_ 

4. _T_ ⊢ _(ϕ_ ∧ _A)_ → _P_ ≥ _sα_ , from (3) by Rule 3 

5. _T_ ⊢ _ϕ_ → _ψ_ . 

■ 

3 LPP2, a Propositional Probability Logic Without Iterations … 

88 

The next statement Lemma 3.1(1)) is a generalization of the well known modal axiom _K_ : □ _(α_ → _β)_ → _(_ □ _α_ → □ _β)_ . 

## **Lemma 3.1** 

_1._ ⊢ _P_ ≥1 _(α_ → _β)_ → _(P_ ≥ _sα_ → _P_ ≥ _sβ),_ 

_2. if_ ⊢ _α_ ↔ _β, then_ ⊢ _P_ ≥ _sα_ ↔ _P_ ≥ _sβ,_ 

_3._ ⊢ _P_ ≥ _sα_ → _P_ ≥ _rα, for s_ ≥ _r,_ 

_4._ ⊢ _P_ ≤ _rα_ → _P_ ≤ _sα, s_ ≥ _r._ 

_Proof_ (1) First note that using Rule 2, from ⊢¬ _α_ ∨¬⊥, we obtain 

**==> picture [203 x 10] intentionally omitted <==**

and similarly, from ⊢ _(_ ¬ _α_ ∧¬⊥ _)_ ∨¬¬ _α_ we have 

**==> picture [223 x 10] intentionally omitted <==**

By Axiom 5, we have ⊢ _(P_ ≥ _sα_ ∧ _P_ ≥0⊥∧ _P_ ≥1 _(_ ¬ _α_ ∨¬⊥ _))_ → _P_ ≥ _s(α_ ∨⊥ _)_ . Since ⊢ _P_ ≥0⊥ by Axiom 2, from (3.1) it follows that: 

**==> picture [214 x 10] intentionally omitted <==**

The expression _P_ ≥ _s(α_ ∨⊥ _)_ denotes _P_ ≥ _s_ ¬ _(_ ¬ _α_ ∧¬⊥ _)_ , _P_ ≥1− _(_ 1− _s)_ ¬ _(_ ¬ _α_ ∧¬⊥ _)_ , and _P_ ≤1− _s(_ ¬ _α_ ∧¬⊥ _)_ . Similarly, ¬ _P_ ≥ _s_ ¬¬ _α_ denotes _P<s_ ¬¬ _α_ . By Axiom 6, we have 

**==> picture [303 x 11] intentionally omitted <==**

Since _P_ ≥1 _((_ ¬ _α_ ∧¬⊥ _)_ ∨¬¬ _α)_ denotes ¬ _P<_ 1 _((_ ¬ _α_ ∧¬⊥ _)_ ∨¬¬ _α)_ , from (3.2) we obtain that 

**==> picture [308 x 21] intentionally omitted <==**

It follows that ⊢ _P_ ≤1− _s(_ ¬ _α_ ∧¬⊥ _)_ →¬ _P<s_ ¬¬ _α_ , i.e., 

**==> picture [221 x 10] intentionally omitted <==**

From (3.3) and (3.6) we obtain 

**==> picture [208 x 10] intentionally omitted <==**

The negation of the formula _P_ ≥1 _(α_ → _β)_ → _(P_ ≥ _sα_ → _P_ ≥ _sβ)_ is equivalent to 

**==> picture [228 x 11] intentionally omitted <==**

3.4 Soundness and Completeness 

89 

Since ⊢ _P_ ≥ _sα_ → _P_ ≥ _s_ ¬¬ _α_ , this formula implies 

**==> picture [233 x 11] intentionally omitted <==**

which can be rewritten as 

**==> picture [236 x 10] intentionally omitted <==**

Finally, from 

Axiom 6, _P_ ≤1− _s_ ¬ _α_ ∧ _P<sβ_ → _P<_ 1 _(_ ¬ _α_ ∨ _β)_ , and _P<_ 1 _α_ = ¬ _P_ ≥1 _α_ , 

we have 

**==> picture [325 x 10] intentionally omitted <==**

a contradiction. It follows that 

**==> picture [239 x 10] intentionally omitted <==**

- (2) It is an easy consequence of Lemma 3.1(1). 

- (3) This formula expresses monotonicity of probabilities. From 

Axiom 3’ _P_ ≥ _sα_ → _P>rα_ , _s > r_ , and Axiom 4’ _P>rα_ → _P_ ≥ _rα_ , 

we obtain ⊢ _P_ ≥ _sα_ → _P_ ≥ _rα_ for _s > r_ . If _s_ = _r_ , the formula is trivially a theorem of the form ⊢ _ϕ_ → _ϕ_ . 

(4) Similarly as (3). ■ 

**Lemma 3.2** _Let T be a consistent set of formulas._ 

_1. For any formula A_ ∈ For _P, either T_ ∪{ _A_ } _is consistent or T_ ∪{¬ _A_ } _is consistent._ 

_2. is consistent.If_ ¬ _(α_ → _P_ ≥ _sβ)_ ∈ _T, then there is some n >_[1] _s[such that T]_[∪{] _[α]_[→¬] _[P]_[≥] _[s]_[−] _n_[1] _[β]_[}] 

_Proof_ (1) The proof is standard: if _T_ ∪{ _A_ } ⊢⊥, and _T_ ∪{¬ _A_ } ⊢⊥, by Deduction Theorem we have _T_ ⊢⊥. 

(2) Suppose that for every _n >_[1] 

**==> picture [4 x 4] intentionally omitted <==**

**==> picture [97 x 13] intentionally omitted <==**

By Deduction Theorem, and manipulation at the propositional level, we have 

**==> picture [77 x 12] intentionally omitted <==**

3 LPP2, a Propositional Probability Logic Without Iterations … 

90 

for every _n >_[1] _s_[. By application of Rule 3 we obtain] 

**==> picture [67 x 11] intentionally omitted <==**

a contradiction with the fact that ¬ _(α_ → _P_ ≥ _sβ)_ ∈ _T_ . ■ 

**Lemma 3.3** _Let T be a maximal consistent set of formulas. Then,_ 

_1. for any formula A_ ∈ For _P, exactly one member of_ { _A,_ ¬ _A_ } _is in T,_ 

_2. for all formulas A, B_ ∈ For _P, A_ ∨ _B_ ∈ _T iff A_ ∈ _T or B_ ∈ _T,_ 

_3. for all formulas ϕ, ψ, where either ϕ, ψ_ ∈ For _C or ϕ, ψ_ ∈ For _P, ϕ_ ∧ _ψ_ ∈ _T iff_ { _ϕ, ψ_ } ⊂ _T,_ 

_4. for every ϕ_ ∈ For _LPP_ 2 _, if T_ ⊢ _ϕ, then ϕ_ ∈ _T,_ 

_5. for all formulas ϕ, ψ, where either ϕ, ψ_ ∈ For _C or ϕ, ψ_ ∈ For _P, if_ { _ϕ, ϕ_ → _ψ_ } ⊂ _T, then ψ_ ∈ _T_ 

_6. for all formulas ϕ, ψ, where either ϕ, ψ_ ∈ For _C or ϕ, ψ_ ∈ For _P, if ϕ_ ∈ _T and_ ⊢ _ϕ_ → _ψ, then ψ_ ∈ _T,_ 

_7. for any formula α, if t_ = sup _s_ { _P_ ≥ _sα_ ∈ _T_ } _, and t_ ∈ Q _, then P_ ≥ _tα_ ∈ _T._ 

_Proof_ Proofs (1)–(6) are standard. 

(7) Let _t_ = sup _s_ { _P_ ≥ _sα_ ∈ _T_ } ∈ Q. By the monotonicity of the measure (Lemma 3.1(3)), for every _s_ ∈ Q, _s < t_ , _T_ ⊢ _P_ ≥ _sα_ . Using Rule 3 we have _T_ ⊢ _P_ ≥ _tα_ . Since _T_ is a maximal consistent set, it follows from Lemma 3.3(4) that _P_ ≥ _tα_ ∈ _T_ . ■ 

**Theorem 3.4** (Lindenbaum’s theorem) _Every consistent set of formulas can be extended to a maximal consistent set._ 

_Proof_ Let _T_ be a consistent set, _CnC(T )_ the set of all classical formulas that are consequences of _T_ , and _A_ 0, _A_ 1, …an enumeration of all formulas from For _P_ . We define a sequence of sets _Ti_ , _i_ = 0, 1, 2, …such that 

1. _T_ 0 = _T_ ∪ _CnC(T )_ ∪{ _P_ ≥1 _α_ : _α_ ∈ _CnC(T )_ } 

2. for every _i_ ≥ 0, 

   - a. if _Ti_ ∪{ _Ai_ } is consistent, then _Ti_ +1 = _Ti_ ∪{ _Ai_ }, otherwise 

   - b. ifsome positive _Ai_ is of the form _n_ ∈ N _β_ , so that→ _P_ ≥ _s Tγ_ , then _i_ +1 is consistent, otherwise _Ti_ +1 = _Ti_ ∪{¬ _Ai, β_ →¬ _P_ ≥ _s_ − _n_ 1 _[γ]_[ }][, for] 

   - c. _Ti_ +1 = _Ti_ ∪{¬ _Ai_ }. 

3. _T_ = ∪[∞] _i_ =0 _[T][i]_[.] 

The set _T_ 0 is consistent since it is contains consequences of an consistent set, and similarly for the other members of the family of sets, by Lemma 3.3 each _Ti_ , _i >_ 0, is consistent. 

It remains to show that _T_ is maximal and consistent. The steps 1 and 2 of the above construction fulfill all requirements from Definition 3.8 which guarantees that _T_ is maximal. We continue by showing that _T_ is a deductively closed set which does not contain all formulas, and, as a consequence, that _T_ is consistent. 

3.4 Soundness and Completeness 

91 

First of all, _T_ does not contain all formulas. If _α_ ∈ For _C_ , by the construction of _T_ 0, _α_ and ¬ _α_ cannot be simultaneously in _T_ 0. For a formula _A_ ∈ For _P_ the set _T_ does not contain both _A_ = _Ai_ and ¬ _A_ = _Aj_ , because _T_ max _(i,j)_ +1 is consistent. 

I remains to show that _T_ is deductively closed. If a formula _α_ ∈ For _C_ and _T_ ⊢ _α_ , then by the construction of _T_ 0, _α_ ∈ _T_ and _P_ ≥1 _α_ ∈ _T_ . 

Let _A_ ∈ For _P_ . It can be proved by the induction on the length of the inference that if _T_ ⊢ _A_ , then _A_ ∈ _T_ . Note that if _A_ = _Aj_ and _Ti_ ⊢ _A_ , it must be _A_ ∈ _T_ because _T_ max _(i,j)_ +1 is consistent. 

Suppose that the sequence _ϕ_ 1, _ϕ_ 2 _, . . . , A_ forms the proof of _A_ from _T_ . If the sequence is finite, there must be a set _Ti_ such that _Ti_ ⊢ _A_ , and _A_ ∈ _T_ . 

Thus, suppose that the sequence is countably infinite. We can show that for every _i_ , if _ϕi_ is obtained by application of an inference rule, and all premisses belong to _T_ , then it must be _ϕi_ ∈ _T_ . If the rule is a finitary one, then there must be a set _Tj_ which contains all premisses and _Tj_ ⊢ _ϕi_ . Reasoning as above, we conclude _ϕi_ ∈ _T_ . Next, we consider the only infinitary rule 3. Let _ϕi_ = _B_ → _P_ ≥ _sα_ be obtained from the set of premisses { _ϕi[k]_[=] _[ B]_[ →] _[P]_[≥] _[s] k[γ]_[:] _[ s][k]_[∈][Q][}][. By the induction hypothesis,] _[ ϕ] i[k]_[∈] _[T]_[for] every _k_ . If _ϕi_ ∈ _/ T_ , by the step 2b of the construction, there are some _l_ and _j_ such that ¬ _(B_ → _P_ ≥ _sα), B_ →¬ _P_ ≥ _s_ − 1 _l[γ]_[∈] _[T][j]_[. It means that for some] _[ j]_[′][≥] _[j]_ 

- _B_ ∧¬ _P_ ≥ _sα_ ∈ _Tj_[′] , 

- _B_ ∈ _Tj_[′] , 

**==> picture [109 x 12] intentionally omitted <==**

which is in contradiction with consistency of _Tj_[′] . Hence, _ϕi_ ∈ _T_ which finally means that _T_ is deductively closed. ■ 

The set _T_ is used to define a tuple **M** _T_ = ⟨ _W, H, μ, v_ ⟩, where 

- _W_ = { _w_ |= _CnC(T )_ } contains all classical propositional interpretations that satisfy the set _CnC(T )_ of all classical consequences of the set _T_ , 

- [ _α_ ] = { _w_ ∈ _W_ : _w_ |= _α_ } and _H_ = {[ _α_ ] : _α_ ∈ For _C_ }, 

- _μ_ : _H_ →[0 _,_ 1] such that _μ(_ [ _α_ ] _)_ = sup _s_ { _P_ ≥ _sα_ ∈ _T_ }, and 

- for every world _w_ and every primitive proposition _p_ ∈ _φ_ , _v(w, p)_ = _true_ iff _w_ |= _p_ . 

The next theorem states that **M** _T_ is an _LPP_ 2 _,_ Meas-model, called the canonical model of _T_ . 

**Theorem 3.5** _Let_ **M** _T_ = ⟨ _W, H, μ, v_ ⟩ _be defined as above and α, β_ ∈ For _C. Then, the following hold_ 

_1. H is an algebra of subsets of W,_ 

_2. If_ [ _α_ ] = [ _β_ ] _, then μ(_ [ _α_ ] _)_ = _μ(_ [ _β_ ] _),_ 

_3. μ(_ [ _α_ ] _)_ ≥ 0 _._ 

_4. μ(W )_ = 1 _and μ(_ ∅ _)_ = 0 _._ 

_5. μ(_ [ _α_ ] _)_ = 1 − _μ(_ [¬ _α_ ] _)._ 

_6. μ(_ [ _α_ ] ∪[ _β_ ] _)_ = _μ(_ [ _α_ ] _)_ + _μ(_ [ _β_ ] _), for all disjoint_ [ _α_ ] _and_ [ _β_ ] _._ 

3 LPP2, a Propositional Probability Logic Without Iterations … 

92 

_Proof_ (1) Let _α_ , _α_ 1, _α_ 2 _, . . . αn_ be formulas from For _C_ . It is not hard to see that the following hold: 

- _W_ = [ _α_ ∨¬ _α_ ], and _W_ ∈ _H_ , 

- if [ _α_ ] ∈ _H_ , then its complement [¬ _α_ ] belongs to _H_ , and 

- if [ _α_ 1] _, . . . ,_ [ _αn_ ] ∈ _H_ , then the union [ _α_ 1] ∪ _. . ._ ∪[ _αn_ ] ∈ _H_ because [ _α_ 1] ∪ _. . ._ ∪ [ _αn_ ] = [ _α_ 1 ∨ _. . ._ ∨ _αn_ ]. 

Thus, _H_ is an algebra of subsets of _W_ . 

(2)Itisenoughtoprovethat [ _α_ ] ⊂[ _β_ ] implies _μ(_ [ _α_ ] _)_ ≤ _μ(_ [ _β_ ] _)_ .Bythecompleteness of the propositional logic, [ _α_ ] ⊂[ _β_ ] means that _α_ → _β_ ∈ _CnC(T )_ and _P_ ≥1 _(α_ → _β)_ ∈ _T_ . By Lemma 3.1(1) we have that for every _s_ ∈ Q, _P_ ≥ _sα_ → _P_ ≥ _sβ_ ∈ _T_ . Thus, _μ(_ [ _α_ ] _)_ ≤ _μ(_ [ _β_ ] _)_ . 

- (3) Since _P_ ≥0 _α_ is an axiom, _μ(_ [ _α_ ] _)_ ≥ 0. 

- (4) Since _p_ ∨¬ _p_ ∈ _CnC(T )_ and _P_ ≥1 _(p_ ∨¬ _p)_ ∈ _T_ for every _p_ ∈ _φ_ , we have _W_ = [ _p_ ∨¬ _p_ ] and _μ(W )_ = 1. 

On the other hand, obviously, _μ(_ ∅ _)_ ≥ 0. Since _P_ ≥1 _(p_ ∨¬ _p)_ = _P_ ≥1−0 _(p_ ∨¬ _p)_ = 

_P_ ≤0¬ _(p_ ∨¬ _p)_ = _P_ ≤0 _(p_ ∧¬ _p)_ = ¬ _P>_ 0 _(p_ ∧¬ _p)_ , by Axiom 3’, sup _s_ { _P_ ≥ _s(p_ ∧¬ _p)_ ∈ _T_ } = 0, and _μ(_ ∅ _)_ = 0. 

(5) Let _r_ = _μ(_ [ _α_ ] _)_ = sup _s_ { _P_ ≥ _sα_ ∈ _T_ }. Suppose that _r_ = 1. By Lemma 3.3(7), 

_P_ ≥1 _α)_ ∈ _T_ . Thus, ¬ _P>_ 0¬ _α(_ = _P_ ≤0¬ _α_ = _P_ ≥1 _α)_ belongs to _T_ . If for some _s >_ 0, _P_ ≥ _s_ ¬ _α_ ∈ _T_ , by Axiom 3’ it must be _P>_ 0¬ _α_ ∈ _w_ , a contradiction. It follows that _μ(_ [¬ _α_ ] _)_ = 1. 

Next, suppose that _r <_ 1. Then, for every rational number _r_[′] ∈ _(r,_ 1], ¬ _P_ ≥ _r_[′] _α_ = _P<r_[′] _α_ , and _P<r_[′] _α_ ∈ _T_ . By Axiom 4, _P_ ≤ _r_[′] _α_ and _P_ ≥1− _r_[′] ¬ _α_ belong to _T_ . On the other hand, if there is a rational number _r_[′′] ∈[0 _, r)_ such that _P_ ≥1− _r_[′′] ¬ _α_ ∈ _T_ , then ¬ _P>r_[′′] _α_ ∈ _T_ , a contradiction. 

Hence, sup _s_ { _P_ ≥ _s(_ ¬ _α)_ ∈ _T_ } = 1−sup _s_ { _P_ ≥ _sα_ ∈ _T_ }, i.e., _μ(_ [ _α_ ] _)_ = 1− _μ(_ [¬ _α_ ] _)_ . (6) Let [ _α_ ] ∩[ _β_ ] = ∅, _μ(_ [ _α_ ] _)_ = _r_ and _μ(_ [ _β_ ] _)_ = _s_ . Since [ _β_ ] ⊂[¬ _α_ ], by the above steps (2) and (5), we have _r_ + _s_ ≤ _r_ + _(_ 1 − _r)_ = 1. 

Suppose that _r >_ 0, and _s >_ 0. By the well known properties of the supremum, for every rational number _r_[′] ∈[0 _, r)_ , and every rational number _s_[′] ∈[0 _, s)_ , we have _P_ ≥ _r_[′] _α_ , _P_ ≥ _s_[′] _β_ ∈ _T_ . It follows by the axiom 5 that _P_ ≥ _r_[′] + _s_[′] _(α_ ∨ _β)_ ∈ _T_ . Hence, _r_ + _s_ ≤ _t_ 0 = sup _t_ { _P_ ≥ _t(α_ ∨ _β)_ ∈ _T_ }. 

If _r_ + _s_ = 1, then the statement trivially holds. 

Suppose _r_ + _s <_ 1. If _r_ + _s < t_ 0, then for every rational number _t_[′] ∈ _(r_ + _s, t_ 0 _)_ we have _P_ ≥ _t_[′] _(α_ ∨ _β)_ ∈ _T_ . We can choose rational numbers _r_[′′] _> r_ and _s_[′′] _> s_ such that 

- ¬ _P_ ≥ _r_[′′] _α_ , _P<r_[′′] _α_ ∈ _T_ , 

- ¬ _P_ ≥ _s_[′′] _β_ , _P<s_[′′] _(β)_ ∈ _T_ and 

- _r_[′′] + _s_[′′] = _t_[′] ≤ 1. 

3.4 Soundness and Completeness 

93 

By Axiom 4, _P_ ≤ _r_[′′] _α_ ∈ _T_ . Using Axiom 6 we have 

- _P<r_[′′] + _s_[′′] _(α_ ∨ _β)_ ∈ _T_ , 

- ¬ _P_ ≥ _r_[′′] + _s_[′′] _(α_ ∨ _β)_ ∈ _T_ and 

- ¬ _P_ ≥ _t_[′] _(α_ ∨ _β)_ ∈ _T_ , 

a contradiction. Hence, _r_ + _s_ = _t_ 0 and _μ(_ [ _α_ ] ∪[ _β_ ] _)_ = _μ(_ [ _α_ ] _)_ + _μ(_ [ _β_ ] _)_ . 

Finally suppose that _r_ = 0 or _s_ = 0. Then we can reason as above, with the only exception that _r_[′] = 0 or _s_[′] = 0. ■ 

Finally, we can summarize the previous statements to prove the strong completeness for _LPP_ 2 _,_ Meas. 

**Theorem 3.6** (Strong completeness theorem for _LPP_ 2 _,_ Meas) _A set T of formulas is AxLPP_ 2 _-consistent iff it is LPP_ 2 _,_ Meas _-satisfiable._ 

_Proof_ The (⇐)-direction follows from the soundness of the above axiomatic system. In order to prove the (⇒)-direction we can construct **M** _T_ , the _LPP_ 2 _,_ Meas-canonical model of _T_ , and show that for every _ϕ_ ∈ For _LPP_ 2 , **M** _T_ |= _ϕ_ iff _ϕ_ ∈ _T_ . 

To begin the induction, let _ϕ_ = _α_ ∈ For _C_ . If _α_ ∈ _CnC(T )_ , then by the definition of **M** _T_ , **M** _T_ |= _α_ . Conversely, if **M** _T_ |= _α_ , by the completeness of classical propositional logic, _α_ ∈ _CnC(T )_ . 

Next, let _ϕ_ = _P_ ≥ _sα_ . If _P_ ≥ _sα_ ∈ _T_ , then sup _r_ { _P_ ≥ _r(α)_ ∈ _T_ } = _μ(_ [ _α_ ] _)_ ≥ _s_ , and **M** _T_ |= _P_ ≥ _sα_ . For the other direction, suppose that **M** _T_ |= _P_ ≥ _sα_ , i.e., that sup _r_ { _P_ ≥ _r(α)_ ∈ _T_ } ≥ _s_ . If _μ(_ [ _α_ ] _) > s_ , then, by the well known property of supremum and monotonicity of _μ_ , _P_ ≥ _sα_ ∈ _T_ . If _μ(_ [ _α_ ] _)_ = _s_ , then by Lemma 3.3(7), _P_ ≥ _sα_ ∈ _T_ . 

Let _ϕ_ = ¬ _A_ ∈ For _P_ .Then **M** _T_ |= ¬ _A_ iff **M** _T_ ̸|= _A_ iff _A_ ∈ _/ T_ iff(byLemma 3.3(1)) ¬ _A_ ∈ _T_ . 

Finally, let _ϕ_ = _A_ ∧ _B_ ∈ For _P_ . **M** _T_ |= _A_ ∧ _B_ iff **M** _T_ |= _A_ and **M** _T_ |= _B_ iff _A_ , _B_ ∈ _T_ iff (by Lemma 3.3(3)) _A_ ∧ _B_ ∈ _T_ . ■ 

Using the notion of consequences, the same can be formulated as 

**Theorem 3.7** _Let T be a set of formulas, and ϕ a formula. Then:_ 

**==> picture [83 x 10] intentionally omitted <==**

_Proof_ (⇐) Let _T_ |= _ϕ_ . It means that _T_ ∪{ _ϕ_ } is not satisfiable. By Theorem 3.6, _T_ ∪{¬ _ϕ_ } is inconsistent, i.e., _T_ ∪{¬ _ϕ_ } ⊢⊥. By Deduction theorem, _T_ ⊢¬ _ϕ_ →⊥. Thus, _T_ ⊢ _ϕ_ . 

(⇒) Let _T_ ⊢ _ϕ_ . We use the induction on the length of the proof of _ϕ_ from _T_ . If _ϕ_ is an axiom or belongs to _T_ , the statement trivially holds. So, let _ϕ_ is obtained by an application of a inference rule. 

3 LPP2, a Propositional Probability Logic Without Iterations … 

94 

In the cases of Modus Ponens (Rule 1) it means that we have 

_T_ ⊢ _ψ_ → _ϕ_ 

_T_ ⊢ _ψ_ 

_T_ ⊢ _ϕ_ (by Rule 1), 

and that by the induction hypothesis 

- _T_ |= _ψ_ → _ϕ_ , and 

- _T_ |= _ψ_ . 

Then, by classical reasoning we obtain that _T_ |= _ϕ_ . 

   - If _ϕ_ is obtained by an application of Rule 3, we have 

- _T_ |= _β_ → _P_ ≥ _s_ −1 _/kα_ , for every _k_ ≥[1] 

_s_[.] 

By the properties of real-valued probability functions, it follows that _T_ |= _P_ ≥ _sα_ . 

Finally, let _ϕ_ is obtained by an application of Rule 2. It means that _ϕ_ = _P_ ≥1 _α_ , and that _T_ |= _α_ . Thus, for every **M** which is a model of _T_ it is also **M** |= _α_ , and in every world _w_ from **M** , _w_ |= _α_ . Furthermore, **M** |= _P_ ≥1 _α_ , i.e., **M** |= _ϕ_ . ■ 

## _**3.4.3 The Role of the Infinitary Rule**_ 

Let us note a few things that could help in understanding Rule 3. The infinitary rule 

• From _A_ → _P_ ≥ _s_ − 1 _k[α]_[, for every integer] _[ k]_[≥][1] _s_[, and] _[ s][ >]_[ 0 infer] _[ A]_[ →] _[P]_[≥] _[s][α]_ 

has the role to ensure that some infinitary sets are inconsistent. That is the reason that Rule 3 is infinite—all formulas from an infinite set should be taken as premisses in the corresponding application of the rule. 

In the proof of Lindenbaum’s Theorem 3.4, the step of the construction of a maximal consistent extension _T_ of a consistent set _T_ which is devoted to Rule 3 

- if _Ai_ is of the form _β_ → _P_ ≥ _sγ_ , and _Ti_ ∪{ _Ai_ } is not consistent, then _Ti_ +1 = _Ti_ ∪{¬ _Ai, β_ →¬ _P_ ≥ _s_ − _n_ 1 _[γ]_[ }][, for some positive] _[ n]_[ ∈][N][, so that] _[ T][i]_[+][1][is consistent,] 

- guarantees that it is not simultaneously possible that 

- _T_ ∪{ _β_ → _P_ ≥ _sγ_ } is inconsistent, and 

- _β_ → _P_ ≥ _s_ − 1 _k[γ]_[∈] _[T]_[ , for all] _[ k]_[≥][1] _s_[.] 

In that sense, the chosen formula _β_ →¬ _P_ ≥ _s_ − _n_ 1 _[γ]_[is a witness that] 

**==> picture [69 x 11] intentionally omitted <==**

Note that this step in the construction of a maximal consistent extension is a propositional counterpart of the corresponding step in the Henkin construction of saturated sets (see Sect. 4.4). 

Finally, Rule 3 is given in the implicative form to allow a straightforward proof of Deduction Theorem 3.3. 

95 

3.4 Soundness and Completeness 

## _**3.4.4 Completeness for Other Classes of Models**_ 

The canonical model **M** _T_ from Theorem 3.6 will be a tool in proving completeness with respect to the classes 

- _LPP_ 2 _,_ Meas _,_ All, 

- _LPP_ 2 _,_ Meas _,σ_ , and 

- _LPP_ 2 _,_ Meas _,_ Neat. 

**Theorem 3.8** (Strong completeness theorem for _LPP_ 2 _,_ Meas _,_ All) _A set T of formulas is AxLPP_ 2 _-consistent iff it is LPP_ 2 _,_ Meas _,_ All _-satisfiable._ 

_Proof_ The proof can be obtained by applying the extension theorem for additive measure[5] on the measure _μ_ from the weak canonical model **M** _T_ . Thus, there is a finitely additive measure ~~_μ_~~ defined on the power set of _W_ that is an extension of the measure _μ_ . It is easy to verify that _T_ is satisfied in that extension of **M** _T_ . ■ 

In Theorem 3.9 the canonical model **M** _T_ will be used as a base for application of the Carathéodory theorem[6] to show the extended completeness theorem for _σ_ -additive models. 

**Theorem 3.9** (Strong completeness theorem for _LPP_ 2 _,_ Meas _,σ_ ) _A set T of formulas is AxLPP_ 2 _-consistent iff it is LPP_ 2 _,_ Meas _,σ -satisfiable._ 

_Proof_ Let **M** _T_ = ⟨ _W, H, μ, v_ ⟩ be the canonical model of _T_ . We have proved in Theorem 3.5 that _μ_ is finitely additive. Note that, if **M** _T_ is finite, _μ_ is trivially _σ_ -additive on _H_ , and **M** _T_ is a _σ_ -additive of _T_ . 

- So, let **M** _T_ be infinite, in which case we will use the Carathéodory theorem. Let _β_ 0, _β_ 1 _, . . . , βn_ , …be an infinite sequence of For _C_ -formulas and let[�] _n_ ∈N[[] _[β][n]_[] ∈] 

- _H_ . Then, by the above construction of **M** _T_ , there is _α_ ∈ For _C_ such that[�] _n_ ∈N[[] _[β][n]_[] =] [ _α_ ]. Note that: 

- for every _k_ ∈ N,[�] _n_ ≤ _k_[[] _[β][n]_[] ⊆[] _[α]_[]][,] 

- if[�] _n_ ≤ _k_[[] _[β][n]_[] ̸= [] _[α]_[]][, the For] _[C]_[formula][ ¬] _[β]_[0][ ∧] _[. . .]_[ ∧¬] _[β][k]_[∧] _[α]_[ is satisfiable, and] 

- by the compactness theorem for classical logic the set _S_ = { _α,_ ¬ _β_ 0 _,_ ¬ _β_ 1 _, . . . ,_ ¬ _βn, . . ._ } is satisfiable. 

> 5 **Theorem 3.2.10 from** [1]. Let _C_ be an algebra of subsets of a set _Ω_ and _μ(w)_ a positive bounded charge—a finitely additive measure—on _C_ . Let _F_ be an algebra on _Ω_ containing _C_ . Then there exists a positive bounded charge _μ(w)_ on _F_ such that _μ(w)_ is an extension of _μ(w)_ from _C_ to _F_ and that the range of _μ(w)_ is a subset of the closure of the range of _μ(w)_ on _C_ . 

> 6 **Carathéodory theorem 1.3.10** Let _μ_ be a measure on the algebra _H_ , and assume that _μ_ is _σ_ -finite, i.e.: 

- if _Fi_ ∈ _H_ , for _i_ ∈ N, and[�] _i[F][i]_[∈] _[H]_[, then] 

- _μ(_[�] _i[F][i][)]_[ =][ lim] _[i][ μ(][F]_[0][ ∪] _[. . .]_[ ∪] _[F][i][)]_[.] 

Then _μ_ has a unique extension to a measure on the minimal _σ_ -algebra _H_ over _H_ . 

96 

3 LPP2, a Propositional Probability Logic Without Iterations … 

It means that[�] _n_ ∈N[[] _[β][n]_[]][̸=][[] _[α]_[]][, which contradicts the assumption that][ �] _n_ ∈N[[] _[β][n]_[]][=] [ _α_ ]. 

Hence, there must be _k_ ∈ N, such that _β_ 0 ∪ _. . ._ ∪ _βk_ =[�] _n_ ∈N[[] _[β][n]_[]][=][[] _[α]_[]][,][and] we conclude that for every countably infinite union[�] _n_ ∈N[[] _[β][n]_[]][ which belongs to] _[ H]_[,] _μ(bigcupn_ ∈N[ _βn_ ] _)_ is defined, i.e., it is equal to _μ(β_ 0 ∪ _. . ._ ∪ _βk)_ . Thus, _μ_ is _σ_ -finite. Now, according to the Carathéodory theorem, we can transform **M** _T_ to an _LPP_ 2 _,_ Meas _,σ_ -model **M** _T_ = ⟨ _W, H,_ ~~_μ_~~ _, v_ ⟩ such that 

- _H_ is the minimal _σ_ -algebra over _H_ , and 

- ~~_μ_~~ is a _σ_ -additive extension of the measure _μ_ such that for every _ϕ_ ∈ For _LPP_ 2 , **M** _T_ |= _ϕ_ iff _ϕ_ ∈ _T_ . 

Thus, _T_ is _LPP_ 2 _,_ Meas _,σ_ -satisfiable. 

**==> picture [9 x 8] intentionally omitted <==**

**Theorem 3.10** (Strong completeness theorem for _LPP_ 2 _,_ Meas _,_ Neat) _A set T of formulas is AxLPP_ 2 _-consistent iff it is LPP_ 2 _,_ Meas _,_ Neat _-satisfiable._ 

_Proof_ In this proof we use a slightly changed construction of the set _T_ from Theorem 3.4. Using the same notation as above, the sequence of sets _Ti_ , _i_ = 0, 1, 2, … is now defined in the following way: 

1. _T_ 0 = _T_ ∪ _CnC(T )_ ∪{ _P_ ≥1 _α_ : _α_ ∈ _CnC(T )_ } 

2. for every _i_ ≥ 0, 

   - a. if _Ti_ ∪{ _Ai_ } is consistent, then _Ti_ +1 = _Ti_ ∪{ _Ai_ }, otherwise 

   - b. ifsome positive integer _Ai_ is of the form _β n_ →, so that _P_ ≥ _sγ_ , then _Ti_ +1 _T_ is consistent, otherwise _i_ +1 = _Ti_ ∪{¬ _Ai, β_ →¬ _P_ ≥ _s_ − _n_ 1 _[γ]_[ }][, for] 

   - c. _Ti_ +1 = _Ti_ ∪{¬ _Ai_ }. 

   - d. if _Ti_ is enlarged by a formula of the form _P_ =0 _α_ , add ¬ _α_ to _Ti_ +1 as well. 

3. _T_ = ∪[∞] _i_ =0 _[T][i]_[.] 

As it can be seen, the only new step is 2d. We can show that it produces consistent sets, too. So, suppose that for some _α_ ∈ For _C_ , _(Ti_ ∪{ _P_ =0 _α_ } _)_ ∪{¬ _α_ } ⊢⊥. By Deduction theorem, we have that _Ti_ ∪{ _P_ =0 _α_ } ⊢ _α_ . Since _α_ ∈ For _C_ , _α_ belongs to _CnC(T )_ , and by the construction, we have that _P_ ≥1 _α_ ∈ _T_ 0 which leads to inconsistency of _Ti_ ∪{ _P_ =0 _α_ } since 

1. _Ti, P_ =0 _α_ ⊢ _P_ ≥1 _α_ , since _P_ ≥1 _α_ ∈ _Ti_ , 

2. _Ti, P_ =0 _α_ ⊢ _P_ ≤0 _α_ , by the definition of _P_ =0, 

3. _Ti, P_ =0 _α_ ⊢ _P<_ 1 _α_ , by Axiom 3 

and _P<_ 1 _α_ = ¬ _P_ ≥1 _α_ . The rest of the completeness proof is the same as in Theorem 3.9. ■ 

The situation that the axiomatic system _AxLPP_ 2 is sound and complete with respect to three different classes of models is similar to the one from the modal framework where, for example, the modal system _K_ is characterized by the class of all models, but also by the class of all irreflexive models. In other words, _LPP_ 2-formulas cannot express the differences between the mentioned classes of probability models. 

3.5 Decidability and Complexity 

97 

## **3.5 Decidability and Complexity** 

In this subsection we will consider the problem of satisfiability of For _LPP_ 2 formulas. Since there is a procedure for deciding satisfiability and validity for classical propositional formulas, we will consider For _P_ -formulas only. 

So, let _A_ ∈ For _P_ . It is easy, using propositional reasoning and Lemma 3.1(2), to show that _A_ is equivalent to a formula 

**==> picture [138 x 32] intentionally omitted <==**

called a disjunctive normal form of _A_ , where 

- _X[i][,][j]_ is a probability operator from the set { _P_ ≥ _si,j , P<si,j_ }, and 

- _X[i][,][j] (p_ 1 _, . . . , pn)_ denotes that the propositional formula which is in the scope of the probability operator _X[i][,][j]_ is in the complete disjunctive normal form, i.e., the propositional formula is a disjunction of the atoms of _A_ . 

**Theorem 3.11** (Decidability theorem) _The logic LPP_ 2 _is decidable._ 

_Proof_ EveryFor _P_ -formula _A_ isequivalenttoDNF _(A)_ =[�] _[m] i_ =1 � _kj_ = _i_ 1 _[X][i][,][j][(][p]_[1] _[, . . . ,][ p][n][)]_[.] _A_ is satisfiable iff at least one disjunct from DNF _(A)_ is satisfiable. Let the measure of the atom _ai_ be denoted by _yi_ . We use an expression of the form 

**==> picture [76 x 10] intentionally omitted <==**

to denote that the atom _at_ appears in the propositional part of _X(p_ 1 _, . . . , pn)_ . A disjunct _D_ =[�] _[k] j_ =1 _[X][j][(][p]_[1] _[, . . . ,][ p][n][)]_[ from DNF] _[(][A][)]_[ is satisfiable iff the following] system of linear equalities and inequalities is satisfiable 

**==> picture [252 x 86] intentionally omitted <==**

Since the problem of _LPP_ 2 _,_ Meas-satisfiability of _A_ is reduced to the linear systems solving problem, the satisfiability problem for _LPP_ 2-logic is decidable. Finally, since _A_ is _LPP_ 2 _,_ Meas-valid iff ¬ _A_ is not _LPP_ 2 _,_ Meas-satisfiable, the validity problem is also decidable. ■ 

We can show that the _LPP_ 2 _,_ Meas-satisfiability problem is NP-complete. 

**Theorem 3.12** _The LPP_ 2 _,_ Meas _-satisfiability problem is_ NP _-complete._ 

LPP2, a Propositional Probability Logic Without Iterations … 

98 

3 

_Proof_ The lower bound follows from the complexity of the same problem for classical propositional logic. The upper bound is a consequence of the NP-complexity of the satisfiability problem for weight formulas from [2, Theorem 2.9].[7] ■ 

## **3.6 A Heuristic Approach to the** _**LPP**_ **2** _**,**_ **Meas-Satisfiability Problem PSAT** 

Since the _LPP_ 2 _,_ Meas-satisfiability problem PSAT is NP-complete, it is natural to try to solve its instances using heuristics. In this section we describe such an approach which is based on genetic algorithms [8–10]. 

Genetic algorithms (GA) use populations of individuals. Each individual (also called chromosome) is seen as a possible solution in the search space for the particular problem. Thus, a GA can be seen as a searching procedure for the global optima of the corresponding problem. Individuals are represented by genetic code over a finite alphabet. An evaluation function assigning fitness values to individuals has to be defined. Fitness values indicate quality of the corresponding individuals, while average fitness of entire populations may be good measures of obtained quality of the procedures. GA’s consist of applications of the genetic operators to populations that mustensurethataveragefitnessvaluesarecontinuallyimprovedfromeachgeneration tosubsequent.Basicgeneticoperatorsareselection,crossover,andmutationbutsome additional operators such as inversion, local search, etc., may be used. 

Selection mechanism favors highly fitted individuals (as well as parts of genetic code of individuals, i.e., genes) to have better chances for reproduction into next generations. On the other hand, chances for reproduction for less fitted members are reduced, and they are gradually wiped out from populations. Crossover operator partitions a population into a set of pairs of individuals named parents. For each pair a recombination of their genetic material is performed with some probability. In that 

> 7Statements about complexity of the satisfiability problem for weight formulas from [2]. | _A_ | and ∥ _A_ ∥ denote the length of _A_ (the number of symbols required to write _A_ ), and the length of the longest coefficient appearing in _A_ , when written in binary, respectively. The size of a rational number _a/b_ , where _a_ and _b_ are relatively prime, is defined to be the sum of lengths of _a_ and _b_ , when written in binary. 

**Theorem 2.6** Suppose _A_ is a weight formula that is satisfied in some measurable probability structure. Then _A_ is satisfied in a structure _(S, H, μ, v)_ with at most | _A_ | states where every set of states is measurable, and where the probability assigned to each state is a rational number with size _O(_ | _A_ |∥ _A_ ∥+ | _A_ | log _(_ | _A_ | _))_ . 

**Lemma 2.7** If a system of _r_ linear equalities and/or inequalities with integer coefficients each of length at most _l_ has a nonnegative solution, then it has a nonnegative solution with at most _r_ entries positive, and where the size of each member of the solution is _O(rl_ + _r_ log _(r))_ . **Lemma 2.8** Let _A_ be a weight formula. Let _M_ = _(S, H, μ, v)_ and _M_ 0 = _(S, H, μ, v_[′] _)_ be probability structures with the same underlying probability space _(S, H, μ)_ . Assume that _v(w, p)_ = _v_[′] _(w, p)_ for every state _w_ and every primitive proposition _p_ that appears in _A_ . Then _M_ |= _A_ iff _M_ 0 |= _A_ . **Theorem 2.9** The problem of deciding whether a weight formula is satisfiable in a measurable probability structure is NPcomplete. 

3.6 A Heuristic Approach to the _LPP_ 2 _,_ Meas-Satisfiability Problem PSAT 

99 

InputData(); PopulationInit(); _while_ ( _not_ FinishedGA() ) _{ for_ ( _i_ = 0 ; _i < Npop_ ; _i_ ++) _pi_ = ObjectiveFunction(); HeuristicImprovement(); ~~ComputeFitnesses();~~ Selection(); Crossover(); Mutation(); _}_ OutputResults(); 

**Fig. 3.2** A general description of GA’s 

way nondeterministic exchange of genetic material in populations is obtained. Multiple usage of selection and crossover operators may produce that the variety of genetic materials is lost. It means that some areas of search spaces become not reachable. This usually causes the convergence in local optimums far from the global optimal values. Mutation operator can help to avoid this shortcoming. Parts of individuals (genes) can be changed with some small probability to increase diversity of genetic material. An initial population is usually generated by random, although sometimes it may be fully or partially produced by an initial heuristic. A general description of GA’s is given in Fig. 3.2, where _Npop_ and _pi_ denote the number of individuals and their objective values, respectively. The objective value of an individual corresponds to the value which the individual owns in the case of the considered problem. The for-loop is repeated until a finishing criterion (the global optima is found, the maximal number of iterations is reached, …) is satisfied. Since the procedure is not complete, if the maximal number of iterations is reached, we do not know whether the considered problem is solvable. HeuristicImprovement() can be optionally included to improve efficiency of GA and/or to help the procedure to escape from local optima. 

In this section, we slightly expand syntax of probabilistic formulas [2]. Namely, as we will mention below in Sect. 5.8, sometimes is suitable to consider Boolean combinations of basic weight formulas of the form: 

**==> picture [120 x 10] intentionally omitted <==**

where _ai_ ’s and _c_ are rational numbers, and _αi_ ’s are classical propositional formulas containing primitive propositions from _φ_ . The intended meaning of _w(α)_ is “the probability of _α_ .” Note that _w(α)_ ≥ _s_ can be written as _P_ ≥ _sα_ in our notation. 

A weight literal is an expression of the form[�] _i[a][i][w][(α][i][)]_[≥] _[c]_[or][�] _i[a][i][w][(α][i][)][<] c_ . The logic that allows such kind of formulas is still NP-complete—which can be proved as above, i.e., by reducing the _LPP_ 2 _,_ Meas-satisfiability problem to linear programming problem—so by using this logic we just add some expressiveness to our language. 

3 LPP2, a Propositional Probability Logic Without Iterations … 

100 

Since For _P_ -formulas can be equivalently translated into their disjunctive normal forms, and a disjunction is satisfiable if at least one disjunct is satisfiable, in the sequel we will only consider formulas of the following form: 

**==> picture [208 x 32] intentionally omitted <==**

where _ρj_ ∈{≥ _, <_ }, _ai[j]_[’s][and] _[c][j]_[are][rational][numbers,][and][CDNF] _[(α)]_[denotes][the] complete disjunctive normal form of _α_ . We say that such a formula is in the weight conjunctive form (wfc-form). Also, we will use _at_ ∈ CDNF _(α)_ to denote that the atom _at_ appears in CDNF _(α)_ . 

_Example 3.4_ Let us consider the formula 

**==> picture [177 x 10] intentionally omitted <==**

The set of atoms of _A_ is 

**==> picture [181 x 10] intentionally omitted <==**

The classical formulas from _A_ are _p_ → _q_ , _p_ , and _q_ , while the sets of atoms satisfying them, or appearing in the corresponding complete disjunctive normal forms are 

**==> picture [279 x 26] intentionally omitted <==**

Now, the formula _A_ is satisfiable since the same holds for the linear system 

_μ(p_ ∧ _q)_ + _μ(p_ ∧¬ _q)_ + _μ(_ ¬ _p_ ∧ _q)_ + _μ(_ ¬ _p_ ∧¬ _q)_ = 1 _μ(p_ ∧ _q)_ ≥ 0 _μ(p_ ∧¬ _q)_ ≥ 0 

_μ(_ ¬ _p_ ∧ _q)_ ≥ 0 

_μ(_ ¬ _p_ ∧¬ _q)_ ≥ 0 

_μ(p_ ∧¬ _q)_ + _μ(_ ¬ _p_ ∧ _q)_ + _μ(_ ¬ _p_ ∧¬ _q)_ + 2 _μ(p_ ∧ _q)_ ≥ 1 _._ 7 

_μ(p_ ∧ _q)_ + _μ(_ ¬ _p_ ∧ _q)_ ≥ 0 _._ 6. 

For example the following assignment _μ_ 

**==> picture [153 x 26] intentionally omitted <==**

**==> picture [9 x 7] intentionally omitted <==**

The input for the _LPP_ 2 _,_ Meas-satisfiability checker based on genetic algorithms is a weightformula _A_ inthewfc-formwith _L_ weightliterals.Withoutlossofgenerality,we 

3.6 A Heuristic Approach to the _LPP_ 2 _,_ Meas-Satisfiability Problem PSAT 

101 

demand that classical formulas appearing in weight terms are in disjunctive normal form. 

Let _φ(A)_ = { _p_ 1 _, . . . , pN_ } denote the set of all primitive propositions from _A_ , and | _φ(A)_ | = _N_ . 

An individual _M_ consists of _L_ pairs of the form (atom, probability) that describe a probabilistic model. The first coordinate is given as a bit string of length _N_ , where 1 at the position _i_ denotes ¬ _pi_ , while 0 denotes _pi_ . Probabilities are represented by floating point numbers. 

For an individual 

**==> picture [155 x 10] intentionally omitted <==**

the linear system is equivalent to 

**==> picture [101 x 31] intentionally omitted <==**

Note that it is possible that some _aij_ = 0, though [ _aij_ ] matrix is usually not sparse. 

The individuals are evaluated using function _d(M)_ , which measures a degree of unsatisfiability of an individual _M_ . Function _d(M)_ is defined as the distance between leftandrighthandsidevaluesoftheweightliteralsnotsatisfiedinthemodeldescribed by _M_ 

**==> picture [301 x 30] intentionally omitted <==**

If _d(M)_ = 0, all the inequalities in the linear system are satisfied, hence the individual _M_ is a solution. 

Some features of GA have been set for all tests 

- the population consists of 10 individuals, 

- one set of tests has been performed with a population of 20 individuals, 

- selection is performed using the rank-based roulette operator (with the rank from 2 _._ 5 for the best individual to 1 _._ 6 for the worst individual - the step is 0 _._ 1), 

- The crossover operator is one-point, with the probability 0 _._ 85, 

- the elitist strategy with one elite individual is used in the generation replacement scheme, and 

- multiple occurrences of an individual are removed from the population. 

Two problem-specific _two-parts_ mutation operator are used: 

- The first operator ( _TP1_ ) features two different probabilities of mutation for the two parts _(atoms, probabilities)_ of an individual; after mutation, the real numbers in _probabilities_ part of an individual have to be scaled since their sum must equal 1. 

3 LPP2, a Propositional Probability Logic Without Iterations … 

102 

- The second operator ( _TP2_ ) is a combination of ordinary mutation on _atoms_ part, and a special mutation on _probabilities_ part of an individual. Instead of performing mutation on two bits in the representation of _probabilities_ part, two members _pi_ 1 _, pi_ 2 of _probabilities_ part are chosen randomly and then replaced with random _p_[′] _i_ 1 _[,][ p] i_[′] 2[, such that] _[ p][i]_ 1[+] _[p][i]_ 2[=] _[ p]_[′] _i_ 1[+] _[p] i_[′] 2[and 0][ ≤] _[p] i_[′] 1 _[,][ p] i_[′] 2[≤][1. The sum of probabilities] does not change and no scaling is needed. 

We have experimented with the following choices in the local search procedure: 

- LS1 (LS denotes “local search”): For an individual _M_ all the weight literals are divided into two sets: the first set ( _B_ ) contains all satisfied literals, while the second one ( _W_ ) contains all the remaining literals. The literal 

**==> picture [52 x 10] intentionally omitted <==**

(called the best one) with the biggest difference | _μ(tB)_ − _cB_ | between the left and the right side, and the literal 

**==> picture [61 x 9] intentionally omitted <==**

(the worst one) with the biggest difference | _μ(tW )_ − _cW_ | are found. Two sets of 

**==> picture [22 x 10] intentionally omitted <==**

contains all the atoms from _M_ satisfying at least one classical formula _αi[B]_[from] _tB_ = _a_ 1 _[B][w][(α]_ 1 _[B][)]_[ + · · · +] _[ a] k[B] B[w][(α] k[B] B[)]_[, while the second one] 

**==> picture [24 x 10] intentionally omitted <==**

contains all the atoms from _M_ satisfying at least one classical formula _αi[W]_ from _tW_ = _a_ 1 _[W][w][(α]_ 1 _[W][)]_[+· · ·+] _[a] k[W] W[w][(α] k[W] W[)]_[. The probabilities of a randomly selected atom] from 

**==> picture [56 x 11] intentionally omitted <==**

and a randomly selected atom from 

**==> picture [56 x 11] intentionally omitted <==**

are changed so that _tB ρB cB_ remains satisfied, while the distance | _μ(tW )_ − _cW_ | is decreased or _tW ρW cW_ is satisfied. 

- LS2: For na individual _M_ , the _worst_ weight literal 

**==> picture [40 x 8] intentionally omitted <==**

from _W_ (the set of unsatisfied literals) with the biggest difference | _μ(tW )_ − _cW_ | is found. The literal can be represented as 

3.6 A Heuristic Approach to the _LPP_ 2 _,_ Meas-Satisfiability Problem PSAT 

103 

**==> picture [88 x 32] intentionally omitted <==**

We try to change the vector of probabilities [ _μ(atj)_ ], so that the linear equation 

**==> picture [79 x 31] intentionally omitted <==**

is satisfied. The equation[�] _[L] j_ =1 _[a][Wj][μ(][at][j][)]_[=] _[c][W]_[represents][a][hyperplane][in][R] _[n]_ while [ _aWj_ ] denotes a vector normal to the hyperplane. The projection of [ _μ(atj)_ ] to the hyperplane—which satisfies the equation—is 

**==> picture [127 x 12] intentionally omitted <==**

**==> picture [323 x 32] intentionally omitted <==**

**==> picture [139 x 26] intentionally omitted <==**

(negative coordinates are replaced with 0, and the vector is scaled so that the sum of its coordinates[�] _[L] j_ =1 _[μ]_[′′] _[(][at][j][)]_[ equals 1).] 

- LS3 is similar to LS2, with the difference being made when choosing the weight literal _tW ρW cW_ from _W_ (the set of unsatisfied literals). The chosen literal is the one with the smallest difference | _μ(tW )_ − _cW_ |; it is the _best bad literal_ . 

- LS4 is similar to LS2 and LS3. Instead of calculating the projection [ _μ_[′] _(atj)_ ] = [ _μ(atj)_ ] + _kW_ [ _aWj_ ] for one chosen weight literal _tW ρW cW_ from _W_ , we calculate _kWi_ [ _aWij_ ] for each literal _tWi ρWi cWi_ from _W_ (the set of unsatisfied literals) and calculate the _intermediate_ vector [ _μ_[′] _(atj)_ ], by adding the linear combination to the original vector 

**==> picture [145 x 23] intentionally omitted <==**

The new vector of probabilities [ _μ_[′′] _(atj)_ ] is then calculated in same fashion as in LS2. 

In our methodology, introduced in [8], the performance of the system is evaluated on a set of PSAT-instances, i.e., on a set of randomly generated formulas in the wfc-form (with classical formulas in disjunctive normal form). The advantage of this approach is that a formula can be randomly generated according to the following parameters: 

- _N_ —the number of propositional letters, 

- _L_ —the number of weight literals, 

3 LPP2, a Propositional Probability Logic Without Iterations … 

104 

- _S_ —the maximal number of summands in weight terms, and 

- _D_ —the maximal number of disjuncts in DNF’s of classical formulas. 

The considered set of test problems contains 27 satisfiable formulas. Three PSATinstances were generated for each of nine pairs of _(N, L)_ , where _N_ ∈{50 _,_ 100 _,_ 200}, and _L_ ∈{ _N,_ 2 _N,_ 5 _N_ }. For every instance _S_ = _D_ = 5. 

Having the above parameters, _L_ atoms and their probabilities (with the constraint that the sum of probabilities must be equal to 1) are chosen. Next, a formula _f_ containing _L_ basic weight formulas is generated. It contains primitive propositions from the set { _p_ 1 _, . . . , pN_ } only. Every weight literal contains at most _S_ summands in its weight term. Every classical formula is in disjunctive normal form with at most _D_ disjuncts, while every disjunct is a conjunction of at most _N_ literals. For every weight term _t_ coefficients are chosen, and the value of _t_ is computed. Next, the sum _sp(t)_ of positive coefficients and the sum _sn(t)_ of negative coefficients are computed. Finally, the right side value of the weight literals between _sp(t)_ and _sn(t)_ , and the relation sign are chosen such that _f_ is satisfiable. 

We prefer to test more problem instances of different sizes (even very large scale instances) rather than making more trials on a smaller set of instances (of smaller or average size). Since the tests are of large sizes, the necessity to perform them in a reasonable time imposed to set the maximal number of generations to be: 10000 for _N_ = 50, 7000 for _N_ = 100 and 5000 for _N_ = 200. 

As an illustration of the corresponding results we give Table 3.1 which contains the average running time of successful tests as measured on our test computer (a Pentium P4 2.4GHz, 512MB-based Linux station). The table shows running times only for selected tests. 

Columns 2 and 3 show times for tests without LS’s, with different population size (10 individuals vs 20 individuals). Increased population size does result in smaller number of iterations needed to find the solution, but the computational cost for each iteration is increased and the overall computational cost is greater than with smaller population size. 

In columns 4–7 and 8–11 we can compare the efficiency of various LS’s. It is clear that LS2 and LS3 are more efficient than LS1 and LS4 when used for large problem instances, however it is not clear which of them is the most efficient. The running times in columns 8–11 (LS’s applied in each third generation) are on average smaller than times in columns 4–7 (LS’s applied in each generation). However, this does not mean that the principle of reducing application of LS’s to each third generation is always more efficient. 

Finally, columns 12–14 show execution times for tests using combination of LS’s. Combined usage of LS’s is not justified in terms of time efficiency, but it is justified in terms of increased success rate. Higher mutation rate in this setup leads to better time efficiency and higher success rate, except for a few less complex problem instances. 

105 

3.6 A Heuristic Approach to the _LPP_ 2 _,_ Meas-Satisfiability Problem PSAT 

|average time was less than half second|Table 5|TP2 (48, 16)|10 individuals|Combination of LS’s applied in each generation|Combination of LS’s applied in each generation|0|0|0|1|3|3|42|132|19|0|0|1|7|2|2|271|480|671|(continued)|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||TP2 (24, 8)||||0|0|0|0|2|3|35|70|16|0|0|1|5|1|2|294|260|777||
|||TP2 (12, 4)||||0|0|0|1|2|1|40|68|15|0|0|1|5|4|2|269|236|1019||
||Table 3|TP2 (12, 4)|10 individuals|LS’s applied in each third generation|LS4|0|0|0|1|2|4|21|50|14|0|0|0|7|4|2|228|228|461||
||||||LS3|0|0|0|0|1|3|11|30|13|0|0|0|8|1|1|244|151|355||
||||||LS2|0|0|0|0|1|2|14|35|8|0|0|0|3|3|1|145|306|390||
||||||LS1|0|0|0|1|1|1|22|26|10|0|0|1|6|1|2|94|169|296||
||Table 2|TP2 (12, 4)|10 individuals|LS’s applied in each generation|LS4|0|0|0|2|2|10|39|97|25|0|0|1|9|4|26|384|333|775||
||||||LS3|0|0|1|0|2|7|16|34|17|0|0|0|8|2|2|149|298|416||
||||||LS2|0|0|1|0|1|2|16|38|9|0|0|0|3|3|1|130|241|509||
||||||LS1|0|0|0|1|1|1|28|24|18|0|0|0|10|1|4|170|242|326||
||Table 1|TP2 (12, 4)|20 ind.|No LS||1|1|1|1|2|3|20|56|20|1|1|1|12|3|3|236|309|575||
||||10 ind.|||0|0|0|1|1|3|16|51|18|0|0|0|8|2|1|187|295|484||
||L, N, inst. no.|||||50, 50, 1|50, 50, 2|50, 50, 3|50, 100, 1|50, 100, 2|50, 100, 3|50, 250, 1|50, 250, 2|50, 250, 3|100, 100, 1|100, 100, 2|100, 100, 3|100, 200, 1|100, 200, 2|100, 200, 3|100, 500, 1|100, 500, 2|100, 500, 3||



106 

3 LPP2, a Propositional Probability Logic Without Iterations … 

|Table 5|TP2 (48, 16)|10 individuals|Combination of LS’s applied in each generation|Combination of LS’s applied in each generation|202|9|3|7|1128|374|2032|19977|2778|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||TP2 (24, 8)||||270|11|2|11|686|334|2087|19582|2770|
||TP2 (12, 4)||||146|13|4|8|479|419|2363|N/A|2818|
|Table 3|TP2 (12, 4)|10 individuals|LS’s applied in each third generation|LS4|3471|9|4|14|296|208|1865|N/A|2023|
|||||LS3|66|10|1|5|161|201|1271|N/A|1080|
|||||LS2|78|7|1|7|171|153|811|N/A|1135|
|||||LS1|34|11|4|6|N/A|N/A|2307|N/A|2456|
|Table 2|TP2 (12, 4)|10 individuals|LS’s applied in each generation|LS4|134|14|2|25|484|247|2972|N/A|3548|
|||||LS3|56|7|2|5|163|205|1347|N/A|792|
|||||LS2|108|7|1|6|195|174|888|N/A|1364|
|||||LS1|71|11|4|4|N/A|N/A|3064|N/A|3298|
|Table 1|TP2 (12, 4)|20 ind.|No LS||91|6|3|11|286|230|2173|N/A|1861|
|||10 ind.|||58|5|2|12|238|205|1593|N/A|1489|
|L, N, inst. no.|||||200, 200, 1|200, 200, 2|200, 200, 3|200, 400, 1|200, 400, 2|200, 400, 3|200, 1000, 1|200, 1000, 2|200, 1000, 3|



3.6 A Heuristic Approach to the _LPP_ 2 _,_ Meas-Satisfiability Problem PSAT 

107 

## _**3.6.1 Other Heuristics for PSAT and Similar Problems**_ 

Another heuristic for PSAT based on Variable neighborhood search (VNS) metaheuristic was presented in [4]. The corresponding solution space consists of 0–1 variables, while the associated probabilities are found by a fast approximate variable neighborhood descent procedure combined with the Nelder-Mead nonlinear optimization method. 

The logic _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈, described in Sect. 5.7.1, is suitable for representing and reasoning with uncertain knowledge and for modeling default reasoning. The _LPCP_ 2[0 _,_ Meas _,_ 1]Q _(ε),_ Neat _,_ ≈[-satisfiability problem is related to PSAT, while the main differences] are 

- CPSAT- _ε_ involves conditional probability operators, and 

- probabilities of formulas in CPSAT- _ε_ may take infinitesimal values. 

A method for solving CPSAT- _ε_ based on the bee colony optimization metaheuristic was proposed in [14]. 

## **References** 

1. Bhaskara Rao, K.P.S., Bhaskara Rao, M.: Theory of Charges. Academic Press, New York (1983) 

2. Fagin, R., Halpern, J., Megiddo, N.: A logic for reasoning about probabilities. Inf. Comput. **87** (1–2), 78–128 (1990) 

3. Ikodinovi´c, N., Ognjanovi´c, Z., Raškovi´c, M., Perovi´c, A.: Hierarchies of probabilistic logics. Int. J. Approx. Reason. **55** (9), 1830–1842 (2014) 

4. Jovanovi´c, D., Ognjanovi´c, N.M.Z.: Variable neighborhood search for the probabilistic satisfiability problem. In: Doerner, K.F., Gendreau, M., Greistorfer, P., Gutjahr, W., Hartl, R.F., Reimann, M. (eds.) Metaheuristics: Progress in Complex Systems Optimization, Springer Series: Operations Research/Computer Science Interfaces Series, vol. 39, pp. 173–188. Springer, New York (2007) 

5. Kokkinis, I., Maksimovi´c, P., Ognjanovi´c, Z., Studer, T.: First steps towards probabilistic justification logic. Logic J. IGPL **23** (4), 662–687 (2015) 

6. Ognjanovi´c, Z., Raškovi´c, M.: Some probability logics with new types of probability operators. J. Logic Comput. **9** (2), 181–195 (1999) 

7. Ognjanovi´c, Z., Raškovi´c, M.: Some first-order probability logics. Theor. Comput. Sci. **247** (1– 2), 191–212 (2000) 

8. Ognjanovi´c, Z., Kratica J., Milovanovi´c, M.: A genetic algorithm for satisfiability problem in a probabilistic logic: a first report. Lecture Notes in Computer Science (LNCS/LNAI), vol. 2143, pp. 805– 816. Springer, London (2001) 

9. Ognjanovi´c, Z., Midi´c, U., Kratica, J.: Artificial Intelligence and Soft Computing ICAISC 2004, Zakopane, Poland, 7–11 June, 2004. In: Rutkowski, L., Siekmann, J., Tadeusiewicz, R., Zadeh, L.A. (eds.) A Genetic Algorithm for Probabilistic SAT Problem. Lecture notes in artificial intelligence (LNCS/LNAI), vol. 3070, pp. 462–467. Springer, Heidelberg (2004) 

10. Ognjanovi´c, Z., Midi´c, U., Mladenovi´c, N.: Proceedings of the second international workshop on hybrid metaheuristics HM2005, Barcelona, Spain, 29–31 August, 2005. In: Blesa, M.J. (ed.) A Hybrid Genetic and Variable Neighborhood Descent for Probabilistic SAT Problem. Lecture Notes in Computer Science, pp. 42–53. Springer, Heidelberg (2005) 

108 3 LPP2, a Propositional Probability Logic Without Iterations … 

11. Ognjanovi´c,Z.,Raškovi´c,M.,Markovi´c,Z.:Probabilitylogics.In:Ognjanovi´c,Z.(ed.)Zbornik Radova, Subseries Logic in Computer Science 12 (20), pp. 35–111. Matematiˇcki institut, Beograd (2009) 

12. Raškovi´c, M., Ognjanovi´c, Z.: Some propositional probabilistic logics. In: Kovaˇcevi´c-Vujiˇci´c, V., Mijajlovi´c, Ž. (eds.) Proceedings of the Kurepa’s symposium 1996, Belgrade, pp. 83–90. Scientific review 19-20 (1996) 

13. Raškovi´c, M., Ognjanovi´c, Z.: A first order probability logic, _LPQ_ . Publications de L’Institute Matematique, ns. **65** (79), 1–7 (1999). http://elib.mi.sanu.ac.rs/files/journals/publ/ 85/n079p001.pdf 

14. Stojanovi´c, T., Davidovi´c, T., Ognjanovi´c, Z.: Bee Colony Optimization for the satisfiability problem in probabilistic logic. Appl. Soft Comput. **31** , 339–347 (2015) 

## **Chapter 4 Probability Logics with Iterations of Probability Operators** 

**Abstract** Thefirstorderprobabilitylogic _LFOP_ 1 isintroduced.Thelogicallowsformulas about higher-order probabilities. To give semantics to the logic we introduced first order probability models with constant domains and rigid terms. An infinitary axiom system for _LFOP_ 1 is presented. The logic _LFOP_ 1 inherits the main properties of _LPP_ 2, so, in spite of all differences, we use the techniques from Chap. 3 to prove strong completeness. The same technique can be also applied to other kinds of probability logics: the first order _LFOP_ 2, and propositional _LPP_ 1, etc. In _LFOP_ 1-formulas probabilistic operators and the classical quantifiers can be mixed and nested, so the logicisrelatedtomodallogicsandwediscusshow(translationsof)somepropertiesof modal logics (e.g., Barcan formula) behave in the probabilistic settings. Since _LFOP_ 1 extends classical first order logic, it is undecidable, but we show that the monadic fragment of _LFOP_ 1 without iterations of probability operators is decidable. The same hold for the propositional _LPP_ 1. Finally, the logic _LPP_[LTL] 1 suitable for a combination of probability and temporal reasoning is presented. This chapter covers some results from Ikodinovi´c, Proceedings of the 8th European conference symbolic and quantitative approaches to reasoning with uncertainty ECSQARU 2005, vol 3571, pp 726–736, 2005, [10], Markovi´c et al. Int J Approx Reason, 49(1): 52–66, 2008, [11], Milo˘sevi´c, Ognjanovi´c, Logic J Interes Group Pure Appl Logics, 20(1): 235– 253, 2012, [12], Milo˘sevi´c, Ognjanovi´c, Publications de L’InstituteMatematique, ns, 93(107): 19–27, 2013, [8], Ognjanovi´c, J Logic Comput 16(2): 257–285, 2006, [15], Ognjanovi´c, Publications de L’Institute Matematique (Beograd), ns, 82(96): 141–154, 2007, [16], Ognjanovi´c, Ra˘skovi´c, Publications de L’Institute Matematique (Beograd), ns, 60(74): 1–4, 1996, [13], Ognjanovi´c, Ra˘skovi´c, Theor Comput Sci, 247(1–2): 191–212, 2000, [14], Ognjanovi´c et al. Fifth international conference on scalable uncertainty management SUM-2011, vol 6929, pp 219–232, 2011, [18], Ognjanovi´c et al. Zbornik radova. Subseries logic in computer science, vol 12(20), pp 35-111, [17], Perovi´c et al. Proceedings of the 5th international symposium foundations of information and knowledge systems FoIKS 2008, vol 4932, pp 239–252, 2008, [21], Ra˘skovi´c, Ognjanovi´c , Proceedings of the Kurepa’s symposium 1996, pp 83–90, 1996, [19]. 

© Springer International Publishing AG 2016 Z. Ognjanovi´c et al., _Probability Logics_ , DOI 10.1007/978-3-319-47012-2_4 

109 

4 Probability Logics with Iterations of Probability Operators 

110 

## **4.1 Introduction** 

In [1], Abadi and Halpern provided a comprehensive study of decidability of first order probability logics and showed that in the general case the set of first order valid formulas is not recursively enumerable, which means that no complete _finitary_ axiomatization is possible. However, it is possible to extend our _infinitary_ axiomatization from Chap. 3 to a strongly complete axiom system for first order probability logic. Abadi and Halpern considered two kinds of first order logics: 

- with probabilities on domains, i.e., Keisler-like logics, and 

- with probabilities on possible worlds, which is close to our approach. 

The formal language of the latter logic is more expressive than the language used in our systems. We show elsewhere [19] how to extend our syntax to the same level of expressiveness, while still being able to obtain the results about strong completeness. So, for ease of exposition we will present the results in this Chapter in our standard notations, but note that the same can be done in the extended language of [1]. 

## **4.2 Syntax and Semantics of** _**LFOP**_ **1** 

This section is devoted to a probabilistic extension of first order classical logic. In this case, interleaving of the probabilistic operators and the classical quantifiers is essential, especially when we compare first order probability logics to first order modal logics. Thus, contrary to Chap. 3, we will start here with a logic in which iterations of quantifiers and probability operators are allowed. 

## _**4.2.1 Syntax**_ 

The symbols of the first order language _L_ of _LFOP_ 1 are: 

- for each _k_ ∈ N, _k_ -ary relation symbols _P_ 0 _[k][,][ P]_ 1 _[k][, . . . ,][ Q]_ 0 _[k][,][ Q]_ 1 _[k][, . . . ,][ R]_ 0 _[k][,][ R]_ 1 _[k]_[,…,] 

- • for each _k_ ∈ N, _k_ -ary function symbols _F_ 0 _[k][,][ F]_ 1 _[k][, . . . ,][ G][k]_ 0 _[,][ G]_ 1 _[k][, . . . ,][ H]_ 0 _[k][,][ H]_ 1 _[k]_[,…,] 

- the connectives ∧, and ¬, and the universal quantifier ∀, 

- a list of unary probability operators _P_ ≥ _sα_ , for every _s_ ∈[0 _,_ 1]Q, 

- a list of individual variables _x_ , _y_ , _z_ , …, and 

- auxiliary symbols commas and parentheses. 

We will occasionally omit superscripts and subscripts from the function and predicate symbols, and write simply _f_ , _g_ , _h_ , and _P_ , _Q_ , _R_ , respectively. The function symbols of the arity 0 are called (individual) constant symbols. The constants will be denoted by _a_ , _b_ , _c_ , … 

Terms are defined as in first order classical logic and denoted by _t_ 1, _t_ 2, …. The set For _LFOP_ 1 _(L)_ of all formulas of the language _L_ is the smallest set: 

4.2 Syntax and Semantics of _LFOP_ 1 

111 

- containingallatomicformulas,i.e.,if _P_ isarelationsymbolofarity _k_ ,and _t_ 1 _, . . . , tk_ are terms, than _P(t_ 1 _, . . . , tk)_ ∈ For _LFOP_ 1 _(L)_ , and 

- closed under the formation rules: if _α_ , _β_ ∈ For _LFOP_ 1 _(L)_ , then ¬ _α_ , _P_ ≥ _sα_ , _α_ ∧ _β_ and _(_ ∀ _x)α_ ∈ For _LFOP_ 1 _(L)_ . 

We will use _α_ , _β_ , _γ_ , indexed if necessary, to denote formulas, while _(_ ∃ _x)α_ abbreviates the formula ¬ _(_ ∀ _x)_ ¬ _α_ . 

_Example 4.1_ An example of a formula is: 

**==> picture [182 x 13] intentionally omitted <==**

**==> picture [9 x 8] intentionally omitted <==**

Since formulas with iterations of probability operators are allowed, it is possible to formalize reasoning about higher-order probabilities, e.g., “The probability is _s_ that the event has the probability _r_ .” 

In a formula of the form _(_ ∀ _x)α_ , _α_ is said to be in the scope of that quantifier. An occurrence of a variable _x_ in a formula _α_ is bound if it occurs in a part of _α_ which is of the form _(_ ∀ _x)β_ , otherwise, the occurrence is called free. If _α_ is a formula and _t_ is a term, then _t_ is said to be free for _x_ in _α_ if no free occurrences of _x_ lie in the scope of any quantifier _(_ ∀ _y)_ , where _y_ is a variable in _t_ . _α(x_ 1 _, . . . , xm)_ indicates that free variables of the formula _α_ form a subset of { _x_ 1 _, . . . , xm_ }, while _α(t/x)_ denotes the result of substituting in _α_ the term _t_ for all free occurrences of _x_ . We can also use the shorter form _α(t)_ to denote the same substitution. A formula _α_ is a sentence if no variable is free in _α_ . 

## _**4.2.2 Semantics**_ 

Similarly as in Sect. 3.1.2, the semantics for For _LFOP_ 1 _(L)_ will be based on the possible-world approach, with an important difference that worlds of models are now classical first order models. Also, note that, since formulas with iterated probability operators are allowed, probability measures are associated to worlds of a model, and not to a model, as in Definition 3.2. 

**Definition 4.1** An _LFOP_ 1- _model_ is a structure **M** = ⟨ _W, D, I, Prob_ ⟩ where: 

- _W_ is a non empty set of objects called worlds, 

- _D_ associates a non empty domain _D(w)_ with every world _w_ ∈ _W_ , 

- _I_ associates an interpretation _I(w)_ with every world _w_ ∈ _W_ such that: 

- _I(w)(Fi[k][)]_[ is a function from] _[ D][(][w][)][k]_[to] _[ D][(][w][)]_[, for all] _[ i]_[, and] _[ k]_[,] 

- – _I(w)(Pi[k][)]_[ is a relation over] _[ D][(][w][)][k]_[, for all] _[ i]_[, and] _[ k]_[.] 

- _Prob_ is a probability assignment which assigns to every _w_ ∈ _W_ a probability space, such that _Prob(w)_ = ⟨ _W (w), H(w), μ(w)_ ⟩, where: 

4 Probability Logics with Iterations of Probability Operators 

112 

- _W (w)_ is a non empty subset of _W_ , 

- _H(w)_ is an algebra of subsets of _W (w)_ and 

- _μ(w)_ : _H(w)_ →[0 _,_ 1] is a finitely additive probability measure. 

**==> picture [9 x 8] intentionally omitted <==**

The next definitions reflect the mentioned fact that worlds in _LFOP_ 1-models are 

**Definition 4.2** Let **M** = ⟨ _W, D, I, Prob_ ⟩ be an _LFOP_ 1-model. A _variable valuation v_ assigns some element of the corresponding domain to every world _w_ and every variable _x_ , i.e., _v(w)(x)_ ∈ _D(w)_ . If _w_ ∈ _W_ , _d_ ∈ _D(w)_ , and _v_ is a valuation, then _vw_ [ _d/x_ ] is a valuation like _v_ except that _vw_ [ _d/x_ ] _(w)(x)_ = _d_ . ■ 

**Definition 4.3** For an _LFOP_ 1-model **M** = ⟨ _W, D, I, Prob_ ⟩ and a valuation _v_ , the _value of a term t_ (denoted by _I(w)(t)v_ ) is: 

- if _t_ is a variable _x_ , then _I(w)(x)v_ = _v(w)(x)_ , and 

**==> picture [333 x 10] intentionally omitted <==**

**Definition 4.4** The truth value of a formula _α_ in a world _w_ ∈ _W_ for a given _LFOP_ 1- model **M** = ⟨ _W, D, I, Prob_ ⟩, and a valuation _v_ (denoted by _I(w)(α)v_ ) is: 

- if _α_ = _Pi[m][(][t]_[1] _[, . . . ,][ t][m][)]_[,][then] _[I][(][w][)(α)][v]_[=] _[true]_[,][if][⟨] _[I][(][w][)(][t]_[1] _[)][v][, . . . ,][ I][(][w][)(][t][m][)][v]_[⟩∈] _I(w)(Pi[m][)]_[, otherwise] _[ I][(][w][)(α)][v]_[=] _[ false]_[,] 

- if _α_ = ¬ _β_ , then _I(w)(α)v_ = _true_ , if _I(w)(β)v_ = _false_ , otherwise _I(w)(α)v_ = _false_ , 

- if _α_ = _P_ ≥ _sβ_ , then _I(w)(α)v_ = _true_ , if _μ(w)_ { _u_ ∈ _W (w)_ : _I(u)(β)v_ = _true_ } ≥ _s_ , otherwise _I(w)(α)v_ = _false_ , 

- if _α_ = _β_ ∧ _γ_ , then _I(w)(α)v_ = _true_ , if _I(w)(β)v_ = _true_ , and _I(w)(γ )v_ = _true_ , otherwise _I(w)(α)v_ = _false_ , and 

- if _α_ = _(_ ∀ _x)β_ , then _I(w)(α)v_ = _true_ , if for every _d_ ∈ _D_ , _I(w)(β)vw_ [ _d/x_ ] = _true_ , otherwise _I(w)(α)v_ = _false_ . ■ 

Another consequence of the definition of For _LFOP_ 1 _(L)_ -formulas is that satisfiability is considered in worlds of models, and not in models, as was introduced in 3.5. 

**Definition 4.5** A formula is _satisfied in a world w_ from an _LFOP_ 1-model **M** = ⟨ _W, D, I, Prob_ ⟩ (denoted by _(_ **M** _, w)_ |= _α_ , or simply _w_ |= _α_ if **M** is clear from the context) if for every valuation _v_ , _I(w)(α)v_ = _true_ . If _d_ ∈ _D(w)_ , we will use _(_ **M** _, w)_ |= _α(d)_ to denote that for every valuation _v_ , _I(w)(α(x))vw_ [ _d/x_ ] = _true_ . 

A formula is _valid in a LFOP_ 1- _model_ **M** = ⟨ _W, D, I, Prob_ ⟩ (denoted by **M** |= _α_ ), if it is satisfied in every world _w_ from _W_ . 

A formula _α_ is _valid_ if for every _LFOP_ 1-model **M** , **M** |= _α_ . 

A sentence _α_ is _satisfiable_ if there is a world _w_ in an _LFOP_ 1-model **M** such that _(_ **M** _, w)_ |= _α_ . A set _T_ of sentences is satisfiable if there is a world _w_ in an _LFOP_ 1-model **M** such that for every _α_ ∈ _T_ , _(_ **M** _, w)_ |= _α_ (also denoted _w_ |= _T_ ). ■ 

In this chapter we will consider a class of all _LFOP_ 1-models that satisfy: 

4.2 Syntax and Semantics of _LFOP_ 1 

113 

- all the worlds from a model have the same domain, i.e., for all _v, w_ ∈ _W_ , _D(v)_ = _D(w)_ , 

- for every sentence _α_ , and every world _w_ from a model **M** the set of all worlds from _W (w)_ that satisfy _α_ , i.e., that is definable by _α_ , [ _α_ ] **M** _,w_ = { _u_ ∈ _W (w)_ : _I(u)(α)v_ = _true_ }, is measurable, and 

- the terms are rigid, i.e., for every model their meanings are the same in all worlds. 

We use _LFOP_ 1 _,_ Meas to denote the class of all constant domain measurable models with rigid terms. Some of the introduced notions will be illustrated in the next example. In Sect. 4.5, some consequences of the rejection of the assumption about rigidness of terms will be addressed. 

_Example 4.2_ Let us consider an _LFOP_ 1 _,_ Meas-model **M** = ⟨ _W, D, I, Prob_ ⟩, _w_ ∈ _W_ , and suppose that _(_ **M** _, w)_ |= _P_ ≥ _sP_ 1[1] _[(][x][)]_[.] 

   - By the Definitions 4.4 and 4.5, this holds iff for every valuation _v_ : 

- _I(w)(P_ ≥ _sP_ 1[1] _[(][x][))][v]_[= ⊤][, iff] 

- _μ(w)_ { _u_ ∈ _W (w)_ : _I(u)(P_ 1[1] _[(][x][))][v]_[=] _[ true]_[} ≥] _[s]_[, iff] 

- _μ(w)_ { _u_ ∈ _W (w)_ : _v(w)(x)_ ∈ _I(u)(P_ 1[1] _[)]_[.] 

The last condition means that the element of _D(w)_ assigned to _x_ by _v(w)_ , should belong to the interpretation of _P_ 1[1][in] _[ u]_[. It means that the formula] _[ P]_[≥] _[s][P]_ 1[1] _[(][x][)]_[ connects] elements of two different domains. Since for _LFOP_ 1 _,_ Meas terms are rigid and domains are equal, this will not cause any problems. However, as we discuss in Sect. 4.5, the situation is much more complicated without these constrains. ■ 

Note that _(_ **M** _, w)_ |= _P_ ≥ _sP_ 1[1] _[(][x][)]_[ iff] _[ (]_ **[M]** _[,][ w][)]_[|=] _[ (]_[∀] _[x][)][P]_[≥] _[s][P]_ 1[1] _[(][x][)]_[, but, as we will show] in Example 4.3, _P_ ≥ _sP_ 1[1] _[(][x][)]_[ and] _[ P]_[≥] _[s][(]_[∀] _[x][)][P]_ 1[1] _[(][x][)]_[ have quite different meanings.] 

## **4.3 Axiom System** _**AxLFOP**_ **1** 

The axiom system _AxLFOP_ 1 is a combination of a classical first order axiomatization and the probability system introduced in Chap. 3. It involves the following axiom schemata: 

1. all For _LFOP_ 1 _(L)_ -substitutional instances of the axioms of classical propositional logic 

2. _(_ ∀ _x)(α_ → _β)_ → _(α_ → _(_ ∀ _x)β)_ , where _x_ is not free in _α_ 

3. _(_ ∀ _x)α(x)_ → _α(t/x)_ , where _α(t/x)_ is obtained by substituting all free occurrences of _x_ in _α(x)_ by the term _t_ which is free for _x_ in _α(x)_ 

4. _P_ ≥0 _α_ 

5. _P_ ≤ _rα_ → _P<sα_ , _s > r_ 

6. _P<sα_ → _P_ ≤ _sα_ 

7. _(P_ ≥ _rα_ ∧ _P_ ≥ _sβ_ ∧ _P_ ≥1 _(_ ¬ _α_ ∨¬ _β))_ → _P_ ≥min _(_ 1 _,r_ + _s)(α_ ∨ _β)_ 

8. _(P_ ≤ _rα_ ∧ _P<sβ)_ → _P<r_ + _s(α_ ∨ _β)_ , _r_ + _s_ ≤ 1 

4 Probability Logics with Iterations of Probability Operators 

114 

and inference rules: 

1. From _α_ and _α_ → _β_ infer _β_ . 

2. From _α_ infer _(_ ∀ _x)α_ 

3. From _α_ infer _P_ ≥1 _α_ . 

4. From _β_ → _P_ ≥ _s_ − 1 _k[α]_[, for every integer] _[ k]_[≥][1] _s_[, infer] _[ β]_[→] _[P]_[≥] _[s][α]_[.] 

We use the notions of proofs, theorems, and deducibility introduced in Chap. 3, with an important exception related to applications of Rule 3: 

**Definition 4.6** A formula _α_ is _deducible from a set T of formulas_ ( _T_ ⊢ _α_ ) if there is a sequence _α_ 0 _, α_ 1 _, . . . , αλ_ +1 ( _λ_ is a finite or countable ordinal) of For _LFOP_ 1 _(L)_ - formulas, such that: 

- _αλ_ +1 = _α_ , and 

- every _αi_ , _i_ ≤ _λ_ +1, is an axiom-instance, or _αi_ ∈ _T_ , or _αi_ is derived by an inference rule applied on some previous members of the sequence, with the proviso that _Rule 3 can be applied on the theorems only_ . ■ 

Additionally, since the set of formulas For _LFOP_ 1 _(L)_ is considered, we have: 

**Definition 4.7** A set _T_ of For _LFOP_ 1 _(L)_ -formulas is _consistent_ if _T_ ̸⊢⊥, otherwise _T_ is _inconsistent_ . 

A consistent set _T_ of formulas is _maximal consistent_ if for every _α_ ∈ For _LFOP_ 1 _(L)_ , either _α_ ∈ _T_ or ¬ _α_ ∈ _T_ . 

A set _T_ of For _LFOP_ 1 _(L)_ -formulas is _saturated_ if it is maximal consistent and 

- if ¬ _(_ ∀ _x)α(x)_ ∈ _T_ , then for some term _t_ , ¬ _α(t)_ ∈ _T_ . 

■ 

## **4.4 Soundness and Completeness** 

The proofs of soundness and completeness for _LFOP_ 1 _,_ Meas extend the corresponding proofs from Chap. 3, and we will only emphasize the main differences. 

**Theorem 4.1** (Soundness theorem) _The axiom system AxLFOP_ 1 _is sound with respect to the LFOP_ 1 _,_ Meas _class of models._ 

_Proof_ Let **M** = ⟨ _W, D, I, Prob_ ⟩ be an _LFOP_ 1 _,_ Meas-model, and _w_ ∈ _W_ such that 

- _(_ **M** _, w)_ |= _(_ ∀ _x)α(x)_ . 

It means that _I(w)((_ ∀ _x)α(x))v_ = _true_ for every valuation _v_ . For each _v_ , among all valuations there must be one (denoted _v_[′] ) such that _v_[′] _(w)(x)_ = _d_ = _I(w)(t)v_ and _I(w)(α(x))v_[′] = _true_ . Since _I(w)(α(x))v_[′] = _I(w)(α(t/x))v_ , we have _I(w)(α(t/x))v_ = _true_ for every valuation. Thus, every instance of Axiom 3 is valid. ■ 

115 

4.4 Soundness and Completeness 

Note that the assumptions about constant domains and rigidness of terms are crucial. If it is not the case, and _α(t/x)_ is of the form _P_ ≥ _sβ(t/x)_ , the term _t_ refers to objects in other worlds (different from _w_ ). Example 4.4 illustrates that it can have a consequence that _I(w)(α(t/x))v_ = _false_ . 

Deduction Theorem 3.3 and the Lemmas 3.1, 3.2, and 3.3 can be proved as above, while for Lindenbaum’s theorem we need modifications, according to the Henkin construction of saturated extensions of consistent sets. 

**Theorem 4.2** (Lindenbaum’s theorem) _Let T be a consistent set of_ For _LFOP_ 1 _(L)sentences, and C be a countably infinite set of new constant symbols (C_ ∩ _L_ = ∅ _). Then T can be extended to a saturated set T in the language L_ = _L_ ∪ _C._ 

_Proof_ The main novelty in the proof concerns the saturation property. The completion of _T_ is accomplished using the following method. Let _α_ 0, _α_ 1, …be an enumeration of all For _LFOP_ 1 _(L)_ -sentences. The sequence of sets _Ti_ , _i_ = 0, 1, 2, …is defined such that: 

1. _T_ 0 = _T_ 

2. for every _i_ ≥ 0, 

   - a. if _Ti_ ∪{ _Ai_ } is consistent, then _Ti_ +1 = _Ti_ ∪{ _Ai_ }, otherwise 

      - i. iffor some positive _αi_ is of the form _n β_ ∈→N, so that _P_ ≥ _sγ_ , then _Ti_ + _T_ 1 _i_ is consistent, otherwise+1 = _Ti_ ∪{¬ _αi, β_ →¬ _P_ ≥ _s_ − _n_ 1 _[γ]_[ }][,] 

      - ii. _Ti_ +1 = _Ti_ ∪{¬ _αi_ }. 

   - b. If _Ti_ +1 is obtained by adding a formula of the form ¬ _(_ ∀ _x)β(x)_ to _Ti_ , then for some _c_ ∈ _C_ , ¬ _β(c)_ is also added to _Ti_ +1, so that _Ti_ +1 is consistent, 

3. _T_ = ∪[∞] _i_ =0 _[T][i]_[.] 

Let us consider the only new step 2b. Suppose that for some _i >_ 0, a formula of the form ¬ _(_ ∀ _x)β(x)_ is consistently added (in the steps 2a, or 2(a)ii) to _Ti_ . If there is a constantsymbol _c_ ∈ _C_ suchthat ¬ _β(c)_ ∈ _Ti_ ,thenobviously _Ti_ ∪{¬ _(_ ∀ _x)β(x),_ ¬ _β(c)_ } is consistent. Suppose that there is no such _c_ . Since _Ti_ ∪{¬ _(_ ∀ _x)β(x)_ } is obtained by adding only finitely many formulas to _T_ , and _T_ does not contain constants from _C_ , there is at least one constant _c_ ∈ _C_ which does not appear in _Ti_ ∪{¬ _(_ ∀ _x)β(x)_ }. If _Ti_ ∪{¬ _(_ ∀ _x)β(x),_ ¬ _β(c)_ } ⊢⊥, then by Deduction theorem 

- _Ti,_ ¬ _(_ ∀ _x)β(x)_ ⊢ _β(c)_ . 

Since _c_ does not appear in _Ti_ ∪{¬ _(_ ∀ _x)β(x)_ }, we have 

- _Ti,_ ¬ _(_ ∀ _x)β(x)_ ⊢ _(_ ∀ _x)β(x)_ , and 

- _Ti_ ⊢ _(_ ∀ _x)β(x)_ . 

But, by the hypothesis _Ti_ ∪{ _(_ ∀ _x)β(x)_ } ⊢⊥, which means that _Ti_ is not consistent, a contradiction. Thus, the step 2b produces consistent sets. The rest of the proof is the same as in Theorem 3.4. ■ 

Let the tuple **M** _T_ = ⟨ _W, D, I, Prob_ ⟩ be defined in the following way: 

116 

Probability Logics with Iterations of Probability Operators 

4 

- _W_ is the set of all saturated sets in the language _L_ = _L_ ∪ _C_ , 

- _D_ is the set of all variable-free terms in _L_ , 

- for every _w_ ∈ _W_ , _I(w)_ is an interpretation such that: 

- for every function symbol _Fi[m]_[,] _[ I][(][w][)(][F] i[m][)]_[ is a function from] _[ D][m]_[to] _[ D]_[ such that] for all variable-free terms _t_ 1 _, . . . , tm_ in _L_ , _Fi[m]_[:][⟨] _[t]_[1] _[, . . . ,][ t][m]_[⟩→] _[F] i[m][(][t]_[1] _[, . . . ,][ t][m][)]_[,] and 

- for every relation symbol _Pi[m]_[,] _[I][(][w][)(][P] i[m][)]_[=][{⟨] _[t]_[1] _[, . . . ,][ t][m]_[⟩][for][all][variable-free] terms _t_ 1 _, . . . , tm_ ∈ _L_ : _Pi[m][(][t]_[1] _[, . . . ,][ t][m][)]_[ ∈] _[w]_[}][.] 

- for every _w_ ∈ _W_ , _Prob(w)_ = ⟨ _W (w), H(w), μ(w)_ ⟩ such that: 

- _W (w)_ = _W_ , 

- _H(w)_ is the class of sets [ _α_ ] = { _w_ ∈ _W_ : _α_ ∈ _w_ }, for every sentence _α_ , and 

- for every set [ _α_ ] ∈ _H(w)_ , _μ(w)(_ [ _α_ ] _)_ = sup _s_ { _P_ ≥ _sα_ ∈ _w_ }. 

We can prove (as in Theorem 3.5) that for every _w_ ∈ _W_ , _Prob(w)_ is a probability assignment, i.e., that: 

- _H(w)_ is an algebra of subsets of _W (w)_ , and 

- _μ(w)_ is a finitely additive probability defined on _H(w)_ . 

Note that above in the algebras _H(w)_ ’s, sets [ _α_ ] are defined using _α_ ∈ _w_ , and not _(_ **M** _T , w)_ |= _α_ as it is required for _LFOP_ 1 _,_ Meas-models. So, we have first to show 

**Theorem 4.3 M** _T is an LFOP_ 1 _,_ Meas _-model._ 

_Proof_ Actually, we have to proof prove that for every formula _α_ , and every _w_ ∈ _W_ , _(_ **M** _T , w)_ |= _α_ iff _α_ ∈ _w_ , which can be done as in Theorem 3.6. The only new case concerns _α_ = _(_ ∀ _x)β_ . 

If _α_ ∈ _w_ , then, because of Axiom 3, _β(t)_ ∈ _w_ for every _t_ ∈ _D_ . By the induction hypothesis _(_ **M** _T , w)_ |= _β(t)_ for every _t_ ∈ _D_ , and _(_ **M** _T , w)_ |= _(_ ∀ _x)β_ . 

On the other hand, let _α_ ∈ _/ w_ . Since _w_ is saturated, there is some _t_ ∈ _D_ such that _(_ **M** _T , w)_ |= ¬ _β(t)_ . It follows that _(_ **M** _T , w)_ ̸|= _(_ ∀ _x)β_ . ■ 

From the Theorems 4.2 and 4.3 we obtain: 

**Theorem 4.4** (Strong completeness theorem for _LFOP_ 1 _,_ Meas) _A set T of sentences is AxLFOP_ 1 _-consistent iff it is LFOP_ 1 _,_ Meas _-satisfiable._ 

_Proof_ By Theorem 4.2, _T_ can be extended to a saturated set, while by Theorem 4.3 the corresponding **M** _T_ is an _LFOP_ 1 _,_ Meas-model such that for some world _w_ from **M** _T_ , _w_ |= _T_ . Hence, _T_ is _LFOP_ 1 _,_ Meas-satisfiable. ■ 

## _**4.4.1 Semantical Consequences**_ 

In the modal-like context of the probability logic _LFOP_ 1, determining the semantical counterpart of the relation of syntactical consequence can be ambiguous (Melvin Fitting (1942) analyzed this dichotomy for modal logics in [3]): 

4.4 Soundness and Completeness 

117 

- _T_ |= _α_ , if in every world _w_ in which all formulas from the set _T_ are satisfied, _w_ |= _α_ , or 

- _T_ |= _α_ , if for every model **M** in which all formulas from the set _T_ are valid, **M** |= _T_ . 

The relation of syntactical consequence introduced in Definition 4.6 corresponds to the latter option, in which, according to Fitting, members of the set of formulas _T_ can be seen as logical truths. Now, following Theorem 3.7, we can prove 

**Theorem 4.5** _Let T be a set of formulas, and α a formula. Then:_ 

**==> picture [83 x 10] intentionally omitted <==**

_Proof_ The only specific case concerns the application of the necessitation rule: 

⊢ _α T_ ⊢ _P_ ≥1 _α_ (by Rule 3). 

Since _α_ is a _AxLFOP_ 1 -theorem, by Theorem 4.4, for every world _w_ from any _LFOP_ 1 _,_ Meas-model **M** = ⟨ _W, D, I, Prob_ ⟩, _w_ |= _α_ , and _μ(w)(_ [ _α_ ] _)_ = 1. Thus, **M** |= _P_ ≥1 _α_ . It follows that for every _LFOP_ 1 _,_ Meas-model **M** , if **M** |= _T_ , then **M** |= _P_ ≥1 _α_ . ■ 

## _**4.4.2 Completeness for Other Classes of Measurable First-Order and Propositional Models**_ 

The classes of models 

- _LPFOP_ 1 _,_ Meas _,_ All, 

- _LFOP_ 1 _,_ Meas _,σ_ , and 

- _LFOP_ 1 _,_ Meas _,_ Neat 

can be defined similarly as in Sect. 3.1.2. _LFOP_ 1 can be restricted to the propositional logic _LPP_ 1 with iterations of probability operators so that we can consider the classes of models _LPP_ 1 _,_ Meas, _LPP_ 1 _,_ Meas _,_ All, _LPP_ 1 _,_ Meas _,σ_ , and _LPP_ 1 _,_ Meas _,_ Neat. For all those classes of models the corresponding strong completeness theorems can be proved in the same way as in the Sects. 3.4.4 and 4.4. The same holds for _LFOP_ 2, the first orderprobabilitylogicwithoutiterationsofprobabilityoperators(thatgeneralizedthe propositional logic _LPP_ 2), and the corresponding classes of models _LFOP_ 2 _,_ Meas _,_ All, _LFOP_ 2 _,_ Meas _,σ_ , and _LFOP_ 2 _,_ Meas _,_ Neat. 

The language of _LFOP_ 1 can be further extended to involve conditional probability operators of the forms _CP_ ≥ _s(α, β)_ and _CP_ ≤ _s(α, β)_ with the intended meaning “the conditional probability of _α_ given _β_ is at least _s_ ”, and “at most _s_ ”, respectively. Complete axiom systems for the first order logics _LFOCP_ 2 without iterations of conditional probability operators, and _LFOCPE_ 1 with iterations and with the symbol 

4 Probability Logics with Iterations of Probability Operators 

118 

of equality, are given in [11, 12], while the propositional counterparts are analyzed in [10](withnonstandard-valuedprobabilities),[8](coherentconditionalprobabilities), and [14] (higher order conditional probabilities). 

## **4.5 Modal Logics Versus Probability Logics** 

Semantics of modal and probability formulas is given using models with possible worlds, i.e., modal and probability Kripke models, respectively. The main difference between the definitions of those models concerns accessibility relation between worlds which in the modal case is described in binary terms: two worlds either are connected, or they are not connected. On the other hand, probability Kripke models give more refined quantitative characterization in the sense that worlds are connected with some probability. Beside that distinction the two approaches coincide which gives us opportunity to use ideas and results about modal logics in the probability logics framework. In Sect. 4.7 we present a logic involving both modal and probability operators and analyze their relationship. 

_Example 4.3_ Let us consider the well known Barcan formula of the first order modal logic: 

**==> picture [136 x 10] intentionally omitted <==**

It is proved that **BF** holds in the class of all first-order fixed domain modal models, and that it is independent from the other first order modal axioms [6, 7]. However, the behavior of the probabilistic analogon of that formula: 

**==> picture [159 x 10] intentionally omitted <==**

is quite different. 

First, if _s_ = 0, **BF** (0) is valid, because _P_ ≥0 _(_ ∀ _x)α(x)_ always holds since probability functions are nonnegative. 

Next, suppose that 0 _< s <_ 1. Let us consider the _LFOP_ 1 _,_ Meas-model **M** = ⟨ _W, D, I, Prob_ ⟩ such that: 

- _W_ = { _w_ 1 _, w_ 2 _, w_ 3 _, w_ 4}, 

- _D_ = { _d_ 1 _, d_ 2}, 

- _(_ **M** _, w_ 1 _)_ ̸|= _P(d_ 1 _)_ , _(_ **M** _, w_ 1 _)_ ̸|= _P(d_ 2 _)_ , _(_ **M** _, w_ 2 _)_ |= _P(d_ 1 _)_ , _(_ **M** _, w_ 2 _)_ ̸|= _P(d_ 2 _)_ , 

- _(_ **M** _, w_ 3 _)_ |= _P(d_ 1 _)_ , _(_ **M** _, w_ 3 _)_ |= _P(d_ 2 _)_ , and 

- _(_ **M** _, w_ 4 _)_ ̸|= _P(d_ 1 _)_ , _(_ **M** _, w_ 4 _)_ |= _P(d_ 2 _)_ , 

- _μ(w_ 1 _)(_ { _w_ 1} _)_ = 1 − _(s_ + _n_[1] _[)]_[,] _[μ(][w]_[1] _[)(]_[{] _[w]_[2][}] _[)]_[=] _n_ 1[,] _[μ(][w]_[1] _[)(]_[{] _[w]_[3][}] _[)]_[=] _[s]_[−] _n_[1][,][and] _μ(w_ 1 _)(_ { _w_ 4} _)_ = _n_[1][.] 

Then: 

4.5 Modal Logics Versus Probability Logics 

119 

- _(_ **M** _, w_ 1 _)_ |= _(_ ∀ _x)P_ ≥ _sP(x)_ , since _μ(w_ 1 _)(_ { _w_ : _w_ |= _P(d_ 1 _)_ } _)_ = _μ(w_ 1 _)(_ { _w_ 2 _, w_ 3} _)_ = _s_ , and _μ(w_ 1 _)(_ { _w_ : _w_ |= _P(d_ 2 _)_ } _)_ = _μ(w_ 1 _)(_ { _w_ 3 _, w_ 4} _)_ = _s_ , and 

- _(_ **M** _, w_ 1 _)_ ̸|= _(_ ∀ _x)P(x)_ , _(_ **M** _, w_ 2 _)_ ̸|= _(_ ∀ _x)P(x)_ , and _(_ **M** _, w_ 4 _)_ ̸|= _(_ ∀ _x)P(x)_ , whilst _(_ **M** _, w_ 3 _)_ |= _(_ ∀ _x)P(x)_ . 

Since 

• _μ(w_ 1 _)(_ { _w_ 3} _)_ = _s_ − _n_[1][, and] 

- _(_ **M** _, w_ 1 _)_ ̸|= _P_ ≥ _s(_ ∀ _x)P(x)_ 

it follows that 

**==> picture [77 x 10] intentionally omitted <==**

Finally, let _s_ = 1 and **M**[′] = ⟨ _W, D, I, Prob_ ⟩ be the following infinitary _LFOP_ 1 _,_ Measmodel with a constant countable domain: 

- _W_ = { _w_ 0 _, w_ 1 _, w_ 2 _, . . . , wn, . . ._ }, 

- _D_ = { _d_ 0 _, d_ 1 _, d_ 2 _, . . . , dn, . . ._ }, 

- for every _i_ , _wi_ |= _P(dj)_ iff _i_ ̸= _j_ , 

- _W (w_ 0 _)_ = _W_ , while the algebra _H(w_ 0 _)_ contains all singletons { _wi_ } = [¬ _P(di)_ ] _w_ 0 , all finite and all co-finite subsets of _W_ , and 

- _μ(w_ 0 _)_ is a finitely additive probability such that _μ(w_ 0 _)(H_[′] _)_ = 0 for every finite _H_[′] ∈ _H(w_ 0 _)_ , and _μ(w_ 0 _)(H_ " _)_ = 1 for every co-finite _H_ " ∈ _H(w_ 0 _)_ . 

Obviously, for every _w_ ∈ _W_ , _w_ ̸|= _(_ ∀ _x)P(x)_ , and _μ(w_ 0 _)(_ { _u_ : _u_ |= _(_ ∀ _x)P(x)_ } _)_ = 0. For every _d_ ∈ _D_ , the set { _w_ : _w_ |= _P(d)_ } is co-finite, and _μ(w_ 0 _)(_ { _w_ : _w_ |= _P(d)_ } = 1. Thus, _w_ 0 |= _(_ ∀ _x)P_ ≥ _sP(x)_ , and _w_ 0 ̸|= **BF** _(_ 1 _)_ . 

Here, the fact that all finite sets have the zero measure (from _w_ 0) makes the key difference in comparison to modal logics. Namely: 

- in the modal framework the left hand side of **BF** says that for every element of the domain _d_ , the formula _α(d)_ holds necessarily, i.e., in every accessible world, while 

- in the model **M**[′] the same _α(d)_ holds with the probability 1, but still there is a world with the zero probability in which _α(d)_ does not hold. 

So, although probability and modal logics are closely related, modal necessity (denoted by □) is a stronger notion than probability necessity (probability one, _P_ ≥1 _)_ . 

On the other hand, the inverse of **BF** is a theorem in first order modal logics, and the same holds for the inverse of **BF** ( _s_ ): 

**==> picture [165 x 10] intentionally omitted <==**

which is a theorem of _AxLFOP_ 1: 

- ⊢ _(_ ∀ _x)α(x)_ → _α(x)_ , by Axiom 3 

- ⊢ _P_ ≥1[ _(_ ∀ _x)α(x)_ → _α(x)_ ], by Rule 3 

- ⊢[ _P_ ≥ _s(_ ∀ _x)α(x)_ ] → _P_ ≥ _sα(x)_ , by Lemma 3.1.1 and Rule 1. 

- ⊢[ _P_ ≥ _s(_ ∀ _x)α(x)_ ] → _(_ ∀ _x)P_ ≥ _sα(x)_ , by Rule 2, Axiom 2 and Rule 1. 

■ 

4 Probability Logics with Iterations of Probability Operators 

120 

The assumptions about constant domains and rigidness of terms allow us to give semantics of probabilistic formulas which is similar to the objectual interpretation for first order modal logics [4]. In this case, as we illustrated in Sect. 4.4, it is possible to obtain axiomatization for _LFOP_ 1 by extending the standard first order axiom system with axioms and rules about probability operators. Furthermore, the same method can be used if the first order probability language contains the relation symbol = interpreted as equality [12]. 

The assumption about constant domains can be relaxed in the modal framework such that models with monotone domains are considered. Domains in a model are monotone if: 

- if _u_ is accessible from _w_ , then _W (w)_ ⊂ _W (u)_ . 

In the considered first order probability models there is no accessibility relation between worlds, but monotonicity can be formulated in the following way: 

- if _u_ belongs to at least one member of _H(w)_ , then _W (w)_ ⊂ _W (u)_ . 

Under such assumption it is still possible to use the same technique to axiomatize valid formulas of the first order modal models with rigid terms. On the other hand, if the assumption about rigidness of terms is discarded, classical Axiom 3 will be no more valid (the example is given in [5]). 

_Example 4.4_ Let us consider the class of probability models without the condition about rigidness of terms. Let **M** be the following model: 

- _W_ = { _w_ 1 _, w_ 2}, 

- _D(w_ 1 _)_ = _D(w_ 2 _)_ = { _d_ 1 _, d_ 2}, 

- _w_ 1 |= _P(d_ 1 _)_ , _w_ 1 ̸|= _P(d_ 2 _)_ , _w_ 2 ̸|= _P(d_ 1 _)_ , and _w_ 2 |= _P(d_ 2 _)_ , and 

- _μ(w_ 1 _)(_ { _w_ 1} _)_ = _μ(w_ 1 _)(_ { _w_ 2} _)_ = 2[1][.] 

Let _c_ be a constant symbol and _I(w_ 1 _)(c)_ = _d_ 2 i _I(w_ 2 _)(c)_ = _d_ 1. Then: 

- _μ(w_ 1 _)(_ { _w_ : _w_ |= _P(d_ 1 _)_ } _)_ = _μ(w_ 1 _)(_ { _w_ 1} _)_ =[1] 

**==> picture [8 x 5] intentionally omitted <==**

- _μ(w_ 1 _)(_ { _w_ : _w_ |= _P(d_ 2 _)_ } _)_ = _μ(w_ 1 _)(_ { _w_ 2} _)_ =[1] 

**==> picture [8 x 6] intentionally omitted <==**

- _w_ 1 ̸|= _P(c)_ , 

- _w_ 2 ̸|= _P(c)_ , and 

- _w_ 1 ̸|= _P_ ≥ 21 _[P][(][c][)]_[.] 

It follows that: 

- _w_ 1 |= _(_ ∀ _x)P_ ≥ 21 _[α(][x][)]_[, and] 

- • _w_ 1 ̸|= _(_ ∀ _x)P_ ≥ 21 _[P][(][x][)]_[ →] _[P]_[≥] 2[1] _[P][(][c][)]_[.] 

So, the classical first order axiom _(_ ∀ _x)α_ → _α(t/x)_ , where the term _t_ is free for _x_ , is not valid. ■ 

Finally, we note that our proof of completeness in Sect. 4.4 differs from the usual completeness proofs for modal logics [6, 7] since in our approach we rely on Deduction theorem. 

4.6 (Un)decidability 

121 

## **4.6 (Un)decidability** 

## _**4.6.1 The First-Order Case**_ 

Since the considered first order probability logics _LFOP_ 1 and _LFOP_ 2 contain classical first order logic, they are undecidable. Even stronger, we already noted that [1] proved that the set of valid _LFOP_ 1 _,_ Meas-formulas is not recursively enumerable. Furthermore, using a procedure due to Saul Kripke [6, 9], it can be shown that the monadic fragment[1] of _LFOP_ 1 is undecidable, too. Kripke considered a translation of classical first order formulas that contain only one binary relation symbol _P_[2] to monadic modal formulas. The translation replaces every expression of the form _P_[2] _(t_ 1 _, t_ 2 _)_ in a classical formula by ♦ _(P_ 1[1] _[(][t]_[1] _[)]_[∧] _[P]_ 2[1] _[(][t]_[2] _[))]_[,][such][that][a][classical][first] order formula is valid if and only if its translation is a valid modal formula. As the similar translation can be constructed for probability logics, the undecidability of the monadic fragment of _LFOP_ 1 follows from undecidability of the fragment of the classical first order logic with a single binary relation symbol. 

On the other hand, the monadic fragment of _LFOP_ 2 is decidable. Using the same procedure as in Sect. 3.5, it can be proved that every monadic probability sentence _A_ ∈ For _P,LFOP_ 2 can be equivalently transformed to a disjunctive normal form 

**==> picture [116 x 32] intentionally omitted <==**

where ± _P_ ≥ _si,j_ is either _P_ ≥ _si,j_ or ¬ _P_ ≥ _si,j_ , and _α[i][,][j]_ ’s are classical first order sentences. Let us consider an arbitrary disjunct _D[i]_ =[�] _[k] j_ = _[i]_ 1[±] _[P]_[≥] _[s] i,j[α][i][,][j]_[and an] _[ LFOP]_[2] _[,]_[Meas][model][2] **M** = ⟨ _W, D, I, H, μ_ ⟩ such that **M** |= _D[i]_ . We can suppose, without the loss of generality, that all quantifiers in _D[i]_ refer to different variables. Let _mi_ be the number of different variables in _D[i]_ . In every world from _W_ holds exactly one conjunction of the form ∧ _[k] j_ = _[i]_ 1[±] _[ α][i][,][j]_[.] 

It is well known that a classical monadic formula with _m_ variables is satisfiable if and only if it is satisfiable in a model of cardinality 2 _[m]_ . For every world _w_ ∈ _W_ we consider a classical first order model _w_[′] = ⟨ _D(w_[′] _), I(w_[′] _)_ ⟩ such that _D(w_[′] _)_ contains 2 _[m]_ elements and _I(w_[′] _)_ |= ∧ _[k] j_ = _[i]_ 1[±] _[α][i][,][j]_[ if and only if] _[ w]_[ |= ∧] _[k] j_ = _[i]_ 1[±] _[α][i][,][j]_[. For the model] **[ M]** we can construct a model **M**[′] = ⟨ _W_[′] _, D_[′] _, I_[′] _, H_[′] _, μ_[′] ⟩ whose worlds are the considered classical first order models with the domains of the cardinality 2 _[m]_ . For every _H_ 1 ∈ _H_ , we can consider _H_ 1[′][∈] _[H]_[′][such][that] _[H]_ 1[′][=][{] _[w]_[′][:] _[w]_[∈] _[H]_[1][}][,][while] _[μ]_[′] _[(][H]_ 1[′] _[)]_[=] _[μ(][H]_[1] _[)]_[.] It follows that **M**[′] |= _D[i]_ if and only if **M** |= _D[i]_ . Let _d_ 1 _, d_ 2 _, . . . , d_ 2 _[m]_ denote the elements in the domains of worlds from _M_[′] . Let _c_ 1 _, c_ 2 _, . . . , c_ 2 _[m]_ be a sequence of 

> 1The formal language of the monadic fragment of first order logic contains only relation symbols of arity 1. 

> 2Since there is no iterations of probability operators, instead of a function _Prob_ in an _LFOP_ 1 _,_ Measmodels, it is enough to specify an algebra _H_ and a probability measure _μ_ , as in Chap. 3. 

4 Probability Logics with Iterations of Probability Operators 

122 

2 _[m]_ new constant symbols. The definition of **M**[′] is extended so that for every _w_[′] , _I(w_[′] _)(ci)_ = _di_ . For every _α[i][,][j]_ we consider a formula # _α[i][,][j]_ without quantifiers which contains variable-free formulas only. Namely, we replace every universal quantifier by a conjunction, and every existential quantifier by a disjunction of variable-free formulas. For example, 

**==> picture [231 x 13] intentionally omitted <==**

Since domains of worlds from **M**[′] are finite, for every _w_[′] ∈ _W_[′] , _w_[′] |= _α[i][,][j]_ if and only if _w_[′] |= # _α[i][,][j]_ . Thus, 

**==> picture [201 x 32] intentionally omitted <==**

Finally, variable-free formulas can be treated as propositional formulas, and in this way the problem PSAT for the monadic fragment of For _P,LFOP_ 2 is reduced to the decidable problem of satisfiability of the For _LPP_ 2 -formulas. 

Decidability of some fragments of the first order logics _LFOCP_ 2 and _LFOCPE_ 1 with conditional probability operators, is discussed in [11, 12]. 

## _**4.6.2 The Propositional Case**_ 

To prove decidability of the propositional _LPP_ 1-logic we follow the approach for _LPP_ 2 from Sect. 3.5. However, the situation is a little bit more complicated here since in _LPP_ 1-logic iterations of probability operators are allowed. So, decidability for _LPP_ 1 will be proved in two steps: 

- first, we show that an _LPP_ 1-formula is satisfiable iff it is satisfiable in a model with a finite[3] (and bounded by a function of the length of the formula) number of worlds, and 

- second, we have to reduce the satisfiability problem in those finite models to decidable linear programming problem. 

Note that in the propositional case we do not need domains as in Definition 4.1, so the models from the class _LPP_ 1 _,_ Meas are of the form ⟨ _W, I, Prob_ ⟩, where _I_ assigns propositional valuations to worlds from _W_ . 

> 3Note that, while in the modal framework this is enough to prove decidability, since for every _k_ ∈ N there are only finitely many modal models with _k_ worlds, this is not the case for probability logics, i.e., since probability models involve probabilities, for every finite set of _k_ worlds, there are uncountable many probability measures defined on them, and uncountably many models with _k_ worlds. 

4.6 (Un)decidability 

123 

**Theorem 4.6** _If a formula α is LPP_ 1 _,_ Meas _-satisfiable, then it is satisfied in an LPP_ 1 _,_ Meas _-model with a finite number of worlds. The number of worlds in that model is at most_ 2[len] _[(α)] ._ 

_Proof_ We will use the method of filtration [7]. Assume that _w_ |= _α_ , where _w_ is a world from an _LPP_ 1 _,_ Meas-model **M** = ⟨ _W, I, Prob_ ⟩. Let Subf _(α)_ denote the set of all subformulas of _α_ , and _k_ = |Subf _(α)_ |. Let ≈⊂ _W_ × _W_ denote the equivalence relation such that _w_ ≈ _u_ iff for every _β_ ∈ Subf _(α)_ , _w_ |= _β_ iff _u_ |= _β_ . The quotient set _W/_ ≈ is finite with the cardinality at most 2[|][Subf] _[(α)]_[|] . From every class _Ci_ we choose an element and denote it _wi_ . We consider the model **M**[∗] = ⟨ _W_[∗] _, Prob_[∗] _, I_[∗] ⟩, where: 

- _W_[∗] = { _wi_ }, 

- _Prob_[∗] 

- _W_[∗] _(wi)_ = { _wj_ ∈ _W_[∗] : _(_ ∃ _u_ ∈ _Cwj )u_ ∈ _W (wi)_ } 

- _H_[∗] _(wi)_ is the powerset P _(W_[∗] _(wi))_ , 

- _μ_[∗] _(wi)(_ { _wj_ } _)_ = _μ(wi)(Cwj_ ∩ _W (wi))_ , and for any _D_ ∈ _H_[∗] _(wi)_ , _μ_[∗] _(wi)(D)_ = � _wj_ ∈ _D[μ]_[∗] _[(][w][i][)(]_[{] _[w][j]_[}] _[)]_[,] 

- _I_[∗] _(wi)(p)_ = _I(wi)(p)_ , for every primitive proposition _p_ . 

It is straightforward to show that **M**[∗] is an _LPP_ 1 _,_ Meas-model. For example, for every _wi_ , _μ_[∗] _(wi)_ is a finitely additive probability measure, since 

**==> picture [316 x 26] intentionally omitted <==**

Now, we can prove that for every _β_ ∈ Subf _(α)_ , _(_ **M** _, w)_ |= _β_ iff _β_ is satisfied in the world _wi_ which represents _Cw_ in **M**[∗] . If _β_ is a primitive proposition, _(_ **M** _, w)_ |= _β_ iff for _wi_ ∈ _Cw_ , _(_ **M** _, wi)_ |= _β_ iff _(_ **M**[∗] _, wi)_ |= _β_ . The cases related to ∧ and ¬ can be proved as usual. Finally, let _β_ = _P_ ≥ _sγ_ . Then, _(_ **M** _, w)_ |= _P_ ≥ _sγ_ iff for _wi_ ∈ _Cw_ , _(_ **M** _, wi)_ |= _P_ ≥ _sγ_ iff 

**==> picture [147 x 82] intentionally omitted <==**

iff **M**[∗] _, wi_ |= _P_ ≥ _sγ_ . 

Finally, since the number of different classes in _W/_ ≈ is at most 2[|][Subf] _[(α)]_[|] ≤ 2[len] _[(α)]_ , the same holds for the number of worlds in **M**[∗] . ■ 

As we noted above, there is uncountable many finite _LPP_ 1 _,_ Meas-models with no more than 2[len] _[(α)]_ worlds, so Theorem 4.6 does not directly imply decidability of 

4 Probability Logics with Iterations of Probability Operators 

124 

the PSAT problem for _LPP_ 1 _,_ Meas. However, we can again use a reduction to linear programming to solve PSAT in a finite number of steps, but the role which atoms have in Chap. 3, will be played here by conjunctions of subformulas of the considered formula. 

**Theorem 4.7** _The PSAT problem for LPP_ 1 _-formulas is decidable._ 

_Proof_ Let 

**==> picture [111 x 10] intentionally omitted <==**

denote the set of all subformulas of _α_ , and let ± _βi_ denote _βi_ or ¬ _βi_ . In every world _w_ in every model **M** exactly one of the formulas of the form 

**==> picture [92 x 10] intentionally omitted <==**

For every _l_ ≤ 2 _[k]_ we will consider _l_ formulas of the above form such that 

- The chosen formulas are not necessarily different, but they are propositionally consistent, i.e., we consider only formulas _δw_ such that there is no different conjuncts _β_ and ¬ _β_ appearing in _δw_ . 

- At least one then must contain the examined formula _α_ . 

Using probabilistic constraints (i.e., formulas of the form _P_ ≥ _sβ_ , ¬ _P_ ≥ _sβ_ ) from the formulas _δw_ we shall examine whether there is an _LPP_ 1 _,_ Meas-model **M** with _l_ which contains a world _w_ satisfying _α_ . We do not try to determine probabilities precisely. Rather, we just check whether there are probabilities such that probabilistic constraints are satisfied in the corresponding world. To do that, for every world _wi_ , _i < l_ , we consider a system of linear equalities and inequalities of the form (we write _β_ ∈ _δw_ to denote that _β_ occurs positively in the top conjunction of _δw_ , i.e., if _δw_ can be seen as ∧ _iδi_ , then for some _i_ , _β_ = _δi_ ): 

**==> picture [196 x 107] intentionally omitted <==**

The first two rows correspond to the general constraints: the probability of the set of all worlds must be 1, while the probability of every measurable set of worlds must be nonnegative. The last two rows correspond to the probabilistic constraints, because 

125 

4.6 (Un)decidability 

**==> picture [143 x 26] intentionally omitted <==**

Such a system is solvable iff there is a probability _μ(wi)_ satisfying all probabilistic constraints that appear in _δwi_ . Note that there are finitely many such systems that can be solved in a finite number of steps. 

If the above test is positively solved there is an _LPP_ 1 _,_ Meas-model in which for every world _wi_ , _wi_ |= _δwi_ . Since _α_ belongs to at least one of the formulas _δwi_ , we have that _α_ is satisfiable. If the test fails, and there is another possibility of choosing _l_ and/or the set of _l_ formulas _δw_ , we continue with the procedure, otherwise we conclude that _α_ 

It is easy to see that the procedure terminates in a finite number of steps. Thus, the problem PSAT for the class _LPP_ 1 _,_ Meas is decidable. Since |= _α_ iff ¬ _α_ is not satisfiable, the _LPP_ 1 _,_ Meas-validity problem is also decidable. ■ 

## **4.7 A Discrete Linear-Time Probabilistic Logic** 

In this section we provide a look at a logic in which the probability and the modal (i.e., temporal) operators are mixed, so that probabilistic reasoning is enriched with temporal features [13]. The temporal part of the logics is a standard discrete lineartime logic LTL [2, 20], where the flow of time is isomorphic to natural numbers, i.e., each moment of time has a unique possible future, while the corresponding language contains the “next” operator (⃝) and the reflexive strong “until” operator (U), (the operators “sometime” F and “always” G are definable: F _α_ = ⊤U _α_ and G _α_ = ¬F¬ _α_ ). Similarly as above, nesting of the probabilistic and temporal operators is important and we will start from the logic _LPP_ 1. A first-order branching time counterpart is presented in [17]. 

In our logic, denoted _LPP_[LTL] 1 , the probabilistic operators quantify events along a single time line. It allows us to express sentences such as “(according to the current set of information) the probability that, sometime in the future, _α_ is true is at least _s_ ”. And, as the knowledge can evolve during the time, the probability of _α_ might change too. As we noted in Sect. 4.5, the operators “sometime” and “always” can be seen as two extreme cases of probabilistic quantification of the future time instants definable by formulas. We may try to motivate the proposed semantics in the following way. 

_Example 4.5_ A suitable representation of all possible outcomes of an infinite sequence of probabilistic experiments (let us say that experiments _A_ and _B_ are permanently repeated resulting in _a_ or ¬ _a_ , and _b_ or ¬ _b_ , respectively) could be an infinite tree, where every branch corresponds to a possible realization of the sequence of the experiments, and every time instant is described in the form ± _a,_ ± _b_ depending on obtaining (or not obtaining) _a_ and _b_ in the corresponding experiment. We might be interested in probabilistic properties that hold for all branches. In that case we can reason about an arbitrary branch and need ability to express probabilities of events along it, for example that the probability of the event _a_ is at least _s_ , or some more 

126 

4 Probability Logics with Iterations of Probability Operators 

complicated conditions, like that in every time instant, if the probability of _a_ is less than _r_ , then _b_ must hold forever. ■ 

The set For _LPP_ LTL1 of formulas is defined inductively as the smallest set containing primitive propositions and closed under formation rules: 

- if _α_ and _β_ are formulas, then 

- ¬ _α_ , _α_ ∧ _β_ , 

- _P_ ≥ _sα_ , and for every _s_ ∈[0 _,_ 1]Q, 

- ⃝ _α_ ( _α_ holds in the next moment), and _α_ U _β_ ( _α_ holds until _β_ becomes true) 

are formulas. 

We will use the following notational definition: 

- ⃝[0] _α_ = _α_ , and ⃝ _[i]_[+][1] _α_ = ⃝⃝ _[i] α_ for _i_ ≥ 0, 

- F _α_ = ⊤U _α_ , i.e., _α_ is true or will be true in a future moment, 

- G _α_ = ¬F¬ _α_ , i.e., _α_ is true or will be always true, and 

- if _T_ = { _α_ 1 _, α_ 2 _, . . ._ } is a set of formulas, then ⃝ _T_ denotes {⃝ _α_ 1 _,_ ⃝ _α_ 2 _, . . ._ }. 

_Example 4.6_ An example of a formula is 

**==> picture [147 x 10] intentionally omitted <==**

which can be read as “if the probability of _p_ in the next moment is at least _r_ and sometime in the future _q_ follows from _p_ with the probability less than _s_ , then the probability of _q_ will always be equal to _t_ .” ■ 

## _**4.7.1 Semantics**_ 

The semantics for _LPP_[LTL] 1 is a Kripke-style one using sequences of natural numbers as frames. Let _φ_ denote the set of primitive propositions. 

**Definition 4.8** An _LPP_[LTL] 1 - _model_ is a structure **M** = ⟨ _W, Prob, v_ ⟩ where: 

- _W_ = { _w_ 0 _, w_ 1 _, . . ._ } is a sequence of _time instants_ , 

- _Prob_ is a probability assignment which assigns to every _w_ ∈ _W_ a probability space, such that _Prob(w)_ = ⟨ _W (w), H(w), μ(w)_ ⟩, where: 

- _W (w)_ = { _wj_ : _j_ ≥ _i_ }, 

- _H(w)_ is an algebra of subsets of _W (w)_ and 

- _μ(w)_ : _H(w)_ →[0 _,_ 1] is a finitely additive probability measure. 

- _v_ : _W_ × _φ_ →{ _true, false_ }. ■ 

**Definition 4.9** Let **M** = ⟨ _W, Prob, v_ ⟩ be a _LPP_[LTL] 1 -model, _i_ ∈ N and _α_ be a formula. The _satisfiability relation_ |= is inductively defined as follows: 

4.7 A Discrete Linear-Time Probabilistic Logic 

127 

- if _p_ ∈ _φ_ is a primitive proposition, _wi_ |= _p_ if _v(wi)(p)_ = _true_ , 

- _wi_ |= ¬ _α_ if _wi_ ̸|= _α_ , 

- _wi_ |= _P_ ≥ _sα_ if _μ(wi)(_ { _wi_ + _j, j_ ≥ 0 : _wi_ + _j_ |= _α_ } _)_ ≥ _s_ , 

- _wi_ |= ⃝ _α_ if _wi_ +1 |= _α_ , 

- _wi_ |= _α_ ∧ _β_ if _wi_ |= _α_ and _wi_ |= _β_ . 

- _wi_ |= _α_ U _β_ if there is an integer _j_ ≥ 0 such that _wi_ + _j_ |= _β_ , and for every _k_ ∈ N such that 0 ≤ _k < j_ , _wi_ + _k_ |= _α_ . ■ 

We concern a reflexive, strong version of the until operator, i.e., if _α_ U _β_ holds in a time instant, _β_ must eventually hold. In the above definition the future includes the present, so that: 

- _wi_ |= F _α_ if there is _j_ ≥ 0 such that _wi_ + _j_ |= _α_ , and 

- _wi_ |= G _α_ if for every _j_ ≥ 0, _wi_ + _j_ |= _α_ . 

Also, the present time instant is included when the probability of formulas are considered. All the presented results then can be proved with essentially no change if we use the temporal and probabilistic operators referring to the strict future that does not concern the present. 

Again, we will consider _measurable_ models only, i.e., the class _LPP_[LTL] 1 _,_ Meas[of all] _LPP_[LTL] 1 -models such that for every _wi_ ∈ _W_ the set _H(wi))_ = {[ _α_ ] _wi_ : _α_ ∈ _ForLPP_ LTL1[}][,] where [ _α_ ] _wi_ = { _wi_ + _j_ : _j_ ≥ 0 _, wi_ + _j_ |= _α_ }. 

The notions of _satisfiable_ and _valid_ formulas and _satisfiable sets_ of formulas are 4.2.2. 

Note that, similarly to the probabilistic logics, compactness does not hold for LTL. For example, we can consider the set of temporal formulas of the form 

{¬G _α_ } ∪{⃝ _[i] α_ : _i_ ∈ N} 

which is unsatisfiable but finitely satisfiable, similarly to the set considered in Sect. 3.3. As a consequence, in the next section we will introduce another infinitary rule which eliminates possible inconsistent sets of temporal formulas (Rule 3). 

## _**4.7.2 Axiomatization**_ 

An axiomatization _AxLPP_ LTL1 that characterizes the set of all _LPP_[LTL] 1 _,_ Meas[-valid formulas] extends the system _AxLPP_ 2 (having in mind that instances of the axiom schemas and rules must obey the syntactical rules for _LPP_[LTL] 1 ) with the following axiom schemas: 

8. ⃝ _(α_ → _β)_ → _(_ ⃝ _α_ →⃝ _β)_ 

9. ¬ ⃝ _α_ ↔⃝¬ _α_ 

10. _α_ U _β_ ↔ _β_ ∨ _(α_ ∧⃝ _(α_ U _β))_ 

11. _α_ U _β_ → _Fβ_ 

12. G _α_ → _P_ ≥1 _α_ 

4 Probability Logics with Iterations of Probability Operators 

128 

while the inference rules should be rewritten in the following form: 

1. from _α_ and _α_ → _β_ infer _β_ 

2. from _α_ infer ⃝ _α_ 

3. from _γ_ →¬ _((_[�] _[i] k_[−] =[1] 0[⃝] _[k][α)]_[ ∧⃝] _[i][β)]_[ for all] _[ i]_[ ≥][0, infer] _[ γ]_[→¬] _[(α]_[U] _[β)]_ 4. from _β_ →⃝ _[m] P_ ≥ _s_ − 1 _k[α]_[, for any] _[ m]_[ ≥][0, and for every] _[ k]_[≥][1] _s_[, infer] _[ β]_[→⃝] _[m][P]_[≥] _[s][α]_[.] 

The main novelty in _AxLPP_ LTL1 concerns axioms about temporal reasoning (the axioms 8 and 9 are the usual axioms for the next operator ⃝, as well as the axioms 10 and 11 for the until operator) and mixing of probabilistic and temporal reasoning (Axiom 12). There are two infinitary inference rules: 3 and 4. The former one characterizes the until operator. The temporal part of _AxLPP_ LTL1 offers possibility to prove extended completeness which cannot be proved using finitary means. 

In this framework we can use the Definition 4.6 of deductions and consistency. Modifications of _AxLPP_ LTL1 according to ideas presented in the previous sections could produce the corresponding axiomatic systems for a first order logic for reasoning about discrete linear time and probability. Also, we can specify additional relationships between the flow of time and the probability measures by adding new axioms. 

_Example 4.7_ The formula ¬ _α_ → _(P_ ≥ _sα_ →⃝ _P_ ≥ _sα)_ , considered as an additional axiom scheme, characterizes models with the property that if a formula does not hold in a time instant, then in the next time instant its probability will be not decreased. ■ 

## **4.7.2.1 Completeness and Decidability** 

The proof of extended completeness again follows the ideas given in the previous sections, so we only outline the main new details. 

**Theorem 4.8** (Strong completeness theorem for _LPP_[LTL] 1 _,_ Meas[)] _[A set T][of formulas is] AxLPP_ LTL1 _[-consistent iff it is LPP]_ 1[LTL] _,_ Meas _[-satisfiable.]_ 

_Proof_ We start with Deduction theorem and consider the temporal part only. For example, assume that _T , δ_ ⊢ _γ_ →¬ _(α_ U _β)_ is obtained by Rule 3. Then: 

1. _T , δ_ ⊢ _γ_ →¬ _((_[�] _[i] k_[−] =[1] 0[⃝] _[k][α)]_[ ∧⃝] _[i][β)]_[, for] _[ i]_[ ≥][0,] 2. _T_ ⊢ _δ_ → _(γ_ →¬ _((_[�] _[i] k_[−] =[1] 0[⃝] _[k][α)]_[∧⃝] _[i][β))]_[, for] _[ i]_[ ≥][0, by the induction hypothesis,] 

3. _T_ ⊢ _(δ_ ∧ _γ )_ →¬ _((_[�] _[i] k_[−] =[1] 0[⃝] _[k][α)]_[ ∧⃝] _[i][β)]_[, for] _[ i]_[ ≥][0,] 

4. _T_ ⊢ _(δ_ ∧ _γ )_ →¬ _(α_ U _β)_ , by Rule 3, 

5. _T_ ⊢ _δ_ → _(γ_ →¬ _(α_ U _β))_ . 

The axioms and rules imply some auxiliary statements ( _T_ denotes a consistent set of formulas): 

4.7 A Discrete Linear-Time Probabilistic Logic 

129 

1. the following inference rule is derivable: From _β_ →⃝ _[i] α_ for all _i_ ≥ 0, infer _β_ → _Gα_ , 

2. ⊢ G _α_ ↔ _α_ ∧⃝G _α_ , 

3. ⊢ G ⃝ _α_ ↔⃝G _α_ , 

4. ⊢ _(_ ⃝ _α_ →⃝ _β)_ →⃝ _(α_ → _β)_ , 

5. ⊢⃝ _(α_ ∧ _β)_ ↔ _(_ ⃝ _α_ ∧⃝ _β)_ , 

6. ⊢⃝ _(α_ ∨ _β)_ ↔ _(_ ⃝ _α_ ∨⃝ _β)_ , 

7. G _α_ ⊢⃝ _[i] α_ for every _i_ ≥ 0, 

8. if ⊢ _α_ , then ⊢ G _α_ , 

9. if _T_ ⊢ _α_ , where _T_ is a set of formulas, then ⃝ _T_ ⊢⃝ _α_ . 

10. for _j_ ≥ 0, ⃝ _[j] β,_ ⃝[0] _α, . . . ,_ ⃝ _[j]_[−][1] _α_ ⊢ _α_ U _β_ , 

11. For any formula _α_ , either _T_ ∪{ _α_ } is consistent or _T_ ∪{¬ _α_ } is consistent. 

12. If _γ_ →¬ _(α_ U _β)_ ∈ _T_ , then there is _j_ 0 ≥ 0 such that _T_ ∪{ _γ_ →¬ _((_[�] _k[j]_[0] =[−] 0[1][⃝] _[k][α)]_[∧] ⃝ _[j]_[0] _β)_ } is consistent. 

13. If ¬ _(α_ →⃝ _[m] P_ ≥ _sβ)_ ∈ _T_ ,thenthereis _j_ 0 _>_[1] _s_[suchthat] _[T]_[∪{] _[α]_[→¬⃝] _[m][P]_[≥] _[s]_[−] _j_[1] 0 _[β]_[}] is consistent. 

For example, the statement (10) follows in the following way. Assume ⊢ _α_ . By application of Rule 2, we get ⊢⃝ _[k] α_ , for every _k_ ∈ _ω_ . We obtain ⊢ G _α_ by the derivable rule (1). From Axiom 12 and by application of Modus Ponens, we have ⊢ _P_ ≥1 _α_ . 

Then we can show that every consistent set _T_ of formulas can be extended to a maximal consistent set. Let _α_ 0, _α_ 1, …be an enumeration of all formulas. A maximal consistent extension _T_ of _T_ can be obtained as follows: 

1. _T_ 0 = _T_ . 

2. For every _i_ ≥ 0 if _Ti_ ∪{ _αi_ } is consistent, then _Ti_ +1 = _Ti_ ∪{ _αi_ }. Otherwise, if _αi_ is of the form _γ_ →¬ _(α_ U _β)_ , then _Ti_ +1 = _Ti_ ∪{¬ _αi, γ_ →¬ _((_[�] _k[j]_[0] =[−] 0[1][⃝] _[k][α)]_[ ∧⃝] _[j]_[0] _[β)]_[}] for some _j_ 0 ≥ 0 such that _Ti_ +1 is consistent. Otherwise, _αi_ is of the form _γ_ → ⃝ _[m] P_ ≥ _sβ_ , then _Ti_ +1 = _Ti_ ∪{¬ _αi, γ_ →¬ ⃝ _[m] P_ ≥ _s_ − _j_ 10 _[β]_[}][for][some] _[j]_[0] _[>]_[0][such] that _Ti_ +1 is consistent. Otherwise, _Ti_ +1 = _Ti_ ∪{¬ _αi_ }. 

3. _T_ =[�][∞] _i_ =0 _[T][i]_[.] 

For a maximal consistent extension _T_ of a consistent set _T_ of formulas we define the canonical model **M** _T_ = ⟨ _W, Prob, v_ ⟩ such that: 

- _W_ = _w_ 0 _, w_ 1 _, . . ._ , _w_ 0 = _T_ , and for _i >_ 0, _wi_ = { _α_ : ⃝ _α_ ∈ _wi_ −1}, 

- for _i_ ≥ 0, _Prob(wi)_ = ⟨ _W (wi), H(wi), μ(wi)_ ⟩ is defined as follows: 

- _W (wi)_ = { _wi_ + _j_ : _j_ ≥ 0}, 

- _H(wi)_ = {{ _wi_ + _j_ : _j_ ≥ 0 _, α_ ∈ _wi_ + _j_ }}, 

- for _μ(wi)(_ { _wi_ + _j_ : _j_ ≥ 0 _, α_ ∈ _wi_ + _j_ } _)_ = sup _s_ { _P_ ≥ _sα_ ∈ _wi_ }, 

- for every primitive proposition _p_ ∈ _φ_ , and every _wi_ ∈ _W_ , _v(wi)(p)_ = ⊤ iff _p_ ∈ _wi_ . 

First of all, we can prove that for every _i_ ≥ 0, _wi_ is a maximal consistent set. By hypothesis, _w_ 0 is maximal and consistent. Suppose that _wi_ +1 is not maximal. There is a formula _α_ such that { _α,_ ¬ _α_ }∩ _wi_ +1 = ∅. Consequently, {⃝ _α,_ ⃝¬ _α_ }∩ _wi_ = ∅. We 

4 Probability Logics with Iterations of Probability Operators 

130 

obtain that {⃝ _α,_ ¬⃝ _α_ }∩ _wi_ = ∅ which is in contradiction with the maximality of _wi_ . Suppose that _wi_ +1 is not consistent, i.e., that _wi_ +1 ⊢ _α_ ∧¬ _α_ . Then, _wi_ ⊢⃝ _(α_ ∧¬ _α)_ , and _wi_ ⊢⃝ _α_ ∧¬ ⃝ _α_ which is in contradiction with consistency of _wi_ . 

Then, similarly as in the previous sections, we can show that **M** _T_ is an _LPP_[LTL] 1 _,_ Meas[-] model such that for all _wi_ and _α_ , _α_ ∈ _wi_ iff _wi_ |= _α_ . For example, if _α_ = ⃝ _β_ , we have _wi_ |= _α_ iff _wi_ +1 |= _β_ iff _β_ ∈ _wi_ +1 iff _α_ ∈ _wi_ (by the construction of _wi_ +1). ■ 

For the previously presented logics as the first step in the proofs of their decidability we have used some kind of the filtration technique which helps as to show that every formula is satisfiable iff it is satisfiable in a finite model. The problem is that the filtration cannot be used here since the _LPP_[LTL] 1 _,_ Meas[-models are (by their definition)] infinite. However, we can show (following the ideas presented in [20]) that a formula is satisfiable if and only if it is satisfiable in a model such that the sequence of time instants of the model has a finite initial sequence of time instants followed by another finite sequence of time instants, which permanently repeats and in that way forms the rest of the whole time-line. The lengths of both sequences are bounded by functions of the size of the considered formula. The full proof of decidability and complexity of the _LPP_[LTL] 1 _,_ Meas[-satisfiability problem][can be found in [][13][]. As it is rather long, we] give only the corresponding main statements: 

**Theorem 4.9** _Every LPP_[LTL] 1 _,_ Meas _[-satisfiable formula][α][is][satisfiable][in][a][model][with] the starting sequence of time instants, followed by the sequence of time instants which permanently repeats. The length of the former sequence is_ ≤ 2[2][|] _[α]_[|] + 1 _, and the length of the later sequence is_ ≤ _(_ 2[|] _[α]_[|] + 1 _)_ × 2[|] _[α]_[|] _, where_ | _α_ | _denotes the length of α._ 

**Theorem 4.10** (Decidability and complexity for _LPP_[LTL] 1 ) _The LPP_[LTL] 1 _is decidable. The LPP_[LTL] 1 _,_ Meas _[-satisfiability problem is]_[ PSPACE] _[-hard and in nondeterministic expo-] nential time._ 

## **References** 

1. Abadi, M., Halpern, J.Y.: Decidability and expressiveness for first-order logics of probability. Inf. Comput. **112** , 1–36 (1994) 

2. Burgess, J.: Basic tense logic. In: Gabbay, D., Guenthner, F. (eds.) Handbook of Philosophical Logic, vol. II, pp. 89–133. Reidel Publishing Company, Dordrecht (1984) 

3. Garson, J.W.: Basic modal logic. In: Gabbay, D., Hogger, C., Robinson, J. (eds.) Handbook of Logic in Artificial Intelligence and Logic Programming, vol. 1, pp. 368–448. Oxford University Press Inc., New York (1993) 

4. Garson, J.W.: Quantification in modal logic. In: Gabbay, D., Guenthner, F. (eds.) Handbook of Philosophical Logic, vol. II, pp. 249–307. D. Reidel Publishing Company, Dordrecht (1984) 

5. Halpern, Joseph Y.: An analysis of first-order logics of probability. Artif. Intell. **46** , 311–350 (1990) 

6. Hughes, G.E., Cresswell, M.J.: Modal Logic. Methuen, London (1968) 

7. Hughes, G.E., Cresswell, M.J.: A Companion to Modal logic. Methuen, London (1984) 

8. Ikodinovi´c, N., Ognjanovi´c, Z.: A logic with coherent conditional probabilities. In: Godo, L. (ed.), Proceedings of the 8th European Conference Symbolic and Quantitative Approaches 

References 

131 

to Reasoning with Uncertainty ECSQARU 2005, Barcelona, Spain, 6–8 July 2005. Lecture Notes in Computer Science (Subseries: Lecture Notes in Artificial Intelligence), vol. 3571, pp. 726–736. Springer (2005) 

9. Kripke, S.: The undecidability of monadic modal quantification theory. Zeitschrift für Matematische Logik **8** , 113–116 (1962) 

10. Markovi´c, Z., Raškovi´c, M., Ognjanovi´c, Z.: A logic with approximate conditional probabilities that can model default reasoning. Int. J. Approx. Reason. **49** (1), 52–66 (2008) 

11. Miloševi´c, M., Ognjanovi´c, Z.: A first-order conditional probability logic. Logic J. Interes. Group Pure Appl. Logics **20** (1), 235–253 (2012) 

12. Miloševi´c, M., Ognjanovi´c, Z.: A first-order conditional probability logic with iterations. Publications de L’Institute Matematique, n.s. **93** (107), 19–27 (2013). http://elib.mi.sanu.ac.rs/files/ journals/publ/113/n107p019.pdf 

13. Ognjanovi´c, Z.: Discrete linear-time probabilistic logics: completeness, decidability and complexity. J. Logic Comput. **16** (2), 257–285 (2006) 

14. Ognjanovi´c,Z.,Ikodinovi´c,N.: Alogic withhigherorderconditional probabilities.Publications de L’Institute Matematique (Beograd), ns. **82** (96), 141–154 (2007).http://elib.mi.sanu.ac.rs/ files/journals/publ/102/n096p141.pdf 

15. Ognjanovi´c, Z., Raškovi´c, M.: A logic with higher order probabilities. Publications de L’Institute Matematique (Beograd), ns. **60** (74), 1–4 (1996). http://elib.mi.sanu.ac.rs/files/ journals/publ/80/n074p001.pdf 

16. Ognjanovi´c, Z., Raškovi´c, M.: Some first-order probability logics. Theor. Comput. Sci. **247** (1– 2), 191–212 (2000) 

17. Ognjanovi´c, Z., Doder, D., Markovi´c, Z.: A branching time logic with two types of probability operators. In: Benferhat, S., Grant, J. (eds.) Fifth International Conference on Scalable Uncertainty Management SUM-2011, 10–12 October 2011, Dayton, Ohio, USA. Lectuer Notes in Computer Science, vol. 6929, pp. 219–232. Springer (2011) 

18. Ognjanovi´c,Z.,Raškovi´c,M.,Markovi´c,Z.:Probabilitylogics.In:Ognjanovi´c,Z.(ed.)Zbornik radova. Subseries Logic in Computer Science, vol. 12(20), pp. 35–111. Matematiˇcki institut, Beograd (2009). http://elib.mi.sanu.ac.rs/files/journals/zr/20/n020p035.pdf 

19. Perovi´c, A., Ognjanovi´c, Z., Raškovi´c, M., Markovi´c, Z.: A probabilistic logic with polynomial weight formulas. In: Proceedings of the 5th International Symposium Foundations of Information and Knowledge Systems FoIKS 2008, Pisa, Italy, 11–15 February 2008. Lecture Notes in Computer Science, vol. 4932, pp. 239–252 (2008) 

20. Prasad Sistla, A., Clarke, E.M.: The complexity of propositional linear temporal logic. J. ACM **32** (3), 733–749 (1985) 

21. Raškovi´c, M., Ognjanovi´c, Z.: Some propositional probabilistic logics. In: Kovaˇcevi´c-Vujiˇci´c, V., Mijajlovi´c, Ž. (eds.) Proceedings of the Kurepa’s Symposium 1996, Belgrade, pp. 83–90. Scientific review 19-20 (1996) 

## **Chapter 5 Extensions of the Probability Logics LPP2 and LFOP1** 

**Abstract** We describe various extensions of logics introduced in the Chaps. 3 and 4 that concern introduction of new types of probability operators, and various ranges of probabilityfunctions(finiteranges,non-Archimedeanranges,andunorderedranges). We outline the general features of the corresponding completeness-proof techniques. We present finitary probability logics for reasoning about probability measures with fixed finite ranges, and an infinitary logic with probability functions with arbitrary (not fixed) finite ranges. We introduce logics with the additional probability operators of the form _QF_ . The intended meaning of _QFα_ is that the probability of _α_ is in _F_ . A characterization of the hierarchy of logics with _QF_ -operators is provided. We give strongly complete axiomatization for a logic with the qualitative probability operator ⪯. A probability extension of the intuitionistic logic is presented. Logics that correspond to Kolmogorov’s and de Finetti’s notions of conditional probabilities, and a logic with [0 _,_ 1]Q _(ε)_ -valued probability functions with binary operators for conditional and approximate probabilities are presented. We describe strongly complete propositional axiomatizations for logics with linear and polynomial weight formulas. We consider axiomatization of probability functions with unordered ranges, and illustrate that using _p_ -adic valued probabilities. This Chapter covers some results from Doder et al., Publications de L’Institut Mathematique (N.S.), 87(101), 85– 96 (2010), [2], Doder and Ognjanovi´c, Probabilistic logics with independence and probabilistic support, (2015), [3], Dordevi´c et al. Arch. Math. Logic, 43, 557–563 (2004), [4], Ghilezan et al. Proceedings of the 22nd international conference on types for proofs and programs, TYPES (2016), [6], Ikodinovi´c, Some Probability and Topological Logics (2005), [7], Ikodinovi´c and Ognjanovi´c, Proceedings of the 8th European Conference Symbolic and Quantitative Approaches to Reasoning with Uncertainty, ECSQARU (2005), [8], Ikodinovi´c, J Multiple Valued Logic Soft Comput., 20(5–6), 527–555 (2013), [9], Ikodinovi´c, Int. J. Approx. Reason. 55(9), 1830–1842, 2014), [13] (Ili´c-Stepi´c, Math. Logic Q. 58(4–5), 63–280 (2012), [10], Ili´c-Stepi´c, Int. J. Approx. Reason., 55(9), 1843–1865 (2014), [14], Ili´c-Stepi´c, Ognjanovi´c, Publications de l’Institut Mathematique, N.s. tome, 95(109), 73–86 (2014), [11], Ili´c-Stepi´c and Ognjanovi´c, Studia Logica, 103, 145–174 (2015), [12], Kokkinis et al. Logic J. IGPL, 23(4), 662–687 (2015), [16], Kokkinis et al. roceedings of Logical Foundations of Computer Science International Symposium, LFCS, (2016), [17], Markovi´c et al. Math. Logic Q. 49, 415–424 (2003), [19], Markovi´c 

© Springer International Publishing AG 2016 Z. Ognjanovi´c et al., _Probability Logics_ , DOI 10.1007/978-3-319-47012-2_5 

133 

5 Extensions of the Probability Logics LPP2 and LFOP1 

134 

et al. Publications de L’Institute Matematique (N.S.), 73(87), 31–38 (2003), [20], Markovi´c et al. IPMU 2004, 443–450 (2004), [21], Miloševi´c and Ognjanovi´c, Logic J. Interest Gr. Pure Appl. Logics, 20(1), 235–25 (2012), [22], Miloševi´c and Ognjanovi´c, Publications de L’Institute Matematique, N.S., 93(107), 19–27 (2013), [23], Ognjanovi´c and Raškovi´c, J. Logic Comput., 9(2), 181–195 (1999), [25], Ognjanovi´c, Publications de L’Institute Matematique Ns., 78(92), 35–49 (2005), [26], Ognjanovi´c and Ikodinovi´c, Publications de L’Institute Matematique (Beograd), ns., 82(96), 141–154 (2007), [24], Ognjanovi´c et al. Logic J. IGPL, 16(2), 105–120 (2008), [27], Perovi´c, Some applications of the formal method in set theory, model theory, probabilistic logics and fuzzy logics, (2008), [28], Perovi´c et al. 5th International Symposium on Foundations of Information and Knowledge Systems, FoIKS 2008, Proceedings, (2008), [29], Perovi´c, et al. 11th European Conference on Logics in Artificial Intelligence, JELIA 2008, Proceedings, (2008), [30], Perovi´c, et al. Fuzzy Sets Syst., 169, 65–90 (2011), [31], Raškovi´c, J. Symb. Logic 51(3), 586– 590 (1986), [32], Raškovi´c et al. Int. J. Approx. Reason., 49(1), 52–66 (2008), [33], Savi´c et al. Proceedings of the 9th International Symposium on Imprecise Probability: Theories and Applications, ISIPTA, (2015), [34], Tomovi´c, Proceedings of the 13th European Conference Symbolic and Quantitative Approaches to Reasoning with Uncertainty ECSQARU (2015), [35]. 

## **5.1 Generalization of the Completeness-Proof Technique** 

In order to avoid the repetition of essentially the same arguments, in this section we shall present a general outline of the completeness-proof technique for probability logics with countable inference rules and denumerable sets of formulas. Here we assume that the underlying formal system allows the basic properties of the inference relation such as weakening and deduction theorem. 

Let _IR_ be an arbitrary sound infinitary inference rule of the general form 

**==> picture [80 x 24] intentionally omitted <==**

The first technical step in the completeness proof is to show that if a consistent set of formulas _T_ is incompatible with a particular conclusion of _IR_ , then there is at least one premise _ϕn_ such that _T_ ∪{¬ _ϕn_ } is consistent. The proof is essentially the same as the one presented in Lemma 3.2. 

**Lemma 5.1** _Suppose that T is a consistent set of formulas, ϕ is a formula that can be obtained from_ { _ϕn_ : _n_ ∈ N} _, and that T_ ∪{ _ϕ_ } _is inconsistent. Then there is n_ ∈ N _such that T_ ∪{¬ _ϕn_ } _is consistent._ ■ 

The second technical step in the completeness proof (the proof of the corresponding Lindenbaum theorem) is to apply the Lemma 5.1 in all iterations where the current extension _Tn_ is incompatible with the current formula _ϕ_ , provided that _ϕ_ is 

5.1 Generalization of the Completeness-Proof Technique 

135 

obtainable by some infinitary inference rule _IR_ . Using an adaptation of the proof of Theorem 3.4 we obtain the following theorem: 

**Theorem 5.1** _Every consistent set of formulas T can be extended to a maximal consistent set of formulas._ 

## **5.2 Logic** _**LPP**_ **2[Fr]** _**[(][n][)]**_ 

The logic _LPP_ 2[Fr] _[(][n][)]_ provides arguably the simplest method of resolving the noncompactness phenomenon of the logic _LPP_ 2. Namely, for the given positive integer _n_ , an _LPP_ 2 consistent set of formulas 

**==> picture [141 x 31] intentionally omitted <==**

ensures that all formulas have the probability in the set 

**==> picture [135 x 25] intentionally omitted <==**

and makes any use of the Archimedean rule in the proofs from _T_ Fr _(n)_ redundant. More precisely, the following theorem holds: 

**Theorem 5.2** _Suppose that T is a consistent set of LPP_ 2 _-formulas and that T_ ∪ _T_ Fr _(n)_ ⊢ _LPP_ 2 _ϕ. Then, there is a finite LPP_ 2 _-proof of ϕ from T_ ∪ _T_ Fr _(n)._ 

_Proof_ The standard proof technique is induction on the length of the inference. The only slightly nontrivial case is the application of the Archimedean rule. So suppose that 

**==> picture [199 x 11] intentionally omitted <==**

is an _LPP_ 2 proof of _θ_ → _P_ ≥ _sα_ from _T_ ∪ _T_ Fr _(n)_ . There is a unique _k_ ∈{0 _,_ 1 _,_ 2 _, . . . , n_ } such that _n[k]_[≤] _[s]_[ ≤] _[k]_[+] _n_[1][. By the completeness theorem for] _[ LPP]_[2][,] 

**==> picture [159 x 13] intentionally omitted <==**

and 

**==> picture [159 x 13] intentionally omitted <==**

for all _r_ ≥ _n[k]_[, so the above infinite proof can be reduced to the pair of formulas] 

**==> picture [111 x 13] intentionally omitted <==**

**==> picture [9 x 8] intentionally omitted <==**

5 Extensions of the Probability Logics LPP2 and LFOP1 

136 

In the axiomatization of _LPP_ 2[Fr] _[(][n][)]_ logics (varying _n_ produces different logics) we shall use the fact that any Fr _(n)_ is a discrete ordering, so successor and predecessor functionsaredefinedonit(theonlyexceptionsaretheendpoints0and1).If _s_ ∈ Fr _(n)_ , then its immediate successor will be denoted by _s_[+] (here 1 is excluded), while its immediate predecessor will be denoted by _s_[−] (here 0 is excluded). 

The axiomatic system _AxLPP_ 2Fr _(n)_ differs from the system _AxLPP_ 2 in the following way: 

- It has one additional axiom _P>sα_ → _P_ ≥ _s_[+] _α,_ where _s_ ∈ Fr _(n)_ \ {1}; 

- The Archimedean rule is excluded. 

Note that _AxLPP_ 2Fr _(n)_ is a finitary axiomatic system. The next lemma shows that _AxLPP_ 2Fr _(n)_ has essentially the same properties as the above introduced _LPP_ 2 set of formulas _T_ Fr _(n)_ . 

**Lemma 5.2** _Let α be a formula. Then_ 

_1._ ⊢ _P<rα_ → _P_ ≤ _r_[−] _α,_ 

_2._ ⊢ _P>rα_ ↔ _P_ ≥ _r_[+] _α,_ 

_3._ ⊢ _P_ ≤ _r_[−] _α_ ↔ _P<rα,_ 

_4._ ⊢[�] _s_ ∈Fr _(n)[P]_[=] _[s][α][,] 5._ ⊢[�][�] _denotes the exclusive disjunction. s_ ∈Fr _(n)[P]_[=] _[s][α][, where]_ 

_Proof_ It is essentially the same argument as in the proof of Theorem 5.2. All five statements are _LPP_ 2 consequences of the additional axiom schemata _P>sα_ → _P_ ≥ _s_[+] _α_ treated as a set of _LPP_ 2 formulas. By Theorem 5.2, all applications of the Archimedean rule can be replaced by finite sets of formulas, so any _LPP_ 2 proof from _P>sα_ → _P_ ≥ _s_[+] _α_ can be transformed into an _LPP_ 2[Fr] _[(][n][)]_ proof. ■ 

The completeness proofs for the classes _LPP_ 2[Fr] _,_ Meas _[(][n][)]_[,] _[LPP]_ 2[Fr] _,_ Meas _[(][n][)] ,_ All[,] _[LPP]_ 2[Fr] _,_ Meas _[(][n][)] ,σ_[,] and _LPP_ 2[Fr] _,_ Meas _[(][n][)] ,_ Neat[are similar to the corresponding proofs in the case of] _[ LPP]_[2][ logic.] Theorem 5.3 announces a property that does not hold for the infinitary systems considered before. Another difference between logics from this and the previous sections is illustrated in Example 5.1. 

**Theorem 5.3** (Compactness theorem for _LPP_ 2[Fr] _[(][n][)]_ ) _Let L be any class of models considered in this section and T be a set of formulas. If every finite subset of T is L-satisfiable, then T is L-satisfiable._ 

_Proof_ If _T_ is not _L_ -satisfiable, then it is not _AxLPP_ 2FR _(n)_ -consistent. It follows that _T_ ⊢⊥. Since the axiomatic system _AxLPP_ 2FR _(n)_ is finitary one, there must be a finite set _T_[′] ⊂ _T_ such that _T_[′] ⊢⊥. It is a contradiction because every finite subset of _T_ is both _L_ -satisfiable and _AxLPP_ 2FR _(n)_ -consistent. ■ 

_Example 5.1_ For every positive integer _n_ and Range defined as above, it is easy to construct an _LPP_ 2 _,_ Meas-model **M** = ⟨ _W, H, μ, v_ ⟩ which does not satisfy Axiom _P>sα_ → _P_ ≥ _s_[+] _α_ . For example, let _n_ = 3, and _p_ ∈ _ϕ_ 

5.2 Logic _LPP_ 2[Fr] _[(][n][)]_ 

137 

- _W_ = { _w_ 1 _, w_ 2}, 

- _H_ is the power set of _W_ 

- _μ(w_ 1 _)_ = 1 _/_ 2, _μ(w_ 2 _)_ = 1 _/_ 2 and 

- _v(w_ 1 _, p)_ = _true_ , _v(w_ 2 _, p)_ = _false_ . 

Since _μ(_ [ _p_ ] **M** _)_ = 1 _/_ 2, obviously **M** |= _P>_ 1 _/_ 3 _p_ , and **M** ̸|= _P_ ≥2 _/_ 3 _p_ , so the instance 

**==> picture [72 x 11] intentionally omitted <==**

of the considered Axiom does not hold in **M** . ■ 

Finally, decidability of the satisfiability problem for the classes of models considered in this section can be proved similarly as in the _LPP_ 2 case. The only difference is in the fact that the measures of atoms must be in the set Fr _(n)_ . Since that set is always finite, there are only finitely many possibilities for such distributions, and decidability easily follows. 

## **5.3 Logic** _**LPP**_ **2** _**[A][,][ω]**_ **[1]** _**[,]**_ **[Fin]** 

The present section offers a complete axiomatization of probability functions with arbitrary finite ranges, which substantially generalize the case of a fixed finite range treated in Sect. 5.2. 

Arguably, the most interesting challenge in the development process was to provide an adequate formal representation of the finiteness of range. 

Though the solution is not unique, the following characterization from [1] provides a nice foundation for implementation of techniques from infinitary logics and admissible set theory (for more information on infinitary logic and admissible set theory, see the corresponding sections in the introductory chapter.) 

**Theorem 5.4** _Let_ ⟨ _W, H, μ_ ⟩ _be a probability space. Then, the following statements are equivalent:_ 

_1. μ has a finite range;_ 

_2. There is a real number c from the open unit interval (_ 0 _,_ 1 _) such that_ 

**==> picture [94 x 10] intentionally omitted <==**

_for all X_ ∈ _H._ ■ 

Thecompleteaxiomatizationofthelogic _LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] presentedherewaspublished in [4]. It is a somewhat extensive modification of our early work on probability logics with probability quantifiers published in [32]. 

Throughout this section A will denote a large enough countable admissible set that contains all objects relevant for our purpose. As it is usual in infinitary logics, finitary 

5 

Extensions of the Probability Logics LPP2 and LFOP1 

138 

and infinitary formulas are treated as sets. Consequently, admissible sets are closed for Boolean combinations of formulas and countable conjunctions and disjunctions of formulas. 

The basic syntactical objects of _LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] are the countable set _Var_ of propositional variables and the countable set of probabilistic operators { _P_ ≥ _s_ : _s_ ∈[0 _,_ 1]∩A} _._ The inductive definition of the set of all _LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] -formulas is given below 

- propositional variables are _LPP_ 2 _[A][,][ω]_[[1]] _[[,]]_[Fin] 

   - 2 _[[,][ω]][[ω]]_[[1]] _[[,]]_ -formulas; 

- the set of _LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] -formulas is closed for Boolean combinations; 

- if _G_ ∈ A is a countable set of _LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] -formulas, then both[�] _G_ and[�] _G_ are _LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] -formulas. 

A standard method for formalization of De Morgan laws for infinitary logics ¬ requires introduction of the novel syntactical object _ϕ_ . The corresponding inductive definition goes as follows: 

- _p_ ¬ =def ¬ _p_ for any propositional variable _p_ ; 

- _(ϕ_ ∧ _ψ)_ ¬ =def _(ϕ_ ¬ _)_ ∨ _(ψ_ ¬ _)_ ; 

- _(ϕ_ ∨ _ψ)_ ¬ =def _(ϕ_ ¬ _)_ ∧ _(ψ_ ¬ _)_ ; 

- _(_[�] _G)_ ¬ =def � _ϕ_ ∈ _G[(][ϕ]_[¬] _[)]_[;] 

- • _(_[�] _G)_ ¬ =def � _ϕ_ ∈ _G[(][ϕ]_[¬] _[)]_[.] 

Here we consider a particular subclass of the class _LPP_ 2 _,_ Meas of all measurable probabilistic models. We denote it _LPP_ 2 _[A] ,[,]_ Meas _[ω]_[1] _[,]_[Fin][,and it contains all measurable mod-] els whose measures have finite ranges. The satisfiability relation |= generalizes the corresponding relation from Definition 3.4. The new cases are related to infinitary formulas 

- if _G_ is a finite or countable set of _ForP_ -formulas, **M** |=[�] _G_ iff for every _B_ ∈ _G_ , **M** |= _B_ , and 

- if _G_ is a finite or countable set of _ForP_ -formulas, **M** |=[�] _G_ iff there is some _b_ ∈ _G_ so that **M** |= _B_ . 

The axiomatic system _AxLPP_ 2 _A,ω_ 1 _,_ Fin contains all the axioms and rules from the system _AxLPP_ 2 , and also the following new axioms: 

7. _(_ ¬ _ϕ)_ ↔ _(ϕ_ ¬ _)_ 

8. _(_[�] _B_ ∈ _G[B][)]_[ →] _[C]_[,] _[ C]_[∈] _[G]_[,] _[ G]_[∈] _[A]_[,] _[ G]_[is a set of probability formulas] 

9.[�] _c>_ 0 � _α_ ∈ _G[(][P][>]_[0] _[α]_[ →] _[P][>][c][α][)]_[,] _[ G]_[∈] _[A]_[,] _[ G]_[ is a set of classical propositional formu-] las 

and the rule 

4. From _B_ → _C_ , for all _C_ ∈ _G_ , infer _B_ →[�] _C_ ∈ _G[C]_[,] _[G]_[is][a][set][of][probability] formulas 

introduced in [15]. In the completeness proof a result from [1] and the weak–strong model construction from [32] will be used. 

5.3 Logic _LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] 

139 

**Theorem 5.5** _An LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] _-formula ϕ is consistent iff it is satisfiable in a weak model in which every LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] _-theorem is true._ 

_Proof_ The simpler direction follows from the soundness of the axiomatic system. For the other direction, we use argument presented in Theorem 5.1 to construct a maximal consistent set _T_ that contains _ϕ_ . Then, we can follow the completeness prof for _LPP_ 2 _,_ Meas, and construct the canonical model **M** _ϕ_ . The axioms guarantee that **M** _ϕ_ is a weak model in which every _LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] -theorem is true, and that **M** _ϕ_ |= _ϕ_ iff _ϕ_ ∈ _T_ . ■ 

Note that, although in a weak model (since Axiom 9 holds) for every _ForC_ -formula _α_ the following condition is satisfied: 

**==> picture [230 x 10] intentionally omitted <==**

It may be the case that there is no single _c >_ 0 such that the condition (5.1) holds for all formulas. Thus, we will now construct the corresponding strong model, i.e., a weak model **M** which satisfies that there is a _c >_ 0 such that for every _ForC_ - formula _α_ the condition (5.1) holds. By Theorem 3.2.10 from [1] (see Theorem 5.4), measures from a strong model have finite ranges, and the model belongs to the _LPP_ 2 _[A] ,[,]_ Meas _[ω]_[1] _[,]_[Fin][-class.] 

**Theorem 5.6** _An LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] _-formula ϕ is consistent iff it is satisfiable in a strong model in which every LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] _-theorem is true._ 

_Proof_ Again, the simpler direction follows from the soundness of the axiomatic system. To prove another part of the statement we consider a language _LA_ containing 

- the following three kinds of variables 

- variables for sets ( _X_ , _Y_ , _Z_ , …), 

- variables for elements ( _x_ , _y_ , _z_ , …), 

- variables for reals from [0 _,_ 1] ( _r_ , _s_ , …), and 

- variables for positive reals greater than 1 ( _u_ , _v_ ,…) 

- the predicates: ≤ for reals, _V (u, u)_ , _E(x, X)_ and _μ(X, r)_ , 

- a set constant symbol _Wα_ for every _LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] - _ForC_ -formula _α_ , 

- a constant symbol _r_[′] for every real number _r_ ∈[0 _,_ 1] ∩ _A_ , and 

- two function symbols for additions and multiplications for reals. 

The intended meaning of _E(x, X)_ is _x_ ∈ _X_ , _V (u, u)_ means that a formula _ϕ_ with the Gödel-number _u_ (denoted _gb(ϕ)_ = _u_ ) holds in the model, while _μ(X, r)_ can be understood as “ _r_ is the measure of _X_ ”. We use _μ(X)_ ≥ _r_ to denote _(_ ∃ _s)(s_ ≥ _r_ ∧ _μ(X, s))_ , and _V (ϕ)_ to denote _V (gb(ϕ), gb(ϕ))_ . 

5 Extensions of the Probability Logics LPP2 and LFOP1 

140 

We define a theory _T_ of _Lω_ 1 _ω_ ∩ A which contains the following formulas: 

1. _(_ ∀ _X)(_ ∀ _Y )((_ ∀ _x)(E(x, X)_ ↔ _E(x, Y ))_ ↔ _X_ = _Y )_ 

2. _(_ ∀ _x)(E(x, Wα_ ∧ _β)_ ↔ _(E(x, Wα)_ ∧ _E(x, Wβ)))_ for every _α_ ∧ _β_ ∈ _ForC_ 

3. _(_ ∀ _x)(E(x, W_ ¬ _α)_ ↔¬ _E(x, Wα))_ , for every _α_ ∈ _ForC_ 

4. _(_ ∀ _x)(E(x, Wp_ ∨¬ _p)_ 

5. _V (α)_ ↔ _Wα_ = _Wp_ ∨¬ _p_ , for every _α_ ∈ _ForC_ 

6. _V (P_ ≥ _sα)_ ↔ _μ(Wα) > s_ , for every _α_ ∈ _ForC_ 

7. _V (_[�] _B_ ∈ _G[B][)]_[ ↔][�] _B_ ∈ _G[V][ (][B][)]_[, for every set of probability formulas] _[ G]_[∈] _[A]_ 

8. _V (_ ¬ _B)_ ↔¬ _V (B)_ , for every _LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] - _ForP_ -formula _B_ 

9. _(_ ∀ _X)(_ ∃1 _r)μ(X, r)_ 

10. _(_ ∀ _X)(_ ∀ _Y )((μ(X, r)_ ∧ _μ(Y , s)_ ∧¬ _(_ ∃ _y)(E(y, X)_ ∧ _E(y, Y )))_ → → _(_ ∃ _Z)((_ ∀ _y)((E(y, X)_ ∨ _E(y, Y ))_ ↔ _E(y, Z))_ ∧ _μ(Z, r_ + _s)))_ 

11. _(_ ∀ _X)((_ ∀ _y)E(y, X)_ → _μ(X,_ 1 _))_ 

12. _(_ ∃ _r >_ 0 _)(_ ∀ _X)(μ(X) >_ 0 → _μ(X) > r)_ 

13. 

14. _(_ ∀ _x)E(x, Wψ)_ where _ψ_ is an axiom of _LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] 

15. _(_ ∃ _x)E(x, Wϕ)_ where _ϕ_ is the formula from the formulation of the statement. 

Let a standard model for _L_ A be 

**==> picture [179 x 10] intentionally omitted <==**

where _H_ ⊂ P _(W )_ , _F_ = _F_[′] ∩[0 _,_ 1], _F_[′] ⊂ R a field, _V_ ⊂ R × R, _E_ ⊂ _W_ × _H_ , _μ_ : _H_ → _F_ , + _,_ · : _F_[2] → _F_ , ≤⊂ _F_[2] , and _Wα_ ∈ _H_ . 

Let **M** = ⟨ _W, H, μ, v_ ⟩ be a weak model for _LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] . If we define _Wα_ = � _w_ ∈ _W_[[] _[α]_[]] _[w]_[, and] _[ H]_[=][{] _[W][α]_[:] _[α]_[∈] _[For][C]_[}][, it easy to show that] **[ M]**[ can be transformed] to a standard model. On the other hand, if _ψ_ is a consistent _LPP_ 2 _[A][,][ω]_[1] _[,]_[Fin] -formula, then there is a weak model in which it is satisfied, and consequently there is a standard model in which _V (ψ)_ holds. 

Let _T_ 0 ⊂ _T_ , _T_ 0 ∈ A. Since Axiom 9 holds in the weak model _M_ it follows that every _T_ 0 has a model. Hence, by the Barwise compactness theorem, _T_ has a model **M**[′] = ⟨ _W, H, F, V, E, μ,_ + _,_ · _,_ ≤ _, Wα, r_ ⟩ _α_ ∈ _ForC ,r_ ∈ _F_ . Finally, we use **M**[′] to obtain the strong model **M**[′′] = ⟨ _W, H, μ, v_ ⟩ of _φ_ in the following way: 

- for every _w_ ∈ _W_ , _v(w, p)_ = _true_ iff _w_ ∈ _Wp_ for every primitive proposition _p_ , 

- _H_ = { _Wα_ : _α_ ∈ _ForC_ }, 

- _μ(X)_ = _r_ iff _μ(X, r)_ holds in **M**[′] . 

Indeed, in order to verify that **M**[′′] has required properties, it remains to check whether **M**[′′] |= _ϕ_ , which is an immediate consequence of the fact that (15) holds in **M**[′] . ■ 

Completeness also holds for _�_ 1 definable sets of formulas (i.e., recursively enumerable sets), but it is possible to show that it cannot be generalized to arbitrary sets of formulas. 

5.4 Probability Operators of the Form _QF_ 

141 

## **5.4 Probability Operators of the Form** _**QF**_ 

In this section, we will analyze an extensions of _LPP_ 2. We will use _LPP_ 2 _,P,Q,O_ to denote a probability logic which depends on a recursive family _O_ of recursive subsets of [0 _,_ 1] in a manner which will be explained below, while _P_ and _Q_ in the index means that two kinds of probabilistic operators will be used. More precisely, the language of _LPP_ 2 _,P,Q,O_ extends the _LPP_ 2-language with a list of unary probabilistic operators of the form _QF_ , where _F_ ∈ _O_ . For example, the set _ForLPP_ 2 _,P,Q,O_ of formulas contains _QFα_ →¬ _P_ ≥ _sβ_ . Note that every particular choice of the family _O_ of sets produces a different probability language, a different set of probability formulas and a distinct _LPP_ 2 _,P,Q,O_ -logic. 

To give semantics to formulas, we use the class _LPP_ 2 _,_ Meas of measurable _LPP_ 2- models, and the corresponding satisfiability relation (from Definition 3.4) with additional requirement that 

- **M** |= _QFα_ iff _μ(_ [ _α_ ] _)_ ∈ _F_ , for every _F_ ∈ _O_ 

which covers the case of the new operators. Note that ¬ _QFα_ is not equivalent to _Q_ [0 _,_ 1]\ _Fα_ because [0 _,_ 1] \ _F_ ∈ _/ O_ , and the later is not a well formed formula. 

## _**5.4.1 Complete Axiomatization**_ 

Let us consider a fixed recursive family _O_ of recursive subsets of _S_ and the corresponding _LPP_ 2 _,P,Q,O_ -logic. The axiomatic system _AxLPP_ 2 _,P,Q,O_ extends the system _AxLPP_ 2 with the following axiom: 

7. _P_ = _sα_ → _QFα_ , where _F_ ∈ _O_ and _s_ ∈ _F_ 

and the inference rule 

4. _QF_ - **rule.** From _P_ = _sα_ → _ϕ_ , for all _s_ ∈ _F_ , infer _QFα_ → _ϕ_ . 

As an illustration we give a list of useful theorems of _AxLPP_ 2 _,P,Q,O_ 

**Theorem 5.7** _If all the mentioned formulas belong to the set ForLPP_ 2 _,P,Q,O , the following holds in the corresponding LPP_ 2 _,P,Q,O-logic:_ 

_1._ ⊢ _QFα_ → _QGα, for F_ ⊂ _G_ 

_2._ ⊢ _(QFα_ ∧ _QGα)_ ↔ _QF_ ∩ _Gα_ 

_3._ ⊢ _(QFα_ ∨ _QGα)_ ↔ _QF_ ∪ _Gα_ 

_4._ ⊢ _(QFα_ ∧ _P_ ≥ _sα)_ ↔ _Q_ [ _s,_ 1]∩ _Fα, and similar for P_ ≥ _sα, P_ ≤ _sα, P_ ≤ _sα_ 

_5._ ⊢ _QFα_ ↔ _Q_ 1− _F_ ¬ _α, where_ 1 − _F_ = {1 − _f_ : _f_ ∈ _F_ } 

_6._ ⊢ _(QFα_ ∧¬ _QGα)_ ↔ _QF_ \ _Gα_ 

5 

Extensions of the Probability Logics LPP2 and LFOP1 

142 

**Fig. 5.1** Tree-like representation of the proof for ⊢ _QF α_ → _QG α_ , _F_ = { _f_ 1 _, f_ 2 _, . . ._ } ⊂ _G_ 

**==> picture [214 x 55] intentionally omitted <==**

**----- Start of picture text -----**<br>
QF α → QG α<br>... ...<br>P = f 1 α → QG α P = f 2α → QG α ...<br>**----- End of picture text -----**<br>


_Proof_ Let us consider the case (1). If _F, G_ ∈ _O_ : 

- ⊢ _P_ = _sα_ → _QGα_ for every _s_ ∈ _F_ ⊂ _G_ , by Axiom 7 

- ⊢ _QFα_ → _QGα_ , by Rule 4. 

This proof is illustrated in Fig. 5.1. The other statements follow similarly. ■ 

The strong completeness of _AxLPP_ 2 _,P,Q,O_ can be shown following the completenessproof technique outlined in Sect. 5.1. In particular, _AxLPP_ 2 _,P,Q,O_ has two infinitary inference rules so the step 4in the proof of Theorem 5.1 has two instances: one for the Archimedean rule, and the other for the _QF_ -rule 4. 

## _**5.4.2 Decidability**_ 

In Sect. 3.5, we proved decidability of the _LPP_ 2 logic which can be seen as an _LPP_ 2 _,P,Q,O_ -logicwiththeemptyfamily _O_ .Theproofinvolvesareductionofaformula to a system of linear (in)equalities. A look on this method indicates that the similar procedure might be applied for an arbitrary _LPP_ 2 _,P,Q,O_ -logic. However, since there are also the operators of the form _QF_ , instead of the system (3.13), we have to consider linear systems of the following form: 

**==> picture [251 x 134] intentionally omitted <==**

An obvious statement holds 

**Theorem 5.8** _An LPP_ 2 _,P,Q,O-logic is decidable iff for every probabilistic formula A_ ∈ _ForLPP_ 2 _,P,Q,O_ \ _ForC there is at least one disjunct from DNF(A) such that the corresponding system (5.2) is solvable._ 

5.4 Probability Operators of the Form _QF_ 

143 

The requirement from Theorem 5.8 is very strong. For example, consider the system 

**==> picture [99 x 46] intentionally omitted <==**

obtained from the formula _P_ ≥ _sp_ ∧ _QFp_ . The system is solvable only if _F_ ∩[ _s,_ 1] ̸= ∅ is decidable, and this depends on the set _F_ . If _F_ is a codomain of a suitable rationalvalued function, the system can be solved, but, in the general case, decidability of the set _F_ does not imply that either the system is solvable or that the _LPP_ 2 _,P,Q,O_ -logic is decidable. However, there are recursive families _O_ such that the corresponding probabilistic logics are decidable. A trivial example of this kind is any recursive _O_ ⊆[ _S_ ] _[<][ω]_ , where [ _S_ ] _[<][ω]_ is the family of all finite subsets of _S_ . A nontrivial example of a decidable logics concerns the logic which is characterized by the family _O_ such that each _F_ ∈ _O_ is definable (with rational parameters) in the language of ordered groups. 

## _**5.4.3 The Lower and the Upper Hierarchy**_ 

Using the semantics of _P_ ≥ _s_ and _QF_ -operators, it obviously holds that for a set _F_ ∈ _O_ , 

**==> picture [75 x 24] intentionally omitted <==**

However, if the set _F_ is not finite, the right-hand side of this equality is an infinitary disjunction that is clearly not an _LPP_ 2 _,P,Q,O_ -formula. Similarly goes for the formula _P_ ≥ _sα_ ↔ _Q_ [ _s,_ 1] _α_ , where _s_ is a rational number from [0 _,_ 1 _)_ , the formula _Q_ [ _s,_ 1] _α_ ∈ _/ ForLPP_ 2 _,P,Q,O_ . More formally: 

**Definition 5.1** Let _ϕ, �_ ∈ _ForLPP_ 2 _,P,Q,O_ . Let Mod _(ϕ)_ = { **M** ∈ _LPP_ 2 _,_ Meas : _M_ |= _ϕ_ }. _ϕ_ is definable from _�_ if Mod _(ϕ)_ = Mod _(�)_ . ■ 

The above discussion suggests that generally neither the _P_ ≥ _._ -operators are definable from the _Q._ -operators (i.e., some formulas on the language {¬ _,_ ∧ _, P_ ≥ _._ } are not definable from the formulas on the language {¬ _,_ ∧ _, Q._ }), nor are the _Q._ -operators definable from the _P_ ≥ _._ -operators. The next theorems formalize these conclusions. 

**Theorem 5.9** _Let O be a recursive family of recursive rational subsets of_ [0 _,_ 1] _, F_ ∈ _O an infinite set, and LPP_ 2 _,P,Q,O the corresponding logic. For an arbitrary primitive proposition p, there is no probabilistic formula A on the sublanguage_ {¬ _,_ ∧ _, P_ ≥ _._ } _such that QFp is definable from A._ 

5 Extensions of the Probability Logics LPP2 and LFOP1 

144 

_Proof_ Suppose that there is a formula _A_ on the language {¬ _,_ ∧ _, P_ ≥ _._ } such that 

## Mod _(QFp)_ = {⟨ _W, H, μ, v_ ⟩: _μ(_ [ _p_ ] _)_ ∈ _F_ } = Mod _(A)._ 

Recall that _A_ is satisfiable iff at least a system from the set of all linear systems that correspond to _DNF(A)_ is satisfiable. Let _at_ ’s be the atoms of _A_ and _yt_ ’s be the corresponding measures. The solutions of any of those systems must satisfy[�] _at_ ∈ _DNF(p)[y][t]_[∈] _[F]_[.][But,][the][solutions][of][the][systems][are][of][the][following] form: _yt_ ∈ _(r, s)_ , _yt_ ∈[ _r, s)_ , _yt_ ∈ _(r, s_ ], and _yt_ ∈[ _r, s_ ]. Such sets of solutions cannot produce the infinite, but denumerable set _F_ . Hence, _QFp_ is not definable over _A_ . ■ 

**Theorem 5.10** _Let O be a recursive family of recursive rational subsets of_ [0 _,_ 1] _, LPP_ 2 _,P,Q,O the corresponding logic, and s_ ∈ _S_ \ {1} _. For an arbitrary primitive proposition p_ ∈ _ϕ, there is no probabilistic formula A on the sublanguage_ {¬ _,_ ∧ _, Q._ } _such that P_ ≥ _sp is definable from A._ 

_Proof_ Suppose that there is a formula _A_ on the language {¬ _,_ ∧ _, Q._ } such that 

**==> picture [95 x 10] intentionally omitted <==**

The models of _A_ are exactly those that satisfy that _μ_ [ _p_ ] ≥ _s_ . But, similarly as above, the set of values for _μ_ [ _p_ ] produced by Mod _(A)_ can be either denumerable, or its complement is denumerable. Hence, _P_ ≥ _sp_ cannot be definable over _A_ . ■ 

_Example 5.2_ Formulas with the new probabilistic operators are suitable for reasoning about discrete sample spaces. For example, consider an experiment which consists of tossing a fair coin an arbitrary, but finite number of times. Then, _QFα_ holds in this model, where _α_ means that only heads (i.e., no tails) is observed in the experiment, and _F_ denotes the set { 2[1] _[,]_ 2[1][2] _[,]_ 2[1][3] _[, . . .]_[}][. Since] _[ Q][F]_[is not definable over the] probability language {¬ _,_ ∧ _, P_ ≥ _._ }, this sentence cannot be described in the probability logics used so far. ■ 

## _**5.4.4 Representability**_ 

The central part in the classification of _LPP_ 2 _,P,Q,O_ logics is the characterization of their mutual expressiveness. We say that the logic _L_ 2 is more expressive than the logic _L_ 1 iff for each _L_ 1-formula _ϕ_ exists an _L_ 2-formula _ψ_ such that Mod _(ϕ)_ = Mod _(ψ)_ . 

The main result of this subsection is the proof of the characterization theorem (Theorem 5.11). We start with some notational remarks that will be used later on. Note that the following semantical equivalences hold: 

- _QX_ ∩ _Y α_ ⇔ _QX α_ ∧ _QY α_ ; 

- _QX_ ∪ _Y α_ ⇔ _QX α_ ∨ _QY α_ ; 

5.4 Probability Operators of the Form _QF_ 

145 

- _QX_ \ _Y α_ ⇔ _QX α_ ∧¬ _QY α_ ; 

- _Q_ 1− _X α_ ⇔ _QX_ ¬ _α_ . Here the set 1 − _X_ is defined by 

**==> picture [108 x 10] intentionally omitted <==**

The introduced operation 1− will be called the quasi-complement. It is easy to verify the following properties for every formula _α_ : 

1. _Q_ 1− _(F_ ∩ _G)α_ ⇔ _Q(_ 1− _F)_ ∩ _(_ 1− _G)α_ ; 

2. _Q_ 1− _(F_ ∪ _G)α_ ⇔ _Q(_ 1− _F)_ ∪ _(_ 1− _G)α_ ; 

3. _Q_ 1− _(F_ \ _G)α_ ⇔ _Q(_ 1− _F)_ \ _(_ 1− _G)α_ ; 

4. _Q_ 1− _(_ 1− _F)α_ ⇔ _QFα_ . 

For example, suppose that _M_ = ⟨ _W, H, v, μ_ ⟩ is an arbitrary model of _Q_ 1− _(F_ ∩ _G)α_ . Then _μ_ [ _α_ ] ∈ 1 − _(F_ ∩ _G)_ , so there is _x_ ∈ _μ_ [ _α_ ] ∈ _F_ ∩ _G_ such that _μ_ [ _α_ ] = 1 − _x_ . Then, 1 − _x_ ∈ 1 − _F_ , and 1 − _x_ ∈ 1 − _G_ . Thus, 1 − _x_ ∈ _(_ 1 − _F)_ ∩ _(_ 1 − _G)_ , and _M_ |= _Q(_ 1− _F)_ ∩ _(_ 1− _G)α_ . The converse direction follows similarly. 

Moreover, we define operators _Q_ [ _r,s_ ], _Q(r,s_ ], _Q_ [ _r,s)_ , _Q(r,s)_ and _Q_ [0 _,_ 1]\ _F_ as follows: 

- _Q_ [ _r,s_ ] _α_ ⇔ _P_ ≥ _rα_ ∧ _P_ ≤ _sα_ ; 

- _Q(r,s_ ] _α_ ⇔ _P>rα_ ∧ _P_ ≤ _sα_ ; 

- _Q_ [ _r,s)α_ ⇔ _P_ ≥ _rα_ ∧ _P<sα_ ; 

- _Q(r,s)α_ ⇔ _P>rα_ ∧ _P<sα_ ; 

- _Q_ [0 _,_ 1]\ _Fα_ ⇔¬ _QFα_ . 

**Definition 5.2** Let _O_ be a recursive family of recursive subsets of [0 _,_ 1]Q. By _O_ we will denote the minimal superset of the family 

**==> picture [153 x 11] intentionally omitted <==**

that is closed under the operations ∪, ∩, \ and 1−. ■ 

**Definition 5.3** Let _O_ 1 and _O_ 2 be recursive families of recursive subsets of [0 _,_ 1]Q. We say that _O_ 1 is representable in _O_ 2 iff _O_ 1 ⊆ _O_ 2. ■ 

As an example, consider a positive integer _k >_ 0, the sets 

**==> picture [233 x 41] intentionally omitted <==**

and the family _O_ 2 = { _F_ 2 _, F_ 3}. By Definition 5.3, _F_ 1 is representable in _O_ 2 because _F_ 1 = _(F_ 2 ∩[0 _,_ 2[1] _[k]_[]] _[)]_[ ∪] _[((]_[1][ −] _[F]_[3] _[)]_[ ∩[][3] _[k]_ 3[−] _[k]_[1] _[,]_[ 1][]] _[)]_[. On the other hand, the set] 

**==> picture [106 x 25] intentionally omitted <==**

is not representable (i.e., _LPP_ 2 _,P,Q,O_ 2 -definable) in _O_ 2. 

5 Extensions of the Probability Logics LPP2 and LFOP1 

146 

**Definition 5.4** Let _O_ 1 and _O_ 2 be recursive families of recursive subsets of [0 _,_ 1]Q, and _L_ 1 and _L_ 2 bethecorresponding _LPP_ 2 _,P,Q,O_ -logics.Thelogic _L_ 2 ismoreexpressive than the logic _L_ 1 ( _L_ 1 ≤ _L_ 2) iff for every formula _ϕ_ ∈ _For(P, Q, O_ 1 _)_ there is a formula _ψ_ ∈ _For(P, Q, O_ 2 _)_ such that Mod _(ϕ)_ = Mod _(ψ)_ . ■ 

**Theorem 5.11** _Let L_ 1 ≤ _L_ 2 _. Then, O_ 1 ⊆ _O_ 2 _._ 

_Proof_ Clearly, it is enough to prove that _O_ 1 ⊆ _O_ 2 follows from _L_ 1 ≤ _L_ 2. Moreover, any finite subset of [0 _,_ 1]Q is also in _O_ 2, so it remains to prove that for any countably infinite _F_ = { _fn_ : _n_ ∈ N} ∈ _O_ 1 we have that _F_ ∈ _O_ 2. Since _L_ 1 ≤ _L_ 2, there is an _L_ 2 formula _ϕ_ such that Mod _(QFp)_ = Mod _(ϕ)_ ( _p_ is a propositional letter). 

First we will show that _p_ must be an element of _V ar(ϕ)_ . Indeed, if _p_ ∈ _/ V ar(ϕ)_ = { _p_ 1 _, . . . , pn_ }, then for any _a_ ∈[0 _,_ 1] there is a model _N_ = ⟨ _WN , HN , μN , vN_ ⟩ of _ϕ_ such that _μN (_ [ _p_ ] _)_ = _a_ . In order to see that we shall start from the arbitrary model2 _n M_ = ⟨ _W, H, μ, v_ ⟩ of _ϕ_ . Let _α_ 1 _, . . . , α_ 2 _[n]_ be all atoms over _V ar(ϕ)_ . Since � _i_ =1 _[μ][(]_[[] _[α][i]_[]] _[)]_[=][1] _[,]_[ there are real numbers] _[ a]_[1] _[, . . . ,][ a]_[2] _[n]_[∈[][0] _[,]_[ 1][]][ so that] _[ a][i]_[≤] _[μ][(]_[[] _[α][i]_[]] _[)]_ for all _i_ and[�][2] _i_ = _[n]_ 1 _[a][i]_[=] _[ a]_[. Let] _[ W][N]_[=] _[W]_[,] _[ H][N]_[=] _[ H]_[,] _[ v][N]_[=] _[ v]_[ and let] _[ μ][N]_[be any finitely] additive probability measure on _H_ such that _μN (_ [ _p_ ∧ _αi_ ] _)_ = _ai_ and _μN (_ [¬ _p_ ∧ _αi_ ] _)_ = _μ(_ [ _αi_ ] _)_ − _ai_ for all _i_ . Note that for all _i_ 

**==> picture [298 x 10] intentionally omitted <==**

so _N_ ∈ Mod _(ϕ)_ and _μN (_ [ _p_ ] _)_ = _a_ . However, this contradicts the condition Mod _(QFp)_ = Mod _(ϕ)_ since we can chose any _a_ ∈ _/ F_ . 

Hence, _p_ ∈ _V ar(ϕ)_ . Without the loss of generality, we may assume that _p_ = _p_ 1. For any model _M_ , in order to decide whether it satisfies _ϕ_ or not, the only relevant information is the probabilities that _M_ designates to atoms _α_ 1, …, _α_ 2 _[n]_ . The mapping _M_ �→⟨ _μM(_ [ _α_ 1] _), . . . , μM(_ [ _α_ 2 _[n]_ ] _)_ ⟩ allows us to see Mod _(ϕ)_ as a subset of the intersection of the hyperplane _�_ :[�][2] _i_ = _[n]_ 1 _[x][i]_[=][ 1 and the hypercube] _[ E]_[:][[][0] _[,]_[ 1][]][2] _[n]_[.] 

From now on, for any probabilistic formula _ψ_ we shall identify Mod _(ψ)_ with the corresponding subset of _�_ ∩ _E_ . 

Moreover, we shall assume that atoms are ordered lexicographically with respect to appearance of negation. For example, if _V ar(ϕ)_ = { _p_ 1 _, p_ 2}, then _α_ 1 = _p_ 1 ∧ _p_ 2, _α_ 2 = _p_ 1 ∧¬ _p_ 2, _α_ 3 = ¬ _p_ 1 ∧ _p_ 2 and _α_ 4 = ¬ _p_ 1 ∧¬ _p_ 2. 

Let _β_ be any classical propositional formula such that _V ar(β)_ ⊆ _V ar(ϕ)_ . By _At(β)_ we shall denote the unique subset of {1 _, . . . ,_ 2 _[n]_ } such that 

**==> picture [59 x 24] intentionally omitted <==**

By CDNF _(ϕ)_ we shall denote the complete disjunctive normal form of the formula _ϕ_ . CDNF _(ϕ)_ has the form[�] _[k] i_ =1 � _mj_ = _i_ 1 _[Q][H] i,j[β][i][,][j]_[which can be transformed to] 

**==> picture [107 x 37] intentionally omitted <==**

5.4 Probability Operators of the Form _QF_ 

147 

where each _Hi,j_ is either an element of _O_ 2, or it is an interval with rational endpoints, or _Hi,j_ = [0 _,_ 1] \ _G_ for some _G_ ∈ _O_ 2. 

Let _a_ ∈[0 _,_ 1]. Since Mod _(QFp)_ = Mod _(ϕ)_ , we have that _a_ ∈ _F_ iff 

**==> picture [165 x 24] intentionally omitted <==**

Moreover, in each model of _ϕ_ ∧[�] _i_ ̸=1 _,_ 2 _[n]_[−][1] +1 _[P]_[=][0] _[α][i]_[the formula] _[ Q][H] i,j_ �� _l_ ∈ _At(βi,j)[α][l]_ � is equivalent to 

- _QHi,j α_ 1, if 1 ∈ _At(βi,j)_ and 2 _[n]_[−][1] + 1 ∈ _/ At(βi,j)_ ; 

- _Q_ 1− _Hi,j α_ 1, if 1 ∈ _/ At(βi,j)_ and 2 _[n]_[−][1] + 1 ∈ _At(βi,j)_ ; 

- _P_ =1 _(p_ 2 ∧· · · ∧ _pn)_ , if 1 ∈ _At(βi,j)_ and 2 _[n]_[−][1] + 1 ∈ _At(βi,j)_ ; 

- _P_ =0 _βi,j_ , if 1 ∈ _/ At(βi,j)_ and 2 _[n]_[−][1] + 1 ∈ _/ At(βi,j)_ . 

Note that[�] _i_ ̸=1 _,_ 2 _[n]_[−][1] +1 _[P]_[=][0] _[α][i]_[ implies] _[ P]_[=][0] _[β][i][,][j]_[ for 1] _[,]_[ 2] _[n]_[−][1][+][1][∈] _[/][At][(][β][i][,][j][)]_[ and] _[ P]_[=][1] _[(][p]_[2][∧] · · · ∧ _pn)_ . Hance, we have that 

**==> picture [322 x 50] intentionally omitted <==**

**==> picture [272 x 64] intentionally omitted <==**

**==> picture [321 x 9] intentionally omitted <==**

As a consequence, we have the following theorem: 

**Theorem 5.12** _Let O_ 1 _and O_ 2 _be recursive families of recursive rational subsets of_ [0 _,_ 1] _, and L_ 1 _and L_ 2 _be the corresponding LPP_ 2 _,P,Q,O-logics. The family O_ 1 _is representable in the family O_ 2 _iff L_ 1 ≤ _L_ 2 _._ ■ 

## _**5.4.5 The Upper Hierarchy**_ 

Theorem 5.12 correlates the relations of “being more expressive” between the _LPP_ 2 _,P,Q,O_ -logics, and “being representable in” between the corresponding families of sets. In the sequel, we investigate the latter relation having in mind the former 

5 Extensions of the Probability Logics LPP2 and LFOP1 

148 

one. The relation “being more expressive” describes the hierarchy of expressiveness of the _LPP_ 2 _,P,Q,O_ -logics. 

**Definition 5.5** Let _O_ 1 and _O_ 2 be recursive families of recursive subsets of [0 _,_ 1]Q. The binary relation ∼ is defined such that _O_ 1 ∼ _O_ 2 iff _O_ 1 = _O_ 2. ■ 

The relation ∼ is an equivalence relation on the set _O_ of all recursive families of subsets of [0 _,_ 1]Q. We use _O/_ ∼ to denote the corresponding quotient set. Each equivalence class _o_ ∈ _O/_ ∼ contains a unique maximal family _Oo_ such that _Oo_ = _Oo_ . For such an equivalence class _o_ and the corresponding family _Oo_ we say that _Oo_ represents _o_ . Let the set { _Oo_ : _o_ ∈ _O/_ ∼} be denoted by _O_[∗] . Clearly, _O_ and _O_[∗] are countable. 

**Definition 5.6** Let _O_ 1 and _O_ 2 be different families from _O_[∗] . Then _O_ 1 ≤ _O_ 2 iff _O_ 1 is representable in _O_ 2. ■ 

We state some properties of the introduced hierarchy relation. Detailed proofs can be found in [10, 25]. 

1. Let _O_ 1 and _O_ 2 be different families from _O_[∗] . Then _O_ 1 ≤ _O_ 2 iff _O_ 1 ⊆ _O_ 2; 

2. The structure _(O_[∗] _,_ ≤ _)_ is a lattice. The meet (·) and join (+) operations can be 

   - _O_ 1 · _O_ 2 = _O_ 1 ∩ _O_ 2; 

   - _O_ 1 + _O_ 2 = _O_ 1 ∪ _O_ 2; 

3. The lattice _(O_[∗] _,_ ≤ _)_ is non-modular; 

4. ∅ is the smallest element of _(O_[∗] _,_ ≤ _)_ ; 

5. A necessary and sufficient condition that an _O_ ∈ _O_[∗] be an atom is that _O_ = { _F_ }, where _F_ is a recursive set with only one accumulation point. The lattice _(O_[∗] _,_ ≤ _)_ is non-atomic; 

6. There is no greatest element in _(O_[∗] _,_ ≤ _)_ . Consequently, the lattice _O_[∗] is _σ_ - incomplete, i.e., there exists a countable increasing chain _L_ 0 _< L_ 1 _< L_ 2 _<_ · · · that has no upper bound in _O_[∗] . 

Thus, we can define a hierarchy of the _LPP_ 2 _,P,Q,O_ -logics, so that a logic _L_ 1 is less expressive than a logic _L_ 2 ( _L_ 1 ≤ _L_ 2) iff the corresponding families _O_ 1 and _O_ 2 of subsets of [0 _,_ 1]Q satisfy a similar requirement ( _O_ 1 ≤ _O_ 2). The hierarchy of the probability logics is isomorphic to ⟨ _O_[∗] _,_ ≤⟩. For instance, the probability logic _LPP_ 2 is the minimum of the hierarchy of the _LPP_ 2 _,P,Q,O_ -logics and corresponds to the 0-element of ⟨ _O_[∗] _,_ ≤⟩. 

As we have seen, for all _LPP_ 2 _,P,Q,O_ -logics _L_ 1 and _L_ 2, _L_ 1 ≤ _L_ 2 iff _O_ 1 ⊆ _O_ 2. The natural maximum of ⟨ _O_[∗] _,_ ≤⟩ would be the minimal extension of all _LPP_ 2 _,P,Q,O_ logics. Such logic can be obtained as follows: 

1. the set of _LPP_ 2 _,P,Q,O_ -formulas is the smallest superset of the set 

   - { _P_ ≥ _sα, QFα_ | _s_ ∈[0 _,_ 1]Q _, α_ ∈ _ForC, F_ ⊆[0 _,_ 1]Q is recursive} 

that is closed for Boolean connectives; 

5.4 Probability Operators of the Form _QF_ 

149 

2. axioms and inference rules are the same as for any _LPP_ 2 _,P,Q,O_ logic. 

That logic will be denoted by _LPP_ 2 _,P,Q,_ all. Here “all” stands for the family of all recursive subsets of [0 _,_ 1]Q. Though the set of _LPP_ 2 _,P,Q,_ all-formulas is not recursive, from now on we will assume that _LPP_ 2 _,P,Q,_ all is also an _LPP_ 2 _,P,Q,O_ -logic. The strong completeness of _LPP_ 2 _,P,Q,_ all can be straightforwardly derived from the corresponding argumentation for _LPP_ 2 _,P,Q,O_ -logics that is presented here. 

## _**5.4.6 The Lower Hierarchy**_ 

Here we shall study the so-called lower hierarchy of _LPP_ 2[Fr] _,_ Meas _[(][n][)]_[logics. It is defined] in the same manner as the upper one (see Definition 5.4). 

**Definition 5.7** Let _L_ 1 and _L_ 2 be arbitrary _LPP_ 2[Fr] _[(][n][)]_ -logics. We say that the logic _L_ 2 is more expressible than _L_ 1 and write _L_ 1 ≤ _L_ 2 iff for each _L_ 1-formula _ϕ_ exists an _L_ 2 formula _ψ_ such that Mod _(ϕ)_ = Mod _(ψ)_ (i.e. _ϕ_ and _ψ_ have the same models). ■ 

It is easy to see that the introduced relation is reflexive and transitive. Furthermore, for any _LPP_ 2 _[Fr][(][n][)]_ -formula _ϕ_ , an _LPP_ 2-formula _ψ_ defined by 

**==> picture [121 x 31] intentionally omitted <==**

have the same models as _ϕ_ (here _ForC(ϕ)_ is the set of all classical propositional formulas appearing in _ϕ_ ), so we can naturally consider the upper hierarchy as an end-extension of the lower hierarchy. 

We shall show that the characterization theorem for the upper hierarchy (Theorem 5.11) has the natural counterpart in the lower hierarchy. 

**Theorem 5.13** _Suppose that L_ 1 _and L_ 2 _are arbitrary LPP_ 2[Fr] _[(][n][)] -logics. Then, L_ 1 ≤ _L_ 2 _if and only if_ Fr _(n_ 1 _)_ ⊆ Fr _(n_ 2 _)._ 

_Proof_ Suppose that Fr _(n_ 1 _)_ ⊆ Fr _(n_ 2 _)_ and let _ϕ_ be an arbitrary _L_ 1-formula. As above, we define an _L_ 2-formula _ψ_ by 

**==> picture [127 x 30] intentionally omitted <==**

Clearly, _ϕ_ and _ψ_ have the same models, so _L_ 1 ≤ _L_ 2. 

150 

5 Extensions of the Probability Logics LPP2 and LFOP1 

Conversely, let Fr _(n_ 1 _)_ ⊈ Fr _(n_ 2 _)_ . Then, we can chose _s_ ∈ Fr _(n_ 1 _)_ \ Fr _(n_ 2 _)_ . Let _p_ be an arbitrary propositional letter. Then, _P_ = _sp_ is satisfiable as _L_ 1-formula, while by A8, ⊢ _L_ 2 ¬ _P_ = _sp_ . Hence, _L_ 1 ≰ _L_ 2. ■ 

Since Fr _(_ 1 _)_ ⊆ Fr _(n)_ for all positive integers _n_ , the _LPP_ 2[Fr] _[(]_[1] _[)]_ logic is the minimum of the lower hierarchy. Moreover, Fr _(n)_ is a proper subset of Fr _(_ 2 _n)_ for all positive integers _n_ , so the lower hierarchy has no maximal elements. Note that logics _L_ 1 and _L_ 2 are incomparable if and only if the symmetric difference Fr _(n_ 1 _)_ △ Fr _(n_ 1 _)_ ̸= ∅. Thus, the hierarchy contains incomparable elements (for instance, Fr _(_ 2 _)_ = {0 _,_ 2[1] _[,]_[ 1][}][ and Fr] _[(]_[3] _[)]_[ = {][0] _[,]_[1] 3 _[,]_[2] 3 _[,]_[ 1][}][).] 

Another immediate consequence of Theorem 5.13 is that the lower hierarchy is a lattice. Namely, the greatest lower bound of _L_ 1 and _L_ 2 is determined by Fr _(n_ 1 _)_ ∩ Fr _(n_ 2 _)_ = Fr _(_ GCD _(n_ 1 _, n_ 2 _))_ . The least upper bound of _L_ 1 and _L_ 2 is determined by Fr _(n_ 1 _)_ ∪ Fr _(n_ 2 _)_ = Fr _(_ LCM _(n_ 1 _, n_ 2 _))_ . Notice that _L_ 1 ≤ _L_ 2 iff _n_ 1| _n_ 2 ( _n_ 1 divides _n_ 2). 

## **Theorem 5.14** _The lower hierarchy is atomic and non-modular._ 

_Proof_ Concerning non-modularity, it is well known that any lattice is non-modular iff the pentagon lattice _N_ 5 can be embedded into it. In particular, logics 

**==> picture [192 x 13] intentionally omitted <==**

form the _N_ 5 lattice so we have established non-modularity (see Fig. 5.2). Moreover, by Theorem 5.13, the logics _L_ 1 and _L_ 2 are incomparable iff Fr _(n_ 1 _)_ △ Fr _(n_ 1 _)_ ̸= ∅. As a consequence, atoms of the lower hierarchy are determined by Fr _(n)_ , where _n_ is a prime number. ■ 

As we have mentioned earlier, it is quite natural to merge the upper and the lower hierarchy into a single hierarchy of probability logics due to the same definition of ≤. Since each _LPP_ 2[Fr] _[(][n][)]_ -logic can be embedded into any _LPP_ 2 _,P,Q,O_ -logic in the same manner as we have demonstrated for the _LPP_ 2 logic, the upper hierarchy is an end-extension of the lower hierarchy (see Fig. 5.3). 

**Fig. 5.2** _N_ 5–lattice embedded in the lower hierarchy 

**==> picture [241 x 112] intentionally omitted <==**

**----- Start of picture text -----**<br>
LPP 2 [Fr][(][12][)]<br>LPP 2 [Fr][(][4][)]<br>LPP 2 [Fr][(][3][)]<br>LPP 2 [Fr][(][2][)]<br>LPP 2 [Fr][(][1][)]<br>**----- End of picture text -----**<br>


5.5 Qualitative Probabilities 

151 

**Fig. 5.3** The lower and the upper hierarchy 

**==> picture [46 x 52] intentionally omitted <==**

**----- Start of picture text -----**<br>
LPP 2<br>LPP 2 [Fr][(][1][)]<br>**----- End of picture text -----**<br>


## **5.5 Qualitative Probabilities** 

Reasoning about qualitative probabilities is one of the most common cases of qualitative reasoning. Here we offer the first strongly complete formalization of the notion of qualitative probability within the framework of probabilistic logic [27, 28]. We obtain the language of the corresponding logic (denoted _LPP_ 2 _,_ ⪯) by extending the _LPP_ 2- language with an additional binary operator ⪯, such that for some _ForC_ -formulas _α_ and _β_ , _α_ ⪯ _β_ means “ _β_ is at least probable as _α_ .” Similarly as in Sect. 5.4, we use the class _LPP_ 2 _,_ Meas of measurable _LPP_ 2-models, and the corresponding satisfiability relation with another additional requirement that 

- If _α, β_ ∈ _ForC_ , **M** |= _α_ ⪯ _β_ iff _μ(_ [ _α_ ] _)_ ≤ _μ(_ [ _β_ ] _)_ , 

The axiom system _AxLPP_ 2 _,_ ⪯ extends _AxLPP_ 2 with the following axioms: 

7. _(P_ ≤ _sα_ ∧ _P_ ≥ _sβ)_ → _α_ ⪯ _β_ 

8. _(α_ ⪯ _β_ ∧ _P_ ≥ _sα)_ → _P_ ≥ _sβ_ , 

and the inference rule 

4. From _A_ → _(P_ ≥ _sα_ → _P_ ≥ _sβ)_ for every _s_ ∈[0 _,_ 1]Q, infer _A_ → _α_ ⪯ _β_ . 

The next theorem gives us some useful properties of the probability operator ⪯. 

**Theorem 5.15** _Suppose that T is a set of formulas and that α, β, γ_ ∈ _ForC. Then the following holds_ 

_1. T_ ⊢ _α_ ⪯ _β if and only if T_ ⊢ _P_ ≥ _s(α)_ → _P_ ≥ _s(β) for all s_ ∈[0 _,_ 1]Q _;_ 

_2._ ⊢ _α_ ⪯ _β_ ∨ _β_ ⪯ _α;_ 

_3._ ⊢ _(α_ ⪯ _β_ ∧ _β_ ⪯ _γ)_ → _α_ ⪯ _γ;_ 

_4._ ⊢ _α_ ⪯ _α;_ 

_5. If T_ ⊢ _P_ ≥1 _(α_ → _β) then T_ ⊢ _α_ ⪯ _β;_ 

_6. If T_ ⊢ _α_ → _β then T_ ⊢ _α_ ⪯ _β._ ■ 

The corresponding completeness and decidability results can be obtained in the similar way as it was the case for the _LPP_ 2-logic. 

152 

5 Extensions of the Probability Logics LPP2 and LFOP1 

Note that the qualitative probability operator is definable in the logic _LPP_ 2[Fr] _[(][n][)]_ 

**==> picture [143 x 24] intentionally omitted <==**

Thus, the notion of the qualitative probability is definable in _LPP_ 2[Fr] _[(][n][)]_ , and _LPP_ 2[Fr] _[(][n][)]_ and _LPP_ 2[Fr] _,_ ⪯ _[(][n][)]_[coincide.] 

## **5.6 An Intuitionistic Probability Logic** 

Intuitionisticlogicarisesquitenaturallyfromaconceptionofmathematicsasahuman endeavor not pertaining to some outside reality. Since the statements of mathematics are not about something which exists out there, they cannot be true or false but only proved or disproved. This leaves another category of statements, those which are as yet undetermined. Thus intuitionistic logic may be viewed as the logic of the growth of human knowledge (as opposed to the classical logic which we may regard as the logic of the static Platonic universe of mathematical objects). 

Thanks to this, intuitionistic logic has less consequences which would seem rather unintuitive in a real-life situation (e.g., _(p_ → _q)_ ∨ _(q_ → _p)_ and _(p_ → _(q_ ∨ _r))_ → _((p_ → _q)_ ∨ _(p_ → _r))_ are not intuitionistic theorems, i.e., there are models in which they are false). 

In reality, there is the fact that the intuitionistic logic might be the least popular non-classical logic among the practitioners of artificial intelligence and computer science in general. However, for those comfortable with the ubiquitous S4-modal logic and uncomfortable with intuitionism, we should emphasize that these two logics are practically the same: their models are the same, while the Gödel translation enables us to interpret syntax. Furthermore, as we shall show in the Remark at the end of this section, intuitionistic logic arises naturally whenever we deal with possible worlds semantics. In any case, starting with intuitionistic logic, we naturally have, besides proved statements (probability is 1) and disproved statements (probability is 0), undetermined statements whose probability should range between 0 and 1. 

This is more obvious if we consider a Kripke model in which we can assign a probability to a formula on the basis of the number of possible worlds in which it is true. In our approach the probabilistic operators have the classical treatment. As a justification, we may say that once we determine the probability of an uncertain proposition _α_ , it should be either greater or equal to some _s_ ∈[0 _,_ 1] or not, so it is not unreasonable to assume _P_ ≥ _sα_ ∨¬ _P_ ≥ _sα_ (even if we reject _α_ ∨¬ _α_ ). 

We use _LPP_ 2 _[I]_[to denote the corresponding intuitionistic probability logic. At the] propositional level, the language contains the connectives ¬, ∧, ∨ and →, while on the probabilistic level we have two lists of unary probabilistic operators _(P_ ≥ _s)_ , and _(P_ ≤ _s)_ , _s_ ∈[0 _,_ 1]Q, and the connectives ¬ and ∧. Note that, since we have the intuitionistic base 

5.6 An Intuitionistic Probability Logic 

153 

- at the propositional level, the propositional connectives are independent, and 

- at the probabilistic level, the probabilistic operators _P_ ≥ _._ , and _P_ ≤ _._ are independent, but ∨ and → ¬ and ∧. 

Similarly as for the logic _LPP_ 2, we do not allow iterations of probabilistic operators, and define the sets _ForI_ of propositional formulas, _ForP_ of probabilistic formulas, and _ForLPP_ 2 _I_[of all formulas, as in Sect.][3.1.1][.] 

## _**5.6.1 Semantics**_ 

Corresponding to the structure of the set _ForLPP_ 2 _I_[, there are two levels in the definition] of models. At the first level there is the notion of intuitionistic Kripke models [18], while probability comes in the picture at the second level. 

**Definition 5.8** An _intuitionistic Kripke_ model for the language _ForI_ is a structure ⟨ _W,_ ≤ _, v_ ⟩ where 

- ⟨ _W,_ ≤⟩ is a partially ordered set of possible worlds which is a tree, and 

- _v_ is a valuation function, i.e., _v_ maps the set _W_ into P _(φ)_ , which satisfies the condition: for all _w_ , _w_[′] ∈ _W_ , _w_ ≤ _w_[′] implies _v(w)_ ⊆ _v(w_[′] _)_ . ■ 

The last requirement from Definition 5.8 allows that _v_ does not determine the status of some primitive propositions from _φ_ in some worlds. In each Kripke model we define the forcing relation ⊩⊂ _W_ × _ForI_ by the following: 

- **Definition 5.9** Let ⟨ _W,_ ≤ _, v_ ⟩ be an intuitionistic Kripke model. _The forcing relation_ ⊩ is defined by the following conditions for every _w_ ∈ _W_ , _α_ , _β_ ∈ _ForI_ : 

- if _α_ ∈ _φ_ , _w_ ⊩ _α_ iff _α_ ∈ _v(w)_ , 

- _w_ ⊩ _α_ ∧ _β_ iff _w_ ⊩ _α_ and _w_ ⊩ _β_ , 

- _w_ ⊩ _α_ ∨ _β_ iff _w_ ⊩ _α_ or _w_ ⊩ _β_ , 

- _w_ ⊩ _α_ → _β_ iff for every _w_[′] ∈ _W_ if _w_ ≤ _w_[′] then _w_[′] ⊮ _α_ or _w_[′] ⊩ _β_ , and 

- _w_ ⊩ ¬ _α_ iff for every _w_[′] ∈ _W_ if _w_ ≤ _w_[′] then _w_[′] ⊮ _α_ . ■ 

We read _w_ ⊩ _α_ as “ _w forces α_ ” or “ _α_ is true in the world _w_ ”. _Validity in the intuitionistic Kripke model_ ⟨ _W,_ ≤ _, v_ ⟩ is defined by 

⟨ _W,_ ≤ _, v_ ⟩|= _α_ iff _(_ ∀ _w_ ∈ _W )w_ ⊩ _α._ 

A formula _α_ is _valid_ (|= _α_ ) if it is valid in every intuitionistic Kripke model. Let **M** _I_ = ⟨ _W,_ ≤ _, v_ ⟩ be an intuitionistic Kripke model. Let [ _α_ ] denote { _w_ ∈ _W_ : _w_ ⊩ _α_ } for every _α_ ∈ _ForI_ . The family _HI_ = {[ _α_ ] **M** _I_ : _α_ ∈ _ForI_ } is a Heyting algebra with operations 

- [ _α_ ] ∪[ _β_ ] = [ _α_ ∨ _β_ ], 

- [ _α_ ] ∩[ _β_ ] = [ _α_ ∧ _β_ ], 

154 

5 Extensions of the Probability Logics LPP2 and LFOP1 

- [ _α_ ] ⇒[ _β_ ] = [ _α_ → _β_ ], and 

- ∼[ _α_ ] = [¬ _α_ ]. 

Thus, _HI_ is a lattice on _W_ , but it may be not closed under complementation. 

**Definition 5.10** A _measurable probabilistic model_ is a structure **M** = ⟨ _W,_ ≤ _, v, H, μ_ ⟩ where 

- **M** _I_ = ⟨ _W,_ ≤ _, v_ ⟩ is an intuitionistic Kripke model, 

- _H_ is an algebra on _W_ containing _HI_ = {[ _α_ ] : _α_ ∈ _ForI_ }, 

- _μ_ : _H_ →[0 _,_ 1] is a finitely additive probability. 

■ 

Note that _H_ contains all sets of the form _W_ \[ _α_ ], even if for some _α_ ∈ _ForI_ it may be that _W_ \[ _α_ ] ̸= [¬ _α_ ]. The fact that [¬ _α_ ] does not have to contain the complement of [ _α_ ] is the reason why we need both _P_ ≥ _s_ and _P_ ≤ _s_ operators since _P_ ≤ _sα_ will not imply _P_ ≥1− _s_ ¬ _α_ . 

We use _LPP_ 2 _[I] ,_ Meas[to denote the class of all measurable probabilistic models.] 

**Definition 5.11** _The satisfiability relation_ |= is defined by the following conditions for every _LPP_ 2 _[I] ,_ Meas[-model] **[ M]**[ = ⟨] _[W][,]_[ ≤] _[,][ v][,][ H][,][ μ]_[⟩][:] 

- if _α_ ∈ _ForI_ , **M** |= _α_ if _(_ ∀ _w_ ∈ _W )w_ ⊩ _α_ , 

- **M** |= _P_ ≥ _sα_ if _μ(_ [ _α_ ] _)_ ≥ _s_ , 

- **M** |= _P_ ≤ _sα_ if _μ(_ [ _α_ ] _)_ ≤ _s_ , 

- if _A_ ∈ _ForP_ , **M** |= ¬ _A_ if **M** |= _A_ does not hold, and 

- if _A, B_ ∈ _ForP_ , **M** |= _A_ ∧ _B_ if **M** |= _A_ , and **M** |= _B_ . ■ 

**Definition 5.12** A formula _ϕ_ ∈ _ForLPP_ 2 _I_[is] _[ satisfiable]_[ if there is a] _[ LPP]_ 2 _[I] ,_ Meas[-model] **M** such that **M** |= _ϕ_ ; _ϕ_ is _valid_ if for every _LPP_ 2 _[I] ,_ Meas[-model] **[ M]**[,] **[ M]**[|=] _[ϕ]_[; a set of] formulas is _satisfiable_ if there is an _LPP_ 2 _[I] ,_ Meas[-model] **[ M]**[ such that for every formula] _ϕ_ from the set, **M** |= _ϕ_ . ■ 

## _**5.6.2 Axiomatization, Completeness, Decidability**_ 

An axiomatization that characterizes the set of all _LPP_ 2 _[I] ,_ Meas[-valid formulas can be] obtain by combining 

- any propositional intuitionistic axiomatization for _ForI_ , 

- any classical propositional axiomatization for _ForP_ and 

- probabilistic axioms and rules from Sect. 3.2 

with the proviso that in this framework the probabilistic operators _P_ ≥ _._ , and _P_ ≤ _._ are independent. Thus, Axiom 3 from the system _AxLPP_ 2 should be rewritten in the form 

_P_ ≥1− _r_ ¬ _α_ →¬ _P_ ≥ _sα_ for _s > r._ 

5.6 An Intuitionistic Probability Logic 

155 

Strong completeness and decidability theorems can be obtained in the similar way as it was shown earlier. Details can be found in [19–21]. 

We will show here that even if we start with classical logic, possible worlds semantics naturally produces intuitionistic logic. It turns out that intuitionistic implication will coincide with conditional probability when probability is equal to 1. 

Let us start with a standard possible-world model _M_ = ⟨ _W, H, μ, v_ ⟩. We may define a preorder (reflexive and transitive relation) _R_ on _W_ by: _uRw_ iff for every primitive proposition _p_ , _v(u, p)_ = _true_ implies _v(w, p)_ = _true_ . From this we may obtain a partial order in the usual way. First we introduce an equivalence relation ∼ defined by: _u_ ∼ _w_ iff _uRw_ and _wRu_ , and then we split _W_ into equivalence classes: _Cu_ = { _w_ : _u_ ∼ _w_ }. Now we may pick a selection _W_[′] ⊂ _W_ of representatives of equivalence classes (one for each class). So we have _(_ ∀ _u_ ∈ _W )(_ ∃ _w_ ∈ _W_[′] _)(u_ ∼ _w)_ . Obviously, _R_ induces a partial order ≤ on _W_[′] such that _u_ ≤ _w_ iff _u R w_ . Now we have a Kripke model with a partial ordering relation on worlds ⟨ _W_[′] _,_ ≤ _, v_ ⟩ which makes it a model for intuitionistic logic. Namely, we may define (semantically) a new propositional connective → by: _w_ |= _α_ → _β_ iff _(_ ∀ _w_[′] ≥ _w)(w_[′] |= _α_ implies _w_[′] |= _β)_ . We may also define a new, intuitionistic, negation by: − _α_ = _α_ →⊥. Therefore, even if we start with classical logic, when we come to models, we have an intuitionistic implication built in. 

The interest in intuitionistic implication, besides the arguments proposed at the start of this section, comes from the fact that conditional probability, which is often used as the proper form of entailment in the context of probability logic, coincides in a sense with the intuitionistic implication: 

## **Theorem 5.16** 

**==> picture [237 x 44] intentionally omitted <==**

However, this symmetry holds only in the case when probability is equal to 1. It is possible to construct models in which conditional probability is high while the probability of (intuitionistic) implication is low and vice versa. The reason is that, despite the fact that both operators are defined globally (and not locally, in each world) the definitions are quite different. Conditional probability considers (i.e., counts) only worlds in which _α_ is true, while intuitionistic implication takes into account also their predecessors. We may say, in a sense, that conditional probability disregards the development of events and regards only the final stages (with regard to the validity of _α_ ), i.e., the analysis starts with the worlds in which _α_ is true and disregards the previous stages in which _α_ may be “not yet true”. Existence of long time-lines which end with worlds in which _α_ is not true adds to the probability of _α_ → _β_ , while it is irrelevant for the conditional probability. On the other hand, a long sequence which has an ending in which _α_ is true and _β_ is not, reduces considerably the probability of _α_ → _β_ , while it may, in the presence of a relevant number of worlds in which both _α_ and _β_ are true, be insignificant for conditional probability. 

156 

5 Extensions of the Probability Logics LPP2 and LFOP1 

## **5.7 Logics with Conditional Probability Operators** 

Our work on complete axiomatization of the notion of conditional probability involves both Kolmogorov and de Finetti concepts of developing probability theory [7, 8, 22–24]. While Kolmogorov derives conditional probability from the notion of probability, de Finetti postulates conditional probability as a primitive notion and from it derives the notion of probability. 

Here we shall just outline the corresponding formalization in the case of logic _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈ with approximate conditional probabilities. Details can be found for instance in [26, 33]. 

## _**5.7.1 A Logic LPCP**_ **2[[][0]** _**[,]**_ **[1][]]**[Q] _**[(][ε][)][,]**_ **[≈]** _**with Approximate Conditional Probabilities**_ 

A Hardy field is a recursive non-Archimedean field which contains all rational functions of a fixed positive infinitesimal _ε_ which belongs to[∗] R. Some examples of infinitesimal are (in ascending order, if _ε >_ 0): _ε_[3] + _ε_[4] , _ε_[2] − 5 _ε_[6] , 100 _ε_[, 85] _[ε]_[, or nega-] tive infinitesimals: − _ε_ , − _ε_[2] , …Q _(ε)_ contains all rational numbers. The unit interval of Q _(ε)_ is denoted by [0 _,_ 1]Q _(ε)_ . 

The basic probability operators are the following binary operators of the form: 

**==> picture [95 x 10] intentionally omitted <==**

where _s_ ∈[0 _,_ 1]Q _(ε)_ and _r_ ∈[0 _,_ 1]Q. The intended meaning is obvious: for instance, _CP_ ≥ _s(α, β)_ means that _Pr(α_ | _β)_ ≥ _s_ , while _CP_ ≈ _r(α, β)_ means that _Pr(α_ | _β)_ − _r_ is 

Similarly to the case of the _LPP_ 2-logic, probabilistic _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈-formulas are Boolean combinations of the basic (atomic) probabilistic (or probability) formulas. Moreover, 

**==> picture [104 x 9] intentionally omitted <==**

where ∗∈{≥ _,_ ≤ _,_ ≈}, introduces other probability operators. 

Semantics is defined similarly as for the _LPP_ 2-logic. The only difference is in definition of satisfiability of atomic probability formulas, which will be explicitly stated in Definition 5.13. Closely related to that is the following convention that extends the conditional probability to entire _H_[2] : for any [0 _,_ 1]Q _(ε)_ -valued probability measure _μ_ and any pair of _X, Y_ ∈ _H_ we assume that 

**==> picture [133 x 10] intentionally omitted <==**

**Definition 5.13** Let **M** = ⟨ _W, H, μ, v_ ⟩ bean _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈ model.Thesatisfiability of the basic probabilistic formulas is defined as follows: 

5.7 Logics with Conditional Probability Operators 

157 

1. **M** |= _CP_ ≤ _s(α, β)_ iff _μ(_ [ _α_ ] **M** | [ _β_ ] **M** _)_ ≤ _s_ ; 

2. **M** |= _CP_ ≥ _s(α, β)_ iff _μ(_ [ _α_ ] **M** | [ _β_ ] **M** _)_ ≥ _s_ ; 

3. **M** |= _CP_ ≈ _r(α, β)_ iff _μ(_ [ _α_ ] **M** | [ _β_ ] **M** _)_ − _r_ is an infinitesimal. 

■ 

## _**5.7.2 Axiomatization**_ 

The axiom system _AxLPCP_ 2[0 _,_ 1]Q _(ε),_ ≈ which characterizes the set of all _LPCP_ 2[0 _,_ Meas _,_ 1]Q _(ε,)_ Neat _,_ ≈[-] valid formulas contains the following set of axiom schemata: 

1. all _ForC_ -instances of classical propositional tautologies 

2. all _ForP_ -instances of classical propositional tautologies 

3. _CP_ ≥0 _(α, β)_ 

4. _CP_ ≤ _s(α, β)_ → _CP<t(α, β)_ , _t > s_ 

5. _CP<s(α, β)_ → _CP_ ≤ _s(α, β)_ 

6. _P_ ≥1 _(α_ ↔ _β)_ → _(P_ = _sα_ → _P_ = _sβ)_ 

7. _P_ ≤ _sα_ ↔ _P_ ≥1− _s_ ¬ _α_ 

8. _(P_ = _sα_ ∧ _P_ = _tβ_ ∧ _P_ ≥1¬ _(α_ ∧ _β))_ → _P_ =min _(_ 1 _,s_ + _t)(α_ ∨ _β)_ 

9. _P_ =0 _β_ → _CP_ =1 _(α, β)_ 

10. _(P_ = _tβ_ ∧ _P_ = _s(α_ ∧ _β))_ → _CP_ = _s/t(α, β)_ , _t_ ̸= 0 

11. _CP_ ≈ _r(α, β)_ → _CP_ ≥ _r_ 1 _(α, β)_ , for every rational _r_ 1 ∈[0 _, r)_ 

12. _CP_ ≈ _r(α, β)_ → _CP_ ≤ _r_ 1 _(α, β)_ , for every rational _r_ 1 ∈ _(r,_ 1] 

and inference rules: 

1. From _ϕ_ and _ϕ_ → _ψ_ infer _ψ_ . 

2. If _α_ ∈ _ForC_ , from _α_ infer _P_ ≥1 _α_ . 

3. From _A_ → _P_ ̸= _sα_ , for every _s_ ∈[0 _,_ 1]Q, infer _A_ →⊥. 

4. For every _r_ ∈[0 _,_ 1]Q, from _A_ → _CP_ ≥ _r_ −1 _/n(α, β)_ , for every integer _n_ ≥ 1 _/r_ , and _A_ → _CP_ ≤ _r_ +1 _/n(α, β)_ for every integer _n_ ≥ 1 _/(_ 1 − _r)_ , infer _A_ → _CP_ ≈ _r(α, β)_ . 

It is easy to see (just put → _p_ instead of _β_ ) that the axioms 3–5 generalize the corresponding axioms from the system _AxLPP_ 2 . Axiom 9 conforms with the useful practice of assuming conditional probability to be 1, whenever the condition has the probability 0. Axiom 10 expresses the standard definition of conditional probability, while the axioms 11 and 12, and Rule 4 describe the relationship between the standard conditional probability and the conditional probability infinitesimally close to some rational _r_ ∈[0 _,_ 1]Q. The rules 3 and 4 are infinitary. Rule 3 guarantees that the probability of a formula belongs to the set _S_ . 

The main difference in the completeness-proof technique is in the construction of a canonical model from a maximal consistent set of formulas _T_ , namely the definition of a measure _μT_ . Here _μT_ is defined as follows: 

**==> picture [113 x 10] intentionally omitted <==**

158 

5 Extensions of the Probability Logics LPP2 and LFOP1 

The existence of such _s_ is a consequence of Lemma 5.1, while the uniqueness is a consequence of the consistency of _T_ . In particular, we have the following theorem: 

**Theorem 5.17** (Strong completeness for _LPCP_ 2[[][0] _,_ Meas _[,]_[1][]][Q] _[(][ε] ,[)]_ Neat _[,]_[≈][)] _[A][set][T][of][formulas][is] AxLPCP_ 2[0 _,_ 1]Q _(ε),_ ≈ _-consistent iff it is LPCP_ 2[0 _,_ Meas _,_ 1]Q _(ε,)_ Neat _,_ ≈ _[-satisfiable.]_ ■ 

## **5.8 Polynomial Weight Formulas** 

In this section, we shall briefly outline the solution of the problem of finding a strongly complete propositional axiomatization of logics for polynomial weight formulas proposed by Fagin et al. [5]. In the same way, it is possible to address the related issue for logic with linear weight formulas from [5]. All technical details can be found in [2, 28–30]. 

First we introduce the notion of a polynomial weight term. The corresponding inductive definition is given below 

**==> picture [87 x 10] intentionally omitted <==**

Here _α_ is an arbitrary classical propositional formula, _r_ ∈[0 _,_ 1]Q and _f , g_ are variables for polynomial weight terms. 

An atomic polynomial weight formula is a formula of the form 

**==> picture [27 x 10] intentionally omitted <==**

where _f , g_ are arbitrary polynomial weight terms. The set of polynomial weight formulas For _P_ contains Boolean combinations of atomic polynomial weight formulas, while the set of formulas For _PWF_ = For _C_ ∪ For _P_ . 

The other types of the standard qualitative formulas _f_ ≥ _g_ , _f < g_ , _f > g_ and _f_ = _g_ are introduced in the usual way. Note that the usual meaning of the atomic weight term _w(α)_ is the weight of the formula _α_ , which can be interpreted in terms of uncertain reasoning as the agent’s measure (level of confidence) in _α_ . The corresponding semantics for the logic _PWF_ of polynomial weight formulas is virtually the same as for the _LPP_ 2. A complete axiomatization _AxPWF_ is given below 

Axioms for propositional reasoning 

1. all substitutional instances of the classical propositional tautologies. 

Axioms for probabilistic reasoning 

2. _P(α)_ ⩾ 0. 

3. _P(α_ ∨ _β)_ = _P(α)_ + _P(β)_ , for disjoint _α_ and _β_ . 

5.8 Polynomial Weight Formulas 

159 

Axioms about rational numbers 

4. _r_ ⩾ _s_ , iff _r_ ⩾ _s_ . 

Axioms about commutative ordered rings 

5. _f_ + _g_ = _g_ + _f_ 

6. _(f_ + _g)_ + _h_ = _f_ + _(g_ + _h)_ 

7. _f_ + 0 = _f_ 

8. _f_ − _f_ = 0 

9. _f_ · _g_ = _g_ · _f_ 

10. _f_ · _(g_ · _h)_ = _(f_ · _g)_ · _h_ 11. _f_ · 1 = _f_ 

12. _f_ · _(g_ + _h)_ = _(f_ · _g)_ + _(f_ · _h)_ 

13. _f_ ⩾ _g_ ∨ _g_ ⩾ _f_ 

14. _(f_ ⩾ _g_ ∧ _g_ ⩾ _h)_ → _f_ ⩾ _h_ 15. _f_ ⩾ _g_ → _f_ + _h_ ⩾ _g_ + _h_ 16. _(f_ ⩾ _g_ ∧ _h >_ 0 _)_ → _f_ · _h_ ⩾ _g_ · _h_ 

Inference rules 

1. From _Φ_ and _Φ_ → _�_ infer _�_ . 

2. From _α_ infer _P(α)_ = 1. 

3. From { _φ_ → _f_ ⩾ − _n_[−][1] | _n_ = 1 _,_ 2 _,_ 3 _, . . ._ } infer _φ_ → _f_ ⩾ 0. 

All relevant proof-theoretical notions are the same as for the _LPP_ 2-logic. Using the same technique that is thoroughly elaborated in Chap. 3, we can show the corresponding strong completeness theorem. Decidability and complexity (PSPACEcompleteness) of the PSAT problem are proved in [5]. 

## **5.9 Logics with Unordered or Partially Ordered Ranges** 

We conclude this chapter with a discussion on probability logics with unordered ranges of probability functions that are studied in [9, 11–14] (consider also Keynes’ view described in Sect. 2.6.1). The particular ranges that we have in mind are the field of _p_ -adic numbers Q _p_ for the given prime number _p_ , the field C of complex numbers and a lattice with the additional underlying structure (e.g., [0 _,_ 1]Q ×[0 _,_ 1]Q with the product order). 

Probability functions with such ranges naturally arose in various phenomena involving quantum physics, incomparability, and indeterminacy. Theoretical background can be found in so-called vector valued measure theory. The main idea is to replace the notion of an ordering with the notion of a metric space (Banach space, pre-Hilbert space, Hilbert space, etc.). 

5 Extensions of the Probability Logics LPP2 and LFOP1 

160 

In terms of probability assertions, the atomic statements have the following two forms: 

- _Pr(α)_ ∈ _B_ [ _c, r_ ], i.e., the probability of _α_ is in the closed ball with the center _c_ and radius _r_ ; 

- _Pr(α)_ ∈ _B(c, r)_ , i.e., the probability of _α_ is in the open ball with the center _c_ and the radius _r_ . 

Due to the fact that any _p_ -adic norm | | _p_ generates an ultrametric space with respect to _p_ -adic metric _dp(x, y)_ = | _x_ − _y_ | _p_ , we have a peculiar consequence that _B_ [ _c, r_ ] = _B(c, r)_ and _B_ [ _c, r_ ] = _B_ [ _x, r_ ] for all _x_ ∈ _B_ [ _c, r_ ]. In the case of complex valuedprobabilityfunctions,thiswillnotbethecaseduetothewell-knownproperties of the Euclidean metrics on C. We shall illustrate the completeness-proof technique in the case of the logic _L_ Q _p_ . 

Given the prime number _p_ , a _p_ -adic norm | | _p_ of any integer _k_ is defined by 

**==> picture [35 x 24] intentionally omitted <==**

where _k_ = _p[m]_ · _r_ ( _r_ is not divisible by _p_ ) is the unique prime factorization of _k_ . This notion is naturally extended on rational numbers by 

**==> picture [51 x 27] intentionally omitted <==**

The field Q _p_ of _p_ -adic numbers can be obtained as a completion (with respect to Cauchy sequences) of the field of rational numbers Q in _p_ -adic norm | | _p_ on Q. 

## _**5.9.1 A Logic for Reasoning About p-adic Valued Probabilities**_ 

Let _p_ be a fixed prime and _M_ ∈ N be an arbitrary large but fixed positive integer. We introduce the following sets: 

1. Q _M_ = { _r_ ∈ Q : | _r_ | _p_ ≤ _p[M]_ }, 

2. Z _M_ = Z[−] ∪{0 _,_ 1 _,_ 2 _, . . . , M_ }, where Z[−] denotes the set of all negative integers, and 

3. _R_ = { _p[M]_[−] _[n]_ : _n_ ∈ N} ∪{0} = { _p[n]_ : _n_ ∈ Z _M_ } ∪{0}. 

Suppose that _φ_ is a countable set of propositional letters. By For _C_ we will denote the set of all propositional formulas over _φ_ . Propositional formulas will be denoted by _α_ , _β_ , _γ_ , etc. The set For _LP_ Q _p_ of probabilistic formulas is defined as the least set satisfying 

5.9 Logics with Unordered or Partially Ordered Ranges 

161 

- If _α_ ∈ For _C_ , _r_ ∈ Q _M, ρ_ ∈ _R_ then _Kr,ρα_ is probabilistic formula. 

- If _ϕ, φ_ are probabilistic formulas then _(_ ¬ _ϕ)_ , _(ϕ_ ∧ _φ)_ are probabilistic formulas 

**==> picture [212 x 16] intentionally omitted <==**

**Definition 5.14** An _L_ Q _p_ -model is a structure _M_ = ⟨ _W, H, μ, v_ ⟩ where _W_ , _H_ and _v_ have the same meaning as before. The only difference is in the definition of _μ_ 

- _μ_ : _H_ → _B_ [0 _, p[M]_ ] is an additive function such that _μ(W )_ = 1. 

**==> picture [9 x 8] intentionally omitted <==**

The satisfiability relation is defined similarly as before. In the next definition, we emphasis the only difference, namely the satisfiability of the atomic formula _Kr,ρ_ . 

**Definition 5.15** Let _M_ = ⟨ _W, H, μ, v_ ⟩ be an _L_ Q _p_ -model. The satisfiability relation on atomic formulas of the form _Kr,ρ_ is defined by 

- If _α_ ∈ For _C_ then _M_ |= _Kr,ρα_ iff | _μ(_ [ _α_ ] _)_ − _r_ | _p_ ≤ _ρ_ . 

■ 

Let us pay attention on the definition of satisfiability for the formulas of the form _Kr,ρα_ . For arbitrary _ρ_ , _M_ |= _Kr,ρα_ means that _μ(_ [ _α_ ] _)_ belongs to the _p_ -adic ball with the center _r_ and the radius _ρ_ . In the special case when _ρ_ = 0 and _M_ |= _Kr,_ 0 _α_ , according to Definition 5.15, _μ(_ [ _α_ ] _)_ = _r_ . 

Also, we can calculate the measure of tautology (⊤) and contradiction (⊥). _μ_ is a measure that satisfies conditions of normalization and additivity (see Definition 5.14) and since [⊤] = _W_ and [⊥] = ∅ we conclude that _μ(_ [⊤] _)_ = 1 and _μ(_ [⊥] _)_ = 0, i.e., for every model _M_ , _M_ |= _K_ 1 _,_ 0 → _p_ and _M_ |= _K_ 0 _,_ 0⊥. 

The axiom system _AXL_ Q _p_ involves the next axiom schemas 

1. Substitutional instances of tautologies. 

2. _Kr,ρα_ → _Kr,ρ_[′] _α_ , whenever _ρ_[′] ≥ _ρ_ 

3. _Kr_ 1 _,ρ_ 1 _α_ ∧ _Kr_ 2 _,ρ_ 2 _β_ ∧ _K_ 0 _,_ 0 _(α_ ∧ _β)_ → _Kr_ 1+ _r_ 2 _,_ max _(ρ_ 1 _,ρ_ 2 _)(α_ ∨ _β)_ . 

4. _Kr_ 1 _,ρ_ 1 _α_ →¬ _Kr_ 2 _,ρ_ 2 _α_ , if | _r_ 1 − _r_ 2| _p >_ max _(ρ_ 1 _, ρ_ 2 _)_ 

5. _Kr_ 1 _,ρα_ → _Kr_ 2 _,ρα_ , if | _r_ 1 − _r_ 2| _p_ ≤ _ρ_ 

and inference rules 

1. From _ϕ_ and _ϕ_ → _ψ_ infer _ψ_ . 

2. From _α_ infer _K_ 1 _,_ 0 _α_ 

3. If _n_ ∈ N, from _ϕ_ →¬ _Kr,pM_ − _n α_ for every _r_ ∈ Q _M_ , infer _ϕ_ →⊥. 

4. From _α_ →⊥, infer _K_ 0 _,_ 0 _α_ 

5. If _r_ ∈ Q _M_ , from _ϕ_ → _Kr,pM_ − _n α_ for every _n_ ∈ N, infer _ϕ_ → _Kr,_ 0 _α_ . 

6. From _α_ ↔ _β_ infer _(Kr,ρα_ → _Kr,ρβ)_ . 

Completeness technique is essentially the same as it was outlined in Sect. 5.1. On the other hand, the analysis of decidability involves a nontrivial adaptation of the corresponding argument for the _LPP_ 2 logic. Specific technical details can be found in [13]. 

5 Extensions of the Probability Logics LPP2 and LFOP1 

162 

## **5.10 Other Extensions** 

Here we will briefly mention some other of our results related to probability logics. The paper [31] discusses the proof-theoretical and the model-theoretical approaches to a probabilistic logic which allows reasoning about the finitely additive probability measures on formulas generated by an arbitrary [0 _,_ 1]-valued evaluation of the set of propositional letters using Gödel’s and product t-norms. The corresponding formal language enables efficient formalization of classification problems with criteria expressible as propositional formulas. Combinations of probability and justification logics are analyzed in [16, 17]. Doder and Ognjanovi´c [3] presents an approach which allows reasoning about independence and probabilistic support in a probability logic. An infinitary strongly complete propositional logic with unary operators that speak about upper and lower probabilities is introduced in [34], while for some restricted fragments of the logic, finitary axiomatic systems are provided. Strong completeness for the class of measurable structures of an epistemic logic with probabilistic common knowledge and infinitely many agents is given in [35]. Ghilezan et al. [6] is a first step towards a formal system for probabilistic reasoning in _λ_ -calculus with intersection types. 

## **References** 

1. Bhaskara Rao, K.P.S., Bhaskara Rao, M.: Theory of Charges. Academic Press, Cambridge (1983) 

2. Doder, D., Marinkovi´c, B., Maksimovi´c, P., Perovi´c, A.: A logic with conditional probability operators. Publications de L’Institut Mathematique (N.S.) **87** (101), 85–96 (2010). http://elib. mi.sanu.ac.rs/files/journals/publ/107/n101p085.pdf 

3. Doder, D., Ognjanovi´c, Z.: Probabilistic logics with independence and probabilistic support. progic 2015: The Seventh Workshop on Combining Probability and Logic, 22–24 April 2015, University of Kent, Canterbury, 25–26 (2015). https://blogs.kent.ac.uk/jonw/files/2015/04/ ProgicAbstractsBooklet2015.pdf 

4. Dordevi´c, R., Raškovi´c, M., Ognjanovi´c, Z.: Completeness theorem for propositional probabilistic models whose measures have only finite ranges. Arch. Math. Logic **43** , 557–563 (2004) 

5. Fagin, R., Halpern, J., Megiddo, N.: A logic for reasoning about probabilities. Inf. Comput. **87** (1–2), 78–128 (1990) 

6. Ghilezan, S., Iveti´c, J., Ognjanovic, Z., Savi´c, N.: Towards probabilistic reasoning about lambda terms with intersection types. In: Ghilezan, S., Ivetic, J. (ed.), Proceedings of the 22nd International Conference on Types for Proofs and Programs, TYPES 2016, pp. 23–26. Novi Sad, Serbia (2016) 

7. Ikodinovi´c, N.: Some Probability and Topological Logics. Phd thesis (in Serbian). University of Kragujevac (2005). http://elibrary.matf.bg.ac.rs/bitstream/handle/123456789/194/ phdNebojsaIkodinovic.pdf?sequence=1 

8. Ikodinovi´c, N., Ognjanovi´c, Z.: A logic with coherent conditional probabilities. In: Godo, L. (ed.), Proceedings of the 8th European Conference Symbolic and Quantitative Approaches to Reasoning with Uncertainty, ECSQARU 2005, Barcelona, Spain, July 6–8, 2005. Lecture Notes in Computer Science, vol. 3571, pp. 726–736. Springer, Heidelberg (2005) 

9. Ikodinovi´c, N., Raškovi´c, M., Markovi´c, Z., Ognjanovi´c, Z.: Logics with generalized measure operators. J Multiple Valued Logic Soft Comput. **20** (5–6), 527–555 (2013) 

163 

References 

10. Ikodinovi´c, N., Ognjanovi´c, Z., Perovi´c, A., Raškovi´c, M.: Hierarchies of probabilistic logics. Int. J. Approx. Reason. **55** (9), 1830–1842 (2014) 

11. Ili´c-Stepi´c, A., Ognjanovi´c, Z.: Complex valued probability logics. Publications de l’Institut Mathematique, N.s. tome 95(109), 73–86 (2014). http://elib.mi.sanu.ac.rs/files/journals/publ/ 115/n109p073.pdf 

12. Ili´c-Stepi´c, A., Ognjanovi´c, Z.: Logics for reasoning about processes of thinking with information coded by p-adic numbers. Studia Logica **103** , 145–174 (2015) 

13. Ili´c-Stepi´c, A., Ognjanovi´c, Z., Ikodinovi´c, N., Perovi´c, A.: A p-adic probability logic. Math. Logic Q. **58** (4–5), 63–280 (2012) 

14. Ili´c-Stepi´c, A., Ognjanovi´c, Z., Ikodinovi´c, N.: Conditional p-adic probability logic. Int. J. Approx. Reason. **55** (9), 1843–1865 (2014) 

15. Keisler, J.: Model Theory for Infinitary Logic. North-Holland, Amsterdam (1971) 

16. Kokkinis, I., Maksimovi´c, P., Ognjanovi´c, Z., Studer, T.: First steps towards probabilistic justification logic. Logic J. IGPL **23** (4), 662–687 (2015) 

17. Kokkinis, I., Ognjanovi´c, Z., Studer, T.: Probabilistic justification logic. In: Artemov, S., Nerode, A. (eds.), Proceedings of Logical Foundations of Computer Science International Symposium, LFCS 2016. Lecture Notes in Computer Science, January 4–7, 2016, vol. 9537, pp. 174–186. Deerfield Beach, FL, USA (2016) 

18. Kripke, S.: Semantical analysis of intuitionistic logic I. In: Formal Systems and Recursive Functions, pp. 93–130. North-Holland, Amsterdam (1965) 

19. Markovi´c, Z., Ognjanovi´c, Z., Raškovi´c, M.: A probabilistic extension of intuitionistic logic. Math. Logic Q. **49** , 415–424 (2003) 

20. Markovi´c, Z., Ognjanovi´c, Z., Raškovi´c, M.: An intuitionistic logic with probabilistic operators. Publications de L’Institute Matematique (N.S.) **73** (87): 31–38 (2003). http://elib.mi.sanu.ac. rs/files/journals/publ/93/n087p031.pdf 

21. Markovi´c, Z., Ognjanovi´c, Z., Raškovi´c, M.: What is the proper propositional base for probabilistic logic? IPMU **2004** , 443–450 (2004) 

22. Miloševi´c, M., Ognjanovi´c, Z.: A first-order conditional probability logic. Logic J. Interest Gr. Pure Appl. Logics **20** (1), 235–253 (2012) 

23. Miloševi´c, M., Ognjanovi´c, Z.: A first-order conditional probability logic with iterations. Publications de L’Institute Matematique, N.S. **93** (107), 19–27 (2013). http://elib.mi.sanu.ac.rs/files/ journals/publ/113/n107p019.pdf 

24. Ognjanovi´c,Z.,Ikodinovi´c,N.: Alogic withhigherorderconditional probabilities.Publications de L’Institute Matematique (Beograd), ns. **82** (96), 141–154 (2007). http://elib.mi.sanu.ac.rs/ files/journals/publ/102/n096p141.pdf 

25. Ognjanovi´c, Z., Raškovi´c, M.: Some probability logics with new types of probability operators. J. Logic Comput. **9** (2), 181–195 (1999) 

26. Ognjanovi´c, Z., Markovi´c, Z., Raškovi´c, M.: Completeness theorem for a Logic with imprecise and conditional probabilities. Publications de L’Institute Matematique Ns. **78** (92), 35–49 (2005). http://elib.mi.sanu.ac.rs/files/journals/publ/98/n092p035.pdf 

27. Ognjanovi´c, Z., Perovi´c, A., Raškovi´c, M.: Logics with the qualitative probability operator. Logic J. IGPL **16** (2), 105–120 (2008) 

28. Perovi´c, A.: Some applications of the formal method in set theory, model theory, probabilistic logics and fuzzy logics. Ph.d. thesis (in Serbian). University of Belgrade (2008). http://elibrary. matf.bg.ac.rs/bitstream/handle/123456789/100/phdAleksandarPerovic.pdf?sequence=1 

29. Perovi´c, A., Ognjanovi´c, Z., Raškovi´c, M., Markovi´c, Z.: A probabilistic logic with polynomial weight formulas. In: Hartmann, S., Kern-Isberner, G, (eds.), 5th International Symposium on Foundations of Information and Knowledge Systems, FoIKS 2008, Proceedings. Lecture Notes in Computer Science, Pisa, Italy, February 11–15, 2008, vol. 4932, pp. 239–252. Springer, Heidelberg (2008) 

30. Perovi´c, A., Ognjanovi´c, Z., Raškovi´c, M., Markovi´c, Z.: How to restore compactness into probabilistic logics? In: Hölldobler, S., Lutz, C., Wansing, H. (eds.), 11th European Conference on Logics in Artificial Intelligence, JELIA 2008, Proceedings. Lecture Notes in Computer Science, Dresden, Germany, September 28–October 1, 2008, vol. 5293, pp. 338–348. Springer, Heidelberg (2008) 

5 Extensions of the Probability Logics LPP2 and LFOP1 

164 

31. Perovi´c, A., Ognjanovi´c, Z., Raškovi´c, M., Radojevi´c, D.: Finitely additive probability measures on classical propositional formulas definable by Godel’s t-norm and product t-norm. Fuzzy Sets Syst. **169** , 65–90 (2011) 

32. Raškovi´c, M.: Completeness theorem for biprobability models. J. Symb. Logic **51** (3), 586–590 (1986) 

33. Raškovi´c, M., Markovi´c, Z., Ognjanovi´c, Z.: A logic with approximate conditional probabilities that can model default reasoning. Int. J. Approx. Reason. **49** (1), 52–66 (2008) 

34. Savi´c, N., Doder, D., Ognjanovi´c, Z.: A logic with upper and lower probability operators. In: Augustin, T., Doria, S., Miranda, E., Quaeghebeur, E. (eds.) Proceedings of the 9th International Symposium on Imprecise Probability: Theories and Applications, ISIPTA ’15, Pescara, Italy, 2015, pp. 267–276. SIPTA Society for Imprecise Probability, Theories and Applications (2015) 

35. Tomovi´c, S., Ognjanovi´c, Z., Doder, D.: Probabilistic common knowledge among infinite number of agents. In: Destercke, S., Denoeux, T. (eds.), Proceedings of the 13th European Conference Symbolic and Quantitative Approaches to Reasoning with Uncertainty ECSQARU 2015. Lecture Notes in Artificial Intelligence, Compiegne, France, July 15–17, 2015, vol. 9161, pp.496–505 (2015) 

## **Chapter 6 Some Applications of Probability Logics** 

## **Dragan Doder, Aleksandar Perovi´c and Angelina Stepi´c** 

**Abstract** In this chapter, we review some application areas of probability logics. The first part of the chapter is devoted to the theory of nonmonotonic inference and its deep connections with probability logic. We describe how our system _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈ (from Sect. 5.7) can be used to model default reasoning. Then, using the techniques from the Chaps. 4 and 5, we present a solution for an open problem of construction a propositional logic for reasoning about evidence (Halpern and Pucella, J Artif Intell Res 26:1–34, 2006 [15]). In the third section, we discuss a method for logical modeling of the process of human thinking based on _p_ -adic numbers. The fourth section briefly describes some additional papers in the application area of probability logics. This chapter covers some results from Doder, Publications de l’Institut Mathématique, ns. 90(104):13–22, 2011 [5], Doder and Woltran, Scalable uncertainty management SUM 2014. Lecture notes in artificial intelligence, vol 8720, pp 134–147, 2014 [6], Doder et al., A probabilistic temporal logic that can model reasoning about evidence, vol 5956, pp 9–24, 2010 [7], Doder et al. Int J Approx Reason 51:832–845, 2010 [8], Doder et al., Symbolic and quantitative approaches to reasoning with uncertainty ECSQARU 2011. Lecture notes in artificial intelligence, vol 6717, pp 459–471, 2011 [9], Doder et al., J Log Comput 23(3):487–515, 2013 [10], Ili´c-Stepi´c and Ognjanovi´c, Studia Logica 103:145–174, 2015 [17], Ognjanovi´c et al., Ann Math Artif Intell 65(2–3):217–243, 2012, [25], Raškovi´c et al., Int J Approx Reason 49(1):52–66, 2008 [28]. 

## **6.1 Nonmonotonic Reasoning and Probability Logics** 

## _**6.1.1 System P and Rational Monotonicity**_ 

Nonmonotonic reasoning is a field of artificial intelligence that studies behavior of the so-called common sense reasoning from available, but incomplete data. Often, an expert possesses incomplete knowledge and use it to infer further information in order to make decisions and plan actions. Thus, nonmonotonic logics deal with principled reasoning about normal or typical situations where the conclusion might be retracted after a new information is added. In [13], Gabbay suggested that the study 

165 

© Springer International Publishing AG 2016 Z. Ognjanovi´c et al., _Probability Logics_ , DOI 10.1007/978-3-319-47012-2_6 

166 

6 Some Applications of Probability Logics 

of default reasoning should be focused on the corresponding consequence relations |∼ on formulas, where a default rule _α_ |∼ _β_ can be read as “if _α_ , then generally _β_ .” Soon after, Kraus, Lehmann and Magidor proposed in [20] a set of properties, named System P (P stands for preferential), that every nonmonotonic consequence relation should satisfy. Those properties are widely accepted as the core of nonmonotonic reasoning (see, for example [12]). 

A preferential relation [20] is a binary relation |∼ on the set of propositional formulas, which satisfies the following properties of so-called System P ( _REF_ –Reflexivity, _LLE_ –Left logical equivalence, _RW_ –Right weakening, _CM_ –Cautious monotonicity): 

**==> picture [211 x 77] intentionally omitted <==**

For a set of defaults _Δ_ , we write _Δ_ ⊢ _P α_ |∼ _β_ if the default _α_ |∼ _β_ is deducible from _Δ_ using System P. In the paper [21] of Lehmann and Magidor, the additional rule of Rational monotonicity is considered: 

**==> picture [96 x 24] intentionally omitted <==**

and nonstandard probabilistic semantics is proposed. A preferential relation which satisfies the rule _RM_ is called a rational relation. Let _μ_ be a finitely additive nonstandard probability measure on formulas and let the binary relation |∼ _μ_ be defined as 

**==> picture [155 x 11] intentionally omitted <==**

Lehmann and Magidor have proved that each rational relation is generated by some neat finitely additive probability measure, i.e., for each rational relation |∼ there is a finitely additive hyperreal-valued probability measure _μ_ such that |∼=|∼ _μ_ . 

The classes of preferential and rational relations are not distinguishable using the language of defaults (that contains |∼, but not |≁). 

## _**6.1.2 Modeling Defaults in LPCP**_ **[[][0]** _**[,]**_ **[1][]]**[Q] _**[(ε)][,]**_ **[≈]** 

## **2** 

We can use _CP_ ≈1 _(β, α)_ to syntactically represent the default _α_ |∼ _β_ . In the sequel, we will use _α_ |∼ _β_ both in the original context of the system P and to denote the corresponding translation _CP_ ≈1 _(β, α)_ in _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈ (Sect. 5). In the case of a finite default base our approach produces the same result as the other mentioned approaches, namely it is equivalent to P. 

6.1 Nonmonotonic Reasoning and Probability Logics 

167 

**Theorem 6.1** _For every finite default base Δ and for every default α_ |∼ _β_ 

**==> picture [173 x 17] intentionally omitted <==**

_Proof_ Since (the corresponding translation of) all axioms and rules (e.g. _(CP_ ≈1 _(β, α)_ ∧ _CP_ ≈1 _(γ, α))_ → _CP_ ≈1 _(β_ ∧ _γ, α)_ corresponds to AND rule) of the system P are valid in the class of nonstandard probability models from [21], and _LPCP_ 2[[][0] _,_ Meas _[,]_[1][]][Q] _[(ε)] ,_ Neat _[,]_[≈][is a subclass of that class, P is sound with respect to] _[ LPCP]_ 2[[][0] _,_ Meas _[,]_[1][]][Q] _[(ε)] ,_ Neat _[,]_[≈][.] On the other hand, following the ideas from [21, Lemma 4.9], we can show that for every finite default base _Δ_ and for every default _α_ |∼ _β_ , if _Δ_ ⊬ _P α_ |∼ _β_ then _Δ_ ⊬ _AxLPCP_ 2[0 _,_ 1]Q _(ε),_ ≈ _α_ |∼ _β_ . The key step in the proof is that there is a finite rational model **M** which satisfies _Δ_ and does not satisfy _α_ |∼ _β_ . **M** can be transformed to an _LPCP_ 2[0 _,_ Meas _,_ 1]Q _(ε),_ Neat _,_ ≈[-model] **[M]**[′][such][that][for][every][default] _[d]_[,] **[M]**[|=] _[d]_[iff] **[M]**[′][|=] _[d]_[.] The transformation can be as follows. For an arbitrary infinitesimal _ε_[′] ∈[0 _,_ 1]Q _(ε)_ a probability distribution _μ_ on _W_ can be defined so that 

- _μ(μ(wwn_ + _n)_ 1 _)_[=] _[ε]_[′][, where] _[ w][n]_[and] _[ w][n]_[+][1][are the sets of all states of the rank] _[ n]_[ and] _[ n]_[ +][ 1] respectively, and 

- all states of the same rank have equal probabilities. 

Since **M** |= _Δ_ and **M** ̸|= _α_ |∼ _β_ , the same holds for **M**[′] , and from the completeness of _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈ we obtain that _Δ_ ⊬ _AxLPCP_ 2[0 _,_ 1]Q _(ε),_ ≈ _α_ |∼ _β_ . ■ 

Theorem 6.1 cannot be generalized to an arbitrary default base _Δ_ , as it is illustrated by the following example: 

_Example 6.1_ It is proved in [21, Lemma 2.7] that the infinite set of defaults _T_ = { _pi_ |∼ _pi_ +1 _, pi_ +1 |∼¬ _pi_ }, where _pi_ ’s are propositional letters for every integer _i_ ≥ 0, has only non well-founded preferential models (a preferential model containing an infinite descending chain of states) in which _p_ 0 |≁ ⊥, i.e., _p_ 0 is consistent. It means that _T_ ⊬ _P p_ 0 |∼⊥. On the other hand, _T_ ⊢ _AxLPCP_ 2[0 _,_ 1]Q _(ε),_ ≈ _p_ 0 |∼⊥ since the [0 _,_ 1]Q _(ε),_ ≈ following holds. Let an _LPCP_ 2 _,_ Meas _,_ Neat[-model] **[ M]**[=][⟨] _[W][,][ H][, μ,][ v]_[⟩][satisfy the set] _[ T]_[.] If _μ(_ [ _pi_ ] _)_ = 0, for some _i >_ 0, then it must be _μ(_ [ _p_ 0] _)_ = 0, and **M** |= _p_ 0 |∼⊥. Thus, suppose that _μ(_ [ _pi_ ] _)_ ̸= 0, for every _i >_ 0. Then, for every _i_ ≥ 0: _[μ(]_[[] _μ([p][i]_[∧] [ _p[p] i_ ] _[i]_[+] _)_[1][]] _[)]_ ≈ 1 and _[μ(]_[[][¬] _[p][i]_[∧] _[p][i]_[+][1][]] _[)]_ ≈ 1, i.e., _[μ(]_[[] _[p][i]_[∧] _[p][i]_[+][1][]] _[)]_ = 1 − _ε_ 1 and _[μ(]_[[][¬] _[p][i]_[∧] _[p][i]_[+][1][]] _[)]_ = 1 − _ε_ 2, for some _μ(_ [ _pi_ +1] _) μ(_ [ _pi_ ] _) μ(_ [ _pi_ +1] _)_ infinitesimals _ε_ 1 and _ε_ 2. A simple calculation shows that which means that _μ(_ [ _pi_ ] _)_ ≤ _ε_ 0 _μ(_ [ _pi_ +1] _)_ for some infinitesimal _ε_ 0. Since, for some _c_ and _k_ , _ε_ 0 ≤ _cε[k]_ , it follows that for every _i >_ 0, 0 ≤ _μ(_ [ _p_ 0] _)_ ≤ _ε[i]_ . Since _μ(_ [ _p_ 0] _)_ ∈ _S_ and there is no positive element of _S_ with such property, it follows that 

**==> picture [168 x 10] intentionally omitted <==**

Since **M** is an arbitrary _LPCP_ 2[[][0] _,_ Meas _[,]_[1][]][Q] _[(ε)] ,_ Neat _[,]_[≈][-model,] _[ T]_[⊢] _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈ _p_ 0 |∼⊥. ■ 

168 

6 Some Applications of Probability Logics 

Note that the above proof of _μ(_ [ _p_ 0] _)_ = 0, does not hold in the case when the range of the probability is the unit interval of[∗] _R_ because[∗] _R_ is _ω_ 1-saturated (which means that the intersection of any countable decreasing sequence of nonempty internal sets must be nonempty). As a consequence, thanks to the restricted ranges of probabilities that P, when we consider infinite default bases.are allowed in _LPCP_ 2[0 _,_ Meas _,_ 1]Q _(ε),_ Neat _,_ ≈[-class of models, our system goes beyond the system] _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈ is rich enough not only to express formulas that represents defaults but also to describe more: probabilities of formulas, negations of defaults, combinations of defaults with the other (probabilistic) formulas, etc. Let us now consider some situations where these possibilities allow us to obtain more conclusions than in the framework of the language of defaults. 

_Example 6.2_ The translation of rational monotonicity, _((α_ |∼ _β)_ ∧¬ _(α_ |∼¬ _γ ))_ → _((α_ ∧ _γ )_ |∼ _β)_ , is _LPCP_ 2[0 _,_ Meas _,_ 1]Q _(ε),_ Neat _,_ ≈[-valid][since][rational][monotonicity][is][satisfied] in every[∗] _R_ -probabilistic model, and _LPCP_ 2[0 _,_ Meas _,_ 1]Q _(ε),_ Neat _,_ ≈[is][a][subclass][of][that][class][of] models. The same holds for the formula ¬ _(true_ |∼ _false)_ corresponding to another property called normality in [12]. ■ 

Note that in the above example we use negated defaults that are not expressible in P. 

_Example 6.3_ Let the default base consist of the following two defaults _s_ |∼ _b_ and _s_ |∼ _t_ , where _s_ , _b_ and _t_ means Swedes, blond and tall, respectively [3]. Because of the inheritance blocking problem, in some systems (for example in P) it is not possible to conclude that Swedes who are not tall are blond ( _(s_ ∧¬ _t)_ |∼ _b_ ). Since our system and P coincide if the default base is finite, the same holds in our framework. In fact, there are some _LPCP_ 2[0 _,_ Meas _,_ 1]Q _(ε),_ Neat _,_ ≈[-models in which the previous formula is not satisfied.] Avoiding a discussion of intuitive acceptability of the above conclusion, we point out that by adding some additional assumptions ( _CP_ =1− _ε(t, s)_ and _CP_ =1− _ε_ 2 _(b, s)_ ) to the default base we can entail that conclusion too. First, note that the assumptions are compatible with defaults _s_ |∼ _t_ and _s_ |∼ _b_ . Then, an easy calculation shows that _P(Ps_ ∧¬ _(s) t)_ = _[P][(][s][)]_[−] _P([P] s[(] )[s]_[∧] _[t][)]_ = _[P][(][s][)]_[−] _[P] P[(] ([s] s[)] )_[+] _[P][(][s][)][ε]_ = _ε_ , and similarly _[P][(] P[s]_[∧¬] _(s)[b][)]_ = _ε_[2] . Finally, we can estimate the conditional probability of _b_ given _s_ ∧¬ _t_ : 

**==> picture [318 x 45] intentionally omitted <==**

It follows that _(s_ ∧¬ _t)_ |∼ _b_ . 

## **6.1.2.1 Decidability of** _**LPCP**_ **2[[][0]** _**[,]**_ **[1][]]**[Q] _**[(ε)][,]**_ **[≈]** 

The decision method presented in this section extends the procedure from Sect. 3.5. We can show that every probability formula _A_ is equivalent to a disjunctive normal form of _A_ : _DNF(A)_ =[�] _[m] i_ =1 � _kj_ = _i_ 1[±] _[X][i][,][j][(][p]_[1] _[, . . . ,][ p][n][)]_[, where] _[ n]_[ is the number of] propositional letters from _A_ , and 

6.1 Nonmonotonic Reasoning and Probability Logics 

169 

- _Xi,j_ ∈{ _CP_ ≥ _s, CP_ ≤ _s_ } _s_ ∈[0 _,_ 1]Q _(ε)_ ∪{ _CP_ ≈ _r_ } _r_ ∈[0 _,_ 1]Q , 

- _Xi,j(p_ 1 _, . . . , pn)_ denotes that the propositional formula which is in the scope of the probability operator _Xi,j_ is in the complete disjunctive normal form, i.e., the propositional formula is a disjunction of the atoms of _A_ . 

Obviously, to prove decidability of our logic, it is enough to show that satisfiability of probability formulas of the form[�] _[k] i_ =1[±] _[X][i][(][p]_[1] _[, . . . ,][ p][n][)]_[ is decidable.] 

For every conditional probability formula (± _CP_ ≥ _s(α, β)_ , ± _CP_ ≤ _s(α, β)_ , and ± _CP_ ≈ _r(α, β)_ ) we can distinguish two cases 

1. the probability of _β_ is zero, in which case 

   - _CP_ ≥ _s(α, β)_ , for _s_ ∈[0 _,_ 1]Q _(ε)_ , ¬ _CP_ ≤ _s(α, β)_ , for _s_ ∈[0 _,_ 1]Q _(ε)_ \ {1}, _CP_ ≤1 _(α, β)_ , and _CP_ ≈1 _(α, β)_ hold—and can be deleted from the formula, while 

   - ¬ _CP_ ≥ _s(α, β)_ , for _s_ ∈[0 _,_ 1]Q _(ε)_ , _CP_ ≤ _s(α, β)_ , _CP_ ≈ _r(α, β)_ , for _s_ ∈[0 _,_ 1]Q _(ε)_ \ {1}, _r_ ∈[0 _,_ 1]Q \ {1} ¬ _CP_ ≤1 _(α, β)_ , and ¬ _CP_ ≈1 _(α, β)_ do not hold—and the whole conjunction is not satisfiable, 

2. the probability of _β_ is greater than zero. 

As a consequence, to prove decidability of our logic it is enough to prove decidability of satisfiability of formulas which are conjunctions of conditional probabilistic formulas of the forms: ± _CP_ ≥ _s(α, β)_ , ± _CP_ ≤ _s(α, β)_ , and ± _CP_ ≈ _r(α, β)_ , such that the probability of _β_ is greater than 0. 

In the next step, we will reduce the satisfiability problem to linear programming problem. However, in the logic we discuss here, the range of probabilities is recursive and contains nonstandard values, and there are operators of the form _CP_ ≈ _r_ that do not appear in Sect. 3.5. Thus, we should perform the reduction carefully to obtain linear systems that are suitable for establishing decidability, which, in our approach, means that Fourier–Motzkin elimination can be applied to them. The idea is to eliminate ≈ and ̸≈ signs and to try to solve linear systems in an extension of Q _(ε)_ . We will use the following abbreviations: 

- _xi_ denotes the measure of the atom _ai_ ∈ _At(A)_ , _i_ = 1 _, . . . ,_ 2 _[n]_ , 

- _ai_ |= _α_ means that the atom _ai_ appears in the complete disjunctive normal form of a classical propositional formula _α_ , 

- [�] _(α)_ denotes[�] 

_ai_ ∈ _At(A)_ : _ai_ |= _α[x][i]_[, and] 

- C[�] _(α, β)_ denotes � ~~�~~ _(α(β)_ ∧ _β)_ . 

Recall that [ _α_ ] _M_ denotes the set of all worlds of an _LPCP_ 2[0 _,_ Meas _,_ 1]Q _(ε),_ Neat _,_ ≈[-model] _[ M]_[ that sat-] isfy _α_ . Since [ _α_ ] _M_ = ∪ _ai_ ∈ _At(A)_ : _ai_ |= _α_ [ _ai_ ] _M_ , and different atoms are mutually exclusive, i.e., [ _ai_ ] _M_ ∩[ _aj_ ] _M_ = ∅ for _i_ ̸= _j_ , _CP_ ≥ _s(α, β)_ holds in _M_ iff[�] _(β)_ = 0, or[�] _(β) >_ 0 and C[�] _(α, β)_ ≥ _s_ (and similarly for _CP_ ≤ _s_ , and _CP_ ≈ _r_ ). 

Let us consider a formula _A_ of the form 

**==> picture [315 x 11] intentionally omitted <==**

6 Some Applications of Probability Logics 

170 

Then, _A_ is satisfiable iff the following system is satisfiable: 

**==> picture [290 x 121] intentionally omitted <==**

We can further simplify the above system by observing that every expression of the form C[�] _(αl, βl)_ ≈ _rl_ can be seen as 

**==> picture [269 x 45] intentionally omitted <==**

Similarly, every expression of the form C[�] _(αl, βl)_ ̸≈ _rl_ can be seen as 

**==> picture [270 x 44] intentionally omitted <==**

Thus, we will consider systems containing expressions of the forms (6.1)–(6.4) instead of C[�] _(αl, βl)_ ≈ _rl_ , and C[�] _(αl, βl)_ ̸≈ _rl_ , respectively. Let us use _S(_[−→] _x , ε)_ to denote a system of that form. Note that 

**==> picture [307 x 35] intentionally omitted <==**

**==> picture [311 x 35] intentionally omitted <==**

6.1 Nonmonotonic Reasoning and Probability Logics 

171 

**==> picture [292 x 42] intentionally omitted <==**

**==> picture [296 x 42] intentionally omitted <==**

Since we have only finitely many expressions of the forms (6.1)–(6.4) in our system, we can use a unique _n_ 0 ∈ N instead of many _nl_ ’s in expressions (6.5)– (6.8) (we can choose any _n_ 0 greater than all _nl_ ’s). In other words, if we denote by _S(_[−→] _x , ε, n_ 0 _)_ the conjunction of all the formulas that appear in (6.5)–(6.8) under the scope of existential quantifier (with _nl_ ’s replaced by _n_ 0), then 

**==> picture [313 x 11] intentionally omitted <==**

(6.9) 

Note that _n_ 0 is not determined in the (6.9). Now, we will replace _n_ 0 with another, infinite but fixed, parameter _K_ which will also have some suitable characteristics in relation to _ε_ . The role of _K_ is to help us to avoid the standard approach to the analysis of inequalities, where we have very often to discuss arguments of the form “it holds for all, large enough integers.” Since _K_ is a positive infinite integer, if an inequality holds for every _n_ ∈ N greater than some fixed finite _n_ 0, by the overspill principle it also holds for _K_ . The other direction is a consequence of the underspill principle which says that if an inequality holds for every infinite number less than _K_ , it also holds for some finite positive integer. Thus, let us consider the following set 

**==> picture [193 x 12] intentionally omitted <==**

_O_ is an internal set. If _O_ is nonempty, it contains all natural numbers greater than some fixed natural number _n_[′] . Using the overspill and underspill principles, we conclude that _O_ contains all infinite numbers from[∗] N which are less than a fixed infinite natural number _K_ , i.e., for some _n_[′] ∈ N, and _K_ ∈[∗] N \ N, [ _n_[′] _, K_ ] = { _n_ ∈[∗] N : _n_[′] ≤ _n_ ≤ _K_ } ⊂ _O_ . Then, 

**==> picture [316 x 11] intentionally omitted <==**

We can choose _K_ so that for every _k_ ∈ N, _K[k]_ · _ε_ ≈ 0. That can be explained as follows. Let us consider the internal set _O_[′] = { _n_ ∈[∗] N : _n[n] <_ ~~√~~ 1 _ε_[}][.][Obviously,] N ⊂ _O_[′] . Using the overspill principle, there is some _K_ ∈[∗] N \ N such that 

**==> picture [153 x 25] intentionally omitted <==**

6 Some Applications of Probability Logics 

172 

Thus, for every _k_ ∈ N, 

**==> picture [133 x 12] intentionally omitted <==**

Note that ≈ and ̸≈ do not appear in the system _S(_[−→] _x , K, ε)_ . Thus, we can freely multiply (in)equalities by the denominators of the expressions of the form C[�] _(α, β)_ and in that way obtain linear (in)equalities of the form 

**==> picture [111 x 15] intentionally omitted <==**

where _s_ is a rational function in _ε_ and _K_ , and _ρ_ ∈{≥ _, >,_ = _, <,_ ≤}. 

Next, we perform Fourier–Motzkin elimination, which iteratively rewrites the starting system into a new system without a variable _xi_ such that two systems are equisatisfiable. During the procedure, numerators and denominators of coefficients in (in)equalities remain polynomials in _ε_ and _K_ . When no variables are left, we have to check satisfiability of relations between numerical expressions with the parameter _ε_ and _K_ which is decidable since _K_ is chosen so that for every _k_ ∈ N, _K[k]_ · _ε_ ≈ 0. Namely, we compare two polynomials _Q_ 1 _(ε, K)_ and _Q_ 2 _(ε, K)_ in _ε_ and _K_ of the forms: _Q_ 1 _(ε, K)_ = _q_ 1 _,_ 0 _Q_ 1 _,_ 0 _(K)ε_[0] + _q_ 1 _,_ 1 _Q_ 1 _,_ 1 _(K)ε_[1] + · · · + _q_ 1 _,n_ 1 _Q_ 1 _,n_ 1 _(K)ε[n]_[1] , and _Q_ 2 _(ε, K)_ = _q_ 2 _,_ 0 _Q_ 2 _,_ 0 _(K)ε_[0] + _q_ 2 _,_ 1 _Q_ 2 _,_ 1 _(K)ε_[1] +· · ·+ _q_ 2 _,n_ 2 _Q_ 2 _,n_ 2 _(K)ε[n]_[2] , where _qi,j_ ’s are rationals, and _Qi,j(K)_ ’s are polynomials in _K_ with rational coefficients. Comparison of _Q_ 1 _(ε, K)_ and _Q_ 2 _(ε, K)_ starts by examining _q_ 1 _,_ 0 _Q_ 1 _,_ 0 _(K)_ and _q_ 2 _,_ 0 _Q_ 2 _,_ 0 _(K)_ in the standard way. If they are equal, we have to examine _q_ 1 _,_ 1 _Q_ 1 _,_ 1 _(K)_ and _q_ 2 _,_ 1 _Q_ 2 _,_ 1 _(K)_ and so on. Since _ε_ is an infinitesimal, the above examination of expressions sharing the same powers of _ε_ is done in a reverse order with respect to the standard procedure of comparison of polynomials. 

It follows that the problem of solving whether _S(_[−→] _x , K, ε)_ has a solution in[∗] R is decidable, i.e., it is decidable whether the above defined set _O_ is nonempty. As we noted above, in the case _O_ ̸= ∅, there is a nonempty [ _n_[′] _, K_ ] ⊂ _O_ . In particular, if we replace _K_ with an arbitrary finite _n_ ∈[ _n_[′] _, K_ ] in the inequalities resulting from Fourier–Motzkin elimination applied to _S(_[−→] _x , K, ε)_ , we obtain the inequalities solvable in Q _(ε)_ iff the original inequalities are solvable in[∗] R which is decidable. If _S(_[−→] _x , ε)_ is solvable, we can define an _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈-model **M** = ⟨ _W , H, μ, v_ ⟩ such that 

- _W_ = Atoms _(A)_ , 

- _H_ = P _(W )_ , 

- _μ_ is defined according to the solutions of _S(_[−→] _x , ε)_ , and 

- _v(a)(p)_ = _true_ iff _p_ (and not ¬ _p_ ) appears in the conjunction which constitutes the atom _a_ . 

Obviously, **M** |= _A_ . However, even if _S(_[−→] _x , ε)_ has a solution, some of _xi_ ’s might be 0. It means that **M** does not satisfy the neatness condition, i.e., that some nonempty sets of worlds (represented by the corresponding atoms that hold in those worlds) have the zero probabilities. In that case, we can simply remove those worlds and denote 

6.1 Nonmonotonic Reasoning and Probability Logics 

173 

the obtained model by **M**[′] . It is easy to see that for every formula _A_ , **M** |= _A_ iff **M**[′] |= _A_ . Thus, we have 

**==> picture [333 x 15] intentionally omitted <==**

_Example 6.4_ Let us consider the formula _A_ = _C_ ∧ _((D_ ∨ _B)_ → _(D_ ∧ _B))_ , where _B_ , _C_ and _D_ denote _CP_ ≈0 _(q,_ ⊤ _)_ , _CP_ ≈1 _(_ ¬ _p_ ∧¬ _q,_ ¬ _q)_ and _CP_ ≈0 _._ 4 _(p_ ∧ _q, q)_ , respectively. The set of atoms, Atoms _(A)_ , contains _a_ 1 = _p_ ∧ _q_ , _a_ 2 = _p_ ∧¬ _q_ , _a_ 3 = ¬ _p_ ∧ _q_ and _a_ 4 = ¬ _p_ ∧¬ _q_ . Let _xi_ denote the measure of atom _ai_ . The formula _A_ is equivalent to _(B_ ∧ _C_ ∧ _D)_ ∨ _(_ ¬ _B_ ∧ _C_ ∧¬ _D)_ . We start with the first conjunct _B_ ∧ _C_ ∧ _D_ . According to the above procedure suppose that the measures of _q_ and ¬ _q_ are greater than zero, i.e., that _x_ 1 + _x_ 3 _>_ 0, and _x_ 2 + _x_ 4 _>_ 0. _B_ ∧ _C_ ∧ _D_ is satisfiable iff the same holds for the following system: 

**==> picture [173 x 57] intentionally omitted <==**

which is equivalent to 

**==> picture [205 x 58] intentionally omitted <==**

for some _n_ 1, _n_ 2, _n_ 3 ∈ N. If we replace _n_ 1, _n_ 2, _n_ 3 by their maximum denoted by _n_ , we obtain an equivalent system. Since ≈ does not appear in the last system, Fourier– Motzkin elimination can be performed in the standard way. The procedure finishes with the true condition 

**==> picture [48 x 22] intentionally omitted <==**

**==> picture [9 x 7] intentionally omitted <==**

## _**6.1.3 Approximate Defaults and LPCP**_ **2[[][0]** _**[,]**_ **[1][]]**[Q] _**[(ε)][,]**_ **[≈]** 

Now we turn to the issue of combining default knowledge and probabilistic knowledge. We are interested in probabilistic approximations of defaults of the form _α_ |∼ _nβ_ , where the corresponding conditional probability is not approximately 1, but at least 1 − _n_[1][[][8][]. We are interested in the following question: if we use both rational rela-] tion |∼ and |∼ _n_ in one of the nonmonotonic rules, does the strength of a premise 

6 Some Applications of Probability Logics 

174 

(the number _n_ ) transfer to the conclusion? Consider the following example, which is essentially a modification of examples from [23]. 

_Example 6.5_ Suppose that the statistical knowledge “more than 95 % of birds fly” is available, and that we accept the default rule “generally, birds have wings.” (The formercanbeexpressedinourterminologywith _b_ |∼20 _f_ ,whilethelaterisexpressible by default rule _b_ |∼ _w_ , usually interpreted as “conditional probability of _w_ knowing _b_ is approximately 1.”) 

What can we say about the birds with the wings? Intuitively, the conclusion that they fly with the probability greater than 95 % is quite acceptable. On the other hand, the best we can calculate is that the probability is either greater than or infinitely close to 95 %. ■ 

We overcome the above difficulty by slightly changing the notion of |∼ _n_ . 

**Theorem 6.3** _Let_ |∼ _be a rational relation, and let μ be a corresponding neat nonstandard probability measure. If the binary relations_ |∼ _n are defined by α_ |∼ _nβ iff μ(β_ | _α) >_ 1 − _n_[1] _[or][ μ(β]_[|] _[α)]_[ ≈][1][ −] _n_[1] _[, then the following rules hold:]_ 

**==> picture [229 x 79] intentionally omitted <==**

_Proof_ As an illustration, we will prove _ORn_[≈][. Let us suppose] _[ μ(γ]_[ |] _[α)]_[=][1][ −] _[ε]_[1][and] _μ(γ_ | _β) >_ 1− _n_[1][−] _[ε]_[2][ (] _[ε]_[1] _[, ε]_[2][≈][0] _[)]_[. As in the proof of] _[ OR][n]_[, we can obtain] _[ μ(γ]_[ |] _[α]_[∨] _[β)]_[ ≥] 1 − _[μ(][α]_[0][∨] _[β]_[0] _[)]_[and] _[ β]_[0][ is] _[ β]_[ ∧¬] _[γ]_[ . From] _[ μ(α]_[0] _[)]_[ ≤] _[ε]_[1] _[μ(α]_[ ∨] _[β)]_[ and] _μ(α_ ∨ _β)_[, where] _[ α]_[0][ is] _[ α]_[ ∧¬] _[γ] μ(β_ 0 _) < (ε_ 2 + _n_[1] _[)μ(α]_[ ∨] _[β)]_[ we conclude] _[ μ(α]_[0][ ∨] _[β]_[0] _[)]_[ ≤] _[(ε]_[1][ +] _[ε]_[2][ +] _n_[1] _[)μ(α]_[ ∨] _[β)]_[. Thus,] _μ(γ_ | _α_ ∨ _β)_ ≥ 1 − _n_[1][−] _[ε]_[1][ +] _[ ε]_[2][≈][1][ −] _n_[1][.] ■ 

The above statement is in spirit of [23, Theorem 5.1] where some rules with similar combinations of default knowledge and probabilistic knowledge are presented. The _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈-logic is a suitable syntactic framework for modeling default reasoning. For example, the above rule _ORn_[≈][can be written as] 

**==> picture [209 x 28] intentionally omitted <==**

Section 5.7.1 provides a complete axiomatization of the logic _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈, so that(the _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈-translations)ofalltherulesfromTheorem 6.3 aretheoremsof _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈. Obviously, if a formula (representing the _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈-translation of defaults and/or approximate defaults) is not an _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈-theorem, then it is not a consequence of (the _LPCP_ 2[0 _,_ 1]Q _(ε),_ ≈-translations) of the above rules. 

175 

6.2 Logic for Reasoning About Evidence 

## **6.2 Logic for Reasoning About Evidence** 

## _**6.2.1 Evidence**_ 

As a noun, evidence can be defined as something that proves or disproves certain claims—hypotheses. In the philosophy of science the notion of evidence is one of the main concepts in confirmation theory and evidence theory. Let us first consider the introductory example from [15]. 

_Example 6.6_ Suppose that a box with fair and double-headed coins is given and that one coin is randomly chosen from that box. After finitely many (say 10) tosses of the coin and the observations of the outcomes of each toss, what can we say about the likelihood of the hypothesis that the coin is double-headed without the prior knowledge of the exact number of fair coins and the exact number of the doubleheaded coins in the box? 

If the coin lands tails in at least one toss, then the hypothesis that the coin is double-headed is obviously false. On the other hand, if the coin lands heads in all tosses, than we can say that our experiment favors the mentioned hypothesis (the coin is double-headed). In this particular case, the amount of evidence increases with the increment of the number of tosses in the experiment. 

Of course, the relative frequencies of double-headed and fair coins in the box are sufficient for the computation of the probability of hypotheses after experiment. However, the prior probabilities are usually unknown, so we cannot compute posterior probabilities. Still, experiments do provide some evidence in favor of one or several possible hypotheses. ■ 

Intuitively, the probability of a hypothesis depends on 

- the prior probabilities of the hypothesis (i.e., the proportion of double-headed coins in the box); 

- to what extent the observations support the hypothesis. 

The second item is formalized by the weight of evidence—the function which assigns a number from the unit interval to every observation and hypothesis. Let us give a short overview of how evidence is modeled and formalized in the case of one or more observations. 

Let _H_ = { _h_ 1 _, . . . , hm_ } be the set that represents mutually exclusive and exhaustive hypotheses and _O_ = { _o_ 1 _, . . . , on_ } be the set of possible observations. 

For the hypothesis _hi_ , let _μi_ be a likelihood function on _O_ , i.e., the function which 

- _μi_ : _O_ −→[0 _,_ 1]; 

- _μi(o_ 1 _)_ + · · · + _μi(on)_ = 1. 

We assume that for every observation _o_ ∈ _O_ there is _i_ ∈{1 _, . . . , m_ } such that _μi(o) >_ 0. An evidence space is a tuple E = ⟨ _H, O, μ_ 1 _, . . . , μm_ ⟩. For an evidence space E, we define a weight function _w_ E by the following conditions: 

176 

6 Some Applications of Probability Logics 

**==> picture [122 x 24] intentionally omitted <==**

Intuitively, _w_ E _(o, h)_ is the likelihood that the hypothesis _h_ holds, if _o_ is observed. Specially, _w_ E _(o, h)_ = 0 means that _h_ is certainly false if _o_ is observed, while _w_ E _(o, h)_ = 1 means that _o_ fully confirms _h_ . 

Similarly as in the case of probability measures, we need a list of properties that will fully capture the notion of a weight function. In addition, those properties should be stated in such a way that will enable purely syntactical reformulation. 

Reference [15] provides one such characterization of weight functions 

**Theorem 6.4** _Let H_ = { _h_ 1 _, . . . , hm_ } _and O_ = { _o_ 1 _, . . . , on_ } _, and let f be a realvalued function, f_ : _O_ × _H_ −→[0 _,_ 1] _. Then there exists an evidence space_ 

**==> picture [99 x 9] intentionally omitted <==**

_such that f_ = _w_ E _iff f satisfies the following properties:_ 

_1. f (oi, h_ 1 _)_ + · · · + _f (oi, hm)_ = 1 _, for every i_ ∈{1 _, . . . , n_ } _._ 

_2. There exist x_ 1 _, . . . , xn >_ 0 _such that, for all j_ ∈{1 _, . . . , m_ } _, x_ 1 _f (o_ 1 _, hj)_ + · · · + _xnf (on, hj)_ = 1 _._ ■ 

Moreover, if 1 _._ and 2 _._ are satisfied, then the likelihood functions _μi_ , _i_ ∈{1 _, . . . , m_ } are defined by 

**==> picture [76 x 25] intentionally omitted <==**

A weight function can be seen as a qualitative assessment of the evidence in favor of one of the hypotheses. As we have mentioned earlier, we cannot determine the probability of the hypotheses after an observation without knowing the prior probabilities. On the other hand, if we know the prior probabilities, then we can use the Dempster’s rule of combination to calculate the posterior probabilities. 

Dempster’s rule of combination combines probability distributions _ν_ 1 and _ν_ 2 on _G_ in the following way: for every measurable _G_ ⊆ _G_ 

**==> picture [141 x 26] intentionally omitted <==**

Let _μ_ be a probability measure on the set _For(H)_ of propositional formulas over _H_ = { _h_ 1 _, . . . , hm_ } , which satisfies 

**==> picture [107 x 9] intentionally omitted <==**

Since hypotheses are mutually exclusive, _μ_ should satisfy _μ(hi_ ∧ _hj)_ = 0, for _i_ ̸= _j_ . Then _μ(h_ 1 ∨ _. . ._ ∨ _hm)_ = _μ(h_ 1 _)_ + · · · + _μ(hm)_ , so the fact that hypotheses are exhaustive may be expressed by the equality _μ(h_ 1 _)_ + · · · + _μ(hm)_ = 1. 

6.2 Logic for Reasoning About Evidence 

177 

Note that for any _φ_ ∈ _For(H)_ , there exists _φ_[′] ∈ _For(H)_ of the form[�] _i_ ∈ _I[h][i]_[, for] some _I_ ⊆{1 _, . . . , m_ }, such that _μ(φ)_ = _μ(φ_[′] _)_ . 

Indeed, it is obvious if _φ_ ∈ _H_ ; suppose that _μ(φ_ 1 _)_ = _μ(φ_ 1[′] _[)]_[ and] _[ μ(φ]_[2] _[)]_[ =] _[ μ(φ]_ 2[′] _[)]_[,] where _φ_ 1[′][is of the form][ �] _i_ ∈ _I_ 1 _[h][i]_[and] _[ φ]_ 2[′][is of the form][ �] _i_ ∈ _I_ 2 _[h][i]_[.] 

Then, _μ(φ_ 1 ∧ _φ_ 2 _)_ = _μ((φ_ 1 ∧ _φ_ 2 _)_[′] _)_ and _μ(_ ¬ _φ_ 1 _)_ = _μ((_ ¬ _φ_ 1 _)_[′] _)_ for _(φ_ 1 ∧ _φ_ 2 _)_[′] = 

� _i_ ∈ _I_ 1∩ _I_ 2 _[h][i]_[and] _[ (]_[¬] _[φ]_[1] _[)]_[′][=][ �] _i_ ∈{1 _,...,m_ }\ _I_ 1 _[h][i]_[.] 

Since for each observation _o_ for which _μ_ 1 _(o)_ + · · · + _μm(o) >_ 0, _w_ E _(o, h_ 1 _)_ + 

· · ·+ _w_ E _(o, hm)_ = 1 holds, there is a unique probability measure on _For(H)_ which is an extension of _w_ E _(o,_ · _)_ , such that hypotheses are mutually exclusive. Hence, we will also denote that measure with _w_ E _(o,_ · _)_ . Informally, we may assume that elements of _For(H)_ are subsets of _H_ . 

If we let _μ_ be a prior probability on hypotheses, then we can calculate the probability of hypotheses after observing _o_ in the following way: 

**==> picture [79 x 10] intentionally omitted <==**

If E = ⟨ _H, O, μ_ 1 _, . . . , μm_ ⟩ is an evidence space, we define 

**==> picture [107 x 11] intentionally omitted <==**

as follows: 

**==> picture [153 x 11] intentionally omitted <==**

**==> picture [139 x 11] intentionally omitted <==**

**==> picture [150 x 13] intentionally omitted <==**

The sequence ⟨ _o_[1] _, . . . , o[k]_ ⟩ can be seen as a conjunction of its members, so the previous formula implicitly reflects independence of observations _o_[1] _, . . . , o[k]_ . It is shown in [15] that 

**==> picture [202 x 12] intentionally omitted <==**

Informally, _w_ E[∗] _(_ ⟨ _o_[1] _, . . . , o[k]_ ⟩ _, h)_ is the weight that hypothesis _h_ is true, after observing _o_[1] _. . . , o[k]_ . We will also use the following equality in an axiomatization of our temporal logic: 

**==> picture [307 x 22] intentionally omitted <==**

If the prior probability _μ_ on the set of hypotheses _H_ is known, then we can calculate the probability of hypotheses after observing ⟨ _o_[1] _, . . . , o[k]_ ⟩ in the following way: 

**==> picture [147 x 13] intentionally omitted <==**

6 Some Applications of Probability Logics 

178 

As an illustration, we will slightly modify Example 2.5 from [15] 

_Example 6.7_ Similarly as before, one coin is taken from the box that contains fair and double-headed coins. The coin is tossed 10 times. Each toss of the coin yields a different observation. The set of all possible outcomes (observations) is _O_ = { _h, t_ }, where _h_ stands for “the coin lands heads,” while _t_ stands for “the coin lands tails." The set of hypotheses is _H_ = { _f , d_ }, where _f_ stands for “the coin is fair,” while _d_ stands for “the coin is double-headed.” In order to complete our evidence space, we need to define the likelihood functions _μf_ and _μd_ 

- _μf (h)_ = _μf (t)_ = 0 _._ 5; 

- _μd(h)_ = 1, _μd(t)_ = 0. 

Using likelihood functions _μf_ and _μd_ we can easily compute the values of _μ_[∗] _f[(]_[⟨] _[o]_[1] _[,] . . . , o[k]_ ⟩ _) μ_[∗] _d[(]_[⟨] _[o]_[1] _[, . . . ,][ o][k]_[⟩] _[)]_[ for any sequence of observations][ ⟨] _[o]_[1] _[, . . . ,][ o][k]_[⟩][, where 1][ ⩽] _k_ ⩽ 10. For instance, let us consider the sequences 

**==> picture [263 x 9] intentionally omitted <==**

The corresponding _μ_[∗] -values are 

- _μ_[∗] _f[(][a][)]_[ =] _[ μ]_[∗] _f[(][b][)]_[ =][ 2][−][10][;] 

- • _μ_[∗] _d[(][a][)]_[ =][ 0,] _[ μ]_[∗] _d[(][b][)]_[ =][ 1.] 

From the _μ_[∗] -values we can calculate the respective values of evidence weights as follows: 

**==> picture [333 x 34] intentionally omitted <==**

## _**6.2.2 Axiomatizing Evidence**_ 

Now we introduce a temporal logic that can deal with sequences of observations made over the time. Let _H_ = { _h_ 1 _, . . . , hm_ }, _O_ = { _o_ 1 _, . . . , on_ } and _C_ = { _c_ 1 _, . . . , cn_ }. The elements of _H_ will be called hypotheses and the elements of _O_ will be called observations observations. The elements of _C_ are constants occurring in the representation of the likelihood function. Let _For(H)_ be the set of propositional formulas over _H_ . 

We define the set _Term_ of all probabilistic terms recursively as follows: 

- _Term(_ 0 _)_ = { _P(α)_ | _α_ ∈ _For(H)_ } ∪{ _w(o, h)_ | _o_ ∈ _O, h_ ∈ _H_ } ∪ _C_ ∪{0 _,_ 1}. 

- _Term(n_ + 1 _)_ = _Term(n)_ ∪{ _(_ f + g _), (_ f · g _), (_ −f _)_ | f _,_ g ∈ _Term(n)_ }. 

- ∞ 

- • _Term_ = � _Term(n)_ . _n_ =0 

6.2 Logic for Reasoning About Evidence 

179 

The set _For_ of formulas is defined recursively as the smallest set that contains expressions of the form f ⩾ 0, f ∈ _Term_ (basic probability formulas), observations and hypotheses, and is closed under Boolean connectives and the temporal operators ⃝ and U. An example of the formula is 

**==> picture [224 x 10] intentionally omitted <==**

which can be read as “if _o_ is observed, the weight of evidence of _o_ for _h_ is at least _r_ and if the probability of _h_ is always positive, then, sometimes in the future, probability of _h_ will be at least _s_ , if _o_ is observed.” 

We define a model **M** as an infinite sequence ⟨ **M** 0 _,_ **M** 1 _,_ **M** 2 _, . . ._ ⟩ such that 

**==> picture [173 x 12] intentionally omitted <==**

for all _k_ ⩾ 1 and **M** 0 = ⟨E[∗] _, μ, h, d_ 1 _, . . . , dn_ ⟩. Notice that _E_[∗] , _μ_ , _d_ 1 _, . . . , dn_ are the same in all **M** _k_ ’s and that with the increment of _k_ we just add one new observation. 

For a model **M** = ⟨ **M** 0 _,_ **M** 1 _,_ **M** 2 _, . . ._ ⟩ we define the satisfiability relation |= recursively 

- **M** _k_ |= _h_[′] if _h_[′] = _h_ . 

- **M** _k_ |= _o_[′] if _o_[′] = _o[k]_ . 

- **M** _k_ |= f ⩾ 0 if f **[M]** _[k]_ ⩾ 0, where f **[M]** _[k]_ is recursively defined in the following way: 

- 0 **[M]** _[k]_ = 0, 1 **[M]** _[k]_ = 1, _ci_ **[M]** _[k]_ = _di_ . 

- – _P(φ)_ **[M]** _[k]_ = _μ_ ⊕ _w_ E[∗] _(_ ⟨ _o_[1] _, . . . , o[k]_ ⟩ _,_ · _)(φ)_ , _φ_ ∈ _For(H)_ . 

– _w(_ ⟨ _o[i]_[1] _, . . . , o[i][k]_ ⟩ _, h_[′] _)_ **[M]** _[k]_ = _w_ E[∗] _(_ ⟨ _o[i]_[1] _, . . . , o[i][k]_ ⟩ _, h_[′] _)_ . 

- _(_ f + g _)_ **[M]** _[k]_ = f **[M]** _[k]_ + g **[M]** _[k]_ . 

- _(_ f · g _)_ **[M]** _[k]_ = f **[M]** _[k]_ · g **[M]** _[k]_ . 

- – _(_ −f _)_ **[M]** _[k]_ = − _(_ f **[M]** _[k] )_ . 

- the conditions for Boolean operators and temporal operators are as usual (see Sect. 4.7). 

Axiomatization of the logic extends the axiomatization of polynomial weight formulas from [27] (see also Sect. 5.8) with the temporal axioms 8–11 and inference rules 2 and 3 from _AxLPP_ 1LTL (Sect. 4.7) and the following axioms: 

Te1 _φ_ ↔⃝ _φ_ , _φ_ ∈ _For(H)_ . 

Te2 f ⩾ 0 ↔⃝ _(_ f ⩾ 0 _)_ , if _f_ does not contain an occurrence of _P_ . 

Ev1 _w(o, h)_ ⩾ 0, _o_ ∈ _O_ , _h_ ∈ _H_ . 

Ev2 _w(o, h_ 1 _)_ + · · · + _w(o, hm)_ = 1, _o_ ∈ _O_ . 

Ev3 ⃝ _(P(h)_ ⩾ _r)_ → _P(h)w(o, h)_ ⩾ _r(P(h_ 1 _)w(o, h_ 1 _)_ + · · · + _P(hm)w(o, hm))_ , _o_ ∈ _O_ , _h_ ∈ _H_ , _r_ ∈[0 _,_ 1] ∩ Q. 

Ev4 _c_ 1 _>_ 0∧ _. . ._ ∧ _cn >_ 0∧ _c_ 1 _w(o_ 1 _, h_ 1 _)_ +· · ·+ _cnw(on, h_ 1 _)_ = 1∧ _. . ._ ∧ _c_ 1 _w(o_ 1 _, hm)_ + · · · + _cnw(on, hm)_ = 1. Ev5 _w(o_[1] _, h)_ · · · _w(o[k] , h)_ = _w(_ ⟨ _o_[1] _, . . . , o[k]_ ⟩ _, h)(w(o_[1] _, h_ 1 _)_ · · · _w(o[k] , h_ 1 _)_ + · · · + _w(o_[1] _, hm)_ · · · _w(o[k] , hm))_ . 

6 Some Applications of Probability Logics 

180 

Axioms Ev2 and Ev4 are counterparts of the items 1 and 2 of Theorem 6.4 respectively. In particular, Axiom Ev4 eliminates quantifiers in Axiom E4 of [15], which is an important part of the solution of the axiomatization problem posed in the same paper. Axiom Ev3 is a reformulation of Dempster’s rule of combination in temporal settings: it gives the connection between probabilities in the current state (time instance) and its immediate future. Axiom Ev5 is formal representation of 

**==> picture [307 x 22] intentionally omitted <==**

All the proof theoretical notions are the same as for the _LPP_ 1[LTL] -logic. Combining the techniques from the Sects. 4.7 and 5.8, we can prove that this axiomatization is strongly complete for the presented class of models. 

## **6.3 Formalization of Human Thinking Processes in** _**L**_ Q _**p**_ 

A mathematical model of the process of human thinking based on the dynamical systems over a field of _p_ -adic numbers was presented in [1, 18, 19]. Here we briefly describe only the key parts of this model and for details we refer to the cited literature. Then we show how this process of thinking can be formalized in a version of the logic _L_ Q _p_ where the appropriate measure _μ_ can be seen as a coding function that associates a _p_ -adic number to each peace of information. 

The process of human thinking can be seen as a nonlinear function _xn_ +1 = _f (xn)_ , _xn_ ∈ _XI_ where _XI_ is a space of information. In the biological model the space of information is defined as follows. Elementary units for processing information are neurons. All neurons have the same number of possible states (levels), say _m_ . Each information _I_ is represented by chains of neurons, _N_ = _(n_ 0 _, n_ 1 _. . . nN )_ , so every such chain of neurons must be found in some of the _m[N]_ different _I_ -states _x_ = _(α_ 0 _, α_ 1 _. . . αN ), αi_ ∈{0 _,_ 1 _, . . . , m_ − 1}. Then, the space of information _XI_ is exactly the set of all possible _I_ -states. Neurons have a hierarchy structure: the most important is the neuron _n_ 0, the neuron _n_ 1 is less important then _n_ 0, but it is more important then _n_ 2 _, n_ 3 _. . . nN_ , and so on. Thus, because of this hierarchy, if _nj_ ignites, that can cause ignition of the neurons _nj_ +1 _, nj_ +2 _. . . nN_ . 

More formally, if _nj_ is in the highest state, _αj_ = _m_ − 1, then ignition of this neuron causes that _αj_ = 0, and _nj_ +1 exceeds to higher level, _αj_ +1 := _αj_ +1 + 1. Note that the same holds when we increase by 1 any digit in _p_ -adic representation of some number (when _m_ is actually some prime number). This model assumes a finite number of neurons but in order to apply tools developed for _p_ -adic analysis to examine the proposed model, it is useful to consider an ideal - infinite states: _x_ = _(α_ 0 _, α_ 1 _, . . . , αN . . .), αi_ = 0 _,_ 1 _, . . . , m_ − 1. 

Note that in this model two pieces of information are close if they have a sufficiently long common prefix. The _p_ -adic distance _d(x, y)_ = | _x_ − _y_ | _p_ allows us to 

6.3 Formalization of Human Thinking Processes in _L_ Q _p_ 

181 

measure nearness of information in this way. Therefore the set of _p_ -adic integers ZQ _p_ is suitable to be chosen as the space of information, i.e., _XI_ = ZQ _p_ . We consider dynamical system _f_ : ZQ _p_ → ZQ _p_ where _f_ is analytic function. If _f (x_ 0 _)_ = _x_ 0 then _x_ 0 is a _fixed point_ of the function _f_ , i.e., fixed point of the dynamical system. 

A fixed point _x_ 0 of the function _f_ is called attractor if there is a neighborhood _V (x_ 0 _)_ such that for every _y_ ∈ _V (x_ 0 _)_ , lim _n_ →∞ _f[n] (y)_ = _x_ 0. For an attractor _x_ 0, we define a _basin of attraction A(x_ 0 _)_ = { _y_ ∈ ZQ _p_ : _f[n] (y)_ → _x_ 0 _, n_ →∞}. The clopen ball _B_ [ _a, p_[1] _[n]_[]][,] _[ n]_[ ∈][Z][ is called Siegel disk, if each sphere] _[ S][(][a][,] p_[1] _[l][)]_[,] _[ l]_[≥] _[n]_ is invariant sphere of _f_ . 

There are several results concerning dynamical functions of the forms _fc(x)_ = _x_[2] + _c_ , _c_ ∈ ZQ _p_ and _fn(x)_ = _x[n]_ , _n_ ∈ N, see for instance [1, 18, 19]. Here we give one of these results needed for the later discussion. 

**Theorem 6.5** _The dynamical system fn(x)_ = _x[n] has m_ = _n_ − 1 _fixed points aj, j_ = 1 _. . . m on the sphere S_ [0 _,_ 1] _. All fixed points aj_ ̸= 1 _belong to sphere S_ [1 _,_ 1] _and_ 

_1. If GCD(n, p)_ = 1 _then all these points are centers of Siegel disks._ 

_2. If GCD(n, p)_ ̸= 1 _then all these points are attractors and A(aj)_ = _B_ [ _aj,_[1] _p_[]] ■ 

The proposed model uses the idea that thinking is carried out on two levels: conscious and subconscious. The conscious formulates problems and then sends them to subconscious, i.e., conscious sends an initial information _x_ 0 and a function _f_ - the regime of work to subconscious. Subconscious works with the obtained data, i.e., starting with _x_ 0, and using _f_ generates the set of attractors, which conscious sees as possible solutions. Below we present an example similar to examples from [18] which illustrates thinking in Q2 with the function _f (x)_ = _x_[2] . 

_Example 6.8_ A tourists must decide which of the given _n_ countries she will visit based on the given conditions: each of these country has one of the labels-0 if tourist cannot go to that country and 1 if she can. The set of countries is ordered by their importance _B_ 0 _, B_ 1 _. . . Bn_ −1, where _B_ 0 is the country where she would most wish to go, _B_ 1 is less desirable than _B_ 0 etc. Her state of mind about countries can be described by a number _x_ = _α_ 0 + _α_ 1 · 2 + · · · _αn_ −1 · 2 _[n]_[−][1] , where _αj_ is the label of _Bj_ . 

The tourist makes a decision which country she will visit, using some initial state of mind _x_ 0. First, we consider the situation when her subconscious is described by the dynamical system _f (x)_ = _x_[2] 

- (a) If _x_ 0 ∈ _B_ [0 _,_ 2[1][]][,][i.e.,] _[α]_[0][=][0,][then,][according][to][the][previous][theorem,][the] sequence _x_ 0 _, x_ 1 _, x_ 2 … converges to the attractor _a_ 0 = 0 + 0 · 2 + · · · + 0 · 2 _[m]_[−][1] , which can be interpreted as that if she can not go her favorite country, she would decide not to go anywhere. 

- (b) If _x_ 0 ∈ _S_ [0 _,_ 1] = _B_ [1 _,_ 2[1][]][, i.e.,] _[ α]_[0][=][ 1, then the sequence] _[ x]_[0] _[,][ x]_[1] _[,][ x]_[2][ …][converges] to the attractor _a_ 1 = 1 + 0 · 2 + · · · + 0 · 2 _[n]_[−][1] . Therefore, if she can go to _B_ 0, she reject all other possibilities. ■ 

6 Some Applications of Probability Logics 

182 

In this model, each piece of information corresponds to a _p_ -adic number. From the logical point of view each piece of information is a proposition, and we want to represent it by a classical propositional formula. Then we have to define a coding function (or functions) which associates a _p_ -adic number to that formula(information). It turns out that the logic _L_ Q _p_ is suitable for formalization of this coding function because axiomatic system _AXL_ Q _p_ “obligates” this function to behave according to the topology of space ZQ _p_ . 

There are some changes that we need to make in order to adapt the logic for this new task. Thus, in this section we propose a new logic, denoted _L_ Z _[thinking]_ Q _p_ , for reasoning about arbitrary coding _p_ -adic function _μ_ . The only two differences between this logic and _L_ Q _p_ are 

- the additivity condition (Axiom 3) is withdrawn, since the corresponding feature is not required for coding functions, and 

- the range of coding functions is ZQ _p_ = _B_ [0 _,_ 1], and not _B_ [0 _, p[M]_ ] ⊂ Q _p_ as above. 

Special properties (if any) of coding functions could be described using particular theories in the logic. We illustrate our approach by describing a theory which formalizes Example 6.8. 

The language of the logic _L_ Z _[thinking]_ Q _p_ is the same as the language of the logic _LQp_ , except that for the operators _Kr,ρ_ it must be _r_ ∈ Q0 = { _r_ ∈ Q : | _r_ | _p_ ≤ 1}, _ρ_ ∈ _R_ 0 = { _p_[−] _[n]_ : _n_ ∈ N} ∪{0}. Using these operators we define the set of _cognitive formulas Forcgn_ in the same way as we construct _L_ Q _p_ -formulas. The fundamental difference between theses logics lies in the meaning of the formulas _Kr,ρα_ . In the new formalism _Kr,ρα_ means that the code of _α_ belongs to the _p_ -adic ball with the center _r_ and the radius _ρ_ . 

Finally, we use logic _L_ Z _[thinking]_ Q _p_ to formalize Example 6.8. Let the proposition _αi_ represent that the tourist will go to the country _Bi_ and let _α_ = _α_ 0 ∨ _α_ 1 ∨ _. . ._ ∨ _αm_ −1. In this example the coding function satisfies _μ(_ [ _α_ ] _)_ = _μ(_ [ _α_ 0] _)_ + _μ(_ [ _α_ 1] _)_ · 2 + · · · _μ(_ [ _αm_ −1] _)_ · 2 _[m]_[−][1] . As in the original example, we suppose that the code of _α_ 0 is given, and that the code of _α_ should be obtained as a deductive consequence of the corresponding _L_ Z _[thinking]_ Q _p_ -theory. First, we consider the case _f (x)_ = _x_[2] . Let 

• _T_ 1 = { _Kx_ 0 _,_ 21 _[α]_[⇔] _[K][x]_[0] _[,]_[0] _[α]_[0][}] 1 1 • _T_ 2 = { _Kx_ 02 _[n][,]_ 2 _[n]_[+][1] _[α]_[⇒] _[K] x_ 0[2] _[n]_[+][1] _,_ 2 _[n]_[+][2] _[α]_[|] _[n]_[ ∈][N][}] 

• _T_ = _T_ 1 ∪ _T_ 2 

Since _μ(_ [ _α_ ] _)_ = _μ(_ [ _α_ 0] _)_ + _μ(_ [ _α_ 1] _)_ · 2 + · · · _μ(_ [ _αm_ −1] _)_ · 2 _[m]_[−][1] , the theory _T_ 1 provides that the code of _α_ belongs to the _p_ -adic ball with the center _x_ 0 and the radius 2[1][, where] _[ x]_[0][=] _[ μ(]_[[] _[α]_[0][]] _[)]_[. The theory] _[ T]_[2][ asserts that thinking process consists of] iterative applications of the function _x_[2] on the code of _α_ . Precisely, _T_ 2 says: if after the _n_ -th iteration we know that _μ(_ [ _α_ ] _)_ belongs to the ball with the center _(μ(_ [ _α_ 0] _))_[2] _[n]_ and the radius 2 _[n]_ 1[+][1][, then we conclude that after the next iteration,] _[ μ(]_[[] _[α]_[]] _[)]_[ belongs to] the ball with the center _(μ(_ [ _α_ 0] _))_[2] _[n]_[+][1] and the radius 2 _[n]_ 1[+][2][.][Furthermore,] _[K]_[1] _[,]_[0] _[α]_[0][and] _K_ 0 _,_ 0 _α_ 0 mean that the tourist can (cannot) go to her favorite country. 

Now, if she can go to her favorite country, we have 

183 

- 6.3 Formalization of Human Thinking Processes in _L_ Q _p_ 

- _T , K_ 1 _,_ 0 _α_ 0 ⊢ _K_ 1 _,_ 21 _[α]_[;][i.e.][if] _[μ(]_[[] _[α]_[0][]] _[)]_[=][1,][then][according][to] _[T]_[1][,] _[μ(]_[[] _[α]_[]] _[)]_[belongs][to] the ball with the center 1 and the radius[1] 2[.] 

Then using _T_ 2 we obtain 

- _T , K_ 1 _,_ 0 _α_ 0 ⊢ _K_ 1 _,_ 21 ~~_[n]_~~ _[α]_[for every] _[ n]_[∈][N][; i.e., for every] _[ n]_[∈][N][,] _[ μ(]_[[] _[α]_[]] _[)]_[ belongs to the] ball with the center 1 and the radius 2[1] _[n]_[,] 

and therefore, according to Rule 5 

- _T , K_ 1 _,_ 0 _α_ 0 ⊢ _K_ 1 _,_ 0 _α_ . 

- Thus, _μ(_ [ _α_ ] _)_ = 1 + 0 · 2 + · · · + 0 · 2 _[m]_[−][1] , that is, she will go only to the country _B_ 0. In the same way we obtain 

- _T , K_ 0 _,_ 0 _α_ 0 ⊢ _K_ 0 _,_ 0 _α_ , 

- i.e., if she cannot go to _B_ 0, she will go nowhere. 

## **6.4 Other Applications** 

It is shown in [2] that the standard probabilistic semantics for System P is given by so-called big-stepped probabilities, i.e., the neat probability measures that satisfy the conditions 

- [�] _at_[′] ∈Atoms _,μ(at_[′] _)<μ(at)[μ(][at]_[′] _[) < μ(][at][)]_[, for all] _[ at]_[∈][Atoms, and] 

- _μ(at)_ = _μ(at_[′] _)_ iff ⊢ _at_ ↔ _at_[′] , for all _at, at_[′] ∈ Atoms, 

where Atoms = Atoms _(_ { _p_ 1 _, p_ 2 _, . . . , pn_ } _)_ is the set of atoms. Then we can interpret a default rule of the form _α_ |∼ _β_ as _μ(β_ | _α) > μ(_ ¬ _β_ | _α)._ In [5] we showed that we can express this condition using the language of _LPP_ 2 _,_ ⪯, and that we can extend the axiomatization of _LPP_ 2 _,_ ⪯ in order to characterize big-stepped probabilities. 

In [9] we provided probabilistic representations for three specific classes of preferential relations, obtained by adding to P one of the following rules: Determinacy preservation [24] 

**==> picture [115 x 24] intentionally omitted <==**

Fragmented disjunction and conditional excluding middle [4] 

**==> picture [207 x 24] intentionally omitted <==**

Each of those rules imply Rational monotonicity [4]. For the three classes of relations wehaveidentifiedthecorrespondingsubclassesofnonstandardfinitelyadditiveprobability measures that induces them, and proved the corresponding characterization theorems. 

A few years ago a new formalism was introduced to represent spatiotemporal information in the presence of uncertainty [14, 26]. In [10], several probabilistic 

6 Some Applications of Probability Logics 

184 

logics are developed for modeling such information. An atomic formula of the logics is of the form _loc(id, r, t)_ [ _ℓ, u_ ] and has the meaning that a particular object _id_ is in a particular region _r_ at a particular time _t_ with a probability that is in the probability interval [ _ℓ, u_ ]. For all the logics, sound and strongly complete axiomatizations are presented, and decidability issues are discussed. 

The paper [6] presents an application of probability logic in the field of abstract argumentation, nowadays a vivid field within artificial intelligence. Several enrichments of the standard Dung’s argumentation frameworks [11] have been proposed in order to model scenarios where probabilities have to be expressed [16, 22]. In [6], the semantics from [22] are characterized in terms of probability logic (similar to _LPP_ 2). This not only provides a uniform logical formalization but also might pave the way for future implementations. 

## **References** 

1. Albeverio, S., Khrennikov, A., Kloeden, P.E.: Memory retrieval as p-adic dynamical system. BioSystems **49** , 105–115 (1999) 

2. Benferhat, S., Dubois, D., Prade, H.: Possibilistic and standard probabilistic semantics of conditional knowledge bases. J. Log. Comput. **9** (6), 873–895 (1999) 

3. Benferhat, S., Saffiotti, A., Smets, P.: Belief functions and default reasoning. Artif. Intell. **122** , 1–69 (2000) 

4. Bezzazi, H., Makinson, D., Pérez, R.P.: Beyond rational monotony: some strong non-Horn rules for nonmonotonic inference relations. J. Log. Comput. **7** (5), 605–631 (1997) 

5. Doder, D.: A logic with big-stepped probabilities that can model nonmonotonic reasoning of system P. Publications de l’Institut Mathématique, ns. **90** (104), 13–22 (2011) 

6. Doder, D., Woltran, S.: Probabilistic Argumentation Frameworks – A Logical Approach. In: Straccia, U., Cali, A. (eds.) Scalable Uncertainty Management SUM 2014. Lecture Notes in Artificial Intelligence, vol. 8720, pp. 134–147. Springer, New York (2014) 

7. Doder, D., Ognjanovi´c, Z., Markovi´c, Z., Perovi´c, A., Raškovi´c, M.: A Probabilistic Temporal Logic that Can Model Reasoning About Evidence. FoIKS 2010. LNCS, vol. 5956, pp. 9–24 (2010) 

8. Doder, D., Raškovi´c, M., Markovi´c, Z., Ognjanovi´c, Z.: Measures of inconsistency and defaults. Int. J. Approx. Reason. **51** , 832–845 (2010) 

9. Doder, D., Perovi´c, A., Ognjanovi´c, Z.: Probabilistic approach to nonmonotonic consequence relations. In: Liu, W. (ed.) Symbolic and Quantitative Approaches to Reasoning with Uncertainty ECSQARU 2011. Lecture Notes in Artificial Intelligence, vol. 6717, pp. 459–471. Springer, New York (2011) 

10. Doder, D., Grant, J., Ognjanovi´c, Z.: Probabilistic logics for objects located in space and time. J. Log. Comput. **23** (3), 487–515 (2013) 

11. Dung, P.M.: On the acceptability of arguments and its fundamental role in nonmonotonic reasoning, logic programming and n-person games. Artif. Intell. **77** (2), 321–358 (1995) 

12. Friedman, N., Halpern, J.Y.: Plausibility measures and default reasoning. J. ACM **48** , 648–685 (2001) 

13. Gabbay, D.: Theoretical foundations for non-monotonic reasoning in expert systems. Logics and Models of Concurrent Systems, pp. 439–457. Springer, New York (1985) 

14. Grant, J., Parisi, F., Parker, A., Subrahmanian, V.S.: An AGM-style belief revision mechanism for probabilistic spatio-temporal logics. Artif. Intell. **174** , 72–104 (2010) 

15. Halpern, J.Y., Pucella, R.: A logic for reasoning about evidence. J. Artif. Intell. Res. **26** , 1–34 (2006) 

185 

References 

16. Hunter, A.: A probabilistic approach to modelling uncertain logical arguments. J. Approx. Reason. **54** (1), 47–81 (2013) 

17. Ili´c-Stepi´c, A., Ognjanovi´c, Z.: Logics for reasoning about processes of thinking with information coded by p-adic numbers. Studia Logica **103** , 145–174 (2015) 

18. Khrennikov, A.: Human subconscious as a p-adic dynamical system. J. Theor. Biol. **193** , 179– 196 (1998) 

19. Khrennikov, A.: P-adic discrete dynamical systems and collective behaviour of information states in cognitive models. Discrete Dyn. Nat. Soc. **5** , 59–69 (2000) 

20. Kraus, S., Lehmann, D., Magidor, M.: Nonmonotonic reasoning, preferential models and cumulative logics. Artif. Intell. **44** (1–2), 167–207 (1990) 

21. Lehmann, D., Magidor, M.: What does a conditional knowledge base entail? Artif. Intell. **55** , 1–60 (1992) 

22. Li, H., Oren, N., Norman, T.J.: Probabilistic argumentation frameworks. In: Modgil, S., Oren, N., Toni, F. (eds.) Theory and Applications of Formal Argumentation TAFA 2012. Lecture Notes in Computer Science, vol. 7132, pp. 1–16. Springer, New York (2012) 

23. Lukasiewicz, T.: Weak nonmonotonic probabilistic logic. Artif. Intell. **168** (1–2), 119–161 (2005) 

24. Makinson, D.: General patterns in nonmonotonic reasoning. Handbook of Logic in Artificial Intelligence and Logic Programming. Non Monotonic Reasoning and Uncertain Reasoning, vol. 3, pp. 35–110. Clarendon Press, Oxford (1994) 

25. Ognjanovi´c, Z., Markovi´c, Z., Raškovi´c, M., Doder, D., Perovi´c, A.: A probabilistic temporal logic that can model reasoning about evidence. Ann. Math. Artif. Intell. **65** (2–3), 217–243 (2012) 

26. Parker, A., Subrahmanian, V.S., Grant, J.: A logical formulation of probabilistic spatial databases. IEEE Trans. Knowl. Data Eng. **19** , 1541–1556 (2007) 

27. Perovi´c, A., Ognjanovi´c, Z., Raškovi´c, M., Markovi´c, Z.: A probabilistic logic with polynomial weight formulas. In: Sven Hartmann, L., Kern-Isberner, G. (eds.) Foundations of Information and Knowledge Systems FoIKS 2008. Lecture Notes in Computer Science, vol. 4932, pp. 239–252. Springer, New York (2008) 

28. Raškovi´c, M., Markovi´c, Z., Ognjanovi´c, Z.: A logic with approximate conditional probabilities that can model default reasoning. Int. J. Approx. Reason. **49** (1), 52–66 (2008) 

## **Chapter 7 Related Work** 

**Abstract** We relate our results to a number of papers of other authors published from the mid-1980s onwards. Although we have tried to provide a comprehensive bibliography, we are aware that it is inevitably incomplete and that some important references might be missing. A lot of efforts have been made to reduce the number of those absent works. We try to arrange our comments in temporal order of appearance of transcripts, with some exceptions if some papers are closely related by their subjects but not by publishing times. Whenever possible we comment journal versions of the papers, although there were preliminary versions in proceedings. 

## **7.1 Papers on Completeness of Probability Logics** 

As we mentioned in Chap. 2, a lot of recent interest in probability logic was initiated by the paper [49], published in 1986, in which Nilsson presented a procedure for probabilistic entailment which, given probabilities of premises, could calculate bounds on probabilities of the derived sentences. The Nilsson’s approach was semantical and stimulated other authors to provide axiomatizations and decision procedures for the logic. In the same year Gaifman studied structures appropriate for higher order probabilities and their connections with modal logics [20]. Geifman defined probability models (similar to our measurable models _LPP_ 1 _,_ Meas for the propositional logic with iterations of probability operators) as tuples (called HOP, higher order probability space) of the form 

## • ⟨ _W, F, P, PR_ ⟩, 

where _W_ is a nonempty set, _F_ is a field of subsets of _W_ (events), _P_ is the subjective probability of an agent, while _PR_ associates to every _A_ ∈ _F_ , and every closed interval _Δ_ ⊂[0 _,_ 1] an event _PR(A, Δ)_ that the probability of _A_ is in _Δ_ . Geifman gave a semantical analysis of those models. He presented a list of postulates for HOPs, e.g., _PR(A,_ [0 _,_ 1] _)_ = _W_ , and (a version of Miller’s principle _P(A_ | _P(A)_ ∈[ _s, t_ ] _)_ ∈[ _s, t_ ]) 

© Springer International Publishing AG 2016 Z. Ognjanovi´c et al., _Probability Logics_ , DOI 10.1007/978-3-319-47012-2_7 

187 

7 Related Work 

188 

• if _C_ =[�] _[n] i_ =1 _[PR][(][B][i][, Δ][i][)]_[, and] _[ P][(][C]_[ ∩] _[PR][(][A][,]_[ [] _[s][,][ t]_[]] _[))]_[ ̸=][ 0, then] 

**==> picture [124 x 10] intentionally omitted <==**

and showed that every _HOP_ uniquely determines a mapping _p_ which assigns to every _w_ ∈ _W_ a probability _p(w)_ : _F_ →[0 _,_ 1], _p(w)(A)_ = sup{ _s_ : _w_ ∈ _PR(A,_ [ _s,_ 1] _)_ }. Gaifman then considered valuations that map primitive propositions to _F_ , so that he could work with a formal language extending propositional logic with formulas of the form _PR(ψ, Δ)_ . He proved that nesting of _PR_ ’s does not add expressivity and that by translating modal □ _ψ_ to _PR(ψ,_ [1 _,_ 1] _)_ he could embed the modal system _S_ 5 into his logic. Finally, he introduced General HOP’s by adding an additional argument to _PR_ ranging over a set of ordered (or partially ordered) time-points. so that he was able to describe changes of probabilities of events. 

Fattorosi-Barnaba and Amati considered a class of calculi _PF_ that gave probability interpretations to modal operators [15]. They introduced a list of operators of the form _Mr_ and _Lr_ , that are, in our notation, _P>r_ , and _P_ ≥1− _r_ , respectively. Note that _Mr_ and _Lr_ are mutually definable. _M_ 0 and _L_ 0 (i.e., _P>_ 0, and _P_ ≥1) were identified with the possibility operator _M_ , and the necessity operator _L_ , which probably motivated the notation. Their probability Kripke-like models are our _LPP_ 1[Fr] _,_ Meas _[(][n][)]_[measurable models] with probability functions with a finite range _F_ ⊂[0 _,_ 1], and with iterations of probability operators. Since the range of probabilities is finite, compactness holds, andFattorosi-BarnabaandAmatiprovidedafinitaryaxiomatizationwhichisstrongly complete.Toprovecompleteness,althoughtherangeofprobabilityfunctionsisfinite, they first showed that the infinitary inference rule 3 from Chap. 3 is deducible in their system, and then defined measures in the canonical model using sup. In [70, 71] van der Hoeck used the notation similar to ours: his probability operators are of the form _Pr[>]_[, and the other operators are defined using] _[ P] r[>]_[’s. He simplified completeness] proof from [15] using only finitary means and proved decidability of the logic by showing that _PF_ has the finite model property[1] and, since the range of probability functions is finite, only finite number of models should be inspected. Independently, the same logic as _PF_ was axiomatized in [54]. Van der Hoeck showed that, if _P_ 1[≥] _[ϕ]_ is denoted by □ _ϕ_ , the modal system _KD_ is embedded in _PF_ . He also addressed a serious logical issue caused by finitary axiomatizations of non-compact logics with real-valued probability functions,[2] and mentioned [4] as one of possible ways to overcome that problem. 

Alechina gave a strongly complete axiomatization for the class of measurable first-order probability models ( _LPP_ 1 _,_ Meas, in our notation) with [0 _,_ 1]Q-valued probabilities [4]. The main novelty is the infinitary rule: 

- From _Σ_ ⊢¬ _P_ = _rϕ_ , for every _r_ ∈[0 _,_ 1]Q, infer _Σ_ ⊢⊥ 

> 1Every consistent formula is satisfiable in a finite model. 

> 2 

7.1 Papers on Completeness of Probability Logics 

189 

whichguaranteesthattheprobabilitiesofsentencesbelongto [0 _,_ 1]Q.Weusedsimilar rules in [55] and [65, 66] to ensure that probabilities are in decidable subsets of [0 _,_ 1] and in [0 _,_ 1]Q _(ε)_ , the unit interval of Hardy field, respectively. 

Computational aspects of probability logics were discussed in [21]. The paper [40] showed that it is possible to apply a very efficient numerical method of column generation to solve the PSAT satisfiability problem for _LPP_ 2 _,_ Meas. 

In [7] Bacchus introduced a first-order logic, called _Lp_ , suitable for representing and reasoning with statistical information, for example statistical statements about the state of the world, e.g., “More than 75% of all birds fly.” This approach is similar to Keisler’s logics [41] with probability quantifiers (see Chap. 2). Keisler’s _(P_[−→] _x_ ≥ _r)ψ(x)_ is Bacchus’ [ _α_ ][−→] _x_ ≥ _r_ , where [ _α_ ][−→] _x_ is considered as a probability term. Bacchus added flexibility to the logic by allowing, beside the usual first-order language, conditional probability terms of the form [ _α_ | _β_ ][−→] _x_ and, field terms built up from field constants 0 and ±1, and variables, using function symbols +, − and ×, and terms built up from probability and field terms, e.g., a formula is 

## ∀ _r(r_ × [ _α_ | _β_ ][−→] _x >_ [ _γ_ ][−→] _y )._ 

Quantification is allowed over variables that are evaluated in domains, and over field variables, as in the previous example. The considered _Lp_ -models are, similarly to Keisler’s, first-order structures with probabilities on their domains. The presented finitary axiom system contains the standard axioms and rules of the first-order calculus with equality, axioms of a totally ordered field, and axiom about probability, e.g., 

- ∀ _x_ 1 _. . ._ ∀ _xnα_ →[ _α_ ][−→] _x_ = 1, 

- ∀ _z_ 1∀ _z_ 2[[ _α_ ][−→] _x_ = _z_ 1][−→] _y_ = _z_ 2 →[ _α_ ]⟨[−→] _x ,_[−→] _y_ ⟩ ≥ _z_ 1 × _z_ 2, 

- [ _α_ ][−→] _x_ = [ _α_ ] _π(_[−→] _x )_ , for every permutation _π_ of[−→] _x_ , etc. 

Since the axiom system is finitary, the strong completeness theorem, _T_ ⊢ _α_ iff _T_ |= _α_ is proved by a way of standard Henkin style procedure. In Bacchus’ framework, the price paid to obtain that was 

- domains are countable, 

- probability functions are finitely additive, and 

- the range of probability functions is required to be the unit interval of a totally ordered field, instead of a particular field, e.g., [0 _,_ 1], or [0 _,_ 1]Q. 

As a consequence, there are sentences on the real-valued probability functions that are not provable in _Lp_ , e.g., 

_(_ ∀ _r_ 1 ∈[0 _,_ 1] _)(_ [ _(_ ∀ _r_ 2 _< r_ 1 _)_ [ _α_ ][−→] _x > r_ 2] →[ _α_ ][−→] _x_ ≥ _r_ 1 _)._ 

Fagin, Halpern, and Megiddo provided a comprehensive study of several formal languages for reasoning about probability [13]. They started with the class _LPP_ 2 _,_ Meas of measurable propositional models with real-valued probability functions and without iteration of probability operators. Since they were not able to axiomatize the set 

7 Related Work 

190 

of valid For _LPP_ 2 -formulas (in the language containing the probability operators _P_ ≥ _s_ ), they extended the language to allow basic probability formulas of the form 

**==> picture [123 x 10] intentionally omitted <==**

where _ai_ ’s and _s_ are rational numbers, _αi_ ’s classical propositional formulas, and _w(αi)_ ’s are primitive weight terms denoting probabilities.[3] Probability formulas are Boolean combinations of basic probabilistic formulas. Fagin, Halpern, and Megiddo gave the finitary axiomatic system _AXMEAS_ which is divided into three parts 

- the standard axioms and rules for propositional logic, 

- axioms for reasoning about probability 

- _w(α)_ ≥ 0, 

- _w(true)_ = 1, 

- _w(ϕ_ ∧ _ψ)_ + _w(ϕ_ ∧¬ _ψ)_ = _w(ϕ)_ , and 

- if |= _ϕ_ ↔ _ψ_ , then _w(ϕ)_ = _w(ψ)_ , and 

- axioms for reasoning about linear inequalities, e.g., 

- _x_ ≥ _x_ , 

- _(a_ 1 _x_ 1 + · · · + _anxn_ ≥ _c)_ ∧ _(a_ 1[′] _[x]_[1][ + · · · +] _[ a] n_[′] _[x][n]_[≥] _[c]_[′] _[)]_[→] _[((][a]_[1][ +] _[ a]_ 1[′] _[)][x]_[1][ + · · · +] _(an_ + _an_[′] _[)][x][n][)]_[ ≥] _[(][c]_[ +] _[ c]_[′] _[)]_[,] 

- _(t_ ≥ _c)_ → _(t > d)_ , for _c > d_ , etc. 

To prove the weak completeness, ⊢ _A_ iff |= _A_ , they showed (using axioms for reasoning about linear inequalities) that for every _w(ϕ)_ ∈ Subf _(A)_ , ⊢ _w(ϕ)_ ↔ � _a_ ∈Atoms _(ϕ)[w][(][a][)]_[, and that, without loss of generality,] _[ A]_[ can be assumed to be a finite] conjunction of (possibly negated) basic probabilistic formulas. That conjunction is satisfiable iff the corresponding linear system of the form given in Theorem 3.11 is satisfiable. So, unsatisfiability of the system implies that ⊢¬ _A_ , i.e., that _A_ is inconsistent. In [55, 56, 64] an axiomatization of the logic _LPP_ 2 without linear combinations of primitive weight terms was given, while [63] presented an adaptation of the logic _LPP_ 2 so that the strong completeness was proved for the logic with Boolean combinations of linear inequalities of primitive weight terms. Fagin, Halpern, and Megiddo proved decidability and NP-completeness of PSAT, as it is mentioned in Sect. 3.5. They also discussed conditional probabilities by extending the language to allow polynomial weight formulas, e.g., 2 _w(p_ 1 ∧ _p_ 2 _)w(p_ 2 _)_ + 3 _w(p_ 2 _)_ ≥ _w(p_ 1 _)w(p_ 2 _)_ , and proved decidability of PSAT. To obtain the weak completeness, they extend the language to a first-order language such that variables can appear in formulas 

## _(_ ∀ _x)(_ ∃ _y)_ [ _(_ 3 + _x)w(ϕ)w(ψ)_ + 2 _w(ϕ_ ∨ _ψ)_ ≥ _z_ ] _._ 

The corresponding axiom system _AXFO_ − _MEAS_ contains the standard first-order axiomatization and, additionally, axioms for real closed fields. In [61–63] strong 

> 3So, _w(α)_ ≥ _s_ is _P_ ≥ _sα_ . 

7.1 Papers on Completeness of Probability Logics 

191 

completeness was proved for the logics with polynomial weight formulas and [0 _,_ 1], and [0 _,_ 1][∗] R-valued probability functions. For the latter, logic compactness was also showed. Models that are not measurable were also considered in [13], i.e., the probability measure _μ_ is partial and, for some set _A_ , only the inner measure _μ_ ∗ _(A)_ = sup{ _μ(B)_ : _B_ ⊂ _A_ } and the outer measure _μ_[∗] _(A)_ = inf{ _μ(B)_ : _B_ ⊃ _A_ } induced by _μ_ can be defined. Fagin, Halpern, and Megiddo provided a weakly complete axiom system for this logic, and prove decidability of PSAT. 

Boriˇci´c and Raškovi´c considered nonmeasurable models in [10]. They extended Heyting propositional logic by probabilistic operators. Since predicates “at lest _r_ ” and “at most _r_ ” are not mutually expressible in that context, both types of operators _P_ ≥ _r_ and _P_[≤] _[r]_ are included in the formal language. Kripke type models of the form ⟨ _W, R, (p[x] )x_ ∈ _W , (px)x_ ∈ _W_ ⟩, appropriate for intuitionistic logic, were used as the corresponding semantics. Each world is equipped with two partial functions _p[x]_ and _px_ with a finite range. The functions represent upper and lower probabilities in _x_ and satisfy 

- monotonicity: if _xRy_ , and _X_ ⊂ _W_ is measurable, then _p[x] (X)_ ≤ _p[y] (X)_ , and _px(X)_ ≥ _py(X)_ , i.e., the upper probabilities cannot increase, and lower probability cannot decrease, which corresponds to the paradigm of increasing knowledge over time in intuitionistic logic, 

- subadditivity for upper probabilities: if _X, Y_ ⊂ _W_ are measurable, then _p[x] (X_ ∪ _Y )_ ≤ min{ _p[x] (X)_ + _p[x][(][Y][)] ,_ 1}, and 

- superadditivity for lower probabilities:: if _X, Y_ ⊂ _W_ are measurable, then _px(X_ ∪ _Y )_ ≥ min{ _px(X)_ + _px(Y ),_ 1}. 

They presented an axiom system containing 

- all instances of formulas provable in the Heyting propositional calculus, 

- monotonicity axioms: _P_[≤] _[r] α_ → _P_[≤] _[s] α_ , for _r_ ≤ _s_ ; _P_ ≥ _rα_ → _P_ ≥ _sα_ , for _r_ ≥ _s_ , 

- _P_[≤][1] _α_ , _P_ ≥0 _α_ , 

- finite semiadditivity: _(P_[≤] _[r] α_ ∧ _P_[≤] _[s] β)_ → _P_[≤] _[t] (α_ ∨ _β)_ , _t_ = min{1 _, r_ + _s_ }, and _(P_ ≥ _rα_ ∧ _P_ ≥ _sβ_ ∧ _P_ ≤0 _(α_ ∧ _β))_ → _P_ ≥ _t(α_ ∨ _β)_ , _t_ = min{1 _, r_ + _s_ }, 

- Modus Ponens, and 

- Necessitation: from _α_ infer _P_ ≥1 _α_ 

and proved its simple completeness. 

Halpern considered two first-order probability logics in [31]. In the first logic probabilities are defined on the domain, similarly as in [7, 41], while in the second logic probabilities are defined on possible worlds, similarly as in _LFOP_ 1 _,_ Meas, but with the restriction that the measures _μ(w)_ in all worlds of a model are equal. Thus, formulas expressing probabilities either hold in every world from a model, or they are not satisfiable in that model, i.e., |= _ϕ_ → _w(ϕ)_ = 1 where no function and relation symbols appear in _ϕ_ except in the argument _ψ_ of a probability term _w(ψ)_ , and the models of that second logic posses also properties of _LFOP_ 2 _,_ Meas-models. Halpern provided axiomatization for both logics, but completeness can be proved only if the domains are bounded in size by some finite _n_ . In Bacchus’ opinion it is difficult to justify that assumption even for artificial intelligence applications [7]. Bacchus 

7 Related Work 

192 

explained that first, while domain may be finite, it is questionable that there is a fixed upper bound on its size, and second, that there are many domains, interesting in AI applications, that are not finite. The paper [56] introduced a strongly complete axiom system for _LFOP_ 1, the first-order probability logic with probabilities defined on possible worlds with unbounded domains. 

Abadi and Halpern in [1] provided a deep analysis of decidability issues for the first-order probability logics introduced in [31]. They proved (assuming that probability functions are discrete, i.e., defined for every singleton) that both logics are highly undecidable 

- when the probability is on the domain, if the language contains one binary predicate, the validity problem is _Π_ 1[2][complete,] 

- with equality in the language and with no other symbol, the validity problem for the logic with the probability on the domain, is at least _Π_ ∞[1][hard,] 

- when the probability is on possible worlds, if the language contains at least one unary predicate, the validity problem is _Π_ 1[2][complete, while] 

- with equality and only one constant symbol in the language, the validity problem is _Π_ ∞[1][hard,] 

• in the case of [0 _,_ 1]Q-valued probabilities, complexity decreases from _Π_ 1[2][to] _[ Π]_ 1[1][.] 

In the case of arbitrary (i.e., not only discrete) probabilities, the corresponding upper bounds of complexity remained undetermined. As it is mentioned above, if the sizes of domains in models are bounded by some fixed _n_ , the validity problem becomes decidable. In [48, 56] decidability of some fragments of first-order probability logics without iterations of probability operators were presented. 

Frisch and Haddawy presented in [19] an incomplete iteration procedure which computes increasingly narrow probability intervals for propositional formulas in _LPP_ 2 _,_ Meas-models (in our notation). The procedure can be stopped at any time yielding partial information about the probability of sentences, and allowing one to make a tradeoff between precision and computational time. The considered formulas are of the form _P(φ_ | _ξ)_ ∈ _I_ , where _φ_ and _ξ_ are classical propositional formulas and _I_ is a closed subinterval of [0 _,_ 1]. To avoid indefiniteness of the conditional probability _P(φ_ | _ξ)_ when the probability of the conditioning formula _ξ_ is 0, they stated that in that case _P(φ_ | _ξ)_ holds in any model. Their proof system consists of a set of sound inference rules, e.g., 

**==> picture [81 x 33] intentionally omitted <==**

_P(β_ | _δ)_ ∈[max _(w, u_ − _y_ + _w),_ min _(v, v_ − _x_ + _z)_ ] provided that _w_ ≤ _y, x_ ≤ _v, w_ ≤ _v_ 

Frisch and Haddawy also mentioned the lack of finitary strongly complete axiomatization caused by non-compactness of the logic. 

Fagin and Halpern gave in [14] a finitary axiomatization of higher order probabilities (their models extend our _LPP_ 1 _,_ Meas with the modal notion of knowledge) in 

7.1 Papers on Completeness of Probability Logics 

193 

the formal language that mixes the modal operator of knowledge and linear combinations of primitive weight terms. In this more complex system, they use a proof procedure similar to the one from [13], and prove decidability of PSAT. They also considered assumptions about relationships between knowledge and probability. A strongly complete axiomatization of the probabilistic part of this logic was given in [51, 56, 64]. 

Hajek, Godo, and Esteva [37] proposed a fuzzy logic of probability for which weak completeness was proved. The fuzzy formulas contains propositional variables of the form _fϕ_ , which we read “probable _ϕ_ .” Godo and Marchioni presented in [22] a modal fuzzy logic approach to model probabilistic reasoning in the sense of de Finetti, in which Łukasiewicz implication can be used to express comparative statements. 

Providing a strongly complete axiom system for probability logics was an open question that attracted attention of researchers. For example, in [6] Aumann noted that in the context of probability (he considered multi-agent propositional real-valued probabilities, and the language with the probability operators _Pi[r]_[, or in our notation] _P_ ≥ _[i] r_[m where] _[ i]_[ denotes the agent] _[ i]_[) still there was no satisfactory syntactic definition] of consistency which enables a proof of strong completeness. As we already noted, it was solved for propositional and first-order probability logics using the infinitary axiomatizations from [51, 55, 56]. Heifetz and Mongin in [39] noted that there is no hope to have a finitary strongly complete system for real-valued probabilities and gave a finitary weakly complete axiom system for the multi-agent _LPP_ 1 _,_ Meas. The key rule in their system guarantees compatible degrees of belief for any two sets of formulas that are equivalent in a particularly defined sense. The space limit does not allow to present their inference rule in details, and we refer readers to the original paper. Another weakly complete axiom system for _LPP_ 1 _,_ Meas was given in [72]. The initial axiom system _Σ_ + contains the infinitary Archimedean rule 3, and is similar to the propositional part of _AxLFOP_ 1 described in Chap. 4. Thus, the weak completeness theorem obtained in [72] is a simple consequence of Theorem 4.4. The second axiom system _ΣL_ , a subset of _Σ_ +, was used to prove completeness for more general not measurable models. In the last part of the paper it was shown that it is possible to provide a weakly complete axiomatization for _LPP_ 1 _,_ Meas by replacing the infinitary rule with a finitary version 

## • _ARCH[f]_ : From _β_ → _P_ ≥ _r_ − _ε(s,β,α)α_ , infer _β_ → _P_ ≥ _sα_ , 

where _ε(s, β, α)_ is an elementary function of _r_ , _β_ and _α_ which can be computed using the corresponding decision procedure (note that, since the logic is decidable, there is a simple finitary axiomatization with only one schema: all instances of valid formulas). A handmade verification of our approach to strongly complete axiomatization of probability logics which is based on the notion of infinitary deductions was given in [73], while in [46] key properties of the completeness proof technique presented in this book were formally verified using the proof assistant Coq. Another approach similar to ours was presented in [24] for coalgebras over measurable spaces, where Goldblatt (1949) used a methodology for infinitary logics he developed in [23]. 

Halpern and Pucella [35] provided a weakly complete axiomatization for reasoning about linear combinations of upper probabilities. In semantics, uncertainty is 

7 Related Work 

194 

represented by a set _P_ of probability measures with the same set of measurable sets of possible worlds. For a measurable set of worlds _X_ , upper probability is defined as is _P[⋆] (X)_ = sup{ _μ(X)_ | _μ_ ∈ _P_ }. They also showed that the satisfiability problem for the formulas of the logic is NP-complete. 

John Burgess in [11] considered the operator of comparative probability, _p_ ≤ _q_ , read as “ _p_ is less probable than _q_ ,” and gave the corresponding complete axiomatization in a class of models (in our notation) _LPP_ 2 _,_ Meas. Our papers related to that subject are [57, 61]. 

Meier presented in [47] an infinitary propositional probability logic (with infinitary formulas) and proved strong completeness for _σ_ -additive probabilities. Due to the cardinality argument, that logic is undecidable. In [51, 56] strong completeness for _σ_ -additive probabilities was given using (in the propositional case decidable) logics with finitary formulas and infinitary proofs. 

## **7.2 Papers on (Infinitary) Modal Logics** 

Goldblatt [23] and Segerberg [68] addressed the problem of characterization of semantical consequence relations in non-compact modal logics (e.g., in the linear discrete temporal logic with the next and always operators) using infinitary rules. For example, in a Gentzen type framework, Segerberg included the rule 

• (Scott’s Rule) If _Γ_ ⊢ _A_ , then □ _Γ_ ⊢ □ _A_ , where _Γ_ is allowed to be infinite. 

They provided completeness proofs with the property that for every instance of an infinitary rule, if the negation of the consequence belongs to a maximal extension _Σ_ , then there is a premiss _C_ of the rule such that ¬ _C_ ∈ _Σ_ . That approaches could be applied to temporal, dynamic, multi-agent epistemic logics, etc., and generalized the paper [69]. Infinitary modal logics were also discussed in [16]. 

Finally, we note that some of the papers that discussed relationships between probability logics and modal logics are: [4, 5, 27, 30, 32, 70, 71]. Using the translation _P_ ≥1 to □, and _P>_ 0 to ♦, their results are that, since _P_ ≥1 _(α_ → _β)_ → _(P_ ≥1 _α_ → _P_ ≥1 _β)_ and _P>_ 0 _(p_ ∨¬ _p)_ , probability logics generalize modal logic _KD_ . Under additional assumptions about probability models, some other stronger modal logics (e.g., reflexive, transitive, symmetric) can be embedded into probability systems. The paper [14] considered probabilistic operators and the modal operator of knowledge. 

## **7.3 Papers on Temporal Probability Logics** 

Combinations of temporal and probabilistic formalizations are presented in several papers. Some papers that either implicitly or explicitly combine probabilistic and temporal reasoning were motivated by the need to analyze probabilistic programs and stochastic systems [38, 44] provided semantics and axiom systems for logics 

195 

7.3 Papers on Temporal Probability Logics 

with temporal formulas that do not involve probabilities explicitly and are interpreted over Markov systems which can simulate the execution of probabilistic programs. A double-exponential space decidability procedure of a probabilistic propositional dynamic logics with explicit probabilities was given in [17], but the completeness problem is not solved. A fragment of that logic was considered in [42] and a PSPACEdecision procedure was provided. 

A sound first-order axiomatization (which is not complete) is provided in [26] for a logic for representing branching time, chance, and action. 

In[25]astronglycompletedynamicpropositionallogicofqualitativeprobabilities was presented. The logic can be used for reasoning about probabilistic processes. In the logic, finitary formulas are used, while the axiom system contains an infinitary rule 

- if the set of rationals that are greater or equal to the probability of one proposition is contained in the set of rationals that are greater or equal to the probability of another proposition, then the probability of the first proposition is greater or equal to the probability of the second one. 

The completeness proof is similar as in our approach. This logic extends the logic of qualitative probabilities introduced by Segerberg in [67]. 

## **7.4 Papers on Applications of Probability Logics** 

In [43], Kraus, Lehmann and Magidor proposed System P determining the core of nonmonotonic reasoning. There are many semantics for default reasoning that are characterized by those rules. Lehmann and Magidor [45] showed that preferential entailment is characterized by System P. In the same paper, a family of nonstandard ([∗] R) probabilistic models characterizing the default consequence relation defined by the system P, was proposed. 

The idea of using probabilities and infinitesimals in default reasoning can be found in the _ε_ -semantics [2]. This inspired the approach to deal with default information based on belief functions in [9], where mass values are either close to 0 or close to 1. 

In [34], Halpern compared nonstandard probability spaces with lexicographic probability systems, which uses sequences of probability measures to represent uncertainty. He showed that those two approaches are equivalent if the state space is finite, otherwise nonstandard probability spaces are more general. 

The paper [8] used a special subclass of probability measures, so called bigstepped probabilities, to provide a standard semantics for System P. 

In [18], Friedman and Halpern introduced plausibility measures, applied them to default reasoning, and unified many previously proposed results regarding System P into one framework. 

196 

7 Related Work 

In [36], Halpern and Pucella provided a first-order linear time logic (without the until operator) for reasoning about evidence, where evidence is seen as a function from prior beliefs to beliefs after making an observation. They proved the weak completeness theorem and posed as an open question construction of propositional logic for reasoning about evidence. That problem is solved in [59]. 

## **7.5 Books About Probability Logics** 

Finally, we would like to mention several books related to our text. 

Ernest Adams (1926–2009) investigated methods to calculate probabilities of conclusions in valid deductions from probable premises in [2], with the main intention to provideasoundphilosophical andmathematical backgroundfor introductionof operative alternatives to material implication. He argued that the natural way to weaken the classical material implication is to introduce probability semantics. Moreover, in his opinion, the conditional probability _Pr(α_ | _β)_ is more suitable probability interpretation of the conditional _β_ → _α_ than the alternative interpretation _Pr(β_ → _α)_ . He used so-called extreme probabilities (i.e., probabilities that are infinitesimally close to either 0 or 1) to define the _ε_ -interpretation of conditionals. In particular, he proposed the following probability interpretation of _β_ → _α_ : 

- a conditional _β_ → _α_ is satisfied iff _Pr(α_ | _β)_ = 1 − _ε_ for some nonnegative _ε_ . 

Adams also analyzed semantical properties of the introduced interpretation of conditionals. His book [3] is an introductory course in probability reasoning emphasizing both technical and philosophical issues. 

Theodore Hailperin gave in [28] an excellent and comprehensive overview of origins of the relationship between mathematical logic and probability, and analyzed the notion of consequence in a propositional logic with a probability valued extension of the classical semantics 

- _ψ_ is a probability logical consequence of _ϕ_ 1, …, _ϕm_ , wrt. the nonempty subsets _α_ 1, …, _αm_ , _β_ ⊂[0 _,_ 1], 

iff in all probability models **M** the following is satisfied 

- if _P_ **M** _(ϕ_ 1 _)_ ∈ _α_ 1 and …and _P_ **M** _(ϕm)_ ∈ _αm_ , then _P_ **M** _(ψ)_ ∈ _β_ , 

where _P_ **M** : For _C_ →[0 _,_ 1] satisfies 

- if |= _ϕ_ , then _P_ **M** _(ϕ)_ = 1, 

- if |= _ϕ_ → _ψ_ , then _P_ **M** _(ϕ)_ ≤ _P_ **M** _(ψ)_ , and 

- if |= _ϕ_ →¬ _ψ_ , then _P_ **M** _(ϕ_ ∨ _ψ)_ = _P_ **M** _(ϕ)_ + _P_ **M** _(ψ)_ . 

He gave a decision procedure which enables determining of optimal intervals of probability values for conclusions and proved 

7.5 Books About Probability Logics 

197 

- There is, for any explicitly given probability logical consequence, an effective procedure for determining whether 

**==> picture [233 x 10] intentionally omitted <==**

is, or is not, a valid consequence relation. 

Hailperin extended his approach to conditional probabilities. In another book [29] he offered first-order counterpart of his propositional probability logic, with, again, a large part devoted to historical topics. 

The book [33] written by Joseph Halpern contains a comprehensive overview of models for representing uncertainty, and provides philosophical background for the field, while references are given to papers where proofs of statements could be found. A part of the book is devoted to a probability logics-based formalization of reasoning about uncertainty. A number of motivating puzzles are given and analyzed in different frameworks (probability, lower and upper probabilities, Dempster–Shafer belief functions, possibility measure, ranking function, likelihood, plausibility, multiagent epistemic logic, Bayesian networks, etc.). Halpern considers the notions of independence, entropy, expectation, expected utility, defaults, belief revision, etc. 

InastrictmathematicalwayJeffParis(1944)alsooffersacarefulstudyofdifferent models (probability, plausibility, fuzzy logic, possibility measures, Dempster–Shafer theory, belief networks) to represent degrees of (real-valued) beliefs [60]. His goal is to give a firm mathematical background to the process of constructing computationally feasible expert systems capable to predict the values of beliefs _Bel(A)_ , _Bel(B_ | _C)_ from a finite set of identities of the form _Bel(D)_ = _d_ , and _Bel(E_ | _F)_ = _e_ . Paris analyzed a number of issues, e.g., maximum-entropy principle, techniques for belief revision, etc., but did not consider axiomatization issues. 

## **References** 

1. Abadi, M., Halpern, J.Y.: Decidability and expressiveness for first-order logics of probability. Inf. Comput. **112** , 1–36 (1994) 

> 2. Adams, E.W.: The Logic of Conditionals: An Application of Probability to Deductive Logic. D. Reidel Publishing Company, Dordrecht (1975) 

> 3. Adams,E.W.:APrimerofProbabilityLogic.CenterfortheStudyofLanguageandInformation, Stanford (1996) 

> 4. Alechina, N.: Logic with probabilistic operators. In: Proceedings ACCOLADE 1994, pp. 121–138 (1995). http://www.cs.nott.ac.uk/~nza/papers/Alechina:95c.ps.gz 

> 5. Alechina, N.: Modal Quantifiers. Ph.D. thesis, ILLC Dissertation Series 1995-20. Institute for Logic, Language and Computation, Amsterdam (1995). http://www.cs.nott.ac.uk/~nza/papers/ Alechina:95d.pdf 

> 6. Aumann, R.J.: Interactive epistemology II: probability*. Int. J. Game Theory **28** , 301–314 (1999) 

> 7. Bacchus, F.: _Lp_ , a logic for representing and reasoning with statistical knowledge. Comput. Intell. **6** (4), 209–231 (1990) 

> 8. Benferhat, S., Dubois, D., Prade, H.: Possibilistic and standard probabilistic semantics of conditional knowledge bases. J. Logic Comput. **9** (6), 873–895 (1999) 

7 Related Work 

198 

9. Benferhat, S., Saffiotti, A., Smets, P.: Belief functions and default reasoning. Artif. Intell. **122** , 1–69 (2000) 

10. Boriˇci´c, B., Raškovi´c, M.: A probabilistic validity measure in intuitionistic propositional logic. Mathematica Balkanica **10** (4), 365–372 (1996). (the paper presenyed at the Conference on Mathematical Logic, Belgrade, 25. 3. 1993.) 

11. Burgess, J.: Axiomatizing the logic of comparative probability. Notre Dame J. Form. Logic **51** (1), 119–126 (2010) 

12. Doder, D.: Primene infinitarnih logika u verovatnosno-temporalnom rezonovanju i teoriji modela Ph.D. thesis (in Serbian). University of Belgrade (2011). http://elibrary.matf.bg.ac. rs/bitstream/handle/123456789/2467/docddFR.pdf?sequence=1 

13. Fagin, R., Halpern, J., Megiddo, N.: A logic for reasoning about probabilities. Inf. Comput. **87** (1–2), 78–128 (1990). (A preliminary version appeard in the Proceedings of the 3rd IEEE Symposium on logic in computer science, 277–291, 1988) 

14. Fagin, R., Halpern, J.: Reasoning about knowledge and probability. J. ACM **41** (2), 340–367 (1994). (A preliminary version appeard in the Proceedings of the Second Conference on Theoretical Aspects of Reasoning About Knowledge, 277–294, 1988) 

15. Fattorosi-Barnaba, M., Amati, G.: Modal operators with probabilistic interpretations I. Studia Logica **46** (4), 383–393 (1989) 

16. Fattorosi-Barnaba, M., Grassotti, S.: An infinitary graded modal logic. Math. Logic Q. **41** (4), 547–563 (1995) 

17. Feldman, Y.: A decidable propositional dynamic logic with explicit probabilities. Inf. Control **63** , 11–38 (1984) 

18. Friedman, N., Halpern, J.: Plausibility measures and default reasoning. J. ACM **48** (6), 648–685 (2001) 

19. Frish, A., Haddawy, P.: Anytime deduction for probabilistic logic. Artif. Intell. **69** , 93–122 (1994) 

20. Gaifman, H.: A theory of higher order probabilities. In: Halpern, J.Y. (ed.) Proceedings of the Theoretical Aspects of Reasoning about Knowledge, pp. 275–292. Morgan-Kaufmann, San Mateo (1986) 

21. Georgakopoulos, G., Kavvadias, D., Papadimitriou, C.: Probabilistic satisfiability. J. Complex. **4** (1), 1–11 (1988) 

22. Godo, L., Marchioni, E.: Coherent conditional probability in a fuzzy logic setting. Logic J. IGPL **14** (3), 457–481 (2006) 

23. Goldblatt, R.: A framework for infinitary modal logic. In: Mathematics of Modality. Lecture Notes in Center for the Study of Language and Information (CSLI), vol. 43, pp. 213–229. CSLI Publications (1993) 

24. Goldblatt, R.: Deduction systems for coalgebras over measurable spaces. J. Logic Comput. **20** (5), 1069–1100 (2010) 

25. Guelev, D.: A propositional dynamic logic with qualitative probabilities. J. Philos. Logic **28** (6), 575–605 (1999) 

26. Haddawy, P.: A logic of time, chance and action for representing plans. Artif. Intell. **80** , 243–308 (1996) 

27. Haddawy, P., Frisch, A.M.: Modal logics of higher-order probability. In: Shachter, R.D., Levitt, T.S., Kanal, L.N., Lemmer, J.F. (eds.) Proceedings of the Fourth Annual Conference on Uncertainty in Artificial Intelligence UAI 1988, Uncertainty in Artificial Intelligence, vol. 4, pp. 133–148. North-Holland (1990) 

28. Hailperin, T.: Sentential Probability Logic: Origins, Development, Current Status and Technical Applications. Lenigh Univeristy Press, Bethlehem (1996) 

29. Hailperin, T.: Logic with a Probability Semantics. Lenigh Univeristy Press, Bethlehem (2011) 

30. Halpern, J.Y., McAllester, D.A.: Likelihood, probability, and knowledge. Comput. Intell. **5** , 151–160 (1989) 

31. Halpern, J.Y.: An analysis of first-order logics of probability. Artif. Intell. **46** , 311–350 (1990). (A preliminary version appeared in the Proceedings of the 11th International Joint Conference on Artificial Intelligence, 1375–1381, 1989) 

References 

199 

32. Halpern, J.Y.: The relationship between knowledge, belief, and certainty. Ann. Math. Artif. Intell. **4** , 301–322 (1991) 

33. Halpern, J.Y.: Reasoning about Uncertainty. The MIT Press, Cambridge (2003) 

34. Halpern, J.Y.: Lexicographic probability, conditional probability, and nonstandard probability. Games Econ. Behav. **68** (1), 155–179 (2010) 

35. Halpern, J.Y., Pucella, R.: A logic for reasoning about upper probabilities. J. Artif. Intell. Res. **17** , 57–81 (2002) 

36. Halpern, J.Y., Pucella, R.: A logic for reasoning about evidence. J. Artif. Intell. Res. **26** , 1–34 (2006) 

37. Hajek, A., Godo, L., Esteva, F.: Fuzzy logic and probability. In: Proceedings of the Eleventh Conference on Uncertainty in Artificial Intelligence, pp. 237–244 (1995) 

38. Hart, S., Sharir, M.: Probabilistic temporal logics for finite and bounded models. In: 16th ACM Symposium on Theory of Computing, pp. 1–13. ACM (1984) 

39. Heifetz, A., Mongin, P.: Probability logic for type spaces. Games Econ. Behav. **35** (1–2), 31–53 (2001) 

40. Jaumard, B., Hansen, P., de Aragao, M.P.: Column generation methods for probabilistic logic. ORSA J. Comput. **3** , 135–147 (1991) 

41. Keisler, J.: Probability quantifiers. In: Barwise, J., Feferman, S. (eds.) Model Theoretic Logics, pp. 509–556. Springer, Berlin (1985) 

42. Kozen, D.: A probabilistic PDL. J. Comput. Syst. Sci. **30** , 62–178 (1985) 

43. Kraus, S., Lehmann, D., Magidor, M.: Nonmonotonic reasoning, preferential models and cumulative logics. Artif. Intell. **44** (1–2), 167–207 (1990) 

44. Lehmann, D., Shelah, S.: Reasoning with time and chance. Inf. Control **53** , 165–198 (1982) 

45. Lehmann, D., Magidor, M.: What does a conditional knowledge base entail? Artif. Intell. **55** , 1–60 (1992) 

46. Maksimovi´c, P.: Development and Verification of Probability Logics and Logical Frameworks. Ph.D. thesis. University of Nice - Sophia Antipolis and Faculty of Technical Sciences, University of Novi Sad. (2013) 

47. Meier, M.: An infinitary probability logic for type spaces. Israel J. Math. **192** , 1–58 (2012) 

48. Miloševi´c, M., Ognjanovi´c, Z.: A first-order conditional probability logic. Logic J. Interes. Group Pure Appl. Logics **20** (1), 235–253 (2012) 

49. Nilsson, N.: Probabilistic logic. Artif. Intell. **28** , 71–87 (1986) 

50. Ognjanovi´c, Z.: A logic for temporal and probabilistic reasoning. In: Workshop on Probabilistic Logic and Randomised Computation, ESSLLI 1998, Saarbruecken, Germany (1998) 

51. Ognjanovi´c, Z.: Some probability logics and their applications in computer sciences. Ph.D. thesis (in Serbian). University of Kragujevac (1999). http://elibrary.matf.bg.ac.rs/bitstream/ handle/123456789/197/phdZoranOgnjanovic.pdf?sequence=1 

52. Ognjanovi´c, Z.: A completeness theorem for a first order linear-time logic. Publications de L’Institute Matematique (Beograd), ns. **69** (83), 1–7 (2001). http://elib.mi.sanu.ac.rs/files/ journals/publ/89/n083p001.pdf 

53. Ognjanovi´c, Z.: Discrete linear-time probabilistic logics: completeness, decidability and complexity. J. Logic Comput. **16** (2), 257–285 (2006) 

54. Ognjanovi´c, Z., Raškovi´c, M.: A logic with higher order probabilities. Publications de L’Institute Matematique, n.s. **60** (74), 1–4 (1996). http://elib.mi.sanu.ac.rs/files/journals/publ/ 80/n074p001.pdf 

55. Ognjanovi´c, Z., Raškovi´c, M.: Some probability logics with new types of probability operators. J. Logic Comput. **9** (2), 181–195 (1999) 

56. Ognjanovi´c, Z., Raškovi´c, M.: Some first-order probability logics. Theor. Comput. Sci. **247** (1– 2), 191–212 (2000) 

57. Ognjanovi´c, Z., Perovi´c, A., Raškovi´c, M.: Logics with the qualitative probability operator. Logic J. IGPL **16** (2), 105–120 (2008) 

58. Ognjanovi´c, Z., Doder, D., Markovi´c, Z.: A branching time logic with two types of probability operators. In: Benferhat, S., Grant, J. (eds.) Fifth International Conference on Scalable Uncertainty Management SUM-2011, October 10 - 12, 2011, Dayton, Ohio, USA. Lectuer Notes in Computer Science, vol. 6929, pp. 219–232. Springer (2011) 

7 Related Work 

200 

59. Ognjanovi´c, Z., Markovi´c, Z., Raškovi´c, M., Doder, D., Perovi´c, A.: A propositional probabilistic logic with discrete linear time for reasoning about evidence. Ann. Math. Artif. Intell. **65** (2–3), 217–243 (2012) 

60. Paris, J.: The Uncertain Reasoner’s Companion: A Mathematical Perspective. Cambridge University Press, Cambridge (2006) 

61. Perovi´c, A.: Some applications of the formal method in set theory, model theory, probabilistic logics and fuzzy logics. Ph.D. thesis (in Serbian). University of Belgrade (2008). http://elibrary. matf.bg.ac.rs/bitstream/handle/123456789/100/phdAleksandarPerovic.pdf?sequence=1 

62. Perovi´c, A., Ognjanov´c, Z., Raškovi´c, M., Markovi´c, Z.: How to restore compactness into probabilistic logics? In: Proceedings of the 11th European Conference. JELIA 2008, Dresden, Germany, September 28-October 1, 2008. Lecture Notes in Computer Science, vol. 5293, pp. 338–348. Springer, Berlin (2008) 

63. Perovi´c, A., Ognjanov´c, Z., Raškovi´c, M., Markovi´c, Z.: A probabilistic logic with polynomial weight formulas. In: Hartmann, S., Kern-Isberner, G. (eds.) Proceedings of the Fifth International Symposium Foundations of Information and Knowledge Systems, FoIKS 2008, Pisa, Italy, 11–15 February 2008. Lecture Notes in Computer Science, vol. 4932, pp. 239 – 252. Springer (2008) 

64. Raškovi´c, M., Ognjanovi´c, Z.: Some propositional probabilistic logics. In: Kovaˇcevi´c-Vujiˇci´c, V., Mijajlovi´c, Ž. (eds.) Proceedings of the Kurepa’s Symposium 1996, Belgrade, pp. 83–90. Scientific review 19-20 (1996) 

65. Raškovi´c, M., Ognjanovi´c, Z., Markovi´c, Z.: A logic with conditional probabilities. In: Proceedings of the JELIA 2004. Lecture Notes in Computer Science, vol. 3229, pp. 226–238. Springer (2004) 

66. Raškovi´c, M., Markovi´c, Z., Ognjanovi´c, Z.: A logic with approximate conditional probabilities that can model default reasoning. Int. J. Approx. Reason. **49** (1), 52–66 (2008) 

67. Segerberg, K.: Qualitative probability in a modal setting. In: Fenstad, E. (ed.) Proceedings 2nd Scandinavian Logic Symposium, pp. 341–352. North-Holland, Amsterdam (1971) 

68. Segerberg, K.: A model existence theorem in infinitary propositional modal logic. J. Philos. logic **23** , 337–367 (1994) 

69. Sundholm, G.: A completeness proof for an infinitary tense-logic. Theoria **43** , 47–51 (1977) 

70. van der Hoeck, W.: Some consideration on the logics _PF D_ . In: Voronkov, A. (ed.) Proceeding of the 2nd Russian Conference on Logic ProgrammingLogic Programming, 1991. Lecture Notes in Computer Science, vol. 592, pp. 474–485. Springer, Berlin (1992) 

71. van der Hoeck, W.: Some consideration on the logics _PF D_ . J. Appl. Non-Class. Logics **7** (3), 287–307 (1997) 

72. Zhou, C.: A complete deductive system for probability logic. J. Logic Comput. **19** (6), 1427– 1454 (2009) 

73. Zhou, C.: Probability logic of finitely additive beliefs. J. Logic Lang. Inf. **19** (3), 247–282 (2010) 

## **Appendix A General Notions** 

## **A.1 Formal Axiom Systems** 

In general, a formal system consists of syntax and semantics (interpretation, meaning). Strictly speaking, it may be argued that only the syntax constitutes the formal system. However, no one is constructing a formal system without having in mind some intended interpretation, so we consider it reasonable to treat semantics as a part of a formal system. 

## _**A.1.1 Syntax**_ 

Syntax consists of language and derivation apparatus. 

## **A.1.1.1 Language** 

Language consists of: symbols (alphabet) and formation rules. 

Usually, we have several types of symbols, including at least one type of symbols for variables. We may have symbols for operations, relations, constants, logical connectives, brackets, comma, etc. For symbols, we may use any kind of objects. The only restriction is that a symbol should not be a sequence of some other symbols, as this would prevent the unique readability of expressions. 

While in natural languages the acceptable words are given as a list in a dictionary and grammar prescribes what acceptable sentences are, here we have formation rules which define how different kinds of expressions are to be built as sequences of symbols. There is always at least one type of expressions—formulas. There are two approaches to defining a language. When the main concern is proving theorems about the syntax (so-called meta-theorems), we try to keep the number of symbols and expressions to a minimum. As meta-theorems are usually proved by induction on 

© Springer International Publishing AG 2016 Z. Ognjanovi´c et al., _Probability Logics_ , DOI 10.1007/978-3-319-47012-2 

201 

Appendix A: General Notions 

202 

the length or complexity of expressions, this reduces the number of clauses, i.e., simplifies the proofs. The price to pay is poor readability. For example, in propositional logic we may have many logical connectives: 

- ¬ (not), 

- ∧ (and), 

- ∨ (or), 

- → (implies), 

- ↔ (is equivalent). 

They may all be replaced by a single one, e.g.: 

- ↑ (nand, not and) 

from which all others may be defined, but the formulas become unreadable. As in this book our main concern is readability, and most meta-theorems have already been proved in journal papers, we shall avoid this practice and try to use a more standard notation. 

## **A.1.1.2 Derivation Apparatus** 

Derivation apparatus consists of Axioms and Inference (derivation) rules. Axioms are just some chosen formulas. They can be given as an explicit list or as some schemas for constructing formulas of a certain shape: axiom schemata. Inference rules are relations on the set of formulas, i.e., an inference rule is a set of _n_ + 1-tuples of formulas ( _n_ ∈ N), where first _n_ formulas are called premises and the last formula is called the conclusion (consequence). 

From axioms, using inference rules, we get theorems (provable formulas). Each theorem has a proof (derivation) which is a sequence of formulas such that each formula in the sequence is either an axiom or is obtained as a consequence of some inference rule from some previous formulas in the sequence, and the last formula in the sequence is our theorem. The proofs are usually finite, but in this book we allow also infinitary inference rules, where the number of premises is infinite, and, consequently, the proofs will be infinite sequences, in a form of a denumerable ordinal (see Chap. 3). 

We say that an axiom system is finitary, if: 

- the set of axiom schemata is recursive[1] (i.e., for every formula it is decidable whether it is an axiom instance), and 

- relations representing inference rules are recursive (i.e., for a given _n_ + 1-tuple of formulas it is decidable whether it belongs to the relation). 

Syntactic consequence relation, denoted by ⊢, is a generalization of provability. We say that a formula _α_ is a syntactic consequence of a set of formulas _T_ , denoted by _T_ ⊢ _α_ , if there is a proof of _α_ which, in addition to axioms, uses also formulas from _T_ . In other words: 

- 1The set of axiom schemata can be finite or infinite (in which case it must be effectively specifiable). 

Appendix A: General Notions 

203 

- _T_ ⊢ _α_ iff there is a sequence of formulas such that for each of the formulas in the sequence either: 

- It is an axiom. 

- It belongs to _T_ . 

- It is obtained from some previous formulas in the sequence using one of the inference rules, and 

- the last formula in the sequence is _α_ . 

## _**A.1.2 Semantics**_ 

Semantics provides an interpretation (meaning) for the syntax. We may have informal semantics, but here we are interested in the formal ones, which are usually some mathematical theories or constructions. For a given syntax, we may have different semantics, but also quite different syntaxes may have essentially the same semantics. 

First, we must interpret the language. The interpretation of symbols will be in some set which we call the universe of interpretation. Symbols for variables are interpreted as ranging over this set and, e.g., an operation symbol is interpreted as an operation on the elements of the universe, etc. Then, the expressions of the language are interpreted in the universe. In particular, formulas are interpreted as sentences about the elements of the universe. 

This interpretation has to be such that axioms are interpreted as true sentences and inference rules preserve truth, i.e., from true premises they derive true conclusion. In this case, we say that the interpretation is sound and that the given universe with its structure is a model. 

Another important property of this pair syntax–semantics, is called (weak) completeness: 

- if every sentence true in all models can actually be derived from axioms. 

In this sense, we have interpreted a syntactic notion of provability by a semantic notion of truth. 

Similarly, corresponding to the notion of syntactic consequence, _T_ ⊢ _α_ , there is a notion of “semantic consequence”, _T_ |= _α_ , defined by: 

- _T_ |= _α_ iff every model for all formulas from _T_ , is a model for _α_ . 

The best agreement between a given syntax and a given semantics is when these two consequence relations coincide and then we say that the syntax is strongly complete for the semantics. 

Thisrelationcan,dually,beexpressedintermsofasyntacticnotionofconsistency: we say that a set of formulas is consistent, if we cannot derive a contradiction from it. 

Strong completeness is equivalent to the following statement: 

- A set of formulas is consistent iff it has a model. 

Appendix A: General Notions 

204 

## **A.2 Propositional Calculus** 

Propositional (or Sentential) calculus is one of the simplest formal theories. 

## _**A.2.1 Language**_ 

The symbols of the language are: 

- denumerable set of primitive propositions (propositional variables) _φ_ = { _p, q, r, . . ._ }, 

- classical propositional connectives ¬, and ∧, and 

- auxiliary symbols: parentheses _(_ and _)_ . 

There is only one kind of expressions—formulas—which are defined by: 

1. Primitive propositions are formulas. 

2. If _α_ and _β_ are formulas, so are ¬ _α_ and _(α_ ∧ _β)_ . 

3. Formulas are obtained only by a finite number of applications of rules (1) and (2). 

We immediately introduce the following abbreviations: 

- _(α_ ∨ _β)_ stands for ¬ _(_ ¬ _α_ ∧¬ _β)_ , 

- _(α_ → _β)_ stands for _(_ ¬ _α_ ∨ _β)_ , and 

- _(α_ ↔ _β)_ stands for ( _α_ → _β)_ ∧ _(β_ → _α)_ . 

If _α_ is a formula then the set Subf _(α)_ of subformulas of _α_ is defined recursively: 

- _α_ ∈ Subf _(α)_ , 

- if ¬ _β_ ∈ Subf _(α)_ , then _β_ ∈ Subf _(α)_ , and 

- if _β_ ∧ _γ_ ∈ Subf _(α)_ , then _β, γ_ ∈ Subf _(α)_ . 

We write len _(α)_ to denote the length of (or size) of _α_ , assuming a reasonably succinct encoding. If we denote the cardinality (the number of elements) of a set _T_ by | _T_ |, then: 

|Subf _(α)_ | ≤ len _(α)._ 

## _**A.2.2 Derivation Apparatus**_ 

An axiom system _AxL P_ for propositional calculus _L P_ is given by the following axiom schemas: 

1. _α_ → _(β_ → _α)_ 

2. _(α_ → _(β_ → _γ ))_ → _((α_ → _β)_ → _(α_ → _γ ))_ 

3. _(_ ¬ _α_ →¬ _β)_ → _(β_ → _α)_ 

205 

Appendix A: General Notions 

and the inference rule Modus Ponens (MP): 

1. From _α_ and _α_ → _β_ infer _β_ . 

The rule MP can be also represented as follows: 

**==> picture [33 x 30] intentionally omitted <==**

Note that the formulas that appear above are schema formulas. They represent an infinite number of “real” formulas that can be obtained by systematic replacing schema formulas by concrete formulas. For example, instances of the first axiom are: 

- _p_ → _( p_ → _p)_ (both _α_ and _β_ are replaced by the primitive proposition _p_ ), and 

- _p_ → _(q_ → _p)_ ( _α_ is replaced by _p_ and _β_ by the _q_ ), etc. 

As an example, we give a formal proof of the theorem _α_ → _α_ for an arbitrary formula _α_ , which is a sequence of five formulas. On the right-hand side we provide comments. 

1 _. (α_ → _((α_ → _α)_ → _α))_ → _((α_ → _(α_ → _α))_ → _(α_ → _α)) (_ Axiom 2 _)_ 2 _. α_ → _((α_ → _α)_ → _α) (_ Aksiom 1 _)_ 3 _. (α_ → _(α_ → _α))_ → _(α_ → _α) (_ MP from _(_ 1 _), (_ 2 _))_ 4 _. α_ → _(α_ → _α) (_ Aksiom 1 _)_ 5 _. α_ → _α ((_ MP from _(_ 3 _), (_ 4 _))_ 

## _**A.2.3 Semantics**_ 

The intended informal interpretation of this formal theory is that variables denote some propositions or sentences for which we assume only that they are either true or false. The connectives are interpreted as intuitive logical operations: “not” and “and”. The main formal interpretation is the two-element Boolean algebra of True and False or 1 and 0. The universe in which we interpret variables is {0 _,_ 1} and connectives are interpreted as operations on that set given by the usual truth tables. 

|_α_|_β_|¬_α_|_α_∧_β_|
|---|---|---|---|
|1|1|0|1|
|1|0|0|0|
|0|1|1|0|
|0|0|1|0|



For any assignment of values 0 or 1 to variables, we can calculate, in a unique way, the value of any formula. We say that the classical propositional connectives 

206 

Appendix A: General Notions 

of _L P_ are truth-functional. On the other hand, in this book we consider probability and modal operators that are not truth-functional, i.e., in the general case it is not possible to calculate truth values of formulas from truth values of subformulas. 

A formula that gets the value 1 for each assignment is called a tautology. 

Another interpretation, offered by Boole himself, is a Boolean algebra of subsets of some set. If _p_ denotes some proposition, its interpretation will be the set of all cases (possible worlds) in which this proposition is true. The interpretation of connectives is naturally the intersection for ∧ (as the set of cases when both propositions are true), and for ¬ the complement with respect to the set of all cases (possible worlds)— which is the universe here. This interpretation is well suited for probabilistic logic: the probability of a proposition will be the measure of its interpretation. When the number of possible cases is finite, this reduces to the familiar fraction: the number of positive cases divided by the number of all possible cases. 

## _**A.2.4 Completeness Proof**_ 

The weak completeness theorem proves that the set of tautologies coincides with the set of theorems of the formal system. The strong completeness theorem proves that an arbitrary (possibly infinite) set of formulas _T_ is consistent if and only if it has a model, i.e., there is an assignment of values 0 and 1 to variables so that each formula from the set _T_ gets value 1. 

The main steps in proving strong completeness of the axiom system _AxL P_ with respect to the above-mentioned formal interpretations are: 

- Soundness: every instance of axioms schemata is a tautology, while applications of the inference rule MP on tautologies derive tautologies (i.e., MP preserves the validity). 

- Deduction theorem: if _T_ is a set of formulas and _α_ and _β_ are formulas, then 

_T_ ∪{ _α_ } ⊢ _β_ iff _T_ ⊢ _α_ → _β._ 

- Lindenbaum’s theorem – every consistent set _T_ of formulas can be extended to a maximal consistent set _T_ (for every formula _α_ , _T_ contains either _α_ or ¬ _α_ ) in the following way: let _α_ 0, _α_ 1, …be a list of all propositional formulas; a sequence _(Ti )i_ ∈N of consistent extensions of _T_ is constructed such that _T_ 0 = _T_ , _Ti_ +1 = _Ti_ ∪{ _αi_ }, if _Ti_ ∪{ _αi_ } is consistent, otherwise _Ti_ +1 = _Ti_ ∪{¬ _αi_ }; _T_ =[�] _i[T][i]_[,] 

- Construction of a model for a consistent set _T_ of formulas: 

- an assignment _I_ to primitive propositions is defined such that _I ( p)_ = 1 iff _p_ ∈ _T_ , and 

- for every formula _α_ it can be proved that _I (α)_ = 1 iff _α_ ∈ _T_ . 

- Since all formulas from _T_ belongs to _T_ , _I_ is a model of _T_ . 

Appendix A: General Notions 

207 

Obviously, weak completeness is a consequence of strong completeness: 

- We want to prove: if |= _α_ , then ⊢ _α_ . 

- It is equivalent to: if ⊬ _α_ , then ̸|= _α_ , i.e., 

- if ¬ _α_ is consistent, then ¬ _α_ has a model, 

which follows from the strong completeness theorem. Furthermore, since the axiom system _AxL P_ is finitary, the strong completeness theorem implies another important property—compactness: 

- For every set _T_ of its formulas, _T_ has a model iff every finite subset of _T_ has a model. 

The point is that compactness follows from strong completeness just in case when logic is finitary. As we explain in this book, probabilistic logics are inherently noncompact, and we need some kind of infiniteness to obtain strongly complete axiomatizations (see Sect. 3.3). 

## **A.3 Object Language and Meta-Language** 

When we consider formal systems, two different languages are involved : 

- the formal language mentioned in Sect. A.1.1 is called the object language, and 

- the language used to talk about a formal system is called the meta-language. 

While the object language is very precise, as we describe above, the meta-language (although mathematized) is not always so formal. This division is also reflected when we consider statements: 

- theorems in a formal system are formulas in the object language, and their proofs are given the precise meaning of special sequences of formulas in the object language, while 

- theorems about properties of a formal system (e.g., the completeness theorem) are expressed and proved in the meta-language. 

In this book, different object languages are used for different probability logics. Usually, the classical propositional (or first order) language is extended with some probability operators, while different conditions restrict the formation rules, e.g., we consider formulas with(out) iterations of probability operators. 

## **A.4 Probability** 

If _W_ ̸= ∅, then _H_ is an algebra of subsets of _W_ , if _H_ ⊂ P _(W )_ such that: 

- _W_ ∈ _H_ , and 

- if _A, B_ ∈ _H_ , then _W_ \ _A_ ∈ _H_ and _A_ ∪ _B_ ∈ _H_ . 

Appendix A: General Notions 

208 

A function _P_ : _H_ →[0 _,_ 1] is a finitely additive probability measure, if the following conditions hold: 

• _P(W )_ = 1, and 

• _P(A_ ∪ _B)_ = _P(A)_ + _P(B)_ , whenever _A_ ∩ _B_ = ∅. 

For _W_ , _H_ and _P_ described as above, the triple ⟨ _W, H, P_ ⟩ is called a (finitely additive) probability space. 

We also say that an algebra _H_ is a _σ_ -algebra, if: 

•[�] _i_ ∈N _[A][i]_[∈] _[H]_[whenever] _[A][i]_[∈] _[H]_[for every] _[ i]_[∈][N][,] 

while a probability measure _P_ is _σ_ -additive, if: 

• _P(_[�] _i_ ∈N _[A][i][)]_[ =][ �] _i_ ∈N _[P][(][A][i][)]_[, whenever] _[A][i]_[∈] _[H]_[and] _[A][i]_[∩] _[A][ j]_[= ∅][for all] _[ i]_[̸=] _[j]_[.] 

In Kolmogorov’s approach the conditional probability of _B_ given _A_ is defined using the notion of probability: 

**==> picture [89 x 23] intentionally omitted <==**

for every _A_ such that _P(A) >_ 0. 

On the other hand, in the approach proposed by de Finetti, coherent conditional probability is the primitive notion. Let _W_ be a non empty set, _H_ an algebra of subsets of _W_ , and _H_[0] = _H_ \ {∅}. Then, _P_ : _H_ × _H_[0] →[0 _,_ 1], is a conditional probability if the following holds: 

- _P(A, A)_ = 1, for every _A_ ∈ _H_[0] , 

- _P(_ · _, A)_ is a finitely additive probability on _H_ for any given _A_ ∈ _H_[0] , and 

- _P(C_ ∩ _B, A)_ = _P(B, A)_ · _P(C, B_ ∩ _A)_ , for all _C_ ∈ _H_ and _A, B, A_ ∩ _B_ ∈ _H_[0] . 

## **Index** 

## **A** 

Abadi, 110, 192 Abduction, 45 Adams, 62, 196 Additive group, 5 Additivity, 30, 41, 43, 51, 65, 82 finite, 12, 53, 55, 57, 66, 79, 86, 95, 112, 126, 146, 154, 166, 208 finitely additive probability measure, 116 non-additivity, 27, 28, 35, 62 rule, 67 _σ_ , 4, 13, 14, 53, 56, 58, 63, 65, 66, 81, 95, 96, 194, 208 Alechina, 188 Algebra, 112, 207 Boolean, 63, 206 Heyting algebra, 153 of subsets, 79, 91, 92, 95, 116, 126 _σ_ , 63, 66, 67, 208 Alphabet, 201 Amati, 188 Approximate conditional probability, 156 default, 173 Archimedean axiom, 83 property, 65, 85 rule, 82, 114 Argumentation, 184 Aristotle, 20 Ars Conjectandi, 24 Assignment, 205, 206 Atom, 67, 81, 97, 100–102, 144, 169, 183 measure, 97 Atomic formula, 1, 51, 65, 111, 161, 184 Aumann, 193 

Axiom, 1, 8, 26, 67, 202 Archimedean, 83 continuity, 59 continuity at 0, 65 _�_ 0-collection, 8 _�_ 0-separation, 8 empty set, 8 equivalence, 50 extensionality, 8 finitary system, 2 infinity, 8 instance, 82, 83 _K_ , 10, 38, 88 monotonicity, 65, 191 necessitation, 65 of choice, 8 ordered pair, 8 powerset, 8 probability, 13, 55, 68, 83 regularity, 6, 8 schema, 3, 9, 82 Segerberg, 68 union, 8 Axiom system, 1, 4, 14, 50, 55, 68, 86, 201 _AxL PC P_ 2[0 _,_ 1]Q _(ε),_ ≈ , 157 _AxLFOP_ 1 , 113, 114 _AxLPP_ LTL1 , 127 _AxL P P_ 2 , 82, 86, 93, 96 _AxAXL P P L_ Q _p_ 2 , _,_ 161⪯ , 151 strongly complete, 7 finitary system, 3, 84 infinitary system, 13, 83 strongly complete, 86 weakly complete, 67, 68, 86 Axiomatization, 9, 12, 54 

© Springer International Publishing AG 2016 Z. Ognjanovi´c et al., _Probability Logics_ , DOI 10.1007/978-3-319-47012-2 

209 

Index 

210 

classical, 13 complete, 9 finitary, 2, 3, 84–86 Hamblin, 67 infinitary, 13 Keisler’s logic, 65 Kolmogorov, 11, 48, 58, 60 modal logic, 9 not complete, 26 probability, 58, 61, 65, 67 Reichenbach, 54–56 strongly complete, 2, 85, 86 weakly complete, 85 

## **B** 

Bacchus, 189 Banach space, 159 Barcan formula, 118 Barwise, 7, 62 Basic probability formula, 78, 156, 179, 190 Basic weight formula, 99, 104 Bayes, 32 Bernoulli, 24 Big-stepped probability, 183, 195 Bolzano, 37 Boole, 40, 46, 68 Borel, 51, 57 Branching time logic, 12, 125 Burgess, 67, 194 

## **C** 

Canonical model, 87, 91, 93, 95, 129, 139, 157 weak, 95 Cantelli, 58 Carathéodory, 56 theorem, 95, 96 Cardano, 20 Cardinal infinite, 8 Cardinality, 6, 57 Carnap, 4, 50, 63 Compactness, 2, 11, 84, 86, 127 non-compactness, 3, 77, 84, 85, 194 theorem, 2, 5, 84, 95, 136 theorem of Barwise, 8, 66, 140 Completeness, 11, 12, 14, 86, 92, 128 incompleteness theorem, 3 _LFOP_ 1 _,_ Meas, 116 _LFOP_ 1 _,_ Meas _,_ Neat, 117 _LFOP_ 1 _,_ Meas _,σ_ , 117 _LPFOP_ 1 _,_ Meas _,_ All, 117 

_LPP_[LTL] 1 _,_ Meas[,][ 130] _L P PL P P_ 22 _[I] ,,_ MeasMeas[,] ,[ 154] 93 _L P P_ 2 _,_ Meas _,_ All, 95 _L P P_ 2 _,_ Meas _,_ Neat, 96 _L P P_ 2 _,_ Meas _,σ_ , 95 proof, 13, 48, 66, 68, 95 strong, 2, 3, 5, 13, 84, 85, 93, 95, 96, 116, 117, 128, 130, 158 theorem, 1, 66, 84, 87, 93, 206 weak, 1, 5, 67, 84 Complexity, 3, 11, 13, 130 PSAT, 3, 97 Conditional probability, 12, 19, 29, 31, 33, 36–38, 40, 41, 43–45, 50, 53, 59, 107, 196, 208 approximate, 7, 13, 14, 156, 166 coherent, 13 de Finetti, 13, 156, 208 Kolmogorov, 12, 156, 208 operator, 14 Conditionals, 43, 196 Consequence, 11, 93 necessary, 40 probability, 64 probability of, 23 relation, 1, 11, 56, 64, 166, 202 semantical, 1, 2, 81, 116, 203 syntactical, 1, 2, 83, 116, 202 Consistency, 3, 8, 50, 52 Consistent belief, 52 formal system, 3 formula, 1 maximal set, 84, 87, 90, 94, 206 set of formulas, 2, 64, 66, 84, 85, 87, 89, 93, 95, 96 Cournot, 40, 54 Cox David, 62 Richard, 61 

## **D** 

De Finetti, 52, 156, 193, 208 De Moivre, 29 De Morgan, 38 Decidability, 3, 7, 9, 11–13, 64, 67, 68, 86, 121, 122, 128, 142, 168 _L P P_ 2 _[I] ,_ Meas[,][ 154] _LPP_[LTL] 1 , 130 propositional probability logic, 2 PSAT, 3, 13, 77, 97, 124, 154 

Index 

211 

Decision procedure, 168 probability logic, 2, 41 Deduction, 26, 44, 45, 83 theorem, 87, 93, 94, 96, 206 Deductive logic, 48 Deductive system, 55 Deductively closed set, 84, 90, 91 Default, 14, 195 reasoning, 9, 14, 20, 107, 165 rule, 166, 183 Dempster, 62, 197 Dirac, 62 Disjunctive normal form, 97, 100, 101, 103, 104, 168 complete, 81, 100 Domain, 12, 63 constant, 13, 113 first-order, 64, 111 

_L P P_ 2, 78–81 probability, 64, 78 _�_ 1, 4 Free variable, 37, 63–65 Frege, 47 Friedman, 195 Frisch, 192 Function symbol, 5 Fuzzy logic, 193, 197 

## **G** 

Gabbay, 165 Gaifman, 63, 187 Gamble, 20, 25 problem, 20 Gentzen, 3, 194 Gödel, 3, 4, 8, 48, 62, 162 Godo, 193 Goldblatt, 193, 194 

## **E** 

_ε_ -semantics, 195, 196 Esteva, 193 Evidence, 27, 44, 48, 50, 51, 61, 68, 175 reasoning about, 14 total, 61 Expectation, 20, 21, 24, 31, 32, 50, 197 conditional, 66 mathematical, 52, 58 

## **F** 

Fagin, 189, 192 Fattorosi-Barnaba, 188 Fermat, 20 Fine, 62 Finite additivity, 77, 79, 86, 95 First-order calculus, 63 language, 51, 63, 64 logic, 2, 3, 5, 48, 65 modal models, 13 model, 65, 83 probability logic, 2, 13 probability quantifier, 83 structure, 5, 64 Forcing relation, 153 Formation rule, 201 Formula, 204 classical, 13, 78–81 _�_ 0, 4 finite, 2 infinitary, 5, 8 infinite, 4 

## **H** 

Haddawy, 192 Hailperin, 26, 28, 31, 34, 35, 38–41, 43, 50, 56, 62, 68, 196 Hajek, 193 Halpern, 110, 189, 191–193, 195–197 Hamblin, 66 Heifetz, 193 Henkin, 3, 62, 87, 94, 115, 189 Heuristics, 3, 13, 98 bee colony optimization, 107 genetic algorithms, 98 variable neighborhood search, 107 Hilbert, 4 space, 159 Hoover, 65 Huygens, 20 Hyperfinite model, 66 numbers, 6, 7 Hypertime interval, 6 

## **I** 

Implication, 46, 48, 51, 54 intuitionistic, 153 Łukasiewicz, 193 material, 9, 46, 196 probability, 54, 56 strict, 9, 46 Incompleteness theorem, 3 Inconsistency, 50, 84, 85 

Index 

212 

Inconsistent infinitary set of formulas, 94 set of formulas, 84, 85 Independence, 19, 31, 34, 38, 40, 41, 44, 162, 197 stochastical, 43 trials, 57 Induction, 43–45, 56 transfinite, 3, 87 Inference, 1, 34, 39, 46, 48, 51, 54 Archimedean rule, 114 generalization, 114 infinitary rule, 4, 5, 13, 23, 83, 86, 94, 151, 194, 202 necessary, 27, 39 necessitation rule, 10, 114 plausible, 61 probabilistic, 39, 61 _Q F_ -rule, 141 rule, 1, 3, 10, 14, 38, 82, 83, 202 rule of induction, 55 uncertain, 34 Infinitesimal, 4, 6, 7, 14, 23, 47, 64, 167, 195 Interpretation, 203 argument, 26 probability, 20, 44, 48, 52, 54, 61 for modal operators, 188 of conditionals, 196 propositional, 80, 91 sylogism, 46 Intuitionistic implication, 153 Intuitionistic logic, 2, 12, 14, 152 _L P P_ 2 _[I] ,_ Meas[,][ 152] 

## **J** 

Jaynes, 61 

## **K** 

Keisler, 11, 62, 64, 83, 110, 189 Keynes, 48, 49, 51, 52, 54, 159 Knowledge, 22, 24, 39, 49, 162, 192, 194 common, 162 mathematical, 47 partial, 41 uncertain, 68, 107 updating, 60 Kolmogorov, 11, 12, 40, 48, 58, 63, 156, 208 Kraus, 166, 195 Krauss, 63 Kripke, 10, 62, 121 first-order models, 13 

models, 2, 10, 13, 67, 83, 118, 126, 152, 153, 188, 191 

**L** 

_λ_ -calculus, 162 Lambert, 33 Language, 201 analysis, 47 arithmetic, 4 countable, 2, 80 finite, 2, 66 first-order, 5, 51, 64 formal, 1, 9, 14, 23, 80, 85, 87 infinitary, 5, 63, 64 meta, 207 meta-level, 11, 56 modal, 9, 11 object, 207 object-level, 2, 11, 56, 86 probability, 11, 12, 78 propositional, 9 symbolic, 40, 41 Laplace, 35 Lehmann, 166, 195 Leibnitz, 21 Likelihood, 45 Lindenbaum’s theorem, 87, 90, 94, 115, 206 Linear programming, 43, 68, 69, 99 Linear system, 13, 97, 98, 100, 101 Linear time logic, 12, 125 Linear weight formula, 13 Loeb, 7 measure, 7 process, 66 Logic branching time, 3, 125 classical, 2, 3, 12, 49 deductive, 48 finitary, 12, 66 first order probability logic _LFOP_ 1, 110 first-order, 2, 3, 5, 12, 48, 67 infinitary, 5, 12, 64, 65, 194 intuitionistic, 152 _L_ A _P_ , 65 _LFOP_ 1, 110 linear time, 3, 125 _L ω_ 1 _ω_ , 5, 8, 9, 63 _L ω P_ , 64 _L ω_ 1 _P_ , 64 _L PC P_ 2[[][0] _[,]_[1][]][Q] _[(ε)][,]_[≈] , 156, 168 _LPP_ 1, 122 _L P P_ 2, 78 

Index 

213 

_L P P_ 2 _[A][,ω]_[1] _[,]_[Fin] , 137 _L P P_ 2[Fr] _[(][n][)]_ , 135 _L P PL P P_ 22 _[I] ,,_ Meas _P,Q,_[,] _O_[ 152] , 141 _L P P_ 2 _,_ ⪯, 151 _LPP_[LTL] 1 , 125 _L_ Q _p_ , 160 many-valued, 46 mathematical, 1, 11, 14, 48 modal, 3, 9, 46, 66, 67, 82, 87, 118 non-compact, 3, 194 _PK_ , 68 Port-Royal, 21, 24 probability, 2, 3, 11, 12, 21, 22, 24, 33, 37–39, 41, 43, 44, 46, 48–51, 54, 62, 64, 77, 118 propositional, 2, 12, 46, 82, 83, 86, 204 _PW F_ , 158 spatiotemporal, 183 _S_ 5 _U_ , 67 temporal, 2, 3, 12, 125, 178, 194 Łukasiewicz, 193 

## **M** 

MacColl, 45 Magidor, 166, 195 Marchioni, 193 Measurable model, 13, 79, 117 set, 56 Megiddo, 189 Meier, 194 Meta-level, 11 language, 207 theorem, 201, 203, 206 Modal model, 13, 69, 153 operator, 2, 66, 188 Modal logic, 3, 9, 13, 46, 62, 66, 67, 118, 187 axiomatization, 9 infinitary, 194 _K_ , 9, 38, 68 _K D_ , 194 necessitation, 10 _PK_ , 68 _S_ 5, 67 _S_ 5 _U_ , 67 _T_ , 67 Model, 203 intuitionistic Kripke, 153 strong, 139 

weak, 138 Modus Ponens, 10, 82, 114, 205 Mongin, 193 Monotonicity, 64 cautious, 166 rational, 166 

## **N** 

Necessitation rule, 10, 65, 82, 114 Nilsson, 68, 187 Non-isolated type, 85 non-Archimedean, 85 Nonmonotonic reasoning, 165 Nonstandard analysis, 5–7 probability measure, 166, 183 universe, 6 NP-completeness, 97, 98, 190, 194 

## **O** 

Object-level, 11 language, 207 theorem, 201–203, 205 Operator □, 9, 10, 118, 194 ⃝, 126, 179 ⪯, 151 ≳, 67 U, 126, 179 _C P_ ≈ _r_ , 156, 166 _C P_ ≥ _s_ , 118, 156 _C P_ ≤ _s_ , 118, 156 necessity, 9 _Q F_ , 141 temporal, 126, 179 Ordinal, 3 countable, 83 infinite, 3 

## **P** 

Pacioli, 20 _p_ -adic norm, 160 numbers, 9, 12–14, 159, 180 Paris, 197 Partially ordered set, 3, 9, 11, 14 Pascal, 20 Peirce, 44 Plato, 20 Plausibility, 45, 61, 67, 195, 197 Plausible reasoning, 20, 61 

Index 

214 

Poincaré, 52 Pólya, 61 Polynomial weight formula, 3, 13, 158, 190 Popper, 61 Poretskiy, 46 Possibility measure, 197 Possible world, 1, 2, 10, 12, 13, 66, 67, 79, 110, 111, 117, 152, 153, 169, 191, 192, 194, 206 Primitive proposition, 10, 78, 204 Probability, 19, 21, 22, 101, 207 ⪯, 151 _σ_ additive, 4, 13, 53, 56, 58, 63, 65, 66, 81, 95, 96, 207 additive, 30, 53, 59 axiom, 67 axiomatization, 11, 48, 50, 55, 60, 61 best possible bounds, 68 boundaries, 28, 38, 43 coherent, 208 complex valued, 62 conditional, 7, 13, 14, 50, 196, 208 _C P_ ≈ _r_ , 156, 166 _C P_ ≥ _s_ , 118, 156 _C P_ ≤ _s_ , 118, 156 finitely additive, 55, 57, 66, 77, 79, 86, 95, 207 first-order logic, 2, 51, 65 iterations, 50 justification logics, 162 logic, 2, 3, 6, 11, 12, 22, 54, 62, 64, 78, 110, 118, 122, 125, 135, 137, 156, 158, 160, 168 lower bound, 34, 62, 82, 162 measurable model, 79, 154 measure, 2, 39, 79, 207 model, 10, 63, 65, 79, 112 negative, 62 non-additive, 27, 28, 35, 62 non-standard valued, 62, 85, 107, 166, 183 operator, 2, 10–12, 14, 66, 67, 78 optimal bounds, 11 plausability, 61 propositional logic, 2, 77 _Q F_ operator, 14 qualitative operator, 14, 67 quantifier, 64 range of, 4, 5, 9, 12 real-valued, 3, 65 space, 208 temporal, 33, 125 upper bound, 82, 162 

Proof, 202 finitary, 85 infinitary, 3 Propositional formula, 78, 204 PSAT, 3, 13, 98, 124, 189–191, 193 PSPACE, 130, 159, 195 Pucella, 193, 196 

## **Q** 

Quantifier _Px > r_ , 64 

## **R** 

Ramsey, 52 Rational monotonicity, 166 Recursive, 3, 4, 9, 14, 86 enumerable, 2 Reichenbach, 54 Rényi, 62 Retroduction, 45 Robinson, 5, 64 Rule default, 183 formation, 201 Inference, 82 inference, 202 infinitary, 83 of induction, 55 _ω_ , 4 Russell’s paradox, 48 **S** Satisfiability, 1–3, 37, 80 finite, 5, 77, 84 relation, 65, 79, 112 Savage, 61 Scott, 63, 194 Segerberg, 62, 67, 194, 195 Semantics, 1, 2, 10, 203 _ε_ -, 195, 196 _LFOP_ 1, 111 _LPP_[LTL] 1 , 126 _L P P_ 2, 79 Set _L P P_ 2 _[I] ,_ Meas[,][ 153] admissible, 4, 7, 138 countable, 57 hyperfinite, 6 unordered, 3, 9, 11, 14 Shafer, 27, 31, 33, 35, 62, 197 _σ_ 

215 

Index 

_σ_ -incomplete, 148 additive, 208 algebra, 208 Soundness, 1, 86, 206 Suppes, 61 Syntax, 201 _LFOP_ 1, 110 _L P P_ 2, 78 

## **T** 

Tarski, 4, 62, 64 Tartaglia, 20 Tautology, 10, 82, 206 Temporal logic, 125, 178, 194 Term, 111 probabilistic, 178 rigid, 113, 120 Theorem meta-, 201 object-, 202 Truth assignment, 63 Truth value of an _LFOP_ 1-formula, 112 Turing, 3 

## **U** 

Undecidability, 4, 13 Unsatisfiable, 2, 84 set of formulas, 85 

## **V** 

Valid formula, 1, 2, 80 Valuation, 10, 79 first order, 112 value of an _LFOP_ 1-term, 112 Van der Hoeck, 188 Venn, 43 Von Mises, 54 

## **W** 

Wigner, 62 World possible, 1, 2, 10, 12, 13, 66, 67, 79, 110, 111, 117, 152, 153, 169, 191, 192, 194 

