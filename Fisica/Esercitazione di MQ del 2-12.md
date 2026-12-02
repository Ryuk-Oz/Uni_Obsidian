
Esercizio $2.1$.

Scrivi gli stati di Spin totale per un sistema di 2 elettroni.

$$
	S_{1}=\frac{1}{2},\, S_{2}=\frac{1}{2} \implies S=1,0
$$
Ogni elettrone ha due stati:
$$
	\ket{\frac{1}{2}, \frac{1}{2}} \text{ e } \ket{\frac{1}{2}, -\frac{1}{2}}  
$$
Scriviamo lo stato totale del sistema:
$$
	\ket{1,1}=\ket{\frac{1}{2}, \frac{1}{2}} \otimes \ket{\frac{1}{2}, \frac{1}{2}}  
$$
Verifichiamo che $\ket{1,1}$ sia davvero lo stato che ci interessa.
$$
	S^2 \ket{1,1}=2\hbar^2\ket{1 , 1}  =\hbar^2\left( \frac{1}{2} \frac{3}{2}+ \frac{1}{2} \frac{3}{2}+ \frac{1}{2} \frac{1}{2} \right) \ket{1,1} =\hbar^2 2 \ket{1,1} 
$$
Poi applichiamo l'operatore $S_{-}$.
$$
	S_{-}\ket{1,1}=\hbar \sqrt{ 2-1(1-1) }\ket{1,0}=\hbar \sqrt{ 2 }\ket{1,0} 
$$
Ricordando che.
$$
	\begin{aligned}
	&S_{-}\ket{1,1}=S_{-}\ket{1 /2, 1 /2}\otimes \ket{1 /2, 1/2} =\\
	& =(S_{1-}\ket{1 /2, 1 /2} )\otimes \ket{1 /2, 1 /2}  +\ket{1 /2, 1 /2}\otimes (S_{2-}\ket{1 /2, 1 /2} ) =\\
	&=\hbar\left( \ket{\frac{1}{2}, -\frac{1}{2}} \otimes \ket{\frac{1}{2}, \frac{1}{2}} +\ket{\frac{1}{2}, \frac{1}{2}} \otimes  \ket{\frac{1}{2}, -\frac{1}{2}}  \right)
	\end{aligned}
$$
$$
	\implies \ket{1,0}= \frac{1}{\sqrt{ 2 }} \left( \ket{\frac{1}{2}, -\frac{1}{2}} \otimes \ket{\frac{1}{2}, \frac{1}{2}} +\ket{\frac{1}{2}, \frac{1}{2}} \otimes  \ket{\frac{1}{2}, -\frac{1}{2}}  \right)
$$
Per simmetria troviamo che:
$$
	\ket{1, -1} =\ket{\frac{1}{2}, -\frac{1}{2}} \otimes  \ket{\frac{1}{2}, -\frac{1}{2}}   
$$
C'è uno stato rimanente $\ket{0,0}$.
Per trovarlo riprendiamo la formula di Clebsch-Gordan.
$$
	\ket{s,m}=\sum_{\begin{aligned}
	&m_{1},m_{2}\\
	m_{1}&+m_{2}=m
	\end{aligned}} C^{sm}_{s_{1}m_{1}s_{2}m_{2}} \ket{s_{1},m_{1}}\otimes \ket{s_{2}, m_{2}}  
$$
$$
	\implies \ket{0,0}=\alpha \ket{\frac{1}{2}, -\frac{1}{2}}\otimes \ket{\frac{1}{2}, \frac{1}{2}} + \beta \ket{\frac{1}{2}, \frac{1}{2}}\otimes  \ket{\frac{1}{2}, -\frac{1}{2}}  
$$
Ricordandoci la forma degli autovalori di $S^2$:
$$
	\begin{aligned}
	S^2 \ket{0,0}&=\hbar^2 \left( \alpha \ket{\frac{1}{2}, -\frac{1}{2}}\otimes \ket{\frac{1}{2}, \frac{1}{2}}+\beta \ket{ \frac{1}{2}, \frac{1}{2}}\otimes \ket{\frac{1}{2}, -\frac{1}{2}} \right) + \\
	&+\hbar^2 \left( \alpha \ket{\frac{1}{2}, \frac{1}{2}} \otimes \ket{\frac{1}{2}, -\frac{1}{2}} +\beta \ket{\frac{1}{2}, -\frac{1}{2}} \otimes \ket{\frac{1}{2}, \frac{1}{2}}  \right)=\\
	&=\hbar^2\left( (\alpha+\beta)\ket{\frac{1}{2}, \frac{1}{2}} \otimes \ket{\frac{1}{2}, -\frac{1}{2}}+(\alpha+\beta)\ket{\frac{1}{2},-\frac{1}{2}} \otimes \ket{\frac{1}{2}, \frac{1}{2}}   \right)
	\end{aligned}
