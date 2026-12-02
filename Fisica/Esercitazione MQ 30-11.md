
Potenziali 3-d

### 1) potenziali con simmetria cubica
Iniziamo scrivendo l'Hamiltoniana del sistema.
$$
	H=\sum^3_{i=1}-\frac{\hbar^2}{2m} \frac{ \partial ^2 }{ \partial x_{i}^2 }+V(\vec{x}) 
$$
Le funzioni d'onda stazionarie sono:
$$
	\Psi_{n}(\vec{x},t)=\psi_{n}(\vec{x})\exp\left( -\frac{i}{\hbar}E_{n}t \right)
$$

#### 1.1) buca di potenziale cubica infinita
$$
	V(\vec{x})=\sum^3_{i=1} V_{i}(x_{i})
$$
con:
$$
	V_{i}(x_{i})=\begin{cases}
	\infty & |x_{i}|>a \\
	0 & |x_{i}|<a
	\end{cases}
$$
Determinare gli autostati dell'energia e i loro autovalori.
In questo caso è possibile scrivere la funzione d'onda in 3 dimensioni come il prodotto tra 3 funzioni unidimensionali (separazione variabili).
$$
	\psi(\vec{x})=\prod^3_{i=1}\psi_{i}(x_{i})
$$
dove:
$$
	-\frac{\hbar^2}{2m} \frac{d^2}{dx_{i}^2}\psi_{i}(x_{i})+V_{i}(x_{i})\psi(x_{i})=H_{i}\psi_{i}(x_{i})=E_{i}\psi(x_{i})
$$
Possiamo riscriverlo come:
$$
	H\psi=\left( \sum_{i}H_{i} \right)(\psi_{1}\psi_{2}\psi_{3})=(H_{1}\psi_{1})\psi_{2}\psi_{3}+(H_{2}\psi_{2})\psi_{1}\psi_{3}+(H_{3}\psi_{3})\psi_{1}\psi_{2}=\left( \sum^3_{i=1}E_{i} \right)\psi
$$
dove:
$$
	E_{i}=n_{i}^2 \frac{\pi^2\hbar^2}{8ma^2}
$$
sono gli autovalori dell'energia (noti dal caso unidimensionale).
$$
	E_{n_{1},n_{2},n_{3}}= \frac{\pi^2 \hbar^2}{8ma^2}(n_{1}^2+n_{2}^2+n_{3}^2)
$$
Inoltre:
$$
	\psi_{n_{1},n_{2},n_{3}}(\vec{x})=\psi_{n_{1}}(x_{1})\psi_{n_{2}}(x_{2})\psi_{n_{3}}(x_{3})
$$
Sempre dal caso unidimensionale sappiamo:
$$
	\psi_{n_{i}}(x_{i})=\begin{cases}
	\sqrt{ \frac{1}{a} } \sin\left( \frac{n_{i}\pi x_{i}}{2a} \right) & n_{i} \text{ pari} \\
	\sqrt{ \frac{1}{a} } \cos\left( \frac{n_{i}\pi x_{i}}{2a} \right) & n_{i} \text{ dispari} \\
	\end{cases}
$$

per la buca cubica determinare la degenerazione per i primi 20 livelli dell'energia.
$$
	\begin{cases}
	1 & E_{111}=3\frac{\pi^2 \hbar^2}{8ma^2} = 3E_{1} \\
	2 & E_{112}=E_{121}=E_{211}=6E_{1} \implies \text{degenerazione }3\\
	3 & E_{221}=E_{212}=E_{122}=9E_{1}\implies \text{degenerazione }3 \\
	\dots \\
	6 & E_{123}=E_{132}=\dots=14E_{1}\implies \text{degenerazione }6 \\
	\dots \\
	17 & E_{144}=E_{414}=E_{144}=E_{225}=E_{522}=E_{252}\implies \text{degenerazione }6
	\end{cases}
$$
Stati degeneri sono situati sull'ottante di una sfera

#### 1.3) Oscillatore armonico cubico

In questo caso il potenziale è:
$$
	V(\vec{x})=\sum^3_{i=1}V_{i}(x_{i})
$$
Con:
$$
	V_{i}(x_{i})= \frac{1}{2}m \omega^2 x_{i}^2
