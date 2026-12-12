
# 1. CFLs and Concatenation

## 1.1 Statement

$$\text{IF } L_1 \text{ IS-A CFL AND } L_2 \text{ IS-A CFL THEN } L_1 \circ L_2 \text{ IS-A CFL}$$

## 1.2 Proof

$$\text{mk-IFTHEN-proof (with ASSUMPTION = } L_1 \text{ IS-A CFL AND } L_2 \text{ IS-A CFL)}$$

| Statements                                             | Justifications                                                                    |
| ------------------------------------------------------ | --------------------------------------------------------------------------------- |
| 1. $L_1$ `IS-A` CFL                                    | `FIRST` ASSUMPTION                                                                |
| 2. $L_2$ `IS-A` CFL                                    | `SECOND` ASSUMPTION                                                               |
| 3. $P_1$ `IS-A` PDA Machine AND $P_1$ recognizes $L_1$ | `APPLY` CFLIFFPDA $\Rightarrow$ `TO` $Proof_1$                                    |
| 4. $P_2$ `IS-A` PDA Machine AND $P_2$ recognizes $L_2$ | `APPLY` CFLIFFPDA $\Rightarrow$ `TO` $Proof_2$                                    |
| 5. Let $P = Concat_{PDA}(P_1, P_2)$ `IS-A` PDA Machine | `APPLY` $Concat_{PDA} : PDA \times PDA \rightarrow PDA$ `TO` $Proof_3$  $Proof_4$ |
| 6. $P$ recognizes $L_1 \circ L_2$                      | `BY` $ExampleTable_1$ `COMPARING` $P$, $L_1 \circ L_2$                            |
| 7. $L_1 \circ L_2$ `IS-A` CFL                          | `APPLY` CFLIFFPDA $\leftarrow$ `TO` `mk-AND-proof` $Proof_5 \ Proof_6$            |

## 1.3 Define $Concat_{PDA}$

$$Concat_{PDA} : PDA \times PDA \rightarrow PDA$$

$Concat_{PDA}(P_1, P_2) = P$ where:
	&emsp; Let $(Q_1, \Sigma_1, \Gamma_1, \delta_1, q_1, F_1) =$ `get-PDA-parts`$(P_1)$
	&emsp; Let $(Q_2, \Sigma_2, \Gamma_2, \delta_2, q_2, F_2) =$ `get-PDA-parts`$(P_2)$
	&emsp; $P =$ `mk-PDA`$(Q, \Sigma, \Gamma, \delta, q_0, F)$ where:
	&emsp;&emsp;$Q = Q_1 \cup Q_2$
	&emsp;&emsp;$\Sigma = \Sigma_1 \cup \Sigma_2$
	&emsp;&emsp;$\Gamma = \Gamma_1 \cup \Gamma_2 \cup \{\$\}$ where $\$ \notin \Gamma_2$
	&emsp;&emsp;$\delta : Q \times \Sigma_\varepsilon \times \Gamma_\varepsilon \rightarrow \mathcal{P}(Q \times \Gamma_\varepsilon)$ is described below:
	&emsp;&emsp;$q_0 = q_1$
	&emsp;&emsp;$F = F_2$

$$
\delta(q, a, b) =
\begin{cases}
\delta_1(q, a, b) & \text{if } q \in Q_1,\ a \in \Sigma_{1\varepsilon},\ b \in \Gamma_{1\varepsilon},\ q \notin F_1 \\
\delta_1(q, a, b) & \text{if } q \in F_1,\ a \in \Sigma_{1\varepsilon},\ b \in \Gamma_{1\varepsilon},\ a \neq \varepsilon,\ b \neq \varepsilon \\
\delta_1(q, a, b) \cup \{(q_2, \$)\} & \text{if } q \in F_1,\ a = \varepsilon,\ b = \varepsilon \\
\delta_2(q, a, b) & \text{if } q \in Q_2,\ a \in \Sigma_{2\varepsilon},\ b \in \Gamma_{2\varepsilon} \\
\emptyset & \text{otherwise}
\end{cases}
$$

## 1.4 

- Let $L = L_1 \circ L_2$
- Let $P = Concat_{PDA}(P_1, P_2)$
$$\text{Let } ExampleTable_1 =$$