$$
Ma sappiamo che:
$$
	S^2 \ket{0,0}=0\implies \alpha+\beta=0\implies \alpha=-\beta 
$$
dunque:
$$
	\ket{0,0} =\alpha\left( \ket{\frac{1}{2}, -\frac{1}{2}} \otimes \ket{\frac{1}{2}, \frac{1}{2}} -\ket{\frac{1}{2}, \frac{1}{2}} \otimes \ket{\frac{1}{2}, - \frac{1}{2}}  \right)
$$
Ulteriormente lo stato $\ket{0,0}$ dev'essere normalizzato, dunque $\alpha= \frac{1}{\sqrt{ 2 }}$.
Troviamo:
$$
\begin{aligned}

	&\text{tripletto} \begin{cases}
		\ket{1,1}=\ket{\frac{1}{2}, \frac{1}{2}} \otimes \ket{\frac{1}{2}, \frac{1}{2}}   \\ \\
		\ket{1,0}= \frac{1}{\sqrt{ 2 }} \left( \ket{\frac{1}{2}, -\frac{1}{2}} \otimes \ket{\frac{1}{2}, \frac{1}{2}} +\ket{\frac{1}{2}, \frac{1}{2}} \otimes  \ket{\frac{1}{2}, -\frac{1}{2}}  \right) \\
			\ket{1, -1} =\ket{\frac{1}{2}, -\frac{1}{2}} \otimes  \ket{\frac{1}{2}, -\frac{1}{2}}   
	\end{cases}\\
	&\text{singoletto}\begin{cases}
		\ket{0,0} =\frac{1}{\sqrt{ 2 }}\left( \ket{\frac{1}{2}, -\frac{1}{2}} \otimes \ket{\frac{1}{2}, \frac{1}{2}} -\ket{\frac{1}{2}, \frac{1}{2}} \otimes \ket{\frac{1}{2}, - \frac{1}{2}}  \right)
	\end{cases}	
\end{aligned}
$$

Alternativamente posso trovare $\ket{0,0}$ imponendo l'ortonormalità con gli altri stati:
$$ 
	\begin{aligned}
	\braket{ 1,0 |0,0  }=&\frac{1}{\sqrt{ 2 }}\left( \bra{\frac{1}{2}, \frac{1}{2}} \otimes  \bra{\frac{1}{2}, -\frac{1}{2}} + \bra{\frac{1}{2}, -\frac{1}{2}} \otimes \bra{\frac{1}{2}, \frac{1}{2}}  \right)\\
	&\left( \alpha \ket{\frac{1}{2}, \frac{1}{2}} \otimes  \ket{\frac{1}{2}, -\frac{1}{2}} +\beta \ket{\frac{1}{2}, -\frac{1}{2}} \otimes  \ket{\frac{1}{2}, \frac{1}{2}}  \right)  =\frac{1}{\sqrt{ 2 }}(\alpha+\beta)=0\implies \alpha=-\beta
	\end{aligned}
$$
Dove il prodotto tra i due in maniera esplicita diventerebbe:
$$
	\braket{ \frac{1}{2}, \frac{1}{2} | \frac{1}{2}, \frac{1}{2}  }  \braket{ \frac{1}{2},-\frac{1}{2} | \frac{1}{2}, -\frac{1}{2}  }=1  
$$
Le altre combinazioni sono nulle perchè $\bra{\frac{1}{2}, -\frac{1}{2}}$ e $\ket{\frac{1}{2}, \frac{1}{2}}$ sono ortogonali e viceversa.
Possiamo semplificare la notazione nel seguente modo:
$$
	\begin{cases}
	\ket{\frac{1}{2}, \frac{1}{2}}\otimes \ket{ \frac{1}{2}, \frac{1}{2}}=\ket{\uparrow\uparrow}    \\
	\ket{\frac{1}{2}, \frac{1}{2}}\otimes \ket{ \frac{1}{2}, -\frac{1}{2}}=\ket{\uparrow\downarrow}    \\
	\ket{\frac{1}{2}, -\frac{1}{2}}\otimes \ket{ \frac{1}{2}, \frac{1}{2}}=\ket{\downarrow\uparrow}    \\
	\ket{\frac{1}{2}, -\frac{1}{2}}\otimes \ket{ \frac{1}{2}, -\frac{1}{2}}=\ket{\downarrow\downarrow}   
	\end{cases}
