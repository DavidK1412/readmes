# 📊 Metodos Numericos
## Diagramas de Flujo y Seudocodigo

Este repositorio contiene los **diagramas de flujo y seudocodigos** de tres metodos numericos para encontrar raices de funciones reales.

## Metodos incluidos
1. Newton-Raphson
2. Newton-Raphson Modificado (raices multiples)
3. Falsa Posicion (Regula Falsi)

---

# 1) Metodo de Newton-Raphson

## Formula
$$
x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}
$$

## Diagrama de flujo (Mermaid)

```mermaid
flowchart TD;
A((Inicio)) --> B[Leer f df x0 e Nmax];
B --> C{Continuidad};
C -- No --> C1[Error continuidad];
C1 --> Z((Fin));
C -- Si --> D[Init k 0 error inf x x0];
D --> E{Condicion};
E -- No --> S[Salida];
E -- Si --> F[fx f de x];
F --> G[dfx df de x];
G --> H{dfx cero};
H -- Si --> H1[Error derivada cero];
H1 --> Z;
H -- No --> I[xn x menos fx sobre dfx];
I --> J[raiz xn];
J --> K{xn no cero};
K -- Si --> L[error abs xn menos x sobre abs xn];
K -- No --> M[error abs xn menos x];
L --> N[fc f de xn];
M --> N;
N --> O{abs fc menor igual e};
O -- Si --> S;
O -- No --> P[x xn];
P --> Q[k k mas 1];
Q --> E;
S --> R{error menor igual e};
R -- Si --> R1[Tolerancia];
R1 --> Z;
R -- No --> R2[Nmax];
R2 --> Z;
```

## Seudocodigo
```text
ALGORITMO NEWTON_RAPHSON
ENTRADA: f(x), f'(x), x0, e, Nmax
SALIDA: raiz_aprox o mensajes

1 LEER f, f', x0, e, Nmax

2 SI f o f' NO ES CONTINUA cerca de x0 (segun info del usuario) ENTONCES
     ESCRIBIR "Error: continuidad"
     ESCRIBIR "Revise f, f' o x0"
     TERMINAR
  FIN SI

3 k <- 0
  error <- INFINITO
  x <- x0
  raiz_aprox <- x

4 MIENTRAS (error > e) Y (k < Nmax) HACER
     fx <- f(x)
     dfx <- f'(x)

     SI dfx = 0 ENTONCES
         ESCRIBIR "Error: derivada cero"
         ESCRIBIR "Revise x0 o cambie de metodo"
         TERMINAR
     FIN SI

     xn <- x - fx/dfx
     raiz_aprox <- xn

     SI xn <> 0 ENTONCES
         error <- ABS(xn - x) / ABS(xn)
     SINO
         error <- ABS(xn - x)
     FIN SI

     SI ABS(f(xn)) <= e ENTONCES
         ESCRIBIR "Se encontro cero aproximado"
         SALIR DEL BUCLE
     FIN SI

     x <- xn
     k <- k + 1
  FIN MIENTRAS

5 SI error <= e ENTONCES
     ESCRIBIR "Se alcanzo tolerancia"
     ESCRIBIR "Raiz aproximada:", raiz_aprox
  SINO
     ESCRIBIR "Se alcanzo Nmax"
     ESCRIBIR "Ultima raiz aproximada:", raiz_aprox
  FIN SI

6 DEVOLVER raiz_aprox
FIN
```

---

# 2) Newton-Raphson Modificado (Raices Multiples)

## Formula
$$
x_{n+1} = x_n - \frac{f(x_n) f'(x_n)}{(f'(x_n))^2 - f(x_n) f''(x_n)}
$$

## Diagrama de flujo (Mermaid)

```mermaid
flowchart TD;
A((Inicio)) --> B[Leer f df d2f x0 e Nmax];
B --> C{Continuidad};
C -- No --> C1[Error continuidad];
C1 --> Z((Fin));
C -- Si --> D[Init k 0 error inf x x0];
D --> E{Condicion};
E -- No --> S[Salida];
E -- Si --> F[fx f de x];
F --> G[dfx df de x];
G --> H[d2fx d2f de x];
H --> I[den dfx por dfx menos fx por d2fx];
I --> J{den cero};
J -- Si --> J1[Error denominador];
J1 --> Z;
J -- No --> K[xn x menos fx por dfx sobre den];
K --> L[raiz xn];
L --> M{xn no cero};
M -- Si --> N[error abs xn menos x sobre abs xn];
M -- No --> O[error abs xn menos x];
N --> P[fc f de xn];
O --> P;
P --> Q{abs fc menor igual e};
Q -- Si --> S;
Q -- No --> R[x xn];
R --> T[k k mas 1];
T --> E;
S --> U{error menor igual e};
U -- Si --> U1[Tolerancia];
U1 --> Z;
U -- No --> U2[Nmax];
U2 --> Z;
```

