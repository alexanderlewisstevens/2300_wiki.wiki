
## 1.2 Applications of Propositional Logic

### Introduction

Logic is crucial in fields like mathematics, computer science, and many other disciplines. Mathematics and natural language often have imprecise or ambiguous statements. To make these statements precise, logic is applied. Key applications include:

- **Software and Hardware Specification:** Requires precision before development.
- **Computer Circuit Design:** Utilizes propositional logic rules.
- **Program Construction and Verification:** Logic helps ensure correctness.
- **Expert Systems and Puzzle Solving:** Logic is foundational in analysis and solutions.
- **Automated Proof Systems:** Some types of proofs can be constructed automatically using logic.

This section discusses how propositional logic applies across various contexts and how it is integral to numerous processes and systems.

## Applications of Propositional Logic

Translating sentences into compound statements and other types of logical expressions removes ambiguity from language. This process involves making reasonable assumptions about the intended meaning of the sentence. Once sentences are translated from English into logical expressions, we can determine their truth values, manipulate them, and use rules of inference to reason about them.

### Examples of Translation

#### Example 1

**English Sentence:**  
"You can access the Internet from campus only if you are a computer science major or you are not a freshman."

**Translation:**  
Let $a$, $c$, and $f$ represent:  
- $a$: "You can access the Internet from campus"
- $c$: "You are a computer science major"
- $f$: "You are a freshman"

The logical expression is:  
$$ a \to (c \lor \neg f) $$

#### Example 2

**English Sentence:**  
"You cannot ride the roller coaster if you are under 4 feet tall unless you are older than 16 years old."

**Translation:**  
Let $q$, $r$, and $s$ represent:  
- $q$: "You can ride the roller coaster"
- $r$: "You are under 4 feet tall"
- $s$: "You are older than 16 years old"

The logical expression is:  
$$ (r \land \neg s) \to \neg q $$

### System Specifications

Translating natural language sentences into logical expressions is essential for specifying hardware and software systems. Engineers translate requirements in natural language into precise and unambiguous specifications, using compound propositions in this process.

#### Example 3

**Specification:**  
"The automated reply cannot be sent when the file system is full."

**Translation:**  
Let $p$ denote "The automated reply can be sent" and $q$ denote "The file system is full." Then $\neg p$ represents "It is not the case that the automated reply..." (incomplete sentence). 

---

## System Specifications and Consistency

System specifications should be consistent, meaning they should not contain conflicting requirements that could lead to a contradiction. When specifications are inconsistent, it's impossible to develop a system that satisfies all of them.

### Example 4

**Determine whether these system specifications are consistent:**

1. "The diagnostic message is stored in the buffer or it is retransmitted."
2. "The diagnostic message is not stored in the buffer."
3. "If the diagnostic message is stored in the buffer, then it is retransmitted."

**Solution:**  
To determine consistency, we express them using logical expressions. Let $p$ denote "The diagnostic message is stored in the buffer", and $q$ denote "The diagnostic message is retransmitted". The specifications can then be written as $p \lor q$, $\neg p$, and $p \to q$. An assignment of truth values that makes all three specifications true must have $p$ false to make $\neg p$ true. Because we want $p \lor q$ to be true but $p$ must be false, $q$ must be true. $p \to q$ is true when $p$ is false and $q$ is true. Thus, the specifications are consistent, because they are all true when $p$ is false and $q$ is true. A truth table could also be used to confirm this.

### Example 5

**Do the system specifications in Example 4 remain consistent if the specification "The diagnostic message is not retransmitted" is added?**

**Solution:**  
Based on the reasoning in Example 4, the three specifications from that example are true only when $p$ is false and $q$ is true. However, the new specification is $\neg q$, which is false when $q$ is true. Consequently, these four specifications are inconsistent.

---
## Exercises

#### Exercise 1–6: Translate Statements into Propositional Logic

1. **Statement**: You cannot edit a protected Wikipedia entry unless you are an administrator.  
   **Propositions**:  
   - $e$: "You can edit a protected Wikipedia entry."  
   - $a$: "You are an administrator."  

2. **Statement**: You can see the movie only if you are over 18 years old or you have the permission of a parent.  
   **Propositions**:  
   - $m$: "You can see the movie."  
   - $e$: "You are over 18 years old."  
   - $p$: "You have the permission of a parent."  