$$
Qual è la dimensione dello spazio di Hilbert associato a questo sistema?
$$
	\text{dim}(\mathcal{H}_{1})=\text{dim}(\mathcal{H}_{2})=2
$$
$$
	\mathcal{H}=\mathcal{H}_{1}\otimes  \mathcal{H}_{2}=\mathcal{H}_{S=1} \oplus \mathcal{H}_{S=0}
$$
$$
	\implies \text{dim}(\mathcal{H})=\text{dim}(\mathcal{H}_{1})\text{dim}(\mathcal{H}_{2})=\text{dim}(\mathcal{H}_{S=1})+\text{dim}(\mathcal{H}_{S=0})
$$

#### Esercizio 2.2

Un elettrone ha momento angolare estrinseco $l=1$.
a) Scrivi tutti gli autostati di momento angolare totale $\vec{J}=\vec{L}+\vec{S}$ e determinare la loro scomposizione di Clebsch-Gordon.

b) Da esame di Febbraio 2025.
Un elettrone si muove in un potenziale radiale $V(r)$ con $l=1$ il sistema è soggetto a una perturbazione:
$$
	H'=\lambda \vec{L}\cdot \vec{S},\quad \lambda\ll 1
$$
Determinare la correzzione all'enrgia al primo ordine in $\lambda$ e indicare se e come cambia la degenerazione degli stati dopo la perturbazione.

Formula Utile:

Correzione dell'energia al primo ordine in $\lambda$ per un Hamiltoniana perturbata.
$$
	H=H_{0}+\lambda H'
$$
e $E_{n}=E_{n}^{(0)}+\lambda E_{n}^{(1)}+\dots$, con:
$$
	E_{n}^{(1)}= \bra{n}H'\ket{n}  
$$
dove $H_{0} \ket{n}=E_{n}^{(0)}\ket{n}$.

**SOLUZIONE**

$s= \frac{1}{2}$, $l=1$:
$$
	\implies j= \frac{3}{2}, \frac{1}{2}
$$
Gli stati possibili sono $6$, ($3\times 2= 4+2$).
Stati di momento angolare totale:
$$
	\ket{\frac{3}{2}, \frac{3}{2}} , \ket{\frac{3}{2}, \frac{1}{2}}, \ket{\frac{3}{2}, -\frac{1}{2}}, \ket{\frac{3}{2}, -\frac{3}{2}}   
$$
$$
	\ket{\frac{1}{2}, \frac{1}{2}}, \ket{\frac{1}{2}, -\frac{1}{2}}  
$$
Scomposizione di Clebsch-Gordan.
$$
	\begin{aligned}
	&\ket{\frac{3}{2}, \frac{3}{2}} = \ket{1,1} \otimes  \ket{\frac{1}{2}, \frac{1}{2}}\\
	&\ket{\frac{3}{2}, -\frac{3}{2}} = \ket{1, -1}  \otimes  \ket{\frac{1}{2}, -\frac{1}{2}} \\
	\end{aligned}
$$
Trovo gli altri usando l'operatore $J_{-}$.
$$
	\begin{aligned}
	J_{-}\ket{\frac{3}{2}, \frac{3}{2}}&=\hbar \sqrt{ \frac{3}{2}\left( \frac{3}{2}-1 \right)-\frac{3}{2}\left( \frac{3}{2}-1 \right) }\ket{\frac{3}{2}, \frac{1}{2}}  =\hbar \sqrt{ 3 }\,\ket{\frac{3}{2}, \frac{1}{2}} \\
	&=(L_{-}\ket{1,1} )\otimes \ket{ \frac{1}{2}, \frac{1}{2}}+\ket{1,1}\otimes \left( S_{-}\ket{\frac{1}{2}, \frac{1}{2}}  \right)=\\
	&=\hbar\left( \sqrt{ 2 }\ket{1,0}\otimes \ket{\frac{1}{2}, \frac{1}{2}}+\ket{1,1} \otimes \ket{\frac{1}{2}, -\frac{1}{2}}   \right)
	\end{aligned}
$$
$$
	\implies \ket{\frac{3}{2}, \frac{1}{2}} = \frac{1}{\sqrt{ 3 }}\left( \sqrt{ 2 }\ket{1,0}\otimes \ket{\frac{1}{2}, \frac{1}{2}} +\ket{1,1}\otimes \ket{\frac{1}{2}, -\frac{1}{2}}    \right)
