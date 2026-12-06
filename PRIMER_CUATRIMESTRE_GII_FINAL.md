**MATEMÁTICA DISCRETA**
- [[#1. Números, inducción y recursión|1. Números, inducción y recursión]]
- [[#2. Conjuntos, funciones, relaciones y cardinalidad|2. Conjuntos, funciones, relaciones y cardinalidad]]
-  [[#3. Grafos|3. Grafos]]
- [[#4. Combinatoria|4. Combinatoria]]

**CÁLCULO**
- [[#1. Números y conjuntos|1. Números y conjuntos]]
- [[#2. Sucesiones y series|2. Sucesiones y series]]
- [[#3. Continuidad|3. Continuidad]]
- [[#4. Derivabilidad|4. Derivabilidad]]
- [[#7. Integrales impropias|7. Integrales impropias]]

**FUNDAMENTOS DE PROGRAMACIÓN**
- [[#1. Compilación, Estructura del Programa y Gestión de Errores|1. Compilación, Estructura del Programa y Gestión de Errores]]
- [[#2. Tipos de Datos, Modificadores y Conversiones (Casting)|2. Tipos de Datos, Modificadores y Conversiones (Casting)]]
- [[#3. Expresiones, Operadores y Precedencia|3. Expresiones, Operadores y Precedencia]]
- [[#4. Identificadores, Variables y Constantes|4. Identificadores, Variables y Constantes]]
- [[#5. Entrada y Salida en Consola (`iostream`, `iomanip`)|5. Entrada y Salida en Consola (`iostream`, `iomanip`)]]
- [[#6. Selección Múltiple (`switch`) y Tipos Enumerados (`enum`)|6. Selección Múltiple (`switch`) y Tipos Enumerados (`enum`)]]
- [[#7. Estructuras de Repetición y Control de Flujo|7. Estructuras de Repetición y Control de Flujo]]
- [[#8. Subprogramas, Funciones y Paso de Parámetros|8. Subprogramas, Funciones y Paso de Parámetros]]
- [[#9. Arrays y Tratamiento de Secuencias|9. Arrays y Tratamiento de Secuencias]]
- [[#10. Biblioteca Estándar de Cadenas (`std::string`)|10. Biblioteca Estándar de Cadenas (`std::string`)]]
- [[#11. Entrada y Salida con Archivos de Texto (`fstream`)|11. Entrada y Salida con Archivos de Texto (`fstream`)]]
- [[#12. Estructuras (`struct`), Listas y Abstracción Procedimental|12. Estructuras (`struct`), Listas y Abstracción Procedimental]]

**ÁLGEBRA LINEAL**
- [[#1. Números complejos|1. Números complejos]]
- [[#2. Matrices|2. Matrices]]
- [[#3. Espacios vectoriales|3. Espacios vectoriales]]
- [[#4. Aplicaciones lineales|4. Aplicaciones lineales]]
- [[#5. Diagonalización|5. Diagonalización]]

**TECNOLOGÍA DE COMPUTADORES**
- [[#1. Representación digital de la información|1. Representación digital de la información]]
- [[#2. Especificación de sistemas combinacionales|2. Especificación de sistemas combinacionales]]
- [[#3. Diseño de sistemas combinacionales|3. Diseño de sistemas combinacionales]]
- [[#4. Módulos combinacionales básicos|4. Módulos combinacionales básicos]]
- [[#5. Especificación de sistemas secuenciales síncronos|5. Especificación de sistemas secuenciales síncronos]]
- [[#6. Diseño de sistemas secuenciales síncronos|6. Diseño de sistemas secuenciales síncronos]]
- [[#7. Módulos secuenciales básicos|7. Módulos secuenciales básicos]]
- [[#8. Rutas de datos y controladores|8. Rutas de datos y controladores]]


# MATEMATICA DISCRETA

## 1. Números, inducción y recursión
---
### 1.1 Números
**Números naturales, construcción estándar**
- Los números naturales pueden construirse:
	* Mediante la aplicación repetida de la función sucesor (suma1)
	* Al elemento inicial, 0
	* Denotamos n aplicaciones de la función sucesor mediante ${}S^{n}{}$

- N es un conjunto con las siguientes propiedade:
	1.  N es un elemento constante que denotaremos por 0
	2. La función S sobre N existe y asigna un valor con las siguientes propiedades:
		1. N es cerrado bajo s ${\to \forall n,m \in \mathbb{N}:s(n)=s(m) \Rightarrow n=m} {}$
		2. Dos elementos de ${}\mathbb{N}{}$ con el mismo sucesor son iguales
		3. 0 no es sucesor de ningún elemento de ${}\mathbb{N}{}$ 
		4. Todo elemento de N puede obtenerse aplicando la funcion S a 0. Si un subconjunto de N conbtiene a 0 y el sucesor de todos sus elementos, entonces es igual a N
		5. ${}\forall A \subseteq \mathbb{N}:(0\in A \wedge(\forall n\in A:S(n)\in A))\implies A=N{}$
		6. PBO: todos los subconjuntos tienen un elemento mínimo

- Podemos definir la adición mediante una definición recursiva : 
$$ 
\forall a\in \mathbb{N},a+0=a,\forall a,b\in \mathbb{N},a+S(b)=S(a+b)$$

**Números enteros** 
- Una forma de definir los enteros es la "distancia" entre los naturales. Pares de números naturales. 3-1, etc.… Muchos pares dan un mismo número entero, por lo que hay que definir una relación de equivalencia, obteniendo la clase de todos los números equivalentes que hace que todos los números equivalentes sean los mismos.
- En los naturales, hay ecuaciones que no existen al no haber inversos aditivos.  

- Definición:
	* Se añade la función p (predecesor) s(p(n))=p(s(n)) - Dicho mal y pronto es restar 1
	* Quitamos el axioma 5 de Peano
	* Extendemos ${}(\mathbb{N},+,*) \ a \ (\mathbb{Z},+,*){}$
	* Se extiende la operación + conservanco la conmitividad 
	* Se extiende la operación * conservando la conmutatividad 
- Todo elemento tiene su inverso aditivo. O es su propio inverso aditivo 

- Propiedades:
	* Cerrados respecto de la suma y de la resta  
	* ${}\mathbb{Z}{}$- son los que pueden obtenerse sin la función sucesor, por lo que ${}\mathbb{Z}=\mathbb{N}+\mathbb{Z}-{}$
	* ${}\mathbb{Z}{}$ con el orden natural no satisface el PBO 
	* ${}\mathbb{Z}_{m}{}$son los positivos, el segmento de positivos creo

**Números racionales**
- Se construyen como un par de números, también existe una relación de equivalencia en la que los equivalentes son uno solo. Se construyen a partir de los enteros como denominador y numerador. Tiene inverso para el producto.
- Equivalencia de valor ${}\dfrac{2}{4}=\dfrac{1}{2}{}$
- La representación canónica es el que tiene el mínimo valor del numerador y denominador (siempre positivo)
- Se extiende la adición 
- Se extiende la multiplicación
- Se extiende la relación de orden natural

- Propiedades importantes:
	* Representación decimal finita o periódica
	* Densos respecto a sí mismos y respecto a la relación de orden natural
- Tienen la misma cardinalidad que los naturales

**Números reales**
- Tenemos algoritmos para calcular aproximaciones de cualquier precisión a números com ${}\sqrt{ 2 }{}$, es decir, tenemos secuencias de racionales que se acercan cada vez más al resultado, pero no se puede usar este como límite porque no se puede usar A para definir A.
- Se deben definir las secuencias adeciadas sin hablar del límite

- Secuencias de Cauchy:
	* Una secuencia tal que para cualquier distancia A, siempre se puede encontrar un término de la secuencia tal que, posterior a él, la distancia entre dos términos cualesquiera es menor que A.
	* Cada secuencia de Cauchy de números racionales representa un número real, pero la representación no es única. Dos secuencias de Cauchy representan el mismo número real cuando la diferencia entre el termino n de cada una se acerca a 0. Existe una clase de equivalencia de todas las secuencias de Cauchy, ese es el número real. Para hacer el número real o bien lo defines como axiomas o como una secuencia de racionales. En informática no hay reales, hay aproximaciones a los reales usando racionales
	* Por construcción, los números reales son completos.

<b>Números complejos</b>
- Decimos que (a, 0) es el número real a. La segunda cifra es el múltiplo de ${}\sqrt{ -1 }{}$ 
- No existe relación de orden, ya que ahora se da en dos dimensiones 
- Teorema fundamental del álgebra: los números complejso permiten verificar que todos los polimomios de grado n tienen n raíces
- ${}(0,1)*(0,1)=(1,0){}$

### 1.2 Inducción matemática
**Inducción simple**
- Método de demostración para verificar que una propiedad ${}P(n){}$ es cierta para todo ${}n \ge n_0 \in \mathbb{N}{}$.
- Caso Base: Demostrar directamente que ${}P(n_0){}$ es cierto.
- Paso Inductivo: Probar la implicación ${}P(k) \implies P(k+1){}$ para un ${}k{}$ arbitrario.
    * Hipótesis de Inducción (H.I.): Asumir que ${}P(k){}$ es cierto para un ${}k{}$ fijo pero arbitrario.
    * Tesis / Conclusión (C.I.): Demostrar que ${}P(k+1){}$ es cierto apoyándose en la H.I.

**Inducción Fuerte**
- Variante equivalente empleada cuando la validez de un término depende de múltiples términos anteriores.
- Casos Base: Demostrar ${}P(n){}$ para los términos iniciales necesarios (${}n_0, n_1, \dots{}$).
- Paso Inductivo: Probar que si la propiedad se cumple para todos los valores anteriores a ${}k{}$, se cumple también para ${}k{}$.
    * Hipótesis de Inducción (H.I.): Asumir que ${}P(l){}$ es cierto para todo ${}l \in \mathbb{N}{}$ tal que ${}c \le l < k{}$.
    * Tesis / Conclusión (C.I.): Demostrar que ${}P(k){}$ es cierto usando la H.I.

### 1.3 División, MCM y MCD
**Teorema de la división en ${}\mathbb{Z}{}$**
$$
\forall a,b\in \mathbb{Z} \ con \ b>0, \exists!c,r\in \mathbb{Z},\text{con }0\leq r<b,|a=b*c+r
$$

**Máximo común divisor**
- mcd(a,b)
	* Es un entero 
	* que es divisor común de a y b
	* y es divisible por cualquier otro divisor común de a y b 
$$
\forall a,b,d\in \mathbb{Z},d=mcd(a,b)\Leftrightarrow
\begin{cases}
d\geq 0 \\
{d}|{a} \\
d|b \\
\forall c\in \mathbb{Z}(c|a\wedge c|b) \implies c|d

\end{cases}
$$
- Lema de Euclides para el MCD
$$
\forall a,b\in \mathbb{Z}, \text{uno no cero: si existe mcd}(a,b)\implies mcd(a,\mod b)
$$
- Teorema de Euclides para el MCD
$$
\forall a,b\in \mathbb{Z}\text{ con al menos uno de ellos no nulo: mcd existe y es único}
$$
- Algoritmo de Euclides para el MCD
$$
\begin{array}{l}
\text{Entrada: } a,b\in\mathbb{Z},\ \text{no ambos cero} \\[1mm]
\text{Salida: } \operatorname{mcd}(a,b) \\[2mm]
\hline
\\
\text{Mientras } b\neq 0 \text{ hacer} \\
\quad r \leftarrow a \bmod b \\
\quad a \leftarrow b \\
\quad b \leftarrow r \\
\text{Fin Mientras} \\[2mm]
\text{Devolver } |a|
\end{array}
$$
**Mínimo común múltiplo**
- El mcm(a,b) es un entero positivo que es múltiplo común de a y b tal que cualquier otro múltiplo de a y b es múltiplo de él 
- Teorema de Bézout
$$\forall a,b\in \mathbb{Z}\text{, con al menos uno de ellos no nulo, }, \exists m,n\in \mathbb{Z}:mcd(a,b)=ma+nb$$
### 1.4 Números primos
**Definiciones**
- ${}p \in \mathbb{Z}_{2}{}$ es primo si sus únicos divisores en ${}\mathbb{Z}^{+}{}$ son 1 y él mismo
	* ${}prime(p)\Leftarrow \nexists d\in \mathbb{Z},1<d<p:d|p\equiv \forall d\in \mathbb{Z}:(d|p \Rightarrow(d=1\vee d=p)){}$
- ${}n \in \mathbb{Z}_{2}{}$ es compuesto si no es primo. El 1 no es ni primo ni compuesto 

**Lema de euclides**
$$
\forall p,a,b\in Z^{+}:prime(p) \wedge p|ab \wedge p \nmid a \implies p|b
$$
**Teorema fundamental de la aritmética**
- Todo entero mayor que 1 puede escribirse de manera única como producto de primos
	* Observaciones: La unicidad se entiende salvo la conmutatividad

**Existencia de infinitos números primos**
1. Dado cualquier conjunto finito de primos, construir otro primo que no pertenezca al conjunto
2. Dado cualquier primo, construir otro primo mayor que él

**Algoritmos para calcular números primos**
- Para comprobar si un número n es primo, podriamos hacer lo siguiente:
$$
2\leq i\leq n\to \text{si n mod i = 0}\to \text{n no es primo}
$$
- Por el TFA, para comprobar si n es prino
	* Solo hay que comprobar los divisores primos menores o iguales que ${}|\sqrt{n}|{}$
	* Para números grandes, requiere muchas menos divisiones, lo que lo hace más eficiente
	* Exige almacenar los primos encontrados hasta el momento

---

## 2. Conjuntos, relaciones, funciones y cardinalidad
---
### 2.1 Conjuntos y relaciones
**Definición**
- Una colección de objetos llamados elementos tal que se puede decidir si un objeto está o no en el conjunto está o no en el conjunto
	* Notación: ${}x \in S: \text{x es un elemento de S}{}$
- No tienen un orden intrínseco
- Axioma de extensionalidad: dos conjuntos son iguales si contienen los mismos elementos
	* ${}A = B \impliedby \forall x:x \in A \Leftrightarrow x \in B{}$
- ${}A=B\Leftrightarrow (A \subseteq B \wedge B \subseteq A){}$
- La relación ${}\subseteq{}$ es reflexiva y transitiva.
- Axioma de separación: ${}B = \{ x \in A : P(x) \}{}$
- ${}A\oplus B= (A\cup B)\backslash(A\cap B){}$

**Conjuntos y lógica**
- Obsérvese la siguiente correspondencia entre la teoría de conjuntos y la lógica
	* Subconjunto ⇿ implicación (por la definición de la relación de subconjunto)
	* Unión ⇿ disyunción (por la definición del operador de unión)
	* Intersección ⇿ conjunción (por la definición del operador de intersección)
	* Complemento ⇿ negación
	* Diferencia simétrica ⇿ disyunción exclusiva

**Familias de conjuntos**
- Una familia de conjuntos es un conjunto cuyos elementos son todos conjuntos
- Unión generalizada: ${} \cup F= \{x|\exists C\in F:\xi nC\}{}$
- Intersección generalizada: ${}\cap F=\{x |\forall C\in F:x \in C\}{}$

**Conjunto potencia y particiones**
- Dado un conjunto S, el conjunto potencia de S, p(S) es el conjunto de todos los subconjuntos de S, es decir, ${}p(S)=\{C|C\subseteq S\}{}$
- El resultado es una familia de conjuntos
- ${}|p(S)|=2^{|S|}\to{}$ Cada elemento solo tiene dos posiciones: dentro o fuera del conjunto
- Dado un conjunto S, una familia de subconjuntos C de S, es decir, ${}C\subseteq p(S){}$ es una partición de S si
	* ${}\cup C=S{}$ (su unión es el conjunto S)
	* ${}\forall c \in C:c\neq \varnothing{}$
	* ${}\forall c_{1},c_{2}\in C:c_{1}\neq c_{2}\to c_{1}\cap c_{2}=\varnothing{}$

**Producto cartesiano**
- Dados dos objetos a y b, podemos devinir el par ordenado (a,b) donde ${}(a,b)=(c.d) \text{ si y solo si }a=c \wedge b=d{}$
- Dados dos conjuntos S, T, su producto cartesiano , denotado ${}S\times T{}$ se define de la siguiente forma ${}S\times T=\{(a.b)|a \in S \wedge b \in T\}{}$

**Identidades de conjuntos y álgebra de Boole**
 - Para conjuntos A, B y S: ${}A\subseteq S\wedge B\subseteq S\implies A\cap B\subseteq S \wedge \backslash A \subseteq S{}$, es decir, ${}A,B \in p(S)\implies A\cup B, A\cap B, \backslash A \in p(S){}$
 - Las operaciones ${}\cup{}$ y ${}\cap{}$ satisfacen las siguientes identidades:
![[Pasted image 20261021131330.png|529]]
- Y vistas como operaciones sobre ${}p(S){}$, los operadores${}\cup{}$, ${}\cap{}$ y ${}\backslash{}$ satisfacen:
![[Pasted image 20261021131522.png|381]]
- Vistas como un álgebra de Boole, satisfacen las siguientes propiedades:
![[Pasted image 20261021131709.png|361]]
![[Pasted image 20261021131737.png|390]]

**Relaciones binarias**
- Una relación binaria R entre dos conjuntos A y B
	* Es un subconjunto del producto cartesiano de dichos conjuntos
	* ${}(a,b)\in R=aRb={R}(a,b){}$
- El conjunto de todas las relaciones binarias entra A y B es el conjunto potencia. Obsérvese la relación vacía y la relación universal (el producto cartesiano)

- Una relación binaria sobre conjunto A relaciona elementos de A
	* es decir, ${}R \subseteq A\times A\to R\in P(A\times A){}$
	* También llamada relación homogénea
	* Identidad sobre A${}\to A, id_{A}|\{(a,a)|a\in A\}\subseteq A\times A{}$
- Propiedades importantes. Una relación binaria R sobre un conjunto A es:
‌	![[Pasted image 20261015122406.png|579]]

- Existe una jerarquía en estas propiedades:
![[Pasted image 20261021125234.png|451]]
- Una relación binaria ${}R{}$ sobre ${}A{}$ es transitiva sii ${}\forall n\in \mathbb{N}_{1}:R^{n}\subseteq R{}$. La demostración se basa en que ${}R^{n}= R\circ \dots\circ R{}$ n veces

**Dominio, rango, composición y recíproca**
- ${}R\in p(A\times B):{}$
	* ${}Dom(R)=\{a\in A|\exists b\in B:aRb\}\subseteq A{}$
	* ${}Ran(R)=\{b\in B|\exists a\in A:aRb\}\subseteq B\to{}$ también llamado la imagen de A bajo R

- Composición de relaciones binarias ${}R\in p(A\times B){}$ y ${}S\in p(B'\times C){}$:
	* Es la relación binaria ${}R\circ S\in p(A\times C){}$ definida como:
		+ ${}R\circ S=\{(a,c)\in A\times C|\exists b\in B\cap B':aRb\wedge bSc\}{}$ (${}=\varnothing{}$ si ${}B\cap B'=\varnothing{}$)
	* Propiedades de la operación de composición:
		+ Asociatividad: ${}R\circ(S\circ T)=(R\circ S)\circ T{}$
		+ Identidad por la izquierda: ${}id_{A}\circ R=R{}$
		+ Identidad por la derecha: ${}R\circ id_{B}=R{}$
		+ Potencia: ${}R^{n}=R\circ\dots\circ R{}$ (n veces)

- Traspuesta (o inversa) de una relación binaria ${}R\in p(A\times B){}$:
	* Es la relación binaria ${}R^{-1}\in p(B\times A){}$ definida como:
		+ ${}R^{-1}=\{(b,a)\in B\times A|aRb\}{}$, es decir, ${}bR^{-1}a{}$ si ${}aRb{}$
	* Propiedades de la operación recíproca:
		+ ${}Dom(R)=Ran(R^{-1}){}$ y ${}Dom(R^{-1})=Ran(R){}$
		+ Conmutatividad inversa: ${}(R\circ S)^{-1}=S^{-1}\circ R^{-1}{}$

**Relaciones n-arias**
- ${}R \subseteq A_1 \times A_2 \times \dots \times A_n{}$ es una relación n-aria $R$ entre los conjuntos ${}A_1, \dots, A_n{}$
	* Es decir, es un subconjunto del producto cartesiano de dichos conjuntos
	* Para ${}(a_1, a_2, \dots, a_n) \in R{}$ escribimos ${}R(a_1, a_2, \dots, a_n){}$
- El conjunto de todas las relaciones n-arias entre los conjuntos ${}A_1, \dots, A_n{}$ es ${}p(A_1 \times A_2 \times \dots \times A_n){}$, el conjunto potencia de ${}A_1 \times A_2 \times \dots \times A_n{}$

**Relaciones de equivalencia**
- Una relación homogénea en S es una relación de equivalencia si es transitiva, reflexiva y simétrica
- Sea ${}{}$ ~ una equivalencia en ${}S{}$; la clase de equivalencia de ${}a \in S{}$ se define como ${}[a]_{\sim}=\{b \in S|a \sim b\}{}$, abreviada ${}[a]{}$ si ${}\sim{}$ está claro
	* Todo elemento de una clase puede usarse como su representante. Hay que probar que ${}a\in[a],a\sim b\Leftrightarrow [a]=[b]\text{ y }a\nsim b\Leftrightarrow [a]\cap[b]=\varnothing{}$
- El conjunto cociente de una relación de equivalencia ${}\sim{}$ en un conjunto ${}S{}$ es el conjunto de las clases de equivalencia de dicha relación
- Una partición de un conjunto S es un conjunto de subconjuntos disjuntos y no vacíos de ${}S{}$ cuya unión es ${}S{}$

- Teorema:
	1) Toda relación de equivalencia define una única partición (demostración ${}\to{}$ demostrar que el conjunto cociente es una partición)
	2) Toda partición define una única relación de equivalencia (demostrar que definir ${}xRy{}$ si x e y están en el mismo elemento de la partición define una relación de equivalencia)

**Relaciones de orden**
- Un orden (salvo orden estricto) total o no se denota ${}\sqsubseteq{}$. Un orden estricto se denota ${}\sqsubset{}$
- Un orden estricto no es un tipo de orden. Sin embargo, a veces el término orden se usa para denotar un orden o un orden estricto.
- Si ${}\sqsubseteq{}$ es un orden parcial en ${}A{}$, también lo es ${}\sqsupseteq{}$. Ídem para el orden estricto (${}\sqsubset{}$) 

### 2.2 Funciones
**Funciones totales y parciales**
- Una función de conjunto A en conjunto B es una relación binaria${}R\in p(A\times B)|{}$
	* Cada elemento de A está relacionado con 0 o 1 elementos de B: ${}\forall a\in A,\forall b,c \in B:aRb\wedge aRc\implies b=c{}$
	* Una relación binaria que es de 1-n o de m-n no es una función
	* Escribimos ${}f:A\to B{}$ en lugar de ${}f\subseteq A\times B{}$ y ${}b=f(a){}$ en lugar de ${}afb{}$
		+ Definición de inyectiva: ${}f(a)=f(b)\implies a=b{}$

- Una función total de conjunto A en conjunto B es una relación binaria ${}R\in p(A\times B){}$| cada elemento de A está relacionado con exactamente un elemento de B ${}\to \forall a\in A,\forall b,c\in B:((aRb\wedge aRc\Rightarrow b=c)\wedge \exists d\in B:aRd)\equiv \forall a\in A: \exists!b\in B:aRb{}$
- Una función parcial es una función que no es total
- Si ${}f:A\to V\text{ y }A'\subseteq A{}$, la restricción de${}f\text{ a }A{}$, denotada ${}f|_{A'}{}$ se define como ${}f|_{A'}:A'\to B\text{ con }f|_{A'}(a):f(a){}$

- Dos funciones ${}f,g:A\to B{}$ son iguales si las relaciones correspondientes son iguales, ya que denotan el mismo subconjunto del producto cartesiano ${}A\times B{}$
	1. ${}f,g:A\to B{}$
	2. ${}Dom(f)=Dom(g)=D\subseteq A{}$
	3. ${}\forall x \in D: f=g{}$ comprobar en cada
- Los únicos operadores bien definidos para funciones son ${}\cap, \circ, \backslash{}$. Los demás pueden producir una relación que no es una función

**Composición de funciones**
- La composición de funciones hereda la asociatividad de las relaciones. si ${}f:A\to B, g:B\to C\text{ y } h:C\to D\text{ son funciones con }\mathrm{Im}(f)\subseteq Dom(g)\text{ y }\mathrm{Im}(g)\subseteq Dom(h)\text{ entonces }(f \circ g)\circ h=f \circ (g\circ h){}$
- En discreta, ${}f\circ g(x)\equiv g(f(x)){}$ (contrario que en cálculo)

**Inversa de una función total**
- La función inversa de una función ${}f:A\to B{}$
	* Una post-inversa de ${}f:A\to B\equiv f_{pos}:B\to A|f\circ f_{pos}=id_{A}{}$
	* Una pre-inversa de ${}f:A\to B\equiv f_{pre}:B\to A|f_{pre}\circ f=id_{B}{}$
		+ Ambas pueden no existir o no ser únicas
	* La inversa bilateral de ${}f:A\to B\equiv f^{-1}:B\to A|f\circ f^{-1}=id_{A}\wedge f^{-1}\circ f=id_{B}{}$
		+ Una inversa puede no existir, pero si existe es única. Si tiene una post-inversa y pre-inversa, son iguales (se cumple en funciones biyectivas): ${}f_{pos}=id_{B}\circ f_{pos}=(f_{pre}\circ f)\circ f_{pos}=f_{pre}\circ f(\circ f_{pos})=f_{pre}\circ id_{A}=f_{pre}{}$

**Propiedades importantes de funciones**
- Inyectividad: ${}\forall x_{1},x_{2}\in A:f(x_{1})=f(x_{2})\implies x_{1}=x_{2}{}$
- Suprayectividad: ${}\forall y\in B: \exists x \in A:f(x)=y{}$
- Biyectividad (es inyectiva y suprayectiva)

- Si ${}f:A\to B{}$ es inyectiva, ${}f^{-}:A\to \mathrm{Im}_{f}(A){}$ definida por ${}f^{-}(a)=f(a)\forall a \in A{}$ es biyectiva
	* Es decir, la función ${}f^{-}{}$ con codominio ${}\mathrm{Im}_{f}(A)\subseteq B{}$ es sobreyectiva

**Caracterización de las propiedades de las funciones**
- En funciones totales, una función es:
	1. inyectiva sii tiene una post-inversa
	2. sobreyectiva sii tiene una pre-inversa
	3. biyectiva si tiene una inversa

- Si ${}f:A\to B,g:B\to C{}$ son funciones
	1. Si ambas son inyectivas ${}\implies f\circ g{}$ inyectiva
	2. Si ambas son sobreyectivas ${}\implies f\circ g{}$ sobreyectiva
	3. Si ambas son biyectivas ${}\implies f\circ g{}$ biyectiva

**Funciones n-arias**
- Definición: una función del producto cartesiano ${}A_{1}\times\dots\times A_{n}{}$ en un conjunto ${}B{}$ es una relación ${}R\in p(A_{1}\times \dots \times A_{n}\times B):{}$ Cada elemento de la función está relacionado con 0 o 1 elementos de ${}B{}$ (no puede tener 2 salidas distintas)

- Una función total del producto cartesiano ${}A_{1}\times\dots\times A_{n}{}$ en un conjunto ${}B{}$ satisface que cada elemento del producto cartesiano está relacionado con exactamente un elemento de B
- Una función parcial es una función que no es una función total

### 2.3 Representación gráfica
**Representación gráfica de una relación**
- Una reducción binaria ${}R{}$ en un conjunto finito ${}A{}$ puede representarse con un grafo dirigido de vértices etiquetados ${}G{}$
	* ${}G{}$ tiene un vñertice por cada elemento de ${}A{}$, etiquetado con ese elemento
	* ${}G{}$ tiene una arista dirigida por cada elemento de ${}R\subseteq A\times A{}$

- Para simplificar un grafo se puede emplear la reducción reflexiva y la relación transitiva, y para añadir elementos a un grafo se pueden emplear la clausura reflexiva y la clausura transitiva
	* La reducción transitiva de una relación ${}R{}$ en un conjunto ${}A{}$ es la relación obtenida todos los elementos deducibles por transitividad
	* La reducción reflexiva de una relación ${}R{}$ en un conjunto ${}A{}$ es la relación obtenida de ${}R{}$ eliminando elementos para que ningún elemento esté relacionado consigo mismo. Si se reduce la reducción reflexiva se pierde la diferencia entre, por ejemplo, ${}\geq \text{ y }>{}$.
		1. Si ${}\sqsubseteq{}$ es un orden parcial en A, la relación ${}\sqsubset{}$ es la reducción reflexiva de ${}\sqsubseteq{}$
		2. Si ${}\sqsubset{}$ es un orden estricto en ${}A{}$, la relación ${}\sqsubseteq{}$ es la clausura reflexiva de ${}\sqsubset{}$

- Por definición, órdenes parciales y parciales estrictos se corresponden 1-1 (son superconjunto o conjunto del otro)
- Conjunto parcialmente ordenado (poset): conjunto de un orden parcial

**Diagramas de Hasse**
- Un diagrama de Hasse representa gráficamente un orden parcial finito, que es más simple que el grafo de la relación del orden parcial. 
- Definición:
	* El grafo de la relación de la reducción transitiva y reflexiva de un orden parcial (relación de cobertura)
	* La reducción transitiva y reflexiva del grafo de la relación de un orden parcial

- Relativo a la orientación, en un diagrama de Hasse se sitúan los elementos que relacionan a más partes de la relación abajo
- Los diagramas de Hasse de un orden parcial y de un orden estricto coinciden (por la reducción reflexiva)

### 2.4 Cardinalidad, supremo e ínfimo
**Elementos maximales y minimales**
- Sea ${}(A,\sqsubseteq){}$ un poset y ${}S\subseteq A{}$, entonces:
$$
\begin{cases}
1) & x \in S \text{ es un maximal en } S \text{ si } \nexists y \in S : x \sqsubset y, \\
   & \text{es decir, } \forall y \in S : \neg(x \sqsubseteq y \wedge x \neq y) \\[2ex]
2) & x \in S \text{ es un minimal en } S \text{ si } \nexists y \in S : y \sqsubset x, \\
   & \text{es decir, } \forall y \in S : \neg(y \sqsubseteq x \wedge x \neq y) \\[2ex]
3) & x \in S \text{ es el elemento máximo si es "más alto o igual" que todo elemento de } S \\[2ex]
4) & x \in S \text{ es el elemento mínimo de } S \text{ si es "más bajo o igual" que todo elemento de } S
\end{cases}
$$
- Si ${}S{}$ es finito, un elemento es el elemento máximo de ${}S{}$ si es el único maximal (ocurre análogamente con el mínimo y los elementos minimales)

**Cardinales, conjuntos finitos**
- Dado un conjunto finito ${}A{}$, la cardinalidad de ${}A=|A|\equiv{}$ número de elementos en A
- Para conjuntos finitos: 
$$
\begin{cases}
1)&\left| A\cup B \right|=\left| A \right|+\left| B \right|-\left| A\cap B \right| \\[2ex]
2)&\left| A\times B \right|=|A|*|B|\\[2ex]
3)&\left| A\backslash B\right|=|A|-\left| A\cap B \right| \\[2ex]
4)&A\subseteq B\implies|A|\leq|B| \\[2ex]
5)&\left| (A\to B) \right|=|B|^{|A|}\\[2ex]
6)&\left| p(A) \right|=2^{|A|}\\[2ex]

\end{cases}
$$
- Principio del palomar:
	* Si ${}f:A\to B{}$ es una función con conjuntos finitos tal que ${}|A|>|B|{}$, ${}f{}$ no puede ser inyectiva

- Principio de correspondencia 1-1
	* Si ${}f:A\to B{}$ es una finción que satisface ${}|A|\neq|B|{}$, ${}f{}$ no puede ser biyectiva

**Conjuntos infinitos**
$$
\begin{cases}
1)&A\preccurlyeq_{c}B\text{ si }\exists  \text{ una inyección }f:A\to B \\[2ex]
2)&A\sim_{c}B\text{ si }\exists  \text{ una biyección }f:A\to B \\[2ex]
3)&A\prec_{c}B\text{ si }A \preccurlyeq_c B \wedge A \not\sim_c B\text{ (existe inyección y no biyección)}
\end{cases}
$$
- Un conjunto ${}X{}$ es finito si ${}\exists n\in \mathbb{N}:X\sim_{c}(\mathbb{N} \backslash \mathbb{N}_{n})={0,1,\dots,n-1}\implies|X|=\left| \mathbb{N} \backslash \mathbb{N}_{n} \right|=n{}$
- Un conjunto es infiniyo si y solo si ${}\exists f:X\to X{}$ que es inyectiva pero no suprayectiva
	* Demostración: del lado derecho al izquierdo por el PHP

- ${}\sim_{c}{}$ no es una relación sobre el conjunto de los conjuntos
- Propiedades de la equipotencia:
$$
\begin{cases}
1)&\text{Analogía con la transitividad, reflexividad y simetría}
\end{cases}
$$
- Propiedades de la dominación:
$$
\begin{cases}
1)&\text{Propiedades análogas a la transitividad y reflexividad (propiedades de inyecciones)}  \\[2ex]
2)&A\sim_{c}B\to A\preccurlyeq_{c}B \\[2ex]
3)&A\subseteq B\to A \preccurlyeq_{c}\mathbb{N} \\[2ex]
4)&A\text{ es finito}\to A\preccurlyeq_{c}\mathbb{N}
\end{cases}
$$
- Propiedades de la dominación estricta:
$$
\begin{cases}
1)&\text{Analogía con la transitividad}
\end{cases}
$$
- Schröder-Bernstein: ${}A\preccurlyeq B\wedge B\preccurlyeq A\to A\sim_{c}B{}$
- A es infinito${}\to \mathbb{N}\preccurlyeq_{c}A{}$

**Conjuntos numerables**
- Un conjunto ${}X{}$ es numerable si ${}X\preccurlyeq_{c}\mathbb{N}{}$. Se distinguen 2 casos:
	1) ${}X{}$ es finito, y por tanto ${}X\preccurlyeq_{c}\mathbb{N} {}$
	2) ${}X{}$ es infinito${}\implies{}$infinito numerable
- La cardinalidad de los conjuntos numerables se denota ${}\aleph_{0}{}$

**Demostración de afirmaciones sobre numerabilidad**
- Sea ${}f:A\to B{}$
	1. Si ${}f{}$ es inyectiva y numerable, A es numerable
	2. Si ${}f{}$ es sobreyectiva y numerable, B es numerable
- Para demostrar que un conjunto ${}S{}$ es numerable, demostrar que existe inyección o suprayección en un conjunto numerable y viceversa

**Argumentos diagonales** 
 - Para demostrar numerabilidad: simplemente contar en diagonal. Esto construye de forma explícita una inyección o biyección.
 - Para demostrar no numerabilidad: suponer que es numerable y enumerarlo como una lista, derivar una contradicción construyendo en diagonal un elemento que no está en la lista

 -  Conjuntos de números:
	1) Los números racionales ${}\mathbb{Q}{}$ son numerables (visto en clase con los positivos).
	2) Los números reales ${}\mathbb{R}{}$ son no numerables (visto en clase con el intervalo ${}[0,1]{}$.
- Uniones y productos cartesianos:
	1) Una unión numerable de conjuntos numerales es numerable.
	2) Un producto cartesiano finito de conjuntos numerales es numerable. Argumento diagonal y luego inducción.
	3) Un producto cartesiano infinito numerable de conjuntos numerables no es numerable

---

## 3. Grafos
--- 
**Definición**
- Un grafo simple y no dirigido es un par ordenado ${}(V, E){}$ donde:
	* ${}V{}$ es un conjunto dinito y no vacío cuyos elementos se denominan vértices
	* ${}E\subseteq p_{2}(V)\implies p_{2}(V)=\{S\in p(V)|\left| S \right|\}=2{}$, es decir, un conjunto de subconjunto de los elementos de ${}V{}$ cuyos elementos se denominan aristas
- Un grafo simple es un conjunto de vértices unidos por una única arista no dirigida

**Terminología**
- Los dos elementos de ${}e\in E{}$ se denominan extremos de ${}e{}$
- Si dos vértices son extremos de una arista se dice que son adyacentes o vecinos
	* Vecindad de ${}u\implies N(u)=\{v\in V|\{u, v\}\in E\}{}$
- Si ${}e=\{u,v\}{}$ es una arista:
	* ${}e{}$ conecta ${}u{}$ y ${}v{}$
	* ${}u{}$ está conectado con ${}v{}$
	* ${}e{}$ es incidente con ${}u{}$ y ${}v{}$

**Observaciones**
- No permiten bucles
- No permiten más de una arista entre dos vértices
- No contienen aristas con dirección definida

**Multigrafos**
- Un multigrafo no dirigido es una terna ordenada ${}(V, E, I)\implies{}$
$$
\begin{cases}
V\text{ es un conjunto finito y no vacío cuyos elementos se denominan vértices} \\[2ex]
E\text{ es un conjunto finito distinto de }V\text{ cuyos elementos se denominan aristas} \\[2ex]
I\text{ es una función de incidencia }I:E\to p_{2}(V)


\end{cases}
$$

**Terminología**
- Dado ${}e\in E{}$, los dos elementos de ${}I(e){}$ se denominan extremos de ${}e{}$. Usando una relación de incidencia, ${}u,v{}$ son extremos de ${}e{}$ si ${}(u,e,v)\in I{}$
- Dos aristas con el mismo extremo son paralelas
- Si dos vértices son extremos de una arista son adyacentes
- Si ${}u{}$ es un vértice, ${}N(u)\equiv{}$ vecindad ${}\implies N(u)=\{v\in V|\exists e\in E|I(e)=\{u,v\}\}{}$. Si usamos una relación de incidencia: ${}\implies N(u)=\{u\in V \ | \ \exists e\in E \ | \ I(e)=(u,e,v)\in I\}{}$
- Si ${}I(e)=\{u,v\}{}$, decimos que:
	* ${}e{}$ conecta con ${}u{}$ y ${}v{}$
	* ${}u{}$ está conectado con ${}v{}$
	* ${}e{}$ es incidente con ${}u{}$ y ${}v{}$
- El grafo completo de tamaño ${}n{}$ es el grafo ${}K_{n}=(V,E){}$ donde ${}\left| V \right|=n{}$ y ${}E=p_{2}(V){}$
- El complemento del grafo ${}G=(V,E){}$ es el grafo ${}G^{c}=(V,E){}$ donde ${}E^{c}=p_{2}(V)\backslash E{}$

**Observaciones**
- Un multigrafo no permite bucles
- No contempla una dirección definida

**Relación de incidencia**
- Se puede usar una relación de incidencia en ligar de una función: ${}I\subseteq V\times E \times V{}$ con las siguientes restricciones:
	1. ${}(v,e,u)\notin I,\forall v\in V{}$ (sin bucles)
	2. ${}(u,e,v)\in I\implies(v,e,u)\in I{}$ (aristas no dirigidas)

**Subgrafos**
- Un grafo ${}G_{2}=(V_{2},E_{2}){}$ es un subgrafo de un grafo ${}G_{1}=(V_{1},E_{1}){}$ si ${}V_{2}\subseteq V_{1}\wedge E_{2}\subseteq E_{1}{}$. Si ${}\forall u,v\in V_{2},\{u,v\}\in E_{1}\implies\{u,v\}\in E_{2}{}$, se dice que ${}G_{2}{}$ es un subgrafo completo de ${}G_{1}{}$
	* Para que ${}G_{2}{}$ sea un subgrafo debe ser un grafo, por lo que un elemento de ${}E_{2}{}$ tiene que conectar necesariamente vértices en ${}V_{2}{}$
- Un multigrafo ${}G_{2}=(V_{2},E_{2},I_{2}){}$ es un subgrafo de un multigtrafo ${}G_{1}=(V_{1},E_{1},I_{1}){}$ si ${}V_{2}\subseteq V_{1}, \ E_{2}\subseteq E_{1}{}$ y ${}\forall e\in E_{2}, \ I_{2}(e)=I_{1}(e){}$. Si ${}\forall u,v\in V_{2}, \ \exists e\in E_{1}|I_{1}(e)=\{u,v\}\implies e\in E_{2}{}$, se dice que ${}G_{2}{}$ es un subgrafo completo de ${}G_{1}{}$
	* Si usamos una relación de incidencia, la tercera condición para ser subgrafo es ${}I_{2}\subseteq I_{1}{}$ y la condición para subgrafo completo es ${}\forall u,v \in V_{2}, \ \exists e\in E_{1}|(u,e,v)\in I\implies e\in E_{2}{}$

**Grados**
- Sea ${}G{}$ un grafo ${}(V,E){}$ o un multigrafo ${}(V,E,I){}$, ${}deg(v)=\left| \{e\in E|e\text{ es incidente con }v\} \right|{}$, es decir, el número de aristas coincidentes con él
- Teorema del apretón de manos: 
	* Sea ${}G=(V,E)\vee(V,E,I)\implies \sum_{v\in V} deg(v)=2\left| E \right|{}$. Cada arista contribuye con 2 a la suma de grados ya que es incidente con exactamente dos vérticces
- Corolario
	* El número de vértices de grado impar es par, ya que 
$$
\sum_{v\in V, \ deg(v) \text{ impar}} deg(v)+ \sum_{v\in V, \ deg(v) \text{ par}} deg(v)=2\left| E \right|\implies \left| \{v\in V| deg(v)\text{ impar}\} \right|\text{ es par}
$$
- Se dice que un grafo simple es regular si todos los vértices tienen el mismo grado, y r-regular si todos tienen grado r
	* Un grafo ${}r-{}$regular es completo si ${}\left| V \right|=r+1{}$, por la definición de completitud y regularidad

**Conectividad**
- Sea ${}G=(V,E){}$, un camino ${}p{}$ en ${}G{}$ es una sucesión ${}\{v_{0},\dots,v_{n}\}:n\geq 0 \ | \ \forall i, \ 0\leq i\leq n:v_{i}\in V \wedge \forall j, \ 0<j\leq n: \{v_{j-1},v_{j}\}\in E{}$ 
	* Se dice que el camino empieza en ${}v_{0}{}$ y termina en ${}v_{n}{}$, que es un camino de ${}v_{0}{}$ a ${}v_{n}{}$ y que su longitud es ${}len(p)=n{}$. Si ${}u{}$ y ${}v{}$ son vértices consecutivos del camino ${}p{}$, se dice que ${}p{}$ recorre la arista ${}\{u,v\}{}$

- Sea ${}G=(V,E,I){}$, un camino en ${}G{}$ es una sucesión ${}\{v_{0},e_{1},v_{1},\dots,v_{n-1},e_{n},v_{n}\}:n\geq 0|\forall i, \ 0\leq i\leq n:v_{i}\in V\wedge \forall j, \ 0<j\leq n:(e_{j}\in E\wedge I(e_{j})=\{v_{j-1},v_{j}\}){}$
	* Si usásemos una relación de incidencia la última cláuseula sería ${}(v_{j-1},e_{j},v_{j})\in I{}$

1. Un camino simple es un camino en el que no hay aristas repetidas
2. Un camino básico es un camino en el que no hay vértices repetidos, salvo que se puede empezar y terminar en el mismo vértice
3. Un circuito es un camino que empieza y termina en el mismo vértice
	* Un circuito básico se denomina ciclo. Si un grafo no contiene ciclos no triviales es acíclico 

- Sea ${}G{}$ un multigrafo y ${}p{}$ un camino en ${}G{}$ que no es el ciclo trivial de 2 vértices y 1 arista:
	* Si ${}p{}$ es básico, también es simple 
	* Si es simple, no es necesariamente básico

- Se dice que dos vertices están conectados si existe un camino entre ellos. Un grafo no dirigido es conexo si todo par de vértices está conectado
- Sea ${}G=(V,E){}$ un grafo o ${}G=(V,E,I){}$ un multigrafo y ${}u,v \in V\implies u \text{ y }v{}$ están conectados por un camino si están conectados por un camino básico
- Sea ${}G=(V,E){}$ un grafo. La relación de conectividad ${}C\subseteq V\times V\equiv uCv\Leftrightarrow u \text{ y } v{}$ están conectados por un camino
	* La relación de conectividad ${}C{}$ es una relación de equivalencia
	* La clase de equivalencia de ${}u\in V{}$ de un grafo ${}G{}$ bajo ${}C,[u]_{C}=\{v\in V|u Cv\}{}$ es el conjunto de vértices de ${}G{}$ que están conectados a ${}u{}$ por un camino

- Sea ${}G=(V,E){}$ un grafo, ${}u\in V{}$. La componente conexa de ${}u{}$ es el grado ${}G_{[u]_{C}}=([u]_{C}, E_{[u]_{C}}){}$ donde ${}E_{[u]_{C}}\subseteq E:G_{[u]_{C}}{}$ es un subgrafo completo de ${}G{}$
	1. En una componente conexa cada dos vértices están conectados por un camino
	2. Una componente conexa de un grafo es un subgrafo conexo maximal de ese grafo
	3. Un grafo conexo es un grafo con una única componente conexa

**Caminos de Euler y circuitos de Euler**
- Definiciones:
	* Un camino de Euler es un camino simple que recorre todas las aristas. 
	* Un circuito de Euler es un camino de Euler que es un circuito
		+ Si un grafo tiene un circuito de Euler es euleriano
		+ Si un grafo tiene un camino de Euler que no es un circuito de Euler es semieuleriano (es decir, si tiene dos vértices con grado impar)

- Si un grafo o multigrafo ${}G{}$ es conexo, un camino de Euler contiene todos sus vértices
- Un grafo o multigrado conexo tiene un circuito de Euler si cada uno de sus vértices tiene grado par
	* ${}\implies{}$ Cada aparición de un vértice en un circuito de euler lo es como extremo de dos aristas, por lo que dado que el circuito es simple, cada aparición contribuye con 2 al grado de ese vértice. Como el grafo es conexo y recorre todas sus aristas, el circuito contiene todos los vértices del grafo, por lo que el grado de todos ellos es par

- Un grafo o multigrafo conexo ${}G{}$ tiene un camino de Euler pero no un circuito de Euler si exactamente dos de sus vértices tienen grado impar
	* ${}\implies{}$ Ya no termina donde empieza, por lo que tanto el inicio como el final contribuyen en 1 al grado. El resto de vértices contribuye en 2.
	* ${}\impliedby{}$ Sean ${}u{}$ y ${}v{}$ los vértices de grado impar. añadimos a ${}G{}$ una nueva arista ${}e'{}$ que conecta ${}v{}$  con ${}u{}$ para obtener ${}G''{}$. Todos los vértices de ${}G''{}$ tienen grado par

**Ciclos de Hamilton**
- Sea ${}G{}$ un grafo o multigrado
	* Un ciclo de Hamilton es un ciclo que contiene todos los vértices de ${}G{}$
	* Se dice que ${}G{}$ es hamiltoniano si contiene un ciclo de Hamilton

- Deteminar si un grafo arbitrario es Hamiltoniano es dificil y no se pueden usar algoritmos eficientes
	 1. Un grafo no conexo o de grado 1 no puede ser hamiltoniano
	 2. Si un vértice del grafo tiene grado 2, sus dos aristas incidentes deben estar en el ciclo de Hamilton
	3. Teorema de Dirac: Un grafo simple con ${}n{}$ vértices, donde ${}n\geq 3{}$ es hamiltoniano si todo vértice tiene grado ${}n / 2{}$ o mayor

**Grafos dirigidos**
- Un grafo dirigido simple es un par ordenado ${}(V,A){}$
	1.  ${}V{}$ es un conjunto finito cuyos elementos son vértices
	2. ${}A\subseteq V\times V{}$ es una relación denominada relación de adyacencia. Un elemento ${}(u,v)\in A{}$ se denomina arco y se dice que empieza en ${}u{}$ y termina en ${}v{}$

- El conjunto de arcos es finito y puede ser vacío
- Se permiten bucles, ya que ${}(u,u){}$ es un par ordenado posible
- no permite más de un arco entre vértices dados

**Conectividad en grafos dirigidos**
- Sea ${}G=(V,A){}$ un grafo dirigido, un camino dirigido ${}p{}$ en ${}G{}$ es una sucesión ${}\{v_{0},\dots,v_{n}\}{}$ con 
$$
  n\geq 0| \forall i,0\leq i\leq n:v_{i}\in V\wedge \forall j, 0<j\leq n:(v_{j-1},v_{j})\in A
  $$
	- Se traslada de forma directa la defiminción de camino simple, camino básico, circuito y ciclo de los grafos no dirigidos

- Los grafos dirigidos pueden representarse mediante listas y matrices de adyacencia
	1. La lista corresopondiente al vértice ${}v{}$ de una lista de adyacencia contiene todos los vertices ${}u: \exists(u,v)\in A{}$
	2. La matriz de adyacencia contiene en la posición ${}(i,j){}$ un ${}1{}$ si hay un arco que empieza en el vértice ${}v_{i}{}$ y termina en ${}v_{j}{}$ y un 0 en otro caso. 
		+ La matriz de adyacencia no es necesariamente simétrica, ya que un arco ${}(v,u)\centernot\implies \exists(u,v){}$

- Los vértices de los grafos dirigidos tienen dos tipos de grado. Sea ${}G=(V,A){}$ un grafo dirigido y ${}v\in V{}$:
	1. El grado de salida de ${}v{}$ se define como ${}\delta^{+}(v)=\left| \{u|(v,u)\in A\} \right|{}$
	2. El grado de entrada de ${}v{}$ se define como ${}\delta^{-}(v)=\left| \{u|(u,v)\in A\} \right|{}$
		+ Para un grafo dirigido ${}G=(V,A){}$ 
$$
\sum_{v\in V}\delta^{+}(v)=\left| A \right|=\sum_{v\in V}\delta^{-}(v)		  
‌$$
- El grado no dirigido subyacente ${}G'=(V,E){}$ de un grafo dirigido es el grafo que se obtiene al eliminar la dirección, es decir, ${}\{u,v\}\in E\text{ si }(u,v)\in A\vee(v,u)\in A{}$

- Hay dos nociones de conectividad en grafos dirigidos:
	1. Un grafo dirigido ${}G=(V,A){}$ es débilmente conexo si el grafo subyacente es conexo
	2. Un grafo dirigido ${}G=(V,A){}$ es fuertemente conexo si hay un camino dirigido desde cada vértice hasta cada uno de los demás vértices

- Si se define la siguiente relación entre vértices: dos vértices están relacionados si hay un camino dirigido entre ellos en ambos sentidos, La relación es de equivalencia y la clase de equivalencia de ${}v{}$ bajo esta relación es la componente fuertemente conexa de ${}v{}$ en ${}G{}$

--- 

## 4. Combinatoria
--- 
**Permutaciones** 
- Voto preferencial completo (segunda vuelta instantánea)
	* Cantidad de configuraciones al ordenar ${}n{}$ elementos ${}\equiv P_{n}=n*(n-1)*(n-2)*\dots*1=n!{}$

**Variaciones**
- Voto preferencial opcional/semi-opcional
	* Elección y ordenamiento de un subconjunto entre ${}n{}$ elementos
		+ En el semi-opcional existe un mínimo
	* Suponiendo caso semi-opcional y el conjunto de tamaño ${}r,{}$ ${}V_{n,r}=n*(n-1)*(n-2)*\dots*(n-r+1)=\dfrac{n!}{(n-r)!}{}$
		+ ${}P_{n}=V_{n,n}{}$  ya que la permutación es una variación en un conjunto de ${}n{}$ elementos
		+ ${}V_{n,r}=V_{n,m}*V_{n-m, r-m}:m<n{}$

**Combinaciones**
- Votación plurinominal
	* Elección de un subconjunto no ordenado de ${}r{}$ elementos entre ${}n{}$ elementos
		+ Todas las ordenaciones de un subconjunto son iguales. Estamos eligiendo ${}r{}$ y el orden nos es indiferente por lo que es 
$$
‌	‌	  C_{n,r}=V_{n,r} / P_{r}= \dfrac{n!}{(n-r)!r!}= \dbinom{n}{r}
	 $$
  - Es decir, cogemos todas las variaciones (los subconjuntos de tamaño ${}r{}$ ordenados), y se divide entre las permutaciones (la cantidad de órdenes) 

**Combinaciones con repetición**
- Votación acumulativa 
	* Se escoge un subconjunto en el que cada elemento ${}n{}$ se repite ${}r{}$ veces
	* El orden es indiferente pero puede haber repetición
		+ Número de combinaciones si se puede repetir
	* Por la complejidad de estos ejercicios se suelen plantear de otra forma
		+ Tenemos ${}(n-1){}$ barras (separadores entre elementos)
		+ Se construyen palabras con caracteres, definiendo un caracter que representa las opciones (barras) y otro que representa las repeticiones por elemento
		+ Se cuentan cuántas formas hay de poner ${}r{}$ elementos en un conjunto de tamaño ${}(r+n-1)\equiv \dbinom{n+r-1}{r}{}$
	* ${}CR_{n,r}=C_{n+r-1,r}= \dfrac{(n+r-1)!}{r!(n-1)!}{}${

**Variaciones con repetición**
- Cantidad de palabras de ${}r{}$ letras que se pueden construir con ${}n{}$ letras 
	* El orden importa pero puede haber repeticiones ${}n*n*\dots*n=n^{r}{}$ 

**Resumen**
- ¿Importa el orden?
	* SI - ¿Se permiten repeticiones? 
		+ SI - ${}VR_{n,r}=n^{r}{}$
		+ NO - ${}V_{n,r}=\dbinom{n}{n-r}!{}$
	* NO - ¿Se permiten repeticiones?
		+ SI - ${}CR_{n,r}= \dbinom{n+r-1}{r}{}$
		+ NO - ${}C_{n,r}=\dbinom{n}{r}= \dfrac{n!}{(n-r)!r!}{}$

**Coeficiente binomial**
- ${}\dbinom{n}{r}{}$ se llama coeficiente binomial. Tiene las siguientes propiedades
	1. ${}\dbinom{n}{r}=0\text{ si }r>n{}$
	2. ${}\dbinom{n}{r}=\dbinom{n}{n-r}{}$
	3. ${}\dbinom{n}{n}=\dbinom{n}{0}=1\implies 0! = 1{}$
	4. ${}\dbinom{n}{1}=n{}$
	5. ${}\dbinom{n}{r}=\dbinom{n-1}{r-1}+\dbinom{n-1}{r}{}$

**Teorema binomial**
- ${}\forall n\in \mathbb{N}{}$
$$\begin{align}
(a+b)^{n}=\sum ^{n}_{i=0}\dbinom{n}{i}a^{n-i}b^{i}\implies(a+b)^{2}=a^{2}+b^{2}+2ab , \ (a+b)^{3}=\dots
\end{align}
$$
- Corolarios:
	1. ${}2^{n}=\sum ^{n}_{i=0}\dbinom{n}{1}\implies{}$ Poner ${}a=b=1{}$
	2. ${}\sum ^{n}_{i=0}(-1)^{i}\dbinom{n}{i}=0\implies{}$ Poner ${}a=1, b=-1{}$

**Principio de inclusión-exclusión**
- ${}\left|A\cup B \right|=\left| A \right|+\left| B \right|-\left| A\cap B \right|{}$
- ${}\left| A\cup B\cup C \right|=\left| A \right|+\left| B \right|-(\left| A\cap B \right|+\left| A\cap C \right|+\left| B\cap C \right|)+\left| A\cap B \cap C \right|{}$
	* Esto se demuestra con combinaciones, tomando conjuntos ${}A_{1},\dots,A_{n}{}$. Todos los posibles subconjuntos ${}=p(\{1,\dots,n\}){}$
	* ${}p_{K}(\{1,\dots,n\})\subset p(\{1,\dots,n\}){}$
$$
\left| \cup_{i=1}^{n}A_{i} \right|=\sum ^{n}_{j=1}(-1)^{j-1}\alpha_{j}; \ \alpha_{j}=\sum \left| \cap_{i\in I} A_{i}\right|:I\in p_{K}(\{1,\dots,n\}) \wedge p_{R}(B)= \{B\in p(B)| \ \left| B \right|= R\}
$$
- Supongamos que ${}a{}$ es miembro de exactamente ${}r{}$ de los conjuntos ${}A_{1},..,A_{n}{}$. Se cuenta este elemento
	1) ${}\dbinom{r}{1}{}$ veces en ${}\alpha_{1}=\sum \left| A_{j} \right|{}$
	2) ${}\dbinom{r}{2}{}$ veces en ${}\alpha_{2}=\sum \left| A_{i}\cap A_{j} \right|{}$
	3) ${}\dbinom{r}{3}{}$ ceves en ${}\alpha_{3}=\sum \left| A_{i}\cap A_{j}\cap A_{R} \right|\dots{}$
	* ${}\dbinom{r}{m}{}$ veces en ${}\alpha_{m}=\sum_{\left| 1 \right|=m}\left| \cap_{j\in I}A_{j} \right|{}$

- Entonces en la fórmula, el elemento ${}a{}$ se cuenta ${}\dbinom{r}{1}-\dbinom{r}{2}+\dots+(-1)^{r+1}\dbinom{r}{r}{}$ veces. Sabemos que ${}\dbinom{r}{0}-\dbinom{r}{1}+\dots+(-1)^{r}\dbinom{r}{r}=0\implies \dbinom{r}{0}=1\implies 1-(\dbinom{r}{1}-\dbinom{r}{2}+\dots+(-1)^{r}\dbinom{r}{r})=0\implies\dbinom{r}{1}-\dbinom{r}{2}+\dots+(-1)^{r}\dbinom{r}{r}=1{}$

**Permutaciones circulares**
- En una permutación circular, el primer elemento y el último son iguales por la simetría rotacional. De esa forma, las ordenaciones tomadas de una manera concreta son equivalentes (cada elemento circular corresponde a ${}n{}$ elementos lineales). Por tanto, el número de posibles ordenaciones es ${}\dfrac{n!}{n}=(n-1)!{}$

**Permutaciones con repetición**
- En las permutaciones con repetición se toma un multiconjunto en el que cada elemento aparece repetido un número de veces. De esa manera, las posibles ordenaciones son la cantidad del número de elementos (es decir, ${}n!{}$) entre las multiplicidades de cada elemento distinto
	* ${}\dbinom{n}{n_{1}*\dots*n_{k}}{}$
- Se puede caracterizar una permutación con repetición como una manera de distribuir ${}n{}$ objetos distinguibles (el número de elementos) en ${}k{}$ categorías distinguibles (el número de categorías) asignando ${}n_{i}{}$ objetos a la categoría ${}i:1\leq i\leq k{}$
	* ${}\dbinom{n}{n_{1}*\dots*n_{k}}=\dbinom{n}{n_{1}}\dbinom{n-n_{1}}{n_{2}}\dots \dbinom{n-(n_{1}+n_{2}+\dots+n_{k-2})}{n_{k}}{}$

**Coeficiente multinomial**
$$
\dbinom{n}{n_{1},n_{2},\dots ,n_{k}}=\dfrac{n!}{n_{1}!n_{2}!\dots n_{k}!}; \\[2ex](x_{1}+x_{2}+\dots+x_{k})^{n}=\sum_{0\leq n_{i}\leq n\\ n_{1}+n_{2}+\dots+n_{k}=n}\dbinom{n}{n_{1},n_{2},\dots, n_{k}}x_{1}^{n_{1}} x_{2}^{n_{2}} \cdots x_{k}^{n_{k}}
$$

**Conteo por filas y columnas**
- Este problema se emprea para contar el número de elementos de una relación ${}R\subseteq X\times Y{}$, es decir, ${}\left| R \right|{}$ 
	* Se emplea una matriz ${}(M_{R})_{ij}=I_{R}(x_{i},y_{j}):{}$  ${}a_{ij}=0{}$ si  ${}(x_{i},y_{j})\notin R{}$ y ${}a_{ij}=1{}$ si ${}(x_{i},y_{j})\in R{}$
$$
  \left. \begin{array}{ll}
  \text{Filas: }  & \left| R \right|=\displaystyle\sum ^{m}_{i=1}\left| R_{i}  \right|=\sum_{x\in X}\left| R(x) \right| \\[2ex]
  \text{Columas: }  & \left| R \right| = \displaystyle\sum ^{n}_{j=1}\left| R_{j} \right|=\sum_{y\in Y}\left| R^{-1}(y) \right|
  \end{array}
  \right\}
  $$
---




# Cálculo
---

## 1. Números y conjuntos
---
**Definiciones**
- ${}\mathbb{N}\subsetneq \mathbb{Z}\subsetneq \mathbb{Q}\subsetneq \mathbb{R}\subsetneq \mathbb{C}{}$
- ${}\varnothing\to \text{conjunto vacio, } \varnothing\subseteq A, \ A\subseteq A\to \text{conjuntos impropios} {}$

**Operaciones con conjuntos**
$$
\begin{array}{l}
A \cup B = \{ x \mid x \in A \ \lor \ x \in B \} \\
A \setminus B = \{ x \in A \ \land \ x \notin B \} \\
A \cap B = \{ x \in A \ \land \ x \in B \} \\
A \subset X, \ A^{c} = \{ x \in X \mid x \notin A \} \\
\\
\begin{cases}
A = \{ a, b, c, d \} \\
B = \{ 1, 2, 3 \}
\end{cases} \\
A \times B = \{ (a,1), (a,2), (a,3), (b,1), (b,2), \dots \}
\end{array}
$$
**Propiedades de conjuntos**
- Distributiva:   ${}A\cup(B\cap C)=(A\cup B)\cap(A\cup C) \ y \ A\cap(B\cup C)=(A\cap B)\cup(A\cap C){}$
- Leyes de Morgan: ${}(A \cup B)^{c}=A^{c}\cap B^{c},(A \cap B)^{c}=A^{c}\cup B^{c} {}$
	* Para demostrarlas se toma un elemento ${}x \in X, x \notin A, x \notin B{}$

**Aplicaciones entre conjuntos**
- Una aplicación es un proceso en el que a cada elemento de A se le asigna un elemento de B
	* Ejemplo: Se le asigna una mesa a cada alumno

**Aplicaciones suprayectivas (sobre)**
- Cada elemento de A tiene un elemento de B, no hay "huecos"
	* Cada mesa tiene un alumno y cada alumno tiene una mesa
- Teniendo dos conjuntos, X e Y${}\text{, f sobre y}|y \in Y \exists x \in X \text{ con }f(x)=y{}$

**Aplicaciones inyectivas**
- ${}\text{f inyectiva si }f(x_{1})=f(x_{2})\Rightarrow x_{1}=x_{2}{}$
- No hay dos elementos del primer conjunto que compartan un elemento asignado en el segundo

**Aplicaciones biyectivas**
- f es biyectiva si es inyectiva y suprayectiva
- Dos conjuntos tienen el mismo cardinal si hay biyección entre ellos
- La biyección es una propiedad de las aplicaciones, no de los conjuntos
- Un conjunto infinito se define como aquel que tiene un subconjunto propio con el mismo cardinal
- ${}\#\equiv \text{cardinal}{}$

**Números naturales**
- Los naturales son el cardinal de un conjunto finito${}\to\#\{1,2,3\}=3{}$ ${}\#\mathbb{N}=\infty\text{ porque }f(n)=2n \text{ es una biyección entre }\mathbb{N}\text{ y el subconjunto de los pares}{}$

**Órden en ${}\mathbb{N}{}$**
- Definición: ${}n_{1}\leq n_{2} \ si \ \exists A_{1},A_{2}|n_{1}=\#A_{1},n_{2}=\#A_{2}\text{ y }A_{1}\subseteq A_{2}{}$
- No hay ningún número entre n y n+1
- ${}a\leq b,c \in \mathbb{N}\implies a+b\leq b+c, \ ac\leq bc{}$

**Números racionales y reales (especifidades respecto a los apuntes de matemática discreta)**
- Nota: Las raíces cuadradas de por sí son poisitivas 
- Reales:
	* Completitud: Todo subconjunto no vacío ${}A\subset \mathbb{R}{}$ y acotado inferiormente tiene ínfimo, y todo subconjunto ${}A\subset \mathbb{R}{}$ acotado superiormente tiene supremo
	* Cota superior: un número mayor que todos los elementos de A
	* Cota inferior: Un número menor que todos los elementos de A
	* Ínfimo: la mayor de las cotas inferiores de A
	* Supremo: La menor de las cotas superiores de A

---

## 2. Sucesiones y series
---
**Definición** 
- La sucesión: ${}f:\mathbb{N}\to \mathbb{R};f(n)=:a_{n}{}$ es el término n-ésimo de la sucesión. Las sucesiones tienen un orden, un valor asignado a cada término. 
- Notación: ${}(a_{n})^\infty_{n=1},\{a_n\}_{n\in \mathbb{N}}{}$

**Límites de sucesiones**
- Una sucesión converge a un número l si se le acerca infinitamente. La cola de una sucesión es todos los términos que se aproximan en cierto entorno. Con la cola se ve la convergencia de una sucesión 
$$
‌	  \{a_n\}_{n\in\mathbb{N}}\to l\in \mathbb{R} \ si \ \forall \epsilon>0 \exists n_{0}\in \mathbb{N}|\forall n \geq n_{0},a_{n}\in(l-\epsilon,l+\epsilon)
  $$
- Notación ${}\{a_{n}\}_{n\in \mathbb{N}}\to l\vee\lim_{ n \to \infty } a_{n}=l{}$
- El límite, si existe, es único. No puede haber dos cotas que contengan el límite
- Toda sucesión convergente está acotada

**Álgebra de límites**
- Binomio de Newton
$$(a+b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k$$
- Lema del sandwich
$$
a_{n}\leq b_{n}\leq c_{n}\forall n\in \mathbb{N};\lim_{\ n}a_{n}=\lim_{ n }c_{n}=a  
$$
	- Un buen ejemplo es el límite del coseno de n entre n si n ${}\to \infty{}$

**Suciesiones monótonas**
- Si tengo una sucesión creciente y acotada superiormente ${}\implies{}$ tiene límite
- Una sucesión decreciente y acotada inferiormente ${}\implies{}$ tiene límite
	* El límite es el supremo del conjunto ${}\{a_{n}|n \in \mathbb{N}\}{}$ (Ánalogo con decreciente, acotada inferiormente)
- Monóntona: o bien creciente o bien decreciente
- Nota: hay que comprobar si las sucesiones son decrecientes o crecientes y si estan acotadas superiormente. Ejemplo sucesión que da el número ${}e \to \left( 1+\frac{1}{n} \right)^{n}:\lim_{ n \to \infty }\left( 1+\frac{1}{n} \right)^{n}=e{}$ 
- Teorema de Bolzano-Wierstrass: Toda sucesión acotada tiene uan subsucesión convergente

**Sucesiones de Cauchy**
- Definición: Una sucesión ${}a_{n}{}$ es de Cauchy si ${}\forall \epsilon > 0 \exists n_{0}\in \mathbb{N}|\forall n, m\geq n_{0}, \left| a_{n}-a_{m} \right|<\epsilon{}$
- Sus términos se acercan entre sí sin mencionar ningún límite
- Cualquier sucesión convergente es de Cauchy
- Teorema de completitud en ${}\mathbb{R}{}$. Toda sucesión de Cauchy de números reales es convergente. 

**Sucesiones recurrentes**
- Cada término se define a partir del anterior. Ejemplos:
	* Sucesión aritmética: ${}a_{1};a_{n+1}=a_{n}+d{}$
	* Sucesión de Fibonacci: ${}a_{1}=a_{2}=1,a_{n+1}=a_{n}+a_{n-1}{}$

**Sucesiones de vectores**
- Una sucesión de vectores es una sucesión ${}(a_{n})_{n}{}$ donde cada término es un elemento de ${}\mathbb{R}^{n}{}$
- Convergencia: ${}(a_{n})\to L\text{ si }||a_{n}-L|| \to 0\text{ cuando }n\to \infty{}$

**Subsucesiones**
- Sucesión que se obtiene de otra seleccionando términos sin cambiar el orden
- Si ${}(a_{n})\to l{}$, entonces toda subsucesión de ${}(a_{n}){}$ converge a ${}l{}$
- Teorema de Bolzano-Wierstrass: Toda sucesión acotada tiene una subsucesión convergente

**Series**
- Una serie es una suma infinita de números ${}a_{1}+a_{2}+a_{3}+a_{4}+\dots+a_{n}+\dots: a_{n}\in \mathbb{R}\forall n\in \mathbb{N}=\sum_{n=1}^{\infty}a_{n}{}$
- Sucesión de términos de la serie: ${}(a_{n})^{\infty}_{n=1}{}$
- Una serie converge si existe el límite de las sumas parciales
$$
\sum_{n=1}^{\infty}a_{n}=\lim_{ N \to \infty } S_{N}, \quad S_{N}:=\sum_{n=1}^{\infty}a_{n}
$$
- Una serie diverge si no existe el límite de las simas parciales
- Si ${}\sum a_{n}{}$ converge, entonces ${}\lim_{ n }a_{n}=0$
	* Nota: si la sucesión ${}a_{n}{}$ no converge a 0, la serie no converge
- Fórmula a recordar: 
$$
\sum ^{N}_{n=1}r^{N}=\frac{r^{N}r-r}{r-1}=\frac{r^{N+1}-r}{r-1}
$$
- Si r es positivo y ${}r<1\to{}$ converge
- Si ${}r>1 \to{}$ no converge

**Series geométricas**$$
\sum_{n=1}^{\infty}ar^{n}
$$
- Propiedades, siendo ${}\sum a_{n},\sum b_{n}{}$ convergentes, ${}\lambda \in \mathbb{R} {}$
	* ${}\sum(a_{n}+b_{n})=\sum a_{n}\sum b_{n}{}$
	* ${}\sum\lambda a=\lambda \sum a{}$

**Series armónicas**
- Serie armónica: ${}1+\frac{1}{2}+\frac{1}{3}+\frac{1}{4}\dots=\sum{\infty}_{n=1} \frac{1}{n}{}$
- Diverge: Se comprueba que ${}S_{2^{m}}>1+m \frac{1}{n}{}$ por tanto la sucesión de sumas parciales no converge
- Generalización de la serie armónica
$$
\sum ^{\infty}_{n=1} \frac{1}{n^{p}}=
\begin{cases}
\infty & si\quad 0\leq p\leq 1 \\
\text{converge  } & si\quad p>1 
\end{cases}$$

**Series telescópicas**
- Un método que se basa en hallar sumas parciales que se cancelen descomponiendo una fracción 
	* Ej: ${}\sum \frac{1}{n(n+1)}=\sum \frac{A}{n}+\frac{B}{n+1}\to{}$ Las sumas parciales se cancelan así que da el primer término más el último

**Series absolutamente convergente**
- ${}\sum \left| a_{n} \right|<\infty\implies \sum a_{n}<\infty{}$
- Definición:
	* ${}\sum a_{n}{}$ es absolutamente convergente si ${}\sum \left| a_{n} \right|<\infty{}$
	* ${}\sum a_{n}{}$ es condicionalmente convergente si ${}\sum a_{n} < \infty, \sum \left| a_{n} \right|=+\infty{}$
- Criterio de Leibnitz: ${}a_{n}\geq 0\forall n,(a_{n})_{n}\text{ decreciente y }\lim_{ n}a_{n}=0 \implies\sum(-1)^{n}a_{n}{}$

**Criterios de convergencia**
- Comparación por cociente: ${}\sum a_{n},\sum b_{n}{}$ sea ${}\lim\frac{a_{n}}{b_{n}}= c\in \mathbb{R}\cup \left\{ \infty \right\}{}$
	1. Si ${}c \in \mathbb{R}, c\neq 0 \implies{}$ entonces ${}\sum a_{n}<\infty \Leftrightarrow \sum b_{n}< \infty{}$
	2. Si ${}c=0{}$, y ${}\sum b_{n}{}$ convergue ${}\Rightarrow \sum a_{n}{}$ converge
	3. Si ${}c=0{}$, y ${}\sum a_{n}{}$ diverge${}\Rightarrow \sum b_{n}{}$ diverge
		+ Si ${}c=\infty{}$, se aplica lo anterior a ${}\lim\frac{a_{n}}{b_{n}}{}$
- Criterio del cociente: ${}\sum a_{n}{}$ con ${}a_{n}>0\forall n;\lim_{ n }\frac{a_{n+1}}{a_{n}}=\alpha{}$
	1. Si ${}\alpha<1\implies \sum a_{n}< \infty{}$
	2. Si ${}\alpha>1 \implies \sum a_{n}=\infty{}$
	3. Si ${}\alpha=1{}$ puede pasar cualquier cosa
- Criterio de la raíz: ${}\sum a_{n};\lim_{ n }\sqrt[n]{ \left| a_{n} \right| }=\rho{}$
	1. Si ${}0\leq \rho<1\implies \sum a_{n}<\infty{}$
	2. Si ${}\rho>1{}$ o ${}\rho=+\infty\implies \sum a_{n}=\infty{}$
	3. Si ${}\rho=1{}$ puede pasar cualquier cosa

---

## 3. Continuidad
---
**Definiciones**
- Una aplicación ${}f:\mathbb{R}\to \mathbb{R}{}$ se llama función real de variable real (${}f: \mathbb{R}^{n}\to \mathbb{R}{}$ es una función real de varias variables reales)
- ${}f:\mathbb{R}^{n}\to \mathbb{R}^{m} {}$ es una función vectorial de varias variables reales
- Imagen: ${}\mathrm{Im}(f)=\{y \in \mathbb{R}|\exists x\text{ con }f(x)=y\}{}$
- Grafo: ${}Graf(f)=\{(x,f(x))|x \in Dom(f)\}{}$

**Teorema del cálculo de límites**
- Definición: Sea ${}f:\mathbb{R}\to \mathbb{R}{}$ una función; sea ${}a \in \mathbb{R}|\exists r>0 \text{ con } (a-r,a+r)-\{a\}\subset Dom(f){}$

- Decimos que ${}\lim_{ x \to a }f(x)=b \text{ si } \forall \epsilon>0\exists\delta>0|\text{ si }x \in(a-\delta, a+\delta)-\{a\}\text{, entonces }f(x)\in(b-\epsilon,b+\epsilon){}$ 
	* Si ${}\exists \lim_{ x \to a }f(x)\implies \exists!\lim_{ x \to a }f(x){}$
	* ${}f:\mathbb{R}\to \mathbb{R}, Dom(f)\supset(a-r,a+r) \text{ para algún } r>0 \implies\lim_{ x \to a}f(x)=b\Leftrightarrow{}$ para toda sucesión ${}x_{n}\to a_{n\to \infty}{}$, se tiene que ${}\lim_{ n \to \infty }f(x_{n})=b{}$

- Teorema de cálculo de límites:${}f,g: \mathbb{R} \to \mathbb{R}, \exists \lim_{ x \to a }f(x)=b_{1}, \exists \lim_{ x \to a }g(x)=b_{2}{}$
	1. ${}\exists \lim_{ x \to a } (f+g)(x)=b_{1}+b_{2}{}$
	2. ${}\exists \lim_{ x \to a } (fg)(x)=b_{1}b_{2}{}$
	3. ${}\exists \lim_{ x \to a } (\lambda f)(x)=\lambda b_{1} (\lambda \in \mathbb{R}){}$
	4. ${}\text{Si: }b_{2} \neq 0, \exists \lim_{ x \to a }\left( f\text{/}g \right)(x)=b_{1}\text{/}b_{2}{}$

**Asíntotas**
- ${}f{}$ tiene asíntota horizontal en ${}y=b{}$ si ${}\lim_{ x \to \infty }f(x)=b\vee \lim_{ x \to -\infty }f(x)=b{}$
- ${}f{}$ tiene asíntota horizontal en ${}x=a{}$ si ${}\lim_{ x \to a^{+} }f(x)=\pm\infty \vee \lim_{ x \to a^{-} }f(x)=\pm\infty{}$
- ${}f{}$ tiene asíntota oblicua en ${}y=ax+b{}$ si ${}\lim_{ x \to \infty }f(x)-(ax+b)=0 \vee\lim_{ x \to -\infty }f(x)-(ax+b)=0 {}$
	* ${}f(x){}$ tiene asíntota oblícua si y solo si ${}\lim_{ x \to \infty } \dfrac{f(x)}{x}=a{}$ y ${}\lim_{x \to \pm\infty} \left( f(x) - m x \right)=b{}$

**Continuidad**
- ${}f:\mathbb{R}\to \mathbb{R}, a \in \mathbb{R}|\exists \delta>0\text{ con }(a-\delta, a+\delta)\subset Dom(f){}$
	* ${}f{}$ es continua en el punto ${}a{}$ si ${}\lim_{ x \to a }=b=f(a){}$
	* ${}f{}$ es continua si es continua en todos los puntos de su dominio
- La composición de aplicaciones continuas es continua

**Teoremas importantes**
- ${}a,b\in \mathbb{R},a<b,f:[a,b]\to \mathbb{R} \text{ continua }\implies{}$${}f{}$ está acotada y  alcanza su máximo y su mínimo

- Teorema de Bolzano: ${}f:[a,b]\to \mathbb{R} \text{ continua }f(a)*f(b)<0\implies \exists c\in(a,b)|f(c)=0{}$
	* Nota: Se demuestra tomando la mitad del intervalo entre a y b, hallando sucesiones crecientes y decrecientes con los mismos límites

- Corollary: ${}f:[a,b]\to \mathbb{R}\text{ definida como }g(x)=f(x)-\lambda \ g\text{ continua; }g(a)=f(a)-\lambda<0;g(b)=f(b)-\lambda>0; \text{teorema de Bolzano}\implies \exists c\in[a,b]|g(c)=0\implies f(c)=g(c)+\lambda=\lambda{}$

---

## 4. Derivabilidad
---
**Definición**
- Sea ${}f:\mathbb{R}\to \mathbb{R}\text{ función }, a\in Dom(f)|\exists r>0 \text{ con }(a-r,a+r)\subset Dom(f){}$. Decimos que ${}f{}$ es derivable en ${}a{}$ si ${}\exists \lim_{ x \to a } \dfrac{f(x)-f(a)}{x-a}=\lim_{ h \to 0 }\dfrac{f(a+x)-f(a)}{h}{}$
- Recta tangente al grafo de ${}f{}$ en el punto ${}(a,f(a))\to{}$ recta que pasa por ${}(a,f(a)){}$ con pendiente ${}f'(a)\implies y=f'(a)(x-a)+f(a){}$ 

**Propiedades**
- ${}f:\mathbb{R}\to \mathbb{R}, a \in Dom(f), f{}$ derivable en ${}a{}$. Sea ${}r(x)=f'(x)(x-a)+f(a){}$ la recta tangente en ${}a\implies{}$
	1. ${}r(x){}$ pasa por ${}(a,f(a)){}$
	2. ${}\lim_{ x \to a } \dfrac{f(x)-r(x)}{x-a}=0{}$
	3. Si ${}s(x)=b(x-a)+f(a){}$ es una recta que pasa por ${}(a,f(a)){}$ y ${}\lim_{ x \to a } \dfrac{f(x)-r(x)}{x-a}=0{}$, entonces ${}s=r{}$
- La propiedad 2 nos dice que ${}f(x)-r(x){}$ tiende a 0 más deprisa que ${}x-z{}$ y 3 nos dice que las otras rectas que pasan por ${}(a,f(a)){}$ se acercan peor a ${}f{}$
- Si ${}f{}$ es derivable en ${}a\implies f{}$ continua en ${}a{}$

**Cálculo de derivadas**
- ${}f,g:\mathbb{R}\to \mathbb{R}{}$ derivables en ${}a{}$. Sea ${}\lambda \in \mathbb{R}\implies{}$
$$
\begin{array}{ll}
1) & (f+g)'(a)=f'(a)+g'(a)\\[2ex]
2) & (\lambda f)'(a)=\lambda f'(a)\\
3) & (fg)'(a)=f'(a)g(a)+f(a)g'(a)\\
4) & g'(a)\neq 0\implies \exists\left( \dfrac{1}{g} \right)'(a)= \dfrac{-g'(a)}{g^{2}(a)}\implies\left( \dfrac{f}{g} \right)'(a)=\dfrac{f'(a)g(a)-f(a)g'(a)}{g^{2}(a)}{}
\end{array}
$$
- ${}f(x)=x^{n},n\in \mathbb{Z}\implies f'(x)=nx^{n-1}{}$
$$
\begin{cases}
1)\ \text{Para }n\geq 0\text{, por inducción. Para }n=0,1\text{, ya lo sabemos. Suponemos cierto para }n\text{, veamos para }
\\ n+1:(x^{n+1})'=(x^{n}x)'=nx^{n-1}x+x^{n}=(n+1)x^{n}\\[2ex]
2)\ \text{Si }n<0, x^{n}=\dfrac{1}{x^{-n}}\implies(x^{n})'= \dfrac{-(-nx^{-n-1})}{x^{-2n}}=nx^{n-1}
\end{cases}
$$

**Regla de la cadena**
$$\mathbb{R}_{a}\to \mathbb{R}_{f(a)}\to \mathbb{R}\implies(g\circ f)'(a)=g'(f(a))f'(a)$$
- Si ${}f{}$ es biyectiva, ${}\exists f^{-1}\implies!\exists f^{-1}(y)|f(x)=y\implies f^{-1}(f(x))=x\implies f^{-1}\circ f=id\wedge f\circ f^{-1}=id{}$
- Teorema:
$$
\begin{array}{ll}
\left.
\begin{array}{l}
f :\mathbb{R}\to \mathbb{R}| \\
\exists r>0\text{ con }(a-r,a+r)\subset Dom(f) \\
\exists f'\text{ y es continua en}(a-r,a+r) \\
f'(a)\neq 0
\end{array}
\right\} 
\begin{array}{l}
1)\ \exists f^{-1}\text{ cerca de }a \\
2)\ f^{-1}\text{ es derivable en }f(a) \\
3)\ (f^{-1})'(f(a))=\dfrac{1}{f'(a)}
\end{array}
\end{array}
$$
$$
\begin{cases}
1) & \text{Como } \text{graf}(f) \text{ se acerca a la gráfica con } m>0, \text{ } f \text{ es creciente cerca de } a, \\
   & \text{por lo que es inyectiva y continua en un entorno de } a \\[2ex]
2) & \text{Se prueba que existe el límite correspondiente (la definición de derivada)} \\[2ex]
3) & \text{Derivamos las dos funciones de la igualdad } f^{-1} \circ f = \text{id}, \\
   & \text{obteniendo la siguiente expresión:} \\[1ex]
   & \quad \begin{aligned}
	   (f^{-1})'(f(x))f'(x) &= 1 \iff (f^{-1})'(f(x))=\dfrac{1}{f'(x)} \\
	   &\iff (f^{-1})'(y)=\dfrac{1}{f'(f^{-1}(y))}
	 \end{aligned}
\end{cases}
$$


**Otras reglas de derivación**
- ${}f(x)=e^{x}\implies f'(x)=e^{x}​{}$
- ${}f(x)=\sin(x)\implies f'(x)=\cos x\to{}$ Las únicas que se suponen, el resto se demuestran en base a estas igualdades
$$
‌	\begin{cases}
1) & f(x)=\cos x \implies f'(x)=-\sin x \\
‌	   & \text{Se demuestra derivando la igualdad } \sin^2 x + \cos^2 x = 1 \\[2ex]
2) & f(x)=\tan x \implies f'(x)=\dfrac{1}{\cos^2 x}=1+\tan^2(x) \\
‌	   & \text{Se demuestra derivando } \tan x = \dfrac{\sin x}{\cos x} \\[2ex]
3) & f(x)= \arctan x\implies f'(x)=\dfrac{1}{1+x^{2}} \\
‌	   & \text{Se demuestra sabiendo que } (f^{-1})'(y) = \dfrac{1}{f'(f^{-1}(y))} \\[2ex]
4) & f:(-1,1)\to(0,\pi), \ f(x)=\arccos x \implies f'(x)=\dfrac{-1}{\sqrt{1-x^2}}
‌	 \\[2ex]
5) & f:(-1,1)\to(-\pi /2, \pi /2), \ f(x)=\arcsin x\implies f'(x)=\dfrac{1}{\sqrt{ 1-x^{2} }}\\[2ex]
6) & f(x)=\log x \implies f'(x)=\dfrac{1}{x} \\
&\text{ Se obtiene con dfracciones y propiedades de logaritmos}
‌	\end{cases}
$$

**Derivadas laterales**
- ${}f'(a^{+})=\lim_{ x \to a^{+} } \dfrac{f(x)-f(a)}{x-a}{}$. En una función continua, ${}\exists f'(a)\Longleftrightarrow \exists f'(a^{-}),\ \exists f'(a^{+})|f'(a^{-})=f'(a^{+}){}$
- Siendo ${}f{}$ continua en ${}a{}$ y derivable cerca de ${}a{}$
	1) ${}\exists \lim_{ x \to a^{+} }f'(x)\in \mathbb{R}\cup\{\pm \infty\}\implies \exists f'(a^{+})=\lim_{ x \to a^{+} }f'(x){}$
	2) ${}\exists f'(a^{+})\centernot\implies \exists \lim_{ x \to a^{+} }f'(x){}$

**Máximos y mínimos locales**
- ${}f:\mathbb{R}\to \mathbb{R},a\in Dom(f){}$
	* ${}a{}$ es máximo relativo si ${}\exists r>0|f(a)\geq f(x)\forall x \in(a-r,a+r){}$
	* ${}a{}$ es mínimo relativo si ${}\exists r>0|f(a)\leq f(x)\forall x \in(a-r,a+r){}$

- ${}f:\mathbb{R}\to \mathbb{R},a{}$ máximo o mínimo relativo${}\implies \exists f(a)=f'(a)=0{}$
	* Se demuestra suponiendo que ${}a{}$ es un máximo o mínimo local y aplicando la definición previa

**Teorema de Rolle**
$$
\begin{array}{ll}
\left.
\begin{array}{l}
f:\mathbb{R}\to \mathbb{R}\text{ continua en }[a,b] \\
\text{derivable en }(a,b) \\
f(a)=f(b) 
\end{array}
\right\}
\implies \exists c\in (a,b):f'(c)=0
\end{array}
$$

**Teorema del valor medio**
$$
\begin{array}{ll}
\left.
\begin{array}{l}
f:\mathbb{R}\to \mathbb{R}\text{ continua en }[a,b] \\
\text{derivable en }(a,b)
\end{array}
\right\}
\implies \exists c\in (a,b):f'(c)=\dfrac{f(b)-f(a)}{b-a}
\end{array}
$$
**Regla de L'Hôpital**
- ${}f,g{}$ continuas en ${}(s,{}$ - completar
$$
\begin{array}{ll}
\left.
\begin{array}{l}
(i)&\lim_{ x \to s^{*} }f(x)=\lim_{ x\to s^{*} } g(x)=0 \ \vee  \\
&\lim_{ x \to s^{*} }f(x)=\lim_{ x\to s^{*} } g(x)=\pm \infty\\[2ex]
(ii)& g'(x)\neq 0 \ \forall x \in [a,b]-\{s\}\ \wedge \\
& \lim_{ x \to s } \dfrac{f'(x)}{g'(x)}
\end{array}
\right\}
\implies \exists \lim_{ x \to s^{*} } \dfrac{f(x)}{g(x)}=\lim_{ x \to s^{*} } \dfrac{f'(x)}{g'(x)}
\end{array}
$$

**Descripción geométrica del grafo de una función**
- Corolario del teorema del valor medio:
$$
‌  	  \left.
‌	  \begin{array}{ll}
‌	  1)&f(a)=f(b)\implies  \exists c\in(a,b)|f'(c)=0\\[2ex]
‌	  2)&\exists c \in (a,b)|f'(c)\neq 0\implies f(a)\neq f(b)\implies f\text{ inyectiva}
‌	  \end{array}
‌	  \right\}\implies\\[2ex]
\implies\begin{array}{ll}
\text{Si }f'(x)>0\forall x \in [a,b]\implies \text{creciente en } [a,b] \\
\text{Si }f'(x)<0\forall x \in [a,b]\implies \text{decreciente en } [a,b]
\end{array}
$$

**Concavidad y convexidad**
  - ${}f:[a,c]\to \mathbb{R}{}$ es convexa si para cada ${}x, y\in[a,b]{}$ el grafo de ${}f{}$ está por debajo de la recta que pasa por ${}(x,f(x)){}$ y ${}(y,f(y)){}$	  
$$
\left.
‌	  \begin{array}{ll}
‌	  1)&\text{Recta que pasa por los puntos: }r(t)=\dfrac{f(y)-f(x)}{y-x}(t-x)+f(x)\\[2ex]
‌	  2)&\text{Puntos en }[x,y]:\alpha x+(1-\alpha)y \ \forall \alpha \in [0,1] \\[2ex]
3)& f\text{ convexa}\Leftrightarrow \forall x,y \in [a,b]\wedge \forall \alpha \in [0,1], f(\alpha x+(1-a)y)\geq\alpha f(x)+(1-\alpha)f(y)
‌	  \end{array}

‌	  \right\}
  $$

**Puntos de inflexión**
- ${}f{}$ es convexa ${}\Leftrightarrow f'{}$ es creciente ${}\Leftrightarrow{}$ la gráfica de ${}f{}$ queda por encima de su recta tangente en cualquier punto 
- Si ${}\exists f'' \ | \ f''>0\in[a,b]\implies f{}$ convexa
	* Un punto de inflexión es un punto en el que la gráfica de ${}f{}$ queda a los dos lados de la recta tangente en ese punto

---

## 5. Polinomios y series de Taylor
---
**Polinomios**
- Sea ${}P(x)=a_{n}x^{n}+\dots+a_{1}x+a_{0}\implies P(0)=a_{0}{}$, por lo que derivando podemos obtener los distintos coeficientes: ${}P'(0)=a_{1},\dots,P^{n)}=n!a_{n}{}$
	* Los coeficientes están relacionados con las derivadas iteradas
	* Los factores que multiplican al término ${}a_{n}{}$ se obtienen al realizar las siguientes derivadas hasta que ${}a_{n}{}$ es el término independiente
- El anterior polinomio estaba centrado en 0, pero puede estar centrado en otros valores, como ${}a\implies P(x)=a_{n}(x-a)^{n}+\dots+a_{0}\implies P(a)=a_{0}{}$
$$
a_{k}=\frac{P^{k)}(a)}{k!}
$$

**Polinomio de Taylor de una función**
- Sea ${}f(x){}$ una función derivable ${}n{}$ veces en el punto ${}a{}$, definimos el polinomio de Taylor de ${}f{}$ de orden ${}n{}$ centrado en ${}a{}$ como:
$$
‌	P_{n,a}(x)=f(a)+\frac{f'(a)}{1!}(x-a)+\frac{f''(a)}{2!}(x-2)^{2}+\dots+\frac{f^{n)}(a)}{n!}(x-a)^{n}=\sum ^{n}_{k=0} \frac{f^{k)}(a)}{k!}(x-a)^{k}
$$
- Por lo visto antes, ${}P^{k)}_{n,a}(a)=k! \frac{f^{k)}(a)}{k!}=f^{k)}(a){}$. Es decir, la función coincide en el punto ${}k{}$ y la derivada de orden ${}k{}$ también coincide 
- Proposición: ${}f:(a-\epsilon,a+\epsilon)\to \mathbb{R}{}$ derivable n veces
$$
\begin{cases}
a)&\lim_{ x \to a }\frac{f(x)-P_{n,a}(x)}{(x-a)^{k}}=0\forall k\leq n \\[2ex]
b)&\text{Si un polinomio }Q(x)\text{ satisface que }\lim_{ x \to a }\frac{f(x)-Q(x)}{(x-a)^{k}}=0\forall k\leq n \implies Q(x)=P_{n,a}(x)
\end{cases}
$$

**Teorema de Taylor**
- Resto de orden ${}n{}$ centrado en ${}a{}$: ${}R_{n,a}(x)=f(x)-P_{n,a}(x){}$
- Teorema ${}f:[a,x]\to \mathbb{R}{}$ derivable ${}n+1{}$ veces en ${}[a,x]{}$
$$
R_{n,a}(x)= \frac{f^{n+1}(t)}{(n+1)!}(x-a)^{n+1} : a\leq t\leq x
$$
- Para ${}n=0{}$ se tiene el teorema del valor medio 

**Series de Taylor**
- Si una función ${}f{}$ es infinitamente derivable en ${}a{}$, podemos hacer polinomios de Taylor de todos los órdenes, llegando a la serie 
$$
\sum_{k=0}^{\infty} \frac{f^{k)}(a)}{k!}(x-a)^{k} 
$$
 - Tiene significado solo si es convergente para algún valor de x, y en ese caso se debe estudiar si la función definida por los valores de x donde converge es igual a la función ${}f{}$  
$$
\left.
\begin{array}{l} 
f:\mathbb{R}\to \mathbb{R},a\in Dom(f) \\[2ex]
\exists f^{k)}(a)\forall n \\[2ex]
R_{n,a}(x)\to_{n\to \infty}0\forall x
\end{array}
\right\} \implies f(x)=\sum ^{\infty}_{k=0}\frac{f^{k)}(a)}{k!}(x-a)^{k}
 $$
 - Demostración: 
