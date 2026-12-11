
SOLO PASSAGGI CONCETTUALI, l'algebra è su moodle

Riprendiamo la funzione associata di Legendre.

COPIATO E INCOLLATO DALLA LEZIONE PRIMA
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
 0 & -\mu & -\nu	\end{Bmatrix}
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

FINE COPIA INCOLLA


Possiamo arrivare ad un modo equivalente di scrivere $P^{\mu}_{\nu}$:
$$
	P^{\mu}_{\nu}= \frac{2^\mu}{\Gamma(1-\mu)} (1-z^2)^{-\mu/2} F\left( 1+\nu-\mu, -\mu-\nu, 1-\mu, \frac{1-z}{2} \right)
$$
Questa si ottiene tramite un'autotrasformazione.
Ulteriormente dal simbolo di Riemann si vede facilmente che:
$$
	P_{\nu}^\mu(z)=P^{\mu}_{-\nu-1}(z)
$$
Se prendo $\mu=m\in \mathbb{Z}$ troviamo che $P^m_{\nu}\propto P^{-m}_{\nu}$.
FAI A CASA

RIVEDI TUTTO IN RELAZIONE ALLE AUTOFUNZIONI DI L^2

### Ipergeometrica Confluente

Partiamo da un'equazione ipergeometrica:
$$
	w(1-w) \frac{du^2}{dw^2}+[c-(a+b+1)w] \frac{du}{dw}-abu=0
$$
Facciamo il seguente cambio di variabile:
$$
	w=\frac{z}{\hat{b}}
$$
$$
	\implies w=0  \leftrightarrow  z=0 \;\text{ e }\; w=1\leftrightarrow z=\hat{b}
$$
$$
	\frac{du}{dw}=\frac{du}{dz}\hat{b}, \quad \frac{d^2u}{dw^2}=\hat{b}^2 \frac{d^2u}{dz^2}
$$
e ottengo:
$$
	z(\hat{b}-z)u''+[c \hat{b}-(a+b+1)z]u'-abu=0
$$
abbiamo:
$$
	P(z)= \frac{a+b+1}{z(z-\hat{b})}-\frac{c\hat{b}}{z(z-\hat{b})},\quad Q(z)=\frac{ab}{z(z-\hat{b})}
$$
Cosa succede se prendo il punto $\hat{b}$ e lo porto all'$\infty$?
Se tengo gli altri parametri fissi e porto semplicemente $\hat{b}$ all'$\infty$ trovo un'equazione banale:
$$
	P(z)=\frac{c}{z},\quad Q(z)=0
$$
L'equazione è semplicemente:
$$
	zu''+cu'=0\implies u=k_{1}+k_{2}z^{1-c}
$$
La situazione è più interessante se pongo $\hat{b}=b$ e poi mando $b\to \infty$, cioè mando all'infinito anche uno dei 2 parametri (avessi scelto $a$ sarebbe stato uguale).
$$
	P(z)=\frac{c}{z}-1,\quad Q(z)=-\frac{a}{z}
$$
Questa corrisponde alla seguente equazione del secondo ordine.

>[!abstract] Equazione ipergeometrica confluente
>
>$$
>	zu''+(c-z)u'-au=0
>$$

Questa equazione ha solo più due singolarità, $0$ e $\infty$. La singolarità a $1$ è stata fatta confluire all'infinito.
Vediamo che la singolarità in  $0$ resta fuchsiana ma quella in $\infty$ no, quest'ultima è invece IRREGOLARE.
Col teorema di Fuchs posso comunque risolvere l'equazione in un intorno di $0$.
$$
	p_{0}=c,\quad q_{0}=0\implies \rho^2+(c-1)\rho=0
$$
Dunque: $\alpha=0$ e $\beta=1-c$. Che sono gli stessi parametri dell'ipergeometrica di partenza.
Potremmo cercare la soluzione per serie, ma è più semplice andare ad agire in modo analogo a quanto fatto sull'equazione direttamente sulla soluzione dell'ipergeometrica. Ricordandoci di aver imposto $\hat{b}=b$ prima di mandarli all'infinito:
$$
	P\begin{Bmatrix}
	0 & \hat{b} & \infty \\
	0 & 0 & a & z \\
	1-c & c-a-\hat{b} & \hat{b}
	\end{Bmatrix}=P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & w \\
	1-c & c-a-b & b
	\end{Bmatrix}
$$
E conosciamo le soluzioni della seconda equazione.
$$
	u_{1}=F(a,b,c,w)=F\left( a,b,c, \frac{z}{b} \right)
