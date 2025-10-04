# Construct truth tables and verify logical identities (1.1, 1.3); 

#### A.1 (1.1 Exercise 31)

Construct a truth table for each of these compound propositions.
> [!NOTE]- Truth Tables
> **Table A.1** — Full truth tables
>
> **(i) $p\land\neg p$, (ii) $p\lor\neg p$, (iii) $(p\lor\neg q)\to q$**
>
> | $p$ | $q$ | $\neg p$ | $\neg q$ | $p\land\neg p$ | $p\lor\neg q$ | $(p\lor\neg q)\to q$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | F | F | F | T | T |
> | T | F | F | T | F | T | F |
> | F | T | T | F | F | F | T |
> | F | F | T | T | F | T | F |
- $p \land \neg p$
- $p \lor \neg p$
- $(p \lor \neg q) \to q$
#### A.2 (1.1 Exercise 31)
Construct a truth table for each of these compound propositions.
> [!NOTE]- Truth Tables
> **Table A.2**
>
> **(i) $(p\lor q)\to(p\land q)$**
>
> | $p$ | $q$ | $p\lor q$ | $p\land q$ | $(p\lor q)\to(p\land q)$ |
> |:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T |
> | T | F | T | F | F |
> | F | T | T | F | F |
> | F | F | F | F | T |
>
> **(ii) $(p\to q)\leftrightarrow(\neg q\to\neg p)$**
>
> | $p$ | $q$ | $p\to q$ | $\neg q$ | $\neg p$ | $\neg q\to\neg p$ | $\leftrightarrow$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | T | F | F | T | T |
> | T | F | F | T | F | F | T |
> | F | T | T | F | T | T | T |
> | F | F | T | T | T | T | T |
>
> **(iii) $(p\to q)\to(q\to p)$**
>
> | $p$ | $q$ | $p\to q$ | $q\to p$ | $(p\to q)\to(q\to p)$ |
> |:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T |
> | T | F | F | T | T |
> | F | T | T | F | F |
> | F | F | T | T | T |

#### A.3 (1.1 Exercise 35)

Construct a truth table for each of these compound propositions.
> [!NOTE]- Truth Tables
> **Table A.3**
>
> **(i) $p\to\neg q$**
>
> | $p$ | $q$ | $\neg q$ | $p\to\neg q$ |
> |:-:|:-:|:-:|:-:|
> | T | T | F | F |
> | T | F | T | T |
> | F | T | F | T |
> | F | F | T | T |
>
> **(ii) $\neg p\leftrightarrow q$**
>
> | $p$ | $q$ | $\neg p$ | $\neg p\leftrightarrow q$ |
> |:-:|:-:|:-:|:-:|
> | T | T | F | F |
> | T | F | F | T |
> | F | T | T | T |
> | F | F | T | F |
>
> **(iii) $(p\to q)\lor(\neg p\to q)$**
>
> | $p$ | $q$ | $p\to q$ | $\neg p\to q$ | $\lor$ |
> |:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T |
> | T | F | F | T | T |
> | F | T | T | T | T |
> | F | F | T | F | T |
#### A.4 (1.1 Exercise 35)
Construct a truth table for each of these compound propositions.
> [!NOTE]- Truth Tables
> **Table A.4**
>
> **(i) $(p\to q)\land(\neg p\to q)$**
>
> | $p$ | $q$ | $p\to q$ | $\neg p\to q$ | $\land$ |
> |:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T |
> | T | F | F | T | F |
> | F | T | T | T | T |
> | F | F | T | F | F |
>
> **(ii) $(p\leftrightarrow q)\lor(\neg p\leftrightarrow q)$**
>
> | $p$ | $q$ | $p\leftrightarrow q$ | $\neg p\leftrightarrow q$ | $\lor$ |
> |:-:|:-:|:-:|:-:|:-:|
> | T | T | T | F | T |
> | T | F | F | T | T |
> | F | T | F | T | T |
> | F | F | T | F | T |
>
> **(iii) $(\neg p\leftrightarrow \neg q)\leftrightarrow(p\leftrightarrow q)$**
>
> | $p$ | $q$ | $\neg p$ | $\neg q$ | $\neg p\leftrightarrow \neg q$ | $p\leftrightarrow q$ | $\leftrightarrow$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | F | F | T | T | T |
> | T | F | F | T | F | F | T |
> | F | T | T | F | F | F | T |
> | F | F | T | T | T | T | T |

