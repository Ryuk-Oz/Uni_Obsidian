
Recap degli episodi precedenti.

Abbiamo uno sistema termodinamico in un bagno termico (ambiente) che può saltare tra più stati in maniera markoviana, fornendogli calore o lavoro.
Posso scrivere l'evoluzione degli stati tramite una Master Equation:
$$
	d_{t}P_{i}=\sum_{j\neq i}W_{ij}p_{j}-W_{ji}p_{i}=\sum_{j\neq i}W_{ij}p_{j}-p_{i}e_{i}
$$
Andando a definire $-W_{ii}=\sum_{j\neq i}W_{ji}=e_{i}$ possiamo riscrivere la master equation come:
$$
	d_{t}P_{i}=\sum_{j}W_{ij}p_{j}
$$
In questo modo:
$$
	\sum_{j}W_{ji}=\sum_{j\neq i}W_{ji}+W_{ii}=0
$$
e:
$$
	\sum_{j}W_{ji}f(i)=0
$$
A questo punto avevamo introdotto il local detailed balance, che è una proprietà delle matrici $W_{ji}$:
$$
	\frac{W_{ij}}{W_{ji}}= e^{ - \frac{\varepsilon_{i}-\varepsilon_{j}}{kT} }
$$
Avevamo usato questo per descrivere sistemi fuori dall'equilibrio, arrivando infine a dire:
$$
		\dot{\sigma}=-\frac{\dot{Q}}{T}+\dot{S}=\frac{k}{2}\sum_{ij}(W_{ij}p_{j}-W_{ji}p_{i})\ln \frac{W_{ij}p_{j}}{W_{ji}p_{i}}\geq 0
$$
Cioè ho ritrovato il secondo principio della termodinamica (secondo clausius).
Troviamo che $\dot{\sigma}=0$ quando i $W_{ij}p_{j}=W_{ji}p_{i}$, che prende il nome di Bilancio Dettagliato.
$$
	W_{ij}p_{j}^{e}=W_{ji}p_{i}^{e}
$$
Per la normalizzazione sappiamo che:
$$
	\sum_{j}p_{j}^e=1=\sum_{j} \frac{W_{ji}}{W_{ij}}p_{i}^e=p_{i}^e \sum_{j}e^{ -(\varepsilon_{j}-\varepsilon_{i})/kT }=p_{i}^e e^{ \varepsilon_{i}/kT }\sum_{j}e^{ -\varepsilon_{j}/kT }
$$
Ulteriormente vogliamo che $p_{j}\neq 0$ per ogni $j$, vogliamo cioè che il processo sia irriducibile e reversibile (e ovviamente non ciclico), cioè ergodico.
Dunque:
$$
	p_{i}^e= \frac{e^{ -\varepsilon_{i}/kT }}{Z}
$$
che è la distribuzione canonica.
Dunque partendo da una situazione fuori equilibrio in un bagno termico a temperatura costante, nel momento in cui l'equilibrio viene raggiunto arriviamo alla situazione descritta dall'ensamble canonico, come atteso.

Ricordiamo la definizione di Energia Libera di Helmoltz all'equilibrio:
$$
	F=E-TS
$$
Possiamo definirla anche arbitrariamente fuori dall'equilibrio!
Definiamo come varia nel tempo l'energia libera:
$$
	\dot{F}=\dot{E}-T\dot{S}
$$
con:
$$
	\dot{E}=\dot{Q}+\dot{W}
$$
e: 
$$
	T\dot{\sigma}=T\dot{S}-\dot{Q}\geq 0
$$
Dunque:
$$
	\dot{F}=\dot{Q}+\dot{W}-\dot{Q}-T\dot{\sigma}=\dot{Q}+T\dot{\sigma}\implies \dot{\sigma}=\frac{\dot{W}-\dot{F}}{T} \geq 0
$$
Abbiamo trovato l'altra formulazione del secondo principio della termodinamica (quello di Kelvin-Planck).

Dimostriamo che il sistema evolve verso il minimo di energia.
$$
	kTD(p||p^e)=k\sum_{i}p_{i}\ln \frac{p_{i}}{p_{i}^e}=\underbrace{Tk\sum_{i}p_{i}\ln p_{i}}_{-TS}-kT\sum_{i}p_{i}\ln p_{i}^e
