
LA LEZIONE PRIMA è sul QUADERNO ROSSO

### Funzioni di Bessel

vedi su moodle la soluzione per serie all'equazione di Bessel.

$$
	(1+2\nu)a_{1}z+\sum^\infty_{k=2}[k(k+2\nu)a_{k}+a_{k-2}]z^k=0
$$
Ponendo $a_{1}=0\to a_{2n+1}=0$ e possiamo ricavare la relazione di ricorrenza:
$$
	a_{k}=- \frac{a_{k-2}}{k(k+2\nu)}
$$
Sostituendo $k$ con $2n$:
$$
	a_{2n}=\frac{(-1)\,a_{2n-2}}{4n(n+\nu)}=\frac{a_{2n-4}}{4n(n-1)(n+\nu-1)}=(-1)^n \frac{a_{0}}{n!(\nu+1)_{n}2^{2n}}=(-1)^n \frac{a_{0}\Gamma(1+\nu)}{n!2^{2n}\Gamma(1+n+\nu)}
$$
Scegliamo $a_{0}$ in modo che:
$$
	a_{2n}=\frac{(-1)^n}{n!2^{n+\nu}\Gamma(1+n+\nu)}
$$
A questo punto possiamo trovare la prima soluzione dell'equazione di Bessel:
$$
	u_{1}(z)=J_{\nu}(z)=\sum^\infty_{n=0} \frac{(-1)^n}{n!\Gamma(1+n+\nu)} \left( \frac{z}{2} \right)^{2n+\nu}
$$
Funzione di Bessel di prima specie.
Per simmetria:
$$
	u_{2}(z)=J_{-\nu}(z)
$$
Se $\nu \not\in \mathbb{Z}$ allora $u_{1}$ e $u_{2}$ sono indipendenti (capisci con calma perchè)
Studiamo cosa succede nel caso intero
$$
	J_{-m}(z)=\sum^\infty_{n=m} \frac{(-1)^m}{n!\Gamma(-m+n+1)}\left( \frac{z}{2} \right)^{2n-m}=\sum^\infty_{k=0} \frac{(-1)^{k+m}}{\Gamma(k+m+1)k!}\left( \frac{z}{2} \right)^{2k+m}=(-1)^m J_{m}(z)
$$

Cosa facciamo in questo caso? Usiamo una funzione di bessel di seconda specie:
$$
	Y_{\nu}(z)= \frac{1}{\sin \pi \nu}[\cos \pi \nu J_{\nu}(z)-J_{-\nu}(z)]
$$
Possiamo trovare un'altra base di funzioni per la soluzione? Sì, le funzioni di Henkel:
$$
	H_{\nu}^{(1)} = \frac{i}{\sin \pi \nu}[e^{ -i\pi \nu }J_{\nu}-J_{-\nu}]
$$
$$
	H_{\nu}^{(2)}=-\frac{i}{\sin \pi \nu}[e^{ i\pi \nu }J_{\nu}-J_{-\nu}]
$$
Ricopia come comporle per ottenere le funzioni di bessel di prima specie.


### Proprietà delle derivate delle funzioni di Bessel
$$
	J'_{\nu}(z)=\sum^\infty_{k=0} \frac{(-1)^k}{k!} \frac{2k+\nu}{\Gamma(\nu+1+k)} \frac{1}{2} \left( \frac{z}{2} \right)^{2k+\nu-1}
$$
$$
	J_{\nu+1}(z)=\sum^\infty_{k=0} \frac{(-1)^k}{k!\Gamma(\nu+2+k)}\left( \frac{z}{2} \right)^{2k+\nu+1}\underset{k=n-1}{=}-\sum^\infty_{n=0} \frac{(-1)^n}{(n-1)!} \frac{n}{\Gamma(\nu+1+n)}\left( \frac{z}{2} \right)^{2n+\nu-1}
