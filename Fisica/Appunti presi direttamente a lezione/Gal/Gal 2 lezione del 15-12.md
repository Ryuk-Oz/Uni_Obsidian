
Le 2 lezioni prima sono già state inserite nel capitolo "rivisto"

Continuiamo a parlare di azioni su gruppi.
$$
	SU(2)= \{ M\in GL(2,\mathbb{C}): \,^t\bar{M}M=Id, \quad \det M=1 \}
$$
è un gruppo di Lie di dimensione $3$.
$$
	T_{I}SU(2) \text{ generato da } i\sigma_{x},\; i\sigma_{y},\;i\sigma_{z}
$$
Le trasformazioni degli spazi Spin (che sono $\mathbb{C}^n$) sono date da:
$$
	SU(2) / \pm Id
$$
Oggi vediamo come fa $SU(2)$ ad essere una trasformazione di $\mathbb{C}^n$.
Questo è legato alla definizione di azione di $G$ su $V$.
Sia $G$ un gruppo e $V$ uno spazio vettoriale. Un'azione di $G$ su $V$ è un omomorfismo
$\rho:G\to \text{Aut}(V)$.
Facciamo un esempio.
Prendiamo come gruppo:
$$
	G=GL(2,\mathbb{C})
$$
Questo ha un'azione naturale su $V=\mathbb{C}^2$:
$$
	\rho(M)(v)=M v
$$
Tuttavia esistono molte altre azioni, meno ovvie. In particolare, $GL$ agisce su $\forall P_{n}[Z]$, cioè l'insieme dei polinomi omogenei di grado $n$ in 2 variabili $z=(z_{1},z_{2})$.
$$
	\rho_{1}:GL(2,\mathbb{C})\to \text{Aut}(P_{1}[Z]=\{ p(z)=\lambda z_{1}+\mu z_{2} \})
$$
Cioè $\rho_{1}(M)(P_{1})=$ polinomio di I grado.
Se:
$$
	M=\begin{pmatrix}
	a & b \\
	c & d
	\end{pmatrix}
$$
Allora $\rho_{1}$ agirà nel seguente modo:
$$
	\rho_{1}(M)(P=z_{1})=az_{1}+cz_{2}
$$
$$
	\rho_{1}(M)(p=z_{2})=bz_{1}+dz_{2}
$$
Troviamo che: (???????????)
$$
	\rho_{1}(M)(p)\, (z) =p(zM)
$$

$\rho_{1}(M)$ è lineare su $P_{1}[z]$, allora posso riscriverla come una matrice rispetto alla base data da $p_{1}=z_{1}$ e $p_{2}=z_{2}$.
In particolare:
$$
	\rho_{1}(M)=\begin{pmatrix}
	a & b \\
	c & d
	\end{pmatrix}=M
$$
Non ho trovato nulla di nuovo perchè $P_{1}[z]\simeq \mathbb{C}^2$
Proviamo a salire col grado dei polinomi:
$$
	\rho_{2}:GL(2)\to P_{2}[z]=\{ \text{polinomi omogenei di secondo grado in }(z_{1},z_{2}) \}
$$
$P_{2}[z]$ è generato da $z_{1}^2,z_{2}^2,z_{1}z_{2}$ ed è quindi riconducibile a $\mathbb{C}^3$, posso dunque ottenere qualcosa di nuovo.
$$
	\begin{cases}
	\rho_{2}(M)(p=z_{1}^2)=(\rho_{1}(M)(z_{1}))^2=(az_{1}+cz_{2})^2=a^2z_{1}^2+2acz_{1}z_{2}+c^2z_{2}^2 \\
	\rho_{2}(M)(p=z_{1}z_{2})=abz_{1}^2+(ad+bc)z_{1}z_{2}+cdz_{2}^2 \\
	\rho_{2}(M)(p=z_{2}^2)=b^2z_{1}^2+2bdz_{1}z_{2}+d^2z_{2}^2
	\end{cases}
