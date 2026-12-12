
# 1. Proving That a Language is Not a CFL

## 1.1 Example 

| In The Language                                 | Not In The Language                                |
| ----------------------------------------------- | -------------------------------------------------- |
| `if:↩⋄pr⋄1↩ei:↩⋄pr⋄2↩el:↩⋄pr⋄3`                 | $\varepsilon$                                      |
| `if:↩⋄⋄pr⋄1↩ei:↩⋄⋄pr⋄2↩el:↩⋄⋄pr⋄3`             | `if:↩pr⋄1↩ei:↩pr⋄2`                               |
| `if:↩pr⋄1↩ei:↩pr⋄2↩el:↩pr⋄3`                   | `if:↩⋄⋄⋄pr⋄1↩ei:↩⋄pr⋄2↩el:↩⋄⋄pr⋄3`                |

## 1.2 Statement

$$\text{NOT } REALPY_{420} \text{ IS-A CFL}$$

## 1.3 Proof

$$\text{mk-Contradiction-proof (with ASSUMPTION = proof of } REALPY_{420} \text{ IS-A CFL)}$$

- Let $s$ be the string:

$$s = \text{if:↩}{\text{⋄}}^{p}\text{pr⋄1↩ei:↩}{\text{⋄}}^{p}\text{pr⋄2↩el:↩}{\text{⋄}}^{p}\text{pr⋄3}$$

| Statements                                                                           | Justifications                                                                                                                            |
| ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 1. $p$ `IS-A` NatNum                                                                 | `APPLY` TheCFLPumpingLemma `TO` ASSUMPTION                                                                                                |
| 2. `IF` $s \in REALPY_{420}$ `AND` $\lvert s \rvert \geq p$ `THEN` $s$ `IS-Pumpable` | `APPLY` TheCFLPumpingLemma `TO` ASSUMPTION                                                                                                |
| 3. $s \in REALPY_{420}$                                                              | `BY` $Proof_1$, Definition of Sets                                                                                                        |
| 4. $\lvert s \rvert \geq p$                                                          | `BY` DefLength, Definition of NatNums                                                                                                     |
| 5. $s$ `IS-Pumpable`                                                                 | `APPLY` $Proof_2$ `TO` `mk-AND-proof` $Proof_3 \ Proof_4$                                                                                 |
| 6. `NOT` $s$ `IS-Pumpable`                                                           | `BY` NotPumpableAnalysis `ON`<br>&nbsp; - Pumping Length: $p$<br>&nbsp; - Language: $REALPY_{420}$<br>&nbsp; - Counterexample String: $s$ |
| 7. Contradiction                                                                     | `mk-AND-proof` $Proof_5 \ Proof_6$                                                                                                        |

## 1.4 Define NotPumpableAnalysis

$$
\begin{aligned}
&\text{let NotPumpableAnalysis = mk-NotPumpable-proof(with} \\
&\quad \text{Pumping Length: } p \\
&\quad \text{Language: } REALPY_{420} \\
&\quad \text{Counterexample String: } s \\
&\quad \text{where } s \in REALPY_{420} \text{ AND } \lvert s \rvert \geq p \text{)}
\end{aligned}
$$

$$\color{red}{u}\color{blue}{v^ixy^i}\color{magenta}{z} \in REALPY_{420} \text{ for } i \geq 0 \text{ ?}$$

Every way to split $s = uvxyz$ (where $\lvert vxy \rvert \leq p$ and $\lvert vy \rvert > 0$):
- $\color{red}{u}$ is in red
- $\color{blue}{vxy}$ is in blue
- $\color{magenta}{z}$ is in magenta

| Split  | $s = uvxyz$                                                                                                                                                                                 |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| First  | <span style="color:red">if:↩</span><span style="color:blue">⋄…</span><span style="color:magenta">pr⋄1↩ei:↩⋄…pr⋄2↩el:↩⋄…pr⋄3</span>                                                          |
| Second | <span style="color:red">if:↩⋄…pr⋄1↩ei:↩</span><span style="color:blue">⋄…</span><span style="color:magenta">pr⋄2↩el:↩⋄…pr⋄3</span>                                                          |
| Third  | <span style="color:red">if:↩⋄…pr⋄1↩ei:↩⋄…pr⋄2↩el:↩</span><span style="color:blue">⋄…</span><span style="color:magenta">pr⋄3</span>                                                          |
| Fourth | <span style="color:red">if:↩</span><span style="color:blue">⋄…pr⋄1↩ei:↩⋄…</span><span style="color:magenta">pr⋄2↩el:↩⋄…pr⋄3</span>                                                          |
| Fifth  | <span style="color:red">if:↩⋄…pr⋄1↩ei:↩</span><span style="color:blue">⋄…pr⋄2↩el:↩⋄…</span><span style="color:magenta">pr⋄3</span>                                                          |

$$\color{red}{u}\color{blue}{v^ixy^i}\color{magenta}{z} \in REALPY_{420} \text{ for } i \geq 0 \text{ ? } \textbf{FALSE}$$

- For example, if $i = 2$, for splits 1 to 5, there will be an uneven amount of ⋄ in at least one section
	- An imbalance in the amount of ⋄ makes the string $\notin REALPY_{420}$
