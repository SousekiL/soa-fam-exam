<!-- source: ACTEX FAM-S 2022.pdf | mistral ocr -->

<!-- section: Section 1 Review of Probability -->



<!-- page 16 -->

# Section 1

## Review of Probability

Basic Probability, Conditional Probability and Independence

A significant part of the FAM Exam involves probability and statistical methods applied to various aspects of loss modeling and model estimation. A good background in probability and statistics is necessary to fully understand the models used and the modeling that is done. In this section of the manual, we will review fundamental probability rules.

## 1.1 Basic Probability Concepts

### Sample point and probability space

A sample point is the simple outcome of a random experiment. The probability space (also called sample space) is the collection of all possible sample points related to a specified experiment. When the experiment is performed, one of the sample points will be the outcome. An experiment could be observing the loss that occurs on an automobile insurance policy during the course of one year, or observing the number of claims arriving at an insurance office in one week. The probability space is the “full set” of possible outcomes of the experiment. In the case of the automobile insurance policy, it would be the range of possible loss amounts that could occur during the year, and in the case of the insurance office weekly number of claims, the probability space would be the set of integers $\{0,1,2,\ldots\}$.

### Event

Any collection of sample points, or any subset of the probability space is referred to as an event. We say “event $A$ has occurred” if the experimental outcome was one of the sample points in $A$.

### Union of events $A$ and $B$

$A \cup B$ denotes the union of events $A$ and $B$, and consists of all sample points that are in either $A$ or $B$.

![img-0.jpeg](_assets/Section 1 Review of Probability/p16-i0-img-0.jpeg)
$A \cup B$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 17 -->

Section 1 Review of Probability

Union of events $A_{1}, A_{2}, \ldots, A_{n}$

$A_{1} \cup A_{2} \cup \cdots \cup A_{n} = \bigcup_{i=1}^{n} A_{i}$ denotes the union of the events $A_{1}, A_{2}, \ldots, A_{n}$, and consists of all sample points that are in at least one of the $A_{i}$'s. This definition can be extended to the union of infinitely many events.

Intersection of events $A_{1}, A_{2}, \ldots, A_{n}$

$A_{1} \cap A_{2} \cap \cdots \cap A_{n} = \bigcap_{i=1}^{n} A_{i}$ denotes the intersection of the events $A_{1}, A_{2}, \ldots, A_{n}$, and consists of all sample points that are simultaneously in all of the $A_{i}$'s.

![img-1.jpeg](_assets/Section 1 Review of Probability/p17-i0-img-1.jpeg)
$A \cap B$

Mutually exclusive events $A_{1}, A_{2}, \ldots, A_{n}$

Two events are mutually exclusive if they have no sample points in common, or equivalently, if they have empty intersection. Events $A_{1}, A_{2}, \ldots, A_{n}$ are mutually exclusive if $A_{i} \cap A_{j} = \emptyset$ for all $i \neq j$, where $\emptyset$ denotes the empty set with no sample points. Mutually exclusive events cannot occur simultaneously. Mutually exclusive events are also referred to as disjoint events.

Exhaustive events $B_{1}, B_{2}, \ldots, B_{n}$

If $B_{1} \cup B_{2} \cup \cdots \cup B_{n} = S$, the entire probability space, then the events $B_{1}, B_{2}, \ldots, B_{n}$ are referred to as exhaustive events.

Complement of event $A$

The complement of event $A$ consists of all sample points in the probability space that are not in $A$. The complement is denoted $A'$, $\overline{A}$, $A^c$, or $\sim A$ and is equal to $\{x : x \notin A\}$. When the underlying random experiment is performed, to say that the complement of $A$ has occurred is the same as saying that $A$ has not occurred.

Subevent (or subset) $A$ of event $B$

If event $B$ contains all the sample points in event $A$, then $A$ is a subevent of $B$, denoted $A \subset B$. The occurrence of event $A$ implies that event $B$ has occurred.

Partition of event $A$

Events $C_{1}, C_{2}, \ldots, C_{n}$ form a partition of event $A$ if $A = \bigcup_{i=1}^{n} C_{i}$ and the $C_{i}$'s are mutually exclusive.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 18 -->

1.1 Basic Probability Concepts
3

## DeMorgan's Laws

(i) $(A \cup B)' = A' \cap B'$: to say that $A \cup B$ has not occurred is to say that $A$ has not occurred and $B$ has not occurred. This rule generalizes to any number of events:

$$
\left(\bigcup_{i=1}^{n} A_i\right)' = (A_1 \cup A_2 \cup \cdots \cup A_n)' = A_1' \cap A_2' \cap \cdots \cap A_n' = \bigcap_{i=1}^{n} A_i'
$$

(ii) $(A \cap B)' = A' \cup B'$: to say that $A \cap B$ has not occurred is to say that either $A$ has not occurred or $B$ has not occurred (or both have not occurred). This rule generalizes to any number of events, $\left(\bigcap_{i=1}^{n} A_i\right)' = (A_1 \cap A_2 \cap \cdots \cap A_n)' = A_1' \cup A_2' \cup \cdots \cup A_n' = \bigcup_{i=1}^{n} A_i'$

## Indicator function for event $A$

The function $I_A(x) = \begin{cases} 1 &amp; \text{if } x \in A \\ 0 &amp; \text{if } x \notin A \end{cases}$ is the indicator function for event $A$, where $x$ denotes a sample point. $I_A(x)$ is 1 if event $A$ has occurred.

Some important rules concerning probability are given below. (i) $P[S] = 1$ if $S$ is the entire probability space (when the underlying experiment is performed, some outcome must occur with probability 1)

(ii) $P[\emptyset] = 0$ (the probability of no face turning up when we toss a die is 0)

(iii) If events $A_1, A_2, \ldots, A_n$ are mutually exclusive then

$$
P\left(\bigcup_{i=1}^{n} A_i\right) = P[A_1 \cup A_2 \cup \cdots \cup A_n] = P[A_1] + P[A_2] + \cdots + P[A_n] = \sum_{i=1}^{n} P[A_i] \tag{1.1}
$$

