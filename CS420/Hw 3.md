Name: Huy (Stewie) To
Username: Stewie
Filename: hw3.pdf
Filepath = ~/cs444/hw3

# 1. Avoiding Lost Printer Job

## Part a

| Original                                                                                                                                                          | Modified                                                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Process A reads `in`, gets 7, and stores it in its local variable `next_free_slot`                                                                                | Process B reads `in`, gets 7, and stores it in its local variable `next_free_slot`.                                                                  |
| A clock interrupt fires and the CPU switches to process B.                                                                                                        | A clock interrupt fires and the CPU switches to process A.                                                                                           |
| B also reads `in`, gets 7, and stores it in its own `next_free_slot`.                                                                                             | A also reads `in`, gets 7, and stores it in its own `next_free_slot`.                                                                                |
| B keeps running. It writes its file name into slot 7 and sets `in` to 8.                                                                                          | A keeps running. It writes its file name into slot 7 and sets `in` to 8.                                                                             |
| Later, A gets the CPU back and resumes with its stale `next_free_slot` of 7. It writes its file name into slot 7, overwriting B’s entry, and then sets `in` to 8. | Later, B gets the CPU back and, using its stale value of 7, writes its file name into slot 7. This overwrites A’s entry, and `in` is set to 8 again. |
| The printer daemon sees nothing wrong, so B’s job is never printed.                                                                                               | The printer daemon sees nothing wrong, so A’s job is never printed.                                                                                  |
## Part b
Four Conditions for a good solution:
1. No two processes may be simultaneously inside their critical regions
2. No assumptions may be made about speeds or the number of CPUs
3. No process running outside its critical region may block any process
4. No Process should have to wait forever to enter its critical region
## Part c
Events:
1. `turn` starts at 0. Process 0 checks `turn`, sees 0, and enters its critical region.
2. Process 1 also checks `turn`, sees that it is 0 and not 1, and busy wait in a tight loop until `turn` becomes 1.
3. When Process 0 leaves its critical region, it sets `turn` to 1, which lets Process 1 enter.
4. Process 1 finishes its critical region quickly, sets `turn` to 0, and moves on to its noncritical region.
5. Process 0 quickly finishes its noncritical region, enters and leaves its critical region again, and sets `turn` back to 1. It then returns to its noncritical region.
6. When Process 0 finishes that noncritical region and returns to the top of its loop, `turn` is still 1. It has to spin until `turn` becomes 0.
7. Process 1 is still busy in its slow noncritical region and won’t set `turn` to 0 until it finishes. Process 0 is therefore stuck waiting.
**Violation of condition 3:** Process 0 is blocked by Process 1, even though Process 1 is outside its critical region, running in its noncritical regions
## Part d
Peterson’s solution lets two processes take turns using a shared `turn` variable and an `interested` array, where `interested[i]` is TRUE when process i wants to enter its critical region. A process calls `enter_region`, which sets its own `interested` entry to TRUE and sets `turn` to its own number. It then busy waits in a loop for as long as `turn` equals its own number and the other process is also interested. Otherwise the loop ends and it enters its critical region. This means a process sitting in its noncritical region never blocks the other one, unlike strict alternation. If both processes arrive at about the same time, both write to `turn`, but whichever write comes last overwrites the other. The process that wrote last is the one that waits, and the other enters. When the first process finishes, `leave_region` sets its `interested` entry to FALSE, which ends the waiting process’s loop and lets it in. This guarantees mutual exclusion, no blocking by a process outside its critical region, and no indefinite waiting.

![[critical_region.jpeg]]

# 2. Resource Allocation Graph
## Part a
P3 and P4 are blocked. P1 and P2 are requesting R2, which has 2 free units, so both can proceed. P3 is requesting R2, which is available, but it is also requesting R3, which P4 currently holds. P3 therefore can’t proceed. P4 is requesting R4, which P3 holds, so P4 can’t proceed either.
## Part b
P3 and P4 are deadlocked. They form the cycle P3 → R3 → P4 → R4 → P3.

## Part c
If two units of R2 are given to P2 and P3. Then P1 has no unit of R2 available and is blocked. P3 and P4 are still stuck in the deadlock cycle. The blocked processes are P1, P3, and P4.
## Part d
If the two units of R2 are given to P1 and P2. Both can run, so neither is blocked. P3 requests for R2 can no longer be satisfied, and its request for R3 was already blocked, so P3 is blocked. P4 is still blocked on R4. The blocked processes are P3 and P4.

# 3. Queuing System

Prove:

$$N = \sum_{k=0}^{\infty}k \times p_k = \frac{r}{1-r}$$

Have:
$$p_0 = 1 - r \newline p_k = p_0 \times r^k = (1-r) \times r^k$$

**Step 1: Substitute $p_k$ into $N$.** $$ N = \sum_{k=0}^{\infty} k\,(1-r)\,r^k $$ **Step 2: Factor out  $(1-r)$.** $$ N = (1-r)\sum_{k=0}^{\infty} k\, r^k $$ **Step 3: Derive $\sum_{k=0}^{\infty} k\, r^k$ from the geometric series.** 

a. Start with the geometric series: $$ \sum_{k=0}^{\infty} r^k = \frac{1}{1-r} $$ b. Differentiate both sides with respect to $r$: $$ \frac{d}{dr}\sum_{k=0}^{\infty} r^k = \frac{d}{dr}\,\frac{1}{1-r} \quad\rightarrow\quad \sum_{k=0}^{\infty} k\, r^{k-1} = \frac{1}{(1-r)^2} $$ c. Multiply both sides by $r$: $$ r\sum_{k=0}^{\infty} k\, r^{k-1} = \frac{r}{(1-r)^2} \quad\rightarrow\quad \sum_{k=0}^{\infty} k\, r^k = \frac{r}{(1-r)^2} $$ **Step 4: Substitute the result from Step 3 into Step 2.** $$ N = (1-r)\cdot\frac{r}{(1-r)^2} $$ **Step 5: Simplification** $$ N = \frac{r}{1-r} \qquad$$
