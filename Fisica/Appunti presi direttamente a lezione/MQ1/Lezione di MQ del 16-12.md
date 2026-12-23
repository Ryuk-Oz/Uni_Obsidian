
Continuiamo a parlare di particelle identiche

### "Forze" di scambio

Considero n sistema in $d=1$ con 2 particelle non interagenti tra di loro in un potenziale comune:
$$
	\begin{aligned}
	H_{1}\psi_{a}(x)=E_{a}\psi_{a}(x)\\
	H_{2}\psi_{b}(x)=E_{b}\psi_{b}(x)
	\end{aligned}
$$
Se le particelle sono distringuibili:
$$
	\psi(x_{1},x_{2})=\psi_{a}(x_{1})\psi_{b}(x_{2})\qquad E=E_{a}+E_{b}
$$
$$
	\tilde{\psi}(x_{1},x_{2})=\psi_{a}(x_{2})\psi_{b}(x_{1})\qquad E= E_{a}+E_{b}
$$
Se le particelle non sono distinguibili allora dividiamo i 2 casi.
**Bosoni**:
$$
	\psi_{+}(x_{1},x_{2})=\frac{1}{\sqrt{ 2 }}(\psi_{a}(x_{1})\psi_{b}(x_{2})+\psi_{a}(x_{2})\psi_{b}(x_{1}))\qquad E= E_{a}+E_{b}
$$
**Fermioni:**
$$
	\psi_{+}(x_{1},x_{2})=\frac{1}{\sqrt{ 2 }}(\psi_{a}(x_{1})\psi_{b}(x_{2})-\psi_{a}(x_{2})\psi_{b}(x_{1}))
$$
Studiamo cosa succede quando calcolo:
$$
	\langle (x_{1}-x_{2})^2 \rangle_{\psi} = \langle x_{1}^2 \rangle +\langle x_{2}^2 \rangle -2\langle x_{1}x_{2} \rangle 
$$
1. Particelle **distinguibili** 
$$
   	\begin{aligned}
	\langle (x_{1}-x_{2})^2 \rangle _{\psi_{D}}&=\int dx_{1}dx_{2}\, (x_{1}^2+x_{2}^2-2x_{1}x_{2})|\psi_{a}(x_{1})|^2 |\psi_{b}(x_{2})|^2\\
	&=\langle x^2 \rangle _{a}+\langle x^2 \rangle _{b}-2\langle x \rangle _{a} \langle x \rangle _{b}
	\end{aligned}
   $$
2. **Bosoni** e **Fermioni**
$$
   	\begin{aligned}
	\langle (x_{1}-x_{2})^2 \rangle _{\psi^B_{F}}&=\int dx_{1}dx_{2} (x_{1}^2+x_{2}^2-2x_{1}x_{2}) \frac{1}{2}\Bigr[|\psi_{a}(x_{1})|^2|\psi_{b}(x_{2})|^2+\\
	&|\psi_{a}(x_{2})|^2|\psi_{b}(x_{1})|^2\pm 2\mathrm{Re}(\psi_{a}^*(x_{1})\psi_{b}^*(x_{2})\psi_{a}(x_{2})\psi_{b}(x_{1}))\Bigr]\\
	&=(\langle x \rangle^2_{a}+\langle x \rangle^2_{b}-2\langle x \rangle _{a}\langle x \rangle _{b}  )+\dots
	\end{aligned}
   $$
   I primi 2 termini si riconducono allo stesso risultato delle particelle distinguibili, calcoliamo il secondo pezzo: 
$$
	\begin{aligned}
	\int dx_{1}dx_{2} (\underset{\to 0}{x_{1}^2}+\underset{\to 0}{x_{2}^2}-2x_{1}x_{2})\Bigr[\psi_{a}^*(x_{1})\psi_{b}^*(x_{2})\psi_{a}(x_{2})\psi_{b}(x_{1})+(a\leftrightarrow b)\Bigr]
	\end{aligned}
   $$
   I termini in $x_{1}^2$ e $x_{2}^2$ non contribuiscono (capisci come mai). 
   Continuando il conto di prima:
$$
	\begin{aligned}
	\dots&=(\langle x \rangle^2_{a}+\langle x \rangle^2_{b}-2\langle x \rangle _{a}\langle x \rangle _{b}  ) \mp \int dx_{1}dx_{2} \; x_{1}x_{2}\Bigr[\psi_{a}^*(x_{1})\psi_{b}^*(x_{2})\psi_{a}(x_{2})\psi_{b}(x_{1})+(a\leftrightarrow b)\Bigr]=\\
	&=\langle (\Delta x)^2 \rangle _{D}\,\mp\,\underbrace{2|\bra{a} x\ket{b} |^2}_{\geq 0}
	\end{aligned}
   $$
   I bosoni stanno tra loro più vicini e i bosoni stanno tra loro più lontani, è come se ci fosse una forza attrattiva tra bosoni e repulsiva tra i fermioni.
   Questo effetto è tanto più grande tanto più le funzioni d'onda sono sovrapposte.

