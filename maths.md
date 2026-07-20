
# 1)  likelihood, maximum likelihood estimation (mle) and probabilistic interpretation

# 2) Entropy in Information theory
- Chaoticness due to randomness
- Decision tree: 
	|---|---|---|
	|gender|professor|downloads|
	|M|Programmer|Github|
	|F|Student|Songs|
	|M|Programmer|Github|
	|F|Programmer|Java|
	|M|Student|GTA|
	|M|Student|Songs|
	|---|---|---|
- Tree
```mermaid
flowchart TD
gender --Male--> M(professor)
gender --Female--> F(professor)

M(professor) --programmer--> prog(Github)
M(student) --student--> std(download)
std(download) --> dg(GTA)
std(download) --> ds(Songs)

```
# Entropy  
- Measured disorder 
- ID3 Algo used (in decision tree spilt) (Iterative Dichotomiser)
- Entropy $\propto$ information Gain
- Entropy Formula: $H(X)= −\sum{x \in \chi}​ P(x)log_b​ P(x)$
	Where:
	- b is the base of the logarithm (usually 2 for bits, 𝑒 for nats)
	- $H(X) ≥ 0$
	- Convention: $0log⁡0=0$.
	- if 0 then, minimal entropy  
		purer label
	- if 1 then , maximum entropy (equally likely )
		higher uncertainity about class label
- Post Pruning  : first create nodes then prune the necessary nodes