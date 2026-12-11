
### Matrice densità

Si tratta di un formalismo che permette la descrizione fisica di stati in cui dobbiamo descrivere insiemi statistici di stati misti

#### Matrice densità per stati puri

Un vettore di stato $\ket{\psi}$ nel suo spazio di Hilber $\mathcal{H}$ scomposto in una base ortonormale si può scrivere come:
$$
	\ket{\psi} = \sum_{i} a_{i} \ket{u_{i}} 
$$
dove $\braket{ u_{i} | u_{i} }=\delta_{ij}$ e $\ket{\psi}$ è normalizzato.
$$
	\braket{ \psi | \psi } =\sum_{i,j}a^*_{i}a_{j}\braket{ u_{i} | u_{j} } =\sum_{i} |a_{i}|^2=1
$$
In generale lo stato $\ket{\psi}$ dipende dal tempo,
$$
	\ket{\psi(t)} =\sum_{i}a_{i}(t)\ket{u_{i}} 
$$
Possiamo riscrivere lo stato in notazione vettoriale:
$$
	\ket{\psi} = \begin{pmatrix}
	a_{1} \\
	a_{2} \\
	. \\
	. \\
	.
	\end{pmatrix}
$$
La Matrice Densità per uno stato puro (come quello appena descritto) è un operatore Hermitiano.
$$
	\hat{\rho}(t)=\ket{\psi(t)} \bra{\psi(t)} 
$$
Questo operatore ha come elementi di matrice:
$$
	\rho_{mn}=\bra{u_{m}} \hat{\rho}\ket{u_{n}} =\braket{ u_{m} | \psi } \braket{ \psi | u_{n} } =a_{m}a_{n}^*
$$
Ad esempio, considerando uno stato di Hilbert bidimensionale:
$$
	\ket{\psi} = \begin{pmatrix}
	a_{1} \\
	a_{2}
	\end{pmatrix} \qquad \rho=\begin{pmatrix}
	|a_{1}|^2 & a_{1}a_{2}^* \\
	a_{1}^*a_{2} & |a_{2}|^2
	\end{pmatrix}
$$
Essendo $\ket{\psi}$ normalizzato, otteniamo subito questa comoda proprietà:
$$
	(1)\qquad\text{Tr}(\rho)=\sum_{i}|a_{i}|^2=1
$$
Il valore medio di un operatore $\hat{Q}$ (Hermitiano) è:
$$
	\langle Q \rangle _{\psi}=\bra{\psi} Q\ket{\psi} = \sum_{ij}a_{i}^* \bra{u_{i}} \hat{Q} \ket{u_{j}} a_{j} =\sum_{ij} \rho_{ji} Q_{ij} 
$$
Possiamo riscrivere questa sommatoria in termini di operazione matriciale in questo modo:
$$
	(2)\qquad\langle Q \rangle _{\psi} = \text{tr}(\rho Q)
$$
Applichiamo subito quanto discusso in un esercizio.

##### Esercizio 1.1
Mostra che l'evoluzione dal tempo per $\hat{\rho}$ è data da:
$$
	(3) \qquad \frac{ \partial  }{ \partial t } \hat{\rho}(t)=-\frac{i}{\hbar}[\hat{H}, \hat{\rho}(t)]
$$
##### Esercizio 1.2
Mostra che la matrice densità è una matrice semidefinita positiva $(4)$.

Prima di risolvere gli esercizi scriviamo ancora una proprietà della matrice densità.

Se rappresenta uno stato puro $\hat{\rho}$ è una matrice **idempotente** cioè:
$$
	(5)\qquad \rho^2=\ket{\psi} \braket{ \psi | \psi } \bra{\psi} =\ket{\psi} \bra{\psi} = \rho
$$
Cioè $\text{tr}(\rho^2)=\text{tr}(\rho)=1$.


Soluzione dell'esercizio 1.1
L'equazione di Shrödinger:
$$
	i\hbar \frac{ \partial  }{ \partial t } \ket{\psi} = \bar{H} \ket{\psi} 
$$
$$
	\implies -i\hbar \frac{ \partial  }{ \partial t } \bra{\psi} = \bra{\psi} \hat{H} \quad\text{perchè } H= H^{\dagger}
	
$$
$$
	\implies \frac{ \partial  }{ \partial t } \hat{\rho} = \frac{ \partial  }{ \partial t } (\ket{\psi} \bra{\psi} )=\left( \frac{ \partial  }{ \partial t } \ket{\psi}  \right)\bra{\psi} +\ket{\psi} \left( \frac{ \partial  }{ \partial t } \bra{\psi}  \right)=-\frac{i}{\hbar}\hat{H}\ket{\psi} \bra{\psi} +\frac{i}{\hbar}\ket{\psi} \bra{\psi} \hat{H}