Rifacciamo la trattazione dell'ultima lezione usando esplicitamente lo spin.

### Trattazione con lo spin

Per fermioni di spin $\frac{1}{2}$:
$$
	\psi_{\pm} (\vec{r}) = \varphi_{\pm}(\vec{r}) \chi_{\pm}
$$
Nella base opportuna $\chi_{+}= \begin{pmatrix}1  \\  0\end{pmatrix}$ e $\chi_{-}=\begin{pmatrix}0 \\  1\end{pmatrix}$.
$$
	\psi_{r}(\vec{r})=a \varphi_{+}\chi_{+}+b \varphi_{-} \chi_{-}=\begin{pmatrix}
	a\varphi_{+} \\
	b\varphi_{-}
	\end{pmatrix} \quad \text{con } |a|^2+|b|^2 = 1
$$
$|\psi_{\pm}(\vec{r})|^2$ è la densità di probabilità di trovare ula particella in $d^3r$ con spin su o giù.

Per osservare i fenomeni che abbiamo discusso, dobbiamo andare a considerare due particelle di questo tipo.
Con 2 particelle di spin $\frac{1}{2}$ posso formare un solo stato antisimmetrico (per lo spin), che è il singoletto:
$$
	\ket{s_{1},s_{2}} = \ket{0,0} = \frac{1}{\sqrt{ 2 }} (\chi_{+}^{(1)}\otimes  \chi_{-}^{(2)}-\chi_{-}^{(1)}\otimes  \chi_{+}^{(2)})=\chi_{A}(1,2)
$$
Lo chiamiamo singoletto perchè sotto l'azione di rotazioni non si mescola con niente.

Ci sono 3 stati SIMMETRICI (per lo spin).
$$
	\begin{aligned}
	\ket{s_{1},s_{2}} &= \ket{1,1} =\chi_{-}\otimes \chi_{+} \\
	&= \ket{1,0} =\frac{1}{\sqrt{ 2 }}(\chi_{+}^{(1)}\otimes  \chi_{-}^{(2)}+\chi_{-}^{(1)}\otimes  \chi_{+}^{(2)})\\
	&=\ket{0,1} =\chi_{+}\otimes  \chi_{-}
	\end{aligned} \Biggr\} =\chi_{S}(1,2)
$$
La richiesta che $\psi_{F}(\vec{r}_{1},\vec{r}_{2})$ sia antisimmetrica si può realizzare in 2 modi:
$$
	\psi(\vec{r}_{1},\vec{r}_{2})=\phi_{S}(\vec{r}_{1},\vec{r}_{2})\cdot \chi_{A}(1,2)
$$
Con $\phi_{S}(\vec{r}_{1},\vec{r}_{2})=\phi_{S}(\vec{r}_{2},\vec{r}_{2})$
Oppure:
$$
	\psi(\vec{r}_{1},\vec{r}_{2})=\phi_{A}(\vec{r}_{1},\vec{r}_{2})\cdot \chi_{S}(1,2)
$$
con $\phi_{A}(\vec{r}_{1},\vec{r}_{2})=-\phi_{A}(\vec{r}_{2},\vec{r}_{1})$.

### Atomi di Elio

Approssimo $H$ come:
$$
	H_{0}=\sum^2_{k=1} \left( \frac{|p_{k}|^2}{2\mu}- \frac{2e^2}{r_{k}} \right)
$$
$$
	\psi = \prod^2_{k=1} \psi_{n_{k}l_{km_{k}}} (\vec{r}_{k})
$$
L'autovalore di questi stati è:
$$
	E=-\frac{\mu e^2}{2\hbar^2}\cdot \underbrace{2^2}_{Z^2} \cdot \sum^2_{k=1} \frac{1}{n^2_{k}}
$$
$H_{0}$ non dipende dallo spin e per ogni $\psi_{nlm}(\vec{r})$ ci sono 2 stati con la stessa $E_{n}$.
$$
	\psi=\prod^2_{k=1} \Bigr[ \psi_{n_{k}l_{k}m_{k}}(\vec{r}_{k}) \chi_{k}^{\pm}\Bigr]\equiv \prod^2_{k=1} \psi_{n_{k}l_{k}m_{k}s_{k}}(\vec{r}_{k})