$$
\sum_{k=0}^{\infty} \frac{f^{(k)}(a)}{k!} (x - a)^k = \lim_{n \to \infty} \sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!} (x - a)^k = \lim_{n \to \infty} (f(x) - R_{n,a}(x)) = f(x)
$$
- La función coincide con su serie de Taylor en los puntos ${}x{}$ en los que el resto ${}R_{n,a}(x){}$ tiende a ${}0{}$ 

**Funciones expresadas como series de potencias**
- Sea ${}f(x)=\sum ^{\infty}_{n=0}a_{n}(x-a)^{n}{}$ y suponiendo que ${}y \in Dom(f) {}$
	1) ${}(a-r,a+r)\subset Dom(f){}$, donde ${}r=\left| a-y \right|{}$
	2) ${}f'(x)=n\sum ^{\infty}_{n=1}a_{n}(x-a)^{n-1}, \forall x \in(a-r,a+r){}$
	* La serie de taylor de ${}f{}$ centrada en ${}a{}$ es ${}\sum ^{\infty}_{n=0}a_{n}(x-a)^{n}{}$
	* Iterando ${}(b)\to \exists f^{n)}(x)\forall n\text{ y }\forall x\in(a-r,a+r){}$

- Si una función está dada por una serie de potencias, su dominio es un punto, un intervalo o todo ${}\mathbb{R}{}$
	* Radio de convergencia: ${}sup\{r|(a-r,a+r)\subset Dom(f)\}{}$ 
	* Intervalo de convergencia: el dominio exacto

