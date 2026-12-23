
**Essenziale:** [[Trasformazione di campi in meccanica quantistica]], [[Autovalori del momento angolare ed operatori gradino]]

Qual è lo spin di un sistema con 2 particelle dotate di spin diverso? Come si comporta invece una particella dotata sia di spin che di momento angolare?
$$
	\vec{S}_{\text{totale}}=\vec{S}_{1}+\vec{S}_{2}
$$
anche:
$$
	\vec{J}=\vec{L}+\vec{S}
$$
Come sempre la prima cosa che vogliamo fare è trovare una base di autostati per $S_{tot}$ e $J$.

Prima pero studiamo la struttura dello spazio di Hilbert di sistemi di questo tipo.

Per un sistema di 2 particelle con $s_{1}$ e $s_{2}$, lo spazio di Hilbert (legato al solo spin) per la particella 1, $\mathcal{H}_{1}$, ha dimensione $2s_{1}+1$. $\mathcal{H}_{2}$ per la particella $2$ ha dimensione $2s_{2}+1$.
$$
	\ket{s_{k},m_{k}} \in \mathcal{H}_{k}\quad k=1,2
$$
$$
	S_{k,z}\ket{s_{k},m_{k}}=\hbar m_{k}\ket{s_{k},m_{k}}  
$$
$$
	S^2_{k}\ket{s_{k},m_{k}}=\hbar^2 s_{k}(s_{k}+1)\ket{s_{k},m_{k}} 
$$
Lo spazio di Hilbert per spin totale è:
$$
	\mathcal{H}=\mathcal{H}_{1}\otimes \mathcal{H}_{2}
$$
Analogamente lo spazio di Hilbert TOTALE (non quello legato al solo spin) di una particella dotata di spin sarà:
$$
	\mathcal{H}=\mathcal{H}_{\text{spazio}}\otimes \mathcal{H}_{S}
$$
Dove $\mathcal{H}_{\text{spazio}}$ è lo spazio di Hilbert attribuibile ai gradi di libertà spaziali, la cui base può essere $\{ x,y,z \}$ , $\{ p_{x},p_{y},p_{z} \}$ , $\{ H,L^2,L_{z} \}$ ecc... in base a quali sono le simmetrie del sistema.

Da qua in poi per semplificare il problema ci occupiamo dello spazio di Hilbert legato ai soli gradi di liberta dello spin e chiamiamo $\mathcal{H}_S$ semplicemente $\mathcal{H}$ per comodità.
Tornando al caso di 2 particelle con spin diverso, lo stato $\ket{\psi}\in \mathcal{H}$ può essere scritto come.
$$
	\ket{\psi}=\ket{\psi_{1}}\otimes \ket{\psi_{2}}   
$$
dove $\ket{\psi_{k}}\in \mathcal{H}_{k}$.
Per studiare i prodotti tensoriali in maniera più chiara studiamo un esempio.

Condideriamo $s_{1}=1$ e $s_{2}=\frac{1}{2}$. Usiamo una base in cui:
$$
	\ket{1,0}=\begin{pmatrix}
	0 \\
	1 \\
	0
	\end{pmatrix} 
$$
$$
	\ket{\frac{1}{2}, \frac{1}{2}} = \begin{pmatrix}
	1 \\
	0
	\end{pmatrix} 
$$
Ricordando:
$$
	S_{1z}=\hbar\begin{pmatrix}
	1 & 0 & 0 \\
	0 & 0 & 0 \\
	0 & 0 & -1
	\end{pmatrix}\qquad S_{2z}=\frac{\hbar}{2}\begin{pmatrix}
	1 & 0 \\
	0 & -1
	\end{pmatrix}
