
Esercizio da finire (vedilo anche sul rossetti e unisci a lezione del 12-11):
$$
	I(z)=\int_{\gamma} e^{ zt-t^3/3 }
$$
con $z\in \mathbb{R},\; z\to \infty$.
Abbiamo visto che:
$$
	I(z)\underset{z\to \infty}{\sim} i \sqrt{ \pi } z^{-1/4} e^{ -(2/3) z^{3/2} }
$$
Se voglio studiare lo sviluppo per $z\to-\infty$?
Facciamo il seguente cambio di variabile: $-z=\hat{z}\implies \hat{z}\to + \infty$
A questo punto procedo in modo analogo al caso precedente: $t=\sqrt{ \hat{z} }w$.
$$
	I(\hat{z})= \int_{\gamma} dt\, e^{ -\hat{z} t- t^3/3 }=\sqrt{ \hat{z} }\int_{\gamma}dw \, e^{ \hat{z}^{3/2}(-w-\frac{1}{3} w^3) }
$$
Ho $f(w)=-w-\frac{1}{3} w^3$ e $f'(w)=-1-w^2=0\implies w=\pm i =e^{ \pm i \frac{\pi}{2} }$.
I punti stazionari sono cambiati rispetto al caso $z\to \infty$.
$$
	f(i)=-i+\frac{i}{3}=-\frac{2}{3}i \qquad f(-i)=\frac{2}{3}i
$$
Entrambi i punti hanno parte reale nulla, dunque sono massimi equivalenti.
Calcoliamo le derivate seconde.
$$
	f''(w)=-2w\implies \frac{1}{2} f''(i)=- i\to \alpha= \frac{3}{2}\pi\to \varphi= \frac{\pi}{2}-\frac{\alpha}{2}+k\pi = \begin{cases}
	-\frac{\pi}{4} \\
	\frac{3}{4}\pi
	\end{cases}
$$
Nel caso $w=i$ troviamo $\alpha=\frac{\pi}{2}$ e $\varphi=\begin{cases} \frac{\pi}{4} \\  \frac{5}{4}\pi\end{cases}$
Da un punto di vista locale, esiste un cammino compatibile per entrambi i punti.
Posso trovare ulteriori vincoli? Proviamo a ragionare globalemente, fattorizzando esplicitando parte immaginaria e reale.
$$
	\mathrm{Re}f(w)=0 \iff-x-\frac{1}{3}(x^3-3xy^2)=0
$$
Questo è soddisfatto solo per:
$$
	\{ x=0 \}\cup \left\{  \frac{1}{3} x^2-y^2 =-1  \right\}
$$
Ragionando globalmente (FAI I DISEGNI) ci accorgiamo che l'unica curva buona è quella che passa per entrambe le selle.
![[Pasted image 20261126091706.png|513]]

Sviluppiamo attorno a entrambi i punti e sommiamo i contributi (Fai tutti i conti espliciti a casa).
Attorno a $-i$:
$$
	w+i=e^{ i\pi/4 }\rho\to f(w)=\frac{2}{3}i+i(-i)\rho^2=\frac{2}{3}i-\rho^2\to \sqrt{ \hat{z} }\int^\infty_{-\infty} e^{ i\pi/4 }d\rho\, e^{ \hat{z}^{3/2}(\frac{2}{3} i-\rho^2) } = \sqrt{ \pi }e^{ i\pi/4 } e^{ i \frac{2}{3}\hat{z}^{3/2} }\hat{z}^{-1/4}
$$
Attorno a $i$:
$$
	w-i=e^{ i 3\pi/4 }\to f(w)=-\frac{2}{3}i - \rho^2\to -\sqrt{ \pi }e^{ -i\pi/4 } e^{ -i\frac{2}{3}\hat{z}^{3/2} }\hat{z}^{-1/4}
