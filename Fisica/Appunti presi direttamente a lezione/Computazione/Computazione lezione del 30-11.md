
Completa con immagini da slide

### Ripasso e pillole di teoria dell'informazione

Partiamo introducendo alcuni concetti base presi dalla teoria delle informazioni.
Definiamo la sorpresa legata all'avvenire di un evento $x_{i}$ come:
$$
	S(x_{i})=-\ln p(x_{i})
$$
Possiamo calcolare il valore atteso della sorpresa come:
$$
	H(x)=-\sum p(x_{i})\ln p(x_{i})
$$
Questa prende il nome di Entropia di Shannon e ci fornisce un modo di calcolare la quantità di informazione attesa da un certo set di eventi $\{ x_{i} \}$.
$H(x)$ è massima per distribuzioni di probabilità uniforme, cioè per $p(x_{i})=\frac{1}{n}$.
Questo fatto si può dimostrare facilmente con i moltiplicatori di Lagrange. (Prova a casa con ausilio delle slide).

Ricordiamo che data una distribuzione di probabilità congiunta $p(x,y)$ è sempre possibile costruire la distribuzione marginale come:
$$
	p(x)=\sum_{y}p(x,y)=\int dy\, p(x,y)
$$
Da qui possiamo ricostruire il teorema di Bayes:
$$
	p(x|y)=\frac{p(y|x)p(x)}{p(y)}
$$
In generale possiamo fattorizzare $p(x,y,z)$ in vari modi, ad esempio:
$$
	p(x,y,z)=p(x)p(y|x)p(z|x,y)
$$

A questo punto possiamo andare a definire l'entropia congiunta come:
$$
	H(x,y)=-\sum_{x,y} p(x,y) \ln p(x,y)
$$
e l'entropia condizionata:
$$
	H(x|y)=-\sum_{x,y}p(x,y) \ln p(x|y)
$$
nel logaritmo c'è la condizionata, mentre il peso è dato dalla probabilità congiunta.

Possiamo definire una nozione di distanza particolarmente utile in termodinamica stocastica, machine learning e meccanica statistica, la distanza di Kullback-Leibler:
$$
	D(p||q)=\sum_{i}p_{i}\ln\left( \frac{p_{i}}{q_{i}} \right) \geq 0
$$
Questa ci fornisce la distanza della distribuzione di probabilità $p$ da una distribuzione di probabilità $q$.
Per dimostrare che $D(p||q)\geq 0$ sfruttiamo il fatto che $x-1\geq \ln x\implies -\ln x<1-x$:
$$
	D(p||q)=\sum_{i}p_{i}\left( -\ln\left( \frac{q_{i}}{p_{i}} \right) \right)\geq \sum_{i} p_{i}\left( 1-\frac{q_{i}}{p_{i}} \right)=\sum_{i} p_{i}-\sum_{i} q_{i} = 0
$$
Nel caso in cui $q=p(x)p(y)$ abbiamo:
$$
	I(x,y)= \sum_{x,y} p(x,y) \ln\left( \frac{p(x,y)}{p(x)p(y)} \right)\geq0 
$$
Questa è un caso specifico di quella precedente ed è nulla solo quando le 2 variabili $x$ e $y$ sono indipendenti. Per tale motivo risulta particolarmente utile nella misura di quanto le due variabili siano una informativa dell'altra (misura cioè la mutua informazione).
Ulteriormente, con la definizione di probabilità condizionata, possiamo riscriverlo come:
$$
	I(x,y)=\sum_{x,y} p(x,y) \ln\left( \frac{p(x|y)\cancel{p(y)}}{p(x)\cancel{p(y)}} \right)=\sum_{x,y} p(x,y)\ln{p(x|y)}-\sum_{x,y}p(x,y)\ln p(x)
$$
Tramite la definizione di probabilità marginale, posso riscrivere il secondo termine come:
$$
	\sum_{x}\sum_{y}[p(x,y)]\ln p(x)=\sum_{x}p(x)\ln p(x)=H(x)
$$
Dunque:
$$
	I(x,y)=\sum_{x,y} p(x,y)\ln{p(x|y)}+H(x)=H(x)-H(x|y)\geq 0
$$
In modo analogo posso ottenere anche:
$$
	H(y)\geq H(y|x)
$$
Cioè l'informazione che ci fornisce l'evento $x$ (o $y$) è sempre maggiore di quella che ci avrebbe dato l'evento $x$ sapendo a priori $y$ (se ho meno informazioni di base, allora l'evento mi fornisce più informazioni).

Per la parte successiva ricordiamo la distribuzione canonica:
$$
	p(x_{i})= \frac{e^{ -\beta x_{i} }}{\sum e^{ -\beta x_{j}}}
$$
Janes riesce, partendo dalla teoria dell'informazione, a ritrovare questa distribuzione.

