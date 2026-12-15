
Termodinamica a livello di una singola traiettoria.
![[Pasted image 20261210133919.png]]
Le righe blu rappresentano i livelli energetici, $x$ è la traiettoria del sistema.
Uno schema di questo tipo ci descrive i tempi di permanenza del sistema in vari stati energetici.
Possiamo descrivere la variazione nel tempo della probabilità di trovare il sistema nel primo livello ($P_{1}$) nel seguente modo:
$$
	d_{t}P_{1}=\sum^3_{j=1}W_{1j}P_{j}=\sum_{j\neq 1} W_{1j}P_{j}-e_{1}P_{1}
$$
con $e_{1}=$ "escape rate".
$$
	e_{i}=\sum_{j\neq 1} W_{ji}
$$
Possiamo descrivere la variazione di energia del sistema in funzione della traiettoria:
$$
	\Delta U[x]=W[x]+q[x]
$$
con
$$
	q[x]= \sum_{\nu}q^{\nu}[x]=\varepsilon_{N}(\lambda_{T})-\varepsilon_{0}(\lambda_{0})
$$
Da fuori posso anche modificare i livelli energetici nel tempo (come si vede nella figura), nel fare ciò compio lavoro sul sistema. (Alla lavagna il primo disegno ha i valori energetici disegnati su di una griglia rettilinea, poi compio lavoro e le deformo.)
Il salto da un livello all'altro sarà invece attribuibile allo scambio di calore.

Nel bilancio energetico scritto pocanzi, il lavoro svolto dipenderà dunque da come variano i livelli energetici nel tempo, mentre il calore dipenderà dai salti.
Con la termodinamica stocastica posso descrivere il bilancio energetico di una sigola traiettoria anzichè della media di tutte le traiettorie.
Sempre dal punto di vista della traiettoria è possibile andare a descrivere anche l'entropia.
$$
	\sigma[x]=\Delta S^{\text{sys}}[x]+\Delta S^{\text{env}}[x]
$$
$$
	\begin{aligned}
	\Delta S^\text{sys}&=S_{f}-S_{i}=-k\ln P_{N}(X[T])-(-k\ln P_{0}(X[0]))\\
	&=k\ln \frac{P_{0}(X[0])}{P_{N}(X[T])}
	\end{aligned}\implies \frac{P_{0}(X[0])}{P_{N}(X[T])}=e^{\frac{\Delta S}{k}} 
$$
A questo punto ricordiamo la definizione del rate del lavoro medio del sistema:
$$
	\dot{W}=\sum_{i}P_{i}\dot{\varepsilon}_{i} \; \text{ con }\; \dot{\varepsilon}_{i}=\frac{ \partial \varepsilon_{i} }{ \partial \lambda_{t} } \frac{d\lambda_{t}}{dt} 
$$
Il lavoro della singola traiettoria (nel tratto compreso tra 2 salti) sarà:
$$
	W_{[t_{j},t_{j+1}]}= \int^{t_{j+1}}_{t_{j}} \dot{\varepsilon}_{j}dt=\int^{t_{j+1}}_{t_{j}} d\varepsilon_{j}=\varepsilon_{j}(\lambda_{t_{j+1}})-\varepsilon_{j}(\lambda_{t_{j}})
$$
senza bisogno di introdurre i pesi $P_{j}$ che mi servirebbero invece per fare la media.

Applicando questo sull'intera traiettoria, troviamo:
$$
	W[x]=\sum_{j=0}^{N-1} \varepsilon_{j}(\lambda_{j+1})-\varepsilon_{j}(\lambda_{j})
$$
NOTAZIONE: $\varepsilon_{j}=\varepsilon_{X[t_{j}]}$ e $\lambda_{j}=\lambda_{t_{j}}$

La trattazione dello scambio di calore è più delicata, devo infatti tenere in considerazione con che cosa sto scambiando calore. Questa informazione sarà necessaria nel calcolo dell'entropia.
$\nu=\{ A,B, \dots \}=$ bacini con cui ho scambio di calore:
$$
	q^A[x]=\sum_{j=1}^{N-1}\delta(\nu,A)(\varepsilon_{j}(\lambda_{j})-\varepsilon_{j-1}(\lambda_{j}))