$$
La $\psi$ complessiva dev'essere antisimmetrica nello scambio:
$$
	\{ n_{1},l_{1},m_{1},s_{1} \} \leftrightarrow  \{ n_{1},l_{1},m_{1},s_{2} \}
$$
(Principio di Esclusione di Pauli).
Nel caso dell'elio possiamo trovare lo stato fondamentale nel seguente modo:
$$
	\psi_{0}^{\text{He}}(\vec{r}_{1},\vec{r}_{2})=\psi_{100}(\vec{r}_{1})\psi_{100}(\vec{r}_{2})\chi_{A}(1,2)
$$
$$
	E_{0}^{\text{He}}= -\frac{\mu e^2}{2\hbar^2}4\cdot2 \sim - 109\, \text{eV}
$$
Sperimentalmente si trova $-79$ eV.
Guardando agli stati eccitati, le possibilità si moltiplicano.
$$
	\psi^{\text{He}}_{nlm,\pm}(\vec{r}_{1},\vec{r}_{2}) \propto \bigr[\psi_{nlm}(\vec{r}_{1})\psi_{100}(\vec{r}_{2})\pm(1 \leftrightarrow 2)\bigr]\chi^A_{S}(1,2)
$$
Prendendo il $+$ e di conseguenza $\chi^A$ troviamo una famiglia di stati, che chiamiamo "Paraelio", nel caso opposto troviamo una famiglia detta "Ottoelio".
Le linee spettrali di queste due famiglie sono diverse.
Gli stati di Paraelio sono meno legati rispetto a quelli di Ottoelio.

Particelle a spin intero: FOTONI
Vedi emissione forzata fotoni e come genera i laser.
Idem per la superfluidità dell'$\text{He}_{4}$(Bosone).

Spin Semi-Intero: elettroni, protoni, neutroni -> Tavola periodica

### Teoria delle perturbazioni indipendente dal tempo

Supponiamo di avere un'Hamiltoniana molto complesa $H$, allora provo a scriverla come un'Hamiltoniana semplice sommata con una più complessa (denominata perturbazione), governata da un parametro piccolo.
$$
	H=H_{0}+\lambda H_{1}
$$
1. Ipotizziamo di avere diagonalizzato $H_{0}$ 
$$
H_{0}\psi_{n}^{(0)} = E_{n}^{(0)} \psi_{n}^{(0)}
   $$
   Per il momento supponiamo $E_{n}^{(0)}$ non DEGENERI
$$
	(\psi_{n}^{(0)},\psi_{m}^{(0)})=\delta_{nm}
   $$
Se $\lambda$ è sufficientemente piccolo, possiamo sviluppare $H$ in serie di Taylor.
$$
	\psi_{n}=\psi_{n}^{(0)} + \lambda \psi_{n}^{(1)}+\lambda^2 \psi_{n}^{(2)}+\dots
$$
$$
	E_{n}=E_{n}^{(0)}+\lambda E_{n}^{(1)}+ \lambda^2 E_{n}^{(2)}
$$
___
$$
	\begin{aligned}
	&(H_{0}+\lambda H_{1})(\psi_{n}^{(0)}+\lambda \psi_{n}^{(1)}+\lambda^2\psi_{n}^{(2)}+\dots)=
	\\&=(E_{n}^{b}+\lambda E_{n}^{(1)}+\lambda^2E_{n}^{(2)}+\dots)(\psi_{n}^{(0)}+\lambda \psi_{n}^{(1)}+\lambda^2\psi_{n}^{(2)}+\dots)
	\end{aligned}
$$
Ordine per ordine su $\lambda$:
$$
	\begin{aligned}
	&\lambda^0: \qquad H_{0} \psi_{n}^{(0)}=E_{n}^{(0)}\psi_{n}^{(0)}\\
	&\lambda^1: \qquad H_{0} \psi_{n}^{(1)}+H_{1}\psi_{n}^{(0)}=E_{n}^{1}\dots
	\end{aligned}
$$
copia da appunti per incapacità di leggere la lavagna

...
...
...

Energie al primo ordine $E_{n}^{(1)}\implies$ moltiplico solamente per $\psi_{n}^{(0)}$.
$$
	\cancel{(\psi_{n}^{(0)},H_{0}\psi_{n}^{(1)})}+(\psi_{n}^{(0)}, H_{1} \psi_{n}^{(0)})=\cancel{E_{n}^{0}(\psi_{n}^{(0)}, \psi_{n}^{(1)})}+E_{1}
$$
Dunque:
$$
	E_{n}^{(1)}= (\psi_{n}^{(0)}, H_{1} \psi_{n}^{(0)}) = \bra{n,0} H_{1} \ket{n,0} 
$$

Autofunzioni al primo ordine, $\psi_{n}^{(1)}$.
FINISCI A CASA