- Una función es analítica en ${}a{}$ si se puede representar como una serie de potencias con centro en ${}a{}$. Es analítica si es analítica en todo ${}a{}$ 

---

## 6. Integración
---
**Primitivas**
- Sea ${}f:(a,b)\to \mathbb{R}{}$ una función, ${}F{}$ es una primitiva si ${}\exists F|F'(x)=f(x)\forall x \in(a,b){}$
$$
\displaystyle \int f(x)dx=F(x)\Leftrightarrow F'(x)=f(x)
$$
- Si ${}F_{1}{}$ es otra primitiva de ${}x : F'_{1}(x)=F'(x)=f(x)\forall x \in n(a,b)\implies \exists K\in \mathbb{R}:F_{1}(x)=F(x)+K \forall x \in (a,b){}$
$$
\displaystyle \int f_{1}(x)dx=F_{1}(x)+K\Leftrightarrow
$$

**Integrales inmediatas**
- Sabiendo derivar se conocen algunas primitivas de forma inmediata
$$
\begin{array}{l@{\;}l@{\hspace{2em}}l@{\;}l}
\displaystyle \int C \, dx & = Cx & \displaystyle \int \dfrac{1}{1+x^2} \, dx & = \arctan x \\
\displaystyle \int x^n \, dx & = \dfrac{x^{n+1}}{n+1}, \ \forall n \in \mathbb{Z} \setminus \{-1\} & \displaystyle \int \dfrac{1}{\sqrt{1-x^2}} \, dx & = \operatorname{arcsen} x \\
\displaystyle \int \dfrac{1}{x} \, dx & = \ln |x| & \displaystyle \int \dfrac{-1}{\sqrt{1-x^2}} \, dx & = \arccos x \\
\displaystyle \int e^x \, dx & = e^x & \displaystyle \int \operatorname{senh} x \, dx & = \cosh x \\
\displaystyle \int \operatorname{sen} x \, dx & = -\cos x & \displaystyle \int \cosh x \, dx & = \operatorname{senh} x \\
\displaystyle \int \cos x \, dx & = \operatorname{sen} x & \displaystyle \int \dfrac{1}{\cosh^2 x} \, dx & = \tanh x \\
\displaystyle \int \dfrac{1}{\cos^2 x} \, dx & = \tan x & \displaystyle \int \dfrac{1}{\sqrt{1+x^2}} \, dx & = \operatorname{arcsenh} x
\end{array}
$$
- NOTA: Las funciones trigonométricas hiperbólicas se definen de la siguiente manera : 
$$
  \begin{array}{l}
  1) & \sinh x = \dfrac{e^{x}-e^{-x}}{2}  \\
  2) & \cosh x = \dfrac{e^{x}+e^{-x}}{2} \\
  3) & \tanh x = \dfrac{\sinh x}{\cosh x}
  \end{array}
  $$

