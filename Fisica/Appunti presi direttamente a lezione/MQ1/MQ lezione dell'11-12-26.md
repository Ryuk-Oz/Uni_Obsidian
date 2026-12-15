
Continuiamo a parlare di simmetrie e leggi di conservazione in meccanica quantistica.
Possiamo farlo perchè abbismo ampiamente discusso trasformazioni di campi scalari e vettoriali così come le proprietà di trasformazione degli operatori.
$$
	\bra{\alpha} Q'\ket{\alpha} \equiv \bra{\alpha'} Q\ket{\alpha'} 
$$
$$
	\implies Q'\equiv T^{\dagger}QT\quad\text{se } \ket{\alpha'} =T\ket{\alpha} 
$$
Abbiamo visto alcune trasformazioni particolari, tra cui $T(a)$, traslazioni:
$$
	\hat{x} \overset{T(a)}{\mapsto} \hat{x}+a
$$
Possiamo dimostrare che l'operatore $\hat{p}$ è invariante per traslazioni.
$$
	T(a): \psi_{\alpha}(x) \mapsto \psi_{\alpha}(x-a)\equiv \psi_{\alpha'}(x)\equiv \psi_{\alpha}'(x)
$$
$$
	\bra{\alpha'} \hat{p}\ket{\alpha'} =\int dx\, \psi_{\alpha}'^*(x)\left( -i\hbar \frac{d}{dx} \right)\psi_{\alpha}'(x)=\int dx\, \psi_{\alpha}^*(x-a)\left( -i\hbar \frac{d}{dx} \right)\psi_{\alpha}(x-a)
$$
Cambio variabili: $y\equiv x-a$:
$$
	\dots=\int dy\, \psi_{\alpha}^*(y)\left( -i\hbar \frac{d}{dy} \right)\psi_{\alpha}(y)\equiv \bra{\alpha} \hat{p}\ket{\alpha}\implies \hat{p}=\hat{p}'  
$$
**OSS:** ho integrato da meno infinito a infinito, se così non fosse, mi accorgerei della traslazione (lo vedrei dagli estremi di integrazione).

Cosa sono simmetrie e leggi di conservazione in meccanica quantistica?

Iniziamo dalla definizione di **SIMMETRIA**.
Sia $S$ un operatore che implementa una trasformazione di coordinate di qualche tipo (ad esempio una traslazione, una rotazione ecc...) e sia $\mathcal{S}$ un sistema fisico definito da un'Hamiltoniana $H$.
Diciamo che $S$ è una simmetria del sistema $\mathcal{S}$ se $H$ è invariante sotto $S$. Cioè:
$$
	H'\equiv S^{\dagger}HS=H
$$
Nel caso in cui $S$ sia un'operatore unitario, ovvero $S^{\dagger}=S^{-1}$:
$$
	H=S^{-1}HS\implies SH=HS\implies[H,S]=0
$$

Passiamo alla definizione di **Quantità Conservata**.
Iniziamo dicendo che una quantità conservata in MQ è una quantità la cui distribuzione di probabilità è invariante sotto alcune trasformazioni.
Sia $\mathcal{Q}$ un'osservabile di $\mathcal{S}$, rappresentata da un'operatore autoaggiunto $Q=Q^{\dagger}$.
Diciamo che $Q$ è conservata se la probabilità di ottenere i risultati possibili di una di misura di $\mathcal{Q}$ è costante nel tempo.
In uno stato $\ket{\alpha}$:
$$
	\frac{dP_{\alpha}(q_{n})}{dt}=0\implies \langle Q \rangle _{\alpha}=\text{costante}
$$
Questo succede se l'operatore $Q$ che rappresenta l'osservabile $\mathcal{Q}$:
- non dipende esplicitamente dal tempo
- commuti con $H:$ $[H,Q]=0$.

Per i valori medi risulta ovvio come mai io debba imporre queste due condizioni. Per il teorema di Ehrenfest:
$$
	\frac{d}{dt}\langle Q \rangle _{\alpha}=\langle \frac{ \partial Q }{ \partial t }  \rangle _{\alpha}+\frac{1}{\hbar}\langle [H,Q] \rangle _{\alpha}
$$
Nel caso di assenza di dipendenza esplicita dal tempo e commutazione con $H$ trovo proprio $\langle Q \rangle_{\alpha}=\text{costante}$.

Passiamo al caso generale: consideriamo ora $P_{\alpha}(q_{n},t)$.
$$
	P_{\alpha}(q_{n},t)=|\braket{ n | \alpha(t) } |^2\quad \text{ dove }\quad Q \ket{n} =q_{n}\ket{n} 
$$
Se $[H,Q]=0$ allora $H$ e $Q$ ammettono una base comune di autostati, sia $\{ \ket{n} \}$ questa base comune:
$$
	Q\ket{n} =q_{n}\ket{n} ; \qquad H\ket{n} =E_{n}\ket{n} 
$$
In questa base posso riscrivere lo stato $\ket{\alpha}$ come:
$$
	\ket{\alpha(0)} =\sum_{n} c_{n}\ket{n} 
$$
$$
	\ket{\alpha(t)} =\sum_{n} c_{n} e^{ -i/\hbar\, E_{n}t }\ket{n} 
$$
Dunque:
$$
		P_{\alpha}(q_{n},t)=|\sum_{m}c_{m} e^{ -\frac{i}{\hbar} E_{m}t }\braket{ n | m } ^2=|c_{n}e^{ -\frac{i}{\hbar}E_{n}t }|^2=|c_{n}|^2
$$


Consideriamo ora una trasformazione di coordinate che dipenda in modo continuo da un set di parametri $\{ \alpha_{i} \}$ e che sia rappresentata da un operatore unitario , $S^{\dagger}=S^{-1}$.
$$
	S=S(\{ \alpha_{i} \})\equiv S(\alpha)
$$
Scelgo la parametrizzazione in modo che $S(\{ \alpha_{i}=0 \})=\mathbb{1}$.
Allora posso sempre scrivere:
$$
	S(\alpha)\equiv e^{ i\alpha Q },\quad \text{ con }Q^{\dagger}=Q \text{ e } \alpha \in \mathbb{R}
$$
$$
	S^{\dagger}(\alpha)=e^{ -i\alpha Q^{\dagger} }=e^{ -i\alpha Q }=S^{-1}(\alpha)
$$
Con $n$ parametri $\alpha_{i}$:
$$
	S(\alpha_{i})=\exp\left[ i\sum^n_{i=1} \alpha_{i}Q_{i} \right]
$$
Gli operatori $S(\alpha_{i})$ formano un gruppo di Lie, i suoi generatori $Q_{i}$ formano invece l'algebra del gruppo.
$Q=Q^{\dagger}$ è un'osservabile fisica. Se $S$ è una simmetria, allora $0=[H,S(\alpha)]=[H,e^{ i\alpha Q }]$.
$$
	\implies [H,Q]=0
$$
L'ultimo $\implies$ è evidente nel momento in cui vado a sviluppare in serie l'esponenziale.
$\implies$ l'osservabile $Q$ è conservata.

Quanto è restrittivo restringerci solo ad opearatori unitari?
La scelta di $S^{\dagger}=S^{-1}$ non risulta essere particolarmente restrittiva.
1. Gli operatori unitari preservano i prodotti scalari (e quindi conservano le probabilità)
$$
	\begin{cases}
	\ket{\alpha'} \equiv S\ket{\alpha}  \\
	\ket{\beta'} \equiv S\ket{\beta} 
	\end{cases}\implies \braket{ \beta' | \alpha' } =\bra{\beta} S^{\dagger}S\ket{\alpha} =\braket{ \beta | \alpha }  
$$
Esistono altri operatori che conservano le probabilità? Potenzialmente sì, perchè a me interessa che si conservi il quadrato del prodotto scalare (cioè il suo modulo) e mi andrebbe bene anche avere i nuovi prodotti scalari che differiscono per una fase. In realtà, il teorema di Eugene-Wigner dimostra che una fase libera non è davvero sufficiente e l'unica altra classe di operatori ammessi è quella degli operatori anti-unitari.

>[!abstract] Teorema di Eugene-Wigner
>Tutte le trasformazioni che preservano le probabilità sono rappresentate in $\mathcal{H}$ da operatori UNITARI oppure ANTI-UNITARI.
>$\bar{S}$ è aunti-unitario se:
>
>$$
>	\begin{cases}
>	\ket{\alpha'} \equiv \bar{S}\ket{\alpha}  \\
>	\ket{\beta} \equiv \bar{S}\ket{\beta} 
>	\end{cases}\implies \braket{ \beta' | \alpha' } =\bra{\beta} \bar{S}^{\dagger}\bar{S}\ket{\alpha} =\braket{ \alpha | \beta } =\braket{ \beta | \alpha }^* 
>$$

A questo punto sorge il dubbio sul fatto che operatori di questo tipo esistano o meno.
Gli operatori anti-unitari coinvolgono una complesso-coniugazione, e quasta (di solito)  includono l'inversione temporale.
Sotto $t\leftrightarrow-t\implies \vec{p}=-\vec{p},\quad \vec{x}=\vec{x}$. Cosa succede all'equazione di Shrödinger?
$$
	i\hbar \frac{d\psi}{dt}=H\psi=\left( \frac{|\vec{p}|^2}{2m}+V(\vec{r}) \right)\psi \overset{t\leftrightarrow -t}{\longrightarrow} -i\hbar \frac{d\psi}{dt}=H\psi
$$
L'equazione ha cambiato segno. La funzione d'onda che soddisfa l'equazione di Shrödinger con il segno invertito è proprio $\psi^*$.

#### Esempi ed applicazioni

1. Sistemi invarianti per traslazioni

Consideriamo l'operatore di traslazione $T(\vec{a})$, $\vec{a}\in \mathbb{R}^{3n}$ per $n$ particelle.
Il sistema è invariante per traslazioni se:
$$
	H'=T^{\dagger}(\vec{a})HT(\vec{a})=H\implies[T(\vec{a}),H]=0
$$
Ma $T(\vec{a})=\exp\left[ -\frac{i}{\hbar}\vec{a}\cdot \vec{p} \right]\implies[H,\vec{p}]=0$. Se le traslazioni sono una simmetria, alloa l'impulso $\vec{p}$ è conservato.
Per una sola particella:
$$
	H=\frac{|\vec{p}|^2}{2m}+V(\vec{r})\implies T^{\dagger}(\vec{a})HT(\vec{a})=\frac{|\vec{p}|^2}{2m}+V(\vec{r}+\vec{a})
$$
$$
	H=H' \iff V(\vec{r}+\vec{a})=V(\vec{r})
$$
Questo succede solo nel caso di particella libera. Esiste in realtà la possibilità di una simmetria non continua, bensì discreta, nei casi di potenziale periodico. Ho che l'uguaglianza è soddisfatta solo per alcuni valori di $\vec{a}$.

Per $n$ particelle mutualmente interagenti ma non soggette a forze esterne la situazione è più interessante:
$$
	H=\sum_{i} \frac{|\vec{p}_{i}|^2}{2m_{i}}+V(\vec{r}_{i}-\vec{r}_{j})
$$
$$
	H'=T^{\dagger}(\vec{a})HT(\vec{a})=\sum_{i=1} \frac{|\vec{p}_{i}|^2}{2m_{i}}+V[(\vec{r}_{i}+\vec{a})-(\vec{r}_{j}+\vec{a})]=H \implies \vec{p}_{tot} \text{ conservato}
$$
2. Sistemi invarianti per rotazioni
$$
	\mathcal{R}_{\hat{n}}(\alpha)\equiv \exp\left[ -\frac{i}{\hbar}\alpha \hat{n}\cdot \vec{L} \right]
$$
Se le rotazioni sono una simmetria:
$$
	H'=\mathcal{R}^{\dagger}_{\hat{n}}(\alpha)H\mathcal{R}_{\hat{n}}(\alpha)=H \implies[H, \mathcal{R}_{\hat{n}}(\alpha)]=0\implies[H,\vec{L}]=0
$$
Invarianza per rotazione $\iff$ conservazione di $\vec{L}$.

Per 1 particella:
$$
	H=\frac{|\vec{p}|^2}{2m}+V(\vec{r})\overset{\mathcal{R}_{\hat{n}}(\alpha)}{\longrightarrow} V(R_{n}\vec{r})+\frac{|\vec{p}'|^2}{2m}
$$
$$
	V(R_{n}\vec{r})=V(\vec{r})\iff V(\vec{r})=V(|\vec{r}|)
$$
Come cambia l'impulso?
$$
	[L_{i},|\vec{p}|^2]=\sum^3_{j=1}(p_{j}[L_{i},p_{j}]+[L_{i},p_{j}]p_{j})
$$
$$
	[L_{z},p_{x}]=[xp_{y}-yp_{x},p_{x}]=i\hbar p_{y}\implies[L_{i},p_{j}]=i\hbar\varepsilon_{ijk}p_{k}
$$
$$
	\implies[L_{i},|\vec{p}|^2]=2i\hbar\sum_{i,k}^3 (\varepsilon_{ijk}p_{j}p_{k})=0
$$
Perchè $\varepsilon_{ijk}$ è antisimmetrico mentre $p_{j}p_{k}$ è simmetrico.
$$
	\implies[\vec{L},H]=0 \text{ come atteso}
$$
e $\vec{L}$ è conservato nel tempo.

Avrei potuto fare la stessa cosa con l'operatore posizione:
$$
	[L_{i},x_{j}]= i\hbar\varepsilon_{ijk}x_{k}\implies[L_{i},|x|^2]=0
$$
Questa relazione di commutazione è la definizione di vettore. Un vettore è definito dal modo in cui si trasforma sotto il gruppo delle rotazioni.

A questo punto acquisisce senso differenziare tra vettori e scalari.
Chiamiamo operatori scalari tutti gli operatori $F:[L_{i},F]=0$, ad esempio $|\vec{p}|^2, |\vec{x}|^2, |\vec{L}|^2$.
Chiamiamo operatori vettoriali tutti gli operatori $V_{i}:[L_{i},V_{j}]=i\hbar\varepsilon_{ijk}V_{k}$.


### Potenziali periodici in $d=1$

Un potenziale periodico in $d=1$ è un potenziale tale che:
$$
	V(x+na_{0})=v(x), \quad \text{con } a_{0}=\text{passo reticolare}
$$
Per esempio, data $f(x)$ posso scrivere:
$$
	V(x)=\sum_{n=-\infty}^{+\infty} f(x+na_{0})
$$
Ad esempio $f(x)=\delta(x)$.
Nel caso di potenziali periodici l'Hamiltoniana è invariante sotto traslazioni di passi interi di $a_{0}$.



