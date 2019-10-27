## Del libro de Mancilla, pág.60 convertir los ejercicos desde el 3.7 al 3.15 en Miniespecificaciones.

**Ejemplo 3.7 Cálculo del área de un triangulo**

Diseñar un algoritmo para calcular el área de un triangulo.

Inicio
 
//Declaración de Variable

b,h,area,[0-n]

//Inicialización de Variable

b<-0

h<-0

area<-0

//Ingreso de datos

<<"Ingresar el valor de la base del Triangulo:"

>>b

<<"Ingresar el valor de la altura del Triangulo:"

>>h

//Proceso

area<-(b*h)/2

//Salida

<<"El área del triangulo es: "+area

Fin.

**Ejemplo 3.8 Calculo de la longitud de una circunferencia de radio r**

Diseñe un algoritmo para calcular la longitud de una circunferencia de radio r.

Inicio

//Declaracion de Variables

Pi,radio,L,d[0-n]

//Inicialización de variables

Pi<-0

radio<-0

L<-00

Ingreso de Datos 

<<"Ingrese el valor del radio de la circunferencia:"

>>radio

//Proceso

L<-(2*Pi*radio)

//Salida

<<"La longitud de la circunferencia es:" +L

Fin.

**Ejemplo 3.9 Cálculo del volumen de un cono**

Diseñar un algoritmo para calcular el volumen de un cono teniendo como
datos de entrada la generatriz (g) del cono y su radio (r).

Inicio
//Declaracion de Variables

Pi,rad,h,Vol,d[0-n]

//Inicializacion de Variable

Pi<-0

rad<-0

h<-0

Vol<-0

//Ingreso de Datos

<<"Ingresar el valor del radio del cono:"

>>rad

<<"Ingresar el valor de la altura del cono:"

>>h

//Proceso

h<-√g∗g − r∗r 

Vol<-(Pi*rad*h)/3

//Salida

<<"El volumen del cono es:" +Vol