**Integración por partes**
- ${}(fg)'=f'g+fg'\implies \displaystyle \int(fg)'=\displaystyle \int f'g+fg'\implies \displaystyle \int f'g=fg-\displaystyle \int fg'{}$

**Cambio de variable**
- Se cambia algo en función de x por ${}u{}$. Se cambia también ${}dx{}$
	* ${}u=f(x)\to du=f'(x)dx{}$
	* ${}x=f(u)\to dx=f'(u)du{}$

**Integración de funciones racionales**
- Para cualquier función racional $\frac{P(x)}{Q(x)}$:
  1. Se divide para que el grado de ${}P(x){}$ sea estrictamente menor que el de ${}Q(x){}$.
  2. Se factoriza ${}Q(x){}$:
     + Si ${}x = \alpha{}$ es una raíz real de ${}Q(x){}$, ${}x - \alpha{}$ es un factor de ${}Q(x){}$.
     + Si ${}a + ib \in \mathbb{C}{}$ es una raíz compleja de ${}Q(x){}$, su conjugada también lo es y ${}Q(x){}$ tiene un factor ${}(x - (a + ib))(x - (a - ib)) = x^2 - 2ax + a^2 + b^2 = (x - a)^2 + b^2{}$.
$$Q(x) = (x - \alpha_{1})^{r_{1}} \dots (x - \alpha_{u})^{r_{u}} ((x - a_{1})^{2} + b_{1}^{2})^{s_{1}} \dots ((x - a_{v})^{2} + b^{2}_{v})^{s_{v}} \\ \alpha_{i}, a_{i}, b_{i} \in \mathbb{R} \wedge r_{j}, s_{j} \in \mathbb{N}$$
  3. Si el grado de ${}P(x){}$ es menor que el grado de ${}Q(x){}$ se puede descomponer la fracción como una suma de fracciones simples.
  4. Se hace por separado la integral de cada uno de los sumandos.

**Sumas de Riemann y funciones integrables**
- Una partición ${}P{}$ del intervalo ${}[a,b]{}$ es dar unos cuantos puntos de ese intervalo, es decir, ${}P = \{t_{0}, t_{1}, \dots, t_{k}\} : a = t_{0} < t_{1} < \dots < t_{k} = b{}$.
- Sea ${}f: [a,b] \to \mathbb{R}{}$ una función acotada, se define como suma inferior de ${}f{}$ respecto de ${}P{}$:
  ${}I(f,P) = \sum_{i=1}^{k} (t_{i} - t_{i-1}) m_{i} : m_{i} = \inf\{f(x) \mid x \in [t_{i-1}, t_{i}]\} {}$
- Análogamente, la suma superior de ${}f{}$ respecto de ${}P{}$ es:
$$S(f,P) = \sum_{i=1}^{k} (t_{i} - t_{i-1}) M_{i} : M_{i} = \sup\{f(x) \mid x \in [t_{i-1}, t_{i}]\}$$
- ${}I(f,P) \le S(f,P){}$
- Sea ${}f: [a,b] \to \mathbb{R}{}$ acotada, es integrable si${}\sup\{I(f,P) \mid P \text{ partición de } [a,b]\} = \inf\{S(f,P) \mid P \text{ partición de } [a,b]\}{}$. 
	* Este número se denota ${} \displaystyle\int_{a}^{b} f{}$.
- Criterios de integración:
	* ${}f{}$ es integrable ${}\iff \forall \epsilon > 0 \, \exists P : S(f,P) - I(f,P) < \epsilon{}$
	* Dado ${}n \in \mathbb{N}{}$, la partición regular ${}P_{n}{}$ es la que divide ${}[a,b]{}$ en ${}n{}$ subintervalos iguales.
	* ${}f{}$ es integrable ${}\iff \lim_{n \to \infty} I(f,P_{n}) = \lim_{n \to \infty} S(f,P_{n}){}$
	* ${}f{}$ continua ${}\implies f{}$ integrable.

**Propiedades de la integral definida**
- ${}f, g: [a,b] \to \mathbb{R}{}$ integrables, ${}\lambda \in \mathbb{R}{}$:
	  1. ${}\forall c \in [a,b], \, \exists  \displaystyle\int_{a}^{c} f \text{ y }  \displaystyle\int_{c}^{b} f :  \displaystyle\int_{a}^{b} f =  \displaystyle\int_{a}^{c} f +  \displaystyle\int_{c}^{b} f{}$
	  2. ${}\forall a, b, c \quad  \displaystyle\int_{a}^{b} f =  \displaystyle\int_{a}^{c} f +  \displaystyle\int_{c}^{b} f{}$, donde ${} \displaystyle\int_{c}^{b} f = - \displaystyle\int_{b}^{c} f \text{ si } b < c{}$.
	  3. ${}f + g{}$ integrable y ${} \displaystyle\int_{a}^{b} (f + g) =  \displaystyle\int_{a}^{b} f +  \displaystyle\int_{a}^{b} g{}$.
	  4. ${}\lambda f{}$ es integrable y ${} \displaystyle\int_{a}^{b} \lambda f = \lambda  \displaystyle\int_{a}^{b} f{}$.
	  5. ${}f(x) \le g(x) \, \forall x \in [a,b] \implies  \displaystyle\int_{a}^{b} f \le  \displaystyle\int_{a}^{b} g{}$.
	  6. ${}m \le f(x) \le M \implies m(b - a) \le  \displaystyle\int_{a}^{b} f \le M(b - a){}$.
	  7. ${}|f|{}$ es integrable y ${}\left| \displaystyle\int_{a}^{b} f\right| \le  \displaystyle\int_{a}^{b} |f|{}$.

**Teorema fundamental del cálculo**
- Sea ${}f: [a,b] \to \mathbb{R}{}$ integrable ${}\implies \forall x \in [a,b], \, f: [a,x] \to \mathbb{R}{}$ es integrable. Se define la siguiente función: 
	* ${}F(x) =  \displaystyle\int_{a}^{x} f(t) \, dt \quad \forall x \in [a,b]{}$
- ${}f: [a,b] \to \mathbb{R}{}$ integrable ${}\implies F(x) =   \displaystyle\int_{a}^{x} f(t) \, dt{}$ continua en ${}[a,b]{}$.

- ${}f: [a,b] \to \mathbb{R}{}$ continua ${}\implies F(x) =  \displaystyle\int_{a}^{x} f(t) \, dt{}$ es derivable ${}\forall c \in [a,b]{}$ y ${}F'(c) = f(c){}$
	* (Se demuestra mediante la definición de la derivada, haciendo que los límites del máximo y mínimo en un intervalo converjan haciendo el intervalo más pequeño).

**Regla de Barrow**
$$
\left. \begin{array}{l} f: [a,b] \to \mathbb{R} \text{ continua} \\ \exists g : g' = f \text{ en } [a,b] \end{array} \right\} \implies  \displaystyle\int_{a}^{b} f(t) \, dt = g(b) - g(a)
$$
- Demostración: Sea ${}F(x) =  \displaystyle\int_{a}^{x} f(t) \, dt{}$, por el TFC, ${}F' = f{}$ y como ${}F' = g' \implies F, g{}$ se diferencian en una constante (TVM) ${}\implies \exists K \in \mathbb{R} : F(x) = g(x) + K{}$.
$$
F(a) =  \displaystyle\int_{a}^{a} f = 0 \implies K = -g(a) \implies  \displaystyle\int_{a}^{b} f(t) \, dt = F(b) = g(b) - g(a)
$$

---


## 7. Integrales impropias
---
**Definición**
- Una integral impropia es la generalización de las integrales en funciones no acotadas y fuera de intervalos cerrados

- Sean ${}b\in \mathbb{R}:f(b)\to \infty{}$ o ${}b=+\infty{}$ y ${}f:[a,b)\to \mathbb{R}{}$ 
$$
   \exists \displaystyle\int ^{r}_{a}f \forall r \in(a,b)\implies \displaystyle\int_{a}^{b}f(x)dx=\lim_{ r \to b^{-}} \displaystyle\int_{a}^{r}f(x)dx{}
  $$
  - Análogamente, ${}a\in \mathbb{R}:f(a)\to +\infty{}$ o ${}a=-\infty\to \mathbb{R}{}$ 
$$
   \exists \displaystyle\int ^{b}_{r}f \forall r \in(a,b)\implies \displaystyle\int_{a}^{b}f(x)dx=\lim_{ r \to a^{+}} \displaystyle\int_{r}^{b}f(x)dx{}
  $$
  - Sea ${}f: (a,b) \to \mathbb{R}{}$. Se elige un punto arbitrario ${}c \in (a,b){}$ y se divide la integral en dos sumandos: $$\displaystyle\int_{a}^{b} f(x) \, dx := \displaystyle\int_{a}^{c} f(x) \, dx + \displaystyle\int_{c}^{b} f(x) \, dx$$
  **Convergencia y divergencia:**
- Si el límite existe y es un número real (${}\in \mathbb{R}{}$), se dice que la integral impropia es convergente.
- Si el límite no existe o es ${}\pm\infty{}$, se dice que la integral impropia es divergente.
- Para que una integral dividida en varios sumandos impropios sea convergente, todos sus sumandos deben ser convergentes de forma independiente.
	* NOTA: Las integrales laterales divergen por separado

**${}p-{}$Integrales**
$$\displaystyle\int_{1}^{+\infty} \dfrac{1}{x^p} \, dx \begin{cases} \text{Converge a } \dfrac{1}{p-1} & \text{si } p > 1 \\[1.5ex] \text{Diverge a } +\infty & \text{si } p \le 1 \end{cases} \qquad \qquad \displaystyle\int_{0}^{1} \dfrac{1}{x^p} \, dx \begin{cases} \text{Converge a } \dfrac{1}{1-p} & \text{si } p < 1 \\[1.5ex] \text{Diverge a } +\infty & \text{si } p \ge 1 \end{cases}$$
- Mediante esta proposición se extrae que las series geométricas convergen solo si ${}p<1{}$

**Criterio de comparación directa** 
‌	Sean ${}f, g: (a,b) \to \mathbb{R}{}$ con ${}0 \le f(x) \le g(x){}$ para todo ${}x \in (a,b){}$.
1. Si ${}\displaystyle\int_{a}^{b} g(x) \, dx{}$ es convergente ${}\implies \displaystyle\int_{a}^{b} f(x) \, dx{}$ es convergente y se cumple ${}\displaystyle\int_{a}^{b} f(x) \, dx \le \displaystyle\int_{a}^{b} g(x) \, dx{}$.
2. Si ${}\displaystyle\int_{a}^{b} f(x) \, dx{}$ es divergente ${}\implies \displaystyle\int_{a}^{b} g(x) \, dx{}$ es divergente.