#### A.5 (1.1 Exercise 37)
Construct a truth table for each of these compound propositions.
- $p \to (\neg q \lor r)$
- $\neg p \to (q \to r)$
- $(p \to q) \lor (\neg p \to r)$
> [!NOTE]- Truth Tables
> **Table A.5**
>
> **(i) $p\to(\neg q\lor r)$**
>
> | $p$ | $q$ | $r$ | $\neg q$ | $\neg q\lor r$ | $p\to(\neg q\lor r)$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | T | F | T | T |
> | T | T | F | F | F | F |
> | T | F | T | T | T | T |
> | T | F | F | T | T | T |
> | F | T | T | F | T | T |
> | F | T | F | F | F | T |
> | F | F | T | T | T | T |
> | F | F | F | T | T | T |
>
> **(ii) $\neg p\to(q\to r)$**
>
> | $p$ | $q$ | $r$ | $\neg p$ | $q\to r$ | $\neg p\to(q\to r)$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | T | F | T | T |
> | T | T | F | F | F | T |
> | T | F | T | F | T | T |
> | T | F | F | F | T | T |
> | F | T | T | T | T | T |
> | F | T | F | T | F | F |
> | F | F | T | T | T | T |
> | F | F | F | T | T | T |
>
> **(iii) $(p\to q)\lor(\neg p\to r)$**
>
> | $p$ | $q$ | $r$ | $p\to q$ | $\neg p\to r$ | $\lor$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T | T |
> | T | T | F | T | T | T |
> | T | F | T | F | T | T |
> | T | F | F | F | T | T |
> | F | T | T | T | T | T |
> | F | T | F | T | F | T |
> | F | F | T | T | T | T |
> | F | F | F | T | F | T |
#### A.6 (1.1 Exercise 37)
Construct a truth table for each of these compound propositions.
- $(p \to q) \land (\neg p \to r)$
- $(p \leftrightarrow q) \lor (\neg q \leftrightarrow r)$
- $(\neg p \leftrightarrow \neg q) \leftrightarrow (q \leftrightarrow r)$
> [!NOTE]- Truth Tables
> **Table A.6**
>
> **(i) $(p\to q)\land(\neg p\to r)$**
>
> | $p$ | $q$ | $r$ | $p\to q$ | $\neg p\to r$ | $\land$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T | T |
> | T | T | F | T | T | T |
> | T | F | T | F | T | F |
> | T | F | F | F | T | F |
> | F | T | T | T | T | T |
> | F | T | F | T | F | F |
> | F | F | T | T | T | T |
> | F | F | F | T | F | F |
>
> **(ii) $(p\leftrightarrow q)\lor(\neg q\leftrightarrow r)$**
>
> | $p$ | $q$ | $r$ | $p\leftrightarrow q$ | $\neg q\leftrightarrow r$ | $\lor$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | F | T |
> | T | T | F | T | T | T |
> | T | F | T | F | T | T |
> | T | F | F | F | F | F |
> | F | T | T | F | F | F |
> | F | T | F | F | T | T |
> | F | F | T | T | T | T |
> | F | F | F | T | F | T |
>
> **(iii) $(\neg p\leftrightarrow\neg q)\leftrightarrow(q\leftrightarrow r)$**
>
> | $p$ | $q$ | $r$ | $\neg p\leftrightarrow\neg q$ | $q\leftrightarrow r$ | $\leftrightarrow$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T | T |
> | T | T | F | T | F | F |
> | T | F | T | F | F | T |
> | T | F | F | F | T | F |
> | F | T | T | F | T | F |
> | F | T | F | F | F | T |
> | F | F | T | T | F | F |
> | F | F | F | T | T | T |

#### A.7 (1.3 Exercise 6)
Use a truth table to verify the first De Morgan law $\neg(p \land q) \equiv \neg p \lor \neg q$.
> [!NOTE]- Solution
> Truth table shows $\neg(p\land q)$ and $\neg p\lor\neg q$ match in all 4 rows; hence a **tautology** of the equivalence.