$$
$$
	\frac{\nu}{z}J_{\nu}(z)=\sum^\infty_{n=0}(-1)^n \frac{\nu}{2} \frac{1}{n!\Gamma(\nu+1+n)} \left( \frac{z}{2} \right)^{2n+\nu-1}
$$
Mettendole insieme troviamo:
$$
	J'_{\nu}(z)=\frac{\nu}{2}J_{\nu}(z)-J_{\nu+1}(z)
$$
Questo vale anche per le altre soluzioni, essendo tutte combinazioni lineari.
$$
		Z'_{\nu}(z)=\frac{\nu}{2}Z_{\nu}(z)-Z_{\nu+1}(z)
$$
Copia anche la relazione di ricorrenza (non dimostrata).

### Legame con le ipergeometriche

Iniziamo riscrivendo un'equazione ipergeometrica di questo tipo:
$$
	wg''+(2\nu+1-w)g'-\left( \nu+\frac{1}{2} \right)g=0
$$
Riscriviamo:
$$
	g(w)=l(w)v(w)
$$
dunque:
$$
	w(l''v+2l'v'+lv'')+(2\nu+1-w)(l'v+lv')-\left( \nu+\frac{1}{2} \right)g
$$
Supponiamo che:
$$
	l(w)=e^{ w/2 }w^{-\nu}
$$
$$
	\implies l'=e^{ w/2 } \left( \frac{1}{2}-\frac{v}{w} \right)w^{-\nu}=l\left( \frac{1}{2}-\frac{v}{w} \right)
$$
$$
	\implies l''=\dots=l\left[ \frac{1}{4}-\frac{\nu}{w}+\frac{\nu(\nu+1)}{w^2} \right]
$$
Sostitundo nell'equazione abbiamo:
$$
	wv''+v'-\left( \frac{w}{4}+\frac{\nu^2}{w} \right)v=0
$$
Sia:
$$
	f(z)\equiv v(2iz)\implies f'=2iv'; \quad f''=-4v''
$$
E troviamo:
$$
	z^2 f''+zf'+(z^2-\nu^2)f=0
$$
INSERIRE LE ROBE A CASO NON SPIEGATE CHE HA SPARATO A RAFFICA A LEZIONE

alla fine di tutto vediamo che la $J_{\nu}(z)$ può essere scritta nel seguente modo:
$$
	J_{\nu}(z)= \frac{1}{\Gamma(\nu+1)}e^{ -iz }\left( \frac{z}{2} \right)^\nu \Phi\left( \nu+\frac{1}{2},2\nu+1,2iz \right)
$$
Di conseguenza possiamo riscrivere:
$$
	H_{z}^{(2)}= \frac{2i}{\sqrt{ \pi }} e^{ i(\pi \nu-z) }\psi\left( \nu+\frac{1}{2},2\nu+1,2iz \right)
$$
$$
		H_{z}^{(1)}= -\frac{2i}{\sqrt{ \pi }} e^{ -(i\pi-z) }\psi\left( \nu+\frac{1}{2},2\nu+1,-2iz \right)
$$
A questo punto possiamo studiare l'andamento asintotico delle funzioni di Bessel.

Ricordiamo che:
$$
	\psi(a,c,z) \underset{z\to \infty}{\sim} z^{-a} \sum^\infty_{k=0} h_{k}(a,c)z^{-k}
$$
con:
$$
	h_{k}(a,c)=(-1)^k \frac{\Gamma(a+1-c+k)\Gamma(a+k)}{\Gamma(a+1-c)\Gamma(a)k!}
$$
Allora:
$$
	H_{\nu}^{(2)}(z) \sim \frac{2i}{\sqrt{ \pi }}(2z)^i e^{ i\pi \nu } e^{ -iz } (2iz)^{-\nu-1/2} \sum^\infty_{k=0} \frac{h_{k}(\nu)}{(2iz)^k}=\sqrt{ \frac{2}{\pi z} } \exp\left[ +i\left( \frac{\pi \nu}{2}+\frac{\pi}{4}-z \right) \right]\sum_{k=0}^\infty \frac{h_{k}(\nu)}{(2iz)^k}
