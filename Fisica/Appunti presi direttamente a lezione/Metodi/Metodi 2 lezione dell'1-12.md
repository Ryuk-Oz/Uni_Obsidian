
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & z \\
	1-c & c-a-b & b
	\end{Bmatrix}=z^{1-c}P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a+1-c  & z \\
	c-1 & c-a-b & b+1-c
	\end{Bmatrix}
$$
Il simbolo di Riemann ci da anche il comportamento intorno a $1$ e $\infty$. 
Talvolta può intreressarci sviluppare intorno a $1$ o a $\infty$. Scriverle esplicitamente per serie è molto macchinoso e inutile, possiamo infatti andare ad operare uno dei cambi di variabile visto la lezione scorsa per scambiare $0,1$ e $\infty$.
Ad esempio:
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & z \\
	1-c & c-a-b & b
	\end{Bmatrix}=P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & 0  & 1-z\\
	c-a-b & 1-c & b
	\end{Bmatrix}
$$
A questo punto:
$$
	u_{2}=F(a,b,1+a+b-c,1-z)
$$
ed ho trovato la soluzione attorno a $1$.
Cerchiamo anche la seconda soluzione:
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & 0  & 1-z\\
	c-a-b & 1-c & b
	\end{Bmatrix}=(1-z)^{c-a-b}P\begin{Bmatrix}
	0 & 1 & \infty \\
	a+b-c & 0 & c-b & 1-z \\
	0 & 1-c & c-a
	\end{Bmatrix}
$$
e trovo:
$$
	u_{6}=(1-z)^{c-a-b}F(c-b,c-a,1-a-b+c,1-z)
$$
A queste soluzioni posso applicare le autotrasformazioni di ieri per trovare altre 2 soluzioni tra loro linermente indipendenti.
Facendo lo stesso attorno all'infinito ottengo un totale di $24$ soluzioni.

Studiamo il comportamento attorno all'infinito:
$$
	P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & z \\
	1-c & c-a-b & b
	\end{Bmatrix}=P\begin{Bmatrix}
	\infty & 1 & 0 \\
	0 & 0 & a & \frac{1}{z} \\
	1-c & c-a-b & b
	\end{Bmatrix}=z^{-a}P\begin{Bmatrix}
	0 & 1 & \infty \\
	0 & 0 & a & \frac{1}{z} \\
	b-a & c-a-b & 1+a-c
	\end{Bmatrix}
$$
E troviamo ad esempio le due soluzioni:
$$
	u_{3}=z^{-a}F\left( a,1+a-c,1+a-b, \frac{1}{z} \right)
$$
$$
	u_{4}=z^{-b}F\left( b,1+b-c,1+b-a, \frac{1}{z} \right)
$$
Ricordiamo anche le soluzioni intorno a $0$:
$$
	u_{1}=F(a,b,c,z)\qquad u_{5}=z^{1-c}F(a+1-c,b+1-c,2-c,z)
$$
Tutte queste soluzioni sono linearmente indipendenti? Come posso verificarlo? Ho tutte funzioni scritte in variabili diverse, è difficile paragonarle. Perchè ci interessa? Ci interessa per capire cosa posso prendere per costruire un integrale generale.
Il nostro obiettivo finale è quello di mostrare come la funzione ipergeometrica attorno a 0 si possa scrivere come combinazione lineare di ipergeometriche attorno a $1$ e $\infty$.
Questo è necessario per studiare le proprietà di monodromia dell'ipergeometrica.
$$
	F(a,b,c,z)=c_{1}F(a,b,a+b+1-c,1-z)+c_{2}(1-z)^{c-a-b}F(c-a,c-b,1+c-a-b,1-z)