| Let String $s =$                                                      | $s \in L$? | Run $P$ on $s$? | Justifications                                                                    |
| --------------------------------------------------------------------- | ---------- | --------------- | --------------------------------------------------------------------------------- |
| $s = ab$, $a \in L_1$, $b \in L_2$                                    | TRUE       | ACCEPT          | $q_1 \dots f_1, q_2 \dots f_2$ where $f_1 \in F_1$ and $f_2 \in F_2$              |
| $s = a$, $a \in L_1$, $b \in L_2$                                     | TRUE       | ACCEPT          | $q_1 \dots f_1, q_2 \dots f_2$                                                    |
| $s = b$, $a \in L_1$, $b \in L_2$                                     | TRUE       | ACCEPT          | $q_1 \dots f_1 \dots f_2$ where $q_2 \in F_2$ and $\varepsilon \in L_2$           |
| $s = \varepsilon$, $\varepsilon \in L_1$, $\varepsilon \in L_2$       | TRUE       | ACCEPT          | $q_1 = f_1 \dots q_2 = f_2$                                                       |
| $s = ab$, $a \in L_1$, $b \notin L_2$                                 | FALSE      | REJECT          | $q_1 \dots f_1 \dots q_2 \dots$ no $f_2 \in F_2$                                  |
| $s$ cannot split                                                      | FALSE      | REJECT          | $P_1$ can't go to $f_1$ so $P_2$ can't go to $f_2$                                |
| $\varepsilon$ where $\varepsilon \notin L_1$ or $\varepsilon \notin L_2$ | FALSE   | REJECT          | $P_1$ can't go to $f_1$ or $P_2$ can't go to $f_2$                                |

---

# 2. Are Regular Languages CFLs?

## 2.1 Statement

$$\text{IF } L \text{ IS-A Regular Language THEN } L \text{ IS-A CFL}$$

## 2.2 Proof

$$\text{mk-IFTHEN-proof (with ASSUMPTION = } L \text{ IS-A Regular Language)}$$

| Statements                                                   | Justifications                                                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| 1. $R$ `IS-A` Regular Expression AND $R$ describes $L$       | `APPLY` RegLangIFFRegEx $\Rightarrow$ `TO` ASSUMPTION                                |
| 2. Let $C = CONVERT_{RegExpr \rightarrow CFG}(R)$ `IS-A` CFG | `APPLY` $CONVERT_{RegExpr \rightarrow CFG} : RegExpr \rightarrow CFG$ `TO` $Proof_1$ |
| 3. $C$ describes $L$                                         | `BY` $ExampleTable_2$ `COMPARING` $C$, $L$                                           |
| 4. $L$ `IS-A` CFL                                            | `APPLY` DefCFL `TO` `mk-AND-proof` $Proof_2 \ Proof_3$                               |

## 2.3 Define $CONVERT_{RegExpr \rightarrow CFG}$

$$CONVERT_{RegExpr \rightarrow CFG} : RegExpr \rightarrow CFG$$

### Base Cases
$$CONVERT_{RegExpr \rightarrow CFG}(a) =$ `mk-CFG`$(\{A\}, \{a\}, \{A \rightarrow a\}, A)$$
$$CONVERT_{RegExpr \rightarrow CFG}(\varepsilon) =$ `mk-CFG`$(\{B\}, \{\varepsilon\}, \{B \rightarrow \varepsilon\}, B)$$
$$CONVERT_{RegExpr \rightarrow CFG}(\emptyset) =$ `mk-CFG`$(\{C\}, \emptyset, \emptyset, C)$$

### Recursive Cases

$CONVERT_{RegExpr \rightarrow CFG}(R_1 \circ R_2) = C$ where:
	&emsp;  Let $(V_1, \Sigma_1, R_1, S_1) =$ `get-CFG-parts`$(CONVERT_{RegExpr \rightarrow CFG}(R_1))$
	&emsp; Let $(V_2, \Sigma_2, R_2, S_2) =$ `get-CFG-parts`$(CONVERT_{RegExpr \rightarrow CFG}(R_2))$
	&emsp; $C =$ `mk-CFG`$(V, \Sigma, R, S)$ where:
		&emsp; &emsp;  $V = V_1 \cup V_2 \cup \{S\}$
		&emsp; &emsp;  $\Sigma = \Sigma_1 \cup \Sigma_2$
		&emsp; &emsp;  $R = R_1 \cup R_2 \cup \{S \rightarrow S_1 S_2\}$
		&emsp; &emsp;  $S = S$
		
