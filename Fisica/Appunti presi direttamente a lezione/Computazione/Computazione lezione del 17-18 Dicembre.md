
ROBE NON PRESENTI nelle slide

vedi come David Deutsch trova un modo per "testare" le varie interpretazioni della meccanica quantistica

Problema Hardware dei computer quantistici: sistemi a moltissimi qbit vanno incontro a decoerenza interagendo con l'ambient



Sfera Bloch:
$$
	\begin{cases}
	\alpha=\left( \cos \frac{\theta}{2} \right) e^{ ia } \\
	\beta=\left( \sin \frac{\theta}{2} \right)e^{ ib }
	\end{cases}
$$
$$
	\implies \ket{\psi} = e^{ ia } \left( \cos \frac{\theta}{2} \ket{0} +\sin \frac{\theta}{2} e^{ i(\beta-\alpha) } \ket{1}  \right)
$$
chiamo $\beta-\alpha=\phi$. Gli stati sono definiti a meno di uno stato:
$$
	\implies \ket{\psi} =\cos \frac{\theta}{2} \ket{0} +e^{ i\phi }\sin \frac{\theta}{2}\ket{1} 
$$




Gli altri stati descritti nelle slide possono essere denominati nel seguente modo:
$$
	\ket{+} = \frac{1}{\sqrt{ 2 }}(\ket{0} +\ket{1} )
$$
$$
	\ket{-} = \frac{1}{\sqrt{ 2 }}(\ket{0} +\ket{1} )
$$
In particolare questi sono gli autovettori della matrice di pauli $\sigma_{x}$.



Tramite la rappresentazione binaria possiamo scrivere stati $\ket{0100\dots}$ in modo più semplice.
Ad esempio per $n=3$ e $k=2$:
$$
	\overset{n}{\ket{k}}=\ket{010}  
$$


Vettori all'interno della sfera di Bloch rappresentano stati misti, la superficie rappresenta stati puri



Vedi bene il gate CNOT.




SLIDE FINITE appunti da lavagna

Presa una sovrapposizione di stati che accoppiato con l'ambiente, in tempi molto rapidi l'ambiente inizierà ad interagire con gli stati.
Sia $\ket{V}$ lo stato che rappresenta il gatto vivo, $\ket{M}$ quello che rappresenta il gatto morto e $\ket{E}$ quello che rappresenta l'ambiente.
$$
	\frac{\ket{V}+\ket{M}}{\sqrt{ 2 }} \ket{E} \to \frac{\ket{V} \ket{E_{V}} + \ket{M} \ket{E_{M}}}{\sqrt{ 2 }} 
$$
Scriviamo la matrice densità del nuovo stato:
$$
	\rho_{GE} = \frac{1}{2} \bigr( \ket{VE_{V}} \bra{VE_{V}} +\ket{VE_{V}}\bra{ME_{M}} +\ket{ME_{M}} \bra{V E_{V}} +\ket{ME_{M}} \bra{ME_{M}}  \bigr)
$$
A questo punto:
$$
	\begin{aligned}
	\rho_{G}&=\text{tr}_{E}(\rho_{GE})=\bra{E_{V}} \rho + \ket{E_{V}} +\bra{E_{M}} \rho \ket{E_{M}}\\
	&= \frac{1}{2} \bigr( \ket{V} \bra{V} +\ket{M} \bra{M} +\ket{V} \bra{M}  \overbrace{\braket{ E_{V} | E_{M} } }^\gamma +\ket{M} \bra{V}\overbrace{\braket{ E_{M} | E_{V} } }^{\gamma^*}  \bigr) 
	\end{aligned}
$$
$$
	\implies \rho_{G}=\frac{1}{2}\begin{pmatrix}
	1 & \alpha \\
	\alpha^* & 1
	\end{pmatrix}\to \frac{1}{2} \begin{pmatrix}
	1 & 0 \\
	0 & 1
	\end{pmatrix}
$$
Lo stato collassa molto rapidamente a quello in cui il gatto è vivo o morto e scompare lo stato in cui il gatto è "sia vivo che morto".

### Funzioni di Bell

Ci sono stati cosiddetti supercorrelati (stati di Bell)
$$
	\begin{aligned}
	\ket{\psi^{01}} = \frac{1}{\sqrt{ 2 }}(\ket{00} +\ket{11} )\\
	\ket{\psi^{10}} = \frac{1}{\sqrt{ 2 }}(\ket{00} -\ket{11} ) \\
	\ket{\psi^{01}} =\frac{1}{\sqrt{ 2 }} (\ket{01} +\ket{10} ) \\
	\ket{\psi^{11}} = \frac{1}{\sqrt{ 2 }} (\ket{01} -\ket{10} )
	\end{aligned}