$$
$$
	u_{2}=w^{1-c}F(a-c+1,b-c+1,2-c,w)\propto z^{1-c}F\left( a+1-c,b+1-c,2-c, \frac{z}{b} \right)
$$
Posso trovare la soluzione alla confluente studiando il limite di queste due per $b\to \infty$.
$$
	\begin{aligned}
	\lim_{ b \to \infty } u_{1}&=\lim_{ b \to \infty } \sum^\infty_{k=0} \frac{(a)_{k} \cancel{(b)_{k}}}{k!\, (c)_{k}} \frac{z^k}{\cancel{b^k}}=\sum^\infty_{k=0} \frac{(a)_{k}}{k!\, (c)_{k}}z^k
	\end{aligned}
$$
e troviamo:
$$
	\Phi(a,c,z)\equiv \sum^\infty_{k=0} \frac{(a)_{k}}{k!\, (c)_{k}}z^k
$$
funzione Ipergeometrica Confluente di Prima Specie.
Allo stesso modo troviamo $u_{2}$:
$$
	u_{2}\to z^{1-c}\Phi(a+1-c,2-c,z)
$$
Le due sono tra loro indipendenti per $c\not\in \mathbb{Z}$, per motivi già ampiamente discussi.

Dunque:
$$
	u(z)=k_{1}\Phi(a,c,z)+k_{2}z^{1-c}\Phi(a+1-c,2-c,z)
$$
Questa è la rappresentazione dall'ipergeometrica confluente per serie, ma possiamo trovarne anche una rappresentazione integrale.
Potremmo partiere dalla rappresentazione integrale dell'ipergeometrica standard ma è più facile ripartire da 0. (Per casa fai l'altro caso e ricorda la rappresentazione integrale del numero di nepero).
$$
	\frac{(a)_{k}}{(c)_{k}}=\frac{1}{\Gamma(a)}\frac{\Gamma(a+k)}{\Gamma(c+k)}=\frac{\Gamma(c)}{\Gamma(a)}B(a+k,c-a) \frac{1}{\Gamma(c-a)}
$$
Sfruttando la rappresentazione integrale:
$$
	\dots= \frac{\Gamma(c)}{\Gamma(a)\Gamma(c-a)}\int^1_{0} dt\, t^{a+k-1}(1-t)^{c-a-1}
$$
Nel caso in cui $\mathrm{Re}(c)>\mathrm{Re}(a)>0$.
Dunque:
$$
	\begin{aligned}
	\Phi(a,c,z)&=\sum^\infty_{k=0} \frac{z^k}{k!}  \frac{\Gamma(c)}{\Gamma(a)\Gamma(c-a)}\int^1_{0} dt\, t^{a+k-1}(1-t)^{c-a-1}\\
	&=\frac{\Gamma(c)}{\Gamma(a)\Gamma(c-a)}\int^1_{0} dt \, t^{a-1}(1-t)^{c-a-1}\sum^\infty_{k=1} \frac{1}{k!} (zt)^k=\\
	&=\frac{\Gamma(c)}{\Gamma(a)\Gamma(c-a)} \int^1_{0}dt\, t^{a-1}(1-t)^{c-a-1} e^{ tz }
	\end{aligned}
$$
Questa è comoda perchè converge ovunque. Questo non ci stupisce, infatti sappiamo che la 
funzione dev'essere regolare in $0$ e converge fino all'$\infty$, non ho nessun taglio.

Molte proprietà della confluente derivano dalle proprietà dell'ipergeometrica normale. In particolare, anche questa ha una relazione di autotrasformazione.

Iniziamo cercando un modo alternativo per scrivere la soluzione.
$$
	u(z)=e^{ z }\hat{\phi}(z)