$$
Nel caso in cui avvenga scambio di calore con una sola sorgente questo si semplifica notevolmente.

Ora abbiamo tutto il necessario per riscrivere il **primo principio della termodinamica** al livello della traiettoria. (scambiando calore con una sola sorgente)
$$
	\Delta U[x]=W[X]+Q[X]=\sum_{j=0}^{N-1} [\varepsilon_{j}(\lambda_{j+1})-\varepsilon_{j}(\lambda_{j})]+\sum_{j=1}^{N-1}[\varepsilon_{j}(\lambda_{j})-\varepsilon_{j-1}(\lambda_{j})]
$$

Traiettoria che vengono percorse in maniera opposta (mantenendo la stessa direzione temporale) si dicono time reversed.
![[Pasted image 20261210141700.png]]
Le trasformazioni time-reversed hanno lavoro e calore scambiato opposti, ma l'area sottesa dalla traiettoria resta la stessa.
$$
		\sigma[x]=\Delta S^{\text{sys}}[x]+\Delta S^{\text{env}}[x]
$$
$\Delta S^{\text{sys}}$ la conosciamo da prima, mentre $\Delta S^{\text{env}}$ la conosciamo sapendo il calore scambiato con l'esterno:
$$
	\Delta S^{\text{env}}=-\sum_{\nu} \frac{q^\nu[x]}{T^\nu}
$$
Nel caso di un solo bagno termico scompaiono gli indici e:
$$
	\Delta S^{\text{env}}=-\sum_{j=1}^{N-1} \frac{\varepsilon_{j}((\lambda_{j})-\varepsilon_{j}(\lambda_{j+1}))}{T^j}
$$
Per calcolare $\sigma$ mi serve la probabilità di stare su una traiettoria $x$.
$$
	P(x)=P_{0}(x[0])\prod^{N-1}_{j=1}\text{jump}(j)\prod^{N-1}_{j=0}\text{dwell}(j)
$$
Le probabilità di saltare le conosciamo, si tratta semplicemente del rate di transizione $W_{j,j-1}$Come calcolo le probabilità di rimanere su di una traiettoria (dwell)?
Per calcolarla posso dividere il mio intervallo $[t_{j}, t_{j-1}]$ in molti intervalli infinitesimi e calcolare la probabilità di dwell per uno di questi intervalli piccoli:
$$
	P\left( \frac{\Delta t}{k} \right)=1-e_{j}\frac{\Delta t}{k}
$$
e la probabilità di restare per tutto l'intervallo sarà il prodotto tra le probabilità di restare per ogni intervallino infinitesimo:
$$
	P(t_{j},t_{j+1})=\prod_{k}\left( 1-e_{j}\frac{\Delta t}{k} \right)\simeq \prod_{k}e^{ -e_{j} \Delta t/k }=\exp\left( -\sum_{k}e_{j} \frac{\Delta t}{k} \right)
$$
Facendo il limite per $k$ che va a infinito troviamo:
$$
	P(t_{j},t_{j+1})=\exp\left( -\int^{t_{j+1}}_{t_{j}}e_{j}(t)dt \right)
$$
Mettendo tutto insieme troviamo:
$$
		P(x)=P_{0}(x[0])\prod^{N-1}_{j=1}W_{j,j-1}\prod^{N-1}_{j=0}\exp\left( -\int^{t_{j+1}}_{t_{j}}e_{j}(t)dt \right)
$$
Tornando alle traiettorie time-reverse:
Sia $\hat{x}=x(\hat{t})$ con $\hat{t}=T-(t-t_{0})$ la traiettoria time-reverse. Qual è la probabilità di trovarci nella traiettoria time reverse?
$$
	P(\hat{x})=P_{N}(x[T])\prod^{N-1}_{j=1}W_{j-1,j}\prod^{N-1}_{j=0}\exp\left( -\int^{\hat{t}_{j}}_{\hat{t}_{j-1}}e_{j}(t)dt \right)
$$
Il rapporto tra le 2 sarà:
$$
	\frac{P(x)}{P(\hat{x})}=\frac{P_{0}(x(0))}{P_{N}(x(T))} \prod^{N-1}_{j=1} \frac{W_{j,j-1}}{W_{j-1,j}}=\frac{P_{0}}{P_{N}}\prod^{N-1}_{j=1} \exp\left( -\frac{\varepsilon_{j}-\varepsilon_{j-1}}{kT^j} \right)