$$
$$
	\implies \frac{ \partial \hat{\rho} }{ \partial t } =-i\hbar [\hat{H},\hat{\rho}]
$$


Soluzione dell'esercizio 1.2

Gli elementi diagonali di $\rho$: $\rho_{ii}=|a_{i}|^2 > 0$.
Per gli elementi fuori dalla diagonale prendiamo uno stato generale:
$$
	\ket{\phi} =\sum_{i}b_{i}\ket{u_{i}} 
$$
$$
	\langle \hat{\rho} \rangle _{\phi}= \bra{\phi} \hat{\rho}\ket{\phi} = \braket{ \phi | \psi } \braket{ \psi | \phi } = |\braket{ \phi | \psi } |^2 > 0
$$

#### Matrice densità per stati misti

Uno stato misto è un insieme statistico di stati puri
$$
	\hat{\rho}=\sum_{i} \rho_{i}\hat{\rho}_{i}
$$
dove $\rho_{i}$ sono probabilità $\rho_{i}\in \mathbb{R}$ con $0\leq \rho_{i}\leq 1$ e $\sum_{i} \rho_{i}=1$.
Dove $\hat{\rho}_{i}$ sono matrici densità per stati puri. Cioè:
$$
	\hat{\rho}_{i}= \ket{\psi_{i}} \bra{\psi_{i}} 
$$
Che soddisfa tutte le proprietà di prima.

Procediamo nuovamente con alcuni esercizi:
##### Esercizio 2.1

Mostra che $\text{Tr}(\hat{\rho})=1$ per lo stato misto $\hat{\rho}$.
$$
	\text{Tr}(\hat{\rho})= \text{Tr}\left( \sum_{i}\rho_{i}\hat{\rho}_{i} \right)=\sum_{i} \rho_{i} \text{Tr}(\hat{\rho}_{i})=\sum_{i}\rho_{i}=1
$$
##### Esercizio 2.2

Mostra che questa definizione di $\hat{\rho}$ per uno stato misto è un operatore Hermitiano.
Poichè $\rho_{i} \in \mathbb{R}$ e $\hat{\rho}_{i}$ sono Hermitiane, $\hat{\rho}$ è Hermitiana.

##### Esercizio 2.3

Mostra che $\hat{\rho}$ soddisfa la stessa equazione di  $\hat{\rho}_{i}$ per la propria evoluzione temporale.
$\hat{\rho}$ è lineare in $\hat{\rho}_{i}\implies$ $\frac{ \partial \hat{\rho} }{ \partial t }=-\frac{i}{\hbar}[\hat{H},\hat{\rho}]$.

##### Esercizio 2.4

Mostra che $\text{Tr}(\rho^2)\leq 1$.
$$
	\hat{\rho}^2 = \left( \sum_{i}\rho_{i}\hat{\rho}_{i} \right)\left( \sum_{j} \rho_{j} \hat{\rho}_{j}  \right) = \sum_{ij} \rho_{i}\rho_{j} \ket{\psi_{i}} \braket{ \psi_{i} | \psi_{j} } \bra{\psi_{j}} \neq \hat{\rho}
$$
Per quel che riguarda la traccia:
$$
	\text{Tr}(\hat{\rho})=\sum_{ij} \rho_{i}\rho_{j}\text{Tr}(\ket{\psi_{i}} \braket{ \psi_{i} | \psi_{j} } \bra{\psi_{j}} )=\sum_{ij}\rho_{i}\rho_{j}\braket{ \psi_{i} | \psi_{j} } \braket{ \psi_{j} | \psi_{i} } =\sum_{ij}\rho_{i}\rho_{j}|\braket{ \psi_{i} | \psi_{j} } |^2
$$
A questo punto ricordiamo la disuguaglianza di Schwartz.
$$
	\text{Tr}(\hat{\rho}^2)\leq \sum_{ij} \rho_{i} \rho_{j} \braket{ \psi_{i} | \psi_{i} } \braket{ \psi_{j} | \psi_{j} } =\sum_{ij} \rho_{i}\rho_{j}=1
$$
Quindi possiamo definire stati misti e stati puri dicendo che:
- Un sistema è in uno stato puro se $\text{Tr}(\rho^2)=1$.
- Un sistema è in uno stato misto se $\text{Tr}(\rho^2)< 1$.

##### Esercizio 2.5

Consideriamo un sistema con momento angolare $j=1$, (quindi 3 valori di $J_{z}$, $m_{j}=1,0,-1$).
Il sistema è descritto per la matrice densità:
$$
	\hat{\rho}(0)= \frac{1}{4}\begin{pmatrix}
	2 & 1 & 1 \\
	1 & 1 & 0 \\
	1 & 0 & 1
	\end{pmatrix}
