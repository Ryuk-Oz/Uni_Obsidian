
Per le formule utili vedere la lezione precedente

Ripartiamo dalla teoria dell'informazione.
Landauer dimostrò che per resettare l'informazione contenuta in  un bit è sempre necessario un lavoro esterno. Nello specifico:
$$
	W\geq kT\ln 2
$$
Ma nel resettare i bit passo da uno stato di equilibro ad uno di disequilibrio e la termodinamica normale smette di andare bene ed entra in gioco la termodinamica stocastica.

Studiamo un modello semplice.
Ho 2 stati possibili $0$ e $1$ e un solo bagno termico a temperatura $T$.
Riprendendo i contenuti delle lezioni precedenti:
$$
	\dot{\sigma}=\dot{S}-\frac{\dot{Q}}{T}\geq 0 \implies \sigma=\Delta S-\frac{Q}{T}\geq 0
$$
$$
	\Delta E=W+Q
$$
Sto solo passando da uno stato di equilibrio ad uno di disequilibrio, senza variare l'energia del sistema ($\varepsilon_{i}=\varepsilon_{f}$) $\implies W=-Q$.
Dunque:
$$
	\Delta S=S_{f}-S_{i}=-k\left[ \left( \frac{1}{2}\ln \frac{1}{2}+\frac{1}{2}\ln \frac{1}{2} \right) -(\cancel{1\ln1}-\cancel{0 \ln 0}) \right]= k \ln 2
$$
Dunque la nostra produzione di entropia sarà:
$$
	\sigma= \Delta S- \frac{Q}{T}=k\ln2-\frac{Q}{T}\geq 0
$$
$$
	\implies -W=Q\geq kT \ln 2
$$
### Risoluzione del paradosso del diavolo di Maxwell

Szilard ha riformulato il paradosso in maniera ancora più semplice, trattabile in maniera mesoscopica.
Ci troviamo nella situazione in cui nel mio sistema è presente una sola particella. Senza sapere dove si trova la particella inserisco molto lentamente (senza compiere lavoro) un setto che divide il sistema in 2 parti distinte.
A questo punto effettuo una misura e in base al lato in cui si trova la particella posso estrarre lavoro del sistema. (Questo è stato dimostrato sperimentalmente con i quantum dots).
Alla fine la mia particella avrà spostato il setto fino a una parete e sarò tornato allo stato iniziale. Da qua posso ripetere il processo.
Sto violando il secondo principio?
Molti dicono che il processo di misura compie lavoro, ma Landauer dimostra con un esperimento mentale la possibilità di effettuare una misura senza compiere lavoro. Landauer attribuisce il lavoro al RESET del sistema.
All'atto pratico il lavoro viene compiuto in entrambe le cose:
$$
	W^m+W^r\geq 0
$$

Per il momento ipotizziamo che la misura non abbia supporto $\implies \Delta E=0$.
La misura della posizione della particella cambia la distribuzione di probabilità.
$$
	\Delta F^m=-T\Delta S^m=T(S_{i}-S_{f})=-Tk\left( \sum_{x}p(x)\ln(x)-\sum_{y}p(y)\sum_{x}p(x|y)\ln p(x|y) \right)
$$
dove $x$ è la posizione della particella prima della misura e $y$ è la misura dopo.
$$
	\sum_{x}p(x)\ln(p(x))=\sum_{x}\sum_{y}p(x,y)\ln p(x)
$$
$$
	p(x|y)p(y)=p(x,y)\implies p(x|y)=\frac{p(x,y)}{p(y)}
$$
Dunque:
$$
	\sum_{y}p(y)\sum_{x}p(x|y)\ln p(x|y)=\sum_{xy}p(x,y) \ln\left( \frac{p(x,y)}{p(y)} \right)
$$
E tutto insieme diventa:
$$
	\Delta F^m=kT\sum_{xy}p(x,y)\ln \frac{p(x,y)}{p(x)p(y)}=TI^m(x,y)\geq 0
$$
Cioè nell'atto della misurazione io creo mutua informazione che poi posso spendere in lavoro.
In particolare:
$$
	T\sigma=W^f-\Delta F^f \geq 0
