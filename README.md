1. Probability and Its Formula

Probability: It is the measure of the likelihood of an event occurring.
Formula:
P(A) = Favourable outcomes / Total equally likely outcomes
Example: A fair die is rolled. Find the probability of getting an even number.
P(A) = 3/6 = 1/2

2. Addition Rule of Probability

The addition rule is used to find the probability that event A or event B occurs.
Formula:
P(A ∪ B) = P(A) + P(B) − P(A ∩ B)
For mutually exclusive events:
P(A ∪ B) = P(A) + P(B)

Example 1: Independent Events

A die is rolled. Find the probability of getting an even number or a number greater than 3.
P(A) = 3/6 = 1/2
P(B) = 3/6 = 1/2
P(A ∩ B) = 2/6 = 1/3
P(A ∪ B) = 1/2 + 1/2 − 1/3
Answer = 2/3
Note: These events are actually dependent, not independent, because they overlap.

Example 2: Dependent Events

Two balls are drawn without replacement from a bag containing 5 red and 3 blue balls. Find the probability that the first or second ball is red.
P(A) = 5/8
P(B) = 5/8
P(A ∩ B) = 5/8 × 4/7 = 5/14
P(A ∪ B) = 5/8 + 5/8 − 5/14
Answer = 25/28

3. Multiplication Rule of Probability

The multiplication rule is used to calculate the probability that two events occur together.
Formula:
P(A ∩ B) = P(A) × P(B | A)
For independent events:
P(A ∩ B) = P(A) × P(B)

Example 1: Independent Events

A fair coin is tossed twice. Find the probability of getting heads both times.
P(A) = 1/2
P(B) = 1/2
P(A ∩ B) = 1/2 × 1/2
Answer = 1/4

Example 2: Dependent Events

A bag contains 5 red and 3 blue balls. Two balls are drawn without replacement. Find the probability that both are red.
P(A) = 5/8
P(B | A) = 4/7
P(A ∩ B) = 5/8 × 4/7
Answer = 5/14

4. Bayes’ Theorem

Bayes’ theorem calculates the probability of an event using new information.
Formula:
P(A | B) = [P(B | A) × P(A)] / P(B)
Where:

* P(A | B) = Probability of A given B.
* P(B | A) = Probability of B given A.
* P(A) = Prior probability of A.
* P(B) = Total probability of B.

Example: Two Bags and Three Colours

Bag 1: 3 red, 2 yellow and 5 blue balls.
Bag 2: 4 red, 4 yellow and 2 blue balls.
One bag is selected randomly, and one ball is drawn. If the ball is yellow, find the probability that it came from Bag 2.

Step 1: Prior Probabilities

P(Bag 1) = 1/2
P(Bag 2) = 1/2

Step 2: Probability of Yellow from Each Bag

Bag 1:
P(Y | B₁) = 2/10 = 1/5
Bag 2:
P(Y | B₂) = 4/10 = 2/5

Step 3: Total Probability of Yellow

Using the law of total probability:
P(Y) = P(Y | B₁) × P(B₁) + P(Y | B₂) × P(B₂)
P(Y) = (1/5 × 1/2) + (2/5 × 1/2)
P(Y) = 1/10 + 2/10
P(Y) = 3/10

Step 4: Apply Bayes’ Theorem

We need to find P(B₂ | Y).
P(B₂ | Y) = [P(Y | B₂) × P(B₂)] / P(Y)
Substituting:
P(B₂ | Y) = [(2/5) × (1/2)] / (3/10)
P(B₂ | Y) = (1/5) / (3/10)
P(B₂ | Y) = 2/3 = 66.67%

Explanation

Initially, both bags have an equal probability of selection. However, Bag 2 contains a higher proportion of yellow balls. Therefore, after observing a yellow ball, the probability that it came from Bag 2 increases to 66.67%.

5. Derivation of Bayes’ Theorem

From the multiplication rule:
P(A ∩ B) = P(B | A) × P(A)
Also,
P(A ∩ B) = P(A | B) × P(B)
Equating both:
P(B | A) × P(A) = P(A | B) × P(B)
Rearranging:
P(A | B) = [P(B | A) × P(A)] / P(B)
Hence, Bayes’ theorem is derived.