$$
Calcolare gli autostati di $H$ e i loro autovalori.
$$
	H_{i}=-\frac{\hbar^2}{2m} \frac{d^2}{dx^2_{i}}+\frac{1}{2}m\omega^2x_{i}^2
$$
In 1-D:
$$
	H_{i}\psi_{n_{i}}(x_{i})=\hbar \omega\left( n_{i}+\frac{1}{2} \right)\psi_{n_{i}}(x_{i})
$$
In 3-D:
$$
	H\psi_{n_{1},n_{2},n_{3}}(\vec{x})=\prod^3_{i=1}E_{n_{i}}\psi_{n_{i}}(x_{i})\implies E_{n_{1},n_{2},n_{3}}=\hbar \omega\left( n_{1}+n_{2}+n_{3}+\frac{3}{2} \right)
$$

### 2. Potenziali con simmetrie radiale
$$
	V(\vec{x})=V(r)
$$
$$
	\vec{x}=r(\sin \theta \cos \varphi,\sin \theta \sin \varphi, \cos \theta)
$$
$$
	r^2=x^2+y^2+z^2
$$
$$
\hat{H}=-\frac{\hbar^2}{2m}|\vec{\nabla}|^2+V(r)=\frac{1}{2m}\left( \hat{p}_{r}^2+\frac{1}{r^2}|\vec{L}|^2 \right)+V(r)=\hat{H}_{r}+\hat{H}_{Y}
$$
con:
$$
	\hat{p}_{r}=-i\hbar\left( \frac{ \partial  }{ \partial r } +\frac{1}{r} \right)\implies \bar{H}_{r}=-\frac{\hbar^2}{2m} \frac{1}{r^2}\frac{ \partial  }{ \partial r } \left( r^2 \frac{ \partial  }{ \partial r } \right)+V(r)
$$
e:
$$
	\hat{H}_{Y}=\frac{1}{2mr^2}|\vec{L}|^2
$$
La separazione dell'Hamiltoniana implica che:
$$
	\psi(\vec{x})=\psi(r,\theta,\varphi)=R(r)Y(\theta,\varphi)
$$
$$
	H\psi=(H_{r}R)Y+R(H_{Y}Y)=ERY
$$
gli autostati del momento angolare sono le armoniche sferiche:
$$
	Y_{lm}(\theta,\varphi)
$$
e:
$$
	H_{Y}Y_{lm}=\frac{\hbar^2l(l+1)}{2mr^2}Y_{lm}
$$
e arriviamo all'equazione di Shrödinger radiale:
$$
	\left( H_{r}+\frac{\hbar^2l(l+1)}{2mr^2} \right)R=ER
$$
#### 2.1 particella libera
$$
	V(r)=0
$$
è utile definire $u(r)=rR(r)$:
$$
	\implies\left( -\frac{\hbar^2}{2m} \frac{d^2}{dr^2}+\frac{\hbar^2l(l+1)}{2mr^2}-E \right)u=0
$$
con $u\equiv u_{l}$.
Per $l=0$
 dobbiamo risolvere:
$$
	\left(- \frac{\hbar^2}{2m} \frac{d^2}{dr^2}-E \right)u_{0}=0
 $$
 $$
	\implies u_{0}(r)=A\sin(kr)+B\cos(kr)
 $$
 con $k=\sqrt{ \frac{2mE}{\hbar^2} }$.
$$
	R_{0}=\frac{u_{0}(r)}{r}
 $$
 $$
	\implies R_{0}(r)\overset{r\to{0}}{\to} \frac{Akr+B}{r}+o(r)
 $$
 Perchè $R_{0}$ sia finita per $r\to{0}$ devo avere $B=0$, dunque:
 $$
	u_{0}(r)=A\sin(kr)
 $$
 per $l>0$ dobbiamo introdurre le funzioni di Bessel sferiche.

C'è un esercizio in più da fare a casa.

### Momento Angolare

#### Riepilogo

Gli autostati di $\vec{L}$ in 3-D posso essere scelti $\ket{l,m}$ dove:
$$
	L_{z}\ket{l,m} =\hbar m \ket{l,m} 
