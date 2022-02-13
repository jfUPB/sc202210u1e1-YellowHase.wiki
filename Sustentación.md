//Pantalla en negro al presionar F, pantalla en blanco al presionar C

namespace ConsoleApp1
{
   
    class Program
    {
        static int Inicio = 16384;     
        static int Final = 24575;
        static int Actual = 0;

      
        static void Main(string[] args)
        {
            while (true)
            {
                Actual = Inicio;
                    if (RAM[24576] == 70) {
                    while (Actual <= Final)
                    {
                        Actual = -1;
                        Actual++;

                    }

                }
                if (RAM[24576] == 67)
                {
                    while (Actual <= Final)
                    {
                        Actual = 0;
                        Actual++;

                    }

                }

            }


                    
        }
    }
}

## //Correspondencia de instrucciones

## //Las líneas corresponden a el orden en la ROM del emulador.

## static int Inicio = 16384  > Líneas 0 a la 3: 

@16384

D=A

@1 

M=D

Se guarda el valor inicial de la pantalla en la posición 1.

***

## static int Final = 24575 > Líneas 4 a la 7:

@1

D=M

@2
 
M=D

En la posición 2 se irá guardando el valor final de la pantalla.

***

##  if (RAM[24576] == 70) > Líneas 8 a la 19:

@70

D=A

@3

M=D

@3

D=M

@24576 

A=M

M=D-A

M;JGT

@34

M;JEQ

Se verifica que el valor guardado en la posición 24576 sea 70, si no lo es se continuará con el ciclo, si lo es, se saldrá del ciclo.

***

## while (Actual <= Final) > Líneas 46 a la 51:

@24575

D=M

@20

D;JLT

@38

D;JEQ

El ciclo de "pintar" no se detiene hasta que se llegue al final de la pantalla, ósea hasta que la posición 24575 tenga el valor de -1.

***

##  Actual = -1;
##  Actual++;  > Líneas 38 a la 45:

@5

D;JGT

D=D-A

@2

A=M

M=-1

@2

M=M+1

Ciclo de pintado donde se la va sumando una unidad al valor que está en la posición 2, paralelamente se agrega un -1 en la posición de memoria de este mismo valor, hasta llegar al final de la pantalla.

***

##  if (RAM[24576] == 67) > Líneas 20 a la 33:

@67

D=A

@3

M=D

@24576

A=M

M=D-A

D=M

@20

D;JLT

@20

D;JGT

@55

D;JEQ

Se guarda el valor 67 en la posición 3, se resta con el valor que haya en la posición 24576, si da 0 se sale del ciclo, si no, 

***

##  while (Actual <= Final) > Líneas 72 a la 75:

@24575

D=M

@66

D;JLT

Se continúa en el ciclo mientras el valor de la posición 24575 sea menor a 0.

***

##  Actual = 0;
##  Actual++;   > Líneas 59 a la 71:

@5

D;JGT

@16384

M=0

D=A

@2

M=D

D=D-A

@2
 
A=M

M=0

@2

M=M+1

Ciclo en el que todas las posiciones a partir de 16384 se igualan a 0.



