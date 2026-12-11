
$$
		F(a,b,c,z)=\sum^\infty_{k=0} \frac{1}{k!} \frac{(a)_{k}(b)_{k}}{(c)_{k}}z^k=\frac{\Gamma(c)}{\Gamma(a)\Gamma(b)} \sum^\infty_{k=0} \frac{1}{k!} \frac{\Gamma(a+k)\Gamma(b+k)}{\Gamma(c+k)}z^k
$$
Definiamo una nuova funzione:
$$
	\bar{F}(a,b,c,z)=\frac{1}{\Gamma(c)}\Gamma(a,b,c,z)
$$
Abbiamo appurato che per $c$ intero negativo $F(a,b,c,z)$ non esiste, cosa succede se provo a rimuovere questa singolarità dividendo per $\Gamma(c)$ (singolare per $c \in \mathbb{Z}^-$?
Si tratta ancora di una soluzione dell'ipergeometrica? In generale no, cosa succede in casi più specifici? 
Studiamo il caso $c=-N$.
$$
	\bar{F}(a,b,-N,z)=\frac{1}{\Gamma(a)\Gamma(b)}\sum^\infty_{k=0} \frac{\Gamma(a+k)\Gamma b+k}{k! \,\Gamma(-N+k)}z^k=\frac{1}{\Gamma(a)\Gamma(b)}\sum^\infty_{k=N+1} \frac{\Gamma(a+k)\Gamma (b+k)}{k! \,\Gamma(-N+k)}z^k
$$
Cambiamo indice. Sia $k=l+N+1\implies l=k-N-1$.
$$
	\bar{F}(a,b,-N,z)=\frac{1}{\Gamma(a)\Gamma(b)}\sum^\infty_{l=0} \frac{\Gamma(a+N+1+l)\Gamma(b+N+l+1)}{\Gamma(l+1)(l+N+1)!}z^{N+1+l}
$$
Osservo che $\Gamma(l+1)=l!$ e $(l+1+N)! = \Gamma(N+2+l)$.
In questo modo posso riscrivere la nuova funzione come:
$$
	\begin{aligned}
	\bar{F}=&\frac{\Gamma(a+N+1)\Gamma(b+N+1)}{\Gamma(a)\Gamma(b)\Gamma(N+2)} \frac{\Gamma(N+2)}{\Gamma(a+N+1)\Gamma(b+N+1)}\\
	 &z^{N+1} \sum^\infty_{l=0} \frac{\Gamma(a+N+1+l)\Gamma(b+N+1+l)}{l! \,\Gamma(N+2+L)}z^l
	\end{aligned}
$$
Dunque:
$$
	\bar{F}(a,b,-N,z)=\frac{\Gamma(a+N+1)\Gamma(b+N+1)}{\Gamma(a)\Gamma(b)(N+1)!}F(a+N+1,b+N+1,N+2,z)\;z^{N+1}=\text{cost}\cdot u_{2}
$$
nel caso in cui $c\in \mathbb{Z}^-$.
Dunque, nel caso in cui $c=-N$, $\bar{F}$ è soluzione dell'ipergeometrica, ed è esattamente la soluzione complementare a quella da cui siamo partiti.

Spesso è possibile ricndurre ipergeometriche a funzioni note:

- Se $a$ o $b$ sono interi negativi l'ipergeometrica ri riconduce ad un polinomio.
Ricordiamo infatti che:
$$
	(a)_{n}=a(a+1)\dots(a+n-1)\implies(-N)_{{N+1}}=-N(-N+1)\dots(-N+N)=0
$$
Altri esempi sono i sequenti (osservando che $(1)_{n}=n!$):
$$
	F(a,1,a,z)=F(1,b,b,z)=\sum^\infty_{k=0}z^k = \frac{1}{1-z}
$$
$$
	F(a,b,b,z)=\sum^\infty_{k=0} \frac{1}{k!}(a)_{k}z^k
$$
**Oss:** 
$$
\frac{(a)_{k}}{k!}=\frac{a(a+1)\dots(a+k-1)}{k!}
$$
$$
	\binom{-a}{n} =\frac{(-a-n +1)(-a-n+2)\dots(-a)}{n!}=(-1)^n \frac{a(a+1)\dots(a+n-1)}{n!}
$$
allora:
$$
	\frac{(a)_{k}}{k!}=(-1)^k \binom{-a}{k}
$$
e otteniamo:
$$
	F(a,b,b,z)=\sum^\infty_{k=0}\binom{-a}{k}(-z)^k=(1-z)^{-a}
$$
$$
	F(1,1,2,z)=\sum^\infty_{k=0} \frac{\cancel{(1)_{k}}(1)_{k}}{\cancel{k!}\,(2)_{k}}z^k = \frac{1}{z} \sum^\infty_{k=0} \frac{z^{k+1}}{k+1}=-\frac{1}{z}\log(1-z)
$$
A casa mostra che:
$$
	F\left( \frac{1}{2},1, \frac{3}{2},z^2 \right)= \frac{1}{2z} \log\left( \frac{1+z}{1-z} \right)
$$
Sfrutta l'integrazione tramite fratti semplici.
### Derivate dell'ipergeometrica

Parto dalla serie e derivo termine a termine.
$$
	\frac{dF}{dz}= \frac{\Gamma(c)}{\Gamma(a)\Gamma(b)}\sum^\infty_{k=1} \frac{1}{k!} \frac{\Gamma(a+k)\Gamma(b+k)}{\Gamma(c+k)}k \, z^{k-1}
$$
Sia $k-1=l$:
$$
	\frac{dF}{dz}= \frac{\Gamma(c)}{\Gamma(a)\Gamma(b)}\sum^\infty_{l=0} \frac{1}{l!} \frac{\Gamma(a+l+1)\Gamma(b+l+1)}{\Gamma(c+l+1)}z^l
$$
A questo punto moltiplico e divido per $\Gamma(c+1)\Gamma(b+1)\Gamma(a+1)$ otteniamo::
$$
		\frac{dF}{dz}= \frac{ab}{c} \frac{\Gamma(c+1)}{\Gamma(a+1)\Gamma(b+1)}\sum^\infty_{l=0} \frac{1}{l!} \frac{\Gamma(a+l+1)\Gamma(b+l+1)}{\Gamma(c+l+1)}z^l=\frac{ab}{c}F(a+1,b+1,c+1,z)
$$
Generalizzando:
$$
	\frac{d^nF}{dz^n}=\frac{(a)_{n}(b)_{n}}{(c)_{n}}F(a+n,b+n,c+n,z)
$$
Le funzioni ipergeometriche spostate di 1 si dicono ipergeometriche contigue e vale la seguente proprietà:
$$
	(c-a-b)F(a,b,c,z)+a(1-z)F(a+1,b,c,z)-(c-b)F(a,b-1,c,z)=0
$$
(DIMOSTRA A CASA)

### Metodi alternativi per scrivere la funzione ipergeometrica

#### Rappresentazione di Gauss della funzione ipergeometrica

$$
	\frac{\Gamma(b+n)}{\Gamma(c+n)}=B(b+n,c-b) \frac{1}{\Gamma(c-b)}= \frac{1}{\Gamma(c-b)}\int^1_{0} dt \, t^{b+n-1}(1-t)^{c-b-1}
$$

Ricordiamo la forma dell'ipergeometrica:
$$
			F(a,b,c,z)=\frac{\Gamma(c)}{\Gamma(a)\Gamma(b)} \sum^\infty_{k=0} \frac{1}{k!} \frac{\Gamma(a+k)\Gamma(b+k)}{\Gamma(c+k)}z^k
$$
Dunque:
$$
			F(a,b,c,z)=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)} \sum^\infty_{k=0} \frac{z^k}{k!} \frac{\Gamma(a+k)}{\Gamma(a)}\int^1_{0} dt\,t^{b+k-1}(1-t)^{c-b-1}