#### A.8 (1.3 Exercise 7)
Use De Morgan's laws to find the negation of each of the following statements:
- a) Jan is rich and happy.
- b) Carlos will bicycle or run tomorrow.
> [!NOTE]- Solution
> a) $\neg(\text{Jan is rich and happy})$ $\equiv$ Jan is **not** rich **or** **not** happy.
> 
> b) $\neg(\text{Carlos will bicycle or run})$ $\equiv$ Carlos will **not** bicycle **and** will **not** run.

#### A.9 (1.3 Exercise 8)
Use De Morgan’s laws to find the negation of each of the following statements.
   - Kwame will take a job in industry or go to graduate school.
   - Yoshiko knows Java and calculus.
   - James is young and strong.
   - Rita will move to Oregon or Washington.
> [!NOTE]- Solution
> - Not (Kwame will take a job in industry **or** go to graduate school) $\Rightarrow$ Kwame will **not** take a job in industry **and** will **not** go to graduate school.
> - Not (Yoshiko knows Java **and** calculus) $\Rightarrow$ Yoshiko does **not** know Java **or** does **not** know calculus (at least one).
> - Not (James is young **and** strong) $\Rightarrow$ James is **not** young **or** **not** strong.
> - Not (Rita will move to Oregon **or** Washington) $\Rightarrow$ Rita will **not** move to Oregon **and** will **not** move to Washington.

# Translate between natural language statements and propositional/predicate logic (1.1, 1.4); 


#### B.1 (1.4 Exercise 9)
Let $P(x)$ be the statement "x can speak Russian" and let $Q(x)$ be the statement "x knows the computer language C++." Express each of these sentences in terms of $P(x)$, $Q(x)$, quantifiers, and logical connectives. The domain for quantifiers consists of all students at your school.
   - a) There is a student at your school who can speak Russian and who knows C++.
   - b) There is a student at your school who can speak Russian but who doesn’t know C++.
   - c) Every student at your school either can speak Russian or knows C++.
   - d) No student at your school can speak Russian or knows C++.

> [!NOTE]- Answer
> a) $\exists x\,(P(x)\land Q(x))$ 
> b) $\exists x\,(P(x)\land \neg Q(x))$ 
> c) $\forall x\,(P(x)\lor Q(x))$ 
> d) $\neg\exists x\,(P(x)\lor Q(x))\equiv \forall x\,(\neg P(x)\land\neg Q(x))$.

> [!NOTE]- Reasoning
$\mathfrak{U}=\text{"all students in our school"}$
$\exists x, (P(x)\wedge Q(x))$
$\exists x, (P(x)\wedge \lnot Q(x)$
$\forall x, (P(x)\vee Q(x))$
"No student at your school can speak Russian or knows C++."$\equiv$ 
"There does not exist a student that can speak russian or knows C++"$\equiv$ $\lnot (\exists x,(P(x)\vee Q(x) ) )$
"Every Student does not know either Russian or C++"$\equiv$ $\forall x, \lnot P(x) \land \lnot Q(x)$
"Every student does not know Russian AND Every student does not know C++" $\equiv$ $[\forall x, \lnot P(x)] \land \forall x, \lnot Q(x)$

#### B.2 ( 1.4 Exercise 10)
Let $C(x)$ be the statement "x has a cat," let $D(x)$ be the statement "x has a dog," and let $F(x)$ be the statement "x has a ferret." Express each of these statements in terms of $C(x)$, $D(x)$, $F(x)$, quantifiers, and logical connectives. Let the domain consist of all students in your class.

> [!NOTE]- Solution
a) A student in your class has a cat, a dog, and a ferret.
$\exists x, C(x)\wedge D(x)\wedge F(x)$
b) All students in your class have a cat, a dog, or a ferret.
$\forall x, C(x)\vee D(x)\vee F(x)$
c) Some student in your class has a cat and a ferret, but not a dog.
$\exists x, C(x)\wedge F(x)\wedge (\lnot D(x))$
d) No student in your class has a cat, a dog, and a ferret.
$\lnot (\exists x (C(x)\wedge D(x)\wedge F(x)), )$
$\forall x \lnot (C(x)\wedge D(x)\wedge F(x))$
e) For each of the three animals, cats, dogs, and ferrets, there is a student in your class who has this animal as a pet.
$\exists x,C(x)\wedge \exists x, D(x)\wedge \exists x F(x)$
Use **distinct witnesses**: $\exists x\,C(x)\;\land\;\exists y\,D(y)\;\land\;\exists z\,F(z)$ (do not reuse the same bound variable).
#### B.3 (1.4 Exercise 23)
Translate in two ways each of these statements into logical expressions using predicates, quantifiers, and logical connectives. First, let the domain consist of the students in your class and second, let it consist of all people.
   - a) Someone in your class can speak Hindi.
   - b) Everyone in your class is friendly.
   - c) There is a person in your class who was not born in California.
   - d) A student in your class has been in a movie.
   - e) No student in your class has taken a course in logic programming.

