
**Essenziale:** [[Autofunzioni del momento angolare, armoniche sferiche]]

Nel caso di potenziali centrali sappiamo che le coordinate sferiche sono la scelta più comoda, ma abbiamo un problema, la presenza del laplaciano nell'eds. 
Riscriviamo quindi il laplaciano in coordinate sferiche.
Lo studio del laplaciano equivale allo studio di $|\vec{p}|^2$.
$$
	|\vec{p}|^2=\left| \frac{\vec{r}\cdot \vec{p}}{{r}}\right|^2+\left| \frac{\vec{r}\wedge \vec{p}}{r}\right|^2=p_{r}^2+\frac{|\vec{L}|^2}{r^2}
$$
Problema:
$$
	p_{r}\equiv \frac{\vec{r}\cdot \vec{p}}{r}
$$
non è Hermitiano nè, tantomeno, autoaggiunto!
$$
	\frac{\vec{r}\cdot \vec{p}}{r}=-i\hbar \frac{\vec{r}\cdot \vec{\nabla}}{r}=-i\hbar\left( \frac{x}{r}\frac{ \partial  }{ \partial x } +\frac{y}{r}\frac{ \partial  }{ \partial y } +\frac{z}{r}\frac{ \partial  }{ \partial z }  \right)=-i\hbar \frac{ \partial  }{ \partial r } 
$$
e $\frac{ \partial  }{ \partial r }$ non è Hermitiano quando usiamo la corretta misura di integrazione per le coordinate sferiche ($r^2 dr$).

Definisco un operatore autoaggiunto. Come?
Sfrutto il fatto che $(xp_{x})^{\dagger}=p_{x}x$.
$$
	p_{r}\equiv \frac{1}{2}\left( \frac{\vec{r}}{r}\cdot \vec{p}+\vec{p}\cdot \frac{\vec{r}}{r} \right)=-\frac{i\hbar}{2}\left( \frac{\vec{r}}{r}\cdot \vec{\nabla}+\vec{\nabla}\cdot \frac{\vec{r}}{r} \right)
$$
Voglio riscriverlo in maniera più furba, tale che agisca sempre a destra.
$$
\begin{aligned}

	\vec{\nabla}\cdot\left( \frac{\vec{r}}{r}f \right)&=\frac{\vec{r}}{r}\cdot \vec{\nabla f}+\frac{f}{r} \vec{\nabla}\cdot \vec{r}+\vec{r}f\nabla\left( \frac{1}{r} \right)=\\
	&=\frac{\vec{r}}{r} \cdot \vec{\nabla}f+\frac{3}{r}f-\frac{1}{r}f=\frac{\vec{r}}{r}\cdot \vec{\nabla}f+\frac{2}{r}f
\end{aligned}
$$
e ottengo:
$$
	p_{r}=-i\hbar \left( \frac{ \partial  }{ \partial r } +\frac{1}{r} \right)
$$
$$
	p_{r}^2=-\hbar^2\left( \frac{ \partial  }{ \partial r } +\frac{1}{r} \right)^2=-\hbar^2 \frac{1}{r^2}\frac{ \partial  }{ \partial r } \left( r^2 \frac{ \partial  }{ \partial r }  \right)=-\hbar^2 \left( \frac{ \partial^2  }{ \partial r^2 } +\frac{2}{r}\frac{ \partial  }{ \partial r }  \right)
$$
A questo punto è lecito chiedersi, $p_{r}^2$ è autoaggiunto o solo Hermitiano? Devo fare delle restrizioni sul dominio?

Immagino di avere $\psi(r)\sim \frac{1}{r}$ per $r\to{0}$, $\overset{?}{\in}L^2(\mathbb{R}^3)$
$$
	\int_{0}^\infty dr \, r^2 |\psi(r)|^2
$$
è sempre integrabile in $0$, già $\psi(r)\sim \frac{1}{r^2}$ non lo è.
Se vi applico $p^2_{r}$ invece? Se $\psi(r)\sim \frac{1}{r}$, allora $p^2_{r}\psi(r)\sim \frac{1}{r^3} \not\in L^2 (\mathbb{R}^3)$.
Dunque $\psi(r)$ non è nel dominio di $p^2_{r}$.

ricordando che $|\vec{p}|^2\to-\hbar^2 \Delta$:
$$
	\Delta = \frac{1}{r^2} \frac{ \partial  }{ \partial r } r^2 \frac{ \partial  }{ \partial r } -\frac{|\vec{L}|^2}{\hbar^2 r^2}
$$
Ora possiamo sostituire tutto nell'edS e risolvere per separazione di variabili.
$$
	\left( \frac{p_{r}^2}{2\mu}+\frac{|\vec{L}|^2}{2\mu r^2}+V(r)-E\right)\psi(\vec{r})=0
$$
fattorizzo la soluzione:
$$
	\psi(\vec{r})=\psi(r)Y(\theta,\varphi)