$$
Per simmetria abbiamo anche lo stato:
$$
	\ket{\frac{3}{2}, -\frac{1}{2}} = \frac{1}{\sqrt{ 3 }}\left( \sqrt{ 2 }\ket{1,0} \otimes  \ket{\frac{1}{2}, -\frac{1}{2}}+\ket{1,-1}\otimes \ket{\frac{1}{2}, \frac{1}{2}}    \right)
$$
Ora per $j= \frac{1}{2}$:
$$
	\ket{\frac{1}{2}, \frac{1}{2}}=\alpha \ket{1,0}\otimes \ket{ \frac{1}{2}, \frac{1}{2}}+ \beta \ket{1,1}\otimes \ket{ \frac{1}{2}, \frac{1}{2}}     
$$
Determiniamo $\alpha$ e $\beta$ per fissare l'ortonormalità.
$$
	\braket{ \frac{3}{2}, \frac{1}{2} | \frac{1}{2}, \frac{1}{2} } =0
$$
$$
	\begin{aligned}
	0=\frac{1}{\sqrt{ 3 }}&\left( \sqrt{ 2 }\bra{1,0} \otimes  \bra{\frac{1}{2}, \frac{1}{2}} +\bra{1,1}\otimes  \bra{\frac{1}{2}, -\frac{1}{2}}   \right)\\
	&\left( \alpha \ket{1,0} \otimes \ket{\frac{1}{2}, \frac{1}{2}} +\beta \ket{1,1}\otimes \ket{\frac{1}{2}, -\frac{1}{2}}   \right)=\frac{1}{\sqrt{ 3 }}(\sqrt{ 2 }\alpha+\beta)\\
	&\implies \beta=-\sqrt{ 2 }\alpha
	\end{aligned}
$$
$$
	\braket{ \frac{1}{2}, \frac{1}{2} | \frac{1}{2}, \frac{1}{2}  }  =1
$$
ricordando che:
$$
	\ket{\frac{1}{2}, \frac{1}{2}}=\alpha\left( \ket{1,0}\otimes \ket{\frac{1}{2}, \frac{1}{2}}-\sqrt{ 2 }\ket{1,1}\otimes \ket{\frac{1}{2}, -\frac{1}{2}}     \right) 
$$
$$
	\implies	\braket{ \frac{1}{2}, \frac{1}{2} | \frac{1}{2}, \frac{1}{2}  }  =3\alpha^2=1 \implies \alpha= \frac{1}{\sqrt{ 3 }}
$$
e:
$$
	\ket{\frac{1}{2}, \frac{1}{2}}=\frac{1}{\sqrt{ 3 }}\left( \ket{1,0}\otimes \ket{\frac{1}{2}, \frac{1}{2}}-\sqrt{ 2 }\ket{1,1}\otimes \ket{\frac{1}{2}, -\frac{1}{2}}     \right) 
$$
Trovo $\ket{\frac{1}{2}, -\frac{1}{2}}$ per simmetria.

Risolviamo il punto b.
$$
	H'= \lambda \vec{L}\cdot \vec{S}
$$
Gli autostati per il sistema imperturbato con $V\equiv V(r)$ possono essere scritti come:
$$
	\ket{n,j,m_{j}} 
$$
La correzione dell'energia al primo ordine in $\lambda$ è:
$$
	E_{n,j,m_{j}}^{(1)}= \bra{n,j,m_{j}} H'\ket{n,j,m_{j}} 
$$
Possiamo riscrivere $H'$ in modo più conveniente:
$$
	H'=\frac{\lambda}{2} ((\vec{L}+\vec{S})^2-L^2-S^2)=\frac{\lambda}{2}(J^2-L^2-S^2)
$$
quindi $E_{n,j,m_{j}}^{(1)}$ è indipendente da $m_{j}, m_{s}$ o $m_{l}$.
$$
	E_{n,j,m_{j}}^{(1)}= \hbar^2 \frac{\lambda}{2} \left( j(j+1)-2-\frac{3}{4} \right)
$$
Prima della perturbazione tutti gli stati di $j$ hanno la stessa energia (degenerazione 6).
Dopo la perturbazione troviamo due energie possibili.
$$
	E^{(1)}_{j= \frac{3}{2}}=\frac{\hbar^2\lambda}{2}\left( \frac{15}{4}-2-\frac{3}{4} \right)=\frac{\hbar^2\lambda}{2}\qquad \text{ degenerazione 4}
$$
Oppure:
$$
	E_{j=\frac{1}{2}}^{(1)}=\frac{\hbar^2\lambda}{2}\left( \frac{3}{4}-2-\frac{3}{4} \right)=-\hbar^2 \lambda \qquad \text{degenerazione 2}
$$