> [!NOTE]- Solution
> (Domain = your class) 
> a) $\exists x\,H(x)$; (All people) $\exists x\,(\text{InClass}(x)\land H(x))$.  
> b) $\forall x\,F(x)$; (All people) $\forall x\,(\text{InClass}(x)\to F(x))$.  
> c) $\exists x\,\neg B_{CA}(x)$; (All people) $\exists x\,(\text{InClass}(x)\land \neg B_{CA}(x))$.  
> d) $\exists x\,M(x)$; (All people) $\exists x\,(\text{InClass}(x)\land M(x))$.  
> e) $\neg\exists x\,L(x)$; (All people) $\neg\exists x\,(\text{InClass}(x)\land L(x))$.

#### B.4 (1.4 Exercise 24)
Translate in two ways each of these statements into logical expressions using predicates, quantifiers, and logical connectives. First, let the domain consist of the students in your class and second, let it consist of all people.
   - a) Everyone in your class has a cellular phone.
   - b) Somebody in your class has seen a foreign movie.
   - c) There is a person in your class who cannot swim.
   - d) All students in your class can solve quadratic equations.
   - e) Some student in your class does not want to be rich.

> [!NOTE]- Solution
> (Domain = your class) 
> a) $\forall x\,C(x)$; 
> b) $\exists x\,F(x)$; 
> c) $\exists x\,\neg S(x)$; 
> d) $\forall x\,Q(x)$; 
> e) $\exists x\,\neg R(x)$.  
> (All people) prefix each with $\text{InClass}(x)\to$ for universals and $\text{InClass}(x)\land$ for existentials.

#### B.5 (1.4 Exercise 30)
Suppose the domain of the propositional function $P(x, y)$ consists of pairs $x$ and $y$, where $x$ is 1, 2, or 3 and $y$ is 1, 2, or 3. Write out these propositions using disjunctions and conjunctions.
   - a) $\exists x P(x, 3)$ 
   - b) $\forall y P(1, y)$
   - c) $\exists y \neg P(2, y)$ 
   - d) $\forall x \neg P(x, 2)$

> [!NOTE]- Solution
> a) $P(1,3)\lor P(2,3)\lor P(3,3)$  
> b) $P(1,1)\land P(1,2)\land P(1,3)$  
> c) $\neg P(2,1)\lor \neg P(2,2)\lor \neg P(2,3)$  
> d) $\neg P(1,2)\land \neg P(2,2)\land \neg P(3,2)$

#### B.6 (1.4 Exercise 59)
Let $P(x)$, $Q(x)$, and $R(x)$ be the statements "x is a professor," "x is ignorant," and "x is vain," respectively. Express each of these statements using quantifiers; logical connectives; and $P(x)$, $Q(x)$, and $R(x)$, where the domain consists of all people.
- a) No professors are ignorant.  
- b) All ignorant people are vain.  
- c) No professors are vain.  
- d) Does (c) follow from (a) and (b)?
> [!NOTE]- Solution
>a) $\forall x\,(P(x)\to \neg Q(x))$ 
>b) $\forall x\,(Q(x)\to R(x))$ 
>c) $\forall x\,(P(x)\to \neg R(x))$
>d) Yes: from (a) and (b), $P\to\neg Q$ and $Q\to R$ imply $P\to\neg R$ by contrapositive chaining.

#### B.7 (1.4 Exercise 60)
Let $P(x)$, $Q(x)$, and $R(x)$ be the statements "x is a clear explanation," "x is satisfactory," and "x is an excuse," respectively. Suppose that the domain for $x$ consists of all English text. Express each of these statements using quantifiers, logical connectives, and $P(x)$, $Q(x)$, and $R(x)$.
- a) All clear explanations are satisfactory.  
- b) Some excuses are unsatisfactory.  
- c) Some excuses are not clear explanations.