$CONVERT_{RegExpr \rightarrow CFG}(R_1 \cup R_2) = C$ where:
	&emsp;  Let $(V_1, \Sigma_1, R_1, S_1) =$ `get-CFG-parts`$(CONVERT_{RegExpr \rightarrow CFG}(R_1))$
	&emsp;  Let $(V_2, \Sigma_2, R_2, S_2) =$ `get-CFG-parts`$(CONVERT_{RegExpr \rightarrow CFG}(R_2))$
	&emsp;  $C =$ `mk-CFG`$(V, \Sigma, R, S)$ where:
		&emsp; &emsp;  $V = V_1 \cup V_2 \cup \{S\}$
		&emsp; &emsp;  $\Sigma = \Sigma_1 \cup \Sigma_2$
		&emsp; &emsp;  $R = R_1 \cup R_2 \cup \{S \rightarrow S_1 \mid S_2\}$
		&emsp; &emsp;  $S = S$
		
 $CONVERT_{RegExpr \rightarrow CFG}(R_1^*) = C$ where:
	&emsp; Let $(V_1, \Sigma_1, R_1, S_1) =$ `get-CFG-parts`$(CONVERT_{RegExpr \rightarrow CFG}(R_1))$
	&emsp; $C =$ `mk-CFG`$(V, \Sigma, R, S)$ where:
		&emsp; &emsp; $V = V_1 \cup \{S\}$
		&emsp; &emsp;  $\Sigma = \Sigma_1$
		&emsp; &emsp;  $R = R_1 \cup \{S \rightarrow S_1 S \mid S\}$
		&emsp; &emsp;  $S = S$

## 2.4 

- Let $C = CONVERT_{RegExpr \rightarrow CFG}(R)$
- Let $L =$ $LangOf(R)$
- $a, b \in \Sigma$ and $a \neq b$
$$\text{Let } ExampleTable_2 =$$

| $R$           | Let $s =$     | $s \in L$ | $C$ generates $s$? | Justifications                                                                             |
| ------------- | ------------- | --------- | ------------------ | ------------------------------------------------------------------------------------------ |
| $a$           | $a$           | TRUE      | TRUE               | $S \Rightarrow_C a$                                                                        |
| $a$           | $b$           | FALSE     | FALSE              | $S \Rightarrow_C a$ only                                                                   |
| $a$           | $\varepsilon$ | FALSE     | FALSE              | $S \Rightarrow_C a$ only                                                                   |
| $\varepsilon$ | $\varepsilon$ | TRUE      | TRUE               | $S \Rightarrow_C \varepsilon$                                                              |
| $\varepsilon$ | $a$           | FALSE     | FALSE              | $S \Rightarrow_C \varepsilon$ only                                                         |
| $\emptyset$   | $\varepsilon$ | FALSE     | FALSE              | No production rules                                                                        |
| $\emptyset$   | $a$           | FALSE     | FALSE              | No production rules                                                                        |
| $a \cup b$    | $a$           | TRUE      | TRUE               | $S \Rightarrow_C S_1 \Rightarrow_C a$                                                      |
| $a \cup b$    | $b$           | TRUE      | TRUE               | $S \Rightarrow_C S_2 \Rightarrow_C b$                                                      |
| $a \cup b$    | $ab$          | FALSE     | FALSE              | $S \rightarrow S_1 \mid S_2,\ S_1 \rightarrow a,\ S_2 \rightarrow b$ does not produce $ab$ |
| $a \circ b$   | $ab$          | TRUE      | TRUE               | $S \Rightarrow_C S_1 S_2 \Rightarrow_C a S_2 \Rightarrow_C ab$                             |
| $a \circ b$   | $a$           | FALSE     | FALSE              | $S \rightarrow S_1 S_2,\ S_1 \rightarrow a,\ S_2 \rightarrow b$ only $ab$ produced         |
| $a \circ b$   | $ba$          | FALSE     | FALSE              | $S \rightarrow S_1 S_2,\ S_1 \rightarrow a,\ S_2 \rightarrow b$ only $ab$ produced         |
| $a^*$         | $\varepsilon$ | TRUE      | TRUE               | $S \Rightarrow_C \varepsilon$                                                              |
| $a^*$         | $a$           | TRUE      | TRUE               | $S \Rightarrow_C S_1 S \Rightarrow_C a S \Rightarrow_C a$                                  |
| $a^*$         | $aa$          | TRUE      | TRUE               | $S \Rightarrow_C S_1 S \Rightarrow_C a S_1 S \Rightarrow_C aaS \Rightarrow_C aa$           |
| $a^*$         | $b$           | FALSE     | FALSE              | $S \rightarrow S_1 S \mid \varepsilon,\ S_1 \rightarrow a$ no $b$                          |
| $a^*$         | $ab$          | FALSE     | FALSE              | $S \rightarrow S_1 S \mid \varepsilon,\ S_1 \rightarrow a$ no $ab$ since no $b$            |