## Seudocodigo
```text
ALGORITMO NEWTON_MODIFICADO
ENTRADA: f, f', f'', x0, e, Nmax
SALIDA: raiz_aprox o mensajes

1 LEER f, f', f'', x0, e, Nmax

2 SI f o f' o f'' NO ES CONTINUA cerca de x0 (segun info del usuario) ENTONCES
     ESCRIBIR "Error: continuidad"
     ESCRIBIR "Revise funciones o x0"
     TERMINAR
  FIN SI

3 k <- 0
  error <- INFINITO
  x <- x0
  raiz_aprox <- x

4 MIENTRAS (error > e) Y (k < Nmax) HACER
     fx <- f(x)
     dfx <- f'(x)
     d2fx <- f''(x)

     den <- (dfx*dfx) - (fx*d2fx)

     SI den = 0 ENTONCES
         ESCRIBIR "Error: denominador cero"
         ESCRIBIR "Revise x0 o cambie de metodo"
         TERMINAR
     FIN SI

     xn <- x - (fx*dfx)/den
     raiz_aprox <- xn

     SI xn <> 0 ENTONCES
         error <- ABS(xn - x) / ABS(xn)
     SINO
         error <- ABS(xn - x)
     FIN SI

     SI ABS(f(xn)) <= e ENTONCES
         ESCRIBIR "Se encontro cero aproximado"
         SALIR DEL BUCLE
     FIN SI

     x <- xn
     k <- k + 1
  FIN MIENTRAS

5 SI error <= e ENTONCES
     ESCRIBIR "Se alcanzo tolerancia"
     ESCRIBIR "Raiz aproximada:", raiz_aprox
  SINO
     ESCRIBIR "Se alcanzo Nmax"
     ESCRIBIR "Ultima raiz aproximada:", raiz_aprox
  FIN SI

6 DEVOLVER raiz_aprox
FIN
```

---

# 3) Metodo de Falsa Posicion

## Formula
$$
c = \frac{a f(b) - b f(a)}{f(b) - f(a)}
$$

## Diagrama de flujo (Mermaid)
```mermaid
flowchart TD;
A((Inicio)) --> B[Leer f a b e Nmax];
B --> C{Continuidad};
C -- No --> C1[Error continuidad];
C1 --> Z((Fin));
C -- Si --> D[fa f de a];
D --> E[fb f de b];
E --> F{fa por fb menor cero};
F -- No --> F1[Error Bolzano];
F1 --> Z;
F -- Si --> G[Init k 0 error inf];
G --> H{Condicion};
H -- No --> S[Salida];
H -- Si --> I[c formula falsa posicion];
I --> J[fc f de c];
J --> K[raiz c];
K --> L{c no cero};
L -- Si --> M[error abs b menos a sobre abs c];
L -- No --> N[error abs b menos a];
M --> O{abs fc menor igual e};
N --> O;
O -- Si --> S;
O -- No --> P{fa por fc menor cero};
P -- Si --> Q[b c];
Q --> R[fb fc];
P -- No --> T[a c];
T --> U[fa fc];
R --> V[k k mas 1];
U --> V;
V --> H;
S --> W{error menor igual e};
W -- Si --> W1[Tolerancia];
W1 --> Z;
W -- No --> W2[Nmax];
W2 --> Z;
```

## Seudocodigo
```text
ALGORITMO FALSA_POSICION
ENTRADA: f, a, b, e, Nmax
SALIDA: raiz_aprox o mensajes

1 LEER f, a, b, e, Nmax

2 SI f NO ES CONTINUA en [a,b] (segun info del usuario) ENTONCES
     ESCRIBIR "Error: continuidad"
     ESCRIBIR "Revise f o el intervalo"
     TERMINAR
  FIN SI

3 fa <- f(a)
  fb <- f(b)

4 SI fa*fb >= 0 ENTONCES
     ESCRIBIR "Error: no cumple Bolzano"
     ESCRIBIR "Revise f o el intervalo"
     TERMINAR
  FIN SI

5 k <- 0
  error <- INFINITO
  raiz_aprox <- a

6 MIENTRAS (error > e) Y (k < Nmax) HACER
     c <- (a*fb - b*fa)/(fb - fa)
     fc <- f(c)
     raiz_aprox <- c

     SI c <> 0 ENTONCES
         error <- ABS(b - a) / ABS(c)
     SINO
         error <- ABS(b - a)
     FIN SI

     SI ABS(fc) <= e ENTONCES
         ESCRIBIR "Se encontro cero aproximado"
         SALIR DEL BUCLE
     FIN SI

     SI fa*fc < 0 ENTONCES
         b <- c
         fb <- fc
     SINO
         a <- c
         fa <- fc
     FIN SI

     k <- k + 1
  FIN MIENTRAS

7 SI error <= e ENTONCES
     ESCRIBIR "Se alcanzo tolerancia"
     ESCRIBIR "Raiz aproximada:", raiz_aprox
  SINO
     ESCRIBIR "Se alcanzo Nmax"
     ESCRIBIR "Ultima raiz aproximada:", raiz_aprox
  FIN SI

8 DEVOLVER raiz_aprox
FIN
```