$$
$f=$ "feedback"
In generale posso scrivere:
$$
	\Delta F= \Delta E_{x}+\Delta E_{y}-T\Delta S_{xy}=\Delta E_{x}+\Delta E_{y}-T\Delta S_{x}-T\Delta S_{y}+T\Delta I_{xy} 
$$
Ma in questo caso $\Delta S_{y}=0$ perchè il sistema non è fisico (l'azione di misurare non ha supporto).
Dunque:
$$
	T\sigma= W^f-\Delta F^f=W^f-\Delta F_{x}-\cancel{\Delta F_{y}}-T\Delta I_{xy}\geq 0
$$
$$
	\implies W^f-\Delta F^f\geq T(I_{xy}^D-I_{xy}^P)
$$
Alla fine del processo torno alla situazione iniziale, dunque $I_{xy}^D=0$ e:
$$
	W^f-\Delta F^f\geq-TI_{xy}^P\leq 0
$$
Sto violando il secondo principio della termodinamica.
Come mi salvo da questa situazione?
In realtà non possiamo dire che $\Delta F_{y}=0$ perchè nell'atto di misurare otteniamo informazione, la quale ha natura intrinsecamente fisica. Allora:
$$
	T\sigma =W-\Delta F_{x}-\Delta F_{y}-T\Delta I_{xy}\geq 0
$$

Riprendiamo il ciclo di Szilard:
1. Misura: ho un sistema $y$, lo accoppio temporaneamente con un sistema $x$ e questo mi produce una misura $y'$ e $x'$. Durante questa azione non vado a perturbare $x$ (ma $y$ sì), dunque avrò $x=x'$ e $y\neq y'$, allora:
$$
	\Delta F_{x}^m=0\implies W^m-\Delta F^m\geq T(I_{xy}^m-\cancel{I_{xy}^0})\geq 0
$$
2. Feedback: sfrutto la misura per compiere lavoro. Questa volta avrò che la distribuzione di $y$ resta invariata ma varia quella di $x$ $\implies \Delta F^f_{y}=0$.
$$
	W^f-\Delta F_{x}^f\geq T(\cancel{I_{xy}^f}-I_{xy}^m)=-TI_{xy}^m
$$
3. Reset: ritorno allo stato iniziale e resetto la memoria. Vedi esperimento di Bennet per capire meglio. Siccome faccio il reset, $y \neq y'$ e $x$ non lo tocco, pertanto:
$$
   	W^R-\Delta F_{y}^R\geq T(I_{xy}^R-I_{xy}^F)=0
   $$
   Se voglipo riportare $\Delta F_{y}^R$ allo stato iniziale $\implies \Delta F_{y}^R=-\Delta F_{y}^m$.
   $$
	W^R+\Delta F_{y}^m \geq 0
   $$
   Mettendo insieme tutti e 3 i processi:
   $$
	W^m+\Delta F_{y}^m+W^F-\Delta F_{x}^F+W^R+\Delta F_{y}^m\geq TI_{xy}^m-TI_{xy}^m=0
   $$
   E il secondo principio della termodinamica non è violato.
   L'ipotesi che l'informazione sia fisica ristabilisce la fisica.
   A seconda del setup sperimentale uno tra il reset e la misura (o entrambi) mi ristabilisce la fisica.

Facciamo un esempio.

Consideriamo un sistema molto semplice in cui non compiamo lavoro dall'esterno 
($\Delta E_{x}=\Delta E_{y}=0$).
$$
	T\sigma=W-\Delta F=W+T\Delta S_{xy}\geq 0
$$
infatti:
$$
	\Delta F=\Delta E_{x}+\Delta E_{y}-T\Delta S_{xy}
$$
Vedi disegno sistema. Dopo aver inserito il setto $X_{R}$ si può trovare in un punto qualsiasi e $y^R$ si può trovare a destra o sinistra con probabilità 1/2.
Dopo la misura $y$ sarà da uno o dall'altro lato.
Dunque:
$$
	S_{xy}^0=-k\left( \frac{1}{2}\ln \frac{1}{2}+\frac{1}{2}\ln \frac{1}{2} \right)=k \ln_{2}
$$
vedi Slide