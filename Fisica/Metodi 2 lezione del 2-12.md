
### Recap lezione prima

Riprendiamo la lezione precedente.
$$
	F(a,b,c,z)=(1-z)^{c-a-b}F(c-a,c-b,c,z)
$$
Questa non è una continuazione analitica perchè entrambe convergono nella stessa regione
Da qua abbiamo fatto un cambio di variabile per ottenere:
$$
	F(a,b,c,z)=(1-z)^{-a} F\left( a,c,-b, \frac{z}{z-1} \right)=(1-z)^{-b}F\left( b,c,-a, \frac{z}{z-1} \right) \quad (*)
$$
Sfruttando questa, possiamo riscrivere $F(a,b,c,z)$ in termini di ipergeometriche centrate in $1$.
$$
	\begin{aligned}
	F(a,b,c,z)&= \frac{\Gamma(c)\Gamma(c-a-b)}{\Gamma(c-a)\Gamma(c-b)}F(a,b,a+b+1-c,1-z)+\\
	&+\frac{\Gamma(c)\Gamma(a+b-c)}{\Gamma(a)\Gamma(b)}(1-z)^{c-a-b}F(c-a,c-b,1+c-a-b,1-z)
	\end{aligned}
$$
Questa è una vera e propria continuazione analitica e ci permette di vedere che la funzione ipergeometrica ha due punti di ramificazione in $z=1,\infty$.

Successivamente ci siamo spostati verso l'obiettivo di scrivere la soluzione generale intorno all'infinito. Per farlo abbiamo usato due continuazioni analitiche successive.
Per farlo abbiamo usato la trasformazione $(*)$.
$$
	1-\frac{z}{z-1}=\frac{1}{1-z}
$$
In questo modo otteniamo cose che convergono al di fuori del raggio di convergenza:
$$
		\begin{aligned}
	F(a,b,c,z)=(1-z)^{-a}\frac{\Gamma(c)\Gamma(b-a)}{\Gamma(b)\Gamma(c-a)} F\left( a,c-b,a-b+1, \frac{1}{1-z} \right)+\\
	+\left( 1-z \right)^{-b} \frac{\Gamma(c)\Gamma(a-b)}{\Gamma(a)\Gamma(c-b)}F\left( c-a,b,b-a+1, \frac{1}{1-z} \right)
	\end{aligned}
