Dynamic arrays are implemented by default using std::vector
```cpp
REFLECTABLE_CLASS(H)
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, std::vector< int >, h_vector)
		
	#include "ReflectDecl.h"
};
```
You can manipulate them using the class VectorHandler
```cpp
H h;
ReflectField h_vector = h.Get("h_vector");
VectorHandler h_vector_handler = h_vector.GetVectorHandler();

//Add 5 elements
for(int i = 0; i < 5; ++i)
{
	h_vector_handler->Push();
	h_vector_handler->GetElem(i).Set< int >(i);
}
PrintReflectable(&h);

//Remove the last element
h_vector_handler->Pop();
PrintReflectable(&h);

//Change one of the elements
h_vector.GetElem(1).Set< int >(111);
//Or you can also use
h.Get("h_vector[2]").Set< int >(222);
```
This is the result of PrintReflectable(&h);
```
class H
h_vector: size 4
 [0] 0
 [1] 111
 [2] 222
 [3] 3
```