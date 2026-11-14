
# Introduction

The Pigeonhole Principle is an important concept in discrete mathematics and combinatorics. It is used to solve problems involving the distribution of objects into different groups or categories.

The principle is based on a simple idea: if more objects are placed into fewer groups, at least one group must contain more than one object.

For example, if 13 people are in a room and there are only 12 months in a year, at least two people must have been born in the same month.

In this article, we will understand the Pigeonhole Principle, its formula, different types, examples, and practical applications.

**What Is the Pigeonhole Principle?**

The [Pigeonhole Principle](https://www.tpointtech.com/pigeonhole-principle) states that if more than n objects are placed into n boxes, at least one box must contain two or more objects.

Here:

Pigeons: Represent the objects being distributed.

Pigeonholes: Represent the available boxes or categories.

For example, suppose five balls are placed into four boxes. Since there are more balls than boxes, at least one box must contain two or more balls.

This principle is also known as the Dirichlet Box Principle.

**Formula of the Pigeonhole Principle**

The basic Pigeonhole Principle can be expressed mathematically as:

If n + 1 objects are placed into n boxes, at least one box contains two or more objects.

The generalized form is:

If N objects are distributed among k boxes, at least one box contains at least:

⌈N/k⌉ objects

Here:

N = Total number of objects

k = Total number of boxes

⌈ ⌉ = Ceiling function, which rounds a number up to the next integer when necessary

The generalized formula helps determine the minimum number of objects that must be present in at least one group.

**Types of Pigeonhole Principle**

The Pigeonhole Principle is commonly explained in two forms.

**1. Simple Pigeonhole Principle**

The simple Pigeonhole Principle states that if n + 1 objects are distributed among n boxes, at least one box must contain at least two objects.

Example:

Suppose six students are assigned to five different groups.

Since there are six students but only five groups, at least one group must contain two or more students.

**2. Generalized Pigeonhole Principle**

The generalized Pigeonhole Principle states that if N objects are distributed among k boxes, at least one box must contain at least ⌈N/k⌉ objects.

Example:

Suppose 20 students are distributed among six groups.

Using the formula:

⌈20/6⌉ = ⌈3.33⌉ = 4

Therefore, at least one group must contain four or more students.

**Examples of the Pigeonhole Principle**

Let's understand the principle through some simple mathematical examples.

**Example 1: People Born in the Same Month**

Question: What is the minimum number of students required in a class to guarantee that at least three students were born in the same month?

Solution:

There are 12 months in a year.

Here:

Number of pigeonholes = 12

Required students in one month = 3

Using the generalized principle, we need:

N = 12 × (3 − 1) + 1

N = 12 × 2 + 1

N = 25

Answer: At least 25 students are required to guarantee that three or more students were born in the same month.

**Example 2: Same Birth Month**

Question: Show that if 13 people are gathered in a room, at least two people must have been born in the same month.

Solution:

There are 12 months in a year and 13 people in the room.

Here:

Number of people = 13

Number of months = 12

According to the Pigeonhole Principle, when 13 people are distributed among 12 months, at least one month must be assigned to two or more people.

Answer: At least two people must have been born in the same month.

**Example 3: Selecting Socks**

Question: A drawer contains socks of three different colours. What is the minimum number of socks you must pick to guarantee that at least two have the same colour?

Solution:

There are three possible colours.

In the worst case, the first three socks could all have different colours.

The fourth sock must match one of those three colours.

Answer: Four socks must be selected to guarantee that at least two have the same colour.

**Example 4: Distributing Objects into Boxes**

Question: If 17 objects are placed into five boxes, prove that at least one box contains four or more objects.

Solution:

Here:

Number of objects = 17

Number of boxes = 5

Using the generalized formula:

⌈17/5⌉ = ⌈3.4⌉ = 4

Answer: At least one box must contain four or more objects.

**Applications of the Pigeonhole Principle**

The Pigeonhole Principle is useful in mathematics, computer science, and other fields.

**1. Discrete Mathematics**

It is used to solve counting problems and prove that certain arrangements or repetitions must exist.

**2. Computer Science**

It helps explain why collisions can occur when a large number of inputs are mapped to a smaller number of possible outputs, such as in hash functions.

**3. Data Structures**

The principle helps understand situations where multiple elements may need to share the same storage location or category.

**4. Number Theory**

It is used to prove mathematical results involving integers, remainders, and divisibility.

**5. Combinatorics**

It helps solve problems involving arrangements, selections, and distributions of objects.

**Advantages of the Pigeonhole Principle**

The Pigeonhole Principle offers several benefits:

Simple to Understand: It is based on a straightforward counting concept.

Easy Problem Solving: It helps solve problems without complicated calculations.

Useful in Proofs: It provides a way to prove that a particular arrangement must exist.

Wide Applications: It is useful in discrete mathematics, computer science, and number theory.

Saves Time: It can establish the existence of repeated elements without identifying their exact positions.

**Conclusion**

The Pigeonhole Principle is a fundamental concept in discrete mathematics that explains how objects are distributed among a limited number of groups.

Its basic form states that if more objects are placed into fewer boxes, at least one box must contain multiple objects. The generalized form helps determine the minimum number of objects that must appear in a particular group.

It is widely used in counting problems, mathematical proofs, computer science, combinatorics, and number theory.

Understanding this principle makes it easier to solve problems involving distribution, repetition, and grouping.