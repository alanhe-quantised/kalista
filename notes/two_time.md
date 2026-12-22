# Two-time MKCT
We first define Liouvillian Operator $\mathcal L$ as
$$\mathcal LX = [H, X]$$
The two-time correlation can be defined as
$$C^B(t_2, t_1) = (A | e^{i\mathcal L t_2}Be^{i\mathcal L t_1}|A)$$

Define the projection
$$\mathcal P = |A)(A| \qquad \mathcal Q = \mathcal I - \mathcal P$$
satisfying
$$\mathcal P^2 = \mathcal P \qquad \mathcal Q^2 = \mathcal Q \qquad \mathcal P \mathcal Q = \mathcal Q \mathcal P =0$$
We can then expand $B$ as
$$B=\mathcal P B \mathcal P + \mathcal P B \mathcal Q + \mathcal Q B \mathcal P + \mathcal Q  B \mathcal Q$$
henceforth also the two-time correlation
$$
\begin{aligned}
C^B(t_2, t_1) &= (A | e^{i\mathcal L t_2}(\mathcal P B \mathcal P + \mathcal P B \mathcal Q + \mathcal Q B \mathcal P + \mathcal Q  B \mathcal Q)e^{i\mathcal L t_1}|A) \\
&=(A | e^{i\mathcal L t_2}\mathcal P B \mathcal Pe^{i\mathcal L t_1}|A) + (A | e^{i\mathcal L t_2}\mathcal P B \mathcal Qe^{i\mathcal L t_1}|A) + \\ &\phantom{=} + (A | e^{i\mathcal L t_2}\mathcal Q B \mathcal Pe^{i\mathcal L t_1}|A) + (A | e^{i\mathcal L t_2}\mathcal Q B \mathcal Qe^{i\mathcal L t_1}|A) \\ &= C^B_{ P  P} + C^B_{ P Q} + C^B_{ Q  P} + C^B_{ Q  Q}
\end{aligned}$$
with
$$C^B_{ X  Y}=(A | e^{i\mathcal L t_2}\mathcal X B \mathcal Ye^{i\mathcal L t_1}|A) \qquad \mathcal X, \mathcal Y \in \{\mathcal P, \mathcal Q\}$$
For simplicity, we define Unitary time evolution operator $U(t)$ and $X$-space propagator $U_X(t)$
$$U(t)=e^{i\mathcal Lt} \qquad U_X(t)=e^{i\mathcal X\mathcal L \mathcal Xt} \qquad \mathcal X \in \{\mathcal P, \mathcal Q\}$$
For the first term $C^B_{PP}$
$$
\begin{aligned}
C^B_{PP}&=(A | U(t_2)\mathcal P B \mathcal PU(t_1)|A)\\
&=(A | U(t_2)|A)(A| B |A)(A|U(t_1)|A)\\
&=C(t_2)\bar{B}C(t_1)
\end{aligned}$$
with $$\bar{B}=(A| B |A)$$
For crossover term $C^B_{PQ}$
$$
\begin{aligned}
C^B_{PQ}&=(A | U(t_2)\mathcal P B \mathcal QU(t_1)|A)\\
&=(A | U(t_2)|A)(A| B \mathcal QU(t_1)|A)\\
\end{aligned}$$
Define right projected propagation
$$|F_R(t))=\mathcal QU(t)|A)$$
Taking time derivative yields
$$
\begin{aligned}
|\dot F_R(t))&=i\mathcal Q\mathcal LU(t)|A)\\
&=i\mathcal Q\mathcal L(\mathcal P + \mathcal Q)U(t)|A)\\
&=i\mathcal Q\mathcal L\mathcal PU(t)|A) + i\mathcal Q\mathcal L\mathcal Q^2U(t)|A)\\
&=i\mathcal Q\mathcal L|A)C(t) + i\mathcal Q\mathcal L\mathcal Q|F(t))
\end{aligned}
$$
as $\mathcal Q^2=\mathcal Q$