$$
e ottengo:
$$
	Y(\theta,\varphi)\left[ \frac{p^2_{r}}{2\mu}+V(r)-E \right]\psi(r)+\frac{\psi(r)}{2\mu r^2}|\vec{L}|^2 Y(\theta,\varphi)=0
$$
$$
	\frac{1}{\psi(r)}\left[ \left( \frac{p_{r}^2}{2\mu} \psi(r) \right)+V(r)-E \right]2\mu r^2=-\frac{1}{Y(\theta,\varphi)}|\vec{L}|^2Y(\theta,\varphi)=-\lambda
$$
e ottengo 2 equazioni:
$$
	|\vec{L}|^2Y(\theta,\varphi)=\lambda Y(\theta,\varphi)
$$
$$
	\left( \frac{p_{r}^2}{2\mu}+V(r)-E \right)\psi(r)=-\frac{\lambda}{2\mu r^2}\psi(r)
$$
La prima equazione ci dice che $Y(\theta,\varphi)$ è una qualsiasi armonica sferica, $Y^m_{l}(\theta,\varphi)$ e $\lambda=\hbar^2 l(l+1)$. 
Sostituiamo $\lambda$ nella seconda equazione:
$$
	-\frac{\hbar^2}{2\mu}\left( \frac{d^2}{dr^2}+\frac{2}{r} \frac{d}{dr} \right)\psi(r)+\left( V(r)+ \frac{\hbar l(l+1)}{2\mu r^2} \right)\psi(r)=E\psi(r)
$$
Equazione Radiale di Shrödinger.

Da questa è possibile ricondursi all'EdS ridotta nel seguente modo. Definiamo:
$$
	\chi(r)\equiv r\varphi(r)\implies \varphi(r)= \frac{\chi(r)}{r}
$$
Al che:
$$
	\begin{aligned}
	\frac{d\varphi}{dr}&=-\frac{1}{r^2} \chi(r)+\frac{1}{r} \frac{d\chi}{dr}\\
	\frac{d^2\varphi}{dr^2} &=\frac{2}{r^3} \chi(r) -\frac{2}{r^2} \frac{d\chi}{dr} +\frac{1}{r} \frac{d^2\chi}{dr^2}
	\end{aligned}
$$
sostituendo nell'edS il pezzo cinetico si semplifica a $\frac{1}{r} \frac{d^2\chi}{dr^2}$.
Il termine cinetico contiene un $\frac{1}{r}$ ma questo è presente anche in tutti gli altri e possiamo andare a semplificarlo.
Dunque:
$$
	\frac{d^2\chi}{dr^2}+\left[  \frac{2\mu}{\hbar^2}(E-V(r))-\frac{l(l+1)}{r^2} \right]\chi(r)=0
$$
Possiamo fare alcune considerazioni:
1. il termine $\frac{l(l+1)}{r^2}$ è un potenziale repulsivo proporzionale al momento angolare, si tratta dunque del termine centrifugo (barriera centrifuga).
$$
	V_{eff}(r)\equiv V(r)+ \frac{\hbar^2l(l+1)}{2\mu r^2}
$$
2. Un ICOC è costituita da $\{ H,L^2,L_{z} \}$. Infatti:
$$
	[L^2,p_{r}^2]=0\implies\left[ L^2,|\vec{p}|^2=p_{r^2}+\frac{|\vec{L}|^2}{r^2} \right]\implies[L^2,H]=0
$$
in quanto $H=\frac{|\vec{p}|^2}{2\mu}+V(r)$.
In modo analogo $[L_{z},H]=0$ e sappiamo già che $[L^2,L_{z}]=0$.
Nel caso classico avrei 6 osservabili, come atteso nel caso quantistico ne ho 3.
3. $\varphi(r)\to \varphi_{nl}(r)$ e ($E\to E_{n}$ per STATI legati). 
   La soluzione generale sarà:
$$
   	\psi(r,\theta,\varphi)=\sum_{n,l,m} c_{nlm} \varphi_{nl}(r)Y^{m}_{l}(\theta,\varphi)
   $$
4. Normalizzazione in coordinate polari sferiche:
$$
\begin{aligned}
	1&=(\psi_{nlm}, \psi_{nlm})\equiv \int d^3r |\psi_{nlm}|^3 \\
&=\int^\infty_{0} dr\, r^2\, |\varphi_{nl}|^2 \underbrace{\int^1_{-1} d\cos \theta \int^{2\pi}_0 d\varphi\, |Y_{l}^m(\theta,\varphi)|^2}_{=1} =\\
&=\int^\infty_{0} dr\, |\chi_{nl}|^2
\end{aligned}
$$
5. Condizioni al contorno per $\chi_{nl}(r)$
$$
	\chi_{nl}(r)\underset{r\to \infty}{\to} 0 \implies \chi_{nl}(r)\sim r^{-\alpha},\, \text{con } \alpha> \frac{1}{2}
$$
   Questa  richiesta non dipende dalla normalizzabilità ma è richiesta affinchè $\varphi_{nl}(r) \in \mathcal{D}(p_{r}^2)$.


**Lezione Associata:** [[9. Atomo di Idrogeno]]