$$
Mostra che $\hat{\rho}$ è una matrice densità valida e se può rappresentare uno stato misto o uno stato puro.
Calcolare a questo punto il valore medio di $J_{z}$ e calcolare la deviazione standard nei valori misurati di $J_{z}$.

**Soluzione**:

$\text{Tr}(\hat{\rho})=1$ e $\hat{\rho}$ è una matrice reale e $\hat{\rho}^T=\hat{\rho}$, dunque è Hermitiana.
Verifichiamo che $\hat{\rho}$ sia definita positiva.
Scegliamo uno stato qualunque:
$$
	\ket{\phi} = \begin{pmatrix}
	\alpha \\
	\beta \\
	\gamma
	\end{pmatrix}
$$
$$
	\bra{\phi} \hat{\rho} \ket{\phi} = \underbrace{2|\alpha|^2+|\beta^2|+|\gamma|^2+2\mathrm{Re}(\alpha^*\beta)+2\mathrm{Re}(\alpha^*\gamma)}_{|\alpha+\beta|^2+|\alpha+\gamma|^2\geq 0}\geq0
$$
se $\alpha,\beta,\gamma \neq 0$.
Dnque si tratta di una matrice densità, ulteriormente:
(Fai a casa il conto successivo)
$$
	\text{Tr}(\hat{\rho}^2)= \frac{5}{8} <1
$$
Calcoliamo ora il valore medio di $J_{z}$.
$$
	\langle J_{z} \rangle _{\rho}=\text{Tr}(\rho J_{z}),\qquad J_{z}=\begin{pmatrix}
	1 & 0 & 0 \\
	0 & 0 & 0 \\
	0 & 0 & -1
	\end{pmatrix}
$$
$$
	\text{Tr}(\rho J_{z})= \frac{1}{4}
$$
Calcoliamo la deviazione standard:
$$
	\sigma_{J_{z}}=\sqrt{ \langle J_{z}^2 \rangle _{\rho}-\langle J_{z} \rangle _{\rho}^2 }=\sqrt{ \frac{3}{4}-\frac{1}{16} }=\sqrt{ \frac{11}{16} }=\frac{\sqrt{ 11 }}{4}
$$


#### Evoluzione temporale per matrici identità

Abbiamo visto che:
$$
	\frac{ \partial  }{ \partial t } \hat{\rho}(t)=-\frac{i}{\hbar} [\hat{H},\hat{\rho}(t)]
$$
Una soluzione generale di questa equazione è:
$$
	\hat{\rho}(t)=\exp\left( -\frac{i}{\hbar}\hat{H}t \right)\hat{\rho}(0)\exp\left( \frac{i}{\hbar}\hat{H}t \right)
$$
si può facilmente verificare:
$$
	\frac{ \partial \hat{\rho} }{ \partial t } = -\frac{i}{\hbar}\hat{H} \exp\left( -\frac{i}{\hbar}\hat{H}t \right)\hat{\rho}(0)\exp\left( \frac{i}{\hbar}\hat{H}t \right)+\exp\left( -\frac{i}{\hbar}\hat{H}t \right)\hat{\rho}(0) \left( \frac{i}{\hbar}\hat{H}\exp\left( \frac{i}{\hbar}\hat{H} \right) \right)
$$
L'Hamlitoniana commuta con l'esponenziale, quindi:
$$
	\dots= -\frac{i}{\hbar}\hat{H}\hat{\rho}(t)+\frac{i}{\hbar}\hat{\rho}(t)\hat{H}=-\frac{i}{\hbar} [\hat{H},\hat{\rho}]
$$

##### Esercizio da esame passato

Un sistema è descritto da uno spazio di Hilbert bidimensionale che è caratterizzato per tempo $t=0$ dalla matrice densità:
$$
	\hat{\rho}= p \ket{1} \bra{1}+(1-p)\ket{2} \bra{2}   
$$
l'Hamiltoniana del sistema (in questa base) è:
$$
	H=\begin{pmatrix}
	E_{1} & \omega \\
	\omega & E_{2}
	\end{pmatrix}
$$
dove $E_{1}$, $E_{2}$, $\omega\in \mathbb{R}$

Si mostri che:
1. $\hat{\rho}$ soddisfi le proprietà di una matrice densità e si stabilisca per quali valori di $p$ si ha uno stato puro
2. Calcolare i possibili risultati di una misura di energia
3. Mostrare che $\hat{\rho}$ soddisfa l'equazione di evoluzione dal tempo
$$
	\frac{ \partial  }{ \partial t } \hat{\rho}=-\frac{i}{\hbar}[\hat{H},\hat{\rho}]
$$
4. Dato che $\rho(t)=u(t)\rho(0)u^{\dagger}(t)$ dove $u(t)=\exp\left( \frac{i}{\hbar}\hat{H}t \right)$ scrivi una formula esplicita per $\hat{\rho}(t)$ nella base usata all'inizio dell'esercizio


