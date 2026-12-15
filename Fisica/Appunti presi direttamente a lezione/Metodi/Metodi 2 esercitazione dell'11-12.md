
### Esercizio 1

Copia l'inizio, partendo dall'equazione con 3 punti Fuchsiani troviamo:
$$
	P\begin{Bmatrix}
	-1 & 1 & \infty \\
	0 & 0 & -\frac{1}{2} & z \\
	\frac{3}{2} & \frac{1}{2} & -\frac{1}{2}
	\end{Bmatrix}\equiv \mathcal{L}(u_{1}(z),u_{2}(z))
$$
Riconduciamo questo simbolo di Riemann ad un'equazione ipergeometrica:
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & z \\
	1-c & c-a-b & b
	\end{Bmatrix}
$$
Con $(1-c)+(c-a-b)+b+a=1$.

Cerco la trasformazione lineare fratta $(-1,1,\infty)\mapsto(0,1,\infty)$.
$$
	z'=\frac{z+1}{2}
$$
Il simbolo di Riemann sarà dunque:
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & -\frac{1}{2} & \frac{z+1}{2} \\
	\frac{3}{2} & \frac{1}{2} & -\frac{1}{2}
	\end{Bmatrix}
$$
Da qua posso trovare le soluzioni:
$$
	c=1- \frac{3}{2}= -\frac{1}{2}
$$
Una soluzione è data dalla funzione ipergeometrica:
$$
	u_{1}(z)=F\left( -\frac{1}{2}, -\frac{1}{2}, -\frac{1}{2}, \frac{z+1}{2} \right)
$$
Ora ci basta trovare una qualunque soluzione linearmente indipendente a questa.
Per farlo posso tirare fuori una singolarità:
$$
		P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & -\frac{1}{2} & \frac{z+1}{2} \\
	\frac{3}{2} & \frac{1}{2} & -\frac{1}{2}
	\end{Bmatrix}=\left( \frac{z+1}{2} \right)^{3/2} P\begin{Bmatrix}
	0 & 1 & \infty \\
	-\frac{3}{2} & 0 & 1 & \frac{z+1}{2} \\
	0 & \frac{1}{2} & 1
	\end{Bmatrix}
$$
$$
	\implies u_{2}(z)=\left( \frac{z+1}{2} \right)^{3/2} F\left( 1,1, \frac{5}{2}, \frac{z+1}{2} \right)
$$
Ci sono soluzioni Logaritmiche all'infinito?
Sì perchè i 2 indici all'$\infty$ sono gli stessi e il teorema di Fuchs ci dice che all'infinito una delle 2 soluzioni avrà un termine logaritmico.

### Esercizio 2

Dato il simbolo di Riemann:
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & z \\
	1-c & c-a-b & b
	\end{Bmatrix}
$$
con $x \in \mathbb{C}$.
- $u_{1}(z)$ e $u_{2}(z)$ risolvono l'equazione ipergeometrica
- $u_{1}(z)=P_{2}(z)$, polinomio di grado 2
- $\begin{cases}u_{2}(z) \sim c_{1}z^{1/6} & z\to{0} \\  u_{2}(z)\sim c_{2}(z-1)^{-1/2} & z\to{1}\end{cases}$

Sappiamo che $F(-n,b,c,z)=P_{n}(x)\implies a=-2$
Dagli andamenti asintotici sappiamo $1-c$ e $c-a-b$. Dunque:
$$
		P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & -2  & z \\
	\frac{1}{6} & -\frac{1}{2} & x
	\end{Bmatrix}
$$
L'ultimo coefficiente lo troviamo sapendo che:
$$
	-2+\frac{1}{6}-\frac{1}{2}+x=1\implies x= \frac{10}{3}
$$
Ora possiamo trovare le soluzioni:
$$
	u_{1}(z)=F\left( -2, \frac{10}{3}, \frac{5}{6},z \right)=1-8z+ \frac{104}{11}z^2
$$
Chi è $u_{2}(z)$? Imponiamo gli andamenti asintotici andando ad agire sul simbolo di Riemann estraendo le singolarità.
$$
	\dots=z^{1/6}P\begin{Bmatrix}
	0 & 1 & \infty \\
	-\frac{1}{6} & -\frac{1}{6} & -2+\frac{1}{6} & z \\
	0 & -\frac{1}{2} & \frac{10}{3}+\frac{1}{6}
	\end{Bmatrix}\implies u_{2}(z)=z^{1/6} F\left( -\frac{11}{6}, \frac{21}{6} , \frac{7}{6},z\right)
