# The original lower and upper bounds on point set reflexivity

## Original statement

For every $n\ge 3$, prove $\lfloor n/4\rfloor\le\rho(n)\le\lceil n/2\rceil$.

## Source or original work

TOPP summarizes Corollary 3.3 of Arkin and coauthors. Their construction controls the number of interior points.

## Definitions and assumptions

Let $S$ consist of $n\ge 3$ distinct points of the real plane with no three collinear. A polygonalization is a simple closed polygon visiting each point exactly once and no others as vertices. A reflex vertex has interior angle greater than $\pi$. Let $\rho(S)$ minimize the number of reflex vertices over these polygons and $\rho(n)$ maximize this minimum over all such sets.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Reflexivity of Point Sets

https://raw.githubusercontent.com/edemaine/topp/f351b28cdf824f3863ab526ae230303789cee27f/Problems/P.000066

File SHA-256: 1f227b08df7a57963e4fce5ecbbe7fa6c7e090c15fa7e0a58d38db366c5a4aa8

Problem 66, Partial and Related Results, original bounds

In~\cite{afhmnss-orps-03} the authors prove
that
$\lfloor n/4 \rfloor \le \rho(n)  \le \lceil n/2 \rceil$