$$
$$
	u'(z)=e^{ z }(\hat{\phi}+\hat{\phi}'),\quad u''(z)=e^{ z }(\hat{\phi}+2\hat{\phi}'+\hat{\phi}'')
$$
Sostituiamo nell'equazione ipergeometrica:
$$
	z(\hat{\phi}''+2\hat{\phi}'+\hat{\phi})+(c-z)(\hat{\phi}'+\hat{\phi})-a\hat{\phi}=0
$$
E otteniamo:
$$
	z\hat{\phi}''+(c+z)\hat{\phi}'+(c-a)\hat{\phi}=0
$$
Questa è soddisfatta da un'ipergeometrica confluente nella variabile $-z$.
$$
	-zu''-(c+z)u'-au=0\implies zu''+(c+z)u'+au=0
$$
La soluzione sarà:
$$
	\hat{\phi}(z)=\Phi(c-a,c,-z)
$$
Riconducendoci al punto di partenza abbiamo:
$$
	u_{3}(z)=e^{ z }\Phi(c-a,c,-z)
$$
Ho trovato un'altra soluzione all'equazione ipergeometrica confluente di parametri $c$ e $a$.
Questa è linearmente indipendente dalle altre 2? No, troviamo infatti che:
$$
	u_{3}(z)\propto \Phi(a,c),\quad u_{3}(0)=1=\Phi(a,c,0)
$$
Dunque:
$$
	\Phi(a,c,z)=e^{ z }\Phi(c-a,c,-z)
$$
Abbiamo trovato una relazione di AUTOTRASFORMAZIONE

RIVEDI IL MOTIVO PER CUI SONO PROPORIONALI LE 2.

Analogamente al caso dell'ipergeometrica si trova anche che:
$$
	\frac{d}{dz} \Phi(a,c,z)=\Phi(a+1,c+1,z)\implies \frac{d^n}{dz^n}\Phi(a,c,z)=\frac{(a)_{n}}{(c)_{n}}\Phi(a+n,c+n,z)
$$
Si trovano allo stesso modpo anche relazioni per ipergepmetriche contigue, come fatto per le ipergeometriche.

Anche le funzioni ipergeometriche confluenti possono restituire funzioni banali in casi semplici:
$$
	\Phi(a,a,z)=\sum^\infty_{k=0} \frac{z^k}{k!}=e^{ z }
$$
$$
	\Phi(1,2,z)=\sum^\infty_{k=0} \frac{1}{\cancel{k!}}\, \frac{\cancel{(1)_{k}}}{(2)_{k}}z^k= \frac{1}{z}\sum^\infty_{k=0} \frac{z^{k+1}}{(k+1)!}=\frac{1}{z}\sum^\infty_{l=1} \frac{z^l}{l!}=\frac{e^{ z }-1}{z}
$$
$$
	\Phi(-n,c,z)=\sum^\infty_{k=0} \frac{(-n)_{k}}{(c)_{k}k!}z^k=\sum^n_{k=0} \frac{(-n)_{k}}{(c)_{k}k!}z^k
$$
Cioè mi da dei polinomi (l'ipergeometrica standard mi da i polinomi di Legendre). Che polinomi sono? Si tratta dei polinomi di Laguerre, che sono quelli normalizzati sull'intervallo $[0,\infty)$.
Sostituendo questi parametri nell'equazione troviamo proprio l'equazione di Laguerre.
$$
	z\phi''+(c-z)\phi'+n\phi=0
$$
L'equazione associata è invece:
$$
	zu''+(\alpha+1-z)u'+\lambda u=0
$$
Questo è proprio quello che troviamo nell'oscillatore armonico partendo dall'equazione radiale:
$$
	\psi^\alpha_{n}=x^{\alpha/2} e^{ -x/2 } L_{n}^{\alpha}(x)
$$
$$
	L_{n}^{\alpha}(x)=\binom{n+\alpha}{n} \Phi(-n,\alpha+1,z)
$$
Il tipo di polinomio generato si vede facilemente dall'intervallo di convergenza della serie.
(raggio 1 per l'ipergeometriche e infinito per le confluenti).



Torniamo al nostro solito problema.
Cosa succede se $c$ è un intero? Per farlo ho bisogno di un modo diverso di scrivere la soluzione dell'equazione. Posso farlo cercando una nuova soluzione risolvendo l'equazione tramite trasformate di Laplace.
$$
	zu''+(c-z)u'-au=0
$$
$$
	u(z)=\int_{\gamma} dt\, e^{ -zt }U(t)
$$
$$
	u'(z)=\int_{\gamma}dt\, (-t)e^{ -zt }U(t)
$$
$$
	u''(z)=\int_{\gamma}dt\, t^2 e^{ -zt }U(t)
$$
Queste derivate sono valide nel limite in cui il cammino di integrazione non dipenda da $z$.
L'equazione diventa:
$$
	\int_{\gamma}dt\, e^{ -zt }[zt^2-t(c-z)-a]U(t)=0
$$
Normalmente risolviamo equazioni in questo modo quando al secondo membro abbiamo una funzione non nulla trasformabile con Laplace.
In questo caso posso separare l'integrale e svolgerlo per parti.
$$
	-\int_{\gamma}dt\,e^{ -zt } (tc+a)U(t)+\int_{\gamma}dt\, ze^{ -zt }(t^2+t)U(t)=0
$$
Lavoriamo sul secondo integrale.
$$
	\dots=\int_{\gamma}dt\, \left[ -\frac{d}{dt}(e^{ -zt }) \right](t^2+t)U(t)=-e^{ -zt }(t^2+t)U(t)|_{\partial\gamma}+\int_{\gamma}dt\, e^{ zt } \frac{d}{dt}[t(t+1)U(t)]
$$
Supponiamo che:
$$
-e^{ -zt }(t^2+t)U(t)|_{\partial\gamma}=0
$$
E l'integrale iniziale diventa:
$$
	\int_{\gamma}dt\, e^{ -zt }[(2t+1)U(t)+t(t+1)U'(t)]=\int_{\gamma}dt\, e^{ -zt }(tc+a)U(t)
$$
Accorpando alcuni termini:
$$
	\int_{\gamma}dt\,e^{ -tz }[(-ct-a+2t+1)U(t)+t(t+1)U'(t)]=0
$$
Finchè i coefficienti sono costanti questo è comodo, con coefficienti dipendenti da $z$ ottengo un'equazione differenziale tanto complessa quanto quella di partenza, se non di più. In questo caso abbiamo:
$$
	\frac{dU}{dt}=U(t) \frac{t(c-2)+(a-1)}{t(t+1)}
$$
Che sappiamo risolvere per separazione delle variabili.
$$
	\frac{dU}{U}= \frac{t(c-2)+(a-1)}{t(t+1)}dt=\left( \frac{c-2}{t+1}+\frac{a-1}{t}-\frac{a-1}{t+1} \right)dt=\left( \frac{c-a-1}{t+1}+\frac{a-1}{t} \right)dt
$$
Cioè:
$$
	\log \frac{U}{U_{0}}=(c-a-1)\log(t+1)+(a-1)\log(t)=\log(t+1)^{c-a-1}+\log t^{a-1}
$$
Che significa:
$$
	U(t)=k(t+1)^{c-a-1}t^{a-1}
$$
Ma questo lo abbiamo trovato ipotizzando che:
$$
	-e^{ -zt }(t^2+t)U(t)|_{\partial\gamma}=0
$$
Dobbiamo verificare che la nostra soluzione sia compatibile con questo.
$$
	e^{ -zt }t^a(t+1)^{c-a}|_{\partial \gamma}=0
$$
Se $\mathrm{Re}c>\mathrm{Re}a>0$ posso scegliere dei cammini per i quali si avvera questa condizione.
1. $\gamma=[-1,0]$
2. $\gamma=[0,\infty]$
3. $\gamma=[-1,\infty]=\gamma_{1}+\gamma_{2}$
Cosa otteniamo scegliendo ad esempio $\gamma_{1}$?
$$
	u(z)=\int_{-1}^0 dt\, e^{ -zt }t^{a-1}(1+t)^{c-a-1}
$$
Cambiando variabile $t\to-t$ ottengo proprio $u(z)\propto\Phi(a,c,z)$.

Se invece uso $\gamma_{2}$?
$$
	u_{2}(z)=\int^\infty_{0} dt\, e^{ -zt }t^{a-1}(1+t)^{c-a-1}\propto\Psi(a,c,z)
$$
Questa è diversa da tutte quelle che abbiamo già trovato, e prende il nome di ipergeometrica confluente di seconda specie.
Partiamo dal caso $c$ non intero possiamo scrivere:
$$
	\Psi(a,c,z)=A\Phi(a,c,z)+Bz^{1-c}\Phi(a+1-c,2-c,z)
$$
Studiando il caso $z\to{0}$, $\mathrm{Re}(1-c)>0$.
$$
	A\Phi(a,c,0)=A
$$
$$
	Bz^{1-c}\Phi(\dots)=0
$$
$$
	\Psi(a,c,0)=\int^\infty_{0} dt\, t^{a-1}(1+t)^{c-a-1}
$$
Facciamo il cambio di variabile $t=\frac{w}{1-w}$, troviamo:
$$
	\dots=\int^1_{0} dw\, w^{a-1}(1-w)^{-c}=B(a,-c+1)
$$
E troviamo:
$$
	A=\frac{\Gamma(a)\Gamma(1-c)}{\Gamma(a+1-c)}
$$
PROVA A FINIRE A CASA CON APPUNTI