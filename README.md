# 📊 Métodos Numéricos

## Diagramas de Flujo y Seudocódigo

Este repositorio contiene los **diagramas de flujo y seudocódigos** de
tres métodos numéricos utilizados para encontrar raíces de funciones
reales.

## Métodos incluidos

1. Newton-Raphson
2. Newton-Raphson Modificado (raíces múltiples)
3. Método de Falsa Posición (Regula Falsi)

---

# 1️⃣ Método de Newton-Raphson

## Fórmula

$$
x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}
$$

## Diagrama de Flujo

```mermaid
flowchart TD
    A((Inicio)) --> B[Leer f, df, x0, e, Nmax]
    B --> C{f y df continuas?}
    C -- No --> C1[Error continuidad]
    C1 --> Z((Fin))
    C -- Si --> D["k=0, error=&infin;, x=x0"]
    D --> E{"error &gt; e AND k &lt; Nmax?"}
    E -- No --> S[Ir a salida]
    E -- Si --> F["fx = f&#40;x&#41;"]
    F --> G["dfx = df&#40;x&#41;"]
    G --> H{dfx = 0?}
    H -- Si --> H1[Error derivada cero]
    H1 --> Z
    H -- No --> I[xn = x - fx/dfx]
    I --> J[raiz = xn]
    J --> K{xn != 0?}
    K -- Si --> L["error = &#124;xn-x&#124; / &#124;xn&#124;"]
    K -- No --> M["error = &#124;xn-x&#124;"]
    L --> N["fc = f&#40;xn&#41;"]
    M --> N
    N --> O{"&#124;fc&#124; &le; e?"}
    O -- Si --> S
    O -- No --> P[x = xn]
    P --> Q[k = k + 1]
    Q --> E
    S --> R{"error &le; e?"}
    R -- Si --> R1[Tolerancia alcanzada]
    R1 --> Z
    R -- No --> R2[Max iteraciones]
    R2 --> Z
```

## Seudocódigo

```
ALGORITMO NEWTON_RAPHSON

ENTRADA: f(x), f'(x), x0, e, Nmax

1  Leer f, f', x0, e, Nmax

2  Si f o f' no es continua cerca de x0
       Mostrar error
       Terminar

3  k = 0
   error = infinito
   x = x0

4  Mientras error > e y k < Nmax

       fx  = f(x)
       dfx = f'(x)

       Si dfx = 0
           Mostrar error
           Terminar

       xn = x - fx / dfx

       Si xn != 0
           error = |xn - x| / |xn|
       Sino
           error = |xn - x|

       Si |f(xn)| <= e
           salir

       x = xn
       k = k + 1

5  Mostrar resultado
```

---

# 2️⃣ Newton-Raphson Modificado (Raíces Múltiples)

## Fórmula

$$
x_{n+1} = x_n - \frac{f(x_n)\,f'(x_n)}{[f'(x_n)]^2 - f(x_n)\,f''(x_n)}
$$

## Diagrama de Flujo

```mermaid
flowchart TD
    A((Inicio)) --> B[Leer f, df, d2f, x0, e, Nmax]
    B --> C{Funciones continuas?}
    C -- No --> C1[Error continuidad]
    C1 --> Z((Fin))
    C -- Si --> D["k=0, error=&infin;, x=x0"]
    D --> E{"error &gt; e AND k &lt; Nmax?"}
    E -- No --> S[Ir a salida]
    E -- Si --> F["fx = f&#40;x&#41;"]
    F --> G["dfx = df&#40;x&#41;"]
    G --> H["d2fx = d2f&#40;x&#41;"]
    H --> I["den = dfx&sup2; - fx&middot;d2fx"]
    I --> J{den = 0?}
    J -- Si --> J1[Error denominador]
    J1 --> Z
    J -- No --> K["xn = x - &#40;fx&middot;dfx&#41;/den"]
    K --> L[raiz = xn]
    L --> M{xn != 0?}
    M -- Si --> N["error = &#124;xn-x&#124; / &#124;xn&#124;"]
    M -- No --> O["error = &#124;xn-x&#124;"]
    N --> P["fc = f&#40;xn&#41;"]
    O --> P
    P --> Q{"&#124;fc&#124; &le; e?"}
    Q -- Si --> S
    Q -- No --> R[x = xn]
    R --> T[k = k + 1]
    T --> E
    S --> U{"error &le; e?"}
    U -- Si --> U1[Tolerancia alcanzada]
    U1 --> Z
    U -- No --> U2[Max iteraciones]
    U2 --> Z
```

## Seudocódigo

```
ALGORITMO NEWTON_MODIFICADO

ENTRADA: f, f', f'', x0, e, Nmax

1  Leer datos

2  Verificar continuidad

3  k = 0
   error = infinito
   x = x0

4  Mientras error > e y k < Nmax

       fx   = f(x)
       dfx  = f'(x)
       d2fx = f''(x)

       den = dfx^2 - fx * d2fx

       Si den = 0
           Error

       xn = x - (fx * dfx) / den

       Calcular error

       Si |f(xn)| <= e
           salir

       x = xn
       k = k + 1

5  Mostrar resultado
```

---

# 3️⃣ Método de Falsa Posición

## Fórmula

$$
c = \frac{a\,f(b) - b\,f(a)}{f(b) - f(a)}
$$

## Diagrama de Flujo

```mermaid
flowchart TD
    A((Inicio)) --> B[Leer f, a, b, e, Nmax]
    B --> C{f continua en intervalo?}
    C -- No --> C1[Error continuidad]
    C1 --> Z((Fin))
    C -- Si --> D["fa = f&#40;a&#41;"]
    D --> E["fb = f&#40;b&#41;"]
    E --> F{"fa&middot;fb &lt; 0?"}
    F -- No --> F1[Error Bolzano]
    F1 --> Z
    F -- Si --> G["k=0, error=&infin;"]
    G --> H{"error &gt; e AND k &lt; Nmax?"}
    H -- No --> S[Ir a salida]
    H -- Si --> I["c = &#40;a&middot;fb - b&middot;fa&#41; / &#40;fb - fa&#41;"]
    I --> J["fc = f&#40;c&#41;"]
    J --> K[raiz = c]
    K --> L{c != 0?}
    L -- Si --> M["error = &#124;b-a&#124; / &#124;c&#124;"]
    L -- No --> N["error = &#124;b-a&#124;"]
    M --> O{"&#124;fc&#124; &le; e?"}
    N --> O
    O -- Si --> S
    O -- No --> P{"fa&middot;fc &lt; 0?"}
    P -- Si --> Q[b = c]
    Q --> R[fb = fc]
    P -- No --> T[a = c]
    T --> U[fa = fc]
    R --> V[k = k + 1]
    U --> V
    V --> H
    S --> W{"error &le; e?"}
    W -- Si --> W1[Tolerancia alcanzada]
    W1 --> Z
    W -- No --> W2[Max iteraciones]
    W2 --> Z
```

## Seudocódigo

```
ALGORITMO FALSA_POSICION

ENTRADA: f, a, b, e, Nmax

1  Leer datos

2  Verificar continuidad

3  fa = f(a)
   fb = f(b)

4  Si fa * fb >= 0
       Error Bolzano

5  k = 0
   error = infinito

6  Mientras error > e y k < Nmax

       c  = (a*fb - b*fa) / (fb - fa)
       fc = f(c)

       Calcular error

       Si |fc| <= e
           salir

       Si fa * fc < 0
           b = c
       Sino
           a = c

       k = k + 1

7  Mostrar resultado
```