$$
Nell'ultimo passaggio abbiamo usato il local detailed balance.
Sostituendo il rapporto fra le 2 probabilità con l'entropia otteniamo:
$$
	\frac{P(x)}{P(\hat{x})}= e^{ -\frac{\Delta S}{k} }e^{ -\sum_{j} \frac{\varepsilon_{j}-\varepsilon_{j-1}}{kT^j} }=\exp\left( \frac{\Delta S}{k}-\sum_{j}\frac{\varepsilon_{j}-\varepsilon_{j-1}}{kT^j} \right)=\exp\left[ \frac{\left( \Delta S-\frac{Q}{T} \right)}{k} \right]=e^{ -\sigma[x]/k }
$$
Posso riscriverlo come:
$$
	P(x)\exp\left( -\frac{\sigma[x]}{k} \right)=P(\hat{x})
$$
Integrando in $dx$ da ambo i lati:
$$
	\int dx\, P(x)\exp\left( -\frac{\sigma[x]}{k} \right)=\int dx\, p(\hat{x})=1
$$
$$
	\implies \langle \exp\left( -\frac{\sigma[x]}{k} \right) \rangle =1
$$
ricordando la disuguaglianza di Jensen:
$$
 \langle \exp\left( -\frac{\sigma[x]}{k} \right) \rangle =1\geq \exp\left( -\frac{\langle \sigma(x) \rangle}{k}  \right)\implies \langle \sigma(x) \rangle \geq 0
$$
Dunque, se è vero che posso produrre traiettorie ad entropia negativa, quando vado a calcolarne la media avrò sempre entropia positiva. L'entropia può essere negativa a livello microscopico, a livello macroscopico e sempre positiva e a livello mesoscopico si vede già il trend di spostamento dell'entropia verso valori positivi.
![[Pasted image 20261210145121.png]]

Spostiamoci su di una domanda di natura simile. Qual è la probabilità di avere una traiettoria con un certo valore specifico di entropia?
$$
\int_{\sigma[x]=\Sigma} dx\, P(x)e^{ -\sigma[x]/k }=\int_{\sigma[x]=\Sigma} dx\, P(\hat{x})=\int_{\sigma[x]=-\Sigma} d\hat{x} \,P(\hat{x}) =P(\sigma=-\Sigma)
$$
Ma:
$$
	\int_{\sigma[x]=\Sigma} dxP(x)e^{ -\sigma[x]/k }=\int_{\sigma[x]=\Sigma}dxP(x)e^{ -\Sigma/k }=e^{ -\Sigma/k }P(\sigma=\Sigma)
$$
$$
	\implies \frac{P(\sigma=\Sigma)}{P(\sigma=-\Sigma)}=\exp\left( \frac{\Sigma}{k} \right)
$$
le traiettorie che fanno diminuire l'entropia sono esponenzialmente meno probabili di quelle che la fanno aumentare.

Sulle slide sono presenti altri conti e approfondimenti per l'esame.
In particolare la precisone:
$$
	\text{Prec}=\frac{\langle J \rangle ^2}{\langle J^2 \rangle }
$$
dove $J$ sono le correnti di probabilità.
Partendo da questo è possibile dimostrare alcune disuguaglianze.
$$
	\frac{\langle J \rangle ^2}{\langle J^2 \rangle }\geq \frac{\sigma}{2k}
$$
Più voglio una misura precisa, maggiore è la produzione di entropia.
Questa è una disuguaglianza di natura empirica, svolgendo i calcoli è possibile trovare uguaglianze più interessanti.
$$
		\frac{\langle J \rangle ^2}{\langle J^2 \rangle }\geq \frac{\sigma}{2k}= \frac{\langle \tanh\left( \frac{\sigma}{k} \right) \rangle }{1-\langle \tanh\left( \frac{\sigma}{k} \right) \rangle }= \frac{e^{ \langle \sigma \rangle /k  }-1}{2}
$$
l'ultimo risultato si riconduce a quello empirico nel limite in cui $\langle \sigma \rangle=0$.
Studi più recenti stanno guardando a quali siano i bound temporali.

