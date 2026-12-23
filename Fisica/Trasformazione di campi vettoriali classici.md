**Essenziale:** [[Trasformazioni di campi scalari classici]]

Cosa succede quando al posto di campi scalari vado a trasformare campi scalari??
Il modo più funzionale di studiare il caso dei campi vettoriali è quello di studiare un esempio:
Cosa succede con campi vettoriali?
Studiamo un esempio:
$$
	\begin{cases}
	A_{x}(x,y,z)=y \\
	A_{y}(x,y,z)=0 \\
	A_{z}(x,y,z)=0
	\end{cases}
$$
![[Pasted image 20261125090201.png|320]]

Cosa succede se provo ad applicargli una rotazione?
$$
	\begin{cases}
	x=x' \cos \varphi-y'\sin \varphi \\
	y=x'\sin \varphi+y'\cos \varphi \\
	z=z'
	\end{cases}
$$
Il campo vettoriale diventa:
$$
\begin{cases}
A_{x}=x'\sin \varphi+y'\cos \varphi \\
A_{y}=0 \\
A_{z}=0
\end{cases}
$$
Analogamente a quanto fatto prima, devo identificare il nuovo vettore con il vecchio.
Per un vettore, una rotazione non modifica solo le coordinate ma mescola anche le componenti.
In particolare troviamo:
$$
	\begin{cases}
	A'_{x}=A_{x}\cos \varphi+A_{y}\sin \varphi=x'\sin \varphi \cos \varphi+y'^2\cos^2 \varphi \\
	A'_{y}=-A_{x}\sin \varphi+A_{y}\cos \varphi=-x'\sin^2\varphi-y'\sin \varphi \cos \varphi  \\
	A'_{z}=A_{z}=0
	\end{cases}
$$
verifichiamo che questo abbia senso.
Prendiamo ad esempio una rotazione di $\frac{\pi}{2}$ e $\pi$.
![[Pasted image 20261125090953.png]]
La "freccia fisica" resta invariata.
$$
	\begin{cases}
	\varphi'(\vec{x}')=\varphi(\vec{x}) \\
	\vec{A}'(\vec{x}')=\vec{A}(\vec{x})
	\end{cases}
$$
Cerchiamo la trasformazione infinitesima
$$
	\vec{A}'(\vec{x})=\begin{pmatrix}
	x\sin \varphi \cos \varphi+y\cos^2\varphi \\
	-x\sin^2\varphi-y\sin \varphi \cos \varphi \\
	0 
	\end{pmatrix}\underset{\varphi\to{0}}{\to} \begin{pmatrix}
	\varphi x+y \\
	-\varphi y \\
	0
	\end{pmatrix}
$$
Dunque:
$$
	\delta \vec{A}(\vec{x})\equiv\vec{A}'(\vec{x})-\vec{A}(\vec{x})=\varphi \begin{pmatrix}
	x \\
	-y \\
	0
	\end{pmatrix}=\delta_{1} \vec{A}+\delta_{2} \vec{A}
$$
con:
$$
	\delta_{1}\vec{A}=\varphi(x\partial_{y}-y \partial_{x})\vec{A}=\varphi(x \partial_{y}-y\partial_{x})\begin{pmatrix}
	y \\
	0 \\
	0
	\end{pmatrix}=\varphi \begin{pmatrix}
	x \\
	0 \\
	0
	\end{pmatrix}
$$
$$
	\delta_{2}\vec{A}=\varphi r_{z}\vec{A}=\varphi \begin{pmatrix}
	0 & 1 & 0 \\
	-1 & 0 & 0 \\
	0 & 0 & 0
	\end{pmatrix}\begin{pmatrix}
	y \\
	0 \\
	0
	\end{pmatrix}=\varphi \begin{pmatrix}
	0 \\
	-y \\
	0
	\end{pmatrix}
$$
Possiamo quindi riscrivere ulteriormente:
$$
	\delta \vec{A}(\vec{x})=\varphi\left( \frac{ \partial  }{ \partial \varphi } +r_{z} \right)\vec{A}(\vec{x})
$$
In maniera analoga al caso scalare l'operatore risulta dunque:
$$
	\mathcal{R_{z}}=\exp\left[ \delta \varphi \frac{ \partial  }{ \partial \varphi }  \right](\exp[\delta \varphi\, r_{z}])
$$
$\frac{ \partial  }{ \partial \varphi }$ è il momento angolare, invece $r_{z}$ è ciò che chiameremo Spin.
$\frac{ \partial  }{ \partial \varphi }$ mi dice come si traformano le coordinate sotto rotazioni, mentre $r_{z}$ mi dice come si trasforma il campo.
Osservazione, questo esiste anche in Meccanica Classica!
Servono a rappresentare oggetti con trasformazioni non banali sotto gruppo delle rotazioni. Ciò che è esclusivo della meccanica quantistica è la possibilità di avere valori di $j$ seminiteri e quantizzati.

**Lezione Associata:** [[10. Leggi di Trasformazione, quantità conservate e Spin]]