3. **Statement**: You can graduate only if you have completed the requirements of your major and you do not owe money to the university and you do not have an overdue library book.  
   **Propositions**:  
   - $g$: "You can graduate."  
   - $m$: "You owe money to the university."  
   - $r$: "You have completed the requirements of your major."  
   - $b$: "You have an overdue library book."  

4. **Statement**: To use the wireless network in the airport you must pay the daily fee unless you are a subscriber to the service.  
   **Propositions**:  
   - $w$: "You can use the wireless network in the airport."  
   - $d$: "You pay the daily fee."  
   - $s$: "You are a subscriber to the service."  

5. **Statement**: You are eligible to be President of the U.S.A. only if you are at least 35 years old, were born in the U.S.A, or at the time of your birth both of your parents were citizens, and you have lived at least 14 years in the country.  
   **Propositions**:  
   - $e$: "You are eligible to be President of the U.S.A."  
   - $a$: "You are at least 35 years old."  
   - $b$: "You were born in the U.S.A."  
   - $p$: "At the time of your birth, both of your parents were citizens."  
   - $r$: "You have lived at least 14 years in the U.S.A."  

6. **Statement**: You can upgrade your operating system only if you have a 32-bit processor running at 1 GHz or faster, at least 1 GB RAM, and 16 GB free hard disk space, or a 64-bit processor running at 2 GHz or faster, at least 2 GB RAM, and at least 32 GB free hard disk space.  
   **Propositions**:  
   - $u$: "You can upgrade your operating system."  
   - $b_{32}$: "You have a 32-bit processor."  
   - $b_{64}$: "You have a 64-bit processor."  
   - $g_1$: "Your processor runs at 1 GHz or faster."  
   - $g_2$: "Your processor runs at 2 GHz or faster."  
   - $r_1$: "Your processor has at least 1 GB RAM."  
   - $r_2$: "Your processor has at least 2 GB RAM."  
   - $h_{16}$: "You have at least 16 GB free hard disk space."  
   - $h_{32}$: "You have at least 32 GB free hard disk space."  

#### Exercise 7: System Specifications Using Propositions

- **Propositions**:  
  - $p$: "The message is scanned for viruses."  
  - $q$: "The message was sent from an unknown system."  

  a) "The message is scanned for viruses whenever the message was sent from an unknown system."  
  b) "The message was sent from an unknown system but it was not scanned for viruses."  
  c) "It is necessary to scan the message for viruses whenever it was sent from an unknown system."  
  d) "When a message is not sent from an unknown system it is not scanned for viruses."

#### Exercise 8: System Specifications Using Propositions

- **Propositions**:  
  - $p$: "The user enters a valid password."  
  - $q$: "Access is granted."  
  - $r$: "The user has paid the subscription fee."  

  a) "The user has paid the subscription fee, but does not enter a valid password."  
  b) "Access is granted whenever the user has paid the subscription fee and enters a valid password."  
  c) "Access is denied if the user has not paid the subscription fee."  
  d) "If the user has not entered a valid password but has paid the subscription fee, then access is granted."

#### Exercise 9: System Specifications Consistency

- "The system is in multiuser state if and only if it is operating normally. If the system is operating normally, the kernel is functioning. The kernel is not functioning or the system is in interrupt mode. If the system is not in multiuser state, then it is in interrupt mode. The system is not in interrupt mode."

#### Exercise 10: System Specifications Consistency
- "Whenever the system software is being upgraded, users cannot access the file system."
- "If users can access the file system, then they can save new files."
- "If users cannot save new files, then the system software is not being upgraded."
#### Exercise 11: System Specifications Consistency
- "The router can send packets to the edge system only if it supports the new address space."
- "For the router to support the new address space, it is necessary that the latest software release be installed."
- "The router can send packets to the edge system if the latest software release is installed."
- "The router does not support the new address space."
#### Exercise 12: System Specifications Consistency
- "If the file system is not locked, then new messages will be queued."
- "If the file system is not locked, then the system is functioning normally, and conversely."
- "If new messages are not queued, then they will be sent to the message buffer."
- "If the file system is not locked, then new messages will be sent to the message buffer."
- "New messages will not be sent to the message buffer."
