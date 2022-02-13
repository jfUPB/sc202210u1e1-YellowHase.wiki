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

***

## static int Final = 24575 > Líneas 4 a la 7:

@1

D=M

@2
 
M=D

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

***

## while (Actual <= Final) > Líneas 46 a la 51:

@24575

D=M

@20

D;JLT

@38

D;JEQ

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

***

##  while (Actual <= Final) > Líneas 72 a la 75:

@24575

D=M

@66

D;JLT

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