---

# 3. How a Turing Machine Computes

## 3.1

$$q_1 11111101010$$

## 3.2 Accepted Strings

### Accepted String #1: `010#010`

$$
\begin{aligned}
q_1 010\#010 &\vdash x q_2 10\#010 \\
&\vdash x1 q_2 0\#010 \\
&\vdash x10 q_2 \#010 \\
&\vdash x10\# q_4 010 \\
&\vdash x10 q_6 \#x10 \\
&\vdash x1 q_7 0\#x10 \\
&\vdash x q_7 10\#x10 \\
&\vdash q_7 x10\#x10 \\
&\vdash x q_1 10\#x10 \\
&\vdash xx q_3 0\#x10 \\
&\vdash xx0 q_3 \#x10 \\
&\vdash xx0\# q_5 x10 \\
&\vdash xx0\#x q_5 10 \\
&\vdash xx0\#x q_5 10 \\
&\vdash xx0\# q_6 xx0 \\
&\vdash xx0 q_6 \#xx0 \\
&\vdash xx q_7 0\#xx0 \\
&\vdash x q_7 x0\#xx0 \\
&\vdash xx q_1 0\#xx0 \\
&\vdash xxx q_2 \#xx0 \\
&\vdash xxx\# q_4 xx0 \\
&\vdash xxx\#x q_4 x0 \\
&\vdash xxx\#xx q_4 0 \\
&\vdash xxx\#x q_6 xx \\
&\vdash xxx\# q_6 xxx \\
&\vdash xx q_7 x\#xxx \\
&\vdash xxx q_1 \#xxx \\
&\vdash xxx\# q_8 xxx \\
&\vdash xxx\#x q_8 xx \\
&\vdash xxx\#xx q_8 x \\
&\vdash xxx\#xxx q_8 \sqcup \\
&\vdash xxx\#xxx \sqcup q_{accept}
\end{aligned}
$$

### Accepted String #2: `10#10`

$$
\begin{aligned}
q_1 10\#10 &\vdash x q_3 0\#10 \\
&\vdash x0 q_3 \#10 \\
&\vdash x0\# q_5 10 \\
&\vdash x0\# q_5 10 \\
&\vdash x0 q_6 \#x0 \\
&\vdash x q_7 0\#x0 \\
&\vdash q_7 x0\#x0 \\
&\vdash x q_1 0\#x0 \\
&\vdash x q_1 0\#x0 \\
&\vdash xx q_2 \#x0 \\
&\vdash xx\#x q_4 0 \\
&\vdash xx\# q_6 xx \\
&\vdash xx q_6 \#xx \\
&\vdash x q_7 x\#xx \\
&\vdash xx q_1 \#xx \\
&\vdash xx\# q_8 xx \\
&\vdash xx\#x q_8 x \\
&\vdash xx\#xx q_8 \sqcup \\
&\vdash xx\#xx \sqcup q_{accept}
\end{aligned}
$$

## 3.3 Rejected Strings

### Rejected String #1: `0#1`

$$
\begin{aligned}
q_1 0\#1 &\vdash x q_2 0\#1 \\
&\vdash x\# q_4 1 \\
&\vdash x\#1 q_{reject}
\end{aligned}
$$

### Rejected String #2: `1#0`

$$
\begin{aligned}
q_1 1\#0 &\vdash x q_3 \#0 \\
&\vdash x\# q_5 0 \\
&\vdash x\#0 q_{reject}
\end{aligned}
$$

## 3.4 Questions

1. **When a Turing Machine is given an input string and begins computation on that string, what are the possible results of the computation?**
	- The possible results are accept, reject, and loop forever
2. **For strings that should be in the language of a Turing Machine, what are the possible results of the computation? For strings that are not in the language of a Turing Machine, what are the possible results of the computation?**
	- If the string is in the language of the Turing Machine &rarr; it will accept
	- If the string is not in the language &rarr; it will reject or loop forever

---
README
Total Hours: `12`
Students that I worked with: `Christina`
Books or Websites used: `Lecture slides`
