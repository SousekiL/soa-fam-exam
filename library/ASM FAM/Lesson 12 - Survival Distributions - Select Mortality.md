<!-- source: ASM FAM 2024 第二版 改革后.pdf | mistral ocr -->

<!-- section: 12 Survival Distributions: Select Mortality -->



<!-- page 239 -->

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM

# Lesson 12

# Survival Distributions: Select Mortality

Reading: Actuarial Mathematics for Life Contingent Risks 3rd edition 3.6–3.9

Suppose you selected two 60-year-old men from the population. The first one was selected randomly, whereas the second one had recently purchased a life insurance policy. Would the mortality rate for both of these, $q_{60}$ be the same? No. The second person was underwritten for a life insurance policy, which means his medical situation was reviewed. He had to satisfy certain guidelines regarding weight, blood pressure, blood lipids, family history, existing medical conditions, and possibly even driving record and credit history. The fact he was approved for an insurance policy implies that his mortality rate is lower than that of a randomly selected 60-year-old male.

Not only would $q_{60}$ be different. If both men survived 5 years, $q_{65}$ would be different as well. A man whose health was established 5 years ago will have better mortality than a randomly selected man.

A mortality table for the insured population must consider both the age of issue and the duration since issue. Mortality rates would require two arguments and need a notation like $q(x, t)$ where $x$ is the issue age and $t$ the duration since issue.

International Actuarial Notation provides two-parameter notation for all actuarial functions. The parameters are written as subscripts with a bracket around the first parameter and a plus sign between the parameters. In other words, the subscript is of the form $[x] + t$. When $t = 0$, it is omitted. Thus the mortality rate for a 60-year-old who just purchased a life insurance policy would be written as $q_{[60]}$. The mortality rate for a 65-year-old who purchased a policy at age 60 would be written $q_{[60] + 5}$. When mortality depends on the initial age as well as duration, it is known as select mortality, since the person is selected at that age.

Working with select mortality is no different from working with non-select mortality (sometimes known as aggregate mortality), as long as the bracketed parameter is not changed. For example:

EXAMPLE 12A You are given:

i) $l_{[45]} = 1000$
ii) $5q_{[45]} = 0.04$
iii) $5q_{[45] + 5} = 0.05$

Calculate $l_{[45] + 10}$.

SOLUTION:

$$
l_{[45] + 10} = l_{[45]} \cdot p_{[45]} \cdot p_{[45] + 5} = (1000)(0.96)(0.95) = \boxed{912}
$$

EXAMPLE 12B You are given that $q_{[60] + k} = 0.02$ for $k = 0, 1, 2, \ldots$

Calculate $e_{[60]}$.

SOLUTION: First of all,

$$
\iota p_{[60]} = \prod_{j=1}^{k} \left(1 - q_{[60] + j - 1}\right) = 0.98^k
$$

Then by equation (9.18),

$$
e_{[60]} = \sum_{k=1}^{\infty} \iota p_{[60]} = \sum_{k=1}^{\infty} 0.98^k = \frac{0.98}{0.02} = \boxed{49}
$$

In these examples, we see that everything we learned until now for $(x)$ applies to $[x]$ as well.

Maintaining a full two dimensional table with all possible ages and durations may be overkill. After many years, the lower mortality resulting from selection wears off. A 60-year-old who purchased insurance 40 years ago may



<!-- page 240 -->

12. SURVIVAL DISTRIBUTIONS: SELECT MORTALITY

Table 12.1: Select and ultimate mortality table

|  x | q[x] | q[x]+1 | q[x]+2 | qx+3 | x+3  |
| --- | --- | --- | --- | --- | --- |
|  40 | 0.002 | 0.005 | 0.008 | 0.012 | 43  |
|  41 | 0.003 | 0.006 | 0.009 | 0.015 | 44  |
|  42 | 0.004 | 0.007 | 0.010 | 0.018 | 45  |

be no healthier on the average than a randomly selected 60-year-old. Therefore, typically it is assumed that after a certain number of years, selection has no effect:  $q_{[x] + t} = q_{x + t}$  if  $t$  is at least as high as the select period. The mortality after the select period is called ultimate mortality.

EXAMPLE 12C Select mortality rates for [45] are half of the Standard Ultimate Life Table's mortality rates for a selection period of 3 years.

Calculate  $2|2q_{[45]}$

SOLUTION: We will calculate  $2p_{[45]}$  and  $2p_{[45] + 2}$ . For  $q_{[45]}$  and  $q_{[45] + 1}$ , we use half of the SULT rates.

$$
_ {2} p _ {[ 4 5 ]} = (1 - 0. 5 (0. 0 0 0 7 7)) (1 - 0. 5 (0. 0 0 0 8 4)) = 0. 9 9 9 1 9 5
$$

$q_{[45] + 2} = 0.5q_{47}$ , but  $q_{[45] + 3} = q_{48}$  since the selection period ends after 3 years. Mortality for duration 3 and on is no different from standard mortality.

$$
_ {2} p _ {[ 4 5 ] + 2} = (1 - 0. 5 (0. 0 0 0 9 2)) (1 - 0. 0 0 1 0 0) = 0. 9 9 8 5 4 0
$$

The answer is  $2|2q_{[45]} = 2p_{[45]}(1 - 2p_{[45] + 2}) = 0.999195(1 - 0.998540) = \boxed{0.001458}$ .

![img-0.jpeg](_assets/Lesson 12 - Survival Distributions - Select Mortality/p240-i0-img-0.jpeg)

Quiz 12-1 Select mortality rates for [45] are half of the Standard Ultimate Life Table's mortality rates for a selection period of five years.

Calculate  $3|q_{[45]}$

Selection, especially at older ages, does not truly wear off for a long time. Mortality tables used by insurance companies typically have 25-year select periods, and even that may not be enough at older ages. However, tables used in exams must be short, and typically have selection periods of 3 years or less.

A select-and-ultimate mortality table is shown in tabular form by listing the issue ages vertically and the durations horizontally. If the select period is  $n$  years, there are  $n$  columns for  $n$  durations, followed by a column with ultimate mortality. The columns are arranged so that to find the mortality at all durations for a specific issue age, you read across the row corresponding to that issue age and when you hit the end of the row, you continue from that cell down the last column. Computing mortality for issue age 20 is shown schematically in the following figure:

|  x | q[x] | q[x]+1 | q[x]+2 | qx+3 | x+3  |
| --- | --- | --- | --- | --- | --- |
|  18 |  |  |  |  | 21  |
|  19 |  |  |  |  | 22  |
|  20 |  |  |  |  | 23  |
|  21 |  |  |  |  | 24  |
|  22 |  |  |  |  | 25  |
|  23 |  |  |  |  | 26  |
|  24 |  |  |  |  | 27  |

Suppose you were given Table 12.1 as a select and ultimate mortality table. Let's compute  $2q_{[40] + 2}$ . This is  $q_{[40] + 2} + p_{[40] + 2} q_{43}$ , because  $q_{[40] + 3} = q_{43}$  when the select period is 3 years. The mortality rate  $q_{[40] + 2}$  is read off horizontally on the row for age 40, and is the entry 0.008. The mortality rate  $q_{43}$  is the next entry horizontally, or 0.012. The answer is  $0.008 + 0.992(0.012) = 0.019904$ .

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 241 -->

12. SURVIVAL DISTRIBUTIONS: SELECT MORTALITY

![img-1.jpeg](_assets/Lesson 12 - Survival Distributions - Select Mortality/p241-i0-img-1.jpeg)

# Quiz 12-2

Mortality is select and ultimate and is shown in Table 12.1.

Calculate  $2|3q[41]$ .

Notice that there is no direct way to go from  $[x]$  to  $[x + 1]$ . A person who is selected at age  $x$  will be  $[x]$  in the first year,  $[x] + 1$  in the second year, and so on, until he becomes ultimate at age  $x + k$ , and then his age will continue to increase and be without brackets. He will never be selected again. He will never be  $[x + 1]$ .

![img-2.jpeg](_assets/Lesson 12 - Survival Distributions - Select Mortality/p241-i1-img-2.jpeg)

A life selected at age  $x$  can never become a life selected at any higher age.  $[x]$  will never become  $[x + 1]$ .

If you need to relate  $[x]$  and  $[x + 1]$ , the only way to do it is to go through the ultimate table.

EXAMPLE 12D In a 1-year select and ultimate table, you are given

i)  $c_{[60]} = 25$
ii)  $q_{60} = 0.01$
iii)  $q_{61} = 0.02$
iv)  $q_{[x]} = 0.6q_x$

Calculate  $c_{[61]}$

SOLUTION: We need to calculate  $c_{61}$ , then  $c_{62}$ , and then finally we can calculate  $c_{[61]}$ . Each calculation will use the life expectancy recursive formula, equation (10.4).

$$
\begin{array}{l} c _ {6 1} = \frac {c _ {[ 6 0 ]}}{p _ {[ 6 0 ]}} - 1 = \frac {2 5}{1 - 0 . 6 (0 . 0 1)} - 1 = 2 4. 1 5 0 9 1 \\ c _ {6 2} = \frac {c _ {6 1}}{p _ {6 1}} - 1 = \frac {2 4 . 1 5 0 9 1}{1 - 0 . 0 2} - 1 = 2 3. 6 4 3 7 8 \\ c _ {[ 6 1 ]} = p _ {[ 6 1 ]} (1 + c _ {6 2}) = (1 - 0. 6 (0. 0 2)) (1 + 2 3. 6 4 3 7 8) = \boxed {2 4. 3 4 8 0 5} \\ \end{array}
$$

Suppose we wanted to construct a select-and-ultimate life table. We would want to start with a radix like 10,000,000 in the upper leftmost cell. But we would also want the tables to merge in the rightmost column. To build the table, we would have to start with the first age and duration—let's say age 0 duration 0—then calculate  $l_{[0] + t}$  through the end of the select period  $n$ , then  $l_x$  for  $x \geq n$ . After that, we would have to work backwards to fill in the select table for all starting ages other than 0. For example, using  $l_4$ , we would compute  $l_{[1] + 2} = l_4 / p_{[1] + 2}$ , then  $l_{[1] + 1} = l_{[1] + 2} / p_{[1] + 1}$ , then  $l_{[1]} = l_{[1] + 1} / p_{[1]}$ . The next example illustrates this procedure using the mortality rates of Table 12.1.