Partiamo dall'ipotesi di ambiente a temperatura costante $\implies \langle E \rangle=\sum p_{i}\varepsilon_{i}=\bar{E}$. Questo è il primo vincolo, mentre il secondo vincolo è la normalizzazione della distribuzione di probabilità.
A questo punto cerchiamo la distribuzione che ci fornisce il massimo dell'entropia usando i moltiplicatori di lagrange partendo dalle sole ipotesi che abbiamo dato:
$$
	L(p)=-\sum p_{i}\ln p_{i}-\alpha \left( \sum p_{i}-1 \right)-\beta\left( \sum p_{i}\varepsilon -\bar{E} \right)
$$
Deriviamo rispetto a $p_{k}$:
$$
	\frac{ \partial L }{ \partial p_{k} }=-\ln p_{k}-1-\alpha-\beta\varepsilon_{k}=0 
$$
$$
	\implies \ln p_{k}=-\lambda-\beta\varepsilon_{k}\implies p_{k}=e^{ -\lambda-\beta \varepsilon_{k} }
$$
Ora andiamo a sommare sui $k$:
$$
	1=\sum_{k}p_{k}=e^{ -\lambda }\sum_{k} e^{ -\beta \varepsilon_{k} }
$$
Dunque:
$$
	p_{k}= \frac{e^{ -\beta \varepsilon_{k} }}{\sum e^{ -\beta \varepsilon_{j}}}=\frac{e^{ -\beta \varepsilon_{k} }}{Z}
$$
Questo è lo stesso approccio che si trova nei testi moderni di meccanica statistica, James fu il primo ad adottare questo approccio.

A questo punto riprendendo la definizione di Entropia termodinamica all'equilibrio termico:
$$
	\left( \frac{1}{T} \right)= \frac{ \partial S }{ \partial E } 
$$
troviamo $\beta=\frac{1}{k_{B}T}$.
In particolare è possibile riscrivere l'entropia fisica come:
$$
	S=-k_{B} H=-k_{B} \sum_{i} p_{i}\ln p_{i}
$$
D'ora in poi useremo questa.


### Introduzione alla termodinamica stocastica

La termodinamica stocastica si occupa dello studio di sistemi mesoscopici. Di recente è stato dimostrato che sistemi di questo tipo sono studiabili arbitrariamente fuori dall'equilibrio.

Consideriamo un ambiete in un bagno termico a temperatura costante. A questo punto prendiamo un sistema che si muove liberamente in tale ambiente. Nel caso in cui la dimensione del sistema sia trascurabile rispetto alle dimensione dell'ambiente e il sistema sia poco influente sull'ambiente, è possibile dimostrare che il sistema è modellabile come un sistema markoviano.

Immaginiamo il nostro sistema immerso nell'ambiente come una serie di stati $j$ che possono saltare da uno all'altro con una certa probabilità $p_{j}$.
Sotto le ipotesi dette prima, posso descrivere il sistema nel seguente modo:
$$
	\frac{d}{dt}p_{i}=\sum_{j\neq i}w_{ij}p_{j}-w_{ji}p_{i}
$$
$w_{ij}$ è il rate di transizione da $j$ a $i$.
Questa è detta Master Equation.
Posso scriverla in modo ancora diverso:
$$
	=\sum_{j\neq i} w_{ij}p_{j}-e_{i}p_{i}
$$
dove $e_{i}$ è l'escape rate:
$$
	e_{i}=\sum_{j\neq i} w_{ji}
$$
Ma, se io pongo il termine diagonale $w_{ii}=-e_{i}$, allora posso ulteriormente riscrivere la Master Equation come:
$$
	\frac{d}{dt}p_{i}=\sum_{j}w_{ij}p_{j}
$$
Osservazione:
$$
	\sum_{j} w_{ji}=\sum_{j\neq i}w_{ji}+w_{ii}=0 \implies \sum_{j} w_{ji} f(i)=0
$$

Definiamo gli stati stazionari (steady state).

Uno stato $p^{ss}$ si dice stato stazionario se:
$$
	\sum_{j}w_{ij}p_{j}^{ss}=0
$$
Un sistema si dice autonomo se le $w_{ij}$ sono costanti (e in questo caso $\frac{d}{dt}p_{ss}=0$), in caso contrario il sistema non è autonomo.
Se un sistema è autonomo, allora raggiunge sempre il proprio stato stazionario.

Ipotizziamo un sistema autonomo e andiamo a studiare come varia nel tempo la distanza dallo stato stazionario, tramite la nozione di distanza che abbiamo introdotto in precedenza.
$$
	-d_{t}D(p|p^{ss})=- \frac{d}{dt} \sum p_{i}\ln\left( \frac{p_{i}}{p^{ss}} \right)=-\sum \dot{p}_{i}\ln\left( \frac{p_{i}}{p^{ss}} \right)-\sum p_{i} \frac{1}{p_{i}} \dot{p}_{i}+\sum p_{i} \frac{1}{p_{i}^{ss}}\dot{p}_{i}^{ss}
