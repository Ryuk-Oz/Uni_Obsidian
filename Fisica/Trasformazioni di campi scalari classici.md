
Studiamo le proprietà di trasformazione di campi scalari, tramite alcuni esempi di interesse.

Consideriamo un campo scalare in $\mathbb{R}^3$:
$$
	\varphi=\varphi(x,y,z)
$$
Scalare perchè ha una sola componente, ad esempio la temperatura.
Facciamo una qualsiasi trasformazione di coordinate.
$$
	\vec{x} \longrightarrow \vec{x}'(\vec{x})
$$
cioè:
$$
	\begin{cases}
	x'=x'(x,y,z) \\
	y'=y'(x,y,z) \\
	z'=z'(x,y,z)
	\end{cases}
$$
Come si trasforma $\varphi$? Partiamo dall'esempio della temperatura. Immaginiamo di misurarla in uno stesso punto con 2 sistemi di coordinate diversi. Il valore misurato deve rimanere invariato, tuttavia, cambiano le variabili, dunque deve cambiare anche la funzione che mi dà la temperatura.
$$
	\varphi \longrightarrow \varphi':\varphi'(x',y',z')=\varphi(x,y,z)
$$
Come posso caratterizzare $\varphi'$?
Dobbiamo calcolare $\varphi$ e $\varphi'$ con gli stessi argomenti.

Partiamo dallo studio in $d=1$.
Faccio una trasformazione di coordinate generica $x'=f(x)$.
$$
	\implies \varphi'(x')=\varphi'(f(x))=\varphi(x)
$$
Dunque:
$$
	\varphi'(x)=\varphi(f^{-1}(x))
$$
Occupiamoci del caso in assoluto più semplice, traslazioni in $d=1$.
Definiamo:
$$
	f_{a}(x)=x+a \implies f_{a}^{-1}(x)=x-a
$$
a questo punto:
$$
	\varphi'(x+a)=\varphi(x) \quad \text{e} \quad \varphi'(x)=\varphi(x-a)
$$
Prendiamo $a$ infinitesimo abbiamo:
$$
	\implies \varphi(x-a)=\varphi(x)-a\, \frac{d\varphi}{dx}+O(a^2)
$$
Per $a$ finito trovo invece:
$$
	\varphi'(x)=\varphi(x-a)=\left[ \sum^\infty_{n=0} \, \frac{1}{n!} (-a)^n\, \frac{d^n}{dx^n} \right] \varphi(x)\equiv e^{ -a \frac{d}{dx} } \varphi(x)
$$
e abbiamo trovato il cosiddetto operatore di traslazione:
$$
	T(a)= \exp\left[ -a \frac{d}{dx} \right]
$$
Possiamo dire che la derivata sia il generatore dell'operatore di traslazione.

**OSS:** abbiamo implicitamente richiesto che $\varphi$ sia $C^{\infty}$ ma lo facciamo sempre quindi sticazzi.

Posso chiedermi di che tipo sia l'operatore di $T(a)$? Per fare dei ragionamenti più fini sul tipo di operatore, è necessario che il campo $\varphi(x)$ appartenga ad uno spazio NORMATO (cioè è definito un prodotto scalare), ad esempio $L^2(\mathbb{R})$.
In particolare, in $L^2(\mathbb{R})$ con il solito prodotto scalare:
$$
	\left( \frac{d}{dx} \right)^{\dagger} =-\frac{d}{dx}\implies [T(a)]^{\dagger} =[T(a)]^{-1}
$$
cioè l'operatore di traslazione è antihermitiano.
Questo non ci stupisce, infatti abbiamo già visto che:
$$
	(T(a))^{-1}=T(-a)=T^{\dagger}(a)
$$

Ora ha anche senso chiederci di quanto cambia la funzione:
$$
	\delta \varphi(x)\equiv \varphi'(x)-\varphi(x)=-a \frac{d\varphi}{dx}
$$
___