EXAMPLE 12E You are given:

i) Mortality rates are select and ultimate with a select period of 3 years, and are given in Table 12.1.
ii)  $l_{[40]} = 10,000,000$

Compute  $l_{[42]}$

SOLUTION: We must compute  $l_{45}$  recursively.

$$
\begin{array}{l} l _ {[ 4 0 ] + 1} = 1 0, 0 0 0, 0 0 0 (1 - 0. 0 0 2) = 9, 9 8 0, 0 0 0 \\ l _ {[ 4 0 ] + 2} = 9, 9 8 0, 0 0 0 (1 - 0. 0 0 5) = 9, 9 3 0, 1 0 0 \\ l _ {4 3} = 9, 9 3 0, 1 0 0 (1 - 0. 0 0 8) = 9, 8 5 0, 6 5 9 \\ l _ {4 4} = 9, 8 5 0, 6 5 9 (1 - 0. 0 1 2) = 9, 7 3 2, 4 5 1 \\ l _ {4 5} = 9, 7 3 2, 4 5 1 (1 - 0. 0 1 5) = 9, 5 8 6, 4 6 4 \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 242 -->

12. SURVIVAL DISTRIBUTIONS: SELECT MORTALITY

So far, the life table looks like this:

|  x | l[x] | l[x]+1 | l[x]+2 | lx+3 | x+3  |
| --- | --- | --- | --- | --- | --- |
|  40 | 10,000,000 | 9,980,000 | 9,930,100 | 9,850,659 | 43  |
|  41 |  |  |  | 9,732,451 | 44  |
|  42 |  |  |  | 9,586,464 | 45  |

Now we work backwards from  $l_{45}$  to  $l_{[42]}$ .

$$
l _ {[ 4 2 ] + 2} = \frac {9 , 5 8 6 , 4 6 4}{1 - 0 . 0 1 0} = 9, 6 8 3, 2 9 7
$$

$$
l _ {[ 4 2 ] + 1} = \frac {9 , 6 8 3 , 2 9 7}{1 - 0 . 0 0 7} = 9, 7 5 1, 5 5 8
$$

$$
l _ {[ 4 2 ]} = \frac {9 , 7 5 1 , 5 5 8}{1 - 0 . 0 0 4} = \boxed {9, 7 9 0, 7 2 1}
$$

The life table now looks like this:

|  x | l[x] | l[x]+1 | l[x]+2 | lx+3 | x+3  |
| --- | --- | --- | --- | --- | --- |
|  40 | 10,000,000 | 9,980,000 | 9,930,100 | 9,850,659 | 43  |
|  41 |  |  |  | 9,732,451 | 44  |
|  42 | 9,790,721 | 9,751,558 | 9,683,297 | 9,586,464 | 45  |

For additional practice, fill in the row for [41]. The completed table is in the footnote.1

Exam questions may ask you to fill in blanks in a life table, or to use select-and-ultimate mortality as you would use aggregate mortality to compute mortality at fractional ages or life expectations. One frequent question is going from  $l_{[x]}$  to  $l_{[x + 1]}$ . We did something similar in the last example. The road is crooked: first you have to go from  $l_{[x]}$  to  $l_{x + n + 1}$ , where  $n$  is the length of the select period, and then work backwards to  $l_{[x + 1]}$ .

![img-3.jpeg](_assets/Lesson 12 - Survival Distributions - Select Mortality/p242-i0-img-3.jpeg)

Quiz 12-3 For a 2-year select-and-ultimate table, you are given

i)  $q_{80} = 0.1$
ii)  $q_{81} = 0.2$
iii)  $q_{82} = 0.3$
iv)  $l_{[80]} = 1000$
v)  $q_{[x]} = 0.5q_x$
vi)  $q_{[x] + 1} = 0.8q_{x + 1}$

Calculate  $l_{[81]}$

|  S+ | 99°98'6 | 62°89'6 | 85°15'6 | 12°06'6 | 11  |
| --- | --- | --- | --- | --- | --- |
|  + | 15°25'6 | 68°02'6 | 021°08'6 | 058°60'6 | 11  |
|  S+ | 65°05'6 | 001°05'6 | 000°08'6 | 000°00'01 | 01  |
|  S+ x | S+xI | S+I | S+I | S | x  |

The complete table looks like this:

$$
0 5 8 ^ {\prime} 6 0 6 ^ {\prime} 6 = \frac {5 0 0 0 - 1}{0 2 1 ^ {\prime} 0 8 8 ^ {\prime} 6} = [ 1 1 ]
$$

$$
0 2 1 ^ {\prime} 0 8 8 ^ {\prime} 6 = \frac {9 0 0 ^ {\prime} 0 - 1}{6 8 0 ^ {\prime} 0 2 8 ^ {\prime} 6} = 1 + [ 1 1 ]
$$

$$
6 8 8 ^ {\prime} 0 2 8 ^ {\prime} 6 = \frac {6 0 0 ^ {\prime} 0 - 1}{1 5 1 ^ {\prime} 2 5 2 ^ {\prime} 6} = 2 + [ 1 1 ]
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 243 -->

EXERCISES FOR LESSON 12
221

So far, all of our select-and-ultimate tables had rows corresponding to issue ages. An alternative arrangement of the table would be to have one row for each *attained* age.² Here’s what a version of Table 12.1 would look like with this arrangement:

Table 12.2: Select and ultimate mortality table

|  x | q_{[x]} | q_{[x−1]+1} | q_{[x−2]+2} | q_{x}  |
| --- | --- | --- | --- | --- |
|  40 | 0.002 | 0.004 | 0.006 | 0.008  |
|  41 | 0.003 | 0.005 | 0.007 | 0.009  |
|  42 | 0.004 | 0.006 | 0.008 | 0.011  |
|  43 | 0.005 | 0.007 | 0.009 | 0.012  |

Some values needed to be added to this table, and indeed it would be impossible to have a table like this starting at an age less than the select period. You can identify the structure of the table from the column headings. To use a table like this to compute $\chi p_{[x]}$, you need to go down a diagonal until you reach the ultimate column, and then to go vertically down. The schematic is

![img-4.jpeg](_assets/Lesson 12 - Survival Distributions - Select Mortality/p243-i0-img-4.jpeg)

EXAMPLE 12F * Using Table 12.2, calculate $\chi p_{[40]}$.

SOLUTION:

$$
\chi p_{[40]} = (1 - 0.002)(1 - 0.005)(1 - 0.008) = \boxed{0.985066}
$$

---

## Exercises

12.1. * You are given the following extract from a 2-year select and ultimate mortality table:

|  x | l_{[x]} | l_{[x]+1} | l_{[x+2]}  |
| --- | --- | --- | --- |
|  80 | 1000 | 950 | 900  |
|  81 | — | 920 | —  |
|  82 | — | — | 860  |

You are given that $q_{[80]+1} = q_{[81]+1}$.

Calculate $\chi q_{[80]+1}$.

²I have never seen a select-and-ultimate table arranged this way in real life, but the textbook features this arrangement, so perhaps it is common in the UK.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 244 -->

12. SURVIVAL DISTRIBUTIONS: SELECT MORTALITY

12.2. You are given the following information from a 2-year select and ultimate mortality table:

i)

|  x | qx  |
| --- | --- |
|  90 | 0.10  |
|  91 | 0.12  |
|  92 | 0.13  |
|  93 | 0.15  |
|  94 | 0.16  |

ii)  $q_{[x]} = 0.5q_x$
iii)  $q_{[x] + 1} = 0.75q_{x + 1}$
iv)  $l_{[91]} = 10,000$

Calculate  $l_{[90]}$

12.3. For a select-and-ultimate mortality table you are given:

i) Ultimate mortality is uniformly distributed with limiting age  $\omega = 120$
ii) During the 2-year select period,  $\mu_{[x] + t} = (\mu_{x + t})(t / 2)$

Calculate  $c_{[64]}$

12.4. In a 2-year select and ultimate mortality table, deaths are uniformly distributed between integral ages and durations. You are given the following mortality rates:

|  t | t|q[30] | t|q[31]  |
| --- | --- | --- | --- | --- |
|  0 | 0.05 | 0.05  |
|  1 | 0.06 | 0.07  |
|  2 | 0.08 |   |
|  3 | 0.08 |   |

Calculate  $2q_{[31] + 0.5}$

12.5. [150-F87:2] You are given the following extract from a 3-year select and ultimate mortality table:

|  x | l[x] | l[x]+1 | l[x]+2 | lx+3 | x+3  |
| --- | --- | --- | --- | --- | --- |
|  70 | — | — | — | 7600 | 73  |
|  71 | — | 7984 | — | — | 74  |
|  72 | 8016 | — | 7592 | — | 75  |

Assume:

i) Mortality in the ultimate table is uniformly distributed.
ii)  $d_{[x]} = d_{[x] + 1} = d_{[x] + 2}, x = 70, 71, 72,$  where  $d_{[x] + t} = l_{[x] + t} - l_{[x] + t + 1}$ .

Calculate  $1000(2|2q_{[71]})$

(A) 26.73

(B) 32.43

(C) 43.37

(D) 47.83

(E) 48.99

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 245 -->

EXERCISES FOR LESSON 12
223

12.6. [150-S90:21] For a 2-year select and ultimate mortality table, you are given:

i) Ultimate mortality follows the Standard Ultimate Life Table.
ii) $q_{[x]} = 0.5q_x$ for all $x$.
iii) $q_{[x] + 1} = 0.5q_{x + 1}$ for all $x$.
iv) $l_{[96]} = 10,000$.

Calculate $l_{[97]}$.

12.7. [150-S91:10] For a two-year select-and-ultimate mortality table, you are given:

i) $q_{[x]} = (1 - 2k)q_x$
ii) $q_{[x] + 1} = (1 - k)q_{x + 1}$
iii) $l_{[32]} = 90$
iv) $l_{32} = 100$
v) $l_{33} = 90$
vi) $l_{34} = 63$

Calculate $l_{[32] + 1}$.

(A) 82
(B) 83
(C) 84
(D) 85
(E) 86

12.8. [3-F00:10] You are given the following extract from a select-and-ultimate mortality table with a 2-year select period:

|  x | l_{[x]} | l_{[x]+1} | l_{[x+2]} | x+2  |
| --- | --- | --- | --- | --- |
|  60 | 80,625 | 79,954 | 78,839 | 62  |
|  61 | 79,137 | 78,402 | 77,252 | 63  |
|  62 | 77,575 | 76,770 | 75,578 | 64  |

Assume that deaths are uniformly distributed between integral ages.

Calculate $0.9q_{[60] + 0.6}$.

(A) 0.0102
(B) 0.0103
(C) 0.0104
(D) 0.0105
(E) 0.0106

12.9. [CAS4-F82:17] The table below represents a section of a select and ultimate mortality table. It shows the rates of mortality $q_{[x] + n}$ at attained age $x + n$ among a group of lives insured at age $x$.

|  x | q_{[x]} | q_{[x]+1} | q_{[x]+2} | q_{[x+3]}  |
| --- | --- | --- | --- | --- |
|  21 | 0.00120 | 0.00150 | 0.00170 | 0.00180  |
|  22 | 0.00125 | 0.00155 | 0.00175 | 0.00185  |
|  23 | 0.00130 | 0.00160 | 0.00180 | 0.00195  |

You are given that $l_{[21]} = 1,000,000$.

Calculate $l_{[22]}$.

(A) Less than 997,500
(B) At least 997,500, but less than 998,000
(C) At least 998,000, but less than 998,500
(D) At least 998,500, but less than 999,000
(E) At least 999,000

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 246 -->

12. SURVIVAL DISTRIBUTIONS: SELECT MORTALITY

12.10. [CAS4-S87:17] (1 point) You are given the following select-and-ultimate mortality table:

|  x | q[x] | q[x]+1 | q[x]+2 | q[x]+3 | qx+4  |
| --- | --- | --- | --- | --- | --- |
|  33 | 0.02 | 0.015 | 0.03 | 0.025 | 0.035  |
|  34 | 0.01 | 0.025 | 0.02 | 0.03 | 0.04  |
|  35 | 0.02 | 0.015 | 0.03 | 0.035 | 0.05  |
|  36 | 0.01 | 0.025 | 0.03 | 0.045 | 0.04  |
|  37 | 0.02 | 0.025 | 0.04 | 0.035 | 0.03  |
|  38 | 0.02 | 0.035 | 0.03 | 0.025 | 0.035  |
|  39 | 0.03 | 0.025 | 0.02 | 0.035 | 0.045  |
|  40 | 0.02 | 0.015 | 0.03 | 0.04 | 0.04  |
|  41 | 0.01 | 0.025 | 0.035 | 0.035 | 0.035  |
|  42 | 0.02 | 0.03 | 0.03 | 0.03 | 0.035  |

Calculate the probability that a life age 36 who has been insured for two years will live to age 40.

(A) Less than 0.86
(B) At least 0.86, but less than 0.87
(C) At least 0.87, but less than 0.88
(D) At least 0.88, but less than 0.89
(E) At least 0.89

12.11. [150-S98:1] For a select-and-ultimate mortality table applicable to patients after heart surgery, you are given:

i) Ultimate mortality follows the Standard Ultimate Life Table.
ii) During the four-year select period,

$$
p _ {[ x ] + k} = (0. 8 0 + 0. 0 5 k) p _ {x + k}, \quad k = 0, 1, 2, 3
$$

Calculate  $4p_{[62] + 2}$

12.12. [CAS4A-S94:7] (2 points) You are given the following excerpt from a select-and-ultimate table with a 2-year select period:

|  [x] | 1000q[x] | 1000q[x]+1 | 1000qx+2  |
| --- | --- | --- | --- |
|  40 | 0.438 | 0.574 | 0.699  |
|  41 | 0.453 | 0.599 | 0.738  |
|  42 | 0.477 | 0.634 | 0.790  |
|  43 | 0.510 | 0.680 | 0.856  |
|  44 | 0.551 | 0.737 | 0.937  |

Calculate  $1000_{1/2} q_{[41]}$ .

(A) Less than 1.20
(B) At least 1.20, but less than 1.40
(C) At least 1.40, but less than 1.60
(D) At least 1.60, but less than 1.80
(E) At least 1.80

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 247 -->

EXERCISES FOR LESSON 12
225

12.13. [CAS4A-S97:10] (2 points) You are given two groups of people. Group 1 consists of 100,000 people, each age 30, selected at age 30. Their mortality is described by the following illustrative select-and-ultimate mortality table:

|  x | q[x] | q[x]+1 | q[x]+2 | qx+3  |
| --- | --- | --- | --- | --- |
|  29 | 0.00130 | 0.00134 | 0.00138 | 0.00142  |
|  30 | 0.00132 | 0.00136 | 0.00140 | 0.00144  |
|  31 | 0.00134 | 0.00138 | 0.00142 | 0.00146  |
|  32 | 0.00136 | 0.00140 | 0.00144 | 0.00148  |

Group 2 also contains 100,000 people, each age 30, taken from the general population. Their mortality is described in the following table:

|  t | t|q30  |
| --- | --- | --- |
|  0 | 0.00138  |
|  1 | 0.00140  |
|  2 | 0.00144  |
|  3 | 0.00147  |

Calculate how many more people from Group 1 survive to age 32 than do people from Group 2.

(A) Less than 7
(B) At least 7, but less than 9
(C) At least 9, but less than 11
(D) At least 11, but less than 13
(E) At least 13

12.14. [CAS4A-F98:14] (2 points) The following is extracted from a select and ultimate mortality table with a 2-year select period:

|  [x] | l[x] | l[x]+1 | lx+2 | x+2  |
| --- | --- | --- | --- | --- |
|  24 | — | — | 42,683 | 26  |
|  25 | — | — | 35,000 | 27  |
|  26 | — | — | 26,600 | 28  |

For all $x$, $q_{[x] + 1} = 1.5q_{[x + 1]}$ and $q_{[x] + 2} = 1.2q_{[x + 1] + 1}$.

Determine $l_{[26]}$.

(A) Less than 35,000
(B) At least 35,000, but less than 35,500
(C) At least 35,500, but less than 36,000
(D) At least 36,000, but less than 36,500
(E) At least 36,500

12.15. You are given the following select-and-ultimate table with a 3-year select period:

|  x | q[x] | q[x-1]+1 | q[x-2]+2 | qx  |
| --- | --- | --- | --- | --- |
|  60 | 0.005 | 0.007 | 0.009 | 0.013  |
|  61 | 0.006 | 0.008 | 0.010 | 0.015  |
|  62 | 0.007 | 0.009 | 0.012 | 0.018  |
|  63 | 0.008 | 0.011 | 0.015 | 0.022  |

Calculate $3q_{[60] + 1}$.

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page ...



<!-- page 248 -->

12. SURVIVAL DISTRIBUTIONS: SELECT MORTALITY

12.16. [3-F01:2] For a select-and-ultimate mortality table with a 3-year select period:

i)

|  x | q[x] | q[x]+1 | q[x]+2 | qx+3 | x+3  |
| --- | --- | --- | --- | --- | --- |
|  60 | 0.09 | 0.11 | 0.13 | 0.15 | 63  |
|  61 | 0.10 | 0.12 | 0.14 | 0.16 | 64  |
|  62 | 0.11 | 0.13 | 0.15 | 0.17 | 65  |
|  63 | 0.12 | 0.14 | 0.16 | 0.18 | 66  |
|  64 | 0.13 | 0.15 | 0.17 | 0.19 | 67  |

ii) White was a newly selected life on 01/01/2000.
iii) White's age on 01/01/2001 is 61.
iv)  $P$  is the probability on 01/01/2001 that White will be alive on 01/01/2006.

Calculate  $P$

(A)  $0 \leq P < 0.43$
(B)  $0.43 \leq P < 0.45$
(C)  $0.45 \leq P < 0.47$
(D)  $0.47 \leq P < 0.49$
(E)  $0.49 \leq P \leq 1.00$

12.17. You are given the following 2-year select-and-ultimate table:

|  x | q[x] | q[x-1]+1 | qx  |
| --- | --- | --- | --- |
|  80 | 0.015 | 0.023 | 0.035  |
|  81 | 0.020 | 0.030 | 0.040  |
|  82 | 0.023 | 0.039 | 0.055  |
|  83 | 0.027 | 0.044 | 0.065  |

A life table has  $l_{[80]} = 955$ .

Determine  $l_{[81]}$ .

12.18. For a 2-year select and ultimate mortality table, you are given

i)  $\mu_{[37] + t} = \mu_{37 + t} - A, 0 \leq t \leq 2.$
ii)  $\hat{c}_{[37]} = 58$
iii)  $\hat{c}_{[37]\cdot [2]} = 1.9.$
iv)  $\hat{c}_{37\cdot [2]} = 1.7.$
v)  $\hat{c}_{37} = 57.5$

Determine  $A$

12.19. You are given the following 2-year select-and-ultimate mortality table:

|  x | l[x] | l[x-1]+1 | lx  |
| --- | --- | --- | --- |
|  65 | 85,000 | 86,000 | 87,000  |
|  66 | 82,000 | 83,200 | 84,500  |
|  67 | 79,000 | 80,200 | 81,800  |
|  68 | 76,000 | 77,100 | 79,000  |

Deaths are uniformly distributed between integral ages.

Calculate  $0.7|1.1q_{[65] + 0.5}$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 249 -->

EXERCISES FOR LESSON 12
227

12.20. For a 1-year select and ultimate mortality table, $p_{[x]} = p_x + 0.001$. Deaths are uniformly distributed between integral ages and durations. The complete life expectancy for $(x + 1)$ is 78.

