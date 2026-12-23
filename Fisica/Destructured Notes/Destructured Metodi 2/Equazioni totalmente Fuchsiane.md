Nel corso di metodi 2 ci concentriamo su equazioni TOTALMENTE fuchsiane, cioè equazioni per le quali TUTTE le singolarità sono punti Fuchsiani.

Supponiamo ci siano $n$ punti fuchsiani $\xi_{i}$. $P(z)$ deve essere necessariamente la somma di tanti termini del seguente tipo:
$$
	P(z)=\frac{A_{1}}{z-\xi_{1}}+\frac{A_{2}}{z-\xi_{2}}+\dots+\frac{A_{n}}{z-\xi_{n}}
$$
Nel caso in cui l'infinito sia regolare devo trovare che $\sum_{i} A_{i}=2$ per quanto già visto nelle equazioni non totalmente fuchsiane.

Per $Q(z)$ la forma è meno ovvia. Possiamo iniziare scrivendo:
$$
	Q(z)=\frac{q_{2n-4}(z)}{(z-\xi_{1})^2(z-\xi_{2})^2\dots(z-\xi_{n})^2}
$$
Il polinomio $q_{2n-4}(z)$ non è completamente determinato. (Il grado del polinomio è $2n-4$ per accomodare il caso di infinito regolare).
Posso riscriverlo in serie come:
$$
	Q(z)=\sum_{i=1}^n \left( \frac{\hat{B}i}{(z-\xi_{i})^2}+ \frac{C_{i}}{(z-\xi_{i})} \right)
$$
Se l'$\infty$ è fuchsiano queste forme variano leggermente.

**Oss:** nell'intorno di un singolo punto il ragionamento di Fuchs che abbiamo rivisto in precedenza continua ad essere valido.

Possiamo dimostrare che conoscendo la posizione dei punti fuchsiani la funzione $P$ è completamente determinata ma lo stesso non vale per $Q$. Possiamo infatti determinare i coefficienti $\hat{B}_{i}$ ma non i coefficienti $C_{i}$:
$$
	\begin{cases}
	p_{0}=\lim_{ z \to \xi_{i} } P(z)(z-\xi_{i})=A_{i} \\
	q_{0}=\lim_{ z \to \xi_{i} } Q(z)(z-\xi_{i})^2=\hat{B}_{i}  
	\end{cases}
$$
possiamo risolvere l'equazione indiciale:
$$
	\rho^2+(A_{i}-1)\rho + \hat{B}_{i}=0
$$
così facendo troviamo $\alpha_{i}\beta_{i}=\hat{B}_{i}$ e $\alpha_{i}+\beta_{i}=1-A_{i}$.
**Oss:**
$$
	\sum^n_{i=1} (\alpha_{i}+\beta_{i})=\sum^n_{i=1} (1-A_{i})=n-2
$$
(nel caso in cui l'eq. sia regolare all'infito).
Dunque i vari $\alpha_{i}, \beta_{i}$ non sono tra loro indipendenti ma dipendono dai valori di $\alpha_{j}, \beta_{j}$.

Dunque la condizione di fuchsianità TOTALE restringe enormemente il numero di soluzioni possibili.

Proviamo a vedere cosa succede incrementando gradualmente il numero di punti Fuchsiani.

**Lezione associata:** [[8. Funzioni Ipergeometriche]]