$$
E il secondo termine?
Ricordando che:
$$
	F=-kT\ln Z\implies p_{i}^e=\frac{e^{ -\varepsilon_{i}/kT }}{Z}=e^{ -(\varepsilon_{i}-F^e)/T }
$$
Sostituendolo nell'equazione di prima:
$$
\begin{aligned}
		kTD(p||p^e)&=-TS-kT\sum_{i}p_{i}[\ln e^{ -\varepsilon_{i}/kT }+\ln e^{ F^e/kT }]=\\
		&=-TS+\sum_{i}p_{i}\varepsilon_{i} -\sum p_{i}F^e=-TS+E-F^e=F-F^e\geq 0
\end{aligned}
$$
$$
	F\geq F^e
$$
Abbiamo anche visto che $D(p||p^e)$ è strettamente decrescente.
Quindi il sistema, se non perturbato, andrà progressivamente al valore minimo di energia libera, che corrisponde appunto all'energia libera all'equilibrio.


Dimostriamo l'esistenza di trasformazioni reversibili.
Partiamo da:
$$
	T\dot{\sigma}=\dot{W}-\dot{F}\geq 0
$$
Per avere una trasfbormazione reversibile che effettivamente vada a cambiare qualcosa devo avere una variazione del secondo ordine su $\dot{\sigma}$ (perchè voglio che la variazione di entropia sia trascurabile), riuscendo però ad avere variazioni del primo ordine su $\dot{W}$ e $\dot{F}$, in modo che queste siano effettivamente impattanti in qualche modo.
$$
	T\dot{\sigma}=\dot{W}-\dot{F}^e-d_{t}(F-F^e)
$$
$$
	\begin{aligned}
	d_{t}(F-F^e)&=d_{t}(kTD(p||p^e))=d_{t}\left( kT\sum p_{i}\ln p_{i}-kT\sum_{i}\ln p_{i}^e \right)\\
	&=kT\sum_{i}\dot{p}_{i}\ln p_{i}+\cancel{kT\sum_{i} \frac{p_{i}}{p_{i}}\dot{p}_{i}}-kT\sum_{i}\dot{p}_{i}\ln p_{i}^e-kT\sum_{i}p_{i}d_{t}(\ln p_{i}^e)=\\
	&=+kT\sum_{i}\dot{p}_{i}\ln \frac{p_{i}}{p_{i}^e}-kT\sum_{i}p_{i}d_{t}\ln p_{i}^e
	\end{aligned}
$$
$$
\begin{aligned}
	\dot{W}-\dot{F}^e&=\sum_{i}p_{i}\dot{\varepsilon}_{i}-d_{t}\left( \sum_{i}p_{i}F^e \right)=\\
	&=-kT\sum_{i}p_{i}d_{t}\ln e^{ -\varepsilon_{i}/kT }-kT\sum_{i}p_{i}d_{t}\ln e^{ F^e/kT }=-kT\sum_{i}p_{i}d_{t}\ln p_{i}^e
\end{aligned}
$$
Unendo le due cose troviamo:
$$
	T\dot{\sigma}=-kT\sum_{i}p_{i}d_{t}\ln p_{i}^e-kT\sum_{i}\dot{p}_{i}\ln \frac{p_{i}}{p_{i}^e}+kT\sum_{i}p_{i}d_{t}\ln p_{i}^e=-kT\sum_{i}\dot{p}_{i}\ln \frac{p_{i}}{p_{i}^e}
$$
(Ci siamo dimenticati di dire che $p_{i}^e$ è uno stato stazionario ma si vede facilmente, fai a casa sfruttando la definizione e il detailed balance).

Sviluppando $p_{i}$:
$$
	\begin{aligned}
	T\dot{\sigma}&=-kT\sum_{ij} W_{ij}p_{j}\ln \frac{p_{i}}{p_{i}^e}=-kT\sum_{ij}W_{ij}(p_{j}^e+\delta p_{j}+O(\delta p^2))\ln\left( \frac{p_{i}^e+\delta p_{i}}{p_{i}^e} \right)= \\
	&=-kT\sum_{ij}W_{ij}p_{j}^e \frac{\delta p_{i}}{p_{i}^e}-kT\sum_{ij}W_{ij}\delta p_{j}\frac{\delta p_{i}}{p_{i^e}}+\text{finisci dio cane}
	\end{aligned}