Calculate $\hat{e}_{[x]} - \hat{e}_x$.

Use the following information for questions 12.21 and 12.22:

You are given the following select-and-ultimate life table with a two year select period.

|  x | l_{[x]} | l_{[x]+1} | l_{[x+2]}  |
| --- | --- | --- | --- |
|  90 |  |  |   |
|  91 | 1250 |  | 920  |
|  92 | 1000 | 900 |   |

You are also given that $q_{[x]+t} = \frac{t + 1}{3} q_{x+t}$.

12.21. Calculate $l_{[90]+1}$.

12.22. Calculate $l_{94}$.

Use the following information for questions 12.23 and 12.24:

The force of mortality for a life selected at age $x$ follows the following model:

$$
\mu_{[x]+t} = \phi(x)\mu_t, \quad t \geq 0
$$

You are given:

i) $\phi(x) = \beta_0 + \beta_1 x$
ii) $\mu_t = t, t \geq 0$
iii) $p_{[0]} = 0.96$
iv) $3p_{[35]} = 1.253p_{[65]}$

12.23. [150-S98:39] Calculate $\beta_0$.

(A) 0.04
(B) 0.05
(C) 0.06
(D) 0.07
(E) 0.08

12.24. [150-S98:40] Calculate $\beta_1$.

(A) 0.0012
(B) 0.0017
(C) 0.0025
(D) 0.0034
(E) 0.0050

12.25. [150-S87:12] From a life table with a one-year select period, you are given:

|  x | l_{[x]} | d_{[x]} | ˆ_{[x]}  |
| --- | --- | --- | --- |
|  85 | 1000 | 100 | 5.556  |
|  86 | 850 | 100 |   |

Assume that deaths are uniformly distributed over each year of age.

Calculate $\hat{e}_{[86]}$.

(A) 5.04
(B) 5.13
(C) 5.22
(D) 5.30
(E) 5.39

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM
Exercises continue on the next page...



<!-- page 250 -->

12. SURVIVAL DISTRIBUTIONS: SELECT MORTALITY

Use the following information for questions 12.26 and 12.27:

The force of mortality for a life selected at age  $x$  follows the model:

$$
\mu_ {[ x ] + t} = \phi (x) \mu (t), \quad t \geq 0
$$

You are given:

$\phi (x) = \beta +0.006S + 0.003x$
$\mu (t) = t$
$S = \left\{ \begin{array}{ll}1, &amp; \text{if} (x)\text{smokes}\\ 0, &amp; \text{otherwise} \end{array} \right.$
$10p_{[30]}^n = 0.96$
- A superscript of  $s$  indicates the case where  $S = 1$  and  $n$  indicates the case where  $S = 0$ .

12.26. [1999 C3 Sample:21] Determine  $x$  such that  $q_{[35]}^{s} = q_{[x]}^{n}$ .
12.27. [1999 C3 Sample:22] Calculate the probability that a life, drawn at random from a population of lives selected at age 30 of which  $40\%$  are smokers, will survive at least 10 years.
12.28. [150-83-96:3] For a ten-year select-and-ultimate mortality table, you are given:

i)  $l_{[30] + t} = \frac{\sqrt{60}}{9}\left(1 - \frac{t}{100}\right), \quad 0 \leq t < 10$
ii)  $l_{30 + t} = \frac{\sqrt{70 - t}}{10}, \quad 10 \leq t \leq 70$

Calculate  $\hat{e}_{[30]}$

(A) 21.0

(B) 39.0

(C) 42.0

(D) 45.5

(E) 48.5

12.29. [M-S05:28] For a life table with a one-year select period, you are given:

i)

|  x | l[x] | d[x] | lx+1 | ˆx[x]  |
| --- | --- | --- | --- | --- |
|  80 | 1000 | 90 | — | 8.5  |
|  81 | 920 | 90 | — | —  |

ii) Deaths are uniformly distributed over each year of age.

Calculate  $\hat{e}_{[81]}$

(A) 8.0

(B) 8.1

(C) 8.2

(D) 8.3

(E) 8.4

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM

Exercises continue on the next page ...



<!-- page 251 -->

EXERCISES FOR LESSON 12
229

12.30. [MLC-S07:18] You are given the following extract from a 2-year select-and-ultimate mortality table:

|  [x] | l_{[x]} | l_{[x]+1} | l_{[x+2]} | x + 2  |
| --- | --- | --- | --- | --- |
|  65 | — | — | 8200 | 67  |
|  66 | — | — | 8000 | 68  |
|  67 | — | — | 7700 | 69  |

The following relationships hold for all $x$:

i) $3q_{[x] + 1} = 4q_{[x + 1]}$
ii) $4q_{x + 2} = 5q_{[x + 1] + 1}$

Calculate $l_{[67]}$.

(A) 7940

(B) 8000

(C) 8060

(D) 8130

(E) 8200

12.31. [150-F89:A6](4 points) For a select-and-ultimate mortality table with a one-year select period, you are given:

|  x | l_{[x]} | d_{[x]} = q_{[x]}l_{[x]} | e_{[x]}  |
| --- | --- | --- | --- |
|  85 | 1000 | 100 | 5.225  |
|  86 | 850 | 100 |   |

Assume deaths are uniformly distributed over each year of age.

(a) Calculate $p_{[85]}$, $p_{[86]}$, and $p_{86}$.
(b) Calculate $\int_2^{\infty}_t p_{[85]}\mathrm{d}t$
(c) Calculate $\hat{e}_{[86]}$

12.32. In a 5-year select and ultimate mortality table,

i) The force of mortality during the ultimate period is $\mu_{x} = A + Bc^{x}$.
ii) During the select period, $\mu_{[x] + t} = \mu_{x + t}(0.9^{5 - t})$.

Demonstrate that

$$
{ } _ { t } p _ { [ x ] } = \exp \left( - \frac { A ( 0 . 9 ^ { 5 } - 0 . 9 ^ { 5 - t } ) } { \ln 0 . 9 } - 0 . 9 ^ { 5 - t } B c ^ { x } \frac { c ^ { t } - 0 . 9 ^ { t } } { \ln c - \ln 0 . 9 } \right) \text { for } 0 \leq t \leq 5
$$

Additional old SOA Exam LTAM questions: S19:1, S20:2, F20:3

Multiple choice sample questions: 3.1, 3.2, 3.3, 3.6, 3.7, 3.12, 3.13, 3.16

## Solutions

12.1. We need $l_{83}$, which would be the number in the row for $x = 81$, column $l_{x+2}$. We can compute $p_{[80]+1}$ using the life table:

$$
p _ {[ 8 0 ] + 1} = \frac {l _ {8 2}}{l _ {[ 8 0 ] + 1}} = \frac {9 0 0}{9 5 0}
$$

Since $q_{[81] + 1} = q_{[80] + 1}$, it follows that $p_{[81] + 1} = p_{[80] + 1}$. We use this to calculate $l_{83}$:

$$
\begin{array}{l} l _ {8 3} = l _ {[ 8 1 ] + 1} p _ {[ 8 1 ] + 1} \\ = 9 2 0 \left(\frac {9 0 0}{9 5 0}\right) = 8 7 1. 5 8 \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 252 -->

12. SURVIVAL DISTRIBUTIONS: SELECT MORTALITY

$$
\begin{array}{l}
{ } _ { 1 | } q _ { [ 8 0 ] + 1 } = \frac { l _ { 8 2 } - l _ { 8 3 } } { l _ { [ 8 0 ] + 1 } } \\
= \frac { 9 0 0 - 8 7 1 . 5 8 } { 9 5 0 } = \boxed { 0 . 0 2 9 9 2 }
\end{array}
$$

12.2. We must advance from $l_{[91]}$ to the end of the select period at $l_{93}$, go back to $l_{92}$, and then back to $l_{[90]}$.

$$
\begin{array}{l}
l _ {9 3} = (1 0, 0 0 0) (1 - q _ {[ 9 1 ]}) (1 - q _ {[ 9 1 ] + 1}) \\
= (1 0, 0 0 0) (1 - 0. 5 q _ {9 1}) (1 - 0. 7 5 q _ {9 2}) \\
= (1 0, 0 0 0) (0. 9 4) (0. 9 0 2 5) = 8 4 8 3. 5 \\
\end{array}
$$

$$
\begin{array}{l}
l _ {9 2} = 8 4 8 3. 5 / (1 - q _ {9 2}) \\
= 8 4 8 3. 5 / 0. 8 7 = 9 7 5 1. 1 5 \\
\end{array}
$$

$$
\begin{array}{l}
l _ {[ 9 0 ]} = \frac {9 7 5 1 . 1 5}{(1 - q _ {[ 9 0 ] + 1}) (1 - q _ {[ 9 0 ]})} \\
= \frac {9 7 5 1 . 1 5}{(1 - 0 . 5 q _ {9 0}) (1 - 0 . 7 5 q _ {9 1})} \\
= \frac {9 7 5 1 . 1 5}{(0 . 9 1) (0 . 9 5)} = \boxed {1 1, 2 7 9. 5 3} \\
\end{array}
$$

12.3. First we calculate $e_{66}$, using the fact that under uniform mortality, $\dot{e}_x = (\omega - x) / 2$.

$$
e _ {6 6} = \dot {e} _ {6 6} - 0. 5 = (1 2 0 - 6 6) / 2 - 0. 5 = 2 6. 5
$$

Then we relate $e_{[64]}$ to $e_{66}$ using recursion twice:

$$
\begin{array}{l}
e _ {[ 6 4 ]} = p _ {[ 6 4 ]} + p _ {[ 6 4 ]} e _ {[ 6 4 ] + 1} \\
= p _ {[ 6 4 ]} + p _ {[ 6 4 ]} \left(p _ {[ 6 4 ] + 1} (1 + e _ {6 6})\right) \\
= p _ {[ 6 4 ]} + _ {2} p _ {[ 6 4 ]} (1 + e _ {6 6}) \\
\end{array}
$$

So we have to calculate $p_{[64]}$ and $_{2}p_{[64]}$ from $\mu$ (formula (7.7) on page 110). Let's calculate $_{t}p_{[64]}$ for any $0 < t \leq 2$ and then plug in $t = 1, 2$.

