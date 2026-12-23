
**Essenziale:** [[Stati stazionari in potenziali centrali]]

Iniziamo scrivendo il potenziale in gioco:
$$
	v(r)=-\frac{Ze^2}{r}
$$
$Z$ è il numero di protoni (stiamo lavorando con unità di misura gaussiane, tali che $4\pi\varepsilon_{0}=1$)
Dunque l'hamiltoniana sarà:
$$
	H=-\frac{\hbar^2}{2\mu}\Delta -\frac{Ze^2}{r}
$$
L'equazione radiale ridotta diventa:
$$
	\frac{d^2\chi}{dr^2}+\left[ \frac{2\mu}{\hbar^2}\left( E+\frac{Ze^2}{r} \right)-\frac{l(l+1)}{r^2} \right]\chi(r)=0
$$
Come abbiamo fatto per l'oscillatore armonico, devo rendere l'equazione adimensionale.
Definisco una variabile $\rho\equiv \alpha r$ con $[\alpha]=L^{-1}$.
Come costruisco $\alpha$?
$$
	\alpha\equiv 2 \frac{\sqrt{ -2\mu E }}{\hbar}
$$
(Sto studiando gli stati legati, dunque l'energia è negativa).
I fattori 2 sono inseriti per comodità a posteriori.
$$
	\left[ \frac{\mu E}{\hbar^2} \right] = \frac{ME}{(E\cdot T)^2}=\frac{ME}{T^2}=\frac{1}{L^2}
$$
Sostituiamo nell'equazione.
$$
	\alpha^2 \frac{d^2\chi}{d\rho^2}+\left[ -\frac{\alpha^2}{4}+\frac{2\mu Ze^2}{\hbar^2} \frac{\alpha}{\rho}-\alpha^2 \frac{l(l+1)}{\rho^2} \right]\chi(\rho)=0
$$
divido per $\alpha^2$:
$$
	\frac{d^2\chi}{d\rho^2}-\left[ \frac{1}{4}+\frac{\lambda}{\rho}+\frac{l(l+1)}{\rho^2} \right]\chi(\rho)=0
$$
**OSS:** $\lambda$ dev'essere un numero puro.
$$
	\lambda\equiv \frac{2\mu Ze^2}{\hbar^2} \frac{1}{\alpha} = \frac{Ze^2}{\hbar}\sqrt{ -\frac{\mu}{2E} }
$$
$$
	[\lambda]=\frac{EL}{ET}\sqrt{ \frac{M}{E} }=\frac{L}{T} \frac{T}{M}=1
$$
**OSS:** $\lambda$ nasconde tutto il contenuto fisico riguardante l'atomo di idrogeno, dunque lo spettro dell'atomo dovrà dipendere da $\lambda$.
#### Comportamento asintotico

Studiamo ora il comportamento asintotico di questa equazione per poi spostarci allo studio di una soluzione di natura più generale.
##### 1. $r\to \infty$

Il comportamento all'infinito lo trovo prendendo il termine dominante.
$$
	\frac{d^2\chi_{AS}}{d\rho^2}-\frac{1}{4}\chi_{AS}(\rho)=0 \implies \chi_{AS}(\rho)\propto e^{ \pm \rho/2 }\to \chi_{AS}(\rho)\sim e^{ -\rho/2 }
$$
Dunque:
$$
	\chi(\rho)\equiv e^{ -\rho/2 }Q(\rho)
$$
Ovviamente escludiamo le $Q(\rho)$ che mi vanno a invertire l'andamento all'infinito.
Risolviamo alla shhrodinger e non alla Heisenberg perchè più semplice.
$$
	\chi'(r)=\left( -\frac{Q(\rho)}{2}+Q'(\rho) \right)e^{ -\rho/2 }