> [!NOTE]- Solution
> a) $\forall x\,(P(x)\to Q(x))$ 
> b) $\exists x\,(R(x)\land \neg Q(x))$ 
> c) $\exists x\,(R(x)\land \neg P(x))$.

# Negate quantified statements (1.4); 

#### C.1 (1.4 Exercise 32)
Express each of these statements using quantifiers. Then form the negation of the statement so that no negation is to the left of a quantifier. Next, express the negation in simple English.
- **a)** All dogs have fleas.
- **b)** There is a horse that can add.
- **c)** Every koala can climb.
- **d)** No monkey can speak French.
- **e)** There exists a pig that can swim and catch fish.

> [!NOTE]- Solution
> a) $\forall x\,(D(x)\to F(x))$; negation: $\exists x\,(D(x)\land \neg F(x))$ $\Rightarrow$ There is a dog without fleas.  
> b) $\exists x\,(H(x)\land A(x))$; negation: $\forall x\,(H(x)\to \neg A(x))$ $\Rightarrow$ No horse can add.  
> c) $\forall x\,(K(x)\to C(x))$; negation: $\exists x\,(K(x)\land \neg C(x))$ $\Rightarrow$ Some koala cannot climb.  
> d) $\forall x\,(M(x)\to \neg S_F(x))$; negation: $\exists x\,(M(x)\land S_F(x))$ $\Rightarrow$ Some monkey can speak French.  
> e) $\exists x\,(P(x)\land S(x)\land G(x))$; negation: $\forall x\,(P(x)\to (\neg S(x)\lor \neg G(x)))$.

#### C.2(1.4 Exercise 33)
Express each of these statements using quantifiers. Then form the negation of the statement, so that no negation is to the left of a quantifier. Next, express the negation in simple English.

- **a)** Some old dogs can learn new tricks.
- **b)** No rabbit knows calculus.
- **c)** Every bird can fly.
- **d)** There is no dog that can talk.
- **e)** There is no one in this class who knows French and Russian.

> [!NOTE]- Solution
> a) $\exists x\,(O(x)\land T(x))$; negation: $\forall x\,(O(x)\to \neg T(x))$.  
> b) $\forall x\,(R(x)\to \neg C(x))$; negation: $\exists x\,(R(x)\land C(x))$.  
> c) $\forall x\,(B(x)\to F(x))$; negation: $\exists x\,(B(x)\land \neg F(x))$.  
> d) $\neg\exists x\,(D(x)\land T(x))\equiv \forall x\,(D(x)\to \neg T(x))$; negation: $\exists x\,(D(x)\land T(x))$.  
> e) $\neg\exists x\,(C(x)\land R(x))$; negation: $\exists x\,(C(x)\land R(x))$.

#### C.3 (1.4 Exercise 34)
Express the negation of these propositions using quantifiers, and then express the negation in English.

- **a)** Some drivers do not obey the speed limit.
- **b)** All Swedish movies are serious.
- **c)** No one can keep a secret.
- **d)** There is someone in this class who does not have a good attitude.

> [!NOTE]- Solution
> a) Negation: $\forall x\,(D(x)\to \text{obeys}(x))$ $\Rightarrow$ Everyone obeys the speed limit.  
> b) Negation: $\exists x\,(S(x)\land \neg \text{serious}(x))$ $\Rightarrow$ Some Swedish movie is not serious.  
> c) Negation: $\exists x\,\text{canKeepSecret}(x)$ $\Rightarrow$ Someone can keep a secret.  
> d) Negation: $\forall x\,(\text{InClass}(x)\to \text{goodAttitude}(x))$.

#### C.4 (1.4 Exercise 35)
Find a counterexample, if possible, to these universally quantified statements, where the domain for all variables consists of all integers.
- **a)** $\forall x (x^2 \ge x)$
- **b)** $\forall x (x > 0 \lor x < 0)$
- **c)** $\forall x (x = 1)$

> [!NOTE]- Solution
> a) Always True.  
> b) False for $x=0$ (neither $>0$ nor $<0$).  
> c) False for $x=0$ and $x=2$ (indeed for any $x\ne 1$).

# Recognize tautologies, contradictions, contingencies (1.2/1.3); 