$$
\mu_ {6 4 + u} = \frac {1}{5 6 - u} \quad \text {by uniform mortality (formula (8.7) on page 138)}
$$

$$
\mu_ {[ 6 4 ] + u} = \frac {u}{2 (5 6 - u)}
$$

$$
\begin{array}{l}
\int_ {0} ^ {t} \mu_ {[ 6 4 ] + u} d u = \int_ {0} ^ {t} \frac {u d u}{2 (5 6 - u)} \\
= \frac {1}{2} \int_ {0} ^ {t} \left(- 1 + \frac {5 6}{5 6 - u}\right) d u \\
= \frac {1}{2} \left(- u - 5 6 \ln (5 6 - u)\right) \Bigg | _ {0} ^ {t} \\
= \frac {- t + 5 6 (\ln 5 6 - \ln (5 6 - t))}{2} \\
\end{array}
$$

$$
{ } _ { t } p _ { [ 6 4 ] } = \exp \left( - \int _ { 0 } ^ { t } \mu _ { [ 6 4 ] + u } \mathrm { d } u \right)
$$

$$
p _ {[ 6 4 ]} = \exp \left(- \frac {- 1 + 5 6 (\ln 5 6 - \ln 5 5)}{2}\right) = \exp (- 0. 0 0 4 5 1 8 1 6) = 0. 9 9 5 4 9 2
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 253 -->

EXERCISE SOLUTIONS FOR LESSON 12
231

$$
{ } _ { 2 } p _ { [ 6 4 ] } = \exp \left( - \frac { - 2 + 5 6 ( \ln 5 6 - \ln 5 4 ) } { 2 } \right) = \exp ( - 0. 0 1 8 2 9 4 0 ) = 0. 9 8 1 8 7 2
$$

$$
e _ {[ 6 4 ]} = 0. 9 9 5 4 9 2 + 0. 9 8 1 8 7 2 (1 + 2 6. 5) = \boxed {2 7 . 9 9 7}
$$

As a result of selection, life expectancy is longer than for an ordinary 64-year old, for whom  $e_{64} = 27.5$ .

12.4. We need  $q_{33}$ . We will back it out of the values of  $t|q_{[30]}$ .

$$
q _ {3 3} = \frac {d _ {3 3}}{l _ {3 3}} = \frac {d _ {3 3} / l _ {[ 3 0 ]}}{l _ {3 3} / l _ {[ 3 0 ]}} = \frac {3 / q _ {[ 3 0 ]}}{3 p _ {[ 3 0 ]}}
$$

$$
3 p _ {[ 3 0 ]} = 1 - 0. 0 5 - 0. 0 6 - 0. 0 8 = 0. 8 1
$$

$$
q _ {3 3} = \frac {0 . 0 8}{0 . 8 1} = \frac {8}{8 1}
$$

Now we can construct a life table just for [31]. Start with  $l_{[31]} = 10,000$ . Then

$$
l _ {[ 3 1 ] + 1} = 1 0, 0 0 0 (0. 9 5) = 9, 5 0 0
$$

$$
l _ {3 3} = 9, 5 0 0 - 0. 0 7 (1 0, 0 0 0) = 8, 8 0 0
$$

$$
l _ {3 4} = 8, 8 0 0 \left(1 - \frac {8}{8 1}\right) = 7, 9 3 0. 8 6 4
$$

Interpolate to calculate  $l_{[31] + 0.5} = 0.5(10,000 + 9,500) = 9,750$  and  $l_{[31] + 2.5} = 0.5(8,800 + 7,930.864) = 8,365.432$ . Then

$$
2 q _ {[ 3 1 ] + 0. 5} = 1 - \frac {8 , 3 6 5 . 4 3 2}{9 , 7 5 0} = \boxed {0. 1 4 2 0 0 7}
$$

12.5. We need  $l_{[71]}$ ,  $l_{[71] + 2}$ , and  $l_{75}$ .

Using (ii) on the row of  $x = 72$ , we have that

$$
d _ {[ 7 2 ]} + d _ {[ 7 2 ] + 1} = l _ {[ 7 2 ]} - l _ {[ 7 2 ] + 2} = 8 0 1 6 - 7 5 9 2 = 4 2 4,
$$

so  $d_{[72]} = 212$  and

$$
l _ {[ 7 2 ] + 1} = 8 0 1 6 - 2 1 2 = 7 8 0 4
$$

$$
l _ {7 5} = 7 5 9 2 - 2 1 2 = 7 3 8 0
$$

By (i),  $d_{73} = d_{74}$ , and  $d_{73} + d_{74} = 7600 - 7380 = 220$ , so

$$
d _ {7 3} = 1 1 0
$$

$$
l _ {7 4} = 7 6 0 0 - 1 1 0 = 7 4 9 0
$$

Since  $l_{[71] + 1} - l_{74} = 7984 - 7490 = 494$ ,

$$
d _ {[ 7 1 ] + 1} = \frac {4 9 4}{2} = 2 4 7
$$

$$
l _ {[ 7 1 ]} = 7 9 8 4 + 2 4 7 = 8 2 3 1
$$

$$
l _ {[ 7 1 ] + 2} = 7 9 8 4 - 2 4 7 = 7 7 3 7
$$

Finally,

$$
\begin{array}{l} 1 0 0 0 (2 / 2 q _ {[ 7 1 ]}) = 1 0 0 0 \left(\frac {l _ {[ 7 1 ] + 2} - l _ {7 5}}{l _ {[ 7 1 ]}}\right) \\ = 1 0 0 0 \left(\frac {7 7 3 7 - 7 3 8 0}{8 2 3 1}\right) = \boxed {4 3. 3 7 2 6} \quad (\mathbf {C}) \\ \end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 254 -->

12. SURVIVAL DISTRIBUTIONS: SELECT MORTALITY

12.6. We will need to advance from [96] to 99 and then back to [97]. In other words,

$$
l _ {[ 9 7 ]} = l _ {[ 9 6 ]} \frac {3 p _ {[ 9 6 ]}}{2 p _ {[ 9 7 ]}}
$$

From the Standard Ultimate Life Table,  $q_{96} = 0.192887$  and  $q_{97} = 0.214030$ . Then

$$
l _ {[ 9 6 ] + 1} = 1 0, 0 0 0 (1 - (0. 5) (0. 1 9 2 8 8 7)) = 9 0 3 5. 5 6 5
$$

$$
l _ {[ 9 6 ] + 2} = l _ {9 8} = 9 0 3 5. 5 6 5 (1 - (0. 5) (0. 2 1 4 0 3 0)) = 8 0 6 8. 6 2 4
$$

In the Standard Ultimate Life Table,  $q_{98} = 0.237134$ , so

$$
l _ {9 9} = 8 0 6 8. 6 2 4 (1 - 0. 2 3 7 1 3 4) = 6 1 5 5. 2 7 9
$$

$$
\begin{array}{l} l _ {[ 9 7 ]} = \frac {l _ {9 9}}{2 p _ {[ 9 7 ]}} \\ = \frac {6 1 5 5 . 2 7 9}{(1 - 0 . 5 (0 . 2 3 7 1 3 4)) (1 - 0 . 5 (0 . 2 1 4 0 3 0))} = \boxed {7 8 2 0. 1 4} \\ \end{array}
$$

12.7. From the given information,  $p_{32} = 0.9$ ,  $p_{33} = 0.7$ , and  $_{2}p_{[32]} = 0.7$ . To solve for  $k$ :

$$
\begin{array}{l} 0. 7 = _ {2} p _ {[ 3 2 ]} = p _ {[ 3 2 ]} p _ {[ 3 2 ] + 1} \\ = (1 - (1 - 2 k) (0. 1)) (1 - (1 - k) (0. 3)) \\ = (0. 9 + 0. 2 k) (0. 7 + 0. 3 k) \\ = 0. 0 6 k ^ {2} + 0. 4 1 k + 0. 6 3 \\ \end{array}
$$

$$
\begin{array}{l} 0. 0 6 k ^ {2} + 0. 4 1 k - 0. 0 7 = 0 \\ k = \frac {1}{6} \\ q _ {[ 3 2 ]} = (1 - 2 k) q _ {3 2} = \left(1 - 2 \left(\frac {1}{6}\right)\right) (0. 1) = \frac {1}{1 5} \\ l _ {[ 3 2 ] + 1} = 9 0 \left(1 - \frac {1}{1 5}\right) = \boxed {8 4} \quad (\mathbf {C}) \\ \end{array}
$$

12.8. It is easiest to work this out by calculating  $l_{[60] + 0.6}$  and  $l_{[60] + 1.5}$  using interpolation.

$$
l _ {[ 6 0 ] + 0. 6} = 8 0, 6 2 5 - 0. 6 (8 0, 6 2 5 - 7 9, 9 5 4) = 8 0, 2 2 2. 4
$$

$$
l _ {[ 6 0 ] + 1. 5} = 7 9, 9 5 4 - 0. 5 (7 9, 9 5 4 - 7 8, 8 3 9) = 7 9, 3 9 6. 5
$$

$$
{ } _ { 0 . 9 } q _ { [ 6 0 ] + 0 . 6 } = 1 - \frac { 7 9 , 3 9 6 . 5 } { 8 0 , 2 2 2 . 4 } = \boxed { 0 . 0 1 0 3 0 } \quad ( \mathbf { B } )
$$

12.9. As usual, advance to  $l_{25}$  and then back to  $l_{[22]}$ .

$$
l _ {2 5} = 1, 0 0 0, 0 0 0 (1 - 0. 0 0 1 2 0) (1 - 0. 0 0 1 5 0) (1 - 0. 0 0 1 7 0) (1 - 0. 0 0 1 8 0) = 9 9 3, 8 1 4. 3 0
$$

$$
l _ {[ 2 2 ]} = \frac {9 9 3 , 8 1 4 . 3 0}{(1 - 0 . 0 0 1 7 5) (1 - 0 . 0 0 1 5 5) (1 - 0 . 0 0 1 2 5)} = \boxed {9 9 8, 3 5 0} \quad (\mathbf {C})
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 255 -->