$$
E abbiamo trovato che nell'entropia compaiono solo termini al secondo ordine e:
$$
	\dot{\sigma}=\dot{S}-\frac{\dot{Q}}{T}\simeq 0\implies \dot{S}=\frac{\dot{Q}}{T}\implies \Delta S=\int \frac{dQ}{T}
$$
$$
	T\dot{\sigma}=\dot{W}-\dot{F}\simeq 0 \implies W=\Delta F
$$

### Limiti di estrazione teorica

Vediamo il non equilibrio come risorsa per compiere lavoro.
$$
	T\dot{\sigma}=\dot{W}-d_{t}F^e-kTd_{t}D(p||p^e)
$$
$$
	T\sigma=W-\Delta F^e-kT[D(p_{f}|p_{f}^e)-D(p_{i}|p_{i}^e)]
$$
Nel caso in cui stato iniziale e finale siano in equilibrio:
$$
	T\sigma=W-\Delta F^e
$$
come ci aspettiamo.
Cosa succede se partiamo da uno stato iniziale di non equilibrio?
$$
	W-\Delta F^{eq}-kT\cancel{D(p_{f}^e|p_{f}^e)}\geq -kTD(p_{i}|p_{i}^e)
$$

... ragionamenti che non ho capito
...
$$
	\cancel{T\sigma}=W-\cancel{\Delta F^e}-kT\cancel{D(p_{f}^e)|p_{f}^e}+kTD(p_{i}|p_{i}^e)\implies-W=kTD(p_{i}|p_{i}^e)\geq 0
$$
cioè il sistema compie del lavoro e ho trasformato tutto il disequilibrio in equilibrio passando per una trasformazione reversibile.

Consideriamo ora un sistema fuori dall'equilibrio a contatto con 4 bagni a temperature diverse (è fuori dall'equilibrio proprio perchè a contatto con 4 bagni diversi).

Supponiamo che io possa saltare da uno stato ad energia $\varepsilon_{i}$ ad uno con energia $\varepsilon_{j}$ sia per l'azione del bagno a $T_{1}$ che per quella del bagno a $T_{2}$. Qual è il rate del passaggio? Semplicemente diventa la somma dei rate associati ai 2 bagni.
$$
	W_{ij}=W_{ij}^{{1}}+W_{ij}^{2}
$$
In questo caso il detailed balance diventa dipendente dal bagno termico.
$$
	\frac{W_{ij}^\nu}{W_{ji}^\nu}= e^{ -(\varepsilon_{i}-\varepsilon_{j})/kT^\nu }
$$
E la Master's equation? Quella resta invariata.
$$
	d_{t}p_{i}=\sum_{j}W_{ij}p_{j}=\sum_{j}\sum_{\nu}W_{ij}^\nu p_{j}
$$
Il calore scambiato con il $\nu$-esimo serbatoio sarà:
$$
	\dot{Q}^\nu= \frac{kT^\nu}{2}\sum_{ij}(W_{ij}^\nu p_{j}-W_{ji}^\nu p_{i})\ln \frac{W_{ij}^\nu}{W_{ji}^\nu}
$$
Il calore scambiato totale:
$$
	\dot{Q}=\sum_{\nu}\dot{Q}^\nu
$$
Dunque:
$$
	\dot{S}_{e}=-\sum \frac{\dot{Q}^\nu}{T^\nu}
$$
Come cambiano la prima e la seconda legge?
$$
	\dot{E}=\dot{W}+\dot{Q}=\sum_{i}p_{i}\dot{\varepsilon}_{i}+\sum_{\nu}\dot{Q}^\nu
$$
$$
	\dot{\sigma}=\frac{k}{2}\sum_{ij\nu}(W_{ij}^\nu p_{j}-W_{ji}^\nu p_{i})\ln \frac{W_{ij}^\nu p_{j}}{W_{ji}^\nu p_{i}}\geq 0
$$
In questa situazione lo studio dell'equilibrio diventa più complicato.
$$
	\dot{\sigma}=0\iff W_{ij}^\nu p_{j}=W_{ji}^\nu p_{i}\; \forall \nu
$$
cioè ho una condizione che deve verificarsi per ogni bagno termico.
Se mi trovo all'equilibrio lo stato sarà sempre stazionario, ma questa volta non è detto il contrario.