$$
$$
	\chi''(\rho)=\left( \frac{Q(\rho)}{4}-Q'(\rho)+Q''(\rho) \right)e^{ -\rho/2 }
$$
Sostituendo nell'equazione otteniamo:
$$
	Q''(\rho)-Q'(\rho)+\left( \frac{\lambda}{\rho}-\frac{l(l+1)}{\rho^2} \right)Q(\rho)=0
$$
**NB:** $Q(\rho)=Ce^{ \rho }$ è soluzione per $\rho\to \infty$ e dovrò buttarla via, allora $Q(\rho)$ dovrà essere un polinomio.

##### 2. $r\to{0}$

$\rho=0$ è un possibile punto singolare per la soluzione.
Non solo, si tratta di una singolarità fuchsiana!
In particolare troviamo:
$$
	\begin{cases}
	p_{0}=0 \\
	q_{0}=-l(l+1)
	\end{cases}
$$
I comportamenti asintotici di $Q(\rho)$ per $\rho\to 0$ sono determinati dall'equazione indiciale.
$$
	x^2+(p_{0}-1)x+q_{0}=x^2-x-l(l+1)=0\implies x=\begin{cases}
	l+1 \\
	-l
	\end{cases}
$$
Dunque ci sono 2 possibilità:
$$
	Q(\rho)\underset{\rho\to{0}}{\sim} \rho^{l+1}\quad \text{oppure} \quad Q(\rho)\underset{\rho\to 0}{\sim} \rho^{-l}
$$
MA $Q(\rho)= \rho^{-l}$ non va bene perchè abbiamo imposto come condizione al contorno che $\chi(\rho)\to{0}$ nell'origine. Non va bene neanche per $l=0$!

Dunque:
$$
	\chi(\rho)=e^{ -\rho/2 } Q(\rho); \quad Q(\rho)=\rho^{l+1} \sum^\infty_{k=0}c_{k} \rho^k, \quad c_{0}\neq 0
$$
Se la serie non terminasse troverei $Q(\rho)\underset{\rho\to \infty}{\sim}e^{ \rho }$, per tale motivo la serie si deve troncare, cioè $Q(\rho)$ è un polinomio.
Per questo motivo:
$$
\forall, \, \exists n': \forall k>n', \, c_{k}=0 \quad \text{e} \quad c_{n'}\neq 0
$$
$\implies Q(\rho)\sim \rho^{l+1+n'}$ per $\rho\to \infty$.

Sostituisco nell'equazione per $Q(\rho)$ la potenza dominante:
$$
	(l+1+n')(l+n') \rho^{l+n'-1}-(l+1+n')\rho^{l+n'}+\lambda \rho^{l+n'}-l(l+1)\rho^{l+n'-1}=0
$$
Le potenze in $l+n'-1$ soffrono di un contributo dei termini successivi di $Q(\rho)$, al contrario i termini dominanti (potenze in $l+n'$) sono determinati.
Dunque:
$$
	[\lambda-(l+1+n')]\rho^{l+n'}=0\implies \lambda=n'+l+1\equiv n
$$
con $n',l$ interi.
Ma $n$ non è un parametro libero, bensì è vincolato nel seguente modo:
$$
	n\geq l+1 \implies l\leq n-1
$$
Ricordando che:
$$
	\lambda^2 = -\frac{\mu Z^2 e^{ 4 }}{2E\hbar^2}=n^2
$$
Cioè:
>[!abstract] Spettro di un atomo idrogenoide
>
>$$
>	E_{n}=-\frac{\mu Z^2 e^4}{2\hbar^2} \frac{1}{n^2}
>$$

#### Degenerazione dell'autovalore $E_{n}$
$$
	D(n)= \sum_{l=0}^{n-1} (2l+1)=2 \frac{n(n-1)}{2}+n=n^2-n+n=n^2
$$
Di norma le degenerazioni sono date da simmetrie. Una simmetria è chiaramente quella per rotazione, ma non basta a spiegare una degenerazione così grande, in realtà c'è un altro gruppo di simmetria "nascosto".

#### Funzione d'onda

Nell'oscillatore armonico avevamo i polinomi di Legendre, in questo caso abbiamo i polinomi di Laguerre.
$$
	\chi_{nl}(\rho)=N_{nl} \rho^{l+1} e^{ -\rho/2 } L_{n-l-1}^{2l+1}(\rho)
$$
con:
$$
	L_{p}^\beta (x)\quad \text{è il polinomio associato di Laguerre, di grado } p
$$
Anche questo ha una funzione generatrice:
$$
	F_{\beta}(x,z)= \frac{1}{(1-z)^{\beta+1}} e^{ -zx/(1-z) }\equiv \sum_{p=0}^\infty L_{p}^{\beta}(x) z^{p}
$$
I polinomi di Laguerre sono ortonogonali con funzione peso $e^{-x}x^{\beta}$.
$$
	\int^\infty_{0}dx\; e^{ -x } x^{\beta} L^{\beta}_{p}(x)L^{\beta}_{p'}(x)=k^\beta_{p}\delta_{pp'}
$$
MA dentro a $\chi_{nl}$ ho il $\beta$ di $x^\beta$ diverso da quello che compare nei polinomi.
Però con la relazione di ricorrenza posso sempre ricondurmi al caso giusto.
Risolvendo l'integrale troviamo:
$$
	k^{\beta}_{p}= \frac{\Gamma(\beta+p+1)}{p'}
$$
E troviamo come costante di normalizzazione:
$$
	N_{nl}=\sqrt{ \frac{\alpha_{n}(n-l-1)!}{2n(n+l)!} }
$$
con:
$$
	\alpha_{n}\equiv 2 \frac{\sqrt{ -2\mu E }}{\hbar}
$$
ricordando:
$$
	E_{n}=\frac{\mu Z^2e^4}{2\hbar^2} \frac{1}{n^2}
$$
dunque:
$$
	\alpha_{n}\equiv \frac{2\mu Ze^2}{\hbar^2} \frac{1}{n}
$$
a questo punto ricordiamo anche la definizione del raggio di Bohr:
$$
	a_{0}= \frac{\hbar^2}{\mu e^2}
$$
e alla fine si ha:
$$
	\alpha_{n}= \frac{2Z}{a_{0}} \frac{1}{n}
$$

Unendo a queste $\chi_{nl}$ anche la parte derivante dalle armoniche sferiche otteniamo:
$$
	\begin{aligned}
	&\psi_{nlm}(r,\theta,\varphi)= \underbrace{\frac{1}{r}\chi_{nl}(\alpha_{n}r)}_{\equiv \varphi(r)} Y_{l}^m (\theta,\varphi) =\\
	&=\frac{2}{n^2} \left( \frac{Z}{a_{0}} \right)^{3/2} \sqrt{ \frac{(n-l-1)!}{(n+l)!} }\left( \frac{2Z}{a_{0}} \frac{r}{n} \right)^{l} e^{ -Zr/(na_{0}) } L^{2l+1}_{n-l-1} \left( \frac{2Zr}{na_{0}} \right)Y^m_{l}(\theta,\varphi)
	\end{aligned}
$$
e abbiamo $[\psi]=L^{-3/2}$ come atteso.
Disegnando questa densità di probabilità ritroviamo gli orbitali.
Queste funzioni d'onda sono correttamentr normalizzate.
$$
	(\psi_{nlm},\psi_{n'l'm'})\equiv \int^\infty_{0} dr\, r^2 \int^1_{-1} d\cos \theta \, \int^{2\pi}_{0} d\varphi\; \psi^*_{nlm}(\vec{r})\psi_{n'l'm'}(\vec{r})=\delta_{nn'}\delta_{ll'}\delta_{mm'}
$$
A questo punto il primo livello energetico è unico:
$$
	\psi_{1,0,0} (\vec{r})= \frac{1}{\sqrt{ \pi }}\left( \frac{Z}{a_{0}} \right)^{3/2} e^{ -Zr/a_{0} }
$$
**OSS:**
$$
	Y^m_{l}(\theta,\varphi)\propto e^{ im\varphi }\implies |Y^m_{l}(\theta,\varphi)|^2=\rho(\theta)
$$
cioè il modulo quadro ha simmetria cilindrica attorno all'asse di quantizzazione da me scelto.
Ulteriormente:
$$
	\begin{aligned}
	\rho_{nlm}(\vec{r})d^3r&\equiv |\psi_{nlm}(\vec{r})|^2 d^3r =\\
	&=|\psi_{nlm}(\vec{r})|^2 r^2 dr \; d(\cos\theta)\; d\varphi=\\
	&=|\chi_{nl}(r)|^2dr |Y^m_{l}(\theta,\varphi)|^2 \cdot {2}\pi\, d(\cos \theta)=\\
	&=\rho_{nl}(r)dr\; \cdot2\pi \rho^m_{l}(\theta)\;d(\cos \theta)
	\end{aligned}
$$
cioè posso fattorizzare la densità di probabilità.

Provando a farlo nell'esempio di prima:
$$
	\rho_{1,0} (r)= \frac{1}{\pi} \left( \frac{Z}{a_{0}} \right)^{3/2} r^2 e^{ -(2Z/a_{0})\cdot r }
$$
vediamo che $r_{max}= \frac{a_{0}}{Z}$.




**Lezione Associata:** [[9. Atomo di Idrogeno]]