$$
Riutilizzando una combinazione delle trasformazioni di prima troviamo:
$$
	\left( 1-\frac{1}{1-z'} \right)=\frac{1-z'-1}{1-z'}=\frac{\frac{1}{1-z}}{\frac{1}{1-z}-1}=\frac{1}{1-1+z}=\frac{1}{z}
$$
Con questo possiamo riscrivere tutto tramite funzioni centrate all'$\infty$.
$$
	F\left( a,c-b,a-b+1, \frac{1}{1-z} \right)\to\left( \frac{z}{z-1} \right)^{-a} F\left( a,a-c+1,a-b+1, \frac{1}{z} \right)
$$
$$
		F\left( c-a,b,b-a+1, \frac{1}{1-z} \right)\to\left( \frac{z}{z-1} \right)^{-b} F\left( b-c+1,b,b-a+1, \frac{1}{z} \right)
$$
Unendo il tutto ho:
$$
		F(a,b,c,z)=(-z)^{-a} \frac{\Gamma(c)\Gamma(b-a)}{\Gamma(b)\Gamma(c-a)} F\left( a,a-c+1,a-b+1, \frac{1}{z} \right)+(a\leftrightarrow b)
$$

Abbiamo detto che tutto questo discorso vale quando $c\neq -k,\; k\in \mathbb{N}$. E $a+b-c+1 \not\in \mathbb{Z}$.

Riprendiamo:
$$
		\begin{aligned}
	F(a,b,c,z)&= \frac{\Gamma(c)\Gamma(c-a-b)}{\Gamma(c-a)\Gamma(c-b)}F(a,b,a+b+1-c,1-z)+\\
	&+\frac{\Gamma(c)\Gamma(a+b-c)}{\Gamma(a)\Gamma(b)}(1-z)^{c-a-b}F(c-a,c-b,1+c-a-b,1-z)
	\end{aligned}
$$
e uardiamo il caso in cui $c=a+b+n$ (anche se non potrei).
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & z \\
	1-c & \underbrace{c-a-b}_{n} & b
	\end{Bmatrix}
$$
$$
	\begin{aligned}
	&F(a,b,c,z)=\frac{\Gamma(c)\Gamma(c-a-b)}{\Gamma(c-a)\Gamma(c-b)} \frac{\Gamma(a+b+1-c)}{\Gamma(a)\Gamma(b)}\sum^\infty_{k=0} \frac{\Gamma(a+k)\Gamma(b+k)}{k!\,\Gamma(a+b+1-c+k)}(1-z)^{k}+\\
	&+\frac{\Gamma(c)\Gamma(a+b-c)}{\Gamma(a)\Gamma(b)} \frac{\Gamma(1+c-a-b)}{\Gamma(c-a)\Gamma(c-b)}(1-z)^{c-a-b}\sum^\infty_{k=0} \frac{\Gamma(c-a+k)\Gamma(c-b+k)}{k!\,\Gamma(1+c-a-b+k)}(1-z)^k
	\end{aligned}
$$
Raccogliendo dei termini, è possibile riscrivere (VERIFICA):
$$
	\begin{aligned}
	&F(a,b,c,z)= \frac{\Gamma(c)}{\Gamma(a)\Gamma(b)\Gamma(c-a)\Gamma(c-b)} \frac{\pi}{\sin \pi(c-a-b)}[g_{1}(z)-g_{2}(z)]
	\end{aligned}
$$
con:
$$
	\begin{aligned}
	&g_{1}(z)=\sum^\infty_{k=0} \frac{\Gamma(a+k)\Gamma(b+k)}{k!\,\Gamma(a+b+1-c+k)}(1-z)^{k} \\
	&g_{2}(z)=\sum^\infty_{k=0} \frac{\Gamma(c-a+k)\Gamma(c-b+k)}{k!\,\Gamma(1+c-a-b+k)}(1-z)^{k-c-a-b}
	\end{aligned}
$$
nel limite $c-a-b\to n$ troviamo:
$$
	\sin \pi(c-a-b)=0
$$
Se il numeratore si annullase la funzione potrebbe essere definita.
$$
	\begin{aligned}
	\lim_{ c-a-b \to n } g_{1} &=\sum^\infty_{k=0} \frac{\Gamma(a+k)\Gamma(b+k)}{k!\, \Gamma(1-n+k)}(1-z)^k \\
	&= \sum^\infty_{l=0} \frac{\Gamma(a+n+l)\Gamma(b+n+l)}{\Gamma(l+n+1)l!}(1-z)^{n+l}=\lim_{ c-a-b \to n }g_{2} 
	\end{aligned}
$$
Dunque:
$$
	\lim_{ c-a-b \to n } F(a,b,c,z)= \frac{0}{0}
$$
Applichiamo De L'Hopital:
$$
	\begin{aligned}
	\lim_{ c \to n+a+b } & \frac{\pi\Gamma(n+a+b)}{\Gamma(a)\Gamma(b)\Gamma(b+n)\Gamma(a+n)} \frac{(\partial_{c}g_{1}-\partial_{c}g_{2})}{\pi \cos \pi(c-a-b)}=\\
	&=\frac{\Gamma(n+a+b)(-1)^{n}}{\Gamma(a)\Gamma(a+n)\Gamma(b)\Gamma(b+n)}\lim_{ c \to a+b+n }\left( \frac{ \partial  }{ \partial c } g_{1}-\frac{ \partial  }{ \partial c } g_{2} \right)
	\end{aligned}
$$
$$
	\frac{ \partial  }{ \partial c }  \frac{1}{\Gamma(a+b+1-c+k)}= \frac{\Gamma'(a+b+1-c+k)}{\Gamma^2(a+b+1-c+k)}=\frac{\psi(a+b+1-c+k)}{\Gamma(a+b+1-c+k)}
$$
$$
	\frac{ \partial  }{ \partial c } g_{1}= \sum^\infty_{k=0} \frac{\Gamma(a+k)\Gamma(b+k)}{k!\, \Gamma(a+b+1-c+k)}\psi(a+b+1-c+k)(1-z)^k
$$
La derivata di $g_{2}$ è più complessa perchè $c$ compare più spesso.
$$
	\begin{aligned}
	\frac{ \partial  }{ \partial c } g_{2}=&\sum^\infty_{k=0}  \frac{\Gamma(c-b+k)\Gamma(c-a+k)}{\Gamma(1+c-a-b+k)k!}[\psi(c-b+k)+\psi(c-a+k)\\
	&-\psi(1+c-a+k)](1-z)^{k+c-a-b}+\log(1-z)](1-z)^{k+c-a-b}
	\end{aligned}
$$
IL CASO CON n GENERICO è LASCIATO AL LETTORE.

Noi studiamo il limite per $n=0$.
$$
	\lim_{ c \to a+b } \partial_{c}g_{1}=\sum^\infty_{k=0} \frac{\Gamma(a+k)\Gamma(b+k)}{k!\,k!} \psi(k+1)(1-z)^k 
$$
$$
	\lim_{ c \to a+b } \partial_{c}g_{2} = \sum^\infty_{k=0} \frac{\Gamma(a+k)\Gamma(b+k)}{k!\,k!}(\psi(a+k)+\psi(b+k)-\psi(1+k)+\log(1-z))(1-z)^k
$$
Dunque:
$$
	\begin{aligned}
	&\lim_{ c \to a+b+\cancel{n} }F(a,b,c,z)= \frac{\Gamma(\cancel{n}+a+b)(-1)^{\cancel{n}}}{\Gamma(a)\Gamma(a+\cancel{n})\Gamma(b)\Gamma(b+\cancel{n})}\lim_{ c \to a+b+\cancel{n} }\left( \frac{ \partial  }{ \partial c } g_{1}-\frac{ \partial  }{ \partial c } g_{2} \right)=\\
	&=\frac{\Gamma(a+b)}{\Gamma^2(a)\Gamma^2(b)} \left[ -\log(1-z)\sum^\infty_{k=0} \frac{\Gamma(a+k)\Gamma(b+k)}{k!\,\Gamma(k+1)}(1-z)^k+\sum^\infty_{k=0}\tilde{C}_{k}(1-z)^k \right]=F(a,b,a+b,z)
	\end{aligned}
$$
con:
$$
	\tilde{C}_{k}=\frac{\Gamma(a+k)\Gamma(b+k)}{k!\,k!}(2\psi(k+1)-\psi(k+a)-\psi(k+b))
$$
A quanto pare questo è proprio quello che vogliamo.
Per capirne la ragione, riprendiamo il teorema di Fuchs. Il simbolo di Riemann per $n=0$ diventa:
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & z \\
	1-c & 0 & b
	\end{Bmatrix}
$$
poichè $\alpha_{1}=\beta_{1}$, sappiamo dallo scorso anno che le soluzioni attorno a $z=1$ sono:
$$
	u_{1}=F(a,b,1,1-z)
$$
$$
	u_{2}=Au_{1}\log(1-z)+B\sum_{k=0}\tilde{C}_{k}(1-z)^k
$$
La soluzione generale è dunque:
$$
	u(z)=k_{1}F(a,b,1,1-z)+k_{2}\left[ AF(a,b,1,z)\log(1-z)+B\sum^\infty_{k=0}d_{k}(1-z)^k \right]
$$
il termine tra le parentesi quadre è proprio quello che abbiamo appena ottenuto.
Lo stesso calcolo funziona anche per $n\neq 0$. Quello che succede è che una delle serie viene traslata e resta un termine finito aggiuntivo che prende termini solo da una delle due. Questa somma finita si può facilmente includere nello sviluppo regolare alla fine, ma il logaritmo continua ad esserci!
Dunque queste formule sono più generali e applicabili di quanto non ci aspettassimo.


#### Esercizi sulle ipergeometriche

Gli esercizi sulle ipergeometriche possono essere molto semplici.
Partiamo dal seguente simbolo di Riemann.
$$
	P\begin{Bmatrix}
	1 & 2 & \infty \\
	\frac{1}{2} & \frac{1}{4} & \sqrt{ 2 } & z \\
	-\frac{1}{4} & \frac{1}{2} & -\sqrt{ 2 }
	\end{Bmatrix}
$$
Scrivere la soluzione in un intorno di $1$ usando funzioni note.
Per risolverlo, riconduciamoci ad un ipergeometrica. In questo caso la trasformazione è banale.
$$
	w=z-1
$$
$$
	=P\begin{Bmatrix}
	0 & 1 & \infty \\
	\frac{1}{2} & \frac{1}{4} & \sqrt{ 2 } & w \\
	-\frac{1}{4} & \frac{1}{2} & -\sqrt{ 2 }
	\end{Bmatrix}
$$
Per renderla ipergeometrica devo anche annullare 2 indici di $0$ e $1$.
$$
		P\begin{Bmatrix}
	0 & 1 & \infty \\
	\frac{1}{2} & \frac{1}{4} & \sqrt{ 2 } & w \\
	-\frac{1}{4} & \frac{1}{2} & -\sqrt{ 2 }
	\end{Bmatrix}=w^{1/2}(1-w)^{1/4} P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 &  \sqrt{ 2 }+\frac{3}{4} & w\\
	-\frac{3}{4} & \frac{1}{4} & -\sqrt{ 2 }+\frac{3}{4}
	\end{Bmatrix}
$$
Questa mi da la prima soluzione.
una seconda soluzione è data dal simbolo:
$$
	(1-w)^{1/4}w^{-3/4}P\begin{Bmatrix}
	0 & 1 & \infty \\
	\frac{3}{4} & 0 & \sqrt{ 2 } & w \\
	0 & \frac{1}{4} & -\sqrt{ 2 }
	\end{Bmatrix}
$$
Dunque la soluzione generale è:
$$
	u(w)=k_{1}w^{1/2}(1-w)^{1/4}F\left( \sqrt{ 2 }+\frac{3}{2},-\sqrt{ 2 }+\frac{3}{4}, \frac{7}{4},2 \right)+k_{2}w^{-1/4}(1-w)^{1/4}F\left( \sqrt{ 2 },-\sqrt{ 2 }, \frac{1}{4}, w \right)
$$

RICONTROLLA LA SOLUZIONE A CASA

**ESERCIZIO 2**.
Consideriamo il seguente simbolo di Riemann.
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & z \\
	1-c & c-a-b & b
	\end{Bmatrix}
$$
Trovare una soluzione tale che ogni punto abbia soluzione regolare $\implies a=0$.
E che ogni punto abbia soluzione con polidromia di tipo potenza e che sia la stessa in ogni punto $\implies_{1}-c=c-b=b= \frac{1}{3}$.
Allora:
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & 0 & z \\
	\frac{1}{3} & \frac{1}{3} & \frac{1}{3}
	\end{Bmatrix}=z^{1/3}P\begin{Bmatrix}
	0 & 1 & \infty \\
	-\frac{1}{3} & 0 & \frac{1}{3} & z \\
	0 & \frac{1}{3} & \frac{2}{3}
	\end{Bmatrix}
$$
$$
	u(z)=k_{1}F\left( 0, \frac{1}{3}, \frac{2}{3},z \right)+k_{2}z^{1/3}F\left( \frac{1}{3}, \frac{2}{3}, \frac{4}{3}, z \right)
$$
RIFAI A CASA DA APPUNTI FRAU PER CAPIRE BENE CHE COSA VOGLIO TROVARE.



### Legame tra l'ipergeometrica e l'equazione di Legendre Associata

$$
	(1-z^2)u''-2zu'+\left[ \nu(\nu+1)- \frac{\mu^2}{1-z^2} \right]u=0
$$
l'equazione di Legendre compare nello studio delle autofunzioni di $L^2$.

Iniziamo studiando la soluzione, come se fosse un esercizio.
$$
	P(z)= \frac{2z}{(z-1)(z+1)}
$$
$$
	Q(z)=-\frac{\mu^2}{(z-1)^2(z+1)^2}+ \frac{\nu(\nu+1)}{(z-1)(z+1)}
$$
Costruiamo il simbolo di Riemann:
$$
	z=1 :\qquad p_{0}=1,\;q_{0}=-\frac{\mu^2}{4}\implies \rho^2-\frac{\mu^2}{4}=0 \implies \alpha=-\beta=\frac{\mu}{2}
$$
$$
	z=\infty: \qquad p_{0}=2,\,q_{0}=-\nu(\nu+1)\implies \rho^2-rhp+\nu(\nu+1)=0
$$
$$
	\implies \begin{cases}
	\alpha=\nu+1 \\
	\beta=-\nu
	\end{cases}
$$
Dunque il simbolo di Riemann è:
$$
	P\begin{Bmatrix}
	-1 & 1 & \infty \\
	\frac{\mu}{2} & \frac{\mu}{2} & \nu+1 & z \\
	-\frac{\mu}{2} & -\frac{\mu}{2} & -\nu
	\end{Bmatrix}
$$
Devo mandare $1$ in $0$ e $-1$ in $1$.
$$
	w=\frac{1-z}{2}
$$
$$
	=P\begin{Bmatrix}
	0 & 1 & \infty \\
	\frac{\mu}{2} & \frac{\mu}{2} & \nu+1 & w \\
	-\frac{\mu}{2} & -\frac{\mu}{2} & -\nu
	\end{Bmatrix}
$$
Per renderla un'ipergeometrica devo azzerare 2 indici.
$$
	=w^{-\mu/2}(1-w)^{\mu/2} P\begin{Bmatrix}
	0 & 1 & \infty \\
	\mu & 0 & \nu+1
 & w \\
 0 & -\nu & -\nu	\end{Bmatrix}
$$
La scelta $-\frac{\mu}{2}$ e $+\frac{\mu}{2}$ è molto comoda perchè lascia invariati gli indici associati all'$\infty$.

Scriviamo una soluzione:
$$
	P^\mu_{\nu}(z)=k \left( \frac{1-z}{2} \right)^{-\mu/2} \left( \frac{1+z}{2} \right)^{\mu/2}F\left( \nu+1,-\nu,1-\mu, \frac{1-z}{2} \right)
$$
Scegliamo come normalizzazione $k= \frac{1}{\Gamma(1-\mu)}$
$$
		P^\mu_{\nu}(z)=\frac{1}{\Gamma(1-\mu)} \left( \frac{1+z}{1-z} \right)^{\mu/2} F\left( \nu+1,-\nu,1-\mu, \frac{1-z}{2} \right)
$$
Questa è detta funzione associata di Legendre di prima specie.
Studiando l'altra soluzione troveremo semplicemente:
$$
	P^{-\mu}_{\nu}(z)
$$
Dal simbolo di Riemann si vede che se $\mu \not\in \mathbb{Z}$ le due soluzioni sono linearmente indipoendenti.
In fisica quel $\mu$ è proprio intero (ne parliamo domani).