$$
Come posso costruire stati di questo tipo?
Tramite una combinazione di gate di Hadamard e CNot. Iniziamo con $H$:
$$
(H\otimes \mathbb{1})\ket{00} =\frac{\ket{0}+\ket{1}}{\sqrt{ 2 }} \otimes \ket{0} = \frac{\ket{00} +\ket{10} }{\sqrt{ 2 }}  
$$
A questo punto usiamo il CNot (cambiando se il primo qbit è un uno):
$$
	\text{CNot} \left(\frac{\ket{00} +\ket{10} }{\sqrt{ 2 }}  \right) = \frac{1}{\sqrt{ 2 }}(\ket{00} +\ket{11} )
$$
Disegna il circuito e vedi da dove viene l'apice 01, 10, 01, 11. (Il primo è lo stato di partenza sopra il secondo quello sotto).
L'operatore:
$$
	(H\otimes \mathbb{1})\text{CNot} =U
$$
è unitario autoaggiunto, per tornare allo stato di partenza uso semplicemente $U^{\dagger}$.
DOMANI TELETRASPORTO.

### Teletrasporto

Consideriamo Alice e Bob:
Il singolo qbit associato ad A e B è:
$$
	A:\quad \ket{s}_{A} = \alpha \ket{0} +\beta \ket{1} 
$$
Supponiamo che sia Alice che Bob (insieme) si trovino nello stato di Bell $\psi^{00}$
$$
	A,B:\; \ket{\psi^{00}} = \frac{1}{\sqrt{ 2 }}(\ket{0_{A}0_{B}} +\ket{1_{A}1_{B}} )
$$
Ora:
$$
\begin{aligned}
	\ket{s} \otimes  \ket{\psi^{00}}  &= \frac{1}{\sqrt{ 2 }} (\alpha \ket{000_{B}} +\alpha \ket{011_{B}} +\beta \ket{100_{B}} +\beta \ket{111_{B}} )\\
	&=\frac{1}{2\sqrt{ 2 }} \bigr[ (\ket{00} + \ket{11} )\otimes (\alpha \ket{0} _{B}+\beta \ket{1} _{B})+(\ket{01} +\ket{10} )\otimes (\alpha \ket{1} _{B}+\beta \ket{0} _{B})+\\
	&+(\ket{00} - \ket{11} )\otimes (\alpha \ket{0} _{B}-\beta \ket{1} _{B})+(\ket{01} -\ket{10} )\otimes (\alpha \ket{1} _{B}-\beta \ket{0} _{B})\bigr] 
\end{aligned}
$$
Posso riscrivere questo come:
$$
	\begin{aligned}
	\ket{\psi_{AB}} = \frac{1}{2} \bigr(\ket{\psi^{00}}_{A} \ket{s_{B}} +\ket{\psi^{01}} (X\ket{s} _{B})+\ket{\psi^{10}} _{A}(Z\ket{s}_{B} )+\ket{\psi^{11}} (ZX)\ket{s}_{B} \bigr)
	\end{aligned}
$$

![[Pasted image 20261218091056.png]]

Sia $\ket{\psi}$ lo stato di Alice, vediamo come è stato possibile trasportare $\ket{\psi}$ alla posizione di B. Ma nel fare ciò è stata distrutta tutta l'informazione in possesso di $A$


### Algoritmi famosi

Per poter parlare di tali algoritmi dobbiamo prima introdurre una notazione diversa.
$$
	H\ket{0} =\ket{+} =\frac{1}{\sqrt{ 2 }} (\ket{0} +\ket{1} )
$$
$$
	H\ket{1} =\ket{-} =\frac{1}{\sqrt{ 2 }}(\ket{0} -\ket{1} )
$$
$$
	\begin{aligned}
	\ket{X} -\framebox{H}\, \to \, &\frac{1}{\sqrt{ 2 }}(\ket{0} +(-1)^x\ket{1} )\\
	& \frac{1}{\sqrt{ 2 }}\bigr((-1)^{0-x}\ket{0} +(-1)^{1-x}\ket{1} \bigr)
	\end{aligned}
$$
Ricordando la possibilità di riscrivere stati a più qbit usando la notazione binaria:
$$
	\ket{k=3} = \ket{011} 
$$
Con $k \in \{ 0,1 \}^n$.
DA COMPLETARE; NON SI è CAPITO NULLA DELLA NOTAZIONE
...
$$
	H^{\otimes n} \ket{x} = \frac{1}{\sqrt{ 2^n }} \sum_{k\leq 1} (-1)^{x\cdot k} \ket{k} 
$$
Cosa succede se lo applico allo stato di default composto da tutti zeri?
$$
	H^{\otimes n} \ket{0} = \frac{1}{\sqrt{ 2^n }} \sum_{k} \ket{k} 
