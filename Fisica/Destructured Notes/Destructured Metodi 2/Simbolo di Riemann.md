
**Essenziale:** [[Equazioni totalmente Fuchsiane]]

Il comportamento della soluzione di un'equazione totalmente fuchsiana con 3 singolarità dipende dai 3 punti singolari, e dalle soluzioni all'equazione indiciale. Queste informazionisi possono racchiudere nel simbolo di Riemann.
$$
	P \begin{Bmatrix}
	\xi_{1} & \xi_{2} & \xi_{3} \\
	\alpha_{1} & \alpha_{2} & \alpha_{3}  & z\\
	\beta_{1} & \beta_{2} & \beta_{3}
	\end{Bmatrix}
$$
Questi simboli permettono di semplificare notevolemente la soluzione.
Posso ad esempio scambiare le colonne del simbolo di riemann, infatti i punti del piano complesso non sono ordinati. Oppure posso invertire $\alpha$ e $\beta$ di una singola colonna, in quanto la scelta di quale sia la prima soluzione dell'equazione indiciale è totalmente arbitraria. Ulteriormente, l'equazione differenziale è lineare, dunque $P$ è determinato a meno di una costante moltiplicativa.
Altre proprietà meno ovvie sono se le seguenti:
$$
		P \begin{Bmatrix}
	\xi_{1} & \xi_{2} & \xi_{3} \\
	\alpha_{1} & \alpha_{2} & \alpha_{3}  & z\\
	\beta_{1} & \beta_{2} & \beta_{3}
	\end{Bmatrix}=P \begin{Bmatrix}
	\xi_{1}' & \xi_{2}' & \xi_{3}' \\
	\alpha_{1} & \alpha_{2} & \alpha_{3} & z' \\
	\beta_{1} & \beta_{2} & \beta_{3}
	\end{Bmatrix}
$$
dove ho applicato una trasformazione di Moebius:
$$
	z'=\frac{az+b}{cz+d}, \qquad \xi_{i}'= \frac{a\xi_{i}+b}{c\xi_{i}+d}
$$
Con un po' di conti questo si può verificare in forma generale, ma è molto più semplice vederlo da un punto di vista locale:
$$
	\begin{aligned}
	(z'-\xi_{i}')^{\alpha_{i}}&=\left( \frac{az+b}{cz+d}-\frac{a\xi_{i}+b}{c\xi_{i}+d} \right)^{\alpha_{i}}\\ 
	&=\frac{(\cancel{acz\xi_{i}}+adz+bc\xi_{i}+\cancel{bd}-\cancel{ac\xi_{i}z}-ad\xi_{i}-czb-\cancel{bd})^{\alpha_{i}}}{(cz+d)(c\xi_{i}+d)}\\
	&=\frac{((ad-bc)z-(ad-bc)\xi_{i})^{\alpha_{i}}}{(cz+d)(c\xi_{i}+d)}= \frac{(ad-bc)^ {\alpha_{i}}(z-\xi_{i})^{\alpha_{i}}}{(cz+d)(c\xi_{i}+d)}\underset{z\to \xi_{i}}{\sim} K(z-\xi_{i})^{\alpha_{i}}
	\end{aligned}
$$
Un altra propretà utile è:
$$
\begin{aligned}
	P \begin{Bmatrix}
	\xi_{1} & \xi_{2} & \xi_{3} \\
	\alpha_{1} & \alpha_{2} & \alpha_{3}  & z\\
	\beta_{1} & \beta_{2} & \beta_{3}
	\end{Bmatrix} =  (z-\xi_{1})^{\gamma_{1}}(z-\xi_{2})^{\gamma_{2}}(z-\xi_{3})^{\gamma_{3}}P\begin{Bmatrix}
	\xi_{1} & \xi_{2} & \xi_{3} \\
	\alpha_{1}-\gamma_{1} & \alpha_{2}-\gamma_{2} & \alpha_{3}-\gamma_{3} & z \\
	\beta_{1}-\gamma_{1} & \beta_{2}-\gamma_{2} & \beta_{3}-\gamma_{3}
	\end{Bmatrix}
\end{aligned}
$$