$$
Poichè l'unica singolarità di $u_{1}$ è quella all'infinito, abbiamo la garanzia che $u_{2}$ abbia anche una singolarità in $z=1$ con lo stesso andamento previsto dalla consegna.

### Esercizio 3

$$
	P\begin{Bmatrix}
	\alpha & i & -i \\
	i\alpha & i & \frac{2}{3} & z \\
	-i & \frac{1}{3} & \alpha^2
	\end{Bmatrix}
$$
1. Determinare i possibili valori di $\alpha$
2. Determinare un sistema di soluzioni

Imponiamo che la somma degli indici sia $1$:
$$
	i\alpha+1+\alpha^2=1\implies \alpha(\alpha+i)=0\implies \begin{cases}
	\alpha=0 \\
	\alpha=-i
	\end{cases}
$$
La soluzione $\alpha=-i$ non va bene perchè abbiamo già una singolarità in $-i$.
Dunque il simbolo di Riemann sarà:
$$
	P\begin{Bmatrix}
	0 & i & -i \\
	0 & i & \frac{2}{3} & z \\
	-i & \frac{1}{3} & 0
	\end{Bmatrix}
$$
Per trovare un sistema di soluzione riconduciamo questo al simbolo di Riemann di un Ipergeometrica. Per fare ciò mi basta portare $-i$ in $0$ e $i$ in $\infty$ e $0$ in $1$.
$$
	z'= - \frac{z+i}{z-i}=\frac{i+z}{i-z}= \frac{1-iz}{1+iz}
$$
Questa funzione mappa il piano complesso superiore nel disco
$$
	\dots=P\begin{Bmatrix}
	0  & 1 & \infty\\
	0  & 0 & i & \frac{1-iz}{1+iz}\\
	\frac{2}{3} & -i & \frac{1}{3}
	\end{Bmatrix}
$$
Da qua trovo immediatamente la soluzione regolare in $w=0$
$$
	u_{1}(z)=F\left( i, \frac{1}{3}, \frac{1}{3}, \frac{1-iz}{1+iz} \right)
$$
A questo punto porto fuori la singolarità in $0$:
$$
	\dots=\left( \frac{1-iz}{1+iz} \right)^{2/3} P\begin{Bmatrix}
	0 & 1 & \infty \\
	-\frac{2}{3} & 0 & i+\frac{2}{3} & \frac{1-iz}{1+iz} \\
	0 & -i & \frac{1}{3}+\frac{2}{3}
	\end{Bmatrix}
$$
$$
	\implies u_{2}(z)= \left( \frac{1-iz}{1+iz} \right)^{2/3} F\left( i+\frac{2}{3}, 1, \frac{5}{3}, \frac{1-iz}{1+iz} \right)
$$
### Esercizio 4

$$
	u_{1}(z)= \sqrt{ \frac{z^5}{z-1} }
$$
Risolve un equazione ipergeometrica.
- Determinare il simbolo di Riemann
- Determinare $u_{2}(z)$ linearmente indipendente da $u_{1}$
- Verificare che esiste una combinazione lineare di $u_{1}$ e $u_{2}$ che ha comportamento all'$\infty$ dettato dagli indici

$$
\begin{cases}
u_{1}(z) \sim z^{5/2} & z\to0 \\
u_{1}(z) \sim z^{-1/2} & z\to 1 \\
u_{1}(z) \sim z^{2} & z\to \infty
\end{cases}
$$
E ho tre dei 4 indici, l'ultimo è fissato dal fatto che la somma debba fare $1$.
$$
	x=1-\frac{5}{2}+\frac{1}{2}+2=1
$$
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & -2 & z \\
	\frac{5}{2} & -\frac{1}{2} & 1
	\end{Bmatrix}
$$
La seconda soluzione posso facilmente ricavarla da qua:
$$
	u_{2}(z)=F\left( -2,1,-\frac{3}{2},z \right)=\sum^\infty_{n=0} \frac{(-2)_{n}(1)_{n}}{\left( -\frac{3}{2} \right)_{n}} \frac{1}{n!} z^n