EXERCISE SOLUTIONS FOR LESSON 12
233

12.10. Since the life is age 36 and has been insured for two years, it is $[34] + 2$. The probability of surviving to age 40 is

$$
\begin{array}{l}
p_{[34] + 2} p_{[34] + 3} p_{38} p_{39} = (1 - 0.02)(1 - 0.03)(1 - 0.04)(1 - 0.05) \\
= (0.98)(0.97)(0.96)(0.95) = \boxed{0.8669472} \tag{B}
\end{array}
$$

The select-and-ultimate table is reproduced below with the probabilities we used in gray.

|  x | q_{[x]} | q_{[x]+1} | q_{[x]+2} | q_{[x]+3} | q_{[x]+4}  |
| --- | --- | --- | --- | --- | --- |
|  33 | 0.02 | 0.015 | 0.03 | 0.025 | 0.035  |
|  34 | 0.01 | 0.025 | 0.02 | 0.03 | 0.04  |
|  35 | 0.02 | 0.015 | 0.03 | 0.035 | 0.05  |
|  36 | 0.01 | 0.025 | 0.03 | 0.045 | 0.04  |
|  37 | 0.02 | 0.025 | 0.04 | 0.035 | 0.03  |
|  38 | 0.02 | 0.035 | 0.03 | 0.025 | 0.035  |
|  39 | 0.03 | 0.025 | 0.02 | 0.035 | 0.045  |
|  40 | 0.02 | 0.015 | 0.03 | 0.04 | 0.04  |
|  41 | 0.01 | 0.025 | 0.035 | 0.035 | 0.035  |
|  42 | 0.02 | 0.03 | 0.03 | 0.03 | 0.035  |

12.11. Let $s_k = p_{[x] + k} / p_{x + k}$ be the select factor, the ratio of select to ultimate mortality for the same age. The select factors are $s_2 = 0.90$ and $s_3 = 0.95$ in this exercise. Therefore:

$$
\begin{array}{l}
4 p_{[62] + 2} = p_{[62] + 2} p_{[62] + 3} p_{66} p_{67} \\
= (p_{64} s_2)(p_{65} s_3) p_{66} p_{67} = (0.90)(0.95)_4 p_{64}
\end{array}
$$

From the Standard Ultimate Life Table,

$$
4 p_{64} = \frac{l_{68}}{l_{64}} = \frac{92,706.10}{95,023.50} = 0.975007
$$

so the answer is

$$
4 p_{[62] + 2} = (0.9)(0.95)(0.975007) = \boxed{0.83363}
$$

12.12. $1000_{1|2} q_{[41]} = 1000 p_{[41]} q_{[41]+1}$

$$
\begin{array}{l}
= 1000 (1 - 0.000453) \left(0.000599 + (1 - 0.000599)(0.000738)\right) \\
= \boxed{1.3360} \quad (\mathbf{B})
\end{array}
$$

12.13. In group 1, survival is

$$
100,000 (1 - 0.00132)(1 - 0.00136) = 99,732.18
$$

In group 2, survival is

$$
100,000 (1 - 0.00138 - 0.00140) = 99,722
$$

The difference is 10.18 (C)

12.14. We need to go back from $l_{28}$ to $l_{[26]}$, so we'll need $q_{[26]+1}$ and $q_{[26]}$.

$$
\begin{array}{l}
q_{[26] + 1} = \frac{q_{[25] + 2}}{1.2} = \frac{(35,000 - 26,600)/35,000}{1.2} = 0.2 \\
q_{[26]} = \frac{q_{[25] + 1}}{1.5} = \frac{q_{[24] + 2}}{(1.5)(1.2)} \\
= \frac{(42,683 - 35,000)/42,683}{1.8} = 0.1 \\
\end{array}
$$

$$
l_{[26]} = \frac{26,600}{(1 - 0.2)(1 - 0.1)} = \boxed{36,944} \quad (\mathbf{E})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 256 -->

12. SURVIVAL DISTRIBUTIONS: SELECT MORTALITY

12.15.

$$
\begin{array}{l}
3 p _ {[ 6 0 ] + 1} = p _ {[ 6 0 ] + 1} p _ {[ 6 0 ] + 2} p _ {6 3} \\
= (1 - 0. 0 0 8) (1 - 0. 0 1 2) (1 - 0. 0 2 2) = 0. 9 5 8 5 3 4 \\
\end{array}
$$

$$
3 q _ {[ 6 0 ] + 1} = 1 - 0. 9 5 8 5 3 4 = \boxed {0. 0 4 1 4 6 6}
$$

12.16. Since White was 61 on 01/01/2001, he was 60 when selected a year earlier, so we use the $x = 60$ row of the table, starting 1 year after selection, or starting at $q_{[60] + 1} = 0.11$. The complements of the 5 mortality rates to use reading across to the end of the row and then down are:

$$
\begin{array}{l}
5 p _ {[ 6 0 ] + 1} = (1 - 0. 1 1) (1 - 0. 1 3) (1 - 0. 1 5) (1 - 0. 1 6) (1 - 0. 1 7) \\
= (0. 8 9) (0. 8 7) (0. 8 5) (0. 8 4) (0. 8 3) = \boxed {0. 4 5 8 8 6 6} \quad (\mathbf {C})
\end{array}
$$

12.17. We need to calculate $l_{82} = l_{[80]}p_{[80]}p_{[80] + 1}$, then $l_{83} = l_{82}p_{82}$, and then use $l_{83} = l_{[81]}p_{[81]}p_{[81] + 1}$.

$$
l _ {8 2} = 9 5 5 (1 - 0. 0 1 5) (1 - 0. 0 3 0) = 9 1 2. 4 5
$$

$$
l _ {8 3} = 9 1 2. 4 5 (1 - 0. 0 5 5) = 8 6 2. 2 7
$$

$$
l _ {[ 8 1 ]} = \frac {8 6 2 . 2 7}{(1 - 0 . 0 3 9) (1 - 0 . 0 2 0)} = \boxed {9 1 5. 5 7}
$$

12.18. The recursive formula, equation (10.1), relates $\hat{e}_{37}$, $\hat{e}_{37:\overline{2}]}$, and $2p_{37}$. We will use it to obtain a relationship between $2p_{37}$ and $2p_{[37]}$. For select mortality:

$$
\begin{array}{l}
\hat {e} _ {[ 3 7 ]} = \hat {e} _ {[ 3 7 ]: \overline {{2}} ]} + _ {2} p _ {[ 3 7 ]} \hat {e} _ {3 9} \\
5 8 = 1. 9 + _ {2} p _ {[ 3 7 ]} \hat {e} _ {3 9} \\
5 6. 1 = _ {2} p _ {[ 3 7 ]} \hat {e} _ {3 9} \\
\end{array}
$$

For ultimate mortality:

$$
\begin{array}{l}
\hat {e} _ {3 7} = \hat {e} _ {3 7: \overline {{2}} ]} + _ {2} p _ {3 7} \hat {e} _ {3 9} \\
5 7. 5 = 1. 7 + _ {2} p _ {3 7} \hat {e} _ {3 9} \\
5 5. 8 = _ {2} p _ {3 7} \hat {e} _ {3 9} \\
\end{array}
$$

We therefore can relate the select and ultimate survival probabilities:

$$
\frac {2 p _ {[ 3 7 ]}}{2 p _ {3 7}} = \frac {5 6 . 1}{5 5 . 8} = 1. 0 0 5 3 7 6
$$

As indicated at the bottom of Table 7.1, adding a constant $k$ to $\mu$ multiplies the survival probability by $e^{-kt}$, so

$$
e ^ {2 A} = 1. 0 0 5 3 7 6
$$

$$
A = \frac {\ln 1 . 0 0 5 3 7 6}{2} = \boxed {0. 0 0 2 6 8 1}
$$

12.19.

$$
0. 7 | 1. 1 \hat {q} _ {[ 6 5 ] + 0. 5} = \frac {l _ {[ 6 5 ] + 1 . 2} - l _ {6 7 . 3}}{l _ {[ 6 5 ] + 0 . 5}}
$$

We compute the three $l$'s that we need using linear interpolation.

$$
l _ {[ 6 5 ] + 0. 5} = 0. 5 \left(l _ {[ 6 5 ]} + l _ {[ 6 5 ] + 1}\right) = 0. 5 (8 5, 0 0 0 + 8 3, 2 0 0) = 8 4, 1 0 0
$$

$$
l _ {[ 6 5 ] + 1. 2} = 0. 8 l _ {[ 6 5 ] + 1} + 0. 2 l _ {6 7} = 0. 8 (8 3, 2 0 0) + 0. 2 (8 1, 8 0 0) = 8 2, 9 2 0
$$

$$
l _ {6 7. 3} = 0. 7 l _ {6 7} + 0. 3 l _ {6 8} = 0. 7 (8 1, 8 0 0) + 0. 3 (7 9, 0 0 0) = 8 0, 9 6 0
$$

$$
0. 7 | 1. 1 \hat {q} _ {[ 6 5 ] + 0. 5} = \frac {8 2 , 9 2 0 - 8 0 , 9 6 0}{8 4 , 1 0 0} = \boxed {0. 0 2 3 3 0 6}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 257 -->

EXERCISE SOLUTIONS FOR LESSON 12
235

12.20. Under uniform distribution of deaths $\hat{e}_x - e_x = \frac{1}{2}$, so $e_{x+1} = 77.5$. By the recursive formula for curtate expectation, $e_x = p_x(1 + e_{x+1})$, and this is true for $[x]$ as well as for $(x)$. So

$$
e_{[x]} - e_{x} = (p_{[x]} - p_{x})(1 + e_{x+1}) = 0.001(1 + 77.5) = 0.0785
$$

But since the difference between $\hat{e}_x$ and $e_x$ is always $\frac{1}{2}$, $\hat{e}_{[x]} - \hat{e}_x$ is also **0.0785**.