**Convergencia absoluta**
- Sea ${}f: (a,b) \to \mathbb{R}{}$. Se dice que la integral impropia es absolutamente convergente si la integral del valor absoluto es convergente: 
$$\displaystyle\int_{a}^{b} |f(x)| \, dx < \infty$$
- Teorema: Si ${}\displaystyle\int_{a}^{b} |f(x)| \, dx{}$ converge ${}\implies \displaystyle\int_{a}^{b} f(x) \, dx{}$ converge.**
	* El recíproco no es cierto en integrales impropias (a diferencia de lo que ocurre en la integral definida de Riemann en intervalos cerrados y acotados).

**Criterio de comparación por el cociente (límite)**
- Sean ${}f, g: [a,b) \to \mathbb{R}{}$ funciones no negativas (${}f, g \ge 0{}$) integrables en subintervalos cerrados.
    1. Si ${}\lim_{x \to b^-} \dfrac{f(x)}{g(x)} = L \in (0, +\infty){}$
$$\displaystyle\int_{a}^{b} f(x) \, dx \text{ es convergente} \iff \displaystyle\int_{a}^{b} g(x) \, dx \text{ es convergente}$$
    2. Si ${}\lim_{x \to b^-} \dfrac{f(x)}{g(x)} = 0{}$: 
$$\displaystyle\int_{a}^{b} g(x) \, dx \text{ converge} \implies \displaystyle\int_{a}^{b} f(x) \, dx \text{ converge}$$

**Criterio de la integral para series**
- Sea ${}f: [1, +\infty) \to \mathbb{R}{}$ una función continua, no negativa (${}f(x) \ge 0{}$) y monótona decreciente.
    
- La serie numérica ${}\sum_{n=1}^{\infty} f(n){}$ converge si y solo si la integral impropia ${}\displaystyle\int_{1}^{+\infty} f(x) \, dx{}$ converge: 
$$\sum_{n=1}^{\infty} f(n) < \infty \iff \displaystyle\int_{1}^{+\infty} f(x) \, dx < \infty$$
- Aplicación: Este criterio permite demostrar formalmente el comportamiento de la serie armónica generalizada ${}\sum_{n=1}^{\infty} \dfrac{1}{n^p}{}$:
    * Como ${}f(x) = \dfrac{1}{x^p}{}$ es no negativa y decreciente en ${}[1, +\infty){}$ para ${}p > 0{}$: 
$$\sum_{n=1}^{\infty} \dfrac{1}{n^p} \text{ converge } \iff \displaystyle\int_{1}^{+\infty} \dfrac{1}{x^p} \, dx \text{ converge } \iff p > 1$$

**Longitud de la gráfica de una función**
- Sea ${}f: [a,b] \to \mathbb{R}{}$ derivable con derivada continua en ${}(a,b){}$. La longitud de arco de la gráfica de ${}f{}$ entre ${}x = a{}$ y ${}x = b{}$ se define como: 
$$L = \displaystyle\int_{a}^{b} \sqrt{1 + (f'(x))^2} \, dx$$
- Justificación intuitiva: Integrar la longitud de los vectores tangentes a la gráfica en cada punto. Para una pequeña variación ${}dx{}$, el desplazamiento vectorial es ${}(dx, df) = (1, f'(x)) dx{}$. El módulo de dicho vector velocidad/tangente es ${}\sqrt{1^2 + (f'(x))^2} = \sqrt{1 + (f'(x))^2}{}$.

**Área entre dos gráficas**
- Dadas dos funciones integrables ${}f, g: [a,b] \to \mathbb{R}{}$, la región plana delimitada entre ellas se define como ${}A_{f,g,[a,b]} = \{ (x,y) \mid x \in [a,b], f(x) \le y \le g(x) \text{ o } g(x) \le y \le f(x) \}{}$.

- Teorema: El área de la región ${}A_{f,g}{}$ viene dada por la integral:
$$\text{Área}(A_{f,g}) = \displaystyle\int_{a}^{b} |f(x) - g(x)| \, dx$$

**Volumen de un sólido de revolución**
- Dada una función continua ${}f: [a,b] \to \mathbb{R}{}$, al hacer girar la gráfica de ${}f{}$ alrededor del eje ${}X{}$, se genera un sólido de revolución definido en ${}\mathbb{R}^3{}$ por: 
$$V_f := \{ (x,y,z) \in \mathbb{R}^3 \mid x \in [a,b], y^2 + z^2 \le (f(x))^2 \}$$
- El volumen del sólido de revolución viene dado por la suma de las áreas de las secciones circulares de radio ${}|f(x)|{}$: $$\text{Vol}(V_f) = \displaystyle\int_{a}^{b} \pi (f(x))^2 \, dx$$
---




# Fundamentos de programación

## 1. Compilación, Estructura del Programa y Gestión de Errores

### Clasificación de Errores de Programación
- **Errores de compilación (sintácticos/estáticos)**:
  * Ocurren durante la fase de traducción del código fuente a código objeto.
  * Causa: Violación de las reglas gramaticales del lenguaje (e.g., omisión de `;`, cadenas de texto sin cerrar con `"`, delimitadores incompletos).
  * Instrucción: Corregir todos los errores señalados por el compilador antes de intentar la fase de enlazado.
- **Errores de ejecución (dinámicos/runtime)**:
  * Ocurren durante la ejecución del programa compilado.
  * Causa: Operaciones no válidas en tiempo de ejecución (e.g., división por cero, acceso a posiciones fuera de los límites de un array, apertura fallida de archivos).
  * Instrucción: Validar las condiciones de entrada y el estado de las variables antes de ejecutar operaciones críticas.
- **Errores lógicos**:
  * Ocurren cuando el programa se ejecuta sin fallos térmicos pero produce resultados incorrectos.
  * Causa: Mal diseño del algoritmo o implementación errónea de la lógica del problema.
  * Instrucción: Realizar trazas manuales o pruebas unitarias comparando las salidas esperadas contra las obtenidas.

### Buenas Prácticas de Estilo y Legibilidad
- **Indentación de bloques**: Aplicar sangría consistente (3 o 4 espacios) para cada subbloque delimitado por llaves `{}`.
- **Espaciado sintáctico**:
  * Insertar espacios en blanco antes y después de cada operador binario (`a + b`, `x = y`).
  * Separar las instrucciones complejas en varias líneas para evitar líneas con excesiva densidad horizontal.
- **Estructura de llaves**: Colocar la llave de apertura `{` en la misma línea de la instrucción de control o en la línea siguiente de forma uniforme en todo el proyecto.

---

## 2. Tipos de Datos, Modificadores y Conversiones (Casting)

### Tipos de Datos Fundamentales
- **`int`**: Números enteros. Rango determinado por la arquitectura del sistema (típicamente 32 bits).
- **`float`**: Números reales en precisión simple (aproximadamente 7 dígitos significativos).
- **`double`**: Números reales en doble precisión (aproximadamente 15 dígitos significativos). Mayor rango y precisión que `float`.
- **`long double`**: Números reales en precisión extendida.
- **`char`**: Caracteres individuales almacenados mediante su código ASCII / numérico (1 byte).
- **`bool`**: Valores lógicos booleans (`true` / `false`, internamente 1 / 0).
- **`void`**: Tipo nulo o ausencia de tipo (utilizado para funciones sin retorno o punteros genéricos).

### Modificadores de Tipo
- **`short` / `long` / `long long`**: Alteran la capacidad de almacenamiento de los tipos enteros.
- **`signed` / `unsigned`**:
  * `signed`: Permite representar valores positivos y negativos (opción por defecto).
  * `unsigned`: Utiliza la totalidad de los bits para representar valores exclusivamente no negativos ($[0, 2^n - 1]$).

### Conversiones de Tipo (Promoción y Cast)
- **Conversión implícita (automática)**:
  * **Promoción segura**: Cuando operan dos tipos distintos, el tipo de menor rango se promociona automáticamente al tipo de mayor rango (`short int` $\to$ `int` $\to$ `long long int` $\to$ `float` $\to$ `double` $\to$ `long double`).
  
  * **Conversión no segura (truncamiento)**: Asignación de un tipo de mayor precisión/rango a uno de menor precisión (e.g., de `double` a `int` pierde la parte decimal; de `int` a `char` puede causar desbordamiento).
  
- **Conversión explícita (Casting)**:
  * **Sintaxis C++ recomendada**: `static_cast<tipo_destino>(expresion)`.
  * **Sintaxis funcional/estilo C**: `tipo(expresion)` o `(tipo)expresion`.
  * **Instrucción de uso**: Emplear siempre `static_cast` para forzar conversiones explícitas de forma segura y rastreable en tiempo de compilación.

---

## 3. Expresiones, Operadores y Precedencia

### Clasificación de Operadores
- **Aritméticos**: `+` (suma), `-` (resta / cambio de signo), `*` (multiplicación), `/` (división real o entera según operandos), `%` (módulo / resto entero).

- **Relacionales**: `==` (igualdad), `!=` (desigualdad), `<` (menor), `<=` (menor o igual), `>` (mayor), `>=` (mayor o igual).

- **Lógicos**: `!` (NOT unario), `&&` (AND binario), `||` (OR binario).

- **Incremento / Decremento**:
  * **Prefijo (`++x`, `--x`)**: Incrementa/decrementa la variable antes de evaluar la expresión.
  * **Posfijo (`x++`, `x--`)**: Evalúa la expresión con el valor actual de la variable e incrementa/decrementa posteriormente.

### Reglas de Precedencia y Asociatividad
1. **Prioridad 1 (Máxima, asociatividad izquierda a derecha)**: Operador de acceso `::`, llamadas a función `()`, subíndices `[]`, acceso a miembros `.`.
2. **Prioridad 2 (Unarios, asociatividad derecha a izquierda)**: `++` (posfijo/prefijo), `--` (posfijo/prefijo), `!` (NOT), `-` (unario), `static_cast`, `sizeof`.
3. **Prioridad 3 (Multiplicativos, asociatividad izquierda a derecha)**: `*`, `/`, `%`.
4. **Prioridad 4 (Aditivos, asociatividad izquierda a derecha)**: `+`, `-`.
5. **Prioridad 5 (Relacionales, asociatividad izquierda a derecha)**: `<`, `<=`, `>`, `>=`.
6. **Prioridad 6 (Igualdad, asociatividad izquierda a derecha)**: `==`, `!=`.
7. **Prioridad 7 (AND Lógico, asociatividad izquierda a derecha)**: `&&`.
8. **Prioridad 8 (OR Lógico, asociatividad izquierda a derecha)**: `||`.
9. **Prioridad 9 (Asignación, asociatividad derecha a izquierda)**: `=`, `+=`, `-=`, `*=`, `/=`, `%=`.

---

## 4. Identificadores, Variables y Constantes

### Reglas de Nombrado de Identificadores
- **Sintaxis obligatoria**: Debe comenzar obligatoriamente por una letra (`a-z`, `A-Z`) o un guion bajo `_`.
- **Símbolos prohibidos**: No incluir espacios, caracteres especiales, signos de puntuación, ni caracteres fuera del conjunto ASCII básico (evitar `ñ`, `Ç`, vocales acentuadas).
- **Sensibilidad a mayúsculas**: El lenguaje distingue strictly entre mayúsculas y minúsculas (*case-sensitive*).
- **Palabras reservadas**: No emplear keywords del lenguaje (e.g., `asm`, `auto`, `bool`, `break`, `case`, `catch`, `char`, `class`, `const`, `continue`, `default`, `do`, `double`, `else`, `enum`, `explicit`, `extern`, `false`, `float`, `for`, `if`, `inline`, `int`, `long`, `namespace`, `new`, `operator`, `private`, `protected`, `public`, `return`, `short`, `signed`, `sizeof`, `static`, `struct`, `switch`, `template`, `this`, `throw`, `true`, `try`, `typedef`, `unsigned`, `using`, `virtual`, `void`, `while`).

### Reglas de Declaración y Ámbito
- **Declaración previa**: Toda variable debe ser declarada especificando su tipo antes de ser utilizada.
- **Declaración múltiple**: Variables del mismo tipo pueden declararse en la misma instrucción separadas por comas.
- **Ámbito local (Scope)**: Las variables declaradas dentro de un bloque `{}` son locales a dicho bloque y destruidas al finalizar el mismo.
- **Inicialización**: Tarea imperativa antes de la primera lectura de la variable para evitar comportamiento indeterminado por basura en memoria.

### Modificador de Acceso `const`
- **Definición**: Declara un identificador como constante inmodificable tras su inicialización.
- **Regla estricta**: Debe inicializarse en el mismo momento de su declaración. No puede figurar a la izquierda de un operador de asignación `=`.

---

## 5. Entrada y Salida en Consola (`iostream`, `iomanip`)

### Flujos Estándar
- **`std::cin`**: Flujo de entrada estándar (teclado).
- **`std::cout`**: Flujo de salida estándar (pantalla).
- **`std::cerr`**: Flujo de salida estándar no amortiguado para errores.
- **`std::clog`**: Flujo de salida estándar amortiguado para registros de auditoría.

### Manipuladores de Formato (`<iostream>` y `<iomanip>`)
- **`std::endl`**: Inserta un salto de línea e invalida/vuelca (*flush*) el buffer de salida.
- **`std::boolalpha` / `std::noboolalpha`**: Muestra valores booleanos como texto (`true`/`false`) o enteros (`1`/`0`).
- **`std::fixed`**: Muestra números reales en formato de punto fijo.
- **`std::scientific`**: Muestra números reales en notación científica.
- **`std::showpoint`**: Fuerza la impresión de la coma/punto decimal y ceros a la derecha.
- **`std::setw(n)`**: Establece el ancho de campo de la **siguiente** operación de salida a $n$ caracteres. *(Atención: Afecta únicamente a la siguiente variable/dato impreso)*.
- **`std::setprecision(p)`**: Establece la precisión decimal a $p$ dígitos (total de dígitos, o decimales fijados si se combina con `fixed`). Afecta a todas las salidas posteriores.
- **`std::left` / `std::right`**: Alinea la salida a la izquierda o derecha dentro del ancho fijado por `setw()`.

### Gestión del Buffer de Entrada
- **Comportamiento del extractor `>>`**:
  * Salta automáticamente los caracteres de espacio en blanco iniciales (espacios, tabuladores, saltos de línea).
  * Detiene la lectura al encontrar el primer espacio en blanco posterior, dejándolo pendiente en el buffer.
- **Conflicto `>>` seguido de `getline()`**:
  * Si se lee un dato con `>>` y a continuación se invoca `getline()`, el carácter de salto de línea `\n` pendiente provocará que `getline()` lea una cadena vacía.
  * **Solución imperativa**: Ejecutar `cin.ignore()` o `cin.ignore(80, '\n')` inmediatamente antes de la llamada a `getline()` para descartar el salto de línea residual.
  * **Instrucción `cin.get()`**: Lee y remueve un único carácter individual del buffer (útil para consumir el `\n` pendiente o espacios fijados).

---

## 6. Selección Múltiple (`switch`) y Tipos Enumerados (`enum`)

### Estructura y Reglas del `switch`
- **Sintaxis**:
  ```cpp
  switch (expresion_selector) {
      case constante_1:
          // Instrucciones
          break;
      case constante_2:
          // Instrucciones
          break;
      default:
          // Instrucciones por defecto
  }
  ```
- **Requisitos del selector**: La `expresion_selector` debe evaluar obligatoriamente a un tipo discreto/ordinal (`int`, `char`, `bool`, `enum`). **Prohibido evaluar `float`, `double` o `std::string`**.
- **Valores de etiqueta (`case`)**: Deben ser expresiones constantes evaluables en tiempo de compilación del mismo tipo que el selector.
- **Mecanismo de *Fall-Through***:
  * Si se omite la sentencia `break;` al final de un bloque `case`, la ejecución continúa ininterrumpidamente hacia las instrucciones del siguiente `case`.
  * **Uso técnico**: Agrupar múltiples casos que comparten el mismo código operativo (e.g., `case 'a': case 'A': ... break;`).
- **Cláusula `default`**: Opcional. Se ejecuta cuando el valor del selector no coincide con ninguna etiqueta `case`.

### Tipos Enumerados (`enum` y `enum class`)
- **Sintaxis de definición**:
  ```cpp
  enum tDiaSemana { lunes, martes, miercoles, jueves, viernes, sabado, domingo };
  ```
- **Semántica interna**:
  * Asigna internamente valores enteros consecutivos empezando desde `0` (`lunes = 0`, `martes = 1`, etc.), salvo asignación explícita.
  * Admite operadores relacionales basados en su posición ordinal en la definición (`lunes < martes`).
- **Buenas prácticas**:
  * Emplear prefijos descriptivos en el nombre del tipo (e.g., `tDiaSemana`, `tMes`).
  * Utilizar la instrucción `switch` para la gestión de valores enumerados en lugar de secuencias dilatadas de `if-else`.

---

## 7. Estructuras de Repetición y Control de Flujo

### Tipos de Bucles y Criterios de Selección
- **`for` (Bucle por contador / iteraciones conocidas)**:
  * Sintaxis: `for (inicializacion; condicion; incremento) { ... }`
  * Uso: Recomendado cuando se conoce a priori el número exacto de iteraciones a realizar.
- **`while` (Bucle pre-prueba / iteraciones indeterminadas)**:
  * Sintaxis: `while (condicion) { ... }`
  * Uso: Recomendado cuando el número de repeticiones depende de una condición evaluada antes de entrar al cuerpo (posible ejecución de 0 veces).
- **`do-while` (Bucle pos-prueba)**:
  * Sintaxis: `do { ... } while (condicion);`
  * Uso: Garantiza la ejecución del cuerpo del bucle **al menos una vez**. Recomendado para validación de entrada de datos.

### Sentencias de Control de Flujo Interno
- **`break`**: Interrumpe y finaliza inmediatamente la ejecución del bucle o `switch` adyacente, transfiriendo el control a la instrucción posterior.
- **`continue`**: Omite las instrucciones restantes de la iteración actual y salta directamente a la evaluación de la condición (o paso de incremento en `for`).
- NUNCA se deben emplear, salvo en el caso de un `switch`

---

## 8. Subprogramas, Funciones y Paso de Parámetros

### Estructura de Declaración y Definición
- **Prototipo (Declaración)**:
  * Especifica la firma de la función antes de su uso: `tipo_retorno nombre_funcion(lista_parametros);`.
  * Permite organizar el código de manera modular y resolver dependencias cruzadas.
- **Definición**:
  * Implementación del bloque de código funcional correspondiente al prototipo.

### Modos de Paso de Parámetros
- **Paso por Valor**:
  * Firma: `void funcion(int x)`
  * Mecanismo: Crea una copia local del argumento en el marco de pila de la función. Las modificaciones internas no afectan a la variable original.
- **Paso por Referencia (`&`)**:
  * Firma: `void funcion(int &x)`
  * Mecanismo: Transmite la dirección/identidad de la variable original. Permite modificar el argumento pasado en la llamada o devolver múltiples valores.
- **Paso por Referencia Constante (`const &`)**:
  * Firma: `void funcion(const std::string &cad)`
  * Mecanismo: Pasa la referencia en memoria evitando el coste computacional de copiar estructuras de datos voluminosas, mientras que el modificador `const` impide cualquier alteración del dato original.
  * **Regla de oro**: Utilizar referencias constantes para la transmisión de estructuras (`struct`), cadenas (`std::string`) y contenedores cuando no deban ser modificados.

### Reglas Especiales y Características Avanzadas
- **Paso de Arrays a Funciones**:
  * Los arrays se pasan **implícitamente por referencia** (se transmite el puntero a la primera posición). No se utiliza el operador `&` en la declaración del parámetro.
  * Si no debe modificarse el contenido del array, declararlo con el modificador `const`: `void funcion(const int array[], int tam)`.
- **Parámetros por Defecto**:
  * Permiten omitir argumentos en la llamada a la función.
  * **Regla estricta**: Deben definirse de derecha a izquierda en la lista de parámetros de la declaración/prototipo.
- **Sobrecarga de Funciones**:
  * Definición de múltiples funciones con el mismo nombre pero distintas firmas (diferente cantidad o tipo de parámetros). El compilador resuelve la llamada según los argumentos suministrados.
- **Funciones `inline`**:
  * Sugiere al compilador sustituir la llamada a la función por el cuerpo de la misma para eliminar la sobrecarga (*overhead*) del marco de llamada en la pila.

---

## 9. Arrays y Tratamiento de Secuencias

### Arrays Unidimensionales y Bidimensionales (Matrices)
- **Sintaxis de declaración**:
  * Unidimensional: `tipo_dato nombre_array[TAM_MAX];`
  * Bidimensional: `tipo_dato matriz[FILAS][COLUMNAS];`
- **Acceso a elementos**: Mediante índice con base `0` (`array[0]` hasta `array[TAM_MAX - 1]`).
- **Ausencia de control de límites**: El operador `[]` no verifica si el índice está dentro del rango válido. El acceso fuera de límites provoca corrupción de memoria o errores de ejecución.

### Algoritmos Estándar sobre Secuencias
- **Secuencia explícita**: Datos procedentes de un dispositivo externo o flujo (e.g., teclado, archivo de texto).
- **Secuencia calculada**: Datos generados mediante una fórmula o relación de recurrencia.
- **Tratamiento de secuencias**:
  * **Recorrido**: Procesamiento sistemático de todos los elementos desde el inicio hasta el final.
  * **Búsqueda**: Iteración que se interrumpe inmediatamente al encontrar el elemento buscado o alcanzar el fin de la secuencia.
  * **Condición de Búsqueda**: Si no se conoce a priori el número de elementos, **no** utilizar bucles `for`; emplear bucles `while` o `do-while` controlados por banderas booleanas o centinelas.

---

## 10. Biblioteca Estándar de Cadenas (`std::string`)

### Funciones y Métodos Principales (`<string>`)
- **`length()` / `size()`**: Devuelve el número de caracteres actuales de la cadena.
- **`empty()`**: Devuelve `true` si la cadena tiene longitud `0`.
- **`operator[]` vs `at(i)`**:
  * `cadena[i]`: Acceso rápido sin comprobación de rango.
  * `cadena.at(i)`: Acceso seguro que lanza una excepción si el índice $i$ está fuera de rango.
- **`substr(pos, count)`**: Extrae y devuelve una subcadena que comienza en `pos` y contiene `count` caracteres.
- **`find(subcadena)`**: Devuelve la posición de la primera ocurrencia de `subcadena`. Si no la encuentra, devuelve la constante `std::string::npos`.
- **`insert(pos, str)`**: Inserta la cadena `str` a partir de la posición `pos`.
- **`erase(pos, count)`**: Elimina `count` caracteres comenzando en la posición `pos`.
- **`c_str()`**: Devuelve un puntero constante a un array de caracteres terminado en nulo (compatibilidad con C-strings).

### Conversiones Numéricas y Cadenas
- **Número a `string`**: `std::to_string(valor)`
- **`string` a Número**:
  * `std::stoi(str)` $\to$ `int`
  * `std::stoll(str)` $\to$ `long long`
  * `std::stof(str)` $\to$ `float`
  * `std::stod(str)` $\to$ `double`

---

## 11. Entrada y Salida con Archivos de Texto (`fstream`)

### Tipos de Flujo de Archivos (`<fstream>`)
- **`std::ifstream`**: Flujo especializado para lectura de archivos de entrada.
- **`std::ofstream`**: Flujo especializado para escritura de archivos de salida.
- **`std::fstream`**: Flujo bidireccional de entrada y salida.

### Protocolo de Operación con Archivos
1. **Declaración del flujo**: `std::ifstream archivo;`
2. **Apertura del archivo**: `archivo.open("nombre_archivo.txt");`
3. **Verificación imperativa de apertura**:
   ```cpp
   if (archivo.is_open()) {
       // Operaciones de lectura/escritura
   } else {
       // Gestión del error de apertura
   }
   ```
4. **Verificación de estado**:
   * `archivo.fail()`: Devuelve `true` si ha ocurrido un error de formato o lectura.
   * `archivo.eof()`: Devuelve `true` si se ha alcanzado el fin del archivo.
5. **Cierre obligatorio**: `archivo.close();`

### Lectura Intercalada de Archivos
- **Regla estricta de mezcla `>>` y `getline()`**:
  * Tras leer campos numéricos o formateados con el operador `>>`, el salto de línea final permanece en el buffer del archivo.
  * **Solución**: Invocar `archivo.get()` o `archivo.ignore()` antes de llamar a `getline(archivo, cadena)`.
- **Estructura de bucle de lectura hasta fin de archivo**:
  ```cpp
  while (getline(archivo, registro)) {
      // Procesar registro
  }
  ```

---

## 12. Estructuras (`struct`), Listas y Abstracción Procedimental

### Definición y Acceso a Miembros de `struct`
- **Sintaxis de definición**:
  ```cpp
  struct tPersona {
      std::string nombre;
      int edad = 0; // Valor por defecto en C++11
      double nota;
  };
  ```
- **Acceso a miembros**: Mediante el operador punto `.`: `persona.edad = 20;`.
- **Transmisión en funciones**:
  * Por valor: Para estructuras pequeñas cuando no se deban modificar.
  * Por referencia constante (`const tPersona &`): Obligatorio para estructuras complejas/grandes para evitar el coste de copia en memoria.

### Orden de Declaración (Dependencias Ascendentes)
- **Regla del compilador C++**: Los datos y estructuras deben declararse de abajo hacia arriba en función de sus dependencias de tipo. Para usar un `struct A` como miembro de un `struct B`, el `struct A` debe estar declarado con anterioridad en el archivo.

### Patrón de Estructura de Lista Contigua
- **Definición**: Combinación de un array estático de capacidad máxima fija y un entero que actúa como contador de posiciones realmente ocupadas.
- **Sintaxis**:
  ```cpp
  const int MAX_ELEMENTOS = 100;

  struct tLista {
      tElemento elementos[MAX_ELEMENTOS];
      int contador = 0;
  };
  ```
- **Reglas de manipulación**:
  * **Inserción**: Verificar siempre que `contador < MAX_ELEMENTOS` antes de insertar. Asignar en `elementos[contador]` e incrementar `contador++`.
  * **Lectura desde archivo**: No leer directamente sobre la estructura compleja dentro del array; leer en una variable auxiliar estática de tipo elemento y asignarla al final del array.

### Sobrecarga de Operadores en Estructuras
- **Finalidad**: Permitir la comparación directa entre variables de tipos `struct` definidos por el usuario.
- **Sintaxis de firma**:
  * `bool operator==(const tTipo &a, const tTipo &b);`
  * `bool operator<(const tTipo &a, const tTipo &b);`
---




# Álgebra lineal
---

## 1. Números complejos
---
**Suma y resta**
‌	-${}(a+bi)+(c+di)=(a+c)+(b+di){}$ 
- Propiedades
	* Asociativa
	* ${}\exists{}$ elemento neutro 
	* Conmutativa
	* ${}\exists{}$ elemento opuesto: -z

**Producto**
- ${}(a+bi)(c+di)=ac*bdi^{2}+adi+bci=ac-bd+(ad+bc)i{}$
- Propiedades
	* Asociativa
	* Tiene neutro: 1
	* Conmutativa
	* Tiene inverso (salvo 0)
	* Es distributivo respecto a la suma

**División**
$$
\dfrac{z_{1}}{z_{2}}=\dfrac{z_{1}\overline{z_{2}}}{z_{2}\overline{z_{2}}}=\dfrac{a+bi}{c+di}=\dfrac{(a+bi)(c-di)}{(c+di)(c-di)}
$$

**Inverso**
$$
Si \ z=a+bi\neq 0  \Leftrightarrow (a+b)^{-1}=\dfrac{1}{(a+bi)}=\dfrac{a+bi}{a^{2}+b^{2}}
$$

**Conjugado**
‌	${}\overline{z}=\overline{a+bi}=a-bi{}$
- Propiedades
‌	‌	${}\overline{z}=z\Leftrightarrow \mathrm{Im}(z)=0\Leftrightarrow z\in \mathbb{R}{}$
‌		${}\overline{z_{1}+z_{2}}=\overline{z_{1}}+\overline{z_{2}}{}$
‌		${}\overline{-z}=-\overline{z}{}$

**Módulo y argumento**
- Módulo: distancia de z a 0 ${}\to \left| z \right|=\left| a+bi \right|=\sqrt{ a^²+b^² }{}$
- Argumento: ${}Arg(z)=\theta{}$ es el ángulo que forma la semirrecta que une 0 con z con la semirrecta y=0
$$
‌	  \begin{cases} 
\theta=Arg(a+bi)=\arctan\left( \dfrac{b}{a} \right)& \text{Primer cuadrante}\\
\theta=Arg(a+bi)=\arctan \left( \dfrac{b}{a} \right)& \text{Segundo y tercer cuadrante}\\
\theta=Arg(a+bi)=\arctan\left( \dfrac{b}{a} \right)&\text{Cuarto cuadrante}

\end{cases}
  $$

**Representación de números complejos**
- ${}\sqrt{ -1 }=i{}$
- Forma binómica: z=a+bi
	* a es la parte real de z = Re(z)
	* b es la parte imaginaria de z = Im(z)
- A partir de su módulo ${}(\rho){}$ y su argumento ${}(\theta){}$ 
	* Forma trigonométrica: ${}z=\rho(\cos \theta+isen\theta){}$
	* Forma polar: ${}z=\rho_{\theta}{}$
	* Forma exponencial: ${}z=\rho e^{i\theta}{}$
- Si conocemos su módulo y su argumento, cómo obtener la forma binómica
$$
\begin{cases}
\cos(\theta)=\dfrac{a}{\rho} &a=\rho \cos \theta=\mathrm{Re}(z) \\
\sin(\theta)=\dfrac{b}{\rho} &b=\rho \sin \theta=\mathrm{Im}(z)
\end{cases}
$$
- Multiplicación en forma trigonométrica
$$
\begin{array}{}
Si \ z=\rho(\cos \theta+\sin i\theta),z'=\rho'(\cos \theta'+\sin i\theta')\Rightarrow \\
z*z'=\rho(\cos \theta+\sin i\theta)*\rho'(\cos \theta'+\sin i\theta')= \\
\rho \rho'[\cos(\theta+ \theta')+\sin(\theta+\theta')i] \\ \\

\to \left| z*z' \right|=\left| z \right|\left| z' \right| \\
\to Arg(z'z)=Arg(z)+Arg(z')


\end{array}
$$
- Multiplicación en forma polar 
$$
\rho_{\theta}\rho'_{\theta'}=(\rho \rho')_{\theta+\theta'}

$$
- Multiplicación en forma exponencial
$$
\rho e^{i\theta}\rho'e^{i\theta'}=(\rho \rho')e^{i(\theta+\theta')}

