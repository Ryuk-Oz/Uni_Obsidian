
NOTA, esiste una lezione precedente, presa sul quaderno rosso

Oggi si dimostra il Teorema Egregium di Gauss

La dimostrazione verrà articolata in più step.

1. Riprendiamo la connessione di Levi-Civita su $S\subseteq \mathbb{R}^3$
2. Dimostrare che $\nabla$ dipende solo da $g$ su $S$ (e non da altro, ad esempio dall'immersione)
3. Usiamo i due punti precedenti per dimostrare il teorema
4. Parliamo di curve su superfici

Ricordiamo alcune cose sulle connessioni. $\nabla$ è un operatore:
$$
	\{ \text{sezione di TM} \} \underset{\text{lin}}{\mapsto}\{ \text{sezione di } T^*M\otimes TM\} \; +\; \text{Leibniz}
$$
Su $M=S\subseteq \mathbb{R}^3$ definire $\nabla$ diventa molto semplice.

Consideriamo $Y=$ campo tangente su $S$. Vogliamo derivare $Y$ in $p\in S$ nella direzione di un secondo campo vettoriale $X \leq T_{p}S$.
Sappiamo dall'analisi:
$$
	Y= \begin{pmatrix}
	Y^1 \\
	Y^2 \\
	Y^3
	\end{pmatrix}\in \mathbb{R}^3 \implies dY_{|p}(v)=\begin{pmatrix}
	dY^1(v) \\
	dY^2(v) \\
	dY^3(v)
	\end{pmatrix} \in \mathbb{R}^3
$$
Ma questo non va bene, perchè solitamente il risultato NON è tangente.
L'esempio classico è quello del moto circolare su una sfera.

Come possiamo correggere questo problema? Usiamo la proiezione tangente. Questo sarà il modo in cui definiamo $\nabla$.

**Def**:
$$
	\nabla_{v}Y=[dY(v)]^T \in T_{p}S
$$
proiettare ha senso perchè $S\subseteq \mathbb{R}^3$, immersa.
Dobbiamo comunque dimostrare che $\nabla$ abbia le giuste proprietà.

1. $\nabla$ dev'essere $\mathbb{R}$-lineare rispetto a $Y$:
$$
	\nabla_{v}(\lambda Y_{1}+\mu Y_{2})=[d(\lambda Y_{1}+\mu Y_{2})]^T=[\lambda dY_{1}+\mu dY_{2}]^T=\lambda [dY_{1}]^T+\mu[dY_{2}]^T=\lambda \nabla_{v}Y_{1}+\mu \nabla_{v}Y_{2}
$$
2. dobbiamo mostrare che $\nabla$ è un oggetto di natura tensoriale rispetto a $v$, e sia necessariamente anche lineare rispetto a $v$. Questo è vero perchè abbiamo fatto differenziali vecchio stile e sappiamo che $dY$ è lineare rispetto a $v$.
3. Regola di Leibniz:
$$
	\nabla_{v}(fY)\overset{?}{=}df(v)\cdot Y+f\cdot \nabla_{v}Y
$$
Dimostriamolo:
$$
	\begin{aligned}
	\nabla_{v}(fY)&=[d(fY)(v)]^T=[df(v)\cdot Y+f\cdot dY(v)]^T\\
	&=df(v)\cdot Y^T+f\cdot \nabla_{v}Y=df(v)\cdot Y+f\cdot \nabla_{v}Y
	\end{aligned}
$$

Dunque $\nabla=d^T$ è davvero una connessione, però si tratta di una connessione speciale, con proprietà extra.

4. esiste una relazione $\nabla\leftrightarrow \mathcal{L}$. Siano $X$ e $Y$ campi tangenti a $S$, troviamo allora che:
$$
   	\nabla_{x}Y-\nabla_{y}X=[X,Y]=\mathcal{L}_{X}Y
   $$
Dimostrazione:
$$
	\nabla_{X}Y=dY(X)^T, \qquad \nabla_{Y}X=dX(Y)^T
$$
$$
	[X,Y]=XY-YX\underset{\text{in coord.}}{=} dY(X)-dX(Y)
$$
$$
	\nabla_{X}Y-\nabla_{Y}X=dY(X)^T-dX(Y)^T=[dY(X)-dX(Y)]^T=[X,Y]^T=[X,Y]
$$
perchè $[X,Y]$ è già tangente.
Questa è una condizione di compatibilità tra $\nabla$ che è una struttura extra e $M$ vista come sola varietà differenziabile (sulla quale derivo tramite derivata di Lie).

5. Compatibilità tra $\nabla$ e $g$.
$$
	\underbrace{\underbrace{Z}_{\text{derivazione}}\cdot \underbrace{ g(Y,Z)}_{\text{funzione}}}_{=d(g(Y,Z))(X)}=g(\nabla_{x}Y,Z)+g(Y,\nabla_{x}z)
$$
Verifichiamo che valga per il nostro $\nabla$:
$$
	X(Y\cdot Z)=dY(X)\cdot Z+Y\cdot dZ(X)
$$
essendo $Y$ e $Z$ tangenti, il prodotto scalare per il differenziale mi restituisce la sola componente tangente:
$$
	\dots=dY(X)^T\cdot Z+Y\cdot dZ(X)^T=\nabla_{x}Y\cdot Z+Y\cdot \nabla_{x}Z
$$

In generale, per $(M,g)$ astratta:
$\exists!$ connessione $\nabla$ con tutte e 5 le proprietà e prende il nome di Connessione di Levi-Civita.
Esistono invece infinite connessioni che soddisfano solo le prime 3 proprietà.
La connessione di Levi-Civita è quella massimamente compatibile con la varietà astratta.
Abbiamo appena dimostrato che per $(M,g)=S\subseteq \mathbb{R}^3+g \text{ indotta}\implies$ la connessione di Levi-Civita è semplice ed è semplicemente $d^T$. 

Ricordiamo che $\nabla$ ci permette di definire campi paralleli lungo $\alpha \subseteq S$: $\nabla_{\dot{\alpha}}X\equiv 0$.
Queste esistono e sono uniche grazie alla teoria delle equazioni differenziali.

Ora che conosciamo $\nabla$ e abbiamo ottenuto altre proprietà possiamo andare a vedere alcuni esempi concreti. In particolare troviamo che:
- Se $X$ è parallelo allora $|X|\equiv \text{cost}\iff |X|^2\equiv \text{cost}\iff \text{derivata di }|X|^2\equiv 0$.
$$
	d|X|^2(\dot{\alpha})=\dot{\alpha}(X\cdot X)=\nabla_{\dot{\alpha}}X\cdot X+X\cdot \nabla_{\dot{\alpha}}X=0
$$
dove abbiamo sfruttato il fatto che $\nabla_{\dot{\alpha}}X=0$ per definizione di campo parallelo.
- Se $X,Y$ sono paralleli, allora $X\cdot Y\equiv \text{cost}$.
$$
	d(X\cdot Y)(\dot{\alpha})=\dot{\alpha}(X\cdot Y)=\nabla_{\dot{\alpha}}X\cdot Y+X\cdot\nabla_{\dot{\alpha}}Y=0
$$

Campi paralleli lungo geodetiche:

**Def:** $\nabla_{\dot{\alpha}}\dot{\alpha}\equiv 0 \iff \dot{\alpha}$ è un campo parallelo. Questo equivale a moti inerziali (accelerazione intrinseca nulla) e quindi a geodetiche. 

Come possiamo trovare geodetiche?. Iniziamo facendo un'intersezione tra una superficie $S$ ed un piano normale alla superficie in un punto $p$. Questa ci definisce una curva. Possiamo parametrizzare questa curva per arcolunghezza, $\alpha(s)$.

**Prop:** $\nabla_{\dot{\alpha}}\dot{\alpha}_{|p}$=0.
**Dim:** 
- arcolunghezza $\implies$ $|\dot{\alpha}|=1\iff |\dot{\alpha}|^2=1\iff \frac{d}{ds}|\dot{\alpha}|^2=0\iff \ddot{\alpha} \perp \dot{\alpha}$
  cioè $\alpha \subseteq$ piano $\iff \ddot{\alpha}\in$ piano e $\ddot{\alpha}$ non può avere una componente tangenziale alla superficie $\implies \ddot{\alpha}^T=0\implies \nabla_{\dot{\alpha}}\dot{\alpha}=0$. Il tutto fatto localmente in $p$.

Ad esempio, se considero una sfera e la taglio con un piano verticale passante per il polo nord, ottengo un cerchio massimo, che è sempre una geodetica. In questo caso il piano è ortogonale alla sfera in ogni punto dunque  è una geodetica.

Possiamo facilmente costruire campi paralleli $X$ lungo geodetiche $\alpha(s)$:
$$
	|X|\equiv \text{cost}\implies X\cdot \dot{\alpha}\equiv \text{cost}\implies \text{l'angolo tra } X \text{ e } \dot{\alpha}\equiv \text{cost}
$$
La costanza dell'angolo ci fornisce una regola per costruire il campo $X.

Fino a qui $\nabla$ è una costruzione estrinseca perchè usa le connessioni. In realtà $\nabla$ dipende solo dalla metrica indotta dall'immersione ($\implies$ superfici localmente isometriche hanno lo stesso $\nabla\implies$ hanno "le stesse geodetiche").

**Dimostrazione:**
$$
	\nabla \leftrightarrow \Gamma^k_{ij}\; \text{usando una parametr. } \varphi \text{ di } S\,(\implies \varphi_{u},\varphi_{v} \text{ base di }TS)
$$
COPIA DA APPUNTI PACINI COME LA CONNESSIONE LUNGO LA DIREZIONE DI UNA DERIVATA APPLICATA ALLE ALTRE SI PUO RISCRIVERE CON I SIMBOLI DI CHRISTOFFEL.

Facciamo il prodotto scalare con $\varphi_{u}$:
$$
	\begin{aligned}
	\nabla_{\varphi_{u}}\varphi_{u}\cdot \varphi_{u}&=\Gamma^1_{11}\varphi_{u}\cdot \varphi_{u}+\Gamma^2_{11}\varphi_{v}\cdot \varphi_{u}\\
	&=d\varphi_{u}(\varphi_{u})^T\cdot \varphi_{u}=d\varphi_{u}(\varphi_{u})\cdot \varphi_{u}=\varphi_{uu}\cdot \varphi_{u}= \frac{1}{2}(\varphi_{u}\cdot \varphi_{u})_{u}
	\end{aligned}
$$
Ricordando che $g$ è la matrice:
$$
	g=\begin{pmatrix}
	\varphi_u\cdot\varphi_{u} & \varphi_{u}\cdot\varphi_{v} \\
	\varphi_{v}\cdot\varphi_{u} & \varphi_{v}\cdot\varphi_{v}
	\end{pmatrix}=\begin{pmatrix}
	E & F \\
	G & H
	\end{pmatrix}
$$
dunque:
$$
	\Gamma^1_{11} E+\Gamma^2_{11} G =\frac{1}{2} E_{u}
$$
Possiamo quindi costruire i simboli di Christoffel, e di conseguenza $\nabla$, partendo solo dalla metrica!.





