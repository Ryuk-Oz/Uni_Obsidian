
Riprendiamo la dimostrazione del Teorema Egregium

Formula in più rispetto alla scorsa volta:
$$
	dX_{|p}(v)=[dX_{|p}(v)]^T+[dX_{|p}(v)]^N=\nabla_{v}X+\underbrace{(dX_{|p}(v)\cdot N)}_{=-dN(v)\cdot X=\text{mappa di Gauss}}N
$$
(Mappa di Gauss = seconda forma fondamentale)

Facciamo un Recap di quello che abbiamo trovato:
Sembra che $\nabla_{v}X$ usi $T,N$ ossia l'immersione di $S\subseteq \mathbb{R}^3$ ma non è così, $\nabla_{v}X$ usa solo la metrica indotta (che è l'unica parte dell'immersione necessaria).
Questo ci indica che $\nabla$ di Levi Civita dovrebbe esistere anche su $(M,g)$ astratta, cosa che vedremo essere vera.
Teorema: $\forall(M,g)$ ammette una sola $\nabla$ con le 5 proprietà precedentemente discusse.

Spostiamoci ora sul nostro vero obiettivo: il Teorema Egregium:
1. $K$ ha senso su varietà $(M,g)$ astratte
2. Superfici localmente isometriche hanno stessa $K$
Anche in questo caso la dimostrazione consiste nel trovare una nuova formula per $K$ che usa solo $g$.
$$
	K_{|p}=(\nabla_{\varphi_{u}}\nabla_{\varphi_{v}}\varphi_{v}-\nabla_{\varphi_{v}}\nabla _{\varphi_{u}}\varphi_{v})\cdot \varphi_{u}
$$
Dove $\varphi$ è una parametrizzazione locale con $\varphi_{u}$ e $\varphi_{v}$ ON in $p$:
$$
	\begin{pmatrix}
	E & F \\
	F & G
	\end{pmatrix}_{|p}=\begin{pmatrix}
	1 & 0 \\
	0 & 1
	\end{pmatrix}
$$
Dimostrazione di questa formula:

Usiamo una notazione semplificata: $\varphi_{u}\to u$ e $\varphi_{v}\to v$.
$$
	\begin{aligned}
	&(\nabla_{u}\nabla_{v}\varphi_{v}-\nabla_{v}\nabla_{u}\varphi_{v})\cdot \varphi_{u}=\nabla_{u}\nabla_{v}\varphi_{v}\cdot \varphi_{u}-\nabla_{v}\nabla_{u}\varphi_{v}\cdot \varphi_{u} = \\
	&\underset{\text{L-C}}{=} (\nabla_{v}\varphi_{v}\cdot \varphi_{u})_{u}-\nabla_{v}\varphi_{v}\cdot \varphi_{uu}-(\nabla_{u}\varphi_{v}\cdot \varphi_{u})_{v}+\nabla_{u}\varphi_{v}\cdot \varphi_{uv} =\\
	&=(\varphi_{vv}\cdot \varphi_{u})_{u}-\nabla_{v}\varphi_{v}\cdot \varphi_{uu}-(\varphi_{uv}\cdot \varphi_{u})_{v}+\nabla_{u}\varphi_{v}\cdot \varphi_{uv}=\\
	&=\cancel{\varphi_{vvu}\cdot \varphi_{u}}+\varphi_{vv}\cdot \varphi_{uu}-\nabla_{v} \varphi_{v}\cdot \varphi_{uu}-\cancel{\varphi_{uvv}\cdot \varphi_{u}}-\varphi_{uv}\cdot \varphi_{uv}+\nabla_{u}\varphi_{v}\cdot \varphi_{uv}=\\
	&=\underbrace{(\varphi_{vv}-\nabla_{v}\varphi_{v})}_{\text{tolgo la componente normale}}\cdot \varphi_{uu}-(\varphi_{uv}-\nabla_{u}\varphi_{v})\cdot \varphi_{uv}= \\
	&= (\varphi_{vv}\cdot N)N\cdot \varphi_{uu}-(\varphi_{uv}\cdot N)N\cdot \varphi_{uv}=\\
	&=(-dN(\varphi_{v})\cdot \varphi_{v})\cdot(-dN(\varphi_{v})\cdot \varphi_{u})+(-dN(\varphi_{u})\cdot \varphi_{v})\cdot(-dN(\varphi_{v})\cdot \varphi_{u})=\\
	&=\det(-dN|_{p}) \quad \text{usando la matrice associata a } -dN
