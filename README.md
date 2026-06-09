# Ejercicio-If-condicional


using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
      if (20 > 18) 
{
  Console.WriteLine("20 is greater than 18");
}

    }
}

//---------------------------------------------------------

using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
      int x = 20;
int y = 18;
if (x > y) 
{
  Console.WriteLine("x is greater than y");
}
    }
} 


//-------------------------------------------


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

//--------------------------------------------------------------------------------------


using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
       bool isCSharpFun = true;
bool isFishTasty = false;
Console.WriteLine(isCSharpFun);   // salida True
Console.WriteLine(isFishTasty);   // salida False

    }
}

//---------------------------------------------------------------------------------------


using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
      int myInt = 10;
double myDouble = 5.25;
bool myBool = true;

Console.WriteLine(Convert.ToString(myInt));    // convert int to string
Console.WriteLine(Convert.ToDouble(myInt));    // convert int to double
Console.WriteLine(Convert.ToInt32(myDouble));  // convert double to int
Console.WriteLine(Convert.ToString(myBool));   // convert bool to string

    }
}

//------------------------------------------------------------------------------

using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        string licencia;
        int anosEx;
        
        Console.WriteLine ("Tiene experiencia (si/no)");//ingresa si tiene experiencia
        licencia = Console.ReadLine();
        Console.WriteLine ("Ingrese años de experiencia"); //ingresa los años de experiencia
        anosEx = Convert.ToInt32(Console.ReadLine());
        
        if (licencia == "si" && anosEx >=2) { //se evalua si tiene licencia y los años de experiencia son mas de dos
            Console.WriteLine ("Estas aceptado"); //muestra que fue aceptado
        }
        
        
    }
}


//--------------------------------------------------------------------------------


using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        string dia;

        
        Console.WriteLine ("Ingrese el dia"); //ingresa el dia de la semana
        dia = Console.ReadLine();

        if (dia == "sabado" || dia == "domingo" ) { //se evalua si es fin de semana
        
        Console.WriteLine ("Es fin de semana"); // muestra si es fin de semana
    } else {
        Console.WriteLine ("no es fin de semana"); // muestra si no es fin de semana
    }
}
}


//----------------------------------------------------------------------------------------------------


using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        string dia;

        
        Console.WriteLine ("Ingrese el dia"); //ingresa el dia de la semana
        dia = Console.ReadLine();

        if (dia == "sabado" || dia == "domingo" ) { //se evalua si es fin de semana
        
        Console.WriteLine ("Es fin de semana"); // muestra si es fin de semana
    } else {
        Console.WriteLine ("no es fin de semana"); // muestra si no es fin de semana
    }
}
}


//---------------------------------------------------------------



