
**Essenziale:** [[Equazioni totalmente Fuchsiane]], [[Simbolo di Riemann]]

Chiamiamo equazioni ipergeometriche equazioni con la seguente struttura:
$$
	z(1-z)u''+[c-(a+b+1)z]u'-abu=0
$$
Riscriviamo $P(z)$ in forma generale e paragoniamola a quella che possiamo estrarre dall'equazione:
$$
	P(z)=\frac{A_{1}}{z}+\frac{A_{2}}{z-1}=\frac{(A_{1}+A_{2})z-A_{1}}{z(z-1)}=\frac{(a+b+1)z-c}{z(z-1)}
$$
Facciamo lo stesso per $Q(z)$:
$$
	Q(z)= \frac{1}{z(z-1)}\left[ \frac{\cancel{B_{1}}}{z}+\frac{\cancel{B_{2}}}{z-1}+C \right]=\frac{C}{z(z-1)}=\frac{ab}{z(z-1)}
$$
Come atteso ci sono 3 singolarità in $0,1,\infty$ e sono tutte e 3 Fuchsiane.
Cerchiamo di scrivere il simbolo di Riemann di quest'equazione.
in $0$:
$$
	p_{0}=\lim_{ z \to 0 } zP(z) =c \qquad q(z)=\lim_{ z \to 0 } z^2Q(z) =0
$$
$\implies \alpha = 0, \; \beta=1-c$
in $1$:
$$
	p_{0}=(a+b+1)-c\qquad q(z)=0
$$
$\implies \alpha=0, \; \beta=c-a-b$
in $\infty$:
$$
	p_{0}=a+b+1\qquad q_{0} = ab
$$
In questo caso l'equazione indiciale è $\rho^2-(a+b)\rho+ab=0\implies \alpha=a, \; \beta=b$.
Dunque il simbolo di Riemann sarà:
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & z \\
	1-c & c-a-b & b
	\end{Bmatrix}
$$
La **soluzione intorno a 0** di quest'equazione prende il nome di **funzione ipergeometrica**. Vediamo come possiamo scriverla sotto forma di serie:

Dal teorema di Fuchs sappiamo che:
$$
	u_{1}=\sum^\infty_{k=0} c_{k}z^k
$$
Sostituiamo questa soluzione nell'eq. differenziale e troviamo la relazione di ricorrenza per $c_{k}$, poi possiamo provare a risommare la serie.
$$
	u_{1}'=\sum^\infty_{k=0} kc_{k}z^{k-1}
$$
$$
	u_{1}''=\sum^\infty_{k=0} k(k-1) c_{k} z^{k-2}
$$
Sostituiamo nell'equazione:
$$
	\sum^\infty_{k=0}k(k-1)c_{k}z^{k-1}-\sum^\infty_{k=0}k(k-1)c_{k}z^k+c\sum^\infty_{k=0}kc_{k}z^{k-1}-(a+b+1)\sum^\infty_{k=0}kc_{k}z^k-ab\sum^\infty_{k=0}c_{k}z^k=0
$$

Sommiamo tutto ciò che è già espresso in potenze di $0$, poi aggiustiamo ciò che rimane:
$$
	\sum^\infty_{k=0}z^kc_{k}[-k^2+\cancel{k}-(a+b+\cancel{1})k-ab]+\sum^\infty_{k=0}z^{k-1}c_{k}k(k-1+c)=0
$$
La seconda sommatoria è nulla per $k=0$, dunque sto sommando da $k=1$:
$$
	\sum^\infty_{k=0}c_{k}z^{k-1}k(k-1+c)=\sum^\infty_{k=1}c_{k}z^{k-1}k(k-1+c)=\sum^\infty_{l=0} c_{l+1}z^l(l+1)(l+c)
$$
$$
	\implies-\sum^\infty_{k=0}(k+a)(k+b)c_{k}z^k+\sum^\infty_{l=0}(l+1)(l+c)c_{l+1}z^l
=0$$
Ora posso comodamente unire le 2 serie.
$$
	\sum^\infty_{k=0}z^k[-c_{k}(k+a)(k+b)+(k+a)(k+c)c_{k+1}]=0
$$
Cerchiamo la relazione di ricorrenza, sapendo che le parentesi quadre devono annullarsi.
$$
	c_{k+1}=\frac{(k+a)(k+b)}{(k+1)(k+c)}c_{k}
$$
Facendo la scelta banale $c_{0}=1$ (normalizzazione) e analizzando i primi termini troviamo che:
$$
	c_{k}=\frac{1}{k!} \frac{(a)_{k}(b)_{k}}{(c)_{k}}
$$
dove $(a)_{k}$ è il simbolo di Pochhammer.
$$
	(a)_{k}=a(a+1)(a+2)\dots(a+k-1)= \frac{\Gamma(a+k)}{\Gamma(a)}
$$
Dunque la prima soluzione all'ipergeometrica intorno a 0 è:

>[!abstract] Funzione ipergeometrica
>
>$$
>	F(a,b,c,z)=\sum^\infty_{k=0} \frac{1}{k!} \frac{(a)_{k}(b)_{k}}{(c)_{k}}z^k=\frac{\Gamma(c)}{\Gamma(a)\Gamma(b)} \sum^\infty_{k=0} \frac{1}{k!} \frac{\Gamma(a+k)\Gamma(b+k)}{\Gamma(c+k)}z^k
>$$

Questa converge nel cerchio unitario centrato in $z=0$.

Torniamo al simbolo di Riemann e portiamo fuori il coefficiente $1-c$ dalla prima colonna:
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & z \\
	1-c & c-a-b & b
	\end{Bmatrix}=z^{1-c}P \begin{Bmatrix}
	0 & 1 & \infty \\
	c-1 & 0 & a+1-c & z \\
	0 & c-a-b & b+1-c
	\end{Bmatrix}
$$
Questo continua ad essere il simbolo di Riemann di un'ipergeometrica, con $c'$ al posto di $c$, dove:
$$
	1-c'=c-1\implies c'=2-c
$$
$$
	a'=a+1-c, \quad b'=b+1-c
$$
Riscriviamo il simbolo con le variabili rinominate:
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0  & 0 & a' & z \\
	1-c' & c-a-b & b'
	\end{Bmatrix}
$$
L'ipergeometrica associata è
$$
	F(a',b',c',z)=F(a+1-c,b+1-c,2-c,z)
$$
Questa ci permette di scrivere l'altra soluzione all'equazione (intorno a $z=0$):
$$
	u_{2}=z^{1-c} F(a+1-c,b+1-c,2-c,z)
$$
Unendo le due troviamo la soluzione generale:

>[!abstract] Soluzione generale di un equazione ipergeometrica intorno a 0
>
>$$
>	u(z)=k_{1} F(a,b,c,z)+k_{2} z^{1-c}F(a+1-c,b+1-c,2-c,z)
>$$

Se $c$ è un intero negativo, tutto questo non funziona, infatti $(c)_{k}=0, \; \forall c\in \mathbb{N}_{-}$.
Se invece $c$ è un intero positivo per lo stesso motivo non esiste 
$F(a+1-c,b+1-c,2-c,z)$.
Dunque $c \not\in \mathbb{N}$. Questo ha senso anche ripensando a quello che si è visto a metodi $1$, sappiamo infatti che per $c$ intero nella soluzione deve comparire un termine logaritmico altrimenti le mie 2 soluzioni $u_{1}$ e $u_{2}$ non sarebbero linearmente indipendenti.

**Lezione Associata:** [[8. Funzioni Ipergeometriche]]