$$
- División: se dividen los módulos y se restan los argumentos

**Propiedades del conjugado y del módulo**
$$
\begin{gather}
\left| z_{1}*z_{2} \right|=\left| z_{1} \right|*\left| z_{2} \right|\\
\left|z^{-1}  \right|=\left| z \right|^{-1}\\
\mathrm{Re}(z)=\dfrac{z+\overline{z}}{2}\\
\mathrm{Im}(z)=\dfrac{z-\overline{z}}{2i}\\
\left| z^{2} \right|=z*\overline{z}\\
\left| z_{1}*z_{2} \right|=\left| z_{1} \right|*\left| z_{2} \right|\\
Si \ z_{2} \neq 0,\left| \dfrac{z_{1}}{z_{2}} \right|=\dfrac{\left| z_{1} \right|}{\left| z_{2} \right|}
\end{gather}
$$

**Ángulos que conviene conocer**

$$
\begin{array}{l}
\to \dfrac{\pi}{6}:\sin=\dfrac{1}{2}, \cos=\dfrac{\sqrt{ 3 }}{2}\Rightarrow 1_{\dfrac{\pi}{6}}=\dfrac{\sqrt{ 3 }}{2}+\dfrac{1}{2}i  & 30º\\
\to \dfrac{\pi}{4}:\sin=\dfrac{\sqrt{ 2 }}{2}, \cos=\dfrac{\sqrt{ 2 }}{2} \Rightarrow 1_{\dfrac{\pi}{4}}=\dfrac{\sqrt{ 2 }}{2}+\dfrac{\sqrt{ 2 }}{2}i  & 45º\\ 
\to \dfrac{\pi}{3}: \sin=\dfrac{\sqrt{ 3 }}{2}, \cos= \dfrac{1}{2} \Rightarrow 1_{\dfrac{\pi}{3}}=\dfrac{1}{2}
- \dfrac{\sqrt{ 3 }}{2}i & 
60º
\end{array}
$$

**Polinomios**
- Al igua que en ${}\mathbb{R}{}$ dado un polinomio ${}P(z){}$ con coeficioentes complejos y ${}\alpha \in \mathbb{C}{}$, tenemos que:
	* Un polinomio en ${}\mathbb{R}{}$ es una expresión
‌	‌		${}a_{n}x^{n}+a_{n-1}x^{n-1}+\dots+a_{1}x+a_{o}\text{ con }a;\in \mathbb{R}\forall\{0\leq i\leq n\}{}$
- Teorem=a fundamental del álgebra: un polinomio de grado ${}n\geq 1{}$ con coeficientes en ${}\mathbb{C}{}$ tiene exáctamente n raíces (contando multiplicidad)

**Exponentes - Fórmula de De Moivre**
- Se eleva el módulo y se multiplica el argumento:‌	‌	‌	‌$$	  \begin{gather}
‌	‌	‌	\text{Sea } z=\rho(cos\theta+isen\theta )\\
‌	‌	‌	z^{n}=\rho^{n}(\cos (n\theta)+ i sen(n\theta))
‌	‌	‌	\end{gather}
‌	$$
**Raíces de números complejos**
- Dado ${}z \in \mathbb{C}{}$ decimos que ${}w \in \mathbb{C}{}$ es una raíz n-ésima de z
	* Todo número complejo ${}z=\rho(\cos \theta+\sin\theta){}$ distinto de 0 tiene exáctamente n raíces n-esimas, dadas por: 
$$
\begin{gather}
z=\rho(\cos \theta+i\sin \theta)=w^{n} \\
|w|=\sqrt[n]{\rho}\\
arg(w)=\dfrac{\theta+2k\pi}{n}\to k\in [0,n-1],k\in \mathbb{N}
\end{gather}
  $$
---

## 2. Matrices
---
**Definición**
- Una matriz real es un conjunto de números realies ordenados de cierta manera: Se llama matrix real de orden m${}*{}$n (m filas y n columnas) al conjunto de mn números reales dispuestos en filas y columnas.
- Se representan por ${}A, (a_{ij}), (a_{ij})_{m*n}{}$
- A los ${}a_{ij}{}$ los llamo coeficientes
- Dos matrices A, B son iguales si tienen el mismo orden y los mismos coeficientes

**Algunas matrices con nombre**
- Una matriz de orden ${}m*1{}$; matriz columna
- Una matriz de orden ${}1*n{}$; matriz fila
- Si ${}m=n{}$; matriz cuadrada
- Si en una matriz cuadrada todos los elementos fuera de la diagonal principal son 0 ${}(a_{ij}=0 \ \forall i \neq j){}$, se llama matriz diagonal
- ${}I_{n}{}$ denota la matriz diagonal ${}n*n{}$ en la que todos los elementos de la diagonal son 1. Se llama matriz unidad

- Si en una matriz cuadrada todos los elementos por encima o por debajo de la diagonal son 0, decimos que es triangular. 
	* Triángular superior si ${}a_{ij}=0 \forall i>j{}$
	* Triángular inferior si ${}a_{ij}=0 \forall i<j{}$

- Una matriz es escalonada si cumple:
	1. Todas las filas nulas están en la parte inferior
	2. El primer elemento no nulo de cada fila (contando desde abajo) está a la derecha del primer elemento no nulo de su fila superior.
	* Al primer elemento no nulo de cada fila lo llamamos elemento pivote 

- Una matriz escalonada se llama reducida se llama reducida si todos los pivotes son 1
- El conjunto de todas las matrices reales de orden ${}m*n{}$ se denota ${}m_{m*n}(\mathbb{R}){}$ 

**Suma**
- Sea ${}A,B \in M_{m*n}(\mathbb{R}){}$, su suma es la suma de los coeficientes en su misma posición
- No se pueden sumar matrices de distinto orden
- Propiedades, dadas A, B y C
	* Asociativa
	* Existe elemento neutro: ${}(0)_{m_{n}}{}$
	* Existe elemento opuesto: ${}-(a_{ij})=(-a_{ij}){}$
	* Conmutativa

**Multiplicación por un escalar**
- ${}\lambda(a_{ij})=(\lambda a_{ij}){}$
- Propiedades:
	* ${}(\lambda \mu)A=\lambda A+\mu A{}$
	* ${}\lambda (A+B)=\lambda A+\lambda B{}$
	* Asociativa
	* ${}1*A=A{}$

**Multiplicación de matrices**
- Sea ${}A \in M_{m*k}(\mathbb{R}),B \in M_{m*k}(\mathbb{R}){}$
- Si ${}A=(a_{ij})_{m*k}\text{ y } B=(b_{ij})_{m*k}{}$
- ${}A*B=(c_{ij})_{m*n}=c_{ij}=a_{i1}b_{1j}+a_{i_{2}}b_{2j}+\dots+a_{ik}b_{kj}{}$
- Propiedades: 
	* Asociativa
	* Distributiva
	* NO es conmutativa
	* ${}\exists{}$ elemento neutro: ${}I_{n}{}$
	* ${}\lambda (A*B)=(\lambda A)B{}$

**Traspuesta de una matriz**
- Notación: ${}(a_{ij})^{t}=A^{t}=(a_{ij})_{m*n}^{t}=(a_{ji})_{n*m}{}$
- Propiedades:
	  * ${}(A^{t})^{t}=A{}$
	  * ${}(A+B)^{t}=A^{t}+B^{t}{}$
	  * ${}(\lambda A)^{t}=\lambda A^{t}{}$
	  * ${}(A*B)^{t}=B^{t}*A^{t}{}$
	  * Si ${}A=A^{t}{}$ decimos que A es simétrica: ${}a_{ij}=a_{ji}\forall ij{}$

**Inversa de una matriz**-1
- ${}A^{-1}{}$ es la inversa de A si ${}A*A^{-1}=I=A^{-1}*A{}$
- En particular, A y su inversa son cuadradas
- Propiedades
	* Si A tiene inversa, esta es única
	* ${}A^{-1}{}$ tiene inversa: A
	* Si A, B tiene inversa, ${}(A,B)^{-1}=B^{-1}A^{-1}{}$
	* ${}(AB)^{-1}(AB)=I{}$
	* Si A tiene inversa, ${}(A^{t})^{-1}=(A^{-1})^{t}{}$

**Álgebra de matrices**
- Tener en cuenta la no-conmutatividad
- ${}nº\ parámetros=nº \ incógnitas-nº \ ecuaciones{}$

**Determinantes**
- Se llama menor complementario del elemento ${}a_{ij}{}$ al determinante de orden ${}n-1{}$ que se obtiene suprimiendo la fila ${}i{}$ y la columna ${}j{}$. El menor complementario de ${}a_{ij}{}$ se denota ${}M_{ij}{}$
- Se llama adjunto del elemento ${}a_{ij}{}$ al menor complementario de ${}a_{ij}{}$ multiplicado por ${}(-1)^{i+j}{}$. Se denota ${}A_{ij}{}$
- Dada una matriz de orden ${}n{}$, el determinante de ${}A{}$ es la suma de los elementos de una fila o columna cualquiera por sus adjuntos:
$$
\begin{cases}
\text{Por la fila }i: & |A|\sum_{k=1}^{n}(-1)^{i+k}a_{ik}M_{ik}=\sum_{k=1}^{n}a_{ik}A_{ik} \\[2ex]
\text{Columna }j: &  |A|\sum_{k=1}^{n}(-1)^{k+j}a_{kj}M_{kj}=\sum_{k=1}^{n}a_{kj}A_{kj}
\end{cases}
$$
- Propiedades:
	1) ${}|A|=|A^{t}|{}$
	2) Si se intercambian entre sí dos filas o colimnas el determinante camnbia de signo
	3) Si la matriz tiene una fila o columna de ceros${}\implies \det(A)=0{}$
	4) Si la matriz tiene dos filas o columnas iguales o proporcionales${}\implies \det(A)=0{}$
	5) Si se multiplica una sola fila o columna por un escalar ${}t\implies \left| tA \right|=t\left| A \right|{}$
	6) Si los elementos de la columna ${}j{}$ de ${}A{}$ se descomponen como una suma ${}a_{kj}=a_{kj}+c_{kj}\forall k\in\{1,2,\dots,n\}\implies \left| A \right|=\left| B \right|+\left| C \right|{}$, donde ${}B{}$ y ${}C{}$ son iguales a ${}A{}$ excepto en la columna ${}j{}$. Sucede de forma análoga en la fila ${}i{}$
	7) Si a una fila o columna se le suma un múltiplo de cualquier otra fila o columna, el determinante no varía 
	8) Si ${}A{}$ es una matriz triángular${}\implies \left| A \right|=\prod_{i=1}^{n}a_{ii}{}$
	9) ${}\left| AB \right|=\left| A \right|*\left| B \right|{}$
- Las operaciones que podemos realizar sin alterar el determinante se llaman operaciones fundamentales

**Aplicaciones de los determinantes**
- Cálculo de la inversa:
$$
\begin{cases}
Adj(A)  \implies \text{Matriz que resulta de sustituir cada elemento de la matriz por su adjunto} \\[2ex]
A*(Adj(A))^{t}=(Adj(A))^{t}*A=\left| A \right|*I\\[2ex]
AB=BA=I\implies \left| AB \right|=\left| BA \right|=\left| I \right|=1\implies \left| A \right|\neq 0 \\[2ex]
A* \dfrac{(Adj(A))^{t}}{\left| A \right|}=\dfrac{(Adj(A))^{t}}{\left| A \right|}*A=I^{1}
\\[2ex] A^{-1}=\dfrac{(Adj(A))^{t}}{\left| A \right|}\implies \text{Se demuestra con la definición de la inversa} 
\end{cases}
$$
- Cálculo del rango: Si en una matriz ${}A{}$ se toman ${}k{}$ filas y ${}k{}$ columnas, los elementos de la intersección forman una submatriz cuyo determinante se llama menor de orden ${}k{}$. El menor formado por las ${}k{}$ primeras filas y las ${}k{}$ primeras columnas de ${}A{}$ se llama menor principal de orden ${}k{}$.
	* ${}rg(A)=k\Leftrightarrow \exists {}$ un menor de orden ${}k \ : \ k \neq 0{}$  y todos los menores superiores son nulos

**Estudiar sistemas**
- El sistema de ${}AX=B{}$ de ${}m{}$ ecuaciones con ${}n{}$ incógnitas es:
	* Compatible ${}\Leftrightarrow rg(A)=rg(A:B){}$
		+ Compatible determinado ${}\Leftrightarrow rg(A)=rg(A:B)=n{}$
		+ Compatible indeterminado ${}\Leftrightarrow rg(A)=rg(A:B)<n{}$
	* Incompatible ${}\Leftrightarrow rg(A)<rg(A:B){}$

**Resolución de sistemas de ecuaciones lineales**
- Método de Gauss
	* Se toma la matriz ampliada
	* Hacemos operaciones elementales por filas
	* Haciendo esto obtenemos un sistema equivalente
	* El objetivo es obtener una matriz escalonada

- Dada una matriz, hay una única matriz escalonada reducida equivalente por filas. Se llama forma de Hermite de la matriz
- Dos matrices son equivalentes por filas si y solo si tienen la misma forma de Hermite
- Método de Cramer
	* Si ${}Ax=B{}$ es tipo Cramer
	* ${}x_{i}=\dfrac{\left| A_{i} \right|}{\left| A \right|} \to A_{i}{}$ es la matriz que se obtiene de sustituir las columnas i por los términos independientes b.  
	* Nota: si hay un parámetro, usar Cramer en lugar de Gauss
	* Se puede operar con sistemas que no son tipo Cramer como si lo fuesen:
		1. Determinar el rango de A
		2. Tomar como matriz del sistema la que me de el rango máximo (las que sobran se eliminan por redundantes) y las variables que no participan en el rango se despejan como términos independientes (es decir, se sustituyen en la columna i)

**Sistemas homogéneos**
- Un sistema lineal es homogéneo si todos los términos independientes son 0
	* Una solución siempre es 0
	* Si es CD ${}\to x_{i}=0\forall i{}$
---

## 3. Espacios vectoriales
---
**Definición**
- Se llama espacio vectorial (e.v.) sobre ${}\mathbb{R}{}$ a un conjunto ${}E{}$ no vacío con dos operaciones:
- Suma ${}+:E\times E \to E{}$ que cumple las siguientes propiedades:
	1. Asociativa
	2. Conmutativa
	3. Existe elemento neutro
	4. Existe elemento opuesto
- Producto externo ${}*:\mathbb{R}\times E\to E|{}$
	1. ${}\lambda*(x+y)=\lambda*x+\lambda*y{}$
	2. ${}(\lambda+\mu)*x=\lambda*x+\mu*x{}$
	3. ${}\lambda*(\mu*x)=(\lambda*\mu)*x{}$
	4. ${}1*x=x{}$

**Sistema generador**
- Un conjunto de vectores ${}\{x_{1},\dots,x_{n}\}\subset E{}$ es un sistema generador si todos los vetores de ${}E{}$ se pueden obtener como combinación lineal de ${}\{x_{1},\dots,x_{n}\}\subset E\to{}$ Es sistema generador si ${}\forall w\in E\ \exists \ \alpha_{1},\dots,\alpha_{n}\in \mathbb{R}|\alpha_{1}x_{1}+\dots+\alpha_{n}x_{n}=w{}$
- Propiedades: ${}\forall x,y\in E,\forall\lambda,\beta \in \mathbb{R}{}$
	1. ${}0*x=0_{E}{}$
	2. ${}(-\lambda)*x=\lambda*(-x)=-(\lambda*x){}$
	3. ${}\lambda*(x-y)=\lambda*x-\lambda*y{}$
	4. ${}(\lambda-\beta)*x=\lambda*x-\beta*x{}$
	5. Si ${}\lambda*x=0_{E}\implies\lambda=0\text{ ó }x=0_{E}{}$

**Combinaciones lineales**
- Sean ${}x_{1},\dots,x_{n}{}$ n vectores de ${}E\text{ e.v.}{}$ Dados n números reales cualesquiera${}\lambda_{1},\lambda_{2},\dots,\lambda_{n}{}$, una combinación lineal de ${}x_{1},\dots,x_{n}{}$ es ${}\lambda_{1}x_{1}+\lambda_{2}x_{2}+\dots+\lambda_{n}x_{n}{}$

**Dependencia e independencia lineal**
- Un conjunto de vectores de un espacio vectorial ${}E{}$ es linealmente independiente si la única combinación lineal que da el elemento neutro es con todos los escalares cero${}\to\text{ Si }\alpha_{1}x_{1}+\alpha_{2}x_{2}+\dots+\alpha_{n}x_{n}=0_{E}\implies \alpha_{1}=\alpha_{2}=\dots=\alpha_{n}=0{}$
- Si no son linealmente independientes (l.i.) decimos que son linealmente dependientes (l.d.)

**Bases**
- Un conjunto de vectores ${}\{x_{1},\dots,x_{n}\}\subset E{}$ es una base de un ${}e.v.{}$ si es un sistema generador y si es linealmente independiente
	1. Un ${}e.v. \ E{}$ generado por un número finito de vectores tiene base
	2. Si ${}\{v_{1},\dots,v_{n}\}{}$ es una base de un ${}e.v.{}$, cada vector ${}w\in E{}$ se puede expresar de modo único como combinación lineal de los vectores de la base, es decir, existe una única familia de números ${}\alpha_{1},\dots,\alpha_{n}|\ \alpha_{1}v_{1}+\dots+\alpha_{n}v_{n}=w{}$. Cada uno de los valores de alfa se llaman coordenadas del vector ${}w{}$ en la base ${}B=\{v_{1},\dots,v_{n}\}{}$ y se denota ${}w=(\alpha_{1},\dots,\alpha_{n})_{B}{}$ 
- Una base canónica de un espacio vectorial ${}\mathbb{R}_{n}{}$ si está compuesta de n vectores ${}(v_{i},\dots,v_{i}){}$ tal que tiene el mismo número de elementos que n y tiene un 1 en su posición i-ésima y cero en los demás

**Dimensiones**
- Se llama dimensión de un ${}e.v.{}$ al número de vectores de su base
- Una matriz tiene base ${}=i*j{}$, ya que la base de toda matriz se compone de ${}i*j{}$ matrices linealmente independientes 

**Subespacios vectoriales**
- Un subconjunto ${}F\subset E|E\ e.v.{}$ si se cumple que ${}\forall v,w\in F\wedge \lambda,\mu \in \mathbb{R}{}$
$$

\begin{array}{lll}
\left.
\begin{array}{ll}
1)&v+w\in F\\[2ex]
2)& \lambda v\in F
\end{array}
\right\}
\implies \lambda v+\mu w\in F 	
\end{array}
$$
- Propiedades:
	1) Dado ${}F=0_E{}$, ${}F{}$ es subespacio vectorial de E. ${}0_{E}{}$ denota el neutro de la suma en (${}E,+,*{}$)
	2) Dado ${}F=E{}$, ${}F{}$ es subespacio vectorial de ${}F{}$
	3) Si ${}\{v,...,v_{p}\}{}$ son vectores de un ${}e.v.E{}$. Sea ${}F=\{\alpha_{1}v_{1}+\dots+\alpha_{p}v_{p}:\alpha_{1},\dots,v_{p}\in \mathbb{R}\}{}$, el conjunto de combinaciones liuneales de ${}\{v_{1},\dots,v_{p}\}{}$, entocnes ${}F{}$ es subespacio vectorial. Lo denotamos ${}F=L[v_{1},\dots ,v_{p}]{}$

**Rangos de conjuntos**
- Llamamos tango de un conjunto de vectores a la dimensión del subespacio vectorial que genera
- El rango de un conjunto de vectores es el máximo número de vectores ${}l.i.{}$
- El rango de un conjunto de vectores es el rango de la matriz cuyas fuilas son las coordenadas de estos vectores en alguna base
- Sea ${}F{}$ subespacio vectorial de ${}\mathbb{R}^{n}{}$, ${}F{}$ está generado por una cantidad finita de vectores ${}\{v_{1},\dots,v_{m}\}(m\leq n)\Leftrightarrow F=L[v_{1},\dots,v_{m}]\Leftrightarrow(x_{1},\dots,x_{n})\in F\Leftrightarrow \exists\alpha_{1},\dots\alpha_{m}\in \mathbb{R}|(x_{1},\dots,x_{n})=\alpha_{1}v_{1}+\dots+\alpha_{m}v_{m}{}$
- Si ${}v_{i}=(v_{i_{1}},v_{i_{2}},\dots,v_{i n})\implies{}$ $$
‌	‌	\begin{cases}
‌	‌	x_{1}=\alpha_{1}v_{11}+\dots\alpha_{m}v_{m1} \\[2ex]
‌	‌	\dots \\[2ex]
‌	‌	x_{1}=\alpha_{1}v_{11}+\dots\alpha_{m}v_{m1}
‌	‌	\end{cases}
‌	‌	\implies \text{Forma implícita del espacio}
$$
- Todo subespacio vectorial de ${}\mathbb{R}^{n}{}$ se puede expresar como conjunto de soluciones de un sistema lineal homogéneo. Esto se llama forma implícita
	* Sea ${}F{}$ el subespacio vectorial dado por las soluciones de:
$$
‌	\left.
‌	‌	  \begin{array}{ll}
‌	x+y+z+t=0 \\
‌	x+y-z-t=0
‌	\end{array}
‌	\right\}
$$
	- La forma paramética del sub espacio vectorial es ${}F=\{(\alpha,-\alpha,\beta,-\beta)\}:\alpha,\beta \in \mathbb{R}=L[(1,-1,0,0),(0,0,1,-1)]{}$
- Sea ${}F{}$ la solución del sistema ${}Ax=0{}$ con ${}x=(x_1,...,x_n){}$, ${}F{}$ es subespacio vectorial y ${}dim(F)=n-rang(A){}$ 

**Intersección y suma de subespacios vectoriales**
- Dados dos subespacios vectoriales ${}F,G{}$ de ${}E\implies F\cap G=\{v\in E:v\in F\wedge v\in G\}{}$
	* La intersección funciona como subespacio vectorial
	* La unión NO funciona como subespacio vectorial
- ${}F+G=\{v+w:v\in F,w\in G\}{}$
	* La suma funciona como subespacio vectorial
- Si ${}F{}$ es subespacio vectorial de un ${}e.v.{}$, entonces ${}0_{E}\in F\to 0*v=0_{E}\in F{}$
- ${}F{}$ es solución de un sistema, y ${}G{}$ es solución de otro sistema
	* ${}F\cap G{}$ cumple los dos sistemas
	* ${}dim(F+G)=dim(F)+dim(G)-dim (F\cap B){}$

**Conjunto de subespacios vectoriales**
- ${}Dim=0\Leftrightarrow F=\{(0,0)\}{}$