12.21. We need to go from $l_{93}$ to $l_{92}$ and from there to $l_{[90] + 1}$. To get $q_{92}$, we use $q_{[92]} = q_{92} / 3$:

$$
q_{[92]} = 1 - \frac{900}{1000} = 0.1
$$

$$
q_{92} = 3q_{[92]} = 0.3
$$

$$
l_{92} = \frac{920}{1 - 0.3} = \frac{920}{0.7}
$$

To get $q_{[90] + 1}$, we use $q_{[90] + 1} = (2/3)q_{91}$, and $q_{[91]} = q_{91}/3$, so $q_{[90] + 1} = 2q_{[91]}$. We also know that $q_{[91] + 1} = (2/3)q_{92} = 0.2$ and from the life table, $2p_{[91]} = 920/1250$. Putting this information together,

$$
\frac{920}{1250} = (1 - q_{[91]})(1 - 0.2)
$$

$$
q_{[91]} = 1 - \frac{920/1250}{0.8} = 0.08 = \frac{q_{91}}{3}
$$

$$
q_{[90] + 1} = \frac{2q_{91}}{3} = 2q_{[91]} = 2(0.08) = 0.16
$$

Finally,

$$
l_{[90] + 1} = \frac{920}{0.7(1 - 0.16)} = \boxed{1564.63}
$$

12.22. The trick is to relate $l_{93} = 920$ to $l_{[92] + 1} = 900$, knowing that they have to merge at the next duration and knowing the relationship between the select and ultimate mortality rates.

From the life table, we have $q_{[92] + 1} = 1 - l_{94} / 900$ and $q_{93} = 1 - l_{94} / 920$, but $q_{[92] + 1} = \frac{2}{3} q_{93}$, so

$$
1 - \frac{l_{94}}{900} = \frac{2}{3} \left(1 - \frac{l_{94}}{920}\right)
$$

$$
\frac{l_{94}}{900} = \frac{1}{3} + \frac{2}{3} \left(\frac{l_{94}}{920}\right)
$$

$$
\frac{3l_{94}}{900} = 1 + \frac{2l_{94}}{920}
$$

$$
l_{94} \left(\frac{3}{900} - \frac{2}{920}\right) = 1
$$

$$
l_{94} = \frac{1}{\frac{3}{900} - \frac{2}{920}} = \boxed{862.5}
$$

12.23. We will use $p_x = \exp \left(-\int_0^1 \mu_{x + \varepsilon} \, \mathrm{d}s\right)$.

$$
\mu_{[0] + t} = \phi(0) \mu_t = \beta_0 t
$$

$$
- \ln p_{[0]} = - \ln 0.96 = \int_0^1 \mu_{[0] + t} \, \mathrm{d}t = \int_0^1 \beta_0 t \, \mathrm{d}t
$$

$$
0.040822 = \frac{\beta_0}{2}
$$

$$
\beta_0 = \boxed{0.081644} \quad (\mathbf{E})
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 258 -->

12. SURVIVAL DISTRIBUTIONS: SELECT MORTALITY

12.24. From (i) and (ii),

$$
\mu_{[x]+t} = (\beta_0 + \beta_1 x)t
$$

We use (iv) now, in conjunction with $3p_x = \exp\left(-\int_0^3 \mu_{x+s} \, \mathrm{d}s\right)$. Logging and negating this expression,

$$
- \ln_3 p_{[35]} = \int_0^3 (\beta_0 + 35\beta_1)t \, \mathrm{d}t
$$

But (iv) says $3p_{[35]} = 1.253p_{[65]}$, so

$$
- \ln_3 p_{[35]} = - \ln 1.25 - \ln_3 p_{[65]}
$$

and $-\ln_3 p_{[65]} = \int_0^3 (\beta_0 + 65\beta_1)t \, \mathrm{d}t$. Therefore

$$
\begin{array}{l}
\int_0^3 (\beta_0 + 35\beta_1)t \, \mathrm{d}t = - \ln 1.25 + \int_0^3 (\beta_0 + 65\beta_1)t \, \mathrm{d}t \\
\int_0^3 t \, \mathrm{d}t = \left. \frac{t^2}{2} \right|_0^3 = 4.5 \\
(4.5)(\beta_0) + (4.5)(35\beta_1) = - \ln 1.25 + (4.5)(\beta_0) + (4.5)(65\beta_1) \\
(4.5)(30)\beta_1 = \ln 1.25 \\
\beta_1 = \frac{\ln 1.25}{135} = \frac{0.223144}{135} = \boxed{0.001653} \quad \text{(B)}
\end{array}
$$

12.25. Using the recursive formula for curtate expectation, we need to go from $c_{[85]}$ to $c_{87}$ and then back to $c_{[86]}$. In order to do that, we'll need $l_{86}$ and $l_{87}$. From the life table, $l_{86} = l_{[85]} - d_{[85]} = 900$ and $l_{87} = l_{[86]} - d_{[86]} = 750$. With $p_{[85]} = 1 - d_{[85]} / l_{[85]} = 0.9$ and $p_{86} = 1 - d_{86} / l_{86} = \frac{5}{6}$ we are ready to use the recursive formula for curtate expectations. $c_{[85]} = 5.556 - 0.5 = 5.056$ due to uniform distribution of deaths. By the recursive formula for curtate expectation

$$
5.056 = 0.9(1 + c_{86}) \Rightarrow c_{86} = 4.617778
$$

$$
4.617778 = \frac{5}{6}(1 + c_{87}) \Rightarrow c_{87} = 4.54133
$$

$$
c_{[86]} = \left(1 - \frac{100}{850}\right)(1 + 4.54133) = 4.8894
$$

$$
\hat{c}_{[86]} = 4.8894 + 0.5 = \boxed{5.3894} \quad \text{(E)}
$$

12.26. Since the only dependence on $x$ is in $\phi(x)$, we only have to arrange that $\phi^s(35) = \beta + 0.006 + 0.003(35)$ equals $\phi^n(x) = \beta + 0.003x$. This means $0.003x = 0.006 + 0.003(35)$. Thus $x = \boxed{37}$.

12.27. The survival distribution of the population is a mixture with $40\%$ weight on smoker survival and $60\%$ weight on non-smoker survival, so the probability that a randomly drawn member survives 10 years is

$$
_{10}p_{[30]} = 0.6_{10}p_{[30]}^n + 0.4_{10}p_{[30]}^s
$$

We are given that $_{10}p_{[30]}^n = 0.96$. For smokers, $\phi^s(x)$ differs from $\phi^n(x)$ only by $0.006S = 0.006$, so

$$
\mu_{x+t}^s = \phi^s(t)\mu_t = (\phi^n(t) + 0.006)\mu_t = \mu_{x+t}^n + 0.006t
$$

Since $_tp_x = \exp\left(-\int_0^t \mu_{[x]+u} \, \mathrm{d}u\right)$, adding $0.006t$ to $\mu_{x+t}$ results in multiplying the survival probability $_tp_x$ by the factor $\exp\left(-\int_0^t 0.006u \, \mathrm{d}u\right)$. This multiplicative factor is

$$
\exp\left(-\int_0^{10} 0.006u \, \mathrm{d}u\right) = \exp\left(-0.003u^2\right)\bigg|_0^{10} = e^{-0.3} = 0.740818.
$$

Therefore, the probability that a randomly drawn life will survive 10 years is

$$
0.96(0.6(1) + 0.4(0.740818)) = \boxed{0.8605}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 259 -->

EXERCISE SOLUTIONS FOR LESSON 12
237

12.28. We can write $\hat{e}_{[30]}$ as

$$
\hat{e}_{[30]} = \int_{0}^{10} {}_t p_{[30]} \, dt + {}_{10}p_{[30]} \, \hat{e}_{40} \tag{*}
$$

Select mortality is linear with annual rate $\frac{1}{N} q_{[30]} = 0.01$. So ${}_t p_{[30]} = (100 - t) / 100$, and the integral in $(*)$ is the value of the integrand at the middle of the integration interval $(t = 5)$ times 10.

$$
\int_{0}^{10} {}_t p_{[30]} \, dt = 10 \, sp_{[30]} = 10(0.95) = 9.5
$$

Ultimate mortality has a beta distribution with $\alpha = 0.5$ and $\omega = 100$, and therefore has mean

$$
\hat{e}_{40} = \left(\frac{\omega - x}{\alpha + 1}\right) = \frac{100 - 40}{1/2 + 1} = 40
$$

Also ${}_{10}p_{[30]} = 1 - 10 / 100 = 0.9$.

Plugging these three values into $(*)$,

$$
\hat{e}_{[30]} = 9.5 + 0.9(40) = \boxed{45.5} \tag{D}
$$

12.29. The official solution gives several methods.

First of all, fill in $l_{x+1}$: $l_{81} = 1000 - 90 = 910$ and $l_{82} = 920 - 90 = 830$.

The most straightforward method is to use the recursion

$$
\hat{e}_x = \int_{0}^{1} {}_t p_x \, dt + p_x \, \hat{e}_{x+1}
$$

and for UDD, $\int_{0}^{1} {}_t p_x \, dt = (1 + p_x) / 2$, the average value of ${}_t p_x$. So

$$
\hat{e}_x = \frac{1 + p_x}{2} + p_x \, \hat{e}_{x+1}
$$

$$
\hat{e}_{x+1} = \frac{\hat{e}_x - (1 + p_x)/2}{p_x}
$$

We do two recursions to go from $\hat{e}_{[80]}$ to $\hat{e}_{81}$ to $\hat{e}_{82}$, and then one recursion back to $\hat{e}_{[81]}$:

$$
p_{[80]} = \frac{1000 - 90}{1000} = 0.91
$$

$$
p_{81} = \frac{l_{82}}{l_{81}} = \frac{920 - 90}{1000 - 90} = \frac{83}{91}
$$

$$
p_{[81]} = \frac{920 - 90}{920} = \frac{83}{92}
$$

$$
\hat{e}_{81} = \frac{8.5 - 1.91/2}{0.91} = 8.2912
$$

$$
\hat{e}_{82} = \frac{8.2912 - (1 + 83/91)/2}{83/91} = 8.0422
$$

