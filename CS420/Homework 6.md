
# 2. Proving That a Langauge is Not A Regular Language

$$\Sigma = {\{1, 0, =, x, y, + }\}$$

1. **TRUE** `REFL`
	-  $Example_1 =$ {
	  "1=1", 
	  "x=x", 
	  "0=0"
	  }
2. **FALSE** `REFL`
	- {
	  "1=0", 
	  "x=+", 
	  "1=+"
	  }

3. Prove **not** (`REFL` IS-A Regular Language)

ThePUMPINGLEMMA
IF A IS-A Regular Language 
	THEN  $p$ IS-A NatNum AND IF  $s \in L$ 
	AND $\lvert s \rvert \geq p$ 
	THEN $s$ IS-Pumpable


$$\text{mk-Contradiction-proof (with ASSUMPTION = proof of REFL IS-A Regular Language)}$$

| Statements                                                                    | Justifications                                                                                                                              |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. $$p \text{ IS-A NatNUM}$$                                                  | `FIRST APPLY` ThePumpingLemma `TO` ASSUMPTION                                                                                               |
| 2. $$\text{IF s $\in$ REFL \&  $\lvert s \rvert \geq p$ THEN s IS-Pumpable}$$ | `SECOND APPLY` ThePumping Lemma `TO` ASSUMPTION                                                                                             |
| 3. $$x^{p} = x^p \in REFL$$                                                   | `BY` $Proof_1$, $\text{Definition of Sets}$                                                                                                 |
| 4. $$\rvert \ x^p = x^p \  \rvert \geq p$$                                    | `BY` $DefLength$, $\text{Definition of NatNums}$                                                                                            |
| 5. $$x^p = x^p \text{ IS-Pumpable}$$                                          | `APPLY` $\text{mk-AND-proof} \ Proof_3 \ Proof_4$ `TO` $Proof_2$                                                                            |
| 6.  $$\text{NOT $x^p = x^p$ IS-Pumpable}$$                                    | `BY` $NotPumpableAnalysis$ `ON`<br>&nbsp; - Pumping Length: $p$<br>&nbsp; - Language: $REFL$<br>&nbsp; - CounterExample String: $x^p = x^p$ |
| 7. $$Contradiction$$                                                          | $\text{mk-AND-proof } Proof_5 \ Proof_6$                                                                                                    |


$$\text{let NotPumpableAnalysis = mk-NotPumpable-proof( with $\newline$ Pumping Length: $p$ $\newline$ Language: $REFL$ $\newline$ Counterexample String: $s$ $\newline$ where $s \in REFL$ AND $\newline$ \rvert \ s \ \rvert $\geq$ p)}$$

Counterexample =  $x^p=x^p$ &rightarrow; $xx....=xx....$
- Choose $xyz$ split so $y$ contains: 
		- $Split_1 = \newline x = x \newline y = x.... \newline z = = x....$
		- $Split_2 = \newline x = xx... \newline y = = \newline z = xx...$
- $\rightarrow \text{There isnt a possible way to split this because:}$
	- 1. $\text{For i >= 0 } |xy| \leq p = FALSE$


# 3. CFGs & Derivations

## 1.

⟨STMTS⟩ &rightarrow; ⟨STMT⟩ ; 
⟨STMTS⟩ &rightarrow; ⟨ID⟩ = ⟨EXPR⟩ ; 
⟨STMTS⟩ &rightarrow; x = ⟨EXPR⟩ ; 
⟨STMTS⟩ &rightarrow; x = ⟨NUM⟩ ; 
⟨STMT⟩ &rightarrow; x = ⟨NUM⟩ ;
println(⟨EXPR⟩) &rightarrow; x = ⟨NUM⟩  ; 
println(⟨ID⟩) &rightarrow; x = ⟨NUM⟩ ; 
println(x)

⟨STMTS⟩ &rightarrow; ⟨STMT⟩ &rightarrow; ⟨DEFFN⟩ &rightarrow; def ⟨ID⟩ (⟨IDS⟩) : ⟨STMT⟩ &rightarrow; def v (⟨IDS⟩) : ⟨STMT⟩ &rightarrow; def v (⟨ID⟩) : ⟨STMT⟩ &rightarrow; def v (y) : ⟨STMT⟩ &rightarrow; def v (y) : ⟨EXPR⟩ &rightarrow; def v (y) : ⟨EXPR⟩ = ⟨EXPR⟩ &rightarrow; def v (y) : ⟨ID⟩ = ⟨EXPR⟩ &rightarrow; def v (y) : y = ⟨EXPR⟩ &rightarrow; def v (y) : y = ⟨NUM⟩ &rightarrow; def v (y) : y = 0

## 2.

let $PY_{420} = mk-CFG(V, Σ, R, S)$, where:

- V = { ⟨STMTS⟩, ⟨STMT⟩, ⟨DEFFN⟩, ⟨EXPR⟩, ⟨FUN⟩, ⟨EXPRS⟩, ⟨NUM⟩, ⟨IDS⟩, ⟨ID⟩ }
- Σ = { ; , = , if , elif , else , : , println , ( , ) , def , == , - , / , fn , "," , 0 , 1 , 2 , 3 , 4 , 5 , 6 , 7 , 8 , 9 , v , w , x , y , z }
- R = PY420RULES
- S = ⟨STMTS⟩

## 3
### a. `def w(x,y): x / x - y / y`