**Matriz cambio de base**
- Las coordenadas de un vector en una base son los números de las combinaciones lineales que dan eso. En una base canónica las coordenadas del vector coinciden con las de la base
- La matriz cambio de base permite un cambio rápido entre las bases de un espacio vectorial
- Sea ${}B=\{e_{1},e_{2},\dots,e_{n}\},\ B'=\{e'_{1},\dots,e'_{n}\}{}$ dos bases de un ${}e.v.\ E{}$
-$$
‌	‌	‌	\begin{cases}
‌	‌	‌	e_{1}=a_{11}e'_{1}+a_{n1}e'_{n} \\
‌	‌	‌	\dots \\
‌	‌	‌	e_{n}=a_{1n}e'_{1}+\dots+a_{nn}e'_{n}
‌	‌	\end{cases}
‌	‌	\begin{array}{ll}
‌	‌	M_{BB'}=
‌	‌	\begin{array}{lll}
‌	‌	\left( \begin{array}{lll}
‌	‌	a_{11}&\dots&a_{1n} \\
‌	‌	\dots&\dots&\dots \\
‌	‌	a_{n1}&\dots&a_{nn} \\
‌	‌	\end{array}
‌	‌	\right) \\
‌	‌	(e_{1})_{B'}\quad \dots\quad(e_{n})_{B'}
‌	‌	\end{array}
‌	‌	\implies M_{BB'}*(w)_{B}=(w)_{B'}
‌	‌	\end{array}
$$
	- Las columnas de $M_{BB'}$ son las coordenadas de los vectores de la base de origen $B$ expresados en la base de destino $B'$
- ${}(M_{BB'})^{-1}=M_{B'B}{}$

**Producto escalar**
- Sean ${}x=(x_{1},\dots,x_{n}),y=(y_{1},\dots,y_{n})\in \mathbb{R}^{n}{}$
	* ${}x\cdot y= <x,y> = x_{1}y_{1}+\dots+x_{n}y_{n}{}$
	* Dos vectores son ortogonales si ${}x\cdot y=0{}$
- Una base de un ${}e.v.\{e_{1},\dots,e_{n}\}{}$ es ortogonal si ${}e_{i}\cdot e_{j}=0\forall i\neq j{}$
- Dado un vector ${}x=(x_{1},\dots ,x_{n})\in \mathbb{R}^{n}{}$ se llama norma o módulo de ${}x{}$ al número ${}||x||=\sqrt{ x_{1}^{2}+\dots+x_{n}^{2} }=\sqrt{ <x,x> }{}$
	* Dado un vector llamamos normalizar el vector a obtener un vector con la misma dirección y sentido pero norma 1${}\implies \dfrac{1}{||v||}v{}$
- Una base de un ${}e.v.\{e_{1},\dots,e_{n}\}{}$ es ortonormal si ${}e_{i}\cdot e_{j}=0\forall i\neq j,||e_{i}||=1\forall i{}$

- Teorema completación de la base: Sea $V$ un $e.v.$ de dimensión $n$ y sea $\{e_{1}, \dots, e_{r}\}$ un conjunto de vectores linealmente independientes y ortonormales entre sí, con $r < n$. Entonces existen vectores $e_{r+1}, \dots, e_{n} \in V$ ${}:\{e_{1}, \dots, e_{r}, e_{r+1}, \dots, e_{n}\}{}$ es una base ortonormal de $V$
---

## 4. Aplicaciones lineales
---
**Definición**
- Sean ${}E{}$ y ${}F{}$ espacios vectoriales sobre ${}\mathbb{R}{}$, se llama aplicación lineal de ${}E{}$ en ${}F{}$ a toda aplicación ${}f{}$ de ${}E{}$ en ${}F{}$ tal que
	1. ${}\forall x,y \in E \ f(x+y)=f(x)+f(y){}$
	2. ${}\forall \lambda \in \mathbb{R} \ f(\lambda x)=\lambda f(x){}$
	3. ${}\forall x,y\in E,\forall \lambda,\mu \in \mathbb{R} \ f(\lambda x+\mu y)=\lambda f(x)+\mu f(y){}$

**Propiedades**
- Dada una aplicación lineal ${}f:E\to F{}$
	1) ${}f(0_{E})=0_{F}{}$
	2) ${}f(-x)=-f(x){}$
	3) ${}f(x-y)=f(x)-f(y){}$
	4) Si el conjunto de vectores ${}\{x_{1},\dots,x_{n}\}\subset E{}$ es l.d. también lo es el conjunto ${}\{f(x_{1}),\dots,f(x_{n})\}{}$
		+ Demostración: Si ${}x_{1}..,x_{n}\text{ l.d.}\implies \exists \lambda_{1} x_{1}+\dots+\lambda_{n}x_{n}=0:\lambda_{j}\neq 0\implies f(\lambda_{1} x_{1}+\dots+\lambda_{n}x_{n})=f(0_{E})=0_{F}\implies\{f(x_{1}),\dots,f(x_{n})\}\text{ l.d.}{}$
	5) Si el conjunto de vectores ${}\{f(x_{1}),\dots,f(x_{n})\}\subset F\text{ l.d. }{}$ también lo es el conjunto ${}\{x_{1},\dots,x_{n}\}\subset E{}$

**Imagen y núcleo**
- Sea ${}f:E\to F{}$ una aplicación lineal${}\implies \mathrm{Im}(f)=\{y\in F|\exists x\in E,f(x)=y\}{}$
	* La imagen de una aplicación lineal es un subespacio vectorial de ${}V{}$, ya que sean ${}y_{1},y_{2}\in f(E)\implies \exists x_{1}, x_{2}|y_{1}=f(x_{1}),y_{2}=f(x_{2}){}$. Así, ${}\forall \lambda,\mu \in \mathbb{R},\lambda y_{1}+\mu y_{2}=\lambda f(x_{1})+\mu f(x_{2})=f(\lambda x_{1}+\mu x_{2})\implies \lambda y_{1}+\mu y_{2}\in f(E){}$
- La dimensión del subespacio vectorial ${}\mathrm{Im}(f){}$ se llama rango de la aplicación lineal y se denota ${}rg(f){}$ 
- Sea ${}f{}$ una aplicación lineal de ${}E{}$ en ${}F{}$ y sea ${}\{x_{1},\dots,x_{n}\}{}$ una base de ${}E\implies\{f(x_{1}),\dots,f(x_{n})\}{}$ es un sistema generador del subespacio ${}\mathrm{Im}(f)\subset F{}$

- Se llama núcleo de una aplicación lineal ${}f:E\to F, Ker(f){}$ al conjunto de elementos de ${}E{}$ que tienen como imagen ${}0_{F}:Ker(f)=\{x\in E|f(x)=0_{F}\}{}$
	* El núcleo de una aplicación lineal ${}f:E\to F{}$ es un subespacio vectorial de ${}E{}$, ya que tomando ${}x,y\in Fer(f)\implies f(x)=0,f(y)=0\wedge \forall\lambda,\mu \in \mathbb{R},f(\lambda x,\mu y)=\lambda f(x)+\mu f(y)=\lambda 0+\mu0=0{}$
- ${}f:E\to F\implies dim  \ \mathrm{Im}(f)+ dim \  \text{Ker}(f)=dim \ E{}$ 

- Una aplicación lineal ${}f{}$ es inyectiva si ${}Ker(f)=0_{E}{}$
	* Demostración: Sea ${}f{}$ inyectiva, si ${}x\in Ker(f),f(x)=0_{F}=f(0_{E}){}$. Como ${}f{}$ es inyectiva, ${}x=0_{E}\implies Ker(f)=\{0_{E}\}{}$
	* Suponiendo que ${}Ker(f)=\{0_{E}\}{}$ y ${}x,y\in E:f(x)=f(y)\implies 0_{F}=f(x)-f(y)=f(x-y)\implies x-y\in Ker(f); Ker(f)=\{0_{E}\}\implies x=y{}$
- ${}f{}$ es sobreyectiva si ${}\mathrm{Im}(f)=F{}$

**Clasificación de aplicaciones lineales**
- Sea ${}f:E\to F{}$ una aplicación lineal
	1) ${}f{}$ es inyectiva ${}\Leftrightarrow dim(E)= rg(f){}$
	2) ) ${}f{}$ es sobreyectiva ${}\Leftrightarrow dim(F)= rg(f){}$
	3) ) ${}f{}$ es biyectiva ${}\Leftrightarrow dim(E)= rg(f)=dim(F){}$

- Si ${}f:E\to F{}$ es biyectiva, ${}\exists f^{-1}:F\to E:f^{-1}\circ f=Id_{E},f\circ f^{-1}=Id_{F}{}$ y ${}f^{-1}{}$ es lineal
	* A una aplicación lineal la llamamos isomorfismo de espacios vectoriales

**Matriz asociada a una aplicación lineal**
- Sabemos que dada una aplicación lineal ${}f:E\to F{}$ y una base en ${}E{}$, la imagen de los elementos de la base es un sistema generador del subespacio ${}\mathrm{Im}(f){}$

- Sea ${}\{x_{1},\dots,x_{n}\}{}$ una base en ${}E{}$ y ${}\{y_{1},\dots y_{n}\}{}$ un conjunto cualquiera de ${}n{}$ vectores de ${}F\implies \exists!f:E\to F:f(x_{i})=y_{i}\forall i=1,\dots,n{}$
	* Por tanto una aplicación lineal está determinada por la imagen de los elementos de la base

- Sea ${}B=\{u_{1},\dots,u_{n}\}{}$ una base de ${}E{}$, ${}B'=\{v_{1},\dots ,v_{m}\}{}$ una base de ${}F{}$ y ${}f:E\to F{}$ una aplicación lineal y sea ${}x\in E{}$, dado que cualquier vector se puede expresar como combinación lineal de la base ${}x=x_{1}u_{1}+x_{2}u_{2}+\dots+x_{n}u_{n}{}$. Sea ${}y=f(x){}$, si expresamos ${}y{}$ como combinación lineal de los vectores de ${}B'{}$, tenemos que:
$$
y=y_{1}v_{1}+\dots+y_{m}v_{m}=f(x_{1}u_{1}+\dots+x_{n}u_{n})=x_{1}f(u_{1})+\dots+x_{n}f(u_{n})
$$
- Si expresamos los vectores ${}f(u_{i}){}$ en función de la base ${}B'{}$:
$$
  f(u_{1})=f_{11}v_{1}+\dots+f_{m_{1}}v_{m} \\
  f(u_{n})=f_{1n}v_{1}+\dots+f_{mn}v_{m}
  $$
- En forma matricial:
$$
\begin{pmatrix}
y_{1} \\
y_{2} \\
\vdots \\
y_{m}
\end{pmatrix}
=
\begin{pmatrix}
f_{11} & f_{12} & \cdots\cdots\cdots & f_{1n} \\
f_{21} & f_{22} & \cdots\cdots\cdots & f_{2n} \\
\cdots & \cdots & \cdots\cdots\cdots & \cdots \\
f_{m1} & f_{m2} & \cdots\cdots\cdots & f_{mn}
\end{pmatrix}
\begin{pmatrix}
x_{1} \\
x_{2} \\
\vdots \\
x_{n}
\end{pmatrix}
$$
- ${}(y)_{B'}{}$ denota las coordenadas del vector ${}y{}$ en ${}B'{}$, ${}(x)_{B}{}$ denota las coordenadas del vector ${}x{}$ en ${}B{}$ y ${}M(f)=f_{ij}{}$ denota la matriz cuyas columnas son las coordenadas de los vectores ${}f(u_{j}){}$ en ${}B'\implies(y)_{B'}=M(f)(x)_{B}{}$
	* Decimos que ${}M(f){}$ es la matriz de la aplicación lineal respecto a las bases ${}B{}$ y ${}B'{}$
- Dadas ${}B{}$ y ${}B'{}$, hay una correspondencia entre las aplicaciones lineales de ${}E, F{}$, que denotamos ${}L(E,F){}$ y las matrices ${}M_{m\times n}(\mathbb{R}){}$ donde ${}n=dim(E), m=dim(F){}$
- El rango de una aplicación coincide con el rango de la matriz asociada

**Composición de aplicaciones lineales**
- Siendo ${}f:\mathbb{R}^{n}\to \mathbb{R}^{\rho}, f:\mathbb{R}^{\rho}\to \mathbb{R}^{m}\implies f\circ g{}$ es lineal
	* La composición de funciones en espacios de distinta dimensión, como puede ser ${}g\circ f:\mathbb{R}^{2}\to \mathbb{R}^{3}{}$ con ${}f:\mathbb{R}^{2}\to \mathbb{R}^{3}{}$ y ${}g:\mathbb{R}^{3}\to \mathbb{R}^{3}{}$ se puede hacer "a lo bruto" o mediante la siguiente proposición:
	* Sean ${}f:E\to F{}$ y ${}g:F\to G{}$ lineales y ${}B,B',B''{}$ bases de ${}E,F,G{}$ respectivamente ${}\implies M_{B,B''}(g\circ f)=M_{B',B''}(g)*M_{B,B'}(f){}$
		+ En particular, si ${}E=\mathbb{R}^{n}, F=\mathbb{R}^{\rho}, G=\mathbb{R}^{m}{}$, esto es cierto en las bases canónicas ${}M(g\circ f)=M(g)*M(f){}$

**Cambio de base de una aplicación lineal**
- ${}M_{B_{1},B_{2}}\to M_{B_{1}',B_{2}'}; \ M_{B_{1},B_{2}}(f)(v)_{B_{1}}=(f(v))_{B_{2}}; \ \ M_{B_{1}',B_{2}'}(f)(v)_{B_{1}'}=(f(v))_{B_{2}'}{}$
	* Para hallar la matriz ${}M_{B_{1},B_{1}'}{}$ que permite expresar cualquier vector en ${}B_{1}{}$ en ${}B_{1}'{}$ se expresa la base ${}B_{1}{}$ como combinación lineal de las filas de ${}B_{1}'{}$
	* ${}M_{B_{2},B_{2}'}*M_{B_{1},B_{2}}(f)*M_{B_{1}',B_{1}}=M_{B_{1}',B_{2}'}{}$

**Equivalencia de matrices**
- Dos matrices ${}A_{1},A_{2}{}$ son equivalentes si existen matrices invertibles ${}P{}$ y ${}Q:A_{2}=Q^{-1}A_{1}P{}$. Se pueden ver como matrices de una misma aplicación bajo bases distintas
- Dos matrices ${}A_{1},A_{2}{}$ son semejantes si existe una matriz ${}P{}$ invertible tal que ${}A_{2}=P^{-1}A_{1}P{}$
	* La semejanza implica equivalencia ya que esta es un caso en el que ${}Q=P{}$
	* Dos matrices semejantes deben ser cuadradas, mientras que no sucede lo mismo con las equivalentes

- Equivale a pasar una aplicación de la siguiente manera: ${}M_{B,B'}M_{B}(f)M_{B'B}(v)_{B'}=M_{B'}(f){}$, es decir, una aplicación dentro de un mismo espacio vectorial pero en distintas bases

**Endomorfismo**
- Una aplicación ${}f:E\to E{}$ con ${}E{}$ e.v. se llama endomorfismo

**Movimientos del plano y sus matrices correspondientes**
1) Proyección sobre el eje ${}OX\to M(f){}$ todas las casillas en blanco salvo la correspondiente a ${}x{}$ 
2) Proyección sobre el eje ${}OY\to M(f){}$ todas las casillas en blanco salvo la correspondiente a ${}y{}$
3) Simetría eje ${}OY\to M(f){}$ todas las casillas en blanco, la correspondiente a ${}x=-1{}$ y la correspondiente a ${}y=1{}$
4) Simetría eje ${}OX\to M(f){}$ mismas posiciones que 3, con los símbolos invertidos
5) Simetría respecto a ${}(0,0)\to M(f){}$ mismas posiciones que simetría, ambas negativas
6) Giros: ${}1_{\alpha}*\rho_{\theta}=\rho_{\theta+\alpha}{}$ gira en sentido antihorario ${}\alpha{}$ grados
	* ${}1_{\alpha}=\cos \alpha+\sin \alpha i= \cos \alpha+ i\sin \alpha{}$
	* ${}(\cos \alpha+i \sin \alpha)(x+iy)=\cos x- \sin \alpha y+(\cos y+\sin x)i{}$
$$
  M(f)=\begin{array}{ll}
  \left(\begin{array}{l}
  \cos x & - \sin \alpha \\
  \sin \alpha  & \cos \alpha
  \end{array}
  \right)
  \end{array}
$$
7) Homotecia de razón ${}\lambda>0{}$
$$
  M(f)=\begin{array}{ll}
  \left(\begin{array}{l}
  \lambda & 0 \\
  
  0 & \lambda
  \end{array}
  \right)
  \end{array}
  
$$
---

## 5. Diagonalización
---
**Definición**
- Para una aplicación lineal ${}f:E\to E{}$ con una matriz de la aplicación lineal se busca una base de vectores propios${}:{}$ 
$$
  M_{B}(f)=
  \left(\begin{array}{ll}
  \lambda_{1} & 0 \\
  0 & \lambda_{n}
  \end{array}\right); \text{Se cumple que }M_{B}(f)(v_{i})_{B}=\lambda_{i}(v_{i})_{B}\Leftrightarrow f(v_{i})=\lambda_{i}v_{i}
  $$
- ${}v{}$ es vector propio de ${}f(A){}$ si ${}\exists \lambda \in \mathbb{R}:f(v)=\lambda v{}$. Ese ${}\lambda{}$ se llama valor propio asociado al vector propio ${}v{}$ 
- El sistema ${}(A-\lambda I)v=0{}$ tiene soluciones ${}v\neq 0{}$ (vectores propios). Para eso tiene que ser CI, es decir ${}\left| A-\lambda I \right|=0{}$ 

**Valores propios, vector propio y polinomio característico**
- Sea ${}f: E \to E{}$ un endomorfismo y ${}A \in M_n(\mathbb{R}){}$ su matriz asociada.
- Un escalar ${}\lambda \in \mathbb{R}{}$ (o ${}\mathbb{C}{}$) es un valor propio de ${}A{}$ si existe un vector no nulo ${}v \neq 0_E{}$ tal que: $$f(v) = \lambda v \iff A v = \lambda v \iff (A - \lambda I_n)v = 0_E$$ El vector ${}v{}$ se denomina vector propio asociado a ${}\lambda{}$.
- Se toman los vectores propios como bases, porque pueden generar espacios distintos de 0

- El espacio de soluciones de un sistema homogéneo es un subespacio vectorial. Todo ${}v\in E_{\lambda_{0}}\backslash\{0_{E}\}{}$ es un vector propio asociado a ${}\lambda_{0}{}$

**Ecuación característica y polinomio característico**:
    - La condición para que ${}(A - \lambda I_n)v = 0{}$ tenga soluciones no triviales es que ${}\det(A - \lambda I_n) = 0{}$.
    - Se define el **polinomio característico** como: $$P(\lambda) = \det(A - \lambda I_n)$$ Los valores propios son las raíces de ${}P(\lambda) = 0{}$.

**Subespacios propios y multiplicidades**
- Para cada valor propio ${}\lambda_i{}$, el conjunto de vector propioes asociados junto con el vector nulo forma el subespacio propio ${}E_{\lambda_i}{}$: 
$$E_{\lambda_i} = \mathrm{Ker}(A - \lambda_i I_n) = \{v \in E \mid A v = \lambda_i v\}$$
- Multiplicidad algebraica (${}\alpha_i{}$ o ${}m_i{}$): Número de veces que el valor propio ${}\lambda_i{}$ aparece como raíz del polinomio característico.
- Multiplicidad geométrica (${}\beta_i{}$ o ${}d_i{}$): Dimensión del subespacio propio asociado:
$$d_i = \dim(E_{\lambda_i}) = n - \mathrm{rg}(A - \lambda_i I_n)
$$
- Propiedad fundamental: Para todo valor propio, ${}1 \leq \dim(E_{\lambda_i}) \leq \alpha_i{}$.

**Propiedades:**
1) ${}\left| A \right|=\lambda_{1},\dots,\lambda_{n}{}$
2) ${}tr(A)=a_{11}+a_{22}+\dots+a_{nn}=\lambda_{1}+\lambda_{2}+\dots+\lambda_{n}{}$
3) Si ${}B=\{v_{1},\dots,v_{n}\}{}$ es una base de vectores propios asociados, la matriz de la aplicación lineal tiene en su diagonal esos valores propios

**Criterios de Diagonalización**
- Una matriz ${}A \in M_n(\mathbb{R}){}$ es **diagonalizable** si es semejante a una matriz diagonal ${}D{}$, es decir, si existen una matriz invertible ${}P{}$ y una matriz diagonal ${}D{}$ tales que: 
$$D = P^{-1} A P \iff A = P D P^{-1}$$
- Un endomorfismo es diagonalizable si existe una base de vectores propios

**Teorema de caracterización de matrices diagonalizables**: 
- ${}A \in M_n(\mathbb{R}){}$ es diagonalizable si y solo si:
    1. Todas las raíces del polinomio característico ${}P(\lambda){}$ pertenecen a ${}\mathbb{R}{}$ (suma de multiplicidades algebraicas igual a ${}n{}$: ${}\sum \alpha_i = n{}$).
    2. Para cada valor propio ${}\lambda_i{}$, su multiplicidad geométrica coincide con su multiplicidad algebraica: 
$$\dim(E_{\lambda_i}) = \alpha_i \quad \forall i$$
- _Caso particular suficiente_: Si ${}A{}$ tiene ${}n{}$ valores propios reales y son todos distintos, entonces ${}A{}$ es diagonalizable.

**Construcción de ${}D{}$ y ${}P{}$**:
    - ${}D{}$: Matriz diagonal con los valores propios ${}\lambda_i{}$ dispuestos en la diagonal según su multiplicidad (es decir, la matriz diagonalizada).
    - ${}P{}$: Matriz de paso cuyas columnas son los vectores propios l.i. de la base de vectores propios, colocados en el mismo orden que los valores propios en ${}D{}$.

**Diagonalización de Matrices Simétricas Reales**
- Toda matriz simétrica real (${}A^t = A{}$) es siempre diagonalizable en ${}\mathbb{R}{}$.
    1. Todos sus valores propios son reales.
    2. Los vector propioes asociados a valores propios distintos son ortogonales entre sí.
    3. Existe una matriz de paso ortogonal ${}Q{}$ (${}Q^{-1} = Q^t{}$) formada por columnas ortonormales tal que: 
$$D = Q^t A Q \iff A = Q D Q^t$$

**Cálculo de potencias de matrices**
- Si ${}A{}$ es diagonalizable con ${}A = P D P^{-1}{}$, entonces la potencia ${}k{}$-ésima ${}A^k{}$ se calcula de forma inmediata como: $$A^k = (P D P^{-1})^k = P D^k P^{-1}$$ donde si ${}D = \mathrm{diag}(\lambda_1, \lambda_2, \dots, \lambda_n){}$, la potencia de ${}D{}$ es simplemente: $$D^k = \begin{pmatrix} \lambda_1^k & 0 & \dots & 0 \\ 0 & \lambda_2^k & \dots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \dots & \lambda_n^k \end{pmatrix}$$
---




# Tecnología de computadores
---

## 1. Representación digital de la información
---
Toda la información se tiene que codificar en binario. 

**Sistema**
- x(t) son entradas
- Usa una función f
- Envía la información a sus salidas z (t)

**Sistemas combinacionales y secuenciales**
- Combinacional - ${z}(t_{i})=f(x_{t_{i}})$
- Secuencial - ${}z(t_{i})=f(x_{t}){}$

**Sistemas asíncronos y síncronos**
- Asíncronos - entradas y salidas cambian en cualquier momento
- Síncrono - solo cambian en un conjunto discreto de señales (clk)

**Especificación  e implementación**
- Especificación - comportamiento
- Implementación - descripción

**Síntesis y análisis**
- Transiciones de la especificación a la implementación y viceversa

<b><u>Sistemas de numeración</u></b>
- Nota: recomendado no decir los números como decimales (decirlos como cifra)
$$n(x)=\pm\left( \sum_{i=-m}^{n-1} v(x_{i})\right)=\pm\left( \sum_{i=-m}^{n-1}x_{i}r^{i}\right)$$
$$
i \equiv posición   \quad     x \equiv dígito     \quad    r\equiv base
$$
**Binario-decimal**
- Se calcula el valor de la cadena binaria

**Decimal-binario**
- Parte entera se divide por 2 hasta que el cociente sea menor que 2. Parte fraccionaria se multiplica por 2 reservando las partes enteras hasta 0 

**Aritḿetica binaria**
‌	Tablas de dígitos

| Suma              | Resta             | Multiplicación |
| ----------------- | ----------------- | -------------- |
| 0+0=0             | 0-0=0             | 0*0=1          |
| 0+1=1             | 0-1=0 y 1 llevada | 0*1=0          |
| 1+0=1             | 1-0=0             | 1*0=0          |
| 1+1=0 y 1 llevada | 1-1=0             | 1*1=0          |
|                   |                   |                |

**Representación de la información**
‌	  Vectores de dígitos binarios

| Nombre      | Anchura  |
| ----------- | -------- |
| bit (b)     | 1b       |
| Byte (B)    | 8b 1B    |
| nibble      | 4b 1/2B  |
| word        | 32b 4B   |
| half word   | 16b 2B   |
| double word | 64b 8B   |
| quad word   | 128b 16B |

<u><b>Codificación</b></u>
- Convenio que asocia a cada dato una representación binaria
- Cada codificación tiene nombre y anchura fija
- Con n bits se representan como máximo ${}2^{n}{}$ datos distintos 

**Hexadecimal como binario compacto**
- Codificación en hexadecimal ${}0\rightarrow F \equiv 15 {}$
$$
‌	 \underset{nibble}{\underline{0001}}\ \underline{0011}\ \underline{1101} = 13D \equiv 13Dh\equiv 0x{13}D
$$

**Codificaciones alfanuméricas - ASCII**
- Codifica el alfabeto latino con 7 bits 

<u><b>Codificaciones numéricas</b></u>

**Enteros sin signo**
- Notación n bits: ${}N=(N)_{n bits}{}$
- Rango representable ${}[0,+(2^{n}-1)]{}$
- Hay desbordamiento si al sumar el MSB se produce un acarreo 

**Notación BCD**
- Notación 4-d bits Dígitos decimales a nibbles. Anchura múltiplo de 4. El nibble en binario no puede superar 9
- Rango representable ${}= [0,+(10^{d}-1)]{}$
- No se puede sumar

**Notación Magnitud y signo**
- n bits:
	* Positivos: ${}+N=0(N)_{2:(n-1b)}{}$ 
	* Negativos: ${}-N=1(N)_{2:(n-1b)}{}$
- Rango representable: ${}\left[-(2^{n-1}-1),\ +(2^{n-1}-1)\right]{}$
- Aritmética
	* Cambio de signo: cambiar el primer bit
	* Extensión: mantener el signo, completar con ceros
	* Completar manteniendo el bit de signo
	* Suma: El número más grande manda y aplican las tablas de aritmética con signos
	* Hay dos ceros - +0 y -0

**Notación C2**
- El bit de signo no es especial: el MSB tiene peso ${}-2^{n-1}{}$
- SOLO hay un 0, no hay duplicados
- Codificación:
‌		${}+N=(N)_{2:(nb)}\to{}$ sólo valido si ${}MSB=0{}$
‌		${}-N=C2(N)_{2:(nb)}\equiv(2^{n}-N)_{C2:nb}{}$
- Rango representable ${}= [-(2^{n-1}),(2^{n-1}-1)]{}$
- Aritmética
	* Cambio de signo (hay varias opciones)
		1. Restar el número a ${}2^{n}{}$
		2. Invertir todos los bits y sumar 1
		3. Copiar los bits de derecha a izquierda hasta encontrar el primer 1, invertir el resto(no invertir el primer 1)
	* Extensión: copiar el MSB n-n' veces
	* Solo puede haber desbordamiento al sumar dos números del mismo signo. Se detecta si el signo del resultado es coherente con el signo de los operandos, no con el MSB

**Notación sesgada**
- K es sesgo ${}N=(N+K)_{2:(n bits)}{}$
- No existe bit de signo 
- Codificación: sumar K al número y representar el resultado en binario con n bits
- Notación: ${}(N)_{EX-K:nb}{}$
- Rango representable: ${}[-K, 2^{n}-1-K]{}$