$$
Posso dunque estendere nuovamente per linearità a tutto $P_{2}[z]$ e ottenere una formula generale:
$$
	\rho_{2}(M)(p)\,(z)=p(zM)
$$
$$
	\rho_{2}(M)\simeq \begin{pmatrix}
	a^2 & ab & b^2 \\
	2ac & (ad+bc) & 2bd \\
	c^2 & cd & d^2
	\end{pmatrix}
$$
Così facendo posso trovare la matrice che rappresenta $\rho_{n}$, azione su $\mathbb{C}^n$.
**OSS:**
$\rho_{n}:GL(2)\to \text{Aut}(P_{n}[z])$ è davvero un omomorfismo.
Ossia:
$$
	\rho_{n}(M_{1}M_{2})=\rho_{n}(M_{1})\circ\rho_{n}(M_{2})
$$
Usando la formula che abbiamo appena "dimostrato" essere generale:
$$
	\begin{aligned}
	\rho_{n}(M_{1}M_{2})(p)(z)&=p(zM_{1}M_{2})=\rho_{n}(M_{2})(p)(zM_{1}) \\
	&=\rho_{n}(M_{1})(\rho_{n}(M_{2})(p)\,(z))=\rho_{n}(M_{1})\rho_{n}(M_{2})(p)\, (z)
	\end{aligned}
$$
Ho trovato un modo per fare agiri matrici $2\times 2$ su spazi di dimensione più elevata di 2.

Vediamo qual è il legame con la meccanica quantistica:
$\mathbb{C}^n$ = spazio Spin. Le trasformazioni unitarie su $\mathbb{C}^n$ si ottengono restringendop $\rho_{n}$ da $GL(2)$ a $U(2)$. Se vogliamo eliminare fasi inutili dobbiamo usare $U(2) /S^1$ su $P(\mathbb{C}^n)$, spazio proiettivo.
$$
	U(2) / S^1 = SU(2) /\pm Id
$$
e quindi ci interessano le azioni di $SU(2) /\pm Id$ su $P(\mathbb{C}^n)$.

Quali $\rho_{n}$ non distinguono $\pm M$?
$$
	\rho_{n}(M)=\rho_{n}(-M)
$$
$$
	\rho_{1}(M)(z_{1})=az_{1}+cz_{2}=-(-az_{1}-cz_{2})=\rho_{1}(-M)(z_{1})