This extends to infinitely many mutually exclusive events.

(iv) For any event $A$, $0 \leq P[A] \leq 1$ and if $A \subset B$ then $P[A] \leq P[B]$

(v) For any events $A, B$ and $C$, $P[A \cup B] = P[A] + P[B] - P[A \cap B]$ \tag{1.2}

(vi) For any event $A$, $P[A'] = 1 - P[A]$ \tag{1.3}

(vii) For any events $A$ and $B$, $P[A] = P[A \cap B] + P[A \cap B']$ \tag{1.4}

(viii) For exhaustive events $B_1, B_2, \ldots, B_n$, $P\left(\bigcup_{i=1}^{n} B_i\right) = 1$ \tag{1.5}

If $B_1, B_2, \ldots, B_n$ are exhaustive and mutually exclusive, they form a partition of the entire probability space, and for any event $A$,

$$
P[A] = P[A \cap B_1] + P[A \cap B_2] + \cdots + P[A \cap B_n] = \sum_{i=1}^{n} P[A \cap B_i] \tag{1.6}
$$

(ix) "Percentage" and "proportion" are used as alternatives to "probability". For example, to say that the percentage or proportion of a group is of a certain type is $20\%$ is interpreted to mean that a randomly chosen person from the group has a $20\%$ probability of being of that type. This is the "long-run frequency" interpretation of probability. As another example, suppose that we are tossing a fair die. In the long-run frequency interpretation of probability, to say that the probability of tossing a 1 is $\frac{1}{6}$ is the same as saying that if we repeatedly toss the die, the proportion of tosses that are 1's will approach $\frac{1}{6}$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 19 -->

Section 1 Review of Probability

## 1.2 Conditional Probability and Independence of Events

- Conditional probability arises throughout the FAM Exam material. It is important to be familiar and comfortable with the definitions and rules of conditional probability.

### Conditional probability of event $A$ given event $B$

If $P[B] > 0$, then $P[A|B] = \frac{P[A \cap B]}{P[B]}$ is the conditional probability that event $A$ occurs given that event $B$ has occurred. By rewriting the equation we get $P[A \cap B] = P[A|B] \times P[B]$.

### Partition of a Probability Space

- Events $B_{1}, B_{2}, \ldots, B_{n}$ are said to form a partition of a probability space $S$ if

(i) $B_{1} \cup B_{2} \cup \dots \cup B_{n} = S$ and (ii) $B_{i} \cap B_{j} = \emptyset$ for any pair with $i \neq j$.

A partition is a disjoint collection of events which combines to be the full probability space.

A simple example of a partition is any event $B$ and its complement $B'$.

If $A$ is any event in probability space $S$ and $\{B_1, B_2, \ldots, B_n\}$ is a partition of probability space $S$, then

$$
P [ A ] = P [ A \cap B _ {1} ] + P [ A \cap B _ {2} ] + \dots + P [ A \cap B _ {n} ] = \sum_ {i = 1} ^ {n} P [ A | B _ {i} ] \times P [ B _ {i} ].
$$

A special case of this rule is $P[A] = P[A \cap B] + P[A \cap B']$ for any two events $A$ and $B$.

![img-2.jpeg](_assets/Section 1 Review of Probability/p19-i0-img-2.jpeg)

![img-3.jpeg](_assets/Section 1 Review of Probability/p19-i1-img-3.jpeg)

### Bayes rule and Bayes Theorem

For any events $A$ and $B$ with $P[A] > 0$, $P[B|A] = \frac{P[A|B] \times P[B]}{P[A]}$ (1.7)

If $B_{1}, B_{2}, \ldots, B_{n}$ form a partition of the entire sample space $S$ then

$$
P \left[ B _ {j} \mid A \right] = \frac {P \left[ A \cap B _ {j} \right]}{P [ A ]} = \frac {P \left[ A \mid B _ {j} \right] \times P \left[ B _ {j} \right]}{\sum_ {i = 1} ^ {n} P \left[ A \mid B _ {i} \right] \times P \left[ B _ {i} \right]} \quad \text{for each } j = 1, 2, \dots , n \tag {1.8}
$$

The values of $P[B_j]$ are called prior probabilities, and the value of $P[B_j|A]$ is called a posterior probability. This rule is very important in Bayesian credibility.

### Independent events $A$ and $B$

- If events $A$ and $B$ satisfy the relationship $P[A \cap B] = P[A] \times P[B]$, then the events are said to be independent or stochastically independent or statistically independent. The independence of (non-empty) events $A$ and $B$ is equivalent to

$$
P [ A | B ] = P [ A ] \quad \text{or} \quad P [ B | A ] = P [ B ].
$$

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 20 -->

1.2 Conditional Probability and Independence of Events
5

## Mutually independent events $A_{1}, A_{2}, \ldots, A_{n}$

The events are mutually independent if

(i) for any $A_{i}$ and $A_{j}$, $P[A_{i} \cap A_{j}] = P[A_{i}] \times P[A_{j}]$, and
(ii) for any $A_{i}$, $A_{j}$ and $A_{k}$, $P[A_{i} \cap A_{j} \cap A_{k}] = P[A_{i}] \times P[A_{j}] \times P[A_{k}]$, and so on for any subcollection of the events, including all events:

$$
P \left[ A _ {1} \cap A _ {2} \cap \dots \cap A _ {n} \right] = P \left[ A _ {1} \right] \times P \left[ A _ {2} \right] \times \dots \times P \left[ A _ {n} \right] = \prod_ {i = 1} ^ {n} P \left[ A _ {i} \right] \tag {1.9}
$$

## Some rules concerning conditional probability and independence

These can be verified in a fairly straightforward way from the definitions given above.

(i) $P[A \cup B] = P[A] + P[B] - P[A \cap B]$ for any events $A$ and $B$  (1.10)
(ii) $P[A \cap B] = P[B|A] \times P[A] = P[A|B] \times P[B]$ for any events $A$ and $B$  (1.11)
(iii) If $B_{1}, B_{2}, \ldots, B_{n}$ form a partition of the sample space $S$, then for any event $A$

$$
P [ A ] = \sum_ {i = 1} ^ {n} P [ A \cap B _ {i} ] = \sum_ {i = 1} ^ {n} P [ A | B _ {i} ] \times P [ B _ {i} ] \tag {1.12}
$$

As a special case, for any events $A$ and $B$, we have

$$
P [ A ] = P [ A \cap B ] + P [ A \cap B ^ {\prime} ] = P [ A | B ] \times P [ B ] + P [ A | B ^ {\prime} ] \times P [ B ^ {\prime} ] \tag {1.13}
$$

(iv) If $P[A_1 \cap A_2 \cap \dots \cap A_{n-1}] > 0$, then

$$
P \left[ A _ {1} \cap A _ {2} \cap \dots \cap A _ {n} \right] = P \left[ A _ {1} \right] \times P \left[ A _ {2} \mid A _ {1} \right] \times P \left[ A _ {3} \mid A _ {1} \cap A _ {2} \right] \times \dots \times P \left[ A _ {n} \mid A _ {1} \cap A _ {2} \cap \dots \cap A _ {n - 1} \right]
$$

(v) $P[A^{\prime}] = 1 - P[A]$ and $P[A^{\prime}|B] = 1 - P[A|B]$  (1.14)
(vi) if $A \subset B$ then $P[A|B] = \frac{P[A \cap B]}{P[B]} = \frac{P[A]}{P[B]}$, and $P[B|A] = 1$
(vii) if $A$ and $B$ are independent events then $A'$ and $B$ are independent events, $A$ and $B'$ are independent events, and $A'$ and $B'$ are independent events.
(viii) since $P[\emptyset] = P[\emptyset \cap A] = 0 = P[\emptyset] \times P[A]$ for any event $A$, it follows that $\emptyset$ is independent of any event $A$.

## Example 1.1.

Suppose a fair six-sided die is tossed. We define the following events:

$$
\begin{array}{l}
A = \text{"the number tossed is } \leq 3 \text{"} = \{1,2,3\}, \\
B = \text{"the number tossed is even"} = \{2,4,6\} \\
C = \text{"the number tossed is a 1 or a 2"} = \{1,2\} \\
D = \text{"the number tossed doesn't start with the letters 'f' or 't'"} = \{1,6\} \\
\end{array}
$$

The conditional probability of $A$ given $B$ is

$$
P [ A | B ] = \frac {P [ \{1 , 2 , 3 \} \cap \{2 , 4 , 6 \} ]}{P [ \{2 , 4 , 6 \} ]} = \frac {P [ \{2 \} ]}{P [ \{2 , 4 , 6 \} ]} = \frac {1 / 6}{1 / 2} = \frac {1}{3}.
$$

Events $A$ and $B$ are not independent, since $\frac{1}{6} = P[A \cap B] \neq P[A] \times P[B] = \frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$, or alternatively, events $A$ and $B$ are not independent since $P[A|B] \neq P[A]$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 21 -->

6
Section 1 Review of Probability

$P[A|C] = 1 \neq \frac{1}{2} = P[A]$, so that $A$ and $C$ are not independent.

$P[B|C] = \frac{1}{2} = P[B]$, so that $B$ and $C$ are independent.

(alternatively, $P[B \cap C] = P[\{2\}] = \frac{1}{6} = \frac{1}{2} \times \frac{1}{3} = P[B] \times P[C]$).

It is not difficult to check that both $A$ and $B$ are independent of $D$.

---

**IMPORTANT NOTE:**

The following manipulation of event probabilities arises from time to time:

$P[A] = P[A \cap B] + P[A \cap B'] = P[A|B] \times P[B] + P[A|B'] \times P[B']$

If we know the conditional probabilities for event $A$ given some other event $B$ and its complement $B'$, and if we know the (unconditional) probability of event $B$, then we can find the probability of event $A$. One of the important aspects of applying this relationship is the determination of the appropriate events $A$ and $B$.

---

**Example 1.2.** ☑ Urn I contains 2 white and 2 black balls and Urn II contains 3 white and 2 black balls. An Urn is chosen at random, and a ball is randomly selected from that Urn. Find the probability that the ball chosen is white.

**Solution.**

Let $B$ be the event that Urn I is chosen and $B'$ is the event that Urn II is chosen. The implicit assumption is that both Urns are equally likely to be chosen (this is the meaning of “an Urn is chosen at random”). Therefore, $P[B] = \frac{1}{2}$ and $P[B'] = \frac{1}{2}$. Let $A$ be the event that the ball chosen in white. If we know that Urn I was chosen, then there is $\frac{1}{2}$ probability of choosing a white ball (2 white out of 4 balls, it is assumed that each ball has the same chance of being chosen); this can be described as $P[A|B] = \frac{1}{2}$.

In a similar way, if Urn II is chosen, then $P[A|B'] = \frac{3}{5}$ (3 white out of 5 balls). We can now apply the relationship described prior to this example.

$P[A \cap B] = P[A|B] \times P[B] = \frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$, and

$P[A \cap B'] = P[A|B'] \times P[B'] = \frac{3}{5} \times \frac{1}{2} = \frac{3}{10}$. Finally,

$P[A] = P[A \cap B] + P[A \cap B'] = \frac{1}{4} + \frac{3}{10} = \frac{11}{20}$.

The order of calculations can be summarized in the following table.

|  A  |   |
| --- | --- |
|  $$B$$ | 1. $P[A \cap B] = P[A|B] \times P[B]$  |
|  $$B$$ | 2. $P[A \cap B'] = P[A|B'] \times P[B']$  |
|   | 3. $P[A] = P[A \cap B] + P[A \cap B']$  |

☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 22 -->

1.2 Conditional Probability and Independence of Events
7

Example 1.3. ☐ Urn I contains 2 white and 2 black balls and Urn II contains 3 white and 2 black balls. One ball is chosen at random from Urn I and transferred to Urn II, and then a ball is chosen at random from Urn II. The ball chosen from Urn II is observed to be white. Find the probability that the ball transferred from Urn I to Urn II was white.

**Solution.**

Let $B$ denote the event that the ball transferred from Urn I to Urn II was white and let $A$ denote the event that the ball chosen from Urn II is white. We are asked to find $P[B|A]$.

From the simple nature of the situation (and the usual assumption of uniformity in such a situation, meaning all balls are equally likely to be chosen from Urn I in the first step), we have

$P[B] = \frac{1}{2}$ (2 of the 4 balls in Urn I are white), and $P[B'] = \frac{1}{2}$.

If the ball transferred is white, then Urn II has 4 white and 2 black balls, and the probability of choosing a white ball out of Urn II is $\frac{2}{3}$; this is $P[A|B] = \frac{2}{3}$.

If the ball transferred is black, then Urn II has 3 white and 3 black balls, and the probability of choosing a white ball out of Urn II is $\frac{1}{3}$; this is $P[A|B'] = \frac{1}{3}$.

All of the information needed has been identified. We do calculations in the following order:

1. $P[A \cap B] = P[A|B] \times P[B] = \frac{2}{3} \times \frac{1}{2} = \frac{1}{3}$
2. $P[A \cap B'] = P[A|B'] \times P[B'] = \frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$
3. $P[A] = P[A \cap B] + P[A \cap B'] = \frac{1}{3} + \frac{1}{4} = \frac{7}{12}$
4. $P[B|A] = \frac{P[B \cap A]}{P[A]} = \frac{1/3}{7/12} = \frac{4}{7}$

☐

Example 1.4. ☐ Three dice have the following probabilities of throwing a "six": $p, q, r$, respectively. One of the dice is chosen at random and thrown (each is equally likely to be chosen). A "six" appeared. What is the probability that the die chosen was the first one?

**Solution.**

The event "a 6 is thrown" is denoted by "6"

$$
P[\text{die } 1 | "6"] = \frac{P[(\text{die } 1) \cap ("6")]}{P["6"]} = \frac{P["6"][\text{die } 1] \times P[\text{die } 1]}{P["6"]} = \frac{p \times \frac{1}{3}}{P["6"]}
$$

But

$$
\begin{aligned}
P["6"] &amp;= P[("6") \cap (\text{die } 1)] + P[("6") \cap (\text{die } 2)] + P[("6") \cap (\text{die } 3)] \\
&amp;= (P["6"][\text{die } 1] \times P[\text{die } 1]) + (P["6"][\text{die } 2] \times P[\text{die } 2]) + (P["6"][\text{die } 3] \times P[\text{die } 3]) \\
&amp;= \left(p \times \frac{1}{3}\right) + \left(q \times \frac{1}{3}\right) + \left(r \times \frac{1}{3}\right) = \frac{p + q + r}{3}
\end{aligned}
$$

So,

$$
P[\text{die } 1 | "6"] = \frac{p \times \frac{1}{3}}{P["6"]} = \frac{p \times \frac{1}{3}}{(p + q + r) \times \frac{1}{3}} = \frac{p}{p + q + r}
$$

☐

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 23 -->

8
Section 1 Preliminary Review - Probability

# Section 1 Problem Set

## Preliminary Review - Probability

1. ☐ A survey of 1000 people determines that 80% like walking and 60% like biking, and all like at least one of the two activities. How many people in the survey like biking but not walking?

(A) 0
(B) 0.1
(C) 0.2
(D) 0.3
(E) 0.4

2. ☐ A life insurer classifies insurance applicants according to the following attributes:

$M$ - the applicant is male

$H$ - the applicant is a homeowner

Out of a large number of applicants the insurer has identified the following information:

40% of applicants are male, 40% of applicants are homeowners and

20% of applicants are female homeowners.

Find the percentage of applicants who are male and do not own a home.

(A) 0.1
(B) 0.2
(C) 0.3
(D) 0.4
(E) 0.5

3. ☐ Let $A, B, C$ and $D$ be events such that $B = A'$, $C \cap D = \emptyset$, and

$$
P[A] = \frac{1}{4}, \quad P[B] = \frac{3}{4}, \quad P[C|A] = \frac{1}{2}, \quad P[C|B] = \frac{3}{4}, \quad P[D|A] = \frac{1}{4}, \quad P[D|B] = \frac{1}{8}
$$

Calculate $P[C \cup D]$.

(A) $\frac{5}{32}$
(B) $\frac{1}{4}$
(C) $\frac{27}{32}$
(D) $\frac{3}{4}$
(E) 1

4. ☐ You are given that $P[A] = 0.5$ and $P[A \cup B] = 0.7$. Actuary 1 assumes that $A$ and $B$ are independent and calculates $P[B]$ based on that assumption. Actuary 2 assumes that $A$ and $B$ mutually exclusive and calculates $P[B]$ based on that assumption.

Find the absolute difference between the two calculations.

(A) 0
(B) 0.05
(C) 0.10
(D) 0.15
(E) 0.20

5. ☐ A test for a disease correctly diagnoses a diseased person as having the disease with probability 0.85. The test incorrectly diagnoses someone without the disease as having the disease with a probability of 0.10. If 1% of the people in a population have the disease, what is the chance that a person from this population who tests positive for the disease actually has the disease?

(A) 0.0085
(B) 0.0791
(C) 0.1075
(D) 0.1500
(E) 0.9000

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 24 -->

Section 1 Problem Set
9

6. ☑ Two bowls each contain 5 black and 5 white balls. A ball is chosen at random from bowl 1 and put into bowl 2. A ball is then chosen at random from bowl 2 and put into bowl 1. Find the probability that bowl 1 still has 5 black and 5 white balls.

(A) $\frac{2}{3}$

(B) $\frac{3}{5}$

(C) $\frac{6}{11}$

(D) $\frac{1}{2}$

(E) $\frac{6}{13}$

7. ☑ People passing by a city intersection are asked for the month in which they were born. It is assumed that the population is uniformly divided by birth month, so that any randomly passing person has an equally likely chance of being born in any particular month. Find the minimum number of people needed so that the probability that no two people have the same birth month is less than 0.5.

(A) 2

(B) 3

(C) 4

(D) 5

(E) 6

8. ☑ In a T-maze, a laboratory rat is given the choice of going to the left and getting food or going to the right and receiving a mild electric shock. Assume that before any conditioning (in trial number 1) rats are equally likely to go the left or to the right. After having received food on a particular trial, the probability of going to the left and right become 0.6 and 0.4, respectively on the following trial. However, after receiving a shock on a particular trial, the probabilities of going to the left and right on the next trial are 0.8 and 0.2, respectively. What is the probability that the animal will turn left on trial number 2?

(A) 0.1

(B) 0.3

(C) 0.5

(D) 0.7

(E) 0.9

9. ☑ A supplier of a testing device for a type of component claims that the device is highly reliable, with $P[A|B] = P[A'|B'] = 0.95$, where

$A$ = device indicates component is faulty, and

$B$ = component is faulty.

You plan to use the testing device on a large batch of components of which 5% are faulty.

Find the probability that the component is faulty given that the testing device indicates that the component is faulty.

(A) 0

(B) 0.05

(C) 0.15

(D) 0.25

(E) 0.50

10. ☑ In the game show “Let’s Make a Deal”, a contestant is presented with 3 doors. There is a prize behind one of the doors, and the host of the show knows which one. When the contestant makes a choice of door, at least one of the other doors will not have a prize, and the host will open a door (one not chosen by the contestant) with no prize. The contestant is given the option to change his choice after the host shows the door without a prize. If the contestant switches doors, what is the probability that they get the door with the prize?

(A) 0

(B) $\frac{1}{6}$

(C) $\frac{1}{3}$

(D) $\frac{1}{2}$

(E) $\frac{2}{3}$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 25 -->

10
Section 1 Preliminary Review - Probability

11. ☑ An insurer classifies flood hazard based on geographical areas, with hazard categorized as low, medium and high. The probability of a flood occurring in a year in each of the three areas is The insurer’s portfolio of policies consists of a large number of policies with 80%

|  Area Hazard | low | medium | high  |
| --- | --- | --- | --- |
|  Prob. of Flood | 0.001 | 0.02 | 0.25  |

low hazard policies, 18% medium hazard policies and 2% high hazard policies. Suppose that a policy had a flood claim during a year. Find the probability that it is a high hazard policy.

(A) 0.50
(B) 0.53
(C) 0.56
(D) 0.59
(E) 0.62

12. ☑ One of the questions asked by an insurer on an application to purchase a life insurance policy is whether or not the applicant is a smoker. The insurer knows that the proportion of smokers in the general population is 0.30, and assumes that this represents the proportion of applicants who are smokers. The insurer has also obtained information regarding the honesty of applicants:

40% of applicants that are smokers say that they are non-smokers on their applications, none of the applicants who are non-smokers lie on their applications.

What proportion of applicants who say they are non-smokers are actually non-smokers?

(A) 0
(B) $\frac{6}{41}$
(C) $\frac{12}{41}$
(D) $\frac{35}{41}$
(E) 1

13. ☑ When sent a questionnaire, 50% of the recipients respond immediately. Of those who do not respond immediately, 40% respond when sent a follow-up letter. If the questionnaire is sent to 4 persons and a follow-up letter is sent to any of the 4 who do not respond immediately, what is the probability that at least 3 never respond?

(A) $(0.3)^4 + 4(0.3)^3(0.7)$
(B) $4(0.3)^3(0.7)$
(C) $(0.1)^4 + 4(0.1)^3(0.9)$
(D) $.4(0.3)(0.7)^3 + (0.7)^4$
(E) $(0.9)^4 + 4(0.9)^3(0.1)$

14. ☑ A fair coin is tossed. If a head occurs, 1 fair die is rolled; if a tail occurs, 2 fair dice are rolled. If $Y$ is the total on the die or dice, find $P|Y = 6|$.

(A) $\frac{1}{9}$
(B) $\frac{5}{36}$
(C) $\frac{11}{72}$
(D) $\frac{1}{6}$
(E) $\frac{11}{36}$

15. ☑ In Canada’s national 6-49 lottery, a ticket has 6 numbers each from 1 to 49, with no repeats. Find the probability of matching exactly 4 of the 6 winning numbers if the winning numbers are all randomly chosen.

(A) 0.00095
(B) 0.00097
(C) 0.00099
(D) 0.00101
(E) 0.00103

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 26 -->

Section 1 Problem Set Solutions
11

# Section 1 Problem Set Solutions

1. Let $A =$ "like walking" and $B =$ "like biking". We use the interpretation that "percentage" and "proportion" are taken to mean "probability".

We are given $P[A] = 0.8$, $P[B] = 0.6$ and $P[A \cup B] = 1$.

From the diagram below we can see that since $A \cup B = A \cup (B \cap A')$ we have $P[A \cup B] = P[A] + P[A' \cap B] \implies P[A' \cap B] = 0.2$ is the proportion of people who like biking but (and) not walking. In a similar way we get $P[A \cap B'] = 0.4$

![img-4.jpeg](_assets/Section 1 Review of Probability/p26-i0-img-4.jpeg)

An algebraic approach is the following. Using the rule $P[A \cup B] = P[A] + P[B] - P[A \cap B]$, we get $1 = 0.8 + 0.6 - P[A \cap B] \implies P[A \cap B] = 0.4$. Then, using the rule $P[B] = P[B \cap A] + P[B \cap A']$, we get $P[B \cap A'] = 0.6 - 0.4 = 0.2$.

Answer C

2. $P[M] = 0.4, P[M'] = 0.6, P[H] = 0.4, P[H'] = 0.6, P[M' \cap H] = 0.2,$

We wish to find $P[M \cap H']$. From probability rules, we have

$$
0.6 = P[H'] = P[M' \cap H'] + P[M \cap H'],
$$

$$
\text{and } 0.6 = P[M'] = P[M' \cap H] + P[M' \cap H'] = 0.2 + P[M' \cap H'].
$$

Thus, $P[M' \cap H'] = 0.4$ and then $P[M \cap H'] = 0.2$. The following diagram identifies the component probabilities.

![img-5.jpeg](_assets/Section 1 Review of Probability/p26-i1-img-5.jpeg)

The calculations above can also be summarized in the following table. The events across the top of the table categorize individuals as male $(M)$ or female $(M')$, and the events down the left side of the table categorize individuals as homeowners $(H)$ or non-homeowners $(H')$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 27 -->

12

# Section 1 Preliminary Review - Probability

Given  $P[H] = 0.4 \Rightarrow P[H'] = 1 - P[H] = 1 - 0.4 = 0.6$

Given  $P[M] = 0.4 \Rightarrow P[M'] = 1 - P[M] = 1 - 0.4 = 0.6$

Given  $P[M' \cap H] = 0.2 \Rightarrow P[M \cap H] = P[H] - P[M' \cap H] = 0.4 - 0.2 = 0.2$

$$
P [ M \cap H ^ {\prime} ] = P [ M ] - P [ M \cap H ] = 0. 4 - 0. 2 = 0. 2
$$

Answer B

3. Since $C$ and $D$ have empty intersection, $P[C \cup D] = P[C] + P[D]$.

Also, since $A$ and $B$ are “exhaustive” events (since they are complementary events, their union is the entire sample space, with a combined probability of

$$
P [ A \cup B ] = P [ A ] + P [ B ] = 1 ).
$$

We use the rule $P[C] = P[C \cap A] + P[C \cap A']$, and the rule $P[C|A] = \frac{P[A \cap C]}{P[A]}$ to get

$$
\begin{array}{l}
P [ C ] = P [ C | A ] \times P [ A ] + P [ C | A ^ {\prime} ] \times P [ A ^ {\prime} ] = \frac {1}{2} \times \frac {1}{4} + \frac {3}{4} \times \frac {3}{4} = \frac {11}{16} \text{ and} \\
P [ D ] = P [ D | A ] \times P [ A ] + P [ D | A ^ {\prime} ] \times P [ A ^ {\prime} ] = \frac {1}{4} \times \frac {1}{4} + \frac {1}{8} \times \frac {3}{4} = \frac {5}{32}.
\end{array}
$$

Then, $P[C\cup D] = P[C] + P[D] = \frac{27}{32}$

Answer C

4. Actuary 1: Since $A$ and $B$ are independent, so are $A'$ and $B'$. $P[A' \cap B'] = 1 - P[A \cup B] = 0.3$.

But $0.3 = P[A' \cap B'] = P[A'] \times P[B'] = 0.5 \times P[B'] \Rightarrow P[B'] = 0.6 \Rightarrow P[B] = 0.4$.

Actuary 2: $0.7 = P[A \cup B] = P[A] + P[B] = 0.5 + P[B] \Rightarrow P[B] = 0.2$.

Absolute difference is $|0.4 - .2| = 0.2$.

Answer E

5. We define the following events: $D$ - a person has the disease,

$TP$ - a person tests positive for the disease. We are given $P[TP|D] = 0.85$

and $P[TP|D'] = 0.10$ and $P[D] = 0.01$. We wish to find $P[D|TP]$.

Using the formulation for conditional probability we have $P[D|TP] = \frac{P[D \cap TP]}{P[TP]}$.

But $P[D \cap TP] = P[TP|D] \times P[D] = 0.85 \times 0.01 = 0.0085$, and

$$
P \left[ D ^ {\prime} \cap T P \right] = P \left[ T P \mid D ^ {\prime} \right] \times P \left[ D ^ {\prime} \right] = 0. 1 0 ] \times 0. 9 9 = 0. 0 9 9. \text{ Then,}
$$

$$
P [ T P ] = P [ D \cap T P ] + P [ D ^ {\prime} \cap T P ] = . 1 0 7 5
$$

So $P[D|TP] = \frac{0.0085}{0.1075} = 0.0791$.

The following table summarizes the calculations.

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 28 -->

Section 1 Problem Set Solutions
13

$$
P[D] = 0.01, \text{ given} \quad \Rightarrow \quad P[D'] = 1 - P[D] = 0.99
$$

$$
\begin{array}{c}
\Downarrow \\
\Downarrow
\end{array}
$$

$$
\begin{array}{l}
P[D \cap TP] \quad P[D' \cap TP] \\
= P[TP \mid D] \times P[D] = 0.0085 = P[TP \mid D'] \times P[D'] = 0.099
\end{array}
$$

$$
\begin{array}{l}
\Downarrow \\
P[TP] = P[D \cap TP] + P[D' \cap TP] = 0.1075
\end{array}
$$

$$
\begin{array}{l}
\Downarrow \\
P[D \mid TP] = \frac{P[D \cap TP]}{P[TP]} = \frac{0.0085}{0.1075} = 0.0791
\end{array}
$$

Answer B

6. Let $C$ be the event that bowl 1 has 5 black balls after the exchange.

Let $B_1$ be the event that the ball chosen from bowl 1 is black, and let $B_2$ be the event that the ball chosen from bowl 2 is black.

Event $C$ is the disjoint union of $B_1 \cap B_2$ and $B_1' \cap B_2'$ (black-black or white-white picks), so that $P[C] = P[B_1 \cap B_2] + P[B_1' \cap B_2']$.

The black-black combination has probability $\frac{6}{11} \times \frac{1}{2}$, since there is a $\frac{5}{10}$ chance of picking black from bowl 1, and then (with 6 black in bowl 2, which now has 11 balls) $\frac{6}{11}$ is the probability of picking black from bowl 2. This is

$$
P[B_1 \cap B_2] = P[B_2 \mid B_1] \times P[B_1] = \frac{6}{11} \times \frac{1}{2}
$$

In a similar way, the white-white combination has probability $\frac{6}{11} \times \frac{1}{2}$.

Then

$$
P[C] = \frac{6}{11} \times \frac{1}{2} + \frac{6}{11} \times \frac{1}{2} = \frac{6}{11}.
$$

Answer C

7. $A_2 =$ event that second person has different birth month from the first.

$$
P[A_2] = \frac{11}{12} = 0.9167.
$$

$A_3 =$ event that third person has different birth month from first and second.

Then, the probability that all three have different birthdays is

$$
P[A_3 \cap A_2] = P[A_3 \mid A_2] \times P[A_2] = \frac{10}{12} \times \frac{11}{12} = 0.7639.
$$

$A_4 =$ event that fourth person has different birth month from first three.

Then, the probability that all four have different birthdays is

$$
\begin{array}{l}
P[A_4 \cap A_3 \cap A_2] = P[A_4 \mid A_3 \cap A_2] \times P[A_3 \cap A_2] \\
= P[A_4 \mid A_3 \cap A_2] \times P[A_3 \mid A_2] \times P(A_2) = \frac{9}{12} \times \frac{10}{12} \times \frac{11}{12} = 0.5729
\end{array}
$$

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 29 -->

14
Section 1 Preliminary Review - Probability

$A_{5} =$ event that fifth person has different birth month from first four.

Then, the probability that all five have different birthdays is

$$
\begin{array}{l}
P[A_{5} \cap A_{4} \cap A_{3} \cap A_{2}] = P[A_{5} | A_{4} \cap A_{3} \cap A_{2}] \times P[A_{4} \cap A_{3} \cap A_{2}] \\
= P[A_{5} | A_{4} \cap A_{3} \cap A_{2}] \times P[A_{4} | A_{3} \cap A_{2}] \times P[A_{3} | A_{2}] \times P[A_{2}] \\
= \frac{8}{12} \times \frac{9}{12} \times \frac{10}{12} \times \frac{11}{12} \\
= 0.3819
\end{array}
$$

Answer D

8. $L1 =$ turn left on trial 1, $R1 =$ turn right on trial 1, $L2 =$ turn left on trial 2.

We are given that $P[L1] = P[R1] = 0.5$.

$P[L2] = P[L2 \cap L1] + P[L2 \cap R1]$ since $L1, R1$ form a partition.

$P[L2|L1] = 0.6$ (if the rat turns left on trial 1 then it gets food and has a 0.6 chance of turning left on trial 2). Then $P[L2 \cap L1] = P[L2|L1] \times P[L1] = 0.6 \times 0.5 = 0.3$.

In a similar way, $P[L2 \cap R1] = P[L2|R1] \times P[R1] = 0.8 \times 0.5 = 0.4$.

Then, $P[L2] = 0.3 + 0.4 = 0.7$.

Answer D

9. We are given $P[B] = .05$. We can calculate entries in the following table in the order indicated.

|   | A | A'  |
| --- | --- | --- |
|  B | $P[A|B] = 0.95$ (given) | $P[A'|B'] = 0.95$ (given)  |
|  $P[B] = 0.05$ | 1. $P[A \cap B] = P[A|B] \times P[B] = 0.0475$ |   |
|  (given) |  |   |
|   | B' | 3. $P[A \cap B']$ | 2. $P[A' \cap B']$  |
| --- | --- | --- | --- |
|  $P[B']$ | = $P[B'] - P[A' \cap B']$ | = $P[A'|B'] \times P[B']$ |   |
|  = $1 - P[B]$ | = $0.95 - 0.9025 = 0.0475$ | = $0.95^2 = 0.9025$ |   |
|  = 0.95 |  |  |   |

4. $P[A] = P[A \cap B] + P[A \cap B'] = 0.095$

5. $P[B|A] = \frac{P[B \cap A]}{P[A]} = \frac{0.0475}{0.095} = 0.5$

Answer E

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 30 -->

Section 1 Problem Set Solutions
15

10. We define the events $A =$ prize door is chosen after contestant switches doors, $B =$ prize door is initial one chosen by contestant. Then $P[B] = \frac{1}{3}$, since each door is equally likely to hold the prize initially. To find $P[A]$ we use the Law of Total Probability.

$$
P [ A ] = P [ A | B ] \times P [ B ] + P [ A | B ^ {\prime} ] \times P [ B ^ {\prime} ] = 0 \times \frac {1}{3} + 1 \times \frac {2}{3} = \frac {2}{3}
$$

If the prize door is initially chosen, then after switching, the door chosen is not the prize door, so that $P[A|B] = 0$. If the prize door is not initially chosen, then since the host shows the other non-prize door, after switching the contestant definitely has the prize door, so that $P[A|B'] = 1$.

Answer E

11. This is a classical Bayesian probability situation. Let $C$ denote the event that a flood claim occurred. We wish to find $P[H|C]$.

We can summarize the information in the following table, with the order of calculations indicated.

|  L, P[L] = 0.8 | M, P[M] = 0.18 | H, P[H] = 0.02  |
| --- | --- | --- |
|  (given) | (given) | (given)  |
|  C | P[C|L] = 0.001 | P[C|M] = 0.02  |
|  (given) | (given) | (given)  |

1. $P[C\cap L]$
2. $P[C\cap M]$
3. $P[C\cap H]$
$$
= P [ C | L ] \times P [ L ]
$$
$$
= P [ C | M ] \times P [ M ]
$$
$$
= P [ C | H ] \times P [ H ]
$$
$$
= 0. 0 0 0 8
$$
$$
= 0. 0 0 3 6
$$
$$
= 0. 0 0 5
$$

4. $P[C] = P[C\cap L] + P[C\cap M] + P[C\cap H] = 0.0094$

5. $P[H|C] = \frac{P[H\cap C]}{P[C]} = \frac{0.005}{0.0094} = 0.532$

Answer B

12. We identify the following events:

$S$ - the applicant is a smoker,

$NS$ - the applicant is a non-smoker $= S'$

$DS$ - the applicant declares to be a smoker on the application

$DN$ - the applicant declares to be non-smoker on the application $= DS'$.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 31 -->

16

# Section 1 Preliminary Review - Probability

The information we are given is $P[S] = 0.3$, $P[NS] = 0.7$, $P[DN|S] = 0.4$, $P[DS|NS] = 0$. We wish to find $P[NS|DN] = \frac{P[NS \cap DN]}{P[DN]}$.

We calculate $0.4 = P[DN|S] = \frac{P[DN \cap S]}{P[S]} = \frac{P[DN \cap S]}{.3} \Rightarrow P[DN \cap S] = 0.12$,

and $0 = P[DS|NS] = \frac{P[DS \cap NS]}{P[NS]} = \frac{P[DS \cap NS]}{.7} \Rightarrow P[DS \cap NS] = 0$.

Using the rule $P[A] = P[A \cap B] + P[A \cap B']$, and noting that $DS = DN'$ and $S = NS'$ we have

$$
P[DS \cap S] = P[S] - P[DN \cap S] = 0.3 - 0.12 = 0.18, \text{ and}
$$

$$
P[DN \cap NS] = P[NS] - P[DS \cap NS] = 0.7 - 0 = 0.7, \text{ and}
$$

$$
P[DN] = P[DN \cap NS] + P[DN \cap S] = 0.7 + 0.12 = 0.82.
$$

Then, $P[NS|DN] = \frac{P[NS \cap DN]}{P[DN]} = \frac{0.7}{0.82} = \frac{35}{41}$.

These calculations can be summarized in the order indicated in the following table.

$$
P[S], 0.3 \quad \Longrightarrow \quad 1. P[NS] = 1 - P[S] = 0.7
$$

(given)

$\Downarrow$

6. $DS \Leftarrow$

$$
5. P[DS \cap S] = 0.02
$$

$$
2. P[DS|NS] = 0, \text{ given}
$$

$$
P[DS]
$$

$$
= P[DS \cap S]
$$

$$
= 0.3 - 0.12 = 0.18
$$

$$
= P[DS|NS]
$$

$$
= 0.18 + 0 = 0.18
$$

$$
= 0 \times 0.7
$$

$\Downarrow$

7. $DN$

$$
4. P[DN|S] = 0.4
$$

$$
3. P[DN \cap NS] =
$$

$$
P[DN]
$$

$$
= 1 - P[DS]
$$

$$
= 1 - 0.18
$$

$$
= 0.82
$$

(given)

$$
P[DN \cap S]
$$

$$
P[DN|S] \times P[S]
$$

$$
= 0.4 \times 0.3 = 0.12
$$

$$
P[NS|NS]
$$

$$
= P[DS \cap NS]
$$

$$
0.7 - 0 = 0.7
$$

Then,

8. $P[NS|DN] = \frac{P[NS \cap DN]}{P[DN]} = \frac{0.7}{0.82} = \frac{35}{41}$

Answer D

© ACTEX Learning

ACTEX FAM-S Study Manual 2022



<!-- page 32 -->

Section 1 Problem Set Solutions
17

13. The probability that an individual will not respond to either the questionnaire or the follow-up letter is $0.5 \times 0.6 = 0.3$.

The probability that all 4 will not respond to either the questionnaire or the follow-up letter is $(0.3)^{4}$.

$$
\begin{array}{l}
P[\text{3 don't respond}] = P[\text{1 response on 1st round, no additional responses on 2nd round}] \\
\quad + P[\text{no responses on 1st round, 1 response on 2nd round}] \\
= 4[(0.5)^{4}(0.6)^{3}] + 4[(0.5)^{4}(0.6)^{3}(0.4)] = 4(0.3)^{3}(0.7).
\end{array}
$$

Then,

$$
P[\text{at least 3 don't respond}] = (0.3)^{4} + 4(0.3)^{3}(0.7)
$$

Answer A

14. If 1 fair die is rolled, the probability of rolling a 6 is $\frac{1}{6}$, and if 2 fair dice are rolled, the probability of rolling a 6 is $\frac{5}{36}$ (of the 36 possible rolls from a pair of dice, the rolls 1-5, 2-4, 3-3, 4-2 and 5-1 result in a total of 6),

Since the coin is fair, the probability of rolling a head or tail is 0.5. Thus, the probability that $Y = 6$ is

$$
0.5 \times \frac{1}{6} + 0.5 \times \frac{5}{36} = \frac{11}{72}.
$$

Answer C

15. Suppose you have bought a lottery ticket. There are $\binom{6}{4} = 15$ ways of picking 4 numbers from the 6 numbers on your ticket. Suppose we look at one of those subsets of 4 numbers from your ticket. In order for the winning ticket number to match exactly those 4 of your 6 numbers, the other 2 winning ticket numbers must come from the 43 numbers between 1 and 49 that are not numbers on your ticket. There are $\binom{43}{2} = \frac{43 \times 42}{2 \times 1} = 903$ ways of doing that, and since there are 15 subsets of 4 numbers on your ticket, there are $15 \times 903 = 13,545$ ways in which the winning ticket numbers match exactly 3 of your ticket numbers. Since there are a total of 13,983,816 ways of picking 6 out of 49 numbers, your chance of matching exactly 4 of the winning numbers is $\frac{13,545}{13,983,816} = 0.00096862$.

Answer B

![img-6.jpeg](_assets/Section 1 Review of Probability/p32-i0-img-6.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

© ACTEX Learning
ACTEX FAM-S Study Manual 2022



<!-- page 33 -->

^{}[]