$$
$$
	L^2\ket{l,m} =\hbar^2l(l+1)\ket{l,m} 
$$
$$
	[L_{z},L^2]=0
$$
$$
	[L_{x},L_{y}]=i\hbar L_{z}
$$
$$
	L_{\pm} = L_{x}\pm iL_{y}
$$
$$
	L_{\pm}\ket{l,m} =\hbar \sqrt{ l(l+1)-m(m\pm1) }\, \ket{l,m\pm 1} 
$$
Possiamo rappresentare gli operatori in termini di matrice:
$$
	\bra{l,m'} L_{z}\ket{l,m} =[L_{z}]_{m',m} 
$$
per la base lungo l'asse $z$:
$$
	[L_{z}]_{m',m}=\hbar m \delta_{m'm}
$$
Esempio: $l=1\implies m=1,0,-1$:
$$
	L_{z}=\hbar\begin{pmatrix}
	1 & 0 & 0 \\
	0 & 0 & 0 \\
	0 & 0 & -1
	\end{pmatrix}
$$
L'operatore $L_{+}$ ha elementi di matrice:
$$
	\bra{lm'} L_{+} \ket{lm} =[L_{+}]_{m'm}=\hbar \sqrt{ l(l+1)-m(m+1) }\delta_{m'(m+1)}
$$
$$
	\implies L_{+}=\hbar \begin{pmatrix}
	0 & \sqrt{ 2 } & 0 \\
	0 & 0 & \sqrt{ 2 } \\
	0 & 0 & 0
	\end{pmatrix}
$$
#### Esercizio da esame di marzo 2018

Un elettrone si trova in uno stato descritto dallo spinore 
$$
	\chi=\begin{pmatrix}
	\alpha \\
	\beta
	\end{pmatrix}
$$
con $\alpha, \beta$ $\in \mathbb{R}$.
Il valore medio $\braket{ S_{z} }_{\chi}=\frac{\hbar}{2}$.
SPINORE = funzione d'onda per lo spin.

a) Dopo aver trovato il valore esplicito di $\alpha$ e $\beta$, determinare la probabilità di ottenere il valore $\frac{\hbar}{2}$ se si misura lo spin della particella lungo l'asse $x$.
b) Se l'elettrone viene immerso in un campo magnetico costante di intensità $B$ lungo l'asse $x$. Il sistema sarà descritto dall'Hamiltoniana 
$$
	H=-\mu \vec{B}\cdot \vec{S}
$$
per una costante $\mu$, spin $\vec{S}$ e campo $\vec{B}$.

A tempo $t=0$ si trova la particella nello stato indicato dal punto (a), trovare la forma dello stato ad un tempo generico $t>0$ generico.

Formule utili:
$$
	\sigma_{x}=\begin{pmatrix}
	0 & 1 \\
	1 & 0
	\end{pmatrix} \quad \sigma_{y}=\begin{pmatrix}
	0 & -i \\
	i & 0
	\end{pmatrix}\quad \sigma_{z}=\begin{pmatrix}
	1 & 0 \\
	0 & -1
	\end{pmatrix}\quad \vec{S}=\frac{\hbar}{2}\vec{\sigma}
$$

Soluzione:

a) Sappiamo che $\langle S_{z} \rangle_{\chi}=\frac{\hbar}{2}$ e che $\chi$ debba essere normalizzato ($|\chi|^2=1$).
Ho dunque 2 condizioni:
$$
	\begin{cases}
	\alpha^2+\beta^2=1 \\
	\chi^{\dagger}S_{z}\chi = \langle S_{z} \rangle _{\chi}
	\end{cases}
$$
La seconda condizione equivale a dire:
$$
	\frac{\hbar}{2} \begin{pmatrix}
	\alpha & \beta
	\end{pmatrix}\begin{pmatrix}
	1 & 0 \\
	0 & -1
	\end{pmatrix}\begin{pmatrix}
	\alpha \\
	\beta
	\end{pmatrix}\implies \frac{\hbar}{2}(\alpha^2-\beta^2)=\frac{\hbar}{2}
$$
$$
	\begin{cases}
	\alpha^2+\beta^2=1 \\
	\alpha^2-\beta^2=1
	\end{cases}
