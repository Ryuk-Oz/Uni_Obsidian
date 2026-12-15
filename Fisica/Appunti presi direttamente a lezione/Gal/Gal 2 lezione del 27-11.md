
GAL 1+:

In spazi vettoriali
$$
	(V^n,g)
$$
dotati di una metrica $g$, è possibile misurare il volume di parallelepipedi.
Per farlo scegliamo una base qualunque:
$$
	v_{1},\dots v_{n}
$$
e costruiamo la base duale:
$$
	v_{1}^*,\dots,v_{n}^*; \quad v_{i}^*(v_{j})=\delta_{ij}
$$
A questo punto possiamo costruire:
$$
	Vol_{g}:=\sqrt{ \det g(v_{i},v_{j}) }\cdot v_{1}^* \wedge\dots \wedge v_{n}^*
$$
si tratta di una $n$-forma su $V$, e prende il nome di FORMA VOLUME.
**Osservazione**:
$$
	Vol_{g}(v_{1},\dots v_{2})=\sqrt{ \det g(v_{i}, v_{j}) }=\text{volume del parallelogramma generato da } v_{1},\dots v_{n}
$$
Quanto fa il volume di un parallelepipedo diverso?
$$
	Vol_{g}(w_{1},\dots,w_{2})=?
$$
Supponiamo $w_{i}=Mv_{i}$, dove $M$ è una matrice di cambio base.
Dualizzando la relazione di inverte:
$$
	v_{i}^*= \,^tM w_{i}^*
$$
Questo mi dice che:
$$
	w_{i}^*=\, ^tM^{-1}v_{i}^*
$$
$$
	\implies \sqrt{ \det g(w_{i},w_{j}) }\;w_{1}^*\wedge\dots \wedge w_{n}^* = \sqrt{ \det g(Mv_{i},Mv_{j}) }\;(^tM^{-1}v_{1}^*)\wedge\dots \wedge(^tM^{-1}v_{n}^*)
$$
Questo equivale a:
$$
	|\det M|\cdot \sqrt{ \det g(v_{i},v_{j}) }\cdot (\det \,^tM^{-1})v_{1}^* \wedge\dots \wedge v_{n}^* = \sqrt{ \det g(v_{i},v_{j}) }\, v_{1}^*\wedge\dots \wedge v_{n}^*
$$
Si tratta quindi di un tensore invariante.
Dunque trovo:
$$
	Vol_{g}(w_{i},w_{j})=\sqrt{ \det g(w_{i},w_{j}) }\, \underbrace{w^*_{1}\wedge\dots \wedge w_{n}^*(w_{1},\dots w_{n})}_{{=1}}
$$
Per questo motivo chiamiamo tale forma *forma volume*.
**Achtung**! Non posso cambiare unità di misura, quella è data dalla metrica.

Passiamo a Gal 2: consideriamo ora una varietà astratto.
$$
	(M^n,g)
$$
in questo caso $g$ è la metrica sullo spazio tangente $(T_{p}M,g_{p})$.
E la forma volume diventa:
$$
	Vol_{g}: n\text{-forma differenziale } \alpha \text{ su } M \text{ (se M è orientata) che serve per valcolare i vari parellelepipedi in ogni } T_{p}M
$$

**OSS:** ogni $n$-forma su $M$ serve per selezionare "unità di misura" per volumi.
Scegliere $g$ mi fornisce una $n$-forma canonica.

Questa forma ci permette di integrare funzioni.
$$
	\int_{M}f\, Vol_{g}
$$
Ad esempio, su $M=S\subseteq \mathbb{R}^3$:
$$
	Vol_{g}=\underbrace{\sqrt{ \det \begin{pmatrix}
	\varphi_{u}\varphi_{u} & \varphi_{u}\varphi_{v} \\
	\varphi_{v}\varphi_{u} & \varphi_{v}\varphi_{v}
	\end{pmatrix}}}_{\lVert \varphi_{u}\times \varphi_{v} \rVert } \, du \wedge dv
$$
Dunque:
$$
	\int f\, Vol_{g} \underset{\text{loc}}{=}\int f(u,v)\cdot \lVert \varphi_{u}\times \varphi_{v} \rVert du\,dv
$$

### Immersioni

>[!abstract] Definizione di Immersione
>Una mappa $i:{M_{1}}\to M_{2}$, $C^\infty$ si dice immersione (immersion) se: 
>$$
>	\forall p \in M_{1},\quad di_{|p}:T_{p}M_{1}\to T_{i(p)}M_{2}\; \text{ è iniettivo}
>$$
>Ulteriormente si dice immersione regolare (embedding) se: 
>$$
>	i:M_{1}\to M_{2} \; \text{ è un omeomorfismo tra } M_{1} \text{ e la sua immagine in } M_{2}
>$$

Riprendendo quello che abbiamo discusso sulle superfici parametriche all'inizio del corso osserviamo come la parametrizzazione $\varphi$ non sia altro che un immersione regolare di $U$ in $\mathbb{R}^3$.
Le immersioni ci permettono di definire $M_{1}\subseteq M_{2}$ sottovarietà.