$$
Ricordando che nel caso autonomo $\dot{p}^{ss}_{i}=0$ e $\dot{p}_{i}=\sum_{i}w_{ij} p_{j}=0$ otteniamo:
$$
	=-\sum_{i,j} w_{ij}p_{j}\ln \left( \frac{p_{i}}{p_{i}}^{ss} \right)
$$
A questo punto aggiungo per comodità un termine nullo:
$$
	-\sum_{i,j} w_{ij}p_{j}\left( \ln\left( \frac{p_{i}}{p_{i}^{ss}} \right)+\ln \left( \frac{p_{j}^{ss}}{p_{j}} \right) \right)=-\sum_{ij}w_{ij}p_{j}\ln \frac{p_{i}p_{j}^{ss}}{p_{i}^{ss}p_{j}}\geq \sum_{ij}w_{ij}p_{j}\left( 1- \frac{p_{i}p_{j}^{ss}}{p_{i}^{ss}p_{j}} \right)
$$
ricordando che $\sum_{ij}w_{ij}p_{j}=0$ abbiamo:
$$
	d_{t}D(p|p^{ss})\leq \sum_{ij} w_{ij}\frac{p_{i}p_{j}^{ss}}{p_{i}^{ss}}=\sum_{ij}w_{ij}p_{j}^{ss}=0
$$
Dunque la distanza tra il mio stato e quello stazionario è decrescente e il mio sistema progredisce in direzione dello stato stazionario!

Ci siamo occupati di questo problema da un POV matematico, la fisica invece?

Introduciamo una relazione tra $w_{ij}$ e $w_{ji}$, detto *local detailed balance*.
$$
	\frac{w_{ij}}{w_{ji}}=\exp\left[-\frac{\varepsilon_{i}-\varepsilon_{j}}{kT}\right]
$$
La fisica entra in gioco qua. Con la Master Equation e questa relazione, possiamo derivare la termodinamica del processo.
Usiamo la seguente convenzione:
$$
	\Delta E = Q+W
$$
Sappiamo:
$$
	E=\langle \varepsilon \rangle =\sum p_{i}\varepsilon_{i}
$$
Calcoliamo la variazione di energia nel tempo:
$$
	\dot{E}=\underbrace{\sum \dot{p}_{i}\varepsilon_{i}}_{\dot{Q}}+\underbrace{\sum p_{i}\dot{\varepsilon}_{i}}_{\dot{W}}
$$
Sistemi autonomi sono quelli su cui non agisce lavoro, dunque, nel caso di sistemi autonomi abbiamo $\dot{W}=0$.
Sostituiamo su $\dot{Q}$ la Master's Equation:
$$
	\dot{Q}=\sum_{ij}w_{ij}p_{j}(\varepsilon_{i}-\varepsilon_{j})=\frac{1}{2}\left[ \sum_{ij} w_{ij}p_{j}(\varepsilon_{i}-\varepsilon_{j})+\sum_{ij}w_{ij}p_{i}(\varepsilon_{j}-\varepsilon_{i}) \right]= \frac{1}{2}\sum_{ij} (w_{ij}p_{j}-w_{ji}p_{i})(\varepsilon_{i}-\varepsilon_{j})
$$

Sostituiamo il detailed balance all'interno di questo:
$$
	(\varepsilon_{i}-\varepsilon_{j})=-kT \ln \frac{w_{ij}}{w_{ji}}
$$
Dunque:
$$
	-\frac{\dot{Q}}{T}=\frac{k}{2}\sum_{ij}(w_{ij}p_{j}-w_{ji}p_{i})\ln \frac{w_{ij}}{w_{ji}}
$$
Questa è l'entropia rilasciata all'ambiente.
$$
	S=-k\sum_{i}p_{i}\ln p_{i}\implies dS=-k\sum_{i}\dot{p}_{i}\ln p_{i}
$$
Posso riscriverla come:
$$
	\dot{S}=-k\sum_{ij} w_{ij}p_{j}\ln \frac{p_{i}}{p_{j}}=\frac{k}{2}\left( \sum_{ij} w_{ij}p_{j}\ln \frac{p_{j}}{p_{i}}-\sum_{ij}w_{ji}p_{i}\ln \frac{p_{j}}{p_{i}} \right)=\frac{k}{2}\sum_{ij}(w_{ij}p_{j}-w_{ji}p_{i})\ln \frac{w_{ij}}{w_{ji}}
$$
Combiniamo i 2 a formare la produzione di entropia totale dell'universo:
$$
	\dot{\sigma}=-\frac{\dot{Q}}{T}+\dot{S}=\frac{k}{2}\sum_{ij}(w_{ij}p_{j}-w_{ji}p_{i})\ln \frac{w_{ij}p_{j}}{w_{ji}p_{i}}\geq 0
$$
Maggiore di $0$ perchè il primo e il secondo termine hanno sempre lo stesso segno.

