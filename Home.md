Bienvenido nuestro proyecto el Compilador BOA. Este proyecto consiste en un traductor de lenguaje, es decir, la entrada es un lenguaje de programación creado por los estudiantes y la salida es en lenguaje java. El traductor consta de cuatro fases:  

1. Análasis Léxico (con flex)  

2. Análisis Sintáctico (con bison)  

3. Análisis Semántico (con flex y bison)  

4. Generación de Código

# Gramática Libre de Contexto

Esta es la gramática empleada para crear el traductor de lenguaje.

PROGRAMA → LINEASCODIGO  MACRO  | LINEASCODIGO

MACRO → define id_macro  VALOR  MACRO  | ε

LINEASCODIGO → LINEACODIGO |  ε 

LINEACODIGO → LINEACODIGO LINEA  |  LINEA

LINEA → CREARVARIABLE ; | CAMBIARVALOR ; | BUCLECONDICION

VALOR → entero | decimal | string | booleano | flotante

CREARVARIABLE → TIPODATO constante | TIPODATO constante ASIGNARVALOR

TIPODATO → t_entero  |  t_decimal  | t_booleano | t_string | t_flotante

ASIGNARVALOR → asignador ARITMETICO | asignador VALOR | asignador constante

ARITMETICO → OPCOMUN | OPCOMUN OPCOMPLEMENTO

OPCOMUN → VALOR TIPOOPR VALOR | VALOR TIPOOPR constante 
			| constante TIPOOPR VALOR | constante TIPOOPR constante

TIPOOPR → suma | resta | multiplicación | división 

OPRCOMPLEMENTO → OPRCOMPLEMENTO OPRCOM | OPRCOM 

OPRCOM → TIPOOPR VALOR | TIPOOPR constante

CAMBVARIABLE → constante INDIS

INDIS → aumentar | disminuir

CAMBIARVALOR → constante asigandor CAMBVALOR

CAMBVALOR →   VALOR  | ARITMETICO | constante

BUCLECONDICION  → CONDICIONIF | BUCLEFOR | BUCLEWHILE

CONDICIONIF →  CONDICIONSI | CONDICIONSI CONDICIONNO 
			| CONDICIONSI CONDICIONESSINO CONDICIONNO

CONDICIONSI →  if (CONDICION) [ LINEASCODIGO ]  

CONDICION → VALOR CONDICIONAL VALOR | VALOR CONDICIONAL constante 
			| constante CONDICIONAL VALOR 
			| constante CONDICIONAL constante

CONDICIONAL → mayor | menor | igual | diferente

CONDICIONNO → else [ LINEASCODIGO ] 

CONDICIONESSINO → CONDICIONESSINO CONDICIONSINO | CONDICIONSINO

CONDICIONSINO → elif (CONDICION) [ LINEASCODIGO ]

BUCLEFOR → for ( INICIAFOR; CONDICION; CAMBVARIABLE) [ LINEASCODIGO ]

INICIAFOR → TIPODATO constante ASIGNARVALOR

BUCLEWHILE → while ( CONDICION ) [ LINEASCODIGO ]  