Con $\gamma_{1}+\gamma_{2}+\gamma_{3}=0$
Questa proprietà risulta particolarmente utile nella semplificazione dele soluzioni. Prendendo ad esempio come soluzione:
$$\begin{aligned}

	&\hat{u}(z)=A(z-\xi_{1})^{\alpha_{1}-\gamma_{1}}+B(z-\xi_{1})^{\beta_{1}-\gamma_{1}} \\
	\implies &u(z)=(z-\xi_{1})^{\gamma_{1}}\hat{u}(z)=A(z-\xi_{1})^{\alpha_{1}}+B(z-\xi_{2})^{\beta_{1}}
\end{aligned}
$$
Andando a considerare il caso di natura più generale potremmo prendere una soluzione di questo tipo:
$$
	\hat{u}=k_{1}(z-\xi_{1})^{\alpha_{1}-\gamma_{1}} \sum^\infty_{k=0} c_{k}(z-\xi_{1})^k+k_{2}(z-\xi_{2})^{\beta_{1}-\gamma_{1}}\sum_{k=0}^\infty d_{k}(z-\xi_{1})^k+\dots
$$
Così facendo posso sempre trovare una nuova soluzione equivalente $\hat{u}$ per la quale due tra i sei indici $\alpha_{i}, \beta_{i}$ si annullano.

Nel caso in cui uno dei 3 punti Fuchsiani sia l'infinito ho:

$$
	P \begin{Bmatrix}
	\xi_{1} & \xi_{2} & \infty \\
	\alpha_{1} & \alpha_{2} & \alpha_{3}  & z\\
	\beta_{1} & \beta_{2} & \beta_{3}
	\end{Bmatrix}=(z-\xi_{1})^{\gamma_{1}}(z-\xi_{2})^{\gamma_{2}}P\begin{Bmatrix}
	\xi_{1} & \xi_{2} & \infty \\
	\alpha_{1}-\gamma_{1} & \alpha_{2}-\gamma_{2} & \alpha_{3}-\gamma_{3} & z \\
	\beta_{1}-\gamma_{1} & \beta_{2}-\gamma_{2} & \beta_{3}-\gamma_{3}
	\end{Bmatrix}
$$
con $\gamma_{3}=-\gamma_{1}-\gamma_{2}$
Sfruttando queste proprietà, posso sempre ricondurmi al caso di simbolo di Riemann:
$$
	P=\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & z \\
	1-c & c-a-b & b
	\end{Bmatrix}
$$
(Che corrisponde all'equazione ipergeometrica). Mostriamolo:
$$
	P\begin{Bmatrix}
	\xi_{1} & \xi_{2} & \xi_{3} \\
	\alpha_{1} & \alpha_{2} & \alpha_{3} & z \\
	\beta_{1} & \beta_{2} & \beta_{3}
	\end{Bmatrix}=P\begin{Bmatrix}
	0 & 1 & \infty \\
	\alpha_{1} & \alpha_{2} & \alpha_{3} & w \\
	\beta_{1} & \beta_{2} & \beta_{3}
	\end{Bmatrix}
$$
Qual è la trasformazione $z\to w$ che porta $\xi_{1}$ in 0, $\xi_{2}$ in 1 e $\xi_{3}$ in $\infty$?
$$
	w= \frac{(z-\xi_{1})(\xi_{2}-\xi_{3})}{(z-\xi_{3})(\xi_{2}-\xi_{1})}
$$
Usando la proprietà appena discussa otteniamo ulteriormente:
$$
	\dots=w^{\alpha_{1}}(1-w)^{\alpha_{2}}P \begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & \alpha_{3}+\alpha_{1}+\alpha_{2} & w \\
	\beta_{1}-\alpha_{1} & \beta_{2}-\alpha_{2} & \beta_{3}+\alpha_{1}+\alpha_{2}
	\end{Bmatrix}
$$
che è proprio il simbolo di un Ipergeometrica.
Appurato che è sempre possibile ricondursi da un'equazione con tre punti fuchsiani ad un'equazione ipergeometrica, concentriamoci sullo studio di quest'ultima.

**Lezione associata:** [[8. Funzioni Ipergeometriche]]