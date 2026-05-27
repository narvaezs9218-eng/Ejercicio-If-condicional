# Ejercicio-If-condicional

using System;

namespace HelloWorld
{
  class Program
  {
    static void Main(string[] args)
    {
    int x = 50;
    int y = 25;
    
    if (x > y )
    {
        Console.WriteLine(" x is greater that y "); }
    
    }
  }
}

//---------------------------------------------
using System;

namespace HelloWorld
{
  class Program
  {
    static void Main(string[] args)
    {
    
    int time = 20;
    
    if (time < 18 ) {
        Console.WriteLine(" God day "); } else {
            Console.WriteLine(" God eveninig "); 
            
        }
    
    }
  }
}

//----------------------------------------------

using System;

namespace HelloWorld
{
  class Program
  {
    static void Main(string[] args)
    {
    
    int nota  = 85 ;
    
    if (nota >=90) { Console.WriteLine("A"); }
    else if (nota >=80){ Console.WriteLine("B"); }
    else if (nota >=80){ Console.WriteLine("C"); }
    
    else
        
        Console.WriteLine(" Necesitas mejorar puto"); 
        
    }
  }
}

//------------------------------------------------------

using System;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            // pedir dia 
            Console.WriteLine("Ingrese dia:");
            string dia = Console.ReadLine();

            // condicional
            if (dia == "Sabado" || dia == "Domingo")
            {
                Console.WriteLine("Es fin de semana!");
            }
            
            // verificar licencia 
            Console.WriteLine("Tiene licencia? (si/no):");
            string tieneLicencia = Console.ReadLine();

            Console.WriteLine("Ingrese años de experiencia:");
            int anosExperiencia = Convert.ToInt32(Console.ReadLine());

            // Validamos con variables
            if (tieneLicencia == "si" && anosExperiencia >= 2)
            {
                Console.WriteLine("Puedes aplicar para el puesto.");
            }
            else
            {
                Console.WriteLine("No cumples con los requisitos.");
            }
        }
    }
}

//------------------------------------------------

using System;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            // mostrarPantalla
            Console.Write("Ingrese dia (del 1 al 7): ");
            
            // leerPantalla / converitoNumero
            int dia = int.Parse(Console.ReadLine());

            // evaluarVariable
            switch (dia)
            {
                case 1:  
                    Console.WriteLine("Lunes");
                    break;
                case 2:
                    Console.WriteLine("Martes");
                    break;
                case 3:
                    Console.WriteLine("Miercoles");
                    break;
                case 4:
                    Console.WriteLine("Jueves");
                    break;
                case 5:
                    Console.WriteLine("Viernes");
                    break;
                default: 
                    Console.WriteLine("Fin de semana o dia no habil :)");
                    break;// frena lectura de los case 
            }
        }
    }
}

//----------------------------------------------------

using System;

class Program
{
    static void Main()
    {
        int i = 0;
        while (i < 5) 
        {
            Console.WriteLine(i);
            i++; // incrementar hasta la posicion #5 el cero cuenta.
        }
    }
}
//-----------------------------------------