$$
$\rho_{2}$ invece funziona. Possiamo concludere dunque che:
$$
	\rho_{2n} \text{ su } SU(2) \text{ descrive bene l'azione di } SU(2)/ \pm Id \text{ su } \mathbb{C}^n
$$
Invece $\rho_{2n+1}$ no.
Quindi funziona bene per spin interi ma non per spin seminteri.


### Algebre di Lie

>[!abstract] Definizione di Algebra di Lie
>Un'algebra di Lie è uno spazio vettoriale dotato di un'operazione extra binaria interna
>
>$$
>	\mathfrak{g}\times\mathfrak{g}\to\mathfrak{g},\; x,y \mapsto [X,Y]
>$$
>tale da:
>- essere anticommutativa: $[X,Y]=-[X,Y]$
>- soddisfare l'identità di Jacobi: $[[X,Y],Z]+[[Y,Z],X]+[[Z,X],Y]=0$

Un omomorfismo di un algebra di Lie è:
$$
	\varphi: \mathfrak{g}_{1}\to\mathfrak{g}_{2}\; \text{lineare e t.c. } \varphi[x,y]=[\varphi x,\varphi y]
$$
Un algebra di lie si dice Abeliana se $[\cdot,\cdot]\equiv 0$.
Una sottoalgebra di Lie $h\leq\mathfrak{g}$ è un ssp chiuso rispetto a $[\cdot,\cdot]$
**Esempi:**
1. $\forall V$ spazio vettoriale è un algebra di Lie abeliana con un bracket adeguatp
2. $gl(n,\mathbb{R})$ e $gl(n,\mathbb{C})$ con operazione $[M,N]=MN-NM$
3. $sl(n,\mathbb{R}):=\{ M: \text{Tr}M=0 \}$, per ogni $M,N\in sl$ ho $[M,N]\in sl$
4. $\mathfrak{O}(n):=\{ \text{matrici antisimmetriche} \}$, prese $M,N \in \mathfrak{O}(n)$ abbiamo:
   $[M,N]=MN-NM \in \mathfrak{O}(n)$
5. $v(n):=\{ \text{marici anti-autoaggiunte} \}$ e $Sv(n)=\{\text{matrici antiautoaggiunte con Tr} =0 \}$
Gli esempi $3,4$ sono sottoalgebre di $gl(n,\mathbb{R})$.
6. I campi vettoriali su $M$ dotati di un operatore di commutazione formano un'algebra di Lie infinito dimensionale

**OSS:** si tratta di una lista di $T_{I}G$ con $G=\{ GL,SL,O,U,SU \}$.

>[!abstract] Definizione di azione di un algebra su uno spazio vettoriale
>Sia $\mathfrak{g}$ un'algebra di lie e $V$ uno spazio vettoriale. L'azione $\rho$ di $\mathfrak{g}$ su $V$ è un'omomorfismo:
>
>$$
>	\rho:\mathfrak{g}\to \text{End}(V)=\{ f:V\to V \text{ lineare} \}
>$$

$\text{End}(V)$ è un algebra di lie con commutatore $[f,g]=f \circ g- g \circ f$.
In questo caso omomorfismo significa:
$$
	\rho([X_{1},X_{2}]_{\mathfrak{g}})= [\rho(X_{1}),\rho(X_{2})]_{\text{End}}
$$
Esempio: $gl(2,\mathbb{C})$ ha un'azione naturale du $\mathbb{C}^2$
Altre si possono costruire tramite i polinomi:
$$
	\rho_{n}:gl(2,\mathbb{C})\to \text{End}(P_{n}[z])
$$
Con $M=\begin{pmatrix}a & b \\  c & d \end{pmatrix}$ possiamo costruire $\rho_{n}$ così:
$$
	\rho_{n}(M)(p)(z)= \frac{ \partial p }{ \partial z } |_{z_{1}}\cdot(az_{1}+cz_{2})+ \frac{ \partial p }{ \partial z_{2} }|_{z}\cdot(bz_{1}+dz_{2})
$$
Applichiamo questa definizione a:
$$
	M=i\sigma_{x}=i\begin{pmatrix}
	0 & 1 \\
	1 & 0
	\end{pmatrix}
$$
in questo caso $n=2$ ossia $P_{2}[z]\simeq \mathbb{C}^3$.
$$
	\begin{aligned}
	\rho_{2}\left(i\begin{pmatrix}
	0 & 1 \\
	1 & 0
	\end{pmatrix}\right)(z_{1}^2)&=i_{2}z_{1}\cdot(z_{2})\\
	(z_{1}z_{2})&=i(z_{2}\cdot z_{2}+z_{1}\cdot z_{1})\\
	(z_{2}^2)&=i(2z_{2}\cdot z_{1})
	\end{aligned}
$$
La matrice associata a $\rho_{2}(i\sigma_{x})$ rispetto a $\{ z_{1}^2, z_{1}z_{2}, z_{2}^2 \}$ è:
$$
	i\begin{pmatrix}
	0 & 1 & 0 \\
	2 & 0 & 2 \\
	0 & 1 & 0
	\end{pmatrix} = J_{x}
$$
verifica che sia davvero la stessa $J_{x}$ di MQ.
Analogamente troviamo
$$
	J_{z}=-i\begin{pmatrix}
	2 & 0 & 0 \\
	0 & 0  & 0 \\
	0 & 0 & -2
	\end{pmatrix}
$$