#### D.1 (1.2 Exercise 9)
Determine if the system is consistent or not. If it is consistent, state an assignment that satisfies all conditions.
- "The system is in multiuser state if and only if it is operating normally. If the system is operating normally, the kernel is functioning. The kernel is not functioning or the system is in interrupt mode. If the system is not in multiuser state, then it is in interrupt mode. The system is not in interrupt mode."
>[!NOTE]- Solution
>Let $M$ = multiuser, $N$ = normal, $K$ = kernel functioning, $I$ = interrupt mode. From premises: $M\leftrightarrow N$, $N\to K$, $\neg K\lor I$, $\neg M\to I$, $\neg I$. From $\neg I$ and $\neg K\lor I$ we get $\neg K$ is true, so $\lnot K$. Then by contrapositive of $N\to K$, we get $\lnot N$. From $M\leftrightarrow N$ we also get $\lnot M$. From $\lnot M \to I$ we obtain $I$, which contradicts $\neg I$.
Therefore the system is inconsistent; no assignment satisfies all conditions.

#### D.2 (1.2 Exercise 10)
Determine if the system is consistent or not. If it is consistent, state an assignment that satisfies all conditions. 

- "Whenever the system software is being upgraded, users cannot access the file system."
- "If users can access the file system, then they can save new files."
- "If users cannot save new files, then the system software is not being upgraded."

>[!NOTE]- Solution
>The system is consistent. Let $U$ = users can access the file system, $S$ = users can save new files, and $G$ = the software is being upgraded. The premises are:
> 1.	$G \to \lnot U$
> 2.	$U \to S$
> 3.	$\lnot S \to \lnot G$
> Take $G = \text{false}$ (software not being upgraded). Then (1) is satisfied vacuously. Choose $U = \text{true}$ (users can access the file system), which forces $S = \text{true}$ (users can save new files) by (2). With $S = \text{true}$, premise (3) holds automatically.
> 
Assignment: The software is not being upgraded, users can access the file system, and users can save new files. All premises are satisfied.

#### D.3 (1.2 Exercise 11)
Determine if the system is consistent or not. If it is consistent, state an assignment that satisfies all conditions.

- "The router can send packets to the edge system only if it supports the new address space."
- "For the router to support the new address space, it is necessary that the latest software release be installed."
- "The router can send packets to the edge system if the latest software release is installed."
- "The router does not support the new address space."


> [!NOTE]- Solution
> The system is consistent. Let
> 	•	$S$ = “the router can send to the edge system,”
> 	•	$A$ = “the router supports the new address space,”
> 	•	$L$ = “the latest software release is installed.”
> 
> The premises translate as:
> 	1.	$S \to A$
> 	2.	$A \to L$
> 	3.	$L \to S$
> 	4.	$\lnot A$
> 
> From (4) we know $A = \text{false}$. By (1), the contrapositive gives $\lnot A \to \lnot S$, so $S = \text{false}$. By (3), the contrapositive gives $\lnot S \to \lnot L$, so $L = \text{false}$.
> 
> Assignment: $S = \text{false},\ A = \text{false},\ L = \text{false}$.
> 
> In words: the router does not support the new address space, it cannot send packets to the edge system, and the latest software release is not installed. All premises are satisfied.
> 
#### D.4 (1.2 Exercise 12)
Determine if the system is consistent or not. If it is consistent, state an assignment that satisfies all conditions.
- "If the file system is not locked, then new messages will be queued."
- "If the file system is not locked, then the system is functioning normally, and conversely."
- "If new messages are not queued, then they will be sent to the message buffer."
- "If the file system is not locked, then new messages will be sent to the message buffer."
- "New messages will not be sent to the message buffer."


> [!NOTE]- Solution
> The system is consistent. Let
> 	•	$L$ = “file system locked,”
> 	•	$Q$ = “new messages queued,”
> 	•	$N$ = “system functioning normally,”
> 	•	$B$ = “new messages sent to buffer.”
> 
> Premises:
> 	1.	$\lnot L \to Q$
> 	2.	$\lnot L \leftrightarrow N$
> 	3.	$\lnot Q \to B$
> 	4.	$\lnot L \to B$
> 	5.	$\lnot B$
> 
> From (5), $B = \text{false}$. By (3), this forces $Q = \text{true}$. To satisfy (4), we must have $\lnot L = \text{false}$, so $L = \text{true}$. Then (2) gives $N = \text{false}$.
> 
> Assignment: $L = \text{true},\ Q = \text{true},\ N = \text{false},\ B = \text{false}$.
> 
> In words: the file system is locked, new messages are queued, the system is not functioning normally, and new messages are not sent to the buffer. All premises are satisfied.

