# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does every positive integer occur as a difference of two terms of the Mian–Chowla sequence?

## Original statement

    Does every positive integer occur as a difference of two terms of the Mian–Chowla sequence? Writing $A$ for its set of terms, the question is whether
    
    $$\forall d\in\mathbb{Z}_{>0},\ \exists a,b\in A,\quad a+d=b.$$
    
    This is equivalent to $A-A=\mathbb{Z}$ with subtraction in the integers. Zero is $1-1$, and swapping the two terms changes the sign of a difference.

## Source or original work

    T. F. Bloom, Erdős Problems, Problem 340 (index note, 2025 revision). The question takes the literal “all integers” alternative in the note following the main statement.

## Definitions and assumptions

    The Mian–Chowla sequence is the greedy Sidon sequence. Set $a_1=1$. For each integer $n\ge1$, let $a_{n+1}$ be the least integer greater than $a_n$ such that $\{a_1,\ldots,a_{n+1}\}$ is a Sidon set. A set $S$ is Sidon if for every $u,v,w,z\in S$ with $u\le v$ and $w\le z$, the equality $u+v=w+z$ implies $u=w$ and $v=z$. This includes sums with repeated entries, such as $u+u$. Write $A=\{a_n:n\ge1\}$.