- In splits 4 and 5 it is also possible for non repeatable characters belonging to the format of $REALPY_{420}$ to be repeated
	- This makes it a rejected string if such characters are part of $v$ and $y$

---

# 2. A Turing-Recognizable Language Example

## 2.1 Statement

$$REALPY_{420} \text{ IS-A Turing Recognizable Language}$$

## 2.2 Define $M_1$

$M_1$ accepts if the input is in the language $REALPY_{420}$

Let $M_1 =$ "On input string $w$:

1. Scan the input tape from left to right to determine if the format of the string matches the structure `if:↩⋄*pr⋄1↩ei:↩⋄*pr⋄2↩el:↩⋄*pr⋄3`. If yes, continue Otherwise, reject
	- This automatically rejects strings that do not include the necessary nonrepeated characters
2. Zig-zag across the tape to cross off repeating ⋄ to track the equality
	- Find a ⋄ between the first `↩` and `pr`, then cross it off. If nothing exists, skip to step 3
	- Scan past `pr⋄1↩ei:↩` and find a ⋄ before the second `pr` and cross it off. If nothing is found, reject
	- Scan past `pr⋄2↩el:↩` and find a ⋄ before the third `pr` and cross it off. If nothing is found, reject
	- Repeat this step until all ⋄ between `↩` and `pr⋄1` are crossed off
3. Scan whatever is remaining on the tape to check for any ⋄ in the repeating areas left in the second and third sections of the string. If any exist, reject. Otherwise, accept

## 2.3 Example Table

$$\text{Let } ExampleTable_1 =$$

| String $w =$                          | $w \in REALPY_{420}$ | $M_1$ accepts $w$? |
| ------------------------------------- | -------------------- | ------------------ |
| `if:↩⋄pr⋄1↩ei:↩⋄pr⋄2↩el:↩⋄pr⋄3`       | TRUE                 | TRUE               |
| `if:↩⋄⋄pr⋄1↩ei:↩⋄⋄pr⋄2↩el:↩⋄⋄pr⋄3`   | TRUE                 | TRUE               |
| `if:↩pr⋄1↩ei:↩pr⋄2↩el:↩pr⋄3`          | TRUE                 | TRUE               |
| $\varepsilon$                         | FALSE                | FALSE              |
| `if:↩pr⋄1↩ei:↩pr⋄2`                   | FALSE                | FALSE              |
| `if:↩⋄⋄⋄pr⋄1↩ei:↩⋄pr⋄2↩el:↩⋄⋄pr⋄3`    | FALSE                | FALSE              |

## 2.4 Proof

| Statements                                                  | Justifications                                                          |
| ----------------------------------------------------------- | ----------------------------------------------------------------------- |
| 1. $M_1$ `IS-A` Turing Machine                              | `BY` DefTMHigh                                                          |
| 2. $M_1$ recognizes $REALPY_{420}$                          | `BY` $ExampleTable_1$ `COMPARING` $M_1$, $REALPY_{420}$                 |
| 3. $REALPY_{420}$ `IS-A` Turing Recognizable Language       | `APPLY` DefRecognizeLang `TO` `mk-AND-proof` $Proof_1 \ Proof_2$        |

---

# 3. A Decidable Language

## 3.1 Statement

$$L_{grad} \text{ IS-A Decidable Language}$$

## 3.2 Define $M$

- Let $D =$ DFA from HW2.2

Let $M =$ "On input string $w$:

1. Run TM $M_{DFA}$ on input $\langle D, w \rangle$
2. If $M_{DFA}$ accepts, accept. Otherwise, reject

**Termination Arguments:** This is a decider because:
- Step 1 always halts because $M_{DFA}$ is a decider
- Step 2 always halts because the result is determined only by accept or reject

## 3.3 Example Table

- Let $D =$ DFA from HW2.2

$$\text{Let } ExampleTable_2 =$$

| String $w =$ | $M_{DFA}$ on input $\langle D, w \rangle$ | $M$ on $w$? | $w \in L_{grad}$? |
| ------------ | ----------------------------------------- | ----------- | ----------------- |
| 620          | ACCEPT                                    | ACCEPT      | TRUE              |
| 642          | ACCEPT                                    | ACCEPT      | TRUE              |
| 640          | ACCEPT                                    | ACCEPT      | TRUE              |
| 40           | REJECT                                    | REJECT      | FALSE             |
| 420          | REJECT                                    | REJECT      | FALSE             |
| 6420         | REJECT                                    | REJECT      | FALSE             |

## 3.4 Proof

| Statements                                                   | Justifications                                                     |
| ------------------------------------------------------------ | ------------------------------------------------------------------ |
| 1. $M =$ "On input string $w = \dots$" `IS-A` Decider        | `BY` DefDecider                                                    |
| 2. $M$ decides $L_{grad}$                                    | `BY` $ExampleTable_2$ `COMPARING` $M$, $L_{grad}$                  |
| 3. $L_{grad}$ `IS-A` Decidable Language                      | `APPLY` DefDecideLang `TO` `mk-AND-proof` $Proof_1 \ Proof_2$      |

---
README
Total Hours: `About 20 - 24, I dont remember exactly`
Students that I worked with: `none`
Books or Websites used: `Lecture slides, Youtube`