#### D.5 (1.3 Exercise 60)
Show that the negation of an unsatisfiable compound proposition is a tautology and the negation of a compound proposition that is a tautology is unsatisfiable.

> [!NOTE]- Solution
> 
Consider the definitions of tautology, contradiction, contingency and satisfiability
tautology=: a compound prop such that for all assignments of variables, the proposition is true.
contradiction= a compound prop such that for all assignment of variables, the proposition is false.
contingency= a compound proposition that is either neither a tautology nor a contradiction
satisfiable = a compound proposition such that there exists an assignment of variables such that the proposition is true.
Suppose that a prop is unsatisfiable. Since unsatisfiable = not satisfiable, we have 
There does not exist an assignment of variables such that the proposition is true.
Therefore, for all assignments of variables, the proposition is false.
This is the definition of a contradiction. 
Therefore, the negation of an unsatisfiable proposition is true for all assignments (a **tautology**), and the negation of a tautology is false for all assignments (**unsatisfiable**).

# Work with conditionals, biconditionals, and their equivalences (1.1, 1.3).

#### E.1 (1.1 Exercise 38)
Construct a truth table for $((p \to q) \to r) \to s$.
> [!NOTE]- Truth Table
> **Table E.1** — $((p\to q)\to r)\to s$
>
> | $p$ | $q$ | $r$ | $s$ | $p\to q$ | $(p\to q)\to r$ | $((p\to q)\to r)\to s$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T | T | T |
> | T | T | T | F | T | T | F |
> | T | T | F | T | T | F | T |
> | T | T | F | F | T | F | T |
> | T | F | T | T | F | T | T |
> | T | F | T | F | F | T | F |
> | T | F | F | T | F | T | T |
> | T | F | F | F | F | T | F |
> | F | T | T | T | T | T | T |
> | F | T | T | F | T | T | F |
> | F | T | F | T | T | F | T |
> | F | T | F | F | T | F | T |
> | F | F | T | T | T | T | T |
> | F | F | T | F | T | T | F |
> | F | F | F | T | T | F | T |
> | F | F | F | F | T | F | T |

#### E.2 (1.1 Exercise 39)
Construct a truth table for $(p \leftrightarrow q) \leftrightarrow (r \leftrightarrow s)$.
> [!NOTE]- Truth Table
> **Table E.2** — $(p\leftrightarrow q)\leftrightarrow(r\leftrightarrow s)$
>
> | $p$ | $q$ | $r$ | $s$ | $p\leftrightarrow q$ | $r\leftrightarrow s$ | $\leftrightarrow$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T | T | T |
> | T | T | T | F | T | F | F |
> | T | T | F | T | T | F | F |
> | T | T | F | F | T | T | T |
> | T | F | T | T | F | T | F |
> | T | F | T | F | F | F | T |
> | T | F | F | T | F | F | T |
> | T | F | F | F | F | T | F |
> | F | T | T | T | F | T | F |
> | F | T | T | F | F | F | T |
> | F | T | F | T | F | F | T |
> | F | T | F | F | F | T | F |
> | F | F | T | T | T | T | T |
> | F | F | T | F | T | F | F |
> | F | F | F | T | T | F | F |
> | F | F | F | F | T | T | T |

#### E.3 (1.3 Exercise 10)
Show that each of these conditional statements is a tautology by using truth tables.
- $[\neg p \land (p \lor q)] \rightarrow q$
- $[(p \rightarrow q) \land (q \rightarrow r)] \rightarrow (p \rightarrow r)$
> [!NOTE]- Truth Tables
> **Table E.3(i)** — $[\neg p\land(p\lor q)]\to q$
>
> | $p$ | $q$ | $\neg p$ | $p\lor q$ | $\neg p\land(p\lor q)$ | $\to q$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | F | T | F | T |
> | T | F | F | T | F | T |
> | F | T | T | T | T | T |
> | F | F | T | F | F | T |
>
> **Table E.3(ii)** — $[(p\to q)\land(q\to r)]\to(p\to r)$
>
> | $p$ | $q$ | $r$ | $p\to q$ | $q\to r$ | $\land$ | $p\to r$ | $\to$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T | T | T | T |
> | T | T | F | T | F | F | F | T |
> | T | F | T | F | T | F | T | T |
> | T | F | F | F | T | F | F | T |
> | F | T | T | T | T | T | T | T |
> | F | T | F | T | F | F | T | T |
> | F | F | T | T | T | T | T | T |
> | F | F | F | T | T | T | T | T |

