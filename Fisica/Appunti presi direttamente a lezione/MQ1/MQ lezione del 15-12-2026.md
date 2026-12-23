
### Particelle identiche in MQ


Iniziamo dalla meccanica classica. In meccanica classica NON esistono cose identiche (da un punto di vista microscopico). 
- Gli oggetti macroscopici possono essere identici solo in maniera approssimativa. 
- Anche oggetti "identici" restano distinguibili perchè la loro traiettoria futura è predetta dalle condizioni iniziali e dalla dinamica (a.k.a dall'Hamiltoniana $H$).

Passiamo alla **meccanica quantistica**:
- Non ci sono traiettorie, ma solo probabilità. Dunque non posso riconoscere 2 oggetti "identici" sulla base della traiettoria.
- Caratterizziamo i sistemi con un numero definito di proprietà (un set di numeri quantici), ad esempio: $\{ m,e,\mu,n,l,m,s,m_{s},\dots \}$
Questo implica la possibilità che due particelle siano identiche e che queste siano indistinguibili perchè non più differenziabili dalla traiettoria.
- Se esistono particelle identiche ($\equiv$ indistinguibili) in MQ, le conseguenze sono misurabili.

Facciamo un esperimento mentale:
![[Pasted image 20261215090728.png]]

In meccanica quantistica non ho le traiettorie (che ho disegnato), l'unica informazione che ho è il fatto che io stia rivelando un elettrone in $R_{1}$ e $R_{2}$.
Studiamo il sistema da un POV quantistico.

Se le particelle emesse da $G_{1}$ e $G_{2}$ sono DISTINGUIBILI, diciamo $A$ e $B$:
$$
	P(A\to R_{1})=|a(A\to R_{1},B\to R_{2})|^2\equiv |f(\theta)|^2
$$
Se le particelle sono INDISTINGUIBILI ($A\cong B$):
$$
	P(A \lor B\to R_{1})=|a(A\to R_{1},B\to R_{2})+a(A\to R_{2},B\to R_{1})|^2
$$
Le due funzioni d'onda possono interferire:
$$
	\dots=|f(\theta)+e^{ i\alpha }f(\pi-\theta)|^2=|f(\theta)|^2+|f(\pi-\theta)|^2-2\mathrm{Re}[f^*(\theta)e^{ i\alpha }f(\pi-\theta)]
$$
Studiando la distribuzione di probabilità posso studiare sperimentalmente se 2 particelle sono identiche o meno.

Vedilo meglio dal Feynman

### Degenerazione di scambio

Considero una $H$ di particelle identiche.
$$
	H=\sum^N_{k=1}\left( \frac{|\vec{p}_{k}|^2}{2m}-\frac{Ne^2}{r_{k}} \right)+\sum^N_{i<j=1} \frac{e^2}{|\vec{r}_{i}-\vec{r}_{j}|}
$$
$H$ è invariante sotto $\vec{r}_{i}\leftrightarrow \vec{r}_{j}$, $\vec{p}_{i}\leftrightarrow \vec{p}_{j}$.
Supponiamo di aver diagonalizzato $H$.
$$
	\begin{aligned}
	H\psi_{E}(\vec{r}_{1},\dots \vec{r}_{N})&=E\psi_{E}(\vec{r}_{1},\dots,\vec{r}_{N}) \\
	H\ket{1,\dots N;E} &= E \ket{1,\dots N;E} 
	\end{aligned}
$$
Consideriamo un nuovo operatore (che scambia due particelle).
$$
	\begin{aligned}
	P_{ij} : P_{ij}&[\psi(\vec{r}_{1},\dots,\vec{r}_{i},\dots,\vec{r}_{j},\dots \vec{r}_{n})]=\\
	&=\psi(\vec{r}_{1},\dots,\vec{r}_{j},\dots,\vec{r}_{i},\dots \vec{r}_{n})
	\end{aligned}
$$
Tale operatore è Hermitiano.
$$
	\begin{aligned}
	\bra{\beta} P_{12}^{\dagger}\ket{\alpha}\equiv \bra{\alpha} P_{12} \ket{\beta}^* &=\left[ \int d^3r_{1} d^3r_{2} \, \psi^*_{\alpha}(\vec{r}_{1},\vec{r}_{2})P_{12} \psi_{\beta}(\vec{r}_{1},\vec{r}_{2}) \right]^* =\\
	&=\int d^3r_{1}d^3r_{2} \, \psi_{\beta}^*(\vec{r}_{2},\vec{r}_{1})\psi_{\alpha}(\vec{r}_{1},\vec{r}_{2})
	\end{aligned}  
$$
$r_{1}$ e $r_{2}$ sono solo nomi di variabili e posso scambiarli:
$$
	\begin{aligned}
	\dots&=\int d^3r_{2}d^3r_{1} \, \psi_{\beta}^*(\vec{r}_{1},\vec{r}_{2})\psi_{\alpha}(\vec{r}_{2},\vec{r}_{1})=\\
	&=\int d^3r_{2} d^3r_{1}\, \psi^*(\vec{r}_{1},\vec{r}_{2})P_{12}\psi_{\alpha}(\vec{r}_{1},\vec{r}_{2})= \bra{\beta} P_{12}\ket{\alpha}\\
	&\implies P_{12} = P_{12}^{\dagger}
	\end{aligned}
$$
Non solo, questo operatore è anche unitario:
$$
	P^2_{ij}= Id \implies P_{ij}^{-1}=P_{ij}=P_{ij}^{\dagger}
$$
Infine, essendo hermitiano e unitario gli autovalori sono reali e di modulo $1$, cioè:
$$
	\lambda_{ij}=\pm1
$$
Infine se $H$ è invariante sotto $i\leftrightarrow j$ allora:
$$
	H'=P^{\dagger}_{ij}HP_{ij}=H \iff [P_{ij},H]=0
$$
Questo implica una DEGENERAZIONE.
Dato un autostato di $H$:
$$
	H \ket{1,\dots N} =E \ket{1,\dots N} 
$$
Tramite $P_{ij}$ posso costruire un altro stato. Questo sarà un autostato dell'Hamiltoniana?:
$$
	\begin{aligned}
	&H(P_{ij}\ket{1,\dots,i,\dots,j, \dots N} )=H\ket{1,\dots, j, \dots, i, \dots N} = \\
	&= P_{ij}H\ket{1,\dots,i, \dots, j, \dots N} =E(P_{ij}\ket{1,i,j,N} )=E\ket{1,j,i,N} 
	\end{aligned}
$$
Si tratta di una degenerazione di $N!$
Ci aspettiamo che qualunque stato della forma
$$
	\ket{\{ \alpha_{p} \}} =\sum_{p} \alpha_{p}\ket{P[1,\dots N]} 
$$
Con $P[1,\dots N]$ permutazioni di $\{ 1,\dots N \}$, sia uno stato di energia $E$.
C'è un piccolo problema però.
**La degenerazione di scambio non è realizzata in natura.**
Quello che invece succede è che esistono solo 2 possibilità, mutualmente esclusive.
Modulando la normalizzazione troviamo che:
Uno è quello in cui:
$$
	\alpha_{P}=1\; \forall P
$$
questo è lo stato completamente simmetrico sotto $i\leftrightarrow j$.
L'altro è:
$$
	\alpha_{p}=(-1)^{\sigma(p)}
$$
questo è lo stato completamente antisimmetrico sotto scambio di $i$ e $j$.

Queste 2 "soluzioni" non coesistono mai.
- Per le particelle di SPIN INTERO è possibile solo la combinazione SIMMETRICA
- per le particelle di SPIN SEMI-INTERO è possibile solo la combinazione ANTISIMMETRICA

Particelle a spin intero prendono il nome di **Bosoni** quelle a spin semi-intero prende il nome di **Fermioni**.
Nell'ambito della meccanica quantistica non relativistica questo è un nuovo postulato.

In meccanica quantistica relativistica si può fare qualcosa. In realtà meccanica quantistica relativistica NON esiste, si parla bensì di Teoria Quantistica dei Campi.
Si riesce a dimostrare che queste sono le uniche soluzioni consistenti ma non ci spiega di preciso da dove venga.

### Esempi e applicazioni varie

Iniziamo prendendo l'Hamiltoniana di prima e buttiamo via le mutue interazioni:
$$
	H(\{ p_{i} \}, \{ q_{i} \})=\sum_{i=1}^N H_{i}(p_{i},q_{i})
$$
Procedendo per separazione di variabili trovo:
$$
	\psi(\vec{r}_{1},\dots \vec{r}_{N})=\psi_{1}(\vec{r}_{1}),\psi_{2}(\vec{r}_{2})\dots \psi_{N}(\vec{r}_{N})
$$
con $\psi_{i}(\vec{r}_{i})$ autofunzione di $H_{i}$.
$$
	H_{i}\psi_{i}(\vec{r}_{i})=E_{i}\psi_{i}(\vec{r}_{i})\implies H\psi=E\psi\, \text{ con }E=\sum_{i} E_{i}
$$
Per particelle NON IDENTICHE:
$$
	\psi_{12}^D(\vec{r}_{1},\vec{r}_{2})=\psi_{1}(\vec{r}_{1})\psi_{2}(\vec{r}_{2})
$$
oppure:
$$
	\psi_{21}^D(\vec{r}_{1},\vec{r}_{2})=\psi_{2}(\vec{r}_{1})\psi_{1}(\vec{r}_{2})
$$
Entrambe vanno bene, nessuna è simmetrica ne antisimmetrica.

Per particelle IDENTICHE cosa succede?
Per Bosoni la soluzione dev'essere simmetrica, l'unica soluzione simmetrica ammessa è:
$$
	\psi_{12}^B=\frac{1}{\sqrt{ 2 }}(\psi_{1}(\vec{r}_{1})\psi_{2}(\vec{r}_{2})+\psi_{2}(\vec{r}_{1})\psi_{1}(\vec{r}_{2}))
$$
Per i Fermioni la soluzione è invece antisimmetrica:
$$
	\psi_{12}^F=\frac{1}{\sqrt{ 2 }}(\psi_{1}(\vec{r}_{1})\psi_{2}(\vec{r}_{2})-\psi_{2}(\vec{r}_{1})\psi_{1}(\vec{r}_{2}))
$$
Per fermioni, se provo a costruire una $\psi$:
$$
	\psi_{kk}^F(\vec{r}_{1},\vec{r}_{2})= \frac{1}{\sqrt{ 2 }}(\psi_{k}(\vec{r}_{1})\psi_{k}(\vec{r}_{2})-\psi_{k}(\vec{r}_{1})\psi_{k}(\vec{r}_{2}))=0
$$
Questo prende il nome di Principio di Esclusione di Pauli.
Due Fermioni identici non possono occupare lo stesso stato quantistico.

### Spettro dei possibili stati in un caso semplice

Consideriamo particelle non interagenti fra loro in una buca di potenziale infinita in $d=1$.
$$
	\psi_{n}(x)=\sqrt{ \frac{2}{a} } \sin\left( \frac{n\pi}{a}x \right), \quad E_{n}=\frac{\pi^2\hbar^2}{2ma^2}n^2\equiv Kn^2
$$
Consideriamo 2 particelle DISTINGUIBILI.
$$
\begin{cases}
	\psi_{n_{1},n_{2}}(x_{1},x_{2})=\psi_{n_{1}}(x_{1})\psi_{n_{2}}(x_{2}) \\
	\psi_{n_{2},n_{1}}(x_{1},x_{2})=\psi_{n_{1}n_{2}}(x_{2},x_{1})
\end{cases}
$$
Lo stato di minima energia è $\psi_{11}$ tale che $E_{11}=E_{1}+E_{1}=2K$.
Questo vale per entrambe le combinazioni che abbiamo scritto, ci sono 2 stati con $E=2K$.

Se invece ho 2 Bosoni:
$$
	\psi_{n_{1},n_{2}}^B(x_{1},x_{2})= \frac{1}{\sqrt{ 2 }}(\psi_{n_{1}}(x_{1})\psi_{n_{2}}(x_{2})+\psi_{n_{2}}(x_{1})\psi_{n_{1}}(x_{2}))
$$
$\psi^B_{11}$ è simmetrico quindi va bene e ha energia $E_{min}=2K$, autovalore NON degenere.

Se invece ho 2 fermioni:
$$
	\psi_{n_{1},n_{2}}^F(x_{1},x_{2})=\frac{1}{\sqrt{ 2 }}(\psi_{n_{1}}(x_{1})\psi_{n_{2}}(x_{2})-\psi_{n_{2}}(x_{1})\psi_{n_{1}}(x_{2}))
$$
$\psi_{11}^F=0$, dunque non ci sono stati con energia $2K$. Lo stato ad energia minima è lo stato ad energia $5K$ e NON è degenere. L'unico autostato è $\psi_{12}^F$.