$$
Porto l'integrale fuori dalla serie:
$$
	F(a,b,c,z)=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)}\int^1_{0} dt\, t^{b-1} (1-t)^{c-b-1} \sum^\infty_{n=0} \frac{1}{n!} \frac{\Gamma(a+n)}{\Gamma(a)} (zt)^n
$$
Ricordandoci che:
$$
	(-1)^n \frac{\Gamma(a+n)}{\Gamma(a)n!}=\binom{-a}{n}
$$
Troviamo:
$$
\begin{aligned}
	F(a,b,c,z)&=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)}\int^1_{0} dt\, t^{b-1} (1-t)^{c-b-1} \sum^\infty_{n=0} \binom{-a}{n} (-zt)^n = \\
	&=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)}\int^1_{0} dt\, t^{b-1} (1-t)^{c-b-1} (1-zt)^{-a}
\end{aligned}
$$

>[!abstract] Rappresentazione di Gauss
>
>$$
>		F(a,b,c,z)=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)}\int^1_{0} dt\, t^{b-1} (1-t)^{c-b-1} (1-zt)^{-a}
>$$

**Osservazioni varie**:
Per fare questa catena di ragionamenti è necessario che la funzione Beta di Eulero da noi utilizzata esista, cioè:
$$
\mathrm{Re}c>\mathrm{Re}b>0
$$
Quasi sempre posso manipolare la mia $F$ fino ad arrivare ad una situazione che posso riscrivere in forma integrale.