Since $|F_R(0))=0$, we solve the differential equation by integration factor method as
$$
\begin{aligned}
|F_R(t))&=\int^t_0 d\tau U_Q(t-\tau)i\mathcal Q \mathcal L |A)C(\tau)\\
&=\int^t_0 d\tau U_Q(\tau)i\mathcal Q \mathcal L |A)C(t-\tau)
\end{aligned}$$
Hence we rewrite $C^B_{PQ}$ as
$$
\begin{aligned}
C^B_{PQ}&=(A | U(t_2)|A)(A| B \mathcal QU(t_1)|A)\\
&=C(t_2)(A|B\int^{t_1}_0 d\tau_1 U_Q(\tau_1)i\mathcal Q \mathcal L |A)C(t_1-\tau_1)\\
&=C(t_2)\int^{t_1}_0 d\tau_1 (A|BU_Q(\tau_1)\mathcal Q \mathcal L |A)iC(t_1-\tau_1)\\
&=C(t_2)\int^{t_1}_0 d\tau_1 K^B_R(\tau_1)C(t_1-\tau_1)
\end{aligned}$$
where we define right kernel
$$K^B_R=i(A|BU_Q(\tau_1)\mathcal Q \mathcal L |A)$$
Similar approach can be used for cross-over term $C^B_{QP}$
$$
\begin{aligned}
C_{QP}^B&=(A | U(t_2)\mathcal Q B \mathcal PU(t_1)|A)\\
&=(A | U(t_2)\mathcal Q B \mathcal |A)(A|U(t_1)|A)\\
&=(A | U(t_2)\mathcal Q B \mathcal |A)C(t_1)
\end{aligned}
$$
with the left project propagator defined as
$$\begin{aligned}
(F_L(t)|=(A | U(t)\mathcal Q&=(|F_R(-t)))^\dagger \\
&=\left( \int^{-t}_0 d\tau U_Q(\tau)i\mathcal Q \mathcal L |A)C(-t-\tau)\right)^\dagger\\
&=\left(- \int^{t}_0 d\tau U_Q(-\tau)i\mathcal Q \mathcal L |A)C(-t+\tau)\right)^\dagger \\
&=\int_0^td\tau C^*(-t+\tau)(A|i\mathcal L \mathcal Q U_Q^\dagger(-\tau)\\
&=\int_0^td\tau C(t-\tau)(A|i\mathcal L \mathcal Q U_Q(\tau)
\end{aligned}
$$
Therefore,
$$
\begin{aligned}
C_{QP}^B&=C(t_1)\int_0^{t_2}d\tau_2 C(t_2-\tau_2)(A|i\mathcal L \mathcal Q U_Q(\tau_2)B|A)\\
&=C(t_1)\int_0^{t_2}d\tau_2C(t_2-\tau_2)K_L^B(\tau_2)
\end{aligned}
$$
with left kernel defined as
$$K_L^B(\tau_2)=i(A|\mathcal L \mathcal Q U_Q(\tau_2)B|A)$$
Now we handle the two-time correlation in $QQ$ space,
$$
\begin{aligned}
C^B_{QQ}&=(A | U(t_2)\mathcal Q B \mathcal QU(t_1)|A)\\
&=(F_L(t)|B|F_R(t))\\
&=\int_0^{t_2}d\tau_2 C(t_2-\tau_2)(A|i\mathcal L \mathcal Q U_Q(\tau_2)B\int^{t_1}_0 d\tau_1 U_Q(\tau_1)i\mathcal Q \mathcal L |A)C(t_1-\tau_1)\\
&=\int_0^{t_2}d\tau_2 \int^{t_1}_0 d\tau_1 C(t_2-\tau_2)(A|i\mathcal L \mathcal Q U_Q(\tau_2) BU_Q(\tau_1)i\mathcal Q \mathcal L |A)C(t_1-\tau_1)\\
&=\int_0^{t_2}d\tau_2 \int^{t_1}_0 d\tau_1 C(t_2-\tau_2)K^B(\tau_2, \tau_1)C(t_1-\tau_1)
\end{aligned}$$
with two-time memory kernel defined as
$$K^B(\tau_2, \tau_1)=-(A|\mathcal L \mathcal Q U_Q(\tau_2) BU_Q(\tau_1)\mathcal Q \mathcal L |A)$$
