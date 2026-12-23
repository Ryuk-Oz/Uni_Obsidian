
Continuiamo la discussione dei potenziali periodici in $d=1$.
$$
	H=\frac{p^2}{2m}+V(x), \qquad V(x+na_{0})=V(x)
$$
sia $a_{n}\equiv na_{0}$. Ora, se faccio una traslazione di $a_{n}$ trovo che:
$$
	T^{\dagger}(a_{n})H T(a_{n})\equiv H'=H
$$
Sappiamo che $T(a_{n})$ è unitario. Dunque la condizione precedente si traduce nel fatto che:
$$
	[T(a_{n}),H]=0
$$
cioè $T(a_{n})$ è una simmetria per $H$.
Accettiamo il fatto (seppur non perfettamente giustificato) che questo implichi l'esistenza di una base comune di autostati di $H$ e $T(a_{n})$.
$$
	H\psi(x)=E\psi(x); \quad T(a_{0})\psi(x)=\lambda_{0}\psi(x)
$$
Gli autovalori di un operatore unitario sono delle fasi, allora $|\lambda_{0}|^2=1$, infatti:
$$
	T\ket{\psi} =\lambda \ket{\psi} \implies \bra{\psi} T^{\dagger} =\lambda^* \bra{\psi}  
$$
Dunque:
$$
	|\lambda|^2=\bra{\psi} T^{\dagger}T \ket{\psi} =\braket{ \psi | \psi } =1
$$
E ne deduciamo che:
$$
	\lambda_{0} = e^{ i\varphi(a_{0}) }
$$
Non solo, possiamo anche dimostrare che $\varphi(a_{0})$ dev'essere lineare in $a_{0}$, infatti:
$$
	T(2a_{0})=(T(a_{0}))^2\implies \lambda(2a_{0})=2\lambda(a_{0})
$$
E posso riscrivere:
$$
	\lambda_{0}=e^{ -iqa_{0} }