Spostiamoci in $\mathbb{R}^3$ e studiamo le rotazioni (attorno all'asse z).
![[Pasted image 20261124095918.png|700]]
$$
	\varphi_{p}\to \varphi'_{p} = \varphi_{p}-\varphi
$$
Posso rappresentare questa trasformazione tramite una matrice.
$$
	\begin{pmatrix}
	x' \\
	y' \\
	z' 
	\end{pmatrix}=\begin{pmatrix}
	\cos \varphi & \sin \varphi & 0 \\
	-\sin \varphi & \cos \varphi & 0 \\
	0 & 0 & 1
	\end{pmatrix}\begin{pmatrix}
	x \\
	y \\
	z
	\end{pmatrix}\equiv R_{z}(\varphi)(\vec{x})
$$
Similmente a quanto fatto prima, cerchiamo la matrice inversa:
$$
	R^{-1}_{z}(\varphi)=R_{z}(-\varphi)=R_{z}^T(\varphi)
$$
Cioè le rotazioni sono rappresentate da matrici ortogonali, cioè sono unitarie e reali.
Cosa succede quando facciamo variazioni infinitesime di $\varphi$?
$$
	R_{z}(\varphi)=\begin{pmatrix}
	1 & \varphi & 0 \\
	-\varphi & 1 & 0 \\
	0 & 0 & 1
	\end{pmatrix}=\mathbb{1}_{3\times 3}+\begin{pmatrix}
	0 & \varphi & 0 \\
	-\varphi & 0 & 0 \\
	0 & 0 & 0
	\end{pmatrix}=\mathbb{1}+\varphi \, r_{z}
$$
dove $r_{z}$ sono le rotazioni in 2 dimensioni.
$$
	r_{z}=\begin{pmatrix}
	0 & 1 & 0 \\
	-1 & 0 & 0 \\
	0 & 0 & 0
	\end{pmatrix}
$$
che sono antisimmetriche.
Ci troviamo nella stessa situazione di prima (antihermitiano $\to$ antisimmetrico)!
A questo punto torniamo alla domanda iniziale, com'è fatto $\Phi'$?(sono passato alla maiuscola per evitare confusione nella notazione)
Passando alle coordinate polari mi aspetto che una rotazione attorno all'asse $z$ sia interpretabile come una traslazione di $\varphi$.
Ragionando in modo totalmente analogo a prima:
$$
	\Phi'(r,\theta, \varphi+\delta \varphi)=\Phi(r,\theta,\varphi)\implies \Phi'(r,\theta, \varphi)=\Phi(r,\theta,\varphi-\delta \varphi)=\Phi(r,\theta,\varphi)-\delta \varphi\frac{ \partial \Phi }{ \partial \varphi } +O(\delta \varphi^2)
$$
$$
	\implies \delta \Phi \propto \frac{ \partial  }{ \partial \varphi } \Phi(x,y,z)
$$
Verifichiamolo tramite un esempio.
$$
	\mathcal{R}_{z}(\delta \varphi)\Phi(r,\theta,\varphi)\equiv\Phi'(r,\theta,\varphi)=\Phi(r,\theta,\varphi-\delta \varphi)
$$
$$
\begin{aligned}
	\Phi(x,y,z)&=xyze^{ -r^2 }=(x'\cos \delta \varphi-y'\sin \delta \varphi)(x'\sin \delta \varphi+y'\cos \delta \varphi)z' e^{ -r'^2 }= \\
&=[(x'^2-y'^2)\sin \delta \varphi \cos \delta \varphi+x'y'(\cos^2\delta \varphi-\sin^2\delta \varphi)]z' e^{ -r'^2 }=\\
&=\left[ \frac{x'^2-y'^2}{2} \sin(2\delta \varphi) + x'y' \cos(2\delta \varphi)\right] z' e^{ -r'^2 }\equiv \Phi'(x',y',z')
\end{aligned}
$$
Dunque:
$$
	\Phi'(x,y,z)=\left[ \frac{x^2-y^2}{2} \sin(2\delta \varphi)+xy\cos(2\delta \varphi) \right] z e^{ -r^2 }
$$
A questo punto posso scrivere la differenza tra i 2:
$$
	\delta \Phi(x,y,z)\equiv \Phi'(x,y,z)-\Phi(x,y,z)
$$
Per trasformazioni infinitesime, ho che $\sin(2\delta \varphi)\sim 2\delta \varphi$ e $\cos(2\delta \varphi)\sim 1$.
Dunque:
$$
	\Phi'(x,y,z)=[(x^2-y^2)\delta \varphi+xy]ze^{ -r^2 }
$$
E:
$$
	\delta \Phi(x,y,z)=\frac{\delta \varphi (x^2-y^2)}{xy} \Phi(x,y,z)
$$
Abbiamo detto che ci aspettiamo che la trasformazione dipenda dalla derivata di $\varphi$, cioè:
$$
	\frac{ \partial  }{ \partial \varphi }=x \frac{ \partial  }{ \partial y }-y \frac{ \partial  }{ \partial x }   
$$
Applicando questa derivata a $\Phi(x,y,z)$ troviamo:
$$
	\left( x \frac{ \partial  }{ \partial y }-y \frac{ \partial  }{ \partial x }    \right) \Phi(x,y,z)= \frac{x^2-y^2}{xy}\Phi(x,y,z)
$$
dunque:
$$
	\delta \Phi(x,y,z)\propto \frac{ \partial  }{ \partial \varphi } \Phi(x,y,z)
$$
che è esattamente la stessa situazione che avevamo trovato nel caso delle traslazioni e conferma la nostra ipotesi iniziale.

Scriviamo l'operatore di rotazione per un angolo $\delta \varphi$, cioè l'operatore che ci da una trasformazione infinitesima.
$$
	\mathcal{R}_{z}(\delta \varphi)= \mathbb{1}-\delta \varphi \frac{ \partial  }{ \partial \varphi } +O(\delta \varphi^2)\to e^{ -\delta \varphi \frac{ \partial  }{ \partial\varphi }  }
$$

**Lezione Associata:** [[10. Leggi di Trasformazione, quantità conservate e Spin]]