$$
$$
	H_{\nu}^{(1)} \sim  \sqrt{ \frac{2}{\pi z} } \exp\left[ -i\left( \frac{\pi \nu}{2}+\frac{\pi}{4}-z \right) \right]\sum^\infty_{k=0} (-1)^k \frac{h_{k}(\nu)}{(2iz)^k}
$$
Prendendo solo i fattori dominanti troviamo:
$$
	H_{\nu}^{(2)} \sim e^{ i\alpha } k \frac{e^{ -iz }}{\sqrt{ z }} \qquad H_{\nu}^{(1)} \sim e^{ -i\alpha } k \frac{e^{ iz }}{\sqrt{ z }}
$$
Adesso posso sfruttarle per trovare lo sviluppo di $J_{\nu}$.
$$
	\begin{aligned}
	J_{\nu}(z)= \frac{1}{2}(H_{\nu}^{(2)}(z)+H_{\nu}^{(1)}(z)) \sim \sqrt{ \frac{2}{\pi z} } \frac{1}{2} \left[ \sum^\infty_{n=0} \frac{h_{2n}(\nu)}{(2z)^{2n}}(-1)^n (e^{ i\alpha }+e^{ -i\alpha })+ \\
	+\sum^\infty_{n=0} \frac{h_{2n+1}(\nu)}{(2z)^{2n+1}} (-1)^n\frac{1}{i} (e^{ i\alpha }-e^{ -i\alpha })\right]
	\end{aligned}
$$
Sostituendo con i seni e i coseni abbiamo:
$$
	J_{\nu}(z)= \sqrt{ \frac{2}{\pi z} }\left( \cos\left( \frac{\pi \nu}{2}+\frac{\pi}{4}-z \right)\sum^\infty_{n=0} (-1)^n \frac{h_{2n}(\nu)}{(2z)^{2n}} +\sin\left( \frac{\pi \nu}{2}+\frac{\pi}{4}-z \right)\sum^\infty_{n=0} (-1)^n\frac{h_{2n+1}(\nu)}{(2z)^{2n+1}}\right)
$$
In modo analogo possiamo trovare anche l'andamento di $Y_{\nu}(z)$.

Funzioni di Bessel ad indizi seminteri.
$$
	J_{\frac{1}{2}}=\sum^\infty_{n=0} \frac{(-1)^n}{n! \Gamma\left( n+\frac{3}{2} \right)} \left( \frac{z}{2} \right)^{2n+1/2}
$$
$$
	\Gamma\left( n + \frac{3}{2} \right)=\left( n+\frac{1}{2} \right)\left( n-\frac{1}{2} \right)\left( n-\frac{3}{2} \right)\dots \frac{1}{2} \sqrt{ \pi }=\frac{(2n+1)!}{n!\, 2^{2n+1}} \sqrt{ \pi }
$$
Allora:
$$
	J_{1 /2}=\sum^\infty_{k=0} \left( \frac{2}{z} \right)^{1/2} \left( \frac{z}{2} \right)^{2n+1} \frac{(-1)^n 2^{2n+1}}{(2n+1)! \sqrt{ \pi }}=\sqrt{ \frac{2}{\pi z} }\sin z
$$
Da cui, applicando la relazione di ricorrenza:
$$
	J_{3/2}(z)= \frac{1}{2}J_{1/2}(z)-J_{- 1 /2}=\left( \frac{1}{z} \sin \pi z-\cos \pi z \right) \sqrt{ \frac{2}{\pi z} }
$$
ecc... per trovare tutte le successive.
A questo punto possiamo ricavare alcune funzioni molto utili nella risoluzione di problemi a simmetria sferica:
$$
	j_{n}(z)=\sqrt{ \frac{\pi}{2z} }J_{n+\frac{1}{2}}(z)
$$
$$
	\eta_{n}(z)=\sqrt{ \frac{\pi}{2z} } Y_{n+\frac{1}{2}}(z)
$$