**Representación de racionales**
- El punto fraccionario está a la izquierda del LSB en las codificaciones enteras
- Punto fijo (Qn.mb) usan n bits para la parte entera y m bits para la parte fraccionaria
- Escalado: desplazar el punto a la derecha
	* Generaliza el punto fijo al resto de codificaciones, ya que se representa como un entero y  en la notación aparece cuántos bits son racionales
	* Ejemplo: ${}6.25=110.010_{2}=(00110010)_{2:Q5.3b}\rightarrow{}$ Se puede expresar en cualquier notación, no solo en binario puro 
- Decodificación ${}(N)_{2:Qn.mb}=\frac{N}{2^3}{}$
- Rango
	* Binario puro: ${}[0,2^{n}-2^{-m}]{}$
	* MS: ${}[-(2^{n-1}-2^{-m}),+(2^{n-1}-2^{-m})]{}$
	* C2: ${}[-(2^{n-1}),+(2^{n-1}-2^{-m})]{}$
- A más bits enteros, más rango representable, a más bits fraccionarios más precisión. Si existe un número fijo de bits se debe alcanzar un compromiso entre rango y precisión 
- Rescalado: completar con ${}m'-m{}$ ceros a la derecha
- En punto fijo, existe un error ya que solo se pueden representar un subconjunto de racionales existentes dentro del rango y el resto se representan de forma aproximada. En punto fijo, la resolución es la diferencia entre dos números consecutivos ${}\to\Delta=2^{-m}{}$

**Modos de redondeo**
- Al más cercano: Error máximo ${}=\frac{\Delta}{2}=2^{-(m+1)}{}$
- Hacia cero: Error máximo ${}=\Delta{}$
- Hacia ${}+\infty{}$: Error máximo ${}=\Delta{}$
- Hacia ${}-\infty{}$: Error máximo ${}=\Delta{}$

**Reales en punto flotante (IEEE 754)**
- Notación en 32 bits (precisión simple)
- En punto flotante, la posición del punto es variable e indicada explícitamente. Permite tener un rango virtualmente ilimitado a costa de una notación variable 
- ${}1\ bit \ (S){}$ codifica el signo
- ${} 8 \ bits \ (E){}$ codifican el exponente en exceso ${}2^{7}-1{}$
- ${}23 \ bits \ (M){}$ codifican en binario la fracción de la mantisa
	* Todo número normalizado tienen un 1 a la izquierda del punto por lo que no se codifica y está implícito
	* Si la fracción de la mantisa tiene más de 23 bits, se redondea
- Casos especiales:
	* ${}E= \ (00h) \ y \ M =0 \to 0{}$
	* ${}E=(00h) \ y \ M \neq 0 \to {}$ Números desnormalizados ${}\to{}$ E=-126
	* ${}E=(FFh ) \ y \ M=0 \to \pm\infty{}$
	* ${}E=(FFh) \ y \ M \neq 0 \to{}$ NaN
- Expresar el número en notación científica binaria 
- Números normalizados: ${}-126 \leq \exp\leq127{}$
- ${}\infty: \text{exp}>127{}$ según el signo + o -
- Números desnormalizados${}\to -149\leq \text{exp}\leq-127{}$
	* Por cada desplazamiento de un bit a la derecha de M el exponente aumenta en 1
	* Cero: ${}\exp <-149{}$
- Codificación 
	* Codificación de ${}N=\pm 1*M_{2}*2^{E} \ con -126\leq E \leq 127{}$ (normalizados)
$$
‌	({\underline{x}})_{\text{IEEE-754:32}}=\begin{cases}
‌	(0,(E)_{EX-127:8},redondeo(M)_{2:23})&N>0\\(1,(E)_{EX-127:8},redondeo(M)_{2:23})&N<0
	
‌	\end{cases}
$$
- Decodificación de ${}(\underline{x})=(S,E,M) \ normalizado{}$
	* ${}v(\underline{x})_{IEEE-754:32}=(-1)^{S}*v(1M)_{2:Q1.23}*2^{v(E_{EX-127:8})}{}$
---

## 2. Especificación de sistemas combinacionales
---
‌	**Sistemas combinacionales**
- Para la misma entrada se produce la misma salida 
- Dominio, E: conjunto discreto de valores que puede tomar la entrada
- Codominio, S: conjunto discreto de valores que puede tomar la salida
- La función ,${}f:E\to S{}$, que relaciona la entrada con la salida

**Especificación de alto nivel** 
- Funciones expresadas en lenguaje de mayor nivel que binario
- Se expresan en funciones, cronogramas o en tablas de verdad
	* Con las tablas de verdad tienes la misma información, a la hora de diseñar un sistema te da la misma información una cosa u otra.

**Especificación binaria**
- En un sistema digital los valores se codifican en binario (la codificación no tiene por qué ser la misma en la entrada o la salida)
- Se convierte la entrada en un vector de n bits donde debe cumplirse que ${}2^{n}\geq \left| E \right|{}$
- Para obtener uina especificación binaria desde una de alto nivel:
	1. Elegir una codificación para los valores del dominio
	2. Elegir una codificación para los valores del codominio
	3. Traducir a binario ${}f:E\to S{}$
- Para cada especificación de alto nivel existen infinitas en binario

**Funciones de conmutación**
- Para simplificar su tratamiento, la función f se descompone en varias funciones de conmutación ${}f_{i}{}$, cada una de ellas encargada de especificar un bit de la salida ${}f:\{0,1\}^{n}\to \{0,1\}{}$
- Si  toda la función esta definida, esta esta completamente especificada
- Si una entrada no está especificada se ponen guiones (para lo de karnaugh)
- El número de funciones de conmutación depende de la salida

**Expresiones de conmutación**
- Sintaxis:
	* Alfabeto
		+ Variables lógicas: ${}x_{i}{}$
		+ Constantes: 0,1
		+ Operadores: ${}+,*,\bar {}$
		+ Paréntesis
	* En la práctica se omiten muchos paréntesis
		+ ${}()>\bar >*>+{}$
	* También se siuele omitir el operador *
- Semántica
	* Función not${}\to \overline{}{}$
	* Función and ${}\to *{}$
	* funcion or ${}\to +{}$
- El valor de una EC es el resultado de sustituir sus variables por los valores indicados y operar

**Álgebra de Boole**

![[Pasted image 20260922184159.png|503]]
- Estas propiedades permiten transformar una EC en otras equivalentes sin necesidad de evaluarlas
- El algebra de Boole solo se usa para EC

**Funciones derivadas**
![[Pasted image 20260922184713.png|492]]
- Todas son conmutativas
- NAND y NOR no son asociativas

**Suma de productos canónica**
- Mintérmino: término producto de n literales, donde cada variable aparece solo una vez ordenada de mayor a menor peso. 
	* ${}\overline{x_{1}}*x_{0}{}$
	* Abrebiado por ${}m_{i}\ ó \ m(i){}$, donde i es el número cuya representación se obtiene sustituyendo en el mintérmino cada variable negada por 0 y cada variable sin negar por 1. 
- El valor de un mintérminopara una asignación dada es 
$$
‌	  v(m_{i},\underline{a})= \begin{cases}
1 & si= (\underline{a})_{10} \\
0  & \text{en otro caso }
\end{cases}
  $$
  - Suma de productos canónica: suma de mintérminos en la que no hay mintérminos repetidos
	  * ![[Pasted image 20260924181808.png|431]]
	  * Una SPC es básicamente una enumeración de las filas en las que la FC que representa vale 1
	  * Abusando de notación, una SPC también puede representar una FC incompletamente especificada: 	${}\sum m(7,3,1)+\sum d(5,6)\to{}$en este caso las filas 5 y 6 no están especificadas
	  * La SPC equivalente a una EC puede obtenerse evaluándola en todos los puntos de su dominio
	  * La EC también puede transformarse en SPC equivalente
		  + Se debe expresar como suma de productos
		  + Se debe multiplicar despues cada término producto que no contenga una cierta variable ${}x_i{}$ por${}(x_{i}+\bar{x}_{i})=1{}$ 
		  + (Aplicar las propiedades del álgebra de Boole hasta obtener una suma de productos y luego hacer el segundo paso)

**Mapas de Karnaugh**
- Tabla de verdad de doble entrada en la que sus celdas cumplen la propiedad de adyacencia.
- Un MK tiene ${}2^{n}{}$ celdas
	* Ejemplo y referencia importante 6 variables
‌	![[Pasted image 20260924184849.png|394]]
- Estrategias:
	* Cada mintérmino se puede cubrir varias veces
	* El cambio de casillas también se hace como su fuese un toroide ya que solo cambia un dígito entre algunas casillas
	* En varias cuadrículas, mismas casillas en distinas cuadrículas están unidas
---

## 3. Diseño de sistemas combinacionales
---
**Algunas definiciones**
- Módulo: dispositivo electrónico que realiza físicamente una función lógica
- Puerto: Lugar de conexión de un módulo
- Interconexión: Unión de 2 o más puertos
- Red: conjunto de módulos interconectados en los que cada entrada está conectada a una única salida.
- Red combinacional: Red de módulos combinacionales sin realimentaciones
- Nivel de una red: número máximo de módulos que atraviesa cualqueir camino entre una entrada primaria y una salida primaria.

**Esquemas lógicos**
- Representación gráfica de una red
	* Representa módulos interconectados, y su posición en el plano es irrelevante
	* ![[Pasted image 20261008201116.png|444]]
- Los vectores de bits usan representaciones compactas
	* ![[Pasted image 20261008201137.png]]
- Lo mismo sucede con arrays de puertas en paralelo
	* ![[Pasted image 20261008201323.png|488]]

**Diseño con piertas AND-OR**
- En transparencias

**Trade-offs**
- Existen parámetros que determinan la prioridad a la hora de construir un circuto. Fundamentalmente el coste y la velocidad. El resto de parámetros no se van a preguntar.
	* En general el más rápido se obtiene con la EC más simplificada.
	* El que tiene el mínimo número de puertas, si se pide tal cual en el ejercicio es con Karnaugh
	* En general el más barato se hace factorizando la EC más simplificada.
---

## 4. Módulos combinacionales básicos
---
**Decodificador**
- Activa unicamente la salida ${}z_{j}{}$ correspondiente al número binario indicado a la entrada
‌	 ![[Pasted image 20261020180948.png|229]]
- Implementación directa: ${}z_{i}=m_{i}(\underline x){}$


**Codificador de prioridad**
- Indica el número binario que corresponde a la entrada activa de mayor peso. Hace una función análoga a la inversa de un decodificador
![[Pasted image 20261020181531.png|512]]
- Tiene ${}2^{n}{}$ entradas de datos y un flag de estado ${}a{}$, que indica si alguna entrada está activa (diferencia el 0 que significa que no hay nada que codificar y el 0 que significa que la codificación es 0)


**Multiplexor**
- Canaliza hacia su salida la entrada de daros correspondiente al número binario indicado a la entrada de control
- Cada entrada está asociada a un número binario diferente
![[Pasted image 20261020182419.png|564]]
- Muchas veces por la longitud de los vectores de datos no existe un multiplexor con el número de entradas que necesitaríamos, por lo que se emplea una implementación en árbol, con ${}k{}$ niveles (tantos como señales de control)


**Multiplexor vectorial**
- Multiplexor con entradas y salidas de datos vectoriales
![[Pasted image 20261020182909.png|550]]
- Es una implementación en array de tantos multiplexores como bits tienen los vectores de entrada (es una notación, no una implementación real)


**Inversor condicional**
- Invierte o no un vector de bits, según se indique
![[Pasted image 20261020183205.png|433]]
- Se puede usar la puerta XOR de 2 entradas para invertir selectivamente una señal de 1 bit.
- Un array de puertas XOR de 2 entradas con un terminal común (E) permite invertir selectivamente un vector de bits


**Habilitador**
- Canaliza o no un vector de bits de la entrada a la salida. 
	* Cuando está habilitado, la entrada es la salida
	* En otro caso, toma un valor constante
- La puerta AND de 2 entradas permite controlar el paso de una señal de 1 bit
- Un array de puertas AND de 2 entradas con un terminal común permite controlar el paso de un vector de bits
![[Pasted image 20261020183715.png|339]]
- Un array de buffers triestado con el terminal de control común puede usarse con un propósito análogo
![[Pasted image 20261020183814.png|525]]
- Se puede emplear un array de puertas OR de 2 entradas con un terminal común
![[Pasted image 20261020183905.png|342]]

**Bus**
- Un bus en el que cada componente vuelca datos restringiendo que cada componente solo vuelque datos por turnos.
- Conceptualmente similar a un multiplexor vectorial
![[Pasted image 20261020184125.png|226]]

**ROM**
- Memoria no volátil de solo lectura que almacena un conjunto de vectores de bits de la misma anchura, e identifica a cada dato mediante un número binario
![[Pasted image 20261020184447.png|421]]
- El primer nivel equivale a un decodificador
	* Una ROM ${}4\times 8{}$ almacena 4 bytes (${}2^{2}{}$) datos de 8 bits

- Una ROM ${}2^{k}\times n{}$ puede implementar ${}n{}$ FC de ${}k{}$ variables almacenando (programando) en ella directamente las tablas de verdad. Puede implementar cualquier función de conmutación
	* En un multiplexor también se pueden implementar otras funciones de conmutación usando las entradas de la función como entradas de control y las salidas como entradas de datos


**Sumador**
- Suma dos números binarios de la misma anchura.
![[Pasted image 20261020192042.png|442]]
- La entrada y salida se dan en vectores de bits, "mágicamente".
- En la implementación se conectan sumadores de 2 bits en array (full adder), y cada módulo pasa su acarreo al siguiente
![[Pasted image 20261020192358.png|383]]
- La implementación directa sale de la tabla de verdad

- El desbordamiento es diferente en función de la codificación:
	* En binario puro, si hay acarreo hay desbordamiento
	* En C2 el desbordamiento se detecta comprobando la coherencia de los signos con un bit de desbordamiento. Se puede detectar con una puerta XOR detectando si la entrada de acarredo de cada FA es distinta de su salida

- Encadenando las señales de acarreo se pueden construir sumadores de más anchura. En otro caso usualmente se prescinde de las señales de acarreos 
- NOTA: Todas las salidas tienen que estar conectadas en los circuitos combinacionales y secuenciales. Las salidas se "desconectan" con un punto.


**Restador**
- Resta dos números binarios de la misma anchura
![[Pasted image 20261020193326.png|441]]
- Se implementan de forma análoga que los sumadores
- El desbordamiento se detecta de forma distinta en binario puro y en C2:
	* En binario puro ${}b_{0}{}$ indica si se produce desbordamiento
	* En C2 se comprueba la coherencia de los resultados, empleando también puertas XOR, usando exactamente el mismo método que para el sumador
- 
- Se puede implementar un restador usando sumadores invirtiendo los bits (negadores en las entradas del sustraendo) y añadiento 1 al borrow (es decir, negándolo a su entrada y salida ya que esencialmente se está pasando a C2), ya que la resta es el opuesto de la suma. El desbordamiento es el mismo.
‌	![[Pasted image 20261020194119.png|436]]

**Comparador con constante**
**Otro comparador**
en casa

**Comparador de magnitud**
- Compara dos números binarios sin signo
![[Pasted image 20261022181419.png|447]]
- Se puede implementar con un restador, añadiendo un comparador con la constante en la salida del restador. Por tanto, se puede implementar también con un restador

**Extensor de signo**
- Extiende el signo de un número binario según la codificación indicada
![[Pasted image 20261022181853.png|404]]
- Se puede implementar con un multiplexor y una serie de buses


**Desplazador lógico**
- Desplaza un vector de bits ${}N{}$ posiciones en un cierto sentido añadiendo ceros por el otro extremo
![[Pasted image 20261022182707.png|486]]
- Se puede implementar con multiplexores en array


**Desplazador aritmético**
- Desplaza un vector de bits ${}N{}$ posiciones a la derecha manteniendo el bit de signo
![[Pasted image 20261022183054.png|523]]
- Se implementa de forma similar al desplazador lógico, propagando el bit de signo en lugar de 0

**Desplazador de barril**
- Desplaza un vector de bits un número de posiciones variable indicado a través de una señal de control
![[Pasted image 20261022183227.png|440]]
- Se implementa colocando una serie de desplazadores en serie


**ALU**
- Realiza múltiples operaciones de dos operandos
![[Pasted image 20261022183751.png|409]]
- Para su implementación, para las sumas y restas se usa un sumador/restador. En la parte lógica se implementa un multiplexor y puertas lógicas que correspondan con su tabla de verdad.
	* Las operaciones aritméticas y las lógicas se realizan en paralelo

- La ALU puede usartse para comparar números
	* Basta con restar los operandos y comprobar el estado de los flags

**Aspectos tecnológicos**
- Se calcula el coste y el retardo de forma igual a las puertas lógicas (tema 3)
	* En caso de que se concatenen varios módulos, el retardo depende de la disposición de los módulos, no es una simple multiplicación del retardo de un módulo por el número de módulos

- No es prioritario aprenderse las puertas que componen los módulos básicos
- La incertidumbre de un sumador es muy grande, y los bits se estabilizan de LSB a MSB (por último el ${}c_{0}{}$). Hasta que termine la incertidumbre el resultado es incoherente
---

## 5. Especificación de sistemas secuenciales síncronos
---
**Definiciones**
- En un sistema secuencial la salida depende de todos los valores de la entrada hasta ese instante incluido${}\implies z(t_{i})=f(x([0,t_{i}])) \ \forall x(t_{i}) \in E, z(t_{i})\in S{}$
- Estado: clase de equivalencia formada por todas las secuencias de valores de entrada que producen una misma salida actual y futura

**Especificación basada en estados**
- Especificaión del dominio ${}E\equiv{}$ Conjunto discreto de valores que puede tomar la entrada
- Especificaión del codominio ${}S\equiv{}$ Conjunto discreto de valores que puede tomar la salida
- Especificaión del conjunto de estados ${}Q\equiv{}$ Conjunto discreto de estados en los que puede estar el sistema
- Función de transición de estados ${}g:Q\times E\to Q\equiv{}$ Define la entrada siguiente para cada par
- Función de salida ${}h:Q\times E\to S \equiv{}$ Define la salida del sistema para cada par

**Diagrama de estados**
- Cada estado se representa por un nodo 
- Cada transición de estado se representa por un arco dirigido y etiquetado
	* Cada arco une el estado inicial con el final
	* La etiqueta indica la entrada y la salida

**Especificación binaria**
- La entrada es un vector de ${}n{}$ bits  ${}|\ 2^{n}\geq \left| E \right|\Leftrightarrow n\geq \log_{2}(\left| E \right|){}$
- La salida es un vector de ${}m{}$ bits  ${}|\ 2^{n}\geq \left| S \right|\Leftrightarrow n\geq \log_{2}(\left| S \right|){}$
- El estado es un vector de ${}p{}$ bits ${}|\ 2^{n}\geq \left| Q \right|\Leftrightarrow n\geq \log_{2}(\left| Q \right|){}$
- Función de transición de estados: ${}p{}$ FC de ${}p+n{}$ variables
- Función de salida: ${}m{}$ FC de ${}p+n{}$ variables

**Sistema secuencial síncrono**
- Solo afecta al estado el valor existente en cada uno de los flancos de subida del reloj

**Concepto de registro de estado**
- En cada flanco de subida carga un nuevo valor de entrada y lo conserva. Almacena el estado del sistema
‌	![[Pasted image 20261029183728.png|132]]

**Máquina de Mealy**
- La salida en todo momento depende del estado en que se encuentra el sistema y del valor de la entrada en ese instante
	* Función de salida: ${}h:Q\times E\to S{}$
![[Pasted image 20261201182229.png|257]]
![[Pasted image 20261029184241.png|438]]

**Máquina de Moore**
- Caso particular en que la salida en todo momento depende exclusivamente del estado en el que se encuentra el sistema
	* Función de salida: ${}h:Q\to S{}$
![[Pasted image 20261201182255.png|279]]
![[Pasted image 20261029184258.png|446]]

---

## 6. Diseño de sistemas secuenciales síncronos
---
**Biestables**
- Un biestable es un dispositivo electrónico capaz de almacenar físicamente un bit de información
- Biestable SR asíncrono:
‌	![[Pasted image 20261114142512.png|350]]

**Biestable SR síncrono por nivel**
- Dispone de una señal para habilitar el cambio de estado
![[Pasted image 20261114142644.png|436]]
- Se diseña añadiendo lógica a un biestable SR asíncrono
‌	![[Pasted image 20261114142819.png|380]]

**Biestable D síncrono por nivel**
- Tiene una única entrada para indicar el estado al que cambiar
![[Pasted image 20261114143108.png]]
- Se diseña añadiendo lógica a un latch SR
![[Pasted image 20261114143154.png|429]]

**Biestable D síncrono por flanco**
- Solo se habilita para cambiar de estado en el flanco de la subida del reloj
![[Pasted image 20261114143559.png|440]]
**Diseño con biestables D**
- Este método de diseño sigue un modelo de temporización síncrona por flanco de reloj global
	1. El sistema realiza los cambios secuencialmetne
	2. Los resultados de un ciclo se usan como parámetros en el siguiente
	3. Las fronteras del ciclo están delimitadas por los flancos de subida del reloj
- Al comienzo del ciclo, el sistema actualiza a la vez todos los biestables, lo que causa cambios en las entradas de lógica combinacional, causando así quie cambien las salidas haciendo que se cambie de estado 

**Aspectos tecnológicos**
- Las salidas solo cambian en respuesta al flanco del reloj. Los cambios de la entrada no afectan a la salida
- Para que un sistema secuencial funcione correctamente, el tiempo de ciclo del reloj tiene que ser mayor que el retardo del camino crítico
---

## 7. Módulos secuenciales básicos
---
**Registro**
- En cada ciclo, carga un nuevo valor de su entrada
![[Pasted image 20261119181333.png|470]]
- Se implementa utilizando 𝑛 −1 biestables en paralelo con multiplexores con la señal de control siendo ${}ld{}$, una entrada ${}x{}$ y otra ${}q{}$

- En cada ciclo, según se indique, carga un nuevo valor de su entrada o conserva el almacenado. Si la habilitación de carga es 1, el estado entra
	* La señal clear/reset es asíncrona y la habilitación de carga es síncrona

**Contador**
- En cada ciclo, conserva o incrementa el valor almacenado
![[Pasted image 20261119181716.png|520]]
- Se puede implementar con un biestable tipo D que tiene en su entrada un sumador alimentado por la salida del biestable, 0 y ${}ce{}$ como acarreo. La señal de desbordamiento es ${}tc{}$
	* Los full adders son muy redundantes, se sustituyen por Half Adders
‌	‌![[Pasted image 20261119182231.png|386]]
- Encadenando ${}tc{}$ y ${}ce{}$ en cascada se pueden construir contadores de mayor anchura
![[Pasted image 20261119182424.png|411]]
- Se pueden usar para dividir la frecuencia de reloj, ya que ${}q_{0}{}$ cambia cada pulso, ${}q_{1}{}$ cada dos pulsos, etc, por lo que ${}fq_{n}=\frac{f}{2^{n}}{}$

**Registro contador**
- En cada ciclo carga, incrementa o conserva el valor almacenado
![[Pasted image 20261119182817.png|474]]

- Se implementa usando un HA que alimenta a un multiplexor y ese a un biestable D
	* Un ejemplo del uso de este módulo es un contador de módulo arbitrario
![[Pasted image 20261119183125.png|343]]

**Temporizador**
- Cada intervalo ${}T{}$ correspondiente a ${}N{}$ ciclos de reloj activa un flag. ${}N=T / t_{clk}=T*f_{clk}{}$ 

**Registro de desplazamiento**
- En cada ciclo carga un nuevo valor, lo conserva o lo desplaza 1 bit
![[Pasted image 20261119183615.png|454]]
- Implementación:
![[Pasted image 20261119183646.png|278]]

**Conversor paralelo/serie**
- Recibe palabras de ${}n{}$ bits en paralelo y transforma cada una de ellas en una trama de ${}n{}$ bits en serie
	* Pueden ser MSB-first o LSB-first
![[Pasted image 20261119184043.png|576]]
- Desplazan bits y los guardan en registros
	* Se implementan con un desplazador y un contador. En este ejemplo se puede simplemente usar tc al indicar el fin de la cuenta
![[Pasted image 20261119184209.png|413]]

**Banco de registros**
- Array de registros con interfaz común
	* Identifica cada registro mediante un número binario
![[Pasted image 20261119184447.png|593]]
- Nos permite leer dos operandos y escribir 1
	* Se implementa con registros en serie y con una señal de reloj común
![[Pasted image 20261119184811.png|500]]


**RAM**
- Memoria volátil de lectura/escritura que alm,acena un conjunto de vectores de vits de la misma anchura e identifica a cada uno en binario
![[Pasted image 20261124182326.png|425]]

- Tipos de memoria RAM
	* SRAM: Cada bit se almacena en un latch y no requiere refresco
	* DRAM: Cada bit se almacena en un condensador, volátil
	* SDRAM: DRAM con interfaz síncrona
	* DDR: DRAM con interfaz de lectura/escritura síncrona a doble flanco

**Observaciones**
- En la especificación de sistemas síncronos es importante codificar adecuadamente los estados. Tener en cuenta que el interruptor on/off en especificación a alto nivel puede corresponderse con el clear
- Para entradas que nos son indiferentes marcamos con x
---

## 8. Rutas de datos y controladores
---
**Estructura**
- Los sistemas secuenciales complejos se especifican usando un controlador y una ruta de datos
![[Pasted image 20261126180815.png|512]]
- Las rutas de datos están compuestas por módulos secuenciales y combinacionales. Asimismo existen
	1) Señales de control

**Modelo de cómputo**
- Se pueden ejecutar instrucciones en paralelo, optimizando así los circuitos
-  La ruta de datos se diseña para que pyeda efectuar una serie de transferencias entre sus registros
	* El valor de las señales de control determina cual o cuales efectúa
	* En los módulos secuenciales, se debe especificar la entrada. Un 0 mantiene el estado y un 1 cambia el estado, por lo que un DC es comportamiento indefinido

- El controlador secuencia las transferencias para efectuar un algoritmo
	* Las rutas de datos restringen la posibilidad de realizar operaciones en paralelo

**Metodología de diseño de un algoritmo**
- Se emplea la metodología RLT (Register Transfer Level)
	1) Se especifica la funcionalidad
	2) Se dieña la ruta de datos
	3) Se reformula el algoritmo como transferencias entre registros
	4) Se diseña y optimiza el controlador
	* Todos los circuitos tienen una señal de inicio y otra de fin
	* Se emplean multiplexores para elegir entre las distintas condiciones en los registros

**Implementación del controlador**
- Especificar siempre la comprobación de finalización del circuito
	* Se especifica el algoritmo como una función de salida y de transición de estados
	* Prestar atención a la especificación de bajo nivel de las X en la función de transición de estados
- Para cambiar de estado se emplea una ROM, y es común la implementación con un biestable o registro. Los estados se codifican como direcciones de memoria
- El tiempo de cálculo de un controlador son sus ciclos de inicialización mas las iteraciones del bucle y lo que tarda cada iteración. Este tiempo de cálculo determina la frecuencia máxima a la que puede operar el circuito${}f_{clk}\leq\dfrac{1}{t_{clk}}{}$
---


