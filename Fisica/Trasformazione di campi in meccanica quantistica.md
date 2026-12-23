**Essenziali:** [[Trasformazioni di campi scalari classici]], [[Trasformazione di campi vettoriali classici]], [[Algebra del momento angolare]]

Come si applica lo studio di trasformazioni di campi scalari e vettoriali alla meccanica quantistica?

In MQ le funzioni d'onda che abbiamo incontrato fin'ora si comportano come campi scalari

1. Traslazioni ($d=1$):
$$
	\psi'(x)=T(a)\psi(x)=e^{ -a \frac{d}{dx} }\psi(x)=e^{ -\frac{i}{\hbar}a\hat{p}_{x} }\psi(x)
$$
   E l'operatore impulso è il generatore infinitesimo delle traslazioni.
   Generalizzando a $d=3$ abbiamo invece:
$$
	\psi'(\vec{r})=T(\vec{a})\psi(\vec{r})=e^{ -\frac{i}{\hbar}\vec{a}\cdot \vec{p} }\psi(\vec{r})\quad \text{ con } \quad \vec{p}=-i\hbar \vec{\nabla}
$$
2. Rotazioni (attorno all'asse $z$):
$$
   	\psi'(r,\theta,\varphi)=\mathcal{R}_{z}(\delta \varphi)\psi(r,\theta,\varphi)=e^{ -\delta \varphi \frac{ \partial  }{ \partial \varphi }  }\psi(r,\theta,\varphi)=\exp\left[ -\frac{i}{\hbar}\delta \varphi\, L_{z} \right]\psi(r,\theta,\varphi)
   $$
   Cioè il momento angolare è il generatore infinitesimo delle rotazioni
   Posso riscriverlo anche come:
$$
	\psi'(r,\theta,\varphi)=\exp\left[ -\frac{i}{\hbar} \delta \varphi\, \hat{n}_{z}\cdot \vec{L} \right]\psi
   $$
   In generale per una rotazione di un angolo $\delta \varphi$ attorno ad un asse generico caratterizzato da un versore $\vec{n}$:
   $$
	\psi'(r,\theta,\varphi)=e^{ -\frac{i}{\hbar} \delta \varphi \,\hat{n}\cdot \vec{L} }\psi(r,\theta,\varphi)
   $$
In meccanica quantistica possono esistere dei campi vettoriali? Delle funzioni d'onda multicomponenti $\vec{\psi}$? La risposta a questa domanda ha natura empirica ed è affermativa.

Se esistono $\psi$ a molte componenti $\psi_{\alpha}$:
$$
\psi'_{\alpha}(r,\theta,\varphi)=\exp\left[ -\frac{i}{\hbar}\delta \varphi\, \vec{n}\cdot \vec{L} \right]\left( \exp\left[ -\frac{i}{\hbar}\delta \varphi\,\vec{n}\cdot \vec{S} \right] \right)_{\alpha \beta}\psi_{\beta}(r,\theta,\varphi)
$$
Dall'algebra del momento angolare:
$$
	[L_{i},L_{j}]=i\hbar \varepsilon_{ijk}L_{k}
$$
deduciamo che:
$$
	[S_{i},S_{j}]=i\hbar\varepsilon_{ijk}S_{k}
$$
Con $S_{i}$ matrici (a differenza di $L_{i}$ che sono operatori differenziali). ($\vec{n}\cdot \vec{S} \cong r_{z}$)
Queste matrici esistono per ogni $d$ e sono le matrici $(2j+1)\times(2j+1)$ che abbiamo già trovato per $j=0, \frac{1}{2}, 1, \frac{3}{2}, ecc\dots$.
$j$ è ciò che chiamiamo spin.
Complessivamente il generatore delle rotazioni nel caso di funzione d'onda multicomponenti è il momento angolare totale:
$$
	\vec{J}=\vec{L}+\vec{S}
$$
Composto dal momento angolare orbitale e dallo spin.
**OSS:** dall'algebra del momento angolare abbiamo trovato 2 osservabili $L^2$ ed $L_{z}$ i cui autovalori dipendevano da due numeri quantici diversi. L'algebra di $L$ è la stessa di $S$ dunque le osservabili $S^2$ e $S_{z}$ sono osservabili tra loro comptibili.

#### Spin semi-intero

Il caso (ad esempio) di SPIN $\frac{1}{2}$ ($j= \frac{1}{2}$, $2j+1=2$) non ha equivalente classico perchè necessita del piano complesso (questo vale più in generale nel caso di spin semi-intero.)
$$
	\sigma_{x}=\begin{pmatrix}
	0 & 1 \\
	1 & 0
	\end{pmatrix} \quad \sigma_{y}=\begin{pmatrix}
	0 & -i \\
	i & 0
	\end{pmatrix} \quad \sigma_{z}=\begin{pmatrix}
	1 & 0 \\
	0 & -1
	\end{pmatrix}
$$
E otteniamo:
$$
	S_{i}\equiv \frac{\hbar}{2} \sigma_{i} \implies[S_{i},S_{j}]=i\hbar \varepsilon_{ijk} S_{k}
$$
$$
	S^2 \equiv S_{x}^2+S_{y}^2+S_{z}^2= \frac{3}{4} \hbar^2 \mathbb{1}
$$

Quali sono i problemi in meccanica classica?
- Sono matrici complesse, dunque quete rappresentazioni di $\vec{J}$ non sono utilizzabili in MC
- Una rotazione di $2\pi$ attorno a un asse produce un cambio di segno
$$
	\begin{aligned}
	R^{1/2}_{z}(2\pi):\quad \begin{pmatrix}
	\psi_{1} \\
	\psi_{2}
	\end{pmatrix}\to \begin{pmatrix}
	\psi_{1}' \\
	\psi_{2}'
	\end{pmatrix}&=\underbrace{R_{z}^{1/2}}_{e^{ -i/\hbar \, 2\pi S_{z}}} (2\pi)\begin{pmatrix}
	\psi_{1} \\
	\psi_{2}
	\end{pmatrix}= \\
	&=e^{ -i\pi \sigma_{z} }\left[ \psi_{1}\begin{pmatrix}
	1 \\
	0
	\end{pmatrix}+\psi_{2}\begin{pmatrix}
	0 \\
	1
	\end{pmatrix} \right] = \\
	&= e^{ -i\pi }\psi_{1}\begin{pmatrix}
	1 \\
	0
	\end{pmatrix}+e^{ i\pi }\psi_{2} \begin{pmatrix}
	0 \\
	1
	\end{pmatrix}=-\begin{pmatrix}
	\psi_{1} \\
	\psi_{2}
	\end{pmatrix}
	\end{aligned}
  $$
  Questa funzione d'onda rappresenta lo stesso STATO FISICO di $\begin{pmatrix}\psi_{1} \\  \psi_{2}\end{pmatrix}$
Perchè in questo caso ci accolliamo l'ambiguità di segno ma per $m$ no?
Posso accettare un armonica sferica della forma $Y_{\frac{1}{2}}^m$?
Consideriamo ad esempio:
$$
	Y_{\frac{1}{2}}^{\frac{1}{2}}\sim e^{ i\varphi/ 2}
$$
Cosa succede quando entra in gioco anche $\theta$?
$$
	Y_{l}^{-l} \sim (\sin \theta)^l e^{ -il\varphi }
$$
E ho che:
$$
	Y^{-\frac{1}{2}}_{\frac{1}{2}} \sim \sqrt{ \sin \theta }e^{ -i\varphi/2 }
$$
E so che $L_{+}Y^{-\frac{1}{2}}_{\frac{1}{2}}\to Y^{\frac{1}{2}}_{{\frac{1}{2}}}$.
Ricostruindo $Y^{\frac{1}{2}}_{\frac{1}{2}}$ in questo modo otteniamo un risultato diverso da quello che otteniamo costruendo l'armonica da 0. Non è possibile costruire uno spettro coerente.

**Lezione Associata:** [[10. Leggi di Trasformazione, quantità conservate e Spin]]