$$
Ottengo una base fatta di stati equiprobabili.

### Algoritmo di Deutsch-Jozsa

Si tratta di un algoritmo che ci mostra quando il caso quantistico è migliore.
Consideriamo una funzione che presa in input una stringa di zeri e uno e mi restituisca in input 0 o 1.
$$
	f:\{ 0,1 \}^n \to \{ 0,1 \}
$$
Devo capire se questa funzione è bilanciata o mi da sempre 0/1
Nel caso classico per capire se la funzione è bilanciata (50 e 50) devo attendere:
$$
	2^{n-1}+1
$$
misure.
Nel caso quantistico è possibile verificare questo con una sola misura.

#### Oracle functions

![[Pasted image 20261218095059.png|511]]

$\oplus$ è l'adder:
$$
	\begin{pmatrix}
	0 \\
	1 \\
	0 \\
	1
	\end{pmatrix} \oplus \begin{pmatrix}
	0 \\
	0 \\
	1 \\
	1
	\end{pmatrix} = \begin{pmatrix}
	0 \\
	1 \\
	1 \\
	0
	\end{pmatrix}
$$
Possiamo scrivere l'operazione della funzione oracle nel seguente modo:
$$
	U_{f} \ket{x} \ket{y} = (-1)^{f(x)} \ket{x} \ket{y} \implies U_{f}\ket{x} =(-1)^{f(x)} \ket{x} 
$$
Infatti:
$$
	U\ket{x} \ket{y} = \frac{1}{\sqrt{ 2 }} (\ket{x} \ket{U\oplus f(x)}-\ket{x} \ket{1 \oplus f(x)}  )
$$
Ad esempio, se $f(x)=0$:
$$
	\to\frac{1}{\sqrt{ 2 }}\bigr(\ket{x} \otimes (\ket{0}-\ket{1}  )\bigr)=\ket{x} \ket{y} 
$$
Se $f(x)=1$:
$$
	\to \frac{1}{\sqrt{ 2 }}\bigr(\ket{x} \otimes (\ket{1}-\ket{0}  )\bigr)=-\ket{x} \ket{y} 
$$
E vale la formula con l'esponenziale che volevamo dimostrare.

(A volte $U$ viene chiamata $O$).


Torniamo a Deutsch-Jozsa
![[Pasted image 20261218100404.png]]
Chiamiamo $\ket{\psi_{1}}$ lo stato dopo aver applicato i vari Hadamard.
$$
	\ket{\psi_{1}} = H^{\otimes n} \ket{0} ^{\otimes n} = \frac{1}{\sqrt{ 2^n }}\sum_{x \in \{ 0,1 \}^n} \ket{x} 
$$
Dopo l'applicazione dell'oracle function trovo $\ket{\psi_{2}}$:
$$
	\ket{\psi_{2}}= U_{f}\ket{\psi_{1}} = \frac{1}{\sqrt{ 2^n }}\sum_{x\in \{ 0,1 \}^n} U_{f}\ket{x} = \frac{1}{\sqrt{ 2^n }} \sum_{x\in \{ 0,1 \}^n} (-1)^{f(x)} \ket{x}  
$$
A questo punto riapplico Hadamard:
$$
	\begin{aligned}
	\ket{\psi_{3}} &= H^{\otimes n}\ket{\psi_{2}} = \frac{1}{\sqrt{ 2^n }} \sum_{x} (-1)^{f(x)} H^{\otimes n} \ket{x} = \\ 
	&=\frac{1}{2^n}\sum_{x}(-1)^{f(x)}\sum_{k} (-1)^{k\cdot x} \ket{k} = \sum_{k\in \{ 0,1 \}^{n}} \underbrace{\left( \frac{1}{2^n} \sum_{x} (-1)^{f(x)+kx} \right)}_{C_{k}}\ket{k} 
	\end{aligned}
$$
Cosa succede se io volessi calcolare $P(y=\ket{0}^n)$?
$$
	P(y=\ket{0} ^n)=|C_{0}|^2 = \biggr| \frac{1}{2^n}\sum_{x\in \{ 0,1 \}^n} (-1)^{f(x)}\biggr|^2
$$
Se $P(y=\ket{0}^n)=0$ la funzione è bilanciata.

### Algoritmo di Grover

Supponiamo di avere $\ket{k}$ con $k\in \{ 0,1 \}^{n}$.
Se volessi trovare una combinazione precisa di $k$, $\ket{w}$?
Il tempo medio in un algoritmo classico sarebbe $O\left( \frac{N-1}{2} \right)=O\left( \frac{2^n-1}{2} \right)$.
Grover dimostra la possibilità di farlo in $O(\sqrt{ N })$.