#### E.4 (1.3 Exercise 10)
- $[p \land (p \rightarrow q)] \rightarrow q$
- $[(p \lor q) \land (p \rightarrow r) \land (q \rightarrow r)] \rightarrow r$
> [!NOTE]- Truth Tables
> **Table E.4(i)** — $[p\land(p\to q)]\to q$
>
> | $p$ | $q$ | $p\to q$ | $p\land(p\to q)$ | $\to q$ |
> |:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T |
> | T | F | F | F | T |
> | F | T | T | F | T |
> | F | F | T | F | T |
>
> **Table E.4(ii)** — $[(p\lor q)\land(p\to r)\land(q\to r)]\to r$
>
> | $p$ | $q$ | $r$ | $p\lor q$ | $p\to r$ | $q\to r$ | $\land\land$ | $\to r$ |
> |:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T | T | T | T |
> | T | T | F | T | F | F | F | T |
> | T | F | T | T | T | T | T | T |
> | T | F | F | T | F | T | F | T |
> | F | T | T | T | T | T | T | T |
> | F | T | F | T | T | F | F | T |
> | F | F | T | F | T | T | F | T |
> | F | F | F | F | T | T | F | T |

#### E.5 (1.3 Exercise 22)
Show that $(p \rightarrow q) \land (p \rightarrow r)$ and $p \rightarrow (q \land r)$ are logically equivalent.
> [!NOTE]- Truth Table
> **Table E.5** — $(p\to q)\land(p\to r)$ vs $p\to(q\land r)$
>
> | $p$ | $q$ | $r$ | $p\to q$ | $p\to r$ | $\land$ | $q\land r$ | $p\to(q\land r)$ | Equal? |
> |:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T | T | T | T | T |
> | T | T | F | T | F | F | F | F | T |
> | T | F | T | F | T | F | F | F | T |
> | T | F | F | F | F | F | F | F | T |
> | F | T | T | T | T | T | T | T | T |
> | F | T | F | T | T | T | F | T | T |
> | F | F | T | T | T | T | F | T | T |
> | F | F | F | T | T | T | F | T | T |

#### E.6 (1.3 Exercise 23)
Show that $(p \rightarrow r) \land (q \rightarrow r)$ and $(p \lor q) \rightarrow r$ are logically equivalent.
> [!NOTE]- Truth Table
> **Table E.6** — $(p\to r)\land(q\to r)$ vs $(p\lor q)\to r$
>
> | $p$ | $q$ | $r$ | $p\to r$ | $q\to r$ | $\land$ | $p\lor q$ | $(p\lor q)\to r$ | Equal? |
> |:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T | T | T | T | T |
> | T | T | F | F | F | F | T | F | T |
> | T | F | T | T | T | T | T | T | T |
> | T | F | F | F | T | F | T | F | T |
> | F | T | T | T | T | T | T | T | T |
> | F | T | F | T | F | F | T | F | T |
> | F | F | T | T | T | T | F | T | T |
> | F | F | F | T | T | T | F | T | T |

#### E.7 (1.3 Exercise 24)
Show that $(p \rightarrow q) \lor (p \rightarrow r)$ and $p \rightarrow (q \lor r)$ are logically equivalent.
> [!NOTE]- Truth Table
> **Table E.7** — $(p\to q)\lor(p\to r)$ vs $p\to(q\lor r)$
>
> | $p$ | $q$ | $r$ | $p\to q$ | $p\to r$ | $\lor$ | $q\lor r$ | $p\to(q\lor r)$ | Equal? |
> |:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
> | T | T | T | T | T | T | T | T | T |
> | T | T | F | T | F | T | T | T | T |
> | T | F | T | F | T | T | T | T | T |
> | T | F | F | F | F | F | F | F | T |
> | F | T | T | T | T | T | T | T | T |
> | F | T | F | T | T | T | T | T | T |
> | F | F | T | T | T | T | T | T | T |
> | F | F | F | T | T | T | F | T | T |