\text{ tramite la base ON }\varphi_{u}\varphi_{v}	\\
&=K
\end{aligned}
$$

Come vado ad estendere questo concetto a varietà Riemanniane astratte?
Vado in contro a 2 problemi:
- $K$ non può essere definita usando $N$
- $\text{dim}(M)\geq 2$ e questo scatena tante $K$ diverse su piani diversi in $T_{p}M$.
Risulta che la Curvatura non è più una funzione in ogni punto ma diventa un tensore di tipo (3,1) ed è quello che si indica con:
$$
	R(X,Y)\quad \text{endomorfismo}
$$
cioè:
$$
	R(X,Y)Z \in T_{p}M
$$
Come viene definito $R$?
$$
	R(X,Y)Z=\nabla_{X}\nabla_{Y}Z-\nabla_{Y}\nabla_{X}Z-\nabla_{[X,Y]}Z
$$
in prima istanza $R$ codifica la non commutività di $\nabla_{X}$ e $\nabla_{Y}$.

Osservazioni sulle geodetiche:
$$
	\nabla_{\dot{\alpha}}\dot{\alpha}=0
$$
1. Le geodetiche sono curve PARAMETRIZZATE, non solo la traiettoria, analoghe a moti rettilinei uniformi, in particolare: $|\dot{\alpha}|\equiv c$. Infatti:
$$
	\frac{d}{dt}|\dot{\alpha}|^2 \underset{\text{L-C}}{=} (\nabla_{\dot{\alpha}}\dot{\alpha}\cdot\dot{\alpha})+(\dot{\alpha}\cdot\nabla_{\dot{\alpha}}\dot{\alpha})=0
$$
2. Ogni geodetica può essere riparametrizzata, ma solo usando $t=s\cdot c$ con $s$ parametrizzazione per lunghezza d'arco.
3. Le geodetiche NON sono le curve di lunghezza minima, bensì le curve che sono punti critici per il funzionale lunghezza, non necessariamente punti di minimo, ad esempio, unire due punti sulla sfera passando per il cerchi massimi in direzione opposta al minimo di distanza eqivale ugualmente ad un moto geodetico.
   Si può però dimostrare che ogni curva minimizzante è una geodetica.
4. Le geodetiche realizzano il principio di Fermat, che dice che la luce viaggia lungo geodetiche.

### Curve su superfici bidimensionali

Sia $C$ una curva su di un superficie $S$. Sia $C$ parametrizzata per lunghezza d'arco $\alpha(s)$.
Usiamo Frenet in $S$:
$$
	\vec{t}=\dot{\alpha}(s)
$$
$$
	\vec{n}=N \times \dot{\alpha} \in T_{|\alpha(s)}S
$$
Qual è l'accelerazione?
$$
	\nabla_{\dot{\alpha}}\dot{\alpha} \in T_{p}S,\quad \perp \dot{\alpha}=\vec{t}
$$
$$
	\implies \nabla_{\dot{\alpha}}\dot{\alpha}=K_{g}\vec{n}
$$
dove $K_{g}$ è la curvatura geodetica, cioè la curvatura di $C$ in $S$.
$$
	K_{g}=0 \iff \nabla_{\dot{\alpha}}\dot{\alpha}=0 \;\text{ geodetica} \iff C \text{ "rettilinea" rispetto alla geometria di } S
$$
Sfruttiamo questo per calcolare l'accelerazione:
$$
	\ddot{\alpha}=\ddot{\alpha}^T+\ddot{\alpha}^\perp=\underset{=K_{g}\vec{n}_{S}}{\nabla_{\dot{\alpha}}\dot{\alpha}}+(-dN(\dot{\alpha})\cdot\dot{\alpha})N
$$
Sappiamo per la teoria delle cruve in $\mathbb{R}^3$ che:
$$
	K\vec{n}_{\mathbb{R}^3}=\ddot{\alpha}
$$
$$
	\implies K^2=K^2_{g}+(-dN(\dot{\alpha})\cdot \dot{\alpha})^2
$$