$$
Unendo i 2 contributi otteniamo:
$$
	I(\hat{z})\sim 2i\sqrt{ \pi }\hat{z}^{-1/4} \sin\left( \frac{2}{3}\hat{z}^{3/2}+\frac{\pi}{4} \right)
$$
Tornando a $z$ abbiamo:
$$
	I(z)\sim 2i \sqrt{ \pi } |z|^{-1/4} \sin\left( \frac{2}{3} |z|^{3/2}+\frac{\pi}{4} \right)
$$

### Back to the Ipergeometrica

Riprendendo il discorso generale, consideriamo un'equazione 
$$
	u''+P(z)u'+Q(z)=0
$$
Con 2 punti fuchsiani generici $\xi_{1}$ e $\xi_{2}$.
Allora sappiamo descrivere la forma di $P(z)$ e $Q(z)$:
$$
	\begin{cases}
	P(z)=\frac{A_{1}}{z-\xi_{1}}+\frac{A_{2}}{z-\xi_{2}} \\
	Q(z)=\frac{B}{(z-\xi_{1})^2(z-\xi_{2})^2}
	\end{cases}
$$
Da qui possiamo facilmente inferire la forma delle equazioni indiciali.
In $\xi_{1}$ troviamo:
$$
	p_{0}=A_{1}\qquad q_{0}= \frac{B}{(\xi_{1}-\xi_{2})^2}
$$
e l'equazione indiciale è:
$$
	\rho^2+(A_{1}-1)\rho + \frac{B}{(\xi_{1}-\xi_{2})^2}=0
$$
Da qui otteniamo $\alpha, \beta$ tali che:
$$
	\begin{cases}
	\alpha \beta = \frac{B}{(\xi_{1}-\xi_{2})^2} \\
	\alpha+\beta =1-A_{1}
	\end{cases}
$$
Analogamente in $\xi_{2}$ troviamo $-\alpha,-\beta$.
Scriviamo il simbolo di Riemann di quest'equazione.
$$
	P\begin{Bmatrix}
	\xi_{1} & \xi_{2} \\
	\alpha  & -\alpha & z \\
	\beta & -\beta
	\end{Bmatrix}
$$
Operiamo su questo simbolo le operazioni discusse l'ultima volta.
In particolare iniziamo applicando una trasformazione di moebius:
$$
	w=\frac{z-\xi_{1}}{z-\xi_{2}}
$$
E otteniamo:
$$
	P\begin{Bmatrix}
	0 & \infty \\
	\alpha & -\alpha & w \\
	\beta & -\beta
	\end{Bmatrix}=w^\alpha\; P\begin{Bmatrix}
	0 & \infty \\
	0 & 0  & w\\
	\beta-\alpha & \alpha-\beta
	\end{Bmatrix}
$$
Così facendo ci siamo ricondotti ad un'equazione del tipo:
$$
	u''+\frac{A}{w}u'+\frac{B}{w^2}u=0
$$
che abbiamo già risolto.
$$
	\hat{u}(w)=k_{1}+k_{2}w^{\beta-\alpha}\to u(w)=w^\alpha \hat{u}(w)=k_{1}w^\alpha+k_{2}w^\beta
$$
RICOPIA DA MOODLE

Passiamo al caso a 3 punti Fuchsiani.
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
Ulteriormente possiamo scrivere:
$$
	\dots=w^{\alpha_{1}}(1-w)^{\alpha_{2}}P \begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & \alpha_{3}+\alpha_{1}+\alpha_{2} & w \\
	\beta_{1}-\alpha_{1} & \beta_{2}-\alpha_{2} & \beta_{3}+\alpha_{1}+\alpha_{2}
	\end{Bmatrix}
$$
Possiamo dunque ricondurci sempre alla risoluzione di una tipologia ben precisa di equazioni differenziali, l'equazione IPERGEOMETRICA.

### Equazione ipergeometrica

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
La **soluzione intorno a 0** di quest'equazione prende il nome di **funzione ipergeometrica**.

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



