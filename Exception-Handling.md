Durch einen Ausnahmezustand im Programm können Exceptiones ausgelöst werden, welcher an einer zentralisierten Stelle abgefangen und behandelt werden können.

`try:` <b>try</b> leitet einen Block ein, welcher den Risiko behafteten Code umschließt.

`catch:` <b>catch</b> wird genutzt um beim Auftreten einer Exceptiones zentralisiert auf diese reagieren

`throw:` mit <b>throw</b> wird innerhalb einer Funktion eine Exceptiones ausgelöst, auf die ein passender Exception-Handler reagiert.#1089382

```c++
//bad_alloc standard exception 
#include <iostream> 
#include <exception> 

using namespace std; 
int main() 
{ 
    try 
    { 
        int* myArray = new int[1000]; 
    } 
    
    catch(exception& e) 
    { 
        cout << "Standard exception: " << e.what() << endl; 
    }

    return 0; 
}
```