```mermaid
flowchart TD
  a0["⟨STMTS⟩"] --> a1["⟨STMT⟩"] --> a2["⟨DEFFN⟩"]
  a2 --> t1("def")
  a2 --> a3["⟨ID⟩"] --> t2("w")
  a2 --> t3("(")
  a2 --> a4["⟨IDS⟩"]
  a4 --> a5["⟨ID⟩"] --> t4("x")
  a4 --> t5(",")
  a4 --> a6["⟨IDS⟩"] --> a7["⟨ID⟩"] --> t6("y")
  a2 --> t7(")")
  a2 --> t8(":")
  a2 --> a8["⟨STMT⟩"] --> a9["⟨EXPR⟩"]
  a9 --> b1["⟨EXPR⟩"]
  b1 --> b2["⟨EXPR⟩"] --> b3["⟨ID⟩"] --> t9("x")
  b1 --> t10("/")
  b1 --> b4["⟨EXPR⟩"] --> b5["⟨ID⟩"] --> t11("x")
  a9 --> t12("-")
  a9 --> c1["⟨EXPR⟩"]
  c1 --> c2["⟨EXPR⟩"] --> c3["⟨ID⟩"] --> t13("y")
  c1 --> t14("/")
  c1 --> c4["⟨EXPR⟩"] --> c5["⟨ID⟩"] --> t15("y")
```

### b. `v = fn x,y: x - y; def w(x,y): v(x,y)-1`

```mermaid
flowchart TD
  s0["⟨STMTS⟩"]
  s0 --> s1["⟨STMT⟩"]
  s1 --> s2["⟨ID⟩"] --> u1("v")
  s1 --> u2("=")
  s1 --> s3["⟨EXPR⟩"] --> s4["⟨FUN⟩"]
  s4 --> u3("fn")
  s4 --> s5["⟨IDS⟩"]
  s5 --> s6["⟨ID⟩"] --> u4("x")
  s5 --> u5(",")
  s5 --> s7["⟨IDS⟩"] --> s8["⟨ID⟩"] --> u6("y")
  s4 --> u7(":")
  s4 --> s9["⟨EXPR⟩"]
  s9 --> s10["⟨EXPR⟩"] --> s11["⟨ID⟩"] --> u8("x")
  s9 --> u9("-")
  s9 --> s12["⟨EXPR⟩"] --> s13["⟨ID⟩"] --> u10("y")
  s0 --> u11(";")
  s0 --> r0["⟨STMTS⟩"] --> r1["⟨STMT⟩"] --> r2["⟨DEFFN⟩"]
  r2 --> v1("def")
  r2 --> r3["⟨ID⟩"] --> v2("w")
  r2 --> v3("(")
  r2 --> r4["⟨IDS⟩"]
  r4 --> r5["⟨ID⟩"] --> v4("x")
  r4 --> v5(",")
  r4 --> r6["⟨IDS⟩"] --> r7["⟨ID⟩"] --> v6("y")
  r2 --> v7(")")
  r2 --> v8(":")
  r2 --> r8["⟨STMT⟩"] --> r9["⟨EXPR⟩"]
  r9 --> q1["⟨EXPR⟩"]
  q1 --> q2["⟨ID⟩"] --> w1("v")
  q1 --> w2("(")
  q1 --> q3["⟨EXPRS⟩"]
  q3 --> q4["⟨EXPR⟩"] --> q5["⟨ID⟩"] --> w3("x")
  q3 --> w4(",")
  q3 --> q6["⟨EXPRS⟩"] --> q7["⟨EXPR⟩"] --> q8["⟨ID⟩"] --> w5("y")
  q1 --> w6(")")
  r9 --> w7("-")
  r9 --> q9["⟨EXPR⟩"] --> q10["⟨NUM⟩"] --> w8("1")
```

### c. `if x == y: 1 elif v == w: 2 else: 3`

```mermaid
flowchart TD
  i0["⟨STMTS⟩"] --> i1["⟨STMT⟩"]
  i1 --> k1("if")
  i1 --> i2["⟨EXPR⟩"]
  i2 --> i3["⟨EXPR⟩"] --> i4["⟨ID⟩"] --> k2("x")
  i2 --> k3("==")
  i2 --> i5["⟨EXPR⟩"] --> i6["⟨ID⟩"] --> k4("y")
  i1 --> k5(":")
  i1 --> i7["⟨STMT⟩"] --> i8["⟨EXPR⟩"] --> i9["⟨NUM⟩"] --> k6("1")
  i1 --> k7("elif")
  i1 --> j2["⟨EXPR⟩"]
  j2 --> j3["⟨EXPR⟩"] --> j4["⟨ID⟩"] --> k8("v")
  j2 --> k9("==")
  j2 --> j5["⟨EXPR⟩"] --> j6["⟨ID⟩"] --> k10("w")
  i1 --> k11(":")
  i1 --> j7["⟨STMT⟩"] --> j8["⟨EXPR⟩"] --> j9["⟨NUM⟩"] --> k12("2")
  i1 --> k13("else")
  i1 --> k14(":")
  i1 --> m1["⟨STMT⟩"] --> m2["⟨EXPR⟩"] --> m3["⟨NUM⟩"] --> k15("3")
```

---
README
Total Hours: `about 8-10 hours`
Students that I worked with: `Christina helped me with how to prove the NotPumpingAnalysis and she explained how to do question 3, especially the graph`
Books or Websites used: `The slides from the class and https://mermaid.ai/open-source/config/math.html`