Questa rappresentazione non è più ristretta a $\mathrm{Re}z<1$ ma potrei comunque avere degli $z$ problematici, in particolare quando $1-zt=0\implies z=\frac{1}{t}$. Questo può succedere per ogni punto $z\in[1,\infty]$.
Questo ci fa pensare che l'ipergeometrica abbia un taglio tra $z=1$ e $z=\infty$.
Ci aspettiamo un problema in $z=1$ già dalla rappresentazione in serie.
Talvolta questa condizione è riscritta come $|\text{arg}(1-z)|<\pi$.

### Trasformazioni lineari di funzioni ipergeometriche

Per far mandare equazioni ipergeometriche in equazioni ipergeometriche (ovvero simboli di Riemann in simboli di Riemann), non basta una qualunque trasformazione di SL(2C). Infatti, non mi basta scambiare $0$ e $\infty$ trascurando il comportamento di altri punti, ma devo sempre mantenere anche $1$ come punto Fuchsiano.
Costruiamo tutte le trasformazioni di questo tipo partendo proprio da SL(2C).
$$
	w=\frac{az+b}{cz+d}
$$
$$
	\begin{cases}
	w=z & 0\to{0} & 1\to 1 & \infty\to \infty \\
	w=1-z & 0\to 1 & 1\to 0 & \infty\to \infty \\
	w=\frac{1}{z} & 0\to \infty & 1\to 1 & \infty\to 0 \\
	w=\frac{z}{z-1} & 0\to 0 & 1\to \infty & \infty\to 1 \\
	w=\frac{1}{1-z} & 0\to 1 & 1\to \infty & \infty \to 0 \\
	w=\frac{z-1}{z} & 0 \to \infty & 1\to0 & \infty\to 1 
	\end{cases}
$$
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & z \\
	1-c & c-a-b & b
 	\end{Bmatrix} =(1-z)^{c-a-b}P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & a+b+c & c-b & z \\
	1-c & 0 & c-a
	\end{Bmatrix}
$$
E ho trovato una nuova soluzione della prima equazione, che posso riscrivere come:
$$
	v(z)=(1-z)^{c-a-b} F(c-b,c-a,c,z)
$$
Questa nuova soluzione dev'essere riscrivibile sottoforma di integrale generale:
$$
	v(z)=k_{1}F(a,b,c,z)+k_{2}z^{1-c}F(a+1-c,b+1-c,2-c,z)
$$
Ora, si vede dalla forma di $v(z)$ che questa è regolare in $z=0$.
$$
	v(z)=1+O(z)
