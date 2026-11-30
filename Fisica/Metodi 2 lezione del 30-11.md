
$$
		F(a,b,c,z)=\sum^\infty_{k=0} \frac{1}{k!} \frac{(a)_{k}(b)_{k}}{(c)_{k}}z^k=\frac{\Gamma(c)}{\Gamma(a)\Gamma(b)} \sum^\infty_{k=0} \frac{1}{k!} \frac{\Gamma(a+k)\Gamma(b+k)}{\Gamma(c+k)}z^k
$$
Definiamo una nuova funzione:
$$
	\bar{F}(a,b,c,z)=\frac{1}{\Gamma(c)}\Gamma(a,b,c,z)
$$
Per $c$ intero negativo questa non esiste.
Si tratta ancora di una soluzione dell'ipergeometrica? NO. Studiamo il caso $c=-N$.
$$
	\bar{F}(a,b,-N,z)=\frac{1}{\Gamma(a)\Gamma(b)}\sum^\infty_{k=0} \frac{\Gamma(a+k)\Gamma b+k}{k! \,\Gamma(-N+k)}z^k=\frac{1}{\Gamma(a)\Gamma(b)}\sum^\infty_{k=N+1} \frac{\Gamma(a+k)\Gamma b+k}{k! \,\Gamma(-N+k)}z^k
$$
Cambiamo indice. Sia $k=l+N+1\implies l=k-N-1$.
$$
	\bar{F}(a,b,-N,z)=\frac{1}{\Gamma(a)\Gamma(b)}\sum^\infty_{l=0} \frac{\Gamma(a+N+1+l)\Gamma(b+N+l+1)}{\Gamma(l+1)(l+N+1)!}z^{N+1+l}
$$
Osservo che $\Gamma(l+1)=l!$ e $(l+1+N)! = \Gamma(N+2+l)$.
In questo modo posso riscrivere la nuova funzione come:
$$
	\bar{F}=\frac{\Gamma(a+N+1)\Gamma(b+N+1)}{\Gamma(a)\Gamma(b)\Gamma(N+2)} \frac{\Gamma(N+2)}{\Gamma(a+N+1)\Gamma(b+N+1)} z^{N+1} \sum^\infty_{l=0} \frac{\Gamma(a+N+1+l)\Gamma(b+N+1+l)}{l! \,\Gamma(N+2+L)}z^l
$$
Dunque:
$$
	\frac{F(a,b,-N,z)}{F(-N)}=\frac{\Gamma(a+N+1)\Gamma(b+N+1)}{\Gamma(a)\Gamma(b)(N+1)!}F(a+N+1,b+N+1,N+2,z)\;z^{N+1}
$$

### Proprietà della funzione ipergeometrica

- Se $a$ o $b$ sono interi negativi l'ipergeometrica ri riconduce ad un polinomio.
Ricordiamo infatti che:
$$
	(a)_{n}=a(a+1)\dots(a+n-1)\implies(-N)_{{N+1}}=-N(-N+1)\dots(-N+N)=0
$$
Dunque (ricordando che $(1)_{n}=n!$):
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
	F(a,b,c,z)=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)}\int^1_{0} dt\, t^{b-1} (1-t)^{c-b-1} \sum^\infty_{n=0} \binom{-a}{n} (-zt)^n=\frac{\Gamma(c)}{\Gamma(b)\Gamma(c-b)}\int^1_{0} dt\, t^{b-1} (1-t)^{c-b-1} (1-zt)^{-a}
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