$$
Dal prodotto tensoriale tra 2 oggetti di dimensione 3 e 2 ci aspettiamo un oggetto di dimensione 6 ($\text{dim}(\mathcal{H}_{1}=3, \, \text{dim}(\mathcal{H}_{2})=3\implies \text{dim}(\mathcal{H}_{1}\otimes \mathcal{H}_{2})=6)$.
$$
	\ket{1,0}\otimes \ket{1/2, 1/2}  = \begin{pmatrix}
	0 \\
	0 \\
	1 \\
	0 \\
	0 \\
	0
	\end{pmatrix}
$$
Adesso costruiamo gli operatori $\vec{S}_{1}$ e $\vec{S}_{2}$ ma nello spazio $\mathcal{H}=\mathcal{H}_{1}\otimes \mathcal{H}_{2}$.
$$
	\vec{S}=\vec{S}_{1}\otimes \mathbb{1}+\mathbb{1}\otimes \vec{S}_{2}
$$
Dove ho fatto il prodotto tensoriale con l'identità della dimensione dello spin opposto.
$$
	S_{1x}\otimes \mathbb{1}= \frac{\hbar}{\sqrt{ 2 }}\begin{pmatrix}
	0 & 1 & 0 \\
	1 & 0 & 1 \\
	0 & 1 & 0
	\end{pmatrix}\otimes \begin{pmatrix}
	1 & 0 \\
	0 & 1
	\end{pmatrix}=\frac{\hbar}{2}\begin{pmatrix}
	0 & 0  & 1 & 0 & 0 & 0\\
	0 & 0 & 0 & 1 & 0 & 0 \\
	1 & 0 & 0 & 0 & 1 & 0 \\
	0 & 1 & 0 & 0 & 0 & 1 \\
	0 & 0 & 1 & 0 & 0 & 0 \\
	0 & 0 & 0 & 1 & 0 & 0
	\end{pmatrix}
$$
Posso facilmente verificare che:
$$
	(S_{1x}\otimes \mathbb{1})(\ket{s_{1},m_{1}}\otimes \ket{s_{2},m_{2}} )=(s_{1x}\ket{s_{1},m_{1}} )\otimes \ket{s_{2},m_{2}} 
$$

#### Autovalori dello spin totale.

Cerchiamo gli autovalori di $\vec{S}$.
se $\ket{s,m}\in \mathcal{H}$ è un autostato di $\vec{S}$ totale.
$$
	S^2\ket{s,m}=\hbar^2s(s+1)\ket{s,m}  
$$
$$
	S_{z}\ket{s,m}=\hbar m \ket{s,m}  
$$
In generale:
$$
	\ket{s\,m} \neq \ket{s_{1}\,m_{1}} \otimes \ket{s_{2}\,m_{2}}  
$$
dove $\ket{s_{k}\,m_{k}}$ sono gli autostati di $S_{k}$.
Questo risulta chiaro quando andiamo a fare il conto esplicito.
$$
	S_{z}(\ket{s_{1}m_{1}} \otimes \ket{s_{2}m_{2}}) =(S_{1z}\ket{s_{1}m_{1}} )\otimes \ket{s_{2}m_{2}}+\ket{s_{1}m_{1}}\otimes (S_{2z}\ket{s_{2}m_{2}} )  
$$
Applicando quello che sappiamo sugli autovalori di $S_{z}$ troviamo:
$$
	S_{z}(\ket{s_{1}m_{1}} \otimes \ket{s_{2}m_{2}})=\hbar (m_{1}+m_{2})\ket{s_{1}m_{1}} \otimes \ket{s_{2}m_{2}} \implies \ket{s_{1}m_{1} }\otimes \ket{s_{2}m_{2}} \text{ è un autostato di }S_{z} 
$$

Per $S^2$ invece?
$$
	\begin{aligned}
	&S^2(\ket{s_{1}m_{1}}\otimes \ket{s_{2}m_{2}}  )= \\
	&=(S^2_{1}\ket{s_{1}m_{1}} )\otimes \ket{s_{2}m_{2}}+\ket{s_{1}m_{1}} \otimes (S_{2}^2\ket{s_{2}m_{2}} ) +2\sum_{i=xyz}(S_{1i}\ket{s_{1}m_{1}} )\otimes (S_{2i}\ket{s_{2}m_{2}} )=\\
	&=\hbar^2(s_{1}(s_{1}+1)+s_{2}(s_{2}+1)+2m_{1}m_{2})\ket{s_{1}m_{1}}\otimes \ket{s_{2}m_{2}} +2\sum_{i=xy}(S_{1i}\ket{s_{1}m_{1}}\otimes S_{2i}\ket{s_{2}m_{2}}  ) 
	\end{aligned}
$$
Per calcolare gli autostati di $S_{x}$ e $S_{y}$ possiamo usare gli operatori $S_{\pm}$.
$$
	\begin{aligned}
	2(S_{1x}\otimes S_{2x}+S_{1y}\otimes S_{2y})=\frac{1}{2}((S_{1+}+S_{1-})\otimes (S_{2+}+S_{2-})-(S_{1+}-S_{1-})\otimes (S_{2+}-S_{2-}))
	\end{aligned}
$$
(ricordandoci che $S_{\pm}=S_{x}\pm iS_{y}$)

Espandendo tutti i termini troviamo:
$$
2(S_{1x}\otimes S_{2x}+S_{1y}\otimes S_{2y})=S_{1+}\otimes S_{2-}+S_{1-}\otimes S_{2+}
$$
Ricordandoci che:
$$
	S_{\pm}\ket{s\,m}=\underbrace{\hbar \sqrt{ s(s+1)-m(m\pm1) }}_{f_{\pm}(s,m)}\ket{s\,m\pm {1}}  
$$
$$
	\begin{aligned}
	S^2(\ket{s_{1}m_{1}}\otimes \ket{s_{2}m_{2}}  )= &\hbar^2[(s_{1}(s_{1}+1)+s_{2}(s_{2}+1)+2m_{1}m_{2})\ket{s_{1}m_{1}}\otimes \ket{s_{2}m_{2}} + \\
	+&  f_{+}(s_{1},m_{1})f_{-}(s_{2}m_{2})\ket{s_{1},m_{1}+1} \otimes \ket{s_{2},m_{2}-1}+\\ 
	+&f_{-}(s_{1},m_{1})f_{+}(s_{2}m_{2})\ket{s_{1},m_{1}-1}\otimes \ket{s_{2},m_{2}+1}  ]
	\end{aligned}
$$
Ne possiamo concludere che $\ket{s_{1}m_{1}}\otimes \ket{s_{2}m_{2}}$ non è una base di autostati.
Come posso costruire una base di autostati per spin totale in $\mathcal{H}$? Abbiamo più metodi.

1. Costruiamo la rappresentazione esplicita della matrice $S^2$ (nella base di 
   $\ket{s_{1}m_{1}}\otimes \ket{s_{2}m_{2}}$ )per poi diagonalizzarla.
$$
	[S^2]_{\ket{s_{1}m_{1}}\otimes \ket{s_{2}m_{2}}}=U\underbrace{[S^2]_{\ket{sm} }}_{\text{matrice diagonale}}U^T
$$
$U$ è un cambio di base unitario.
$$
	\ket{s\,m}_{x}=U_{xy}(\ket{s_{1}m_{1}} \otimes \ket{s_{2}m_{2}} )_{y}
$$
I coefficienti di questa espensione sono noti come coefficienti di Clebsh-Gordon.
$$
	\ket{s,m}=\sum_{m_{1},m_{2}} C^{sm}_{s_{1}m_{1}s_{2}m_{2}} \ket{s_{1}m_{1}}\otimes \ket{s_{2}m_{2}}  
$$

2. Osserviamo che se i valori di $m_{1}$ e $m_{2}$ sono massimali o minimali lo stato 
   $\ket{s_{1},\pm s_{1}}\otimes \ket{s_{2},\pm s_{2}}$ è autostato di $S^2$.

Iniziamo studiando il caso massimale:
$$
	\begin{aligned}
	S^2\ket{s_{1},s_{1}}\otimes \ket{s_{2},s_{2}} &=\hbar^2 (s_{1}(s_{1}+1)+s_{2}(s_{2}+1)+2s_{1}s_{2}\ket{s_{1}s_{1}}\otimes \ket{s_{2}s_{2}} = \\
	&=\hbar^2(s_{1}+s_{2})(s_{1}+s_{2}+1)\ket{s_{1}s_{1}}\otimes \ket{s_{2}s_{2}} =\hbar^2(s)(s+1)\ket{s\,s} \\
	&	\implies \ket{s_{1}s_{1}}\otimes \ket{s_{2}s_{2}}=\ket{s_{1}+s_{2},\,s_{1}+s_{2}}   
	\end{aligned} 
$$
Ora possiamo applicare $S_{-}\in \mathcal{H}$ per trovare gli autostati $\ket{s_{1}+s_{2},m}$ 
dove $m=s_{1}+s_{2},\dots,-s_{1}-s_{2}$.
E abbiamo $2(s_{1}+s_{2})+1$ autostati di $S^2,S_{z}$.
Confrontandoli con le dimensioni di $\mathcal{H}$:
$$
	\text{dim}(\mathcal{H})=(2s_{1}+1)(2s+1)>2(s_{1}+s_{2})+1
$$
Gli altri stati hanno diversi valori di $S$. I possibili valori sono:
$$
	s=s_{1}+s_{2},s_{1}+s_{2}-1,\dots,|s_{1}-s_{2}|
$$
Possiamo mostrare che:
$$
	\sum^{s_{1}+s_{2}}_{s=|s_{1}-s_{2}|}(2s+1)=(2s_{1}+1)(2s_{2}+1)
$$
Per gli autostati con $s<s_{1}+s_{2}$ dobbiamo iniziare con un Ansatz per lo stato $\ket{s,s}$ usando gli autostati $\ket{s_{1}\,m_{1}}\otimes \ket{s_{2}\,m_{2}}$ dove $m_{1}+m_{2}=s$. A questo punto procediamo nuovamente utilizzando gli operatori gradino $S_{-}$.
Infatti possiamo scrivere:
$$
	\mathcal{H}=\mathcal{H}_{1} \otimes  \mathcal{H}_{2} = \mathcal{H}_{s_{1}+s_{2}}\oplus \dots \oplus \mathcal{H}_{|s_{1}-s_{2}|}
$$
**Lezione Associata:** [[10. Leggi di Trasformazione, quantità conservate e Spin]]