$$
I 2 membri (a destra e sinistra dell'uguale) hanno sviluppi in serie con zone di convergenza che si sovrappongono parzialmente (una di raggio unitario attorno a 0 e una di raggio unitario attorno a 1).
Dunque posso andare a fissare i coefficienti andando a uguagliare le 2 in 2 punti dove entrambe convergono. Per fare ciò dovremmo sommare esplicitamente la serie il che non è facile.
Potremmo semplificarci il problema studiando l'ipergeometrica in $0$ e $1$. In $0$ la prima fa $1$ e la seconda dobbiamo studiarla nel senso del limite (si trova sul bordo del cerchio di convergenza). In $1$ succede il contrario. 

A questo punto ricordiamoci che:
$$
	\lim_{ w \to 1^{-} }F(\alpha,\beta,\gamma,w)=\frac{\Gamma(\gamma)\Gamma(\gamma-\alpha-\beta)}{\Gamma(\gamma-\alpha)\Gamma(\gamma-\beta)} 
$$
Per $\mathrm{Re}\gamma>0$, $\mathrm{Re}(\gamma-\alpha-\beta)>0$ e $\mathrm{Re}(\beta)>0$.

Attorno a $1$ abbiamo:
$$
	\begin{cases}
	\frac{\Gamma(c)\Gamma(c-a-b)}{\Gamma(c-b)\Gamma(c-a)}=c_{1} \\
	1=c_{1} \frac{\Gamma(a+b+1-c)\Gamma(1-c)}{\Gamma(b+1-c)\Gamma(a+1-c)}+c_{2} \frac{\Gamma(1+c-a-b)\Gamma(1-c)}{\Gamma(1-b)\Gamma(1-a)}
	\end{cases}
$$
Risolviamo il sistema:
$$
\begin{aligned}
	&c_{2}=\left[ 1- \frac{\Gamma(c)\Gamma(c-a-b)}{\Gamma(c-b)\Gamma(c-a)} \frac{\Gamma(a+b+1-c)\Gamma(1-c)}{\Gamma(b+1-c)\Gamma(a+1-c)} \right] \frac{\Gamma(1-b)\Gamma(1-a)}{\Gamma(1+c-a-b)\Gamma(1-c)}\\
	=&\frac{\Gamma(1-b)\Gamma(1-a)}{\Gamma(1+c-a-b)\cancel{\Gamma(1-c)}}\Gamma(c)\Gamma(c-a-b)\Gamma (a+b+1-c)\cancel{\Gamma(1-c)}\cdot \\
	\cdot&\left[ \frac{1}{\Gamma(c)\Gamma(1-c)\Gamma(c-a-b)\Gamma(a+a+b-c)}-\frac{1}{\Gamma(c-b)\Gamma(1-c+b)\Gamma(c-a)\Gamma(1-c+a)} \right]
\end{aligned}
$$
Usando: 
$$
	\Gamma(1+c-a-b)=(c-a-b)\Gamma(c-a-b)
$$
Otteniamo:

$$
	c_{2}= \frac{\Gamma(1-b)\Gamma(1-a)\Gamma(c)\Gamma(1+a+b-c)}{c-a-b}T
$$
con:
$$
	\begin{aligned}
	&T=\left[ \frac{1}{\Gamma(c)\Gamma(1-c)\Gamma(c-a-b)\Gamma(a+a+b-c)}-\frac{1}{\Gamma(c-b)\Gamma(1-c+b)\Gamma(c-a)\Gamma(1-c+a)} \right]\\
	&=\frac{1}{\pi^2}[\sin \pi c\,\sin \pi(c-a-b)-\sin \pi(c-b)\,\sin \pi(c-a)]=\\
	&=-\frac{1}{2\pi^2}[\cos \pi(2c-a-b)-\cos \pi(a+b)-\cos \pi(2c-a-b)+\cos \pi(a-b)]=\\
	&=-\frac{1}{\pi^2}\sin \pi a \sin \pi b=-\frac{1}{\Gamma(a)\Gamma(1-a)\Gamma(b)\Gamma(1-b)}
	\end{aligned}
$$
Dunque:
$$
	c_{2}=\frac{\Gamma(c)}{\Gamma(a)\Gamma(b)} \frac{\Gamma(a+b-c)\cancel{(a+b-c)}}{\cancel{(a+b-c)}}
$$
Così facendo abbiamo ottenuto la conferma che $z=1$ e $z=\infty$ sono punti di diramazione.
Infatti nell'espressione di $F(a,b,c,z)$ come combinazione lineare, compare il termine polidromo $(1-z)^{c-a-b}$.

**NOTA:** perchè la funzione così scritta sia definita dobbiamo imporre delle restrizioni su $a,b,c$ in modo tale che tutte e 3 le ipergeometriche esistano (Studia a casa che restrizioni).
In particolare $c\not\in \mathbb{Z}$ e $a+b+1-c \not\in \mathbb{Z}$.
Vedremo poi che alcuni di questi vincoli possono essere rimossi (soprattutto la condizione su $c$).

**NOTA 2:** Nello studiare il limite abbiamo utilizzato la rappresentazione integrale. Questo mi va ad imporre ulteriori vincoli.
Per la rappresentazione integrale avevamo detto che $z:|arg(1-z)|<\pi$.
Questa informazione rende la scrittura $(1-z)^{c-a-b}$ ben definita e ci dice implicitamente la posizione del taglio.
Nella variabile $(1-z)$ questa corrisponde al taglio tra $0$ e $-\infty$, nella variabile $z$ corrisponde invece ad un taglio $[1,\infty]$.

La condizione data dalla rappresentazione integrale sul secondo membro è diversa.
Ricordiamo che nella rappresentazione integrale compariva il termine:
$$
	(1-wt)^{-\alpha}
$$
con $1-wt \neq 0$ con $0<t<1$. Con $w=1-z$ abbiamo:
$$
	1-(1-z)t \neq 0\implies z\neq \frac{t-1}{t}
$$
Quando $t=0$ ho $z=-\infty$. Quando $t=1$ ho $z=0$. Dunque:
$$
	z\not\in[-\infty,0]\to |arg(1-(1-z))|=|argz|<\infty
$$
Disegna il dominio.
Ho un "taglio" (non sappiamo ancora se questo sia propriamente un taglio, per il momento è solo una zona fuori dal dominio) tra $-\infty$ e $0$ (per l'esistenza del secondo membro) e tra $1$ e $\infty$ (per il primo membro).
In questo modo il primo membro mi da una continuazione analitica alla Weierstrass del secondo tranne che sul taglio $[1,\infty]$ e viceversa. Tramite rappresentazione in serie questo è ancora più ovvio.
Leggi note Frau + libri per approfondire questo aspetto.


Posso fare la stessa cosa con l'infinito?
Procediamo nel seguente modo.
Usiamo uno dei modi che abbiamo visto per portare $1\to \infty$.
$$
	F(a,b,c,z)=(1-z)^{-a}F\left( a,c-b,c, \frac{z}{z-1} \right)
$$
Chiamo $a=a'$, $c-b=b'$ e $c=c'$.
A questa applico l'uguaglianza appena discussa.
$$
	\begin{aligned}
	\dots=(1-z)^{-a}\left[ \frac{\Gamma(c)\Gamma(b-a)}{\Gamma(b)\Gamma(c-a)} F\left( a,c-b,a-b+1, \frac{1}{1-z} \right)+\\
	+\left( \frac{1}{1-z} \right)^{b-a} \frac{\Gamma(c)\Gamma(a-b)}{\Gamma(a)\Gamma(c-b)}F\left( c-a,b,b-a+1, \frac{1}{1-z} \right) \right]
	\end{aligned}
$$
Portando $(1-z)^{-a}$ dentro troviamo:
$$
		\begin{aligned}
	\dots=(1-z)^{-a}\frac{\Gamma(c)\Gamma(b-a)}{\Gamma(b)\Gamma(c-a)} F\left( a,c-b,a-b+1, \frac{1}{1-z} \right)+\\
	+\left( 1-z \right)^{-b} \frac{\Gamma(c)\Gamma(a-b)}{\Gamma(a)\Gamma(c-b)}F\left( c-a,b,b-a+1, \frac{1}{1-z} \right)
	\end{aligned}
$$
che è concettualmente molto simile a quella di prima.
In questo caso il secondo membro converge per $|1-z|>1$ cioè all'esterno del cerchio di raggio $1$.
Ho trovato una continuazione complementare a quella precedente. 
In questo caso ho:
$$
	1-t \frac{1}{1-z} \neq 0\implies z\neq 1-t \implies z\not\in[0,1]
$$
A questo si unisce il taglio tra $1$ e $\infty$ dato da $(1-z)^{-a}$.
Per tale motivo spesso si trova scritto:
$$
	z\in[0,\infty] \qquad \text{o} \qquad |arg(-z)|<\pi
$$
Cosa succede se riapplico la trasformazione $z\to \frac{z}{z-1}$ con $z'= \frac{1}{1-z}$?
$$
	\frac{1}{1-z}\to \frac{\frac{1}{1-z}}{1-\frac{1}{1-z}}=\frac{1}{z}
$$
Troviamo che:
$$
F\left( a,c-b,a-b+1, \frac{1}{1-z} \right)\to\left( \frac{z}{z-1} \right)^{-a} F\left( a,a-c+1,a-b+1, \frac{1}{z} \right)
$$
$$
	F\left( c-a,b,b-a+1, \frac{1}{1-z} \right)\to\left( \frac{z}{z-1} \right)^{-b} F\left( b-c+1,b,b-a+1, \frac{1}{z} \right)
$$
e:
$$
	F(a,b,c,z)=(-z)^{-a}c_{1} F\left( a,a-c+1,a-b+1, \frac{1}{z} \right)+(a\leftrightarrow b)
$$
Questa è solo una continuazione analitica, senza zone di convergenza comune.