**OSS:** Se $M_{2}$ ha una metrica $g$ allora ogni sottovarietà ha $g$ tramite restrizione e posso costruire la forma volume sulla sottovarietà.

**OSS:** consideriamo Mercurio, Giove ed un Asteroide.
In astratto questi tre oggetti, visti come spazi topologici/varietà differenziali,, coincidono, cioè sono diffeomorvi.
Come Varietà Riemanniana questo non è più vero, la metrica cambia.
Ossia cambia l'immersione di $\mathbb{R}^3$:
$$
	i: \text{sfera astratta}\to \mathbb{R}^3
$$
Ad immersioni diverse corrispondono $g$ diverse (e curvature diverse).

>[!abstract] Definizione di isometria
>Consideriamo due varietà riemanniane $(M_{1},g_{1})$ e $(M_{2},g_{2})$.
>$$
>	\varphi:M_{1}\to M_{2} \quad \text{diffeomorfismo}
>$$
>si dice *isometria* se: 
>$$
>	\varphi^*g_{2} = g_{1}
>$$
>In pratica: 
>$$
>	\varphi^*g_{2_{|p}}(u,v)=g_{1_{|p}}(v,w) 
>$$

Ricordando che:
$$
\varphi^*g_{2_{|p}}(u,v)=g_{2_{|\varphi(p)}}(d\varphi(u),d\varphi(v))	
$$
In particolare, un isometria $\varphi:S\to S$, con $S\subseteq \mathbb{R}^3$ dotato di metrica $g$ indotta da $\mathbb{R}^3$ è un diffeomorfismo tale che:
$$
	g_{\mathbb{R}^3}(v,w)=g_{\mathbb{R}^3}(d\varphi(v),d\varphi(w))
$$
cioè è una "Simmetria di ($S,g$)".

Consideriamo un piano e un cilindro in $\mathbb{R}^3$ con le metriche indotte da $g_{\mathbb{R}^3}$.
Il piano e il cilindro sono tra loro isometrici?
incollando il piano per formare un cilindro, i punti lontani possono avvicinarsi, questo mi cambia l'insieme delle curve $\alpha$ che uso per costruire le distanze 
($=\text{inf}_{\alpha} L(\alpha)$).
Per tale motivo piano e cilindro NON sono isometrici.

A questo punto introduciamo una nuova definizione:
$(M_{1},g_{1})$ e $(M_{2},g_{2})$ sono *localmente isometrici* se $\forall p_{1} \in M_{1}$ $\exists p_{2}\in M_{2}$ 
ed $\exists \varphi:V_{p_{1}}\to V_{p_{2}}$ isometria.
Piano e cilindro non sono dunque globalmente isometrici, ma lo sono localmente.

### Curvatura

Per definire la curvatura procediamo a step:
- definiamo la curvatura di $S\subseteq \mathbb{R}^3$ usando $N$ campo normale
- Tramite il Teorema Egregium mostriamo che la definizione di curvatura non necessità di $N$ ma solo della $g$ indotta.
- parliamo finalmente di $(M,g)$ con $g$ definita positiva.

**Oss:** per $n=2$ la curvatura è una funzione, per $n>2$ la curvatura diventa la curvatura lungo ogni piano bidimensionale tangente a $M$ e diventa dunque un tensore $\in T^*M \otimes T^*M\otimes T^*M \otimes TM$, $R\in T^{3,1}(M)$, localmente: $R_{ijk}^l$.

Intuitivamente possiamo definire la curvatura tramite la variazione dei piani tangenti che corrisponde alla variazione dei versori normali.

**Def:** sia $S\subseteq \mathbb{R}^3$ orientata, allora posso definire $N$: campo normale lungo $S$ unitario
$$
	N:S\to S^2 \implies dN_{p}:T_{p}S\to T_{N(p)}S^2
$$
$N$ è n versore normale, per questo motivo deve vivere nello spazio affine $\mathbb{R}^3$. Essendo un vettore è situato nell'origine, dunque si tratta di un punto su una sfera unitaria, $S^2$ appunto.
Sia $T_{p}S$ che $T_{N(p)}S^2$ sono tangenti a $N(p)$, dunque coincidono.
Dunque $dN_{p}$ non è un omomorfismo tra spazi diversi ma è un endomorfismo di $T_{p}S$
$$
	dN_{p}:T_{p}S \overset{\text{lineare}}{\longrightarrow} T_{p}S
$$
Occupiamoci dello studio della traccia e del determinante di $dN_{p}$.
Essendo un endomorfismo, si comporta come un cambio di base, cioè:
$$
	M^{BB}(\varphi)=M \quad M^{CC}(\varphi)=P^{-1}MP
$$
Il determinante di queste due cose è lo stesso per il teorema di Binet e lo stesso vale per la traccia.
$\det dN_{p}$ prende il nome di curvatura di Gauss K.