$$
Proviamo a sommare la serie:
$$
	\begin{aligned}
		&\sum^\infty_{n=0} \frac{(-2)_{n}(1)_{n}}{\left( -\frac{3}{2} \right)_{n}} \frac{1}{n!} z^n=1+\frac{(-2)_{1}}{\left( -\frac{3}{2} \right)_{1}}z+\frac{(-2)_{2}}{\left( -\frac{3}{2} \right)_{2}}z^2=\\
		&=1+\frac{4}{3}z+\frac{-2(-2+1)}{-\frac{3}{2}\left( -\frac{3}{2}+1 \right)}z^2=1+\frac{4}{3}z+\frac{8}{3}z^2
	\end{aligned}
$$
Risolviamo l'ultimo punto.
Le due soluzioni così scritte hanno lo stesso andamento all'infinito. Posso trovare una combinazione lineare con andamento all'infinito dettato dall'indice di valore $1$, cioè $\sim z^{-1}$.
Proviamo a riscrivere $u_{1}$ in serie:
$$
	u_{1}(z)=z^2 \left( \frac{z}{z-1} \right)^{1/2}=z^2\left( 1-\frac{1}{z} \right)^{1/2}=z^2 \sum_{n=0}^\infty (-1)^n \binom{-\frac{1}{2}}{n}z^{-n}=z^2\sum_{n=0}^\infty \frac{\left( \frac{1}{2} \right)_{n}}{n!}z^{-n}
$$
Troncando la serie troviamo:
$$
	\begin{aligned}
	u_{1}(z)&=z^2\left( 1+\frac{1}{2}z^{-1}+\frac{3}{8}z^{-2}+O(z^{-3}) \right)=\\
	&=z^2+\frac{1}{2}z+\frac{3}{8}+O\left( \frac{1}{z} \right)=\frac{3}{8}\left( 1+\frac{4}{3}z+\frac{8}{3}z^2 \right)+O\left( \frac{1}{z} \right)
	\end{aligned}
$$
Dunque, se io faccio:
$$
	u_{2}(z)-\frac{8}{3}u_{1}(z)\underset{z\to \infty}{=}O\left( \frac{1}{z} \right)
$$
### Esercizio 5

$$
	z^2(z^2-1)u''+z(z+1)(\alpha z-1)u'+\frac{1}{9}u=0
$$
- Determinare $\alpha: \text{equazione di Papperitz-Riemann}$
- Determinare un sistema completo di soluzioni

$$
	P(z)= \frac{\alpha z-1}{z(z-1)}\qquad Q(z)=\frac{1}{9z^2(z-1)(z+1)}
$$
$P(z)$ è singolare n $z=0,1,\infty$ mentre $Q(z)$ è singolare in $z=0,1,-1$.
Sembrano esserci 4 singolarità.
Riflettiamo su cosa significhi per un punto di essere regolare in $z=\infty$.
$u(z)$ è regolare all'$\infty$ se:
$$
	P(z)=\frac{2}{z}+O\left( \frac{1}{z^2} \right)
$$
e:
$$
	Q(z)=O\left( \frac{1}{z^2} \right)
$$
Per regolarizzare l'infinito devo scegliere $\alpha=2$.
Trovo:
$$
	\begin{cases}
	p_{0}=0 & q_{0}=0 & z=-1 \\
	p_{0}=1 & q_{0}=-\frac{1}{9} & z=0 \\
	p_{0}=1 & q_{0}=0 & z=1
	\end{cases}
$$
Riolvendo le equazioni indiciali troviamo:
$$
	P\begin{Bmatrix}
	-1 & 0 & 1 \\
	0 & \frac{1}{3} & 0 & z \\
	1 & -\frac{1}{3} & 0
	\end{Bmatrix}
$$
Mappiamo questo nel simbolo di un'ipergeometrica: $(0,1,-1)\to(0,1,\infty)$.
$$
	z'=2\frac{z}{z+1}
$$
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	\frac{1}{3} & 0 & 0 & \frac{2z}{z+1} \\
	-\frac{1}{3} & 0 & 1
	\end{Bmatrix}=z'^{1/3} P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & \frac{1}{3} & z' \\
	-\frac{2}{3} & 0 & \frac{4}{3}
	\end{Bmatrix}\implies u_{1}(z)=(z')^{1/3} F\left( \frac{1}{3}, \frac{4}{3}, \frac{5}{3}, z' \right)
$$
Come altra solzione tiro fuori $z'^{-1/3}$:
$$
	u_{2}(z)=(z')^{-1/3}F\left( -\frac{1}{3}, \frac{2}{3}, \frac{1}{3}, z' \right)
$$