$$
e questo è possibile solo nel caso in cui $k_{2}=0$ altrimenti avrei un comportamento singolare in $z=0$.
Dunque l'espressione di $v$ è proporzionale a $F(a,b,c,z)$ e $v(z)\underset{z\to{0}}{\sim}k_{1}=0$ e ho trovato un altro modo di scrivere la stessa funzione ipergeometrica.
$$
	v(z)=(1-z)^{c-a-b} F(b-c,a-c,c,z)=F(a,b,c,z)
$$
Questa prende il nome di AUTOTRASFORMAZIONE della $F$.

Proviamo ora ad applicare la quarta trasformazione, lasciando $0$ invariato:
$$
	P\{ * \}=P\begin{Bmatrix}
	0 & \infty & 1 \\
	0 & 0 & a & \frac{z}{z-1} \\
	1-c & c-a-b & b
	\end{Bmatrix}= \left( 1-\frac{z}{z-1} \right)^a P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & \frac{z}{z-1} \\
	1-c & b-a & c-b
	\end{Bmatrix}
$$
$1-\frac{z}{z-1}=\frac{z-1-z}{z-1}=\frac{1}{1-z}$.
Dunque:
$$
	= (1-z)^{-a}P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a  & \frac{z}{z-1}\\
	1-c & b-a & c-b
	\end{Bmatrix}
$$
E posso ragionare in modo analogo a prima:
$$
	v_{a}(z)=(1-z)^{-a}F\left( a,c-b,c, \frac{z}{z-1} \right)
$$
Questa è sviluppabile come serie di Taylor in $z$, pertanto è regolare in $0$ e nuovamente $k_{2}=0$ e $v_{a}(z)\propto F(a,b,c,z)$ e nuovamente ho:
$$
	v_{a}(z)=(1-z)^{-a}F\left( a,c-b,c, \frac{z}{z-1} \right)=F(a,b,c,z)
$$
A differenza di quella di prima, questa ci dà dei vantaggi sul fronte della continuazione analitica.
Converge infatti per $|\frac{z}{z-1}|<1\implies |z-1|^2>|z|^2$, cioè:
$$
	(x^2-1)^2+y^2>x^2+y^2\implies-2x+1>0\implies x< \frac{1}{2}
$$
Converge in un intero semipiano!

In modo analogo posso ottenere $v_{b}$ scambiando $a$ e $b$.

Possiamo anche trovare questa rappresentazione a partire dalla rappresentazione integrale.
$$
	F(a,b,c,z)=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)}\int^1_{0} dt\, t^{b-1} (1-t)^{c-b-1} (1-zt)^{-a}
$$
Faccio il cambio di variabile $1-t=s$.
$$
	F(a,b,c,z)=(\dots)\int^1_{0}ds\, (1-s)^{b-1}s^{c-b-1}(1-z+sz)^{-a}=()(1-z)^{-a}\int^1_{0} ds (1-s)^{b-1}s^{c-b-1}\left( 1-\frac{z}{z-1}s \right)^{-a}
$$
Chiamiamo $\frac{z}{z-1}=w$, $c-b=b'$:
$$
	F(a,b,c,z)=\frac{\Gamma(c)}{\Gamma(c-b')\Gamma(b')}(1-z)^{-a}\int^1_{0}ds\,(1-s)^{c-b'-1} s^{b'-1} (1-ws)^{-a}=(1-z)^{-a}F(a,b',c,w)=v_{a}(z)
$$


INSERISCI NELLA PARTE INERENTE LA RAPPRESENTAZIONE INTEGRALE.

Partendo dalla relazione integrale è molto facile valutare il comportamento di F in $1$.
$$
		\lim_{ z \to 1^{-} } F(a,b,c,z)=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)}\int^1_{0} dt\, t^{b-1} (1-t)^{c-b-1-a}=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)}B(b,c-b-a)=\frac{\Gamma(c)\Gamma(c-b-a)}{\Gamma(c-a)\Gamma(c-b)}
$$