$$
\hat{e}_{[81]} = 8.0422(83/92) + \frac{1 + 83/92}{2} = \boxed{8.2065} \tag{C}
$$

Alternatively, with UDD, $e_x = \hat{e}_x - 0.5$, so one can work with curtate expectation and the recursion $e_x = p_x(1 + e_{x+1})$:

$$
e_{81} = \frac{8}{0.91} - 1 = 7.7912
$$

$$
e_{82} = \frac{7.7912}{83/91} - 1 = 7.5422
$$

$$
e_{[81]} = (1 + 7.5422)(83/92) = 7.7065
$$

$$
\hat{e}_{[81]} = 7.7065 + 0.5 = \boxed{8.2065}
$$

SOA FAM Study Manual—2nd edition
Copyright ©2024 ASM



<!-- page 260 -->

12. SURVIVAL DISTRIBUTIONS: SELECT MORTALITY

It is unusual that select mortality is higher than ultimate, but perhaps it could happen for an annuity.

12.30. To get $q_{[67] + 1}$, we use (ii), since that has a left side that only depends on ultimate mortality. $q_{[67] + 1} = 0.8q_{68}$, and $q_{68} = 1 - 7700 / 8000 = 0.0375$, so $q_{[67] + 1} = 0.03$.

To get $q_{[67]}$, we must use (i), since only (i) has a formula for select mortality at the age of selection (without a +1 outside the brackets). $q_{[67]} = 0.75q_{[66] + 1} = (0.75)(0.8)q_{67}$, with the second equality coming from (ii). So

$$
q_{[67]} = 0.6 \left(1 - \frac{8000}{8200}\right) = 0.014634
$$

We can now calculate $l_{[67]}$.

$$
l_{[67]} = \frac{l_{69}}{p_{[67] + 1} p_{[67]}} = \frac{7700}{(1 - 0.03)(1 - 0.014634)} = \boxed{8056} \quad (\mathbf{C})
$$

12.31.

(a)

$$
p_{[85]} = 1 - \frac{d_{[85]}}{l_{[85]}} = 1 - \frac{100}{1000} = 0.9
$$

$$
p_{[86]} = 1 - \frac{d_{[86]}}{l_{[86]}} = 1 - \frac{100}{850} = 0.882353
$$

$$
l_{86} = l_{[85]} - d_{[85]} = 1000 - 100 = 900
$$

$$
l_{87} = l_{[86]} - d_{[86]} = 850 - 100 = 750
$$

$$
p_{86} = \frac{l_{87}}{l_{86}} = \frac{750}{900} = 0.833333
$$

(b)

$$
\begin{array}{l}
\int_{2}^{\infty} {}_t p_{[85]} \, \mathrm{d}t = \int_{0}^{\infty} {}_t p_{[85]} \, \mathrm{d}t - \int_{0}^{1} {}_t p_{[85]} \, \mathrm{d}t - \int_{1}^{2} {}_t p_{[85]} \, \mathrm{d}t \\
= 5.225 - \int_{0}^{1} (1 - 0.1t) \, \mathrm{d}t - \int_{1}^{2} (0.9 - 0.15(t - 1)) \, \mathrm{d}t \\
\end{array}
$$

The previous line was developed by noting that $l_{[85]} = 1000$, $l_{86} = 900$, $l_{87} = 750$, so by linear interpolation, $t p_{[85]} = 1 - 0.1t$ for $t \leq 1$ and $0.9 - 0.15(t - 1)$ for $1 \leq t \leq 2$. Each integral equals the midpoint of the integrand times the integral's range, since the integrands form trapezoids. So the integral from 0 to 1 is $0.5(1 + 0.9) = 0.95$ and the integral from 1 to 2 is $0.5(0.9 + 0.75) = 0.825$.

$$
\int_{2}^{\infty} {}_t p_{[85]} \, \mathrm{d}t = 5.225 - 0.95 - 0.825 = \boxed{3.45}
$$

(c)

$$
\begin{array}{l}
\hat{e}_{[86]} = \int_{0}^{1} {}_t p_{[86]} \, \mathrm{d}t + \int_{1}^{\infty} {}_t p_{[86]} \, \mathrm{d}t \\
= \int_{0}^{1} \left(1 - (1 - 0.882353)t\right) \, \mathrm{d}t + p_{[86]} \int_{0}^{\infty} {}_t p_{87} \, \mathrm{d}t \\
= 0.941176 + 0.882353 \frac{\int_{2}^{\infty} {}_t p_{[85]} \, \mathrm{d}t}{2p_{[85]}} \\
= 0.941176 + 0.882353 \frac{3.45}{p_{[85]} p_{86}} \\
= 0.941176 + 0.882353 \frac{3.45}{0.75} = \boxed{5} \\
\end{array}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 261 -->

QUIZ SOLUTIONS FOR LESSON 12
239

12.32.

$$
{ } _ { t } p _ { [ x ] } = \exp \left( - \int _ { 0 } ^ { t } \mu _ { [ x ] + u } \mathrm { d } u \right)
$$

$$
\begin{array}{l} \int_ {0} ^ {t} \mu_ {[ x ] + u} d u = \int_ {0} ^ {t} 0. 9 ^ {5 - u} (A + B c ^ {x + u}) d u \\ = \int_ {0} ^ {t} 0. 9 ^ {5 - u} A d u + \int_ {0} ^ {t} 0. 9 ^ {5} B c ^ {x} \left(\frac {c}{0 . 9}\right) ^ {u} d u \\ = \left. \frac {0 . 9 ^ {5 - u} A}{- \ln 0 . 9} \right| _ {0} ^ {t} + 0. 9 ^ {5} B c ^ {x} \left(\frac {(c / 0 . 9) ^ {u}}{\ln (c / 9)}\right) \Bigg | _ {0} ^ {t} \\ = \frac {A}{\ln 0 . 9} (0. 9 ^ {5} - 0. 9 ^ {5 - t}) + \frac {0 . 9 ^ {5} B c ^ {x}}{\ln c - \ln 0 . 9} \left(\left(\frac {c}{0 . 9}\right) ^ {t} - 1\right) \\ = \frac {A}{\ln 0 . 9} (0. 9 ^ {5} - 0. 9 ^ {5 - t}) + \frac {0 . 9 ^ {5 - t} B c ^ {x}}{\ln c - \ln 0 . 9} (c ^ {t} - 0. 9 ^ {t}) \\ \end{array}
$$

Negating and exponentiating, we get the desired expression.

## Quiz Solutions

12-1. All mortality rates used for this calculation are select.

$$
q _ {[ 4 5 ]} = 0. 5 (0. 0 0 0 7 7) = 0. 0 0 0 3 8 5
$$

$$
q _ {[ 4 5 ] + 1} = 0. 5 (0. 0 0 0 8 4) = 0. 0 0 0 4 2
$$

The answer is

$$
{ } _ { 1 } q _ { [ 4 5 ] } = ( 1 - 0 . 0 0 0 3 8 5 ) ( 0 . 0 0 0 4 2 ) = \boxed { 0 . 0 0 0 4 1 9 8 }
$$

12-2.

$$
\begin{array}{l} { } _ { 2 [ 3 } q _ { [ 4 1 ] } = { } _ { 2 } p _ { [ 4 1 ] } - { } _ { 5 } p _ { [ 4 1 ] } \\ { } _ { 2 } p _ { [ 4 1 ] } = ( 1 - 0 . 0 0 3 ) ( 1 - 0 . 0 0 6 ) = 0 . 9 9 1 0 1 8 \\ { } _ { 5 } p _ { [ 4 1 ] } = 0 . 9 9 1 0 1 8 ( 1 - 0 . 0 0 9 ) ( 1 - 0 . 0 1 5 ) ( 1 - 0 . 0 1 8 ) = 0 . 9 4 9 9 5 5 \\ \end{array}
$$

The answer is  ${}_{2[3}q_{[41]} = 0.991018 - 0.949955 = \boxed{0.041063}$ .

12-3. We must go from  $l_{[80]}$  to  $l_{83}$ , then back to  $l_{[81]}$ .

$$
q _ {[ 8 0 ]} = 0. 5 (0. 1) = 0. 0 5
$$

$$
q _ {[ 8 0 ] + 1} = 0. 8 (0. 2) = 0. 1 6
$$

$$
l _ {8 3} = 1 0 0 0 (1 - 0. 0 5) (1 - 0. 1 6) (1 - 0. 3) = 5 5 8. 6
$$

$$
q _ {[ 8 1 ]} = 0. 5 (0. 2) = 0. 1
$$

$$
q _ {[ 8 1 ] + 1} = 0. 8 (0. 3) = 0. 2 4
$$

$$
l _ {[ 8 1 ]} = \frac {5 5 8 . 6}{(1 - 0 . 1) (1 - 0 . 2 4)} = \boxed {8 1 6. 6 7}
$$

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 262 -->

12. SURVIVAL DISTRIBUTIONS: SELECT MORTALITY

![img-5.jpeg](_assets/Lesson 12 - Survival Distributions - Select Mortality/p262-i0-img-5.jpeg)

# Ready for more practice? Check out GOAL!

GOAL offers additional questions, quizzes, and simulated exams with helpful solutions and tips. Included with GOAL are topic-by-topic instructional videos! Head to ActuarialUniversity.com and log into your account.

SOA FAM Study Manual—2nd edition

Copyright ©2024 ASM



<!-- page 263 -->

f 9 in

# STUDY BREAK

Do you have any fun ideas for future Study Breaks?

Share your inspiration with #asmstudybreak

Never stop testing your knowledge, whether it be relevant to your career, or just trivia.

## QUESTION:

Night Crawler, member of the X-Men, has what kind of powers?

Answer: He can teleport

![img-6.jpeg](_assets/Lesson 12 - Survival Distributions - Select Mortality/p263-i0-img-6.jpeg)

a/s/m

Actuarial Study Materials



<!-- page 264 -->

^{}[]



<!-- page 265 -->

# Part IV

# Insurances



<!-- page 266 -->

^{}[]