$$
(il segno meno nell'argomento è abbastanza arbitrario).
Possiamo ulteriormente dire che:
$$
	[q]=L^{-1}
$$
e, sulla base dell'analisi dimensionale, è possibile dire che $q$ è un numero d'onda e $\hbar q$ è un impulso.
Ora:
$$
	\psi(x-a_{0})\equiv T(a_{0})\psi(x)=e^{ -iqa_{0} } \psi(x)
$$
Abbiamo trovato un'equazione funzionale che ci dice qualcosa su $\psi(x)$.
La soluzione a questa equazione è che:
$$
	\psi(x)=e^{ iqx }u(x)
$$
con $u(x)$ funzione periodica con periodo $a_{0}$, ovvero $u(x+ka_{0})=u(x)$.
Infatti:
$$
	\psi(x-a_{0})=e^{ iq(x-a_{0}) }u(x-a_{0})=e^{ -iqa_{0} }e^{ iqx }u(x)=e^{ -iqa_{0} }\psi(x)
$$
Quindi per potenziali periodici le autofunzioni di $H$ sono ONDE PIANE modulate in ampiezza con una funzione periodica.
**OSS:** esiste la possibilità che le soluzioni siano onde piane! Cioè la soluzione che troviamo per una particella libera! (troviamo questa soluzione nell'ambito dei reticoli cristallini)

### Teorema di Wigner-Echart

Il teorema fornisce le cosiddette **regole di selezione** per gli elementi di matrice di operatori che si trasformano in modo definito sotto rotazioni (SO(3)).

**OSS:** gli elementi di matrice sono quasi tutti nulli.

Iniziamo da un esempio.
Consideriamo un sistema fisico $\mathcal{S}$ per cui l'ICOC includa il momento angolare ($\{ L^2,L_{z} \}$)
Dunque gli stati del sistema sono scrivibili come $\ket{\{ n_i \},l,m}$. 
Per comodità scriviamo $\{ n_{i} \}=n$.
$$
	\begin{cases}
	L^2 \ket{n,l,m} =\hbar^2 l(l+1) \ket{n,l,m}  \\
	L_{z} \ket{n,l,m} = \hbar m \ket{n,l,m} 
	\end{cases}
$$
Sia $F$ un operatoire scalare:
$$
	[L_{i}, F]=0\implies[L^2,F]=0
$$
Vogliamo studiare gli elementi di matrice di $F$ nella base scelta.
$$
	\bra{n',l',m'} F\ket{n,l,m}  
$$
So che $[L_{z},F]=0$, dunque:
$$
	\bra{n',l',m'} [L_{z},F] \ket{n,l,m} =0
$$
$$
	\dots=\bra{n',l',m'} L_{z}F-FL_{z}\ket{n,l,m} =\hbar(m'-m)\bra{n'l'm'} F\ket{n\,l\,m} =0
$$
$$
	\implies \bra{n'l'm'} F \ket{n\,m\,l} \propto \delta_{mm'}
$$
Cioè gli elementi di matrice sono diagonali.

Procediamo con un ragionamento analogo su $L^2$.
$$
	0=\bra{n'l'm'} L^2F-FL^2 \ket{n\,l\,m} =\hbar^2[l'(l'+1)-l(l+1)]\bra{n'l'm'} F \ket{n\,l\,m} 
$$
$$
	\implies l'(l'+1)=l(l+1)\implies \begin{cases}
	l'=l \\
	l'=-l-1
	\end{cases}
$$
ma sappiamo che $l,l' \geq 0$ e scartiamo la secconda soluzione, quindi arriviamo a:
$$
	\bra{n'l'm'} F \ket{n\,l\,m} \propto \delta_{mm'}\delta_{ll'}
$$
Potremmo ulteriormente ragionare in maniera simile per $L_{x,y}$ o ancora meglio, con $L_{\pm}$.
$$
	0=\bra{n'l'm'} L_{+}F-FL_{+}\ket{n\,l\,m} 
$$
Sappiamo:
$$
	L_{+}\ket{n\,l\,m} = \hbar \sqrt{ l(l+1)-m(m+1) }
$$
e $\bra{n'l'm'}L_{+}$?
Ricordiamo che:
$$
	\bra{l, m+1} L_{+} \ket{l ,m} =\hbar \sqrt{ l(l+1)-m(m+1) }
$$
$$
	\implies \bra{l,m} L_{+} \ket{l,m-1} =\hbar \sqrt{ l(l+1)-m(m-1) }
$$
Posso vedere $L_{+}$ come se agisse a sinistra abbassando $m$.
Dunque (RICONTROLLA QUESTA AFFERMAZIONE):
$$
	\bra{n',l',m'} L_{+}F \ket{n,l,m} ^* = \bra{n,l,m} FL_{-} \ket{n',l',m'} 
$$
E arriviamo a dire:
$$
	\begin{aligned}
	0= \hbar \sqrt{ l'(l'+1)-m'(m'-1) } \bra{n',l',m'-1} F \ket{n,l,m}- \\-\hbar \sqrt{ l(l+1)-m(m+1) } \bra{n',l',m'} F \ket{n,l,m+1}
	\end{aligned}  
$$
Dunque:
$$
	\bra{n',l',m'-1}F\ket{n,l,m} \propto \delta_{ll'} \delta_{m'-1,m}
$$
$$
	\bra{n',l',m'} F \ket{n,l,m+1} \propto \delta_{ll'}\delta_{m',m+1}
$$
E $\delta_{m'-1,m}=\delta_{m',m+1}$.
Quindi le due radici sono tra loro uguali.
$$
	\dots=\hbar \sqrt{ l(l+1)-m(m+1) }(\bra{n',l,m} F\ket{n,l,m} -\bra{n',l,m+1} F \ket{n,l,m+1} )
$$
$$
	\implies\bra{n',l,m} F\ket{n,l,m} =\bra{n',l,m+1} F \ket{n,l,m+1} 
$$
Da qua deduciamo che:
$$
	\bra{n',l',m'} F \ket{n,l,m} \propto \delta_{mm'} \delta_{ll'} 
$$
e non dipendono da $m$.
Questo può essere scritto con una notazione ben precisa:
$$
	\bra{n',l',m'} F \ket{n,l,m} = \delta_{ll'} \delta_{mm'} \bra{n'l} || F || \ket{n\,l} 
$$
$$
	\bra{n'l} || F || \ket{n\,l} =\text{ elemento di matrice RIDOTTO, che non dipende da }m
$$

Cosa succede se invece ho operatori vettoriali?
$$
	[L_{i},V_{i}]=i\hbar \varepsilon_{ijk} V_{k}
$$
Sappiamo che oggetti che si trasformano in questo modo sono oggetti dotati di una carica di spin, sono cioè oggetti di "spin 1".
In questo caso le regole di selezione richiedono:
$$
	\Delta m \equiv m'-m = 0,\pm 1
$$
$$
	\Delta l \equiv l'-l = 0,\pm 1
$$
Vedi suk Griffith la simmetria di parità (solo per curiosità)


### Traslazioni nel tempo

$$
	t \longrightarrow t'=t+t_{0}
$$
questo è analogo a tutte le altre traslazioni che abbiamo visto in precedenza.
Dunque trasformazioni di questo tipo sono generate dall'operatore:
$$
	i \frac{ \partial  }{ \partial t } 
$$
ma dall'equazione di shrodinger sappiamo che:
$$
	i\hbar \frac{ \partial \psi }{ \partial t } = H\psi
$$
cioè le traslazioni nel tempo sono generate dall'Hamiltoniana (proprio come succede in meccanica classica).
A questo punto definiamo l'operatore di evoluzione temporale:
$$
	U(t_{2},t_{1}) : \psi(\vec{r},t_{2})=U(t_{2},t_{1})\psi (\vec{r},t_{1})
$$
Facciamo lo sviluppo in serie di Taylor.
$$
	\psi(t_{2})=\sum_{n=0}^\infty \frac{1}{n!} \left[ \frac{ \partial^n }{ \partial t^n } \psi(t)  \right]_{t=t_{1}} (t_{2}-t_{1})^n
$$
Se il sistema è conservativo, cioè $H$ è indipendente da $t$, possiamo dire che:
$$
	\dots=\sum^\infty_{n=0} \frac{1}{n!} \left[ -\frac{i}{\hbar} H(t_{2}-t_{1}) \right]^n \psi(t_{1})=\exp\left[ -\frac{i}{\hbar} H(t_{2}-t_{1}) \right]\psi(t_{1})
$$
(abbiamo usato $\partial_{t}\psi = \frac{i}{\hbar} H \psi$).
Cioè:
$$
	U(t_{2},t_{1})=\exp\left[ -\frac{i}{\hbar}H(t_{2}-t_{1}) \right]
$$

Consideriamo un sistema conservativo.
$$
	H\psi_{n}=E_{n}\psi_{n}
$$
a $t=0$ ogni condizione iniziale può essere espressa come:
$$
	\psi(\vec{r},0)=\sum_{n} c_{n} \psi_{n}(\vec{r})
$$
$$
	\psi(\vec{r},t)=U(t,0)\psi(\vec{r},0)=e^{ \frac{i}{\hbar} Ht}\sum_{n}c_{n}\psi_{n}(\vec{r})=\sum_{n}c_{n}e^{ \frac{i}{\hbar} Ht} \psi_{n}(\vec{r})=\sum_{n} c_{n} e^{ \frac{i}{\hbar} E_{n}t} \psi_{n}(\vec{r})
$$
Così come per traslazioni temporali e rotazioni il generatore era una quantità conservata, anche in questo caso si ha la stessa situazione e $H$ non dipende esplicitamente dal tempo.

L'energia $H$ è conservata per sistemi invarianti sotto traslazioni nel tempo, cioè:
$$
	U(t_{2},t_{1})=U(t_{2}+\Delta t,t_{1}+\Delta t)
$$
questo è vero se $H$ non dipende esplicitamente da $t$.
$$
	U(t_{2}+\Delta t,t_{1}+\Delta t)=e^{ \frac{i}{\hbar} H(t_{2}+\cancel{\Delta t}-t_{1}-\cancel{\Delta t})}=U(t_{2},t_{1})
$$
L'energia è conservata se:
$$
	\frac{ \partial H }{ \partial t } =0, \text{ in quanto } [H,H]=0
$$

### Descrizione di Shrödinger, Heisenberg ecc...

Parliamo di descrizioni diverse in base a dove facciamo agire l'operatore di traslazione.
Fino ad ora abbiamo sempre applicato la traslazione temporale sullo stato $\ket{\psi}$ (in accordo con l'equazione di Shrödinger).
$$
	\ket{\alpha(t)} =U(t,0) \ket{\alpha(0)} =e^{ -\frac{i}{\hbar} Ht } \ket{\alpha (0)} 
$$
Se invece agisco sull'operatore (descrizione di Heisenberg)?
Dato un operatore $Q$ a tempo $t=0$ allora:
$$
	Q(t)\equiv U^{\dagger}(t,0) Q(0)U(t,0)= U(0,t) Q(0) U(t,0)=e^{ \frac{i}{\hbar} Ht}Q(0) e^{ -\frac{i}{\hbar} Ht} \equiv Q(t)
$$

$$
	\bra{\beta} Q\ket{\alpha} _{t}=\underbrace{\bra{\beta(t)} Q(0)\ket{\alpha(t)} }_{\text{Shrödinger}}=\underbrace{\bra{\beta(0)} e^{ \frac{i}{\hbar} Ht }Q(0) e^{ -\frac{i}{\hbar}Ht }\ket{\alpha(0)}  }_{\text{Heisenberg}}
$$
Denominiamo $\ket{\alpha}_{H}=\ket{\alpha(0)}$ stato di Heisenberg (che coincide con lo stato di Shrödinger al tempo $t=0$).
E chiamiamo operatore di Heisenberg: 
$Q_{H}(t)=e^{ \frac{i}{\hbar}Ht }Q_{H}(0)e^{ -\frac{i}{\hbar}Ht }$, con $Q_{H}(0)=Q_{S}$ ($Q_{S}=$ operatore di Shrodinger)

La descrizione di Heisenberg apre alla possibilità di scrivere un'equazione del moto per gli operatori.
$$
	\begin{aligned}
	i\hbar \frac{d}{dt} Q_{H}(t)&=i\hbar \left( \frac{i}{\hbar} H e^{ \frac{i}{\hbar}Ht } \right)Q_{H}(0)e^{ -\frac{i}{\hbar}Ht }+i\hbar e^{ \frac{i}{\hbar}Ht }Q_{H}(0) \left( -\frac{i}{\hbar}H \right)e^{ -\frac{i}{\hbar}Ht } =\\
	&=-HQ_{H}(t)+Q_{H}(t)H=[Q_{H}(t),H]
	\end{aligned}
$$
in maniera analoga a quanto troviamo in meccanica classica.
Esiste in linea di principio un'infinità di rappresentazioni intermedie utilizzabili.
Nei casi in cui si usa la teoria delle perturbazioni:
$$
	H=H_{0}+H_{1}
$$
con $H_{1}$ piccola.
$$
	U(t,0)=e^{ -\frac{i}{\hbar}Ht }=e^{ -\frac{i}{\hbar}(H_{0}+H_{1})t }
$$
Se $[H_{0},H_{1}]=0$ allora:
$$
		U(t,0)=e^{ -\frac{i}{\hbar}Ht }=e^{ -\frac{i}{\hbar}(H_{0}+H_{1})t }= e^{  -\frac{i}{\hbar}H_{0}t}e^{ -\frac{i}{\hbar}H_{1}t }
$$
In generale questo non è vero e si deve applicare la formula di Baker-Campbell-Hausdorff.
Nel caso in cui le 2 commutino:
$$
	\begin{aligned}
	\bra{\beta} Q \ket{\alpha} _{t}&=\bra{\beta(0)}  e^{ \frac{i}{\hbar}H_{1}t }e^{ \frac{i}{\hbar}H_{0}t }Q(0) e^{ -\frac{i}{\hbar}H_{0}t }e^{ -\frac{i}{\hbar}H_{1}t }\ket{\alpha_{0}}\\
	&=_{I}\bra{\beta(t)}Q_{I}(t)\ket{\alpha(t)} _{I} 
	\end{aligned}
$$
$$
	\begin{cases}
	\ket{\alpha(t)} _{I}=e^{ -\frac{i}{\hbar}H_{1}t }\ket{\alpha(0)}  \\
	Q_{I}(t)= e^{ \frac{i}{\hbar}H_{0}t } Q(0) e^{ \frac{i}{\hbar}H_{0}t }
	\end{cases}
$$
E questa prende il nome di Descrizione Intermedia.

