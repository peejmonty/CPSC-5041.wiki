Performance 
- C++ is faster
 - Does not contain garbage collectors but it becomes the responsibility of the programmer
   to avoid memory leaks
 - C# has an intrusive garbage collector, reference tracking and other overheads
  - Slows down processes
 - NET framework alone has a big runtime footprint (~30 Mb of memory)

- C++ can "talk to" hardware of a machine using pointers
  -Extensive pointer support. 
 
Flexibility
 - C++ available for both Windows, Linux
 - Full support for .net framework only available on Windows

Imperative-style Programming
  -Imperative programming focuses on describing how a program operates
   - how to do a certain thing. It's all in the details
   - C++ will be focusing on imperative programming
  - In contrast to declarative programming which puts details in the background and not in the commands

FIRST C++ PROGRAM
 - The "main()" function defines the entry point of execution when the program starts up
 - The curly braces group multiple statements into a blokc
 - Each statement must end with a semicolon
 - For cout << and cin >> (any time the arrows are used it's pointing to the destination of the data.
 - "::" is called scope resolution

you cannot name two global variables of different data types the same name. 
for instance int x and float x. a good fix to this would be:

int x = 10;

namespace ns1 {
   int x = 1000;
}

int main() {
   int x = 100;

   //would print "100"
   cout << x;    
   
   // if variable x was not inside main it would print "10"

   // would print "1000"
   cout << ns1::x; 

   //Simply indicates that the program has completed successfully
   //System automatically returns 0. Main is the only function that does that
   // you will get errors otherwise
   //not important but should be done because main is done in "int"
   //
   return 0;
}

Another C++ Program

// Addition prgram that displays the sum of two integers
#include <iostream>
using namespace std; // An alternative of using namespace

int main()
{
   int number1; // declaration of a variable (type - int, name - number1)

   int number2 = 4; // declaration of 2nd varable and initialize
}

//if you don't specify code "using namespace std;"
// this is how you would need to use printing commands
#include <iostream>

int main() {

   int x, y, sum;
 
   std:: cout<< "Enter a value" ;
   std:: cin>> x;
   std:: cout<< "Enter a value";
   std:: cin >> y;
   sum = x + y;
   std:: cout << " Sum = "<< sum;
}

example of declaration vs invocation

int raiseToPower(int base, int exponent_
{
   int result = 1;
   for (int i = 0; i < exponent; i = i + 1) {
      result = result * base;
   }
   return result;
}

int main() {
   int threeExpFour = raiseToPower(3, 4);
   cout << "3^4 is" << threeExpFour << endl;
    return 0; 
}

An array - is a collection of same type variables that are located continuously in memory
- Arrays are passed as pointers to the first element in an array.

When initializing 2D arrays it double curly braces are redundant.

ex:: int A[2][3] = {{1,2,3},{4,5,6}};
is the same as
int A[2][3] = {1,2,3,4,5,6,};
| 1 | 2 | 3 |
| 4 | 5 | 6 |

to achieve some a 2D array with missing integers you would need the double curly braces. 

CLASSES

constructor is a function that sets the data whenever an object is created. 

File handling
- include headers <iostream> and <fstream> in your c++ source file.