$$
Questo è possibile se e solo se $\alpha^2=1$, cioè $\alpha=\pm1$ e $\beta=0$.
La fase totale è ininfluente sulla misura fisica, dunque posso fissare:
$$
	\alpha=1
$$
Per determinare la probabilità di una misura lungo l'asse $x$ dobbiamo esprimere $\chi$ in termini degli autostati di $S_{x}$.
$$
	\chi=a\chi_{x+}+b\chi_{x-} 
$$
dove:
$$
	S_{x}\chi_{x\pm}=\pm \frac{\hbar}{2}\chi_{\pm} \quad (*)
$$
$$
	P\left( S_{x}=\frac{\hbar}{2} \right)=|a|^2
$$
Le componenti di $\chi_{x\pm}=\begin{pmatrix}a_{\pm} \\  b_{\pm}\end{pmatrix}$
Da $(*)$ vediamo che:
$$
	b_{\pm}=\pm a_{\pm}\implies \chi_{x\pm}=a_{\pm} \begin{pmatrix}
	1 \\
	\pm_{1}
	\end{pmatrix}
$$
Gli autostati sono ortonormali, allora $a_{+}=a_{-}= \frac{1}{\sqrt{ 2 }}$.
$$
	\chi=\begin{pmatrix}
	1 \\
	0
	\end{pmatrix}=a \frac{1}{\sqrt{ 2 }} \begin{pmatrix}
	1 \\
	1
	\end{pmatrix}+b \frac{1}{\sqrt{ 2 }} \begin{pmatrix}
	 1 \\
	 -1 
	\end{pmatrix} \implies(a+b) \frac{1}{\sqrt{ 2 }}=1\implies a=b
$$
ulteriormente:
$$
	(a-b) \frac{1}{\sqrt{ 2 }}=0 \implies a= \frac{1}{\sqrt{ 2 }}
$$
e $P\left( S_{x}=\frac{\hbar}{2} \right)= \frac{1}{2}$.


b) sappiamo dal punto prima che lo stato al tempo $t=0$ è $\chi=\begin{pmatrix}1 \\  0\end{pmatrix}$.
Dobbiamo trovare lo stato per $t>0$ generico, per un elettrone immerso in un campo magnetico costante (lungo l'asse $x$):
$$
	H=-\mu \vec{S}\cdot \vec{B}
$$
Soluzione:
Iniziamo scrivendo la matrice di pauli:
$$
	\sigma_{x}=\begin{pmatrix}
	0 & 1 \\
	1 & 0
	\end{pmatrix}
$$
Abbiamo visto che gli autostati di $S_{x}$ sono:
$$
	\chi_{x+}= \frac{1}{\sqrt{ 2 }}\begin{pmatrix}
	1 \\
	1
	\end{pmatrix} \quad \chi_{x-}=\frac{1}{\sqrt{ 2 }}\begin{pmatrix}
	1 \\
	-1
	\end{pmatrix}
$$
e:
$$
	\chi=\begin{pmatrix}
	1 \\
	0
	\end{pmatrix} = \frac{1}{\sqrt{ 2 }}(\chi_{x+}+\chi_{x-})
$$
$$
	\vec{S}\cdot \vec{B}=BS_{x}\implies H=-\frac{\mu \hbar}{2} B\sigma_{x}
$$
Quindi gli autovalori dell'energia sono:
$$
	E_{\pm}=\mp \mu B \frac{\hbar}{2}
$$
$$
	\chi(t)= \frac{1}{\sqrt{ 2 }}\left( \exp\left( -\frac{i}{\hbar}E_{+}t \right)\chi_{x+}+\exp\left( -\frac{i}{\hbar}E_{-}t \right)\chi_{x-} \right)
$$
Definiamo $\omega=\frac{\mu B}{2}$.
$$
	\chi(t)= \frac{1}{2} \left(e^{ i\omega t }\begin{pmatrix}
	1 \\
	1
	\end{pmatrix}+e^{ -i\omega t }\begin{pmatrix}
	1 \\
	-1
	\end{pmatrix}\right)=\begin{pmatrix}
	\cos \omega t \\
	i \sin \omega t
	\end{pmatrix}
$$
