# PARRAFOS


Fui a comprar pan. 
Llegue a casa.

Fui a comprar pan.  Llegue a casa.

Fui a comprar pan. 

Llegue a casa.

Para separar 2 parrafos o textos es necesario dejar 1 linea vacia. 

# TEXTPS

**NEGRITA**

*CURSIVA*

***NEGRITA Y CURSIVA***

~~Texto tachado~~

# LINEAS

--- 
*** 
___ 

Basicamente --- == *** == ___ 

# LISTAS
+ Elemento 1 
* Elemento 2 
- Elemento 3
	- Sub-elemento 3.1
	+ Sub-elemento 3.2
	* Sub-sub-elemento 3.2.1 


Ecribir - , * o - luego de un texto crea una lista. Para hacer una sublista solo hace falta precionar tab.

Si es necesario enumerar se puede hacer N. 

1. Elemento
2. Elemento
	1. Elemento
3.  Elemento


# ENLACES
Para crear un enlace con solo la url 
<https://google.com>

Si se necesita nombre en vez de mostrar el link
[Google](https://google.com)

Para linkear con otros markdown se utilizan dobles corchetes o simplemente poniendo el nombre del archivo, el primero no funciona a la hora de cambiarle el nombre:
[[Practicando markdown enlace]]
[Enlace](<Practicando markdown enlace.md>)

# IMAGENES
Es lo mismo que un enalce pero con ! al incio y entre [] va el texto de cuando no carga la img
![ACA VA EL TEXTO EXPLICATIVO CUANDO NO CARGA LA IMG](https://img.magnific.com/foto-gratis/closeup-foto-hermosa-mariposa-texturas-interesantes-flor-petalos-naranja_181624-7640.jpg?semt=ais_hybrid&w=740&q=80)

# CITADOS
Sinceramente no se para que se utilizarian. Son tabs visilbes pero con una barra, mientras mas > mas se va a la izquierda.

Va por niveles, cada cita con mas > se mete dentro de la cita anterior

> Cita 1
> > Cita 2
>>> Cita 3
>>>>>>>>>>>>>>>>>>>>>>  Cita lejana


# CODIGO
	Markdown tambien permite correr codigo si precionas tab, este no se puede ver pero se ejecuta correctamente (NO TODOS LOS TIPOS DE CODIGO FUNCIONAN). Ejemplo de texto en rojo.

<html>
<head>
<title>Ejemplo</title>
</head>
<body>
<p style="text-align: center; color: red;">Este texto estará centrado
y en rojo.</p>

</body>
</html>

# Tablas

Se pueden crear tablas siguiendo el siguiente formato:
Es obligatorio los --- y no es necesario definir cada fila, las rellana automaticamente


| Encabezado 1 | Encabezado 2 | Encabezado 3 | 
| ------------ | ------------ | ------------ |
| Dato 1 | DATO 2 |
| Dato 2 | DATO 3 |
| Dato 3 | DATO 4 |

Tambien se puede centrar, mover a la izquierda o derecha con los :

| Izquierda | Centrado | Derecha |
| :--- | :---: | ---: |
| Dato 1 | DATO 2 | DATO 3 |


# TAREAS

Son una lista pero con un check

- [x] Tarea 1 
- [ ] Tarea 2
	- [ ] Sub Tarea 1
- [ ] Tarea 3


# LaTeX

Si empezas  y cerras con doble $ se pueden escribir formulas siguendo un formato
$$
\left\lceil
\left(
\frac{\frac{tic \cdot 2}{1+(fes-1)\cdot sef}}{\frac{bi}{m}}
+ mat
\right)
\cdot
\left(
\left\lfloor \frac{bi}{ncc} \right\rfloor \cdot acu + 0
\right)
+
\frac{
\frac{bi}{ncc}
-
\frac{\left\lfloor \frac{bi}{ncc} \right\rfloor \cdot acu}{na}
}{r}
\right\rceil
$$


# CODIGO
Se pueden hacer graficos e incluso ejecutar codigo. 

Se necesita hacer un bloque de codigo, explicar lenguaje y escribir adentro. Sirve tanto para graficos como para codigo.

Diagrama de flujo:

``` mermaid
flowchart TD
	A[INICIO] --> B(¿Esta logeado?)
	B --->|SI| C[PANTALLA PRINCIPAL]
	B --->|NO| D[JODETE]
```


Mi programita
```python
import math

  

def Formula():

    tic = float(input("inserte el tiempo de cremimiento de la planta: "))

    fes = float(input("insterte la fertilidad del suelo: "))

    sef = float(input("inserte la sensibilidad a la fertilidad de la planta: "))

    r = float(input("inserte el rendimiento de cosecha que da la planta: "))

    na = float(input("inserte la nutricion del alimento crudo que da la planta: "))

    ncc = float(input("inserte la nutricion de la comida que usted va a cocinar: "))

    acu = float(input("inserte la cantidad de comida que va usar para cocinar la comida: "))

    mat = float(input("inserte un margen de tiempo por seguridad que en dias: "))

    mac = float(input("inserte un margen de casiillas por seguridad: "))

    A_SoloCrudo_lista = []

    A_SoloCocinado_lista = []

    A_mix_lita = []

  

    while True:

        bi = float(input("Ingrese el valor de la barra de hambre del inidividuo (Si preciona 0 dejara de añadir barras de hambres): "))

        m = float(input("ingrese los multiplicadores que tenga en el food consuption siempre y cuando sean mediamente estables (Si preciona 0 dejara de añadir barras de hambres): "))

        if bi == 0 or m == 0:

            break  

  

        A_SoloCrudo= math.ceil((((((tic*2)/(1+(fes-1)*sef)/(bi/m)))+mat)*(math.ceil(bi/na)))/r)

        A_SoloCocinado = math.ceil((((((tic*2)/(1+(fes-1)*sef)/(bi/m)))+mat)*(acu*(math.ceil(bi/ncc))))/r)

        if min(ncc, bi - ncc >= na * acu):

            A_mix = math.ceil(((((tic*2)/(1+(fes-1)*sef)/(bi/m)))+mat)*(math.floor(bi/ncc)*acu+1)+((bi/ncc)-(math.floor(bi/ncc)*acu)/na)/r)

        else:

            A_mix = math.ceil(((((tic*2)/(1+(fes-1)*sef)/(bi/m)))+mat)*(math.floor(bi/ncc)*acu+0)+((bi/ncc)-(math.floor(bi/ncc)*acu)/na)/r)

  

        A_SoloCrudo_lista.append(A_SoloCrudo)

        A_SoloCocinado_lista.append(A_SoloCocinado)

        A_mix_lita.append(A_mix)

    return print("[", mac+sum(A_SoloCrudo_lista)," Solo crudo]", " [",mac+sum(A_SoloCocinado_lista)," Solo cocinando]","[", mac+sum(A_mix_lita)," Con mix]")

  

Formula()
```
