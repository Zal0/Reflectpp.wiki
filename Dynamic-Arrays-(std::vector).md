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

//Remove the last element
h_vector_handler->Pop();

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

## The type of the array can be any reflectable class
As with static arrays you can use a reflectable Point class
```cpp
REFLECTABLE_CLASS(Point)
public:
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, float, x) \
		SERIALIZED_FIELD(public, float, y) 
		
	#include "ReflectDecl.h"
};

REFLECTABLE_CLASS(I)
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, std::vector< Point >, i_points_vector)
		
	#include "ReflectDecl.h"
};
```
Then you can add a couple of points
```cpp
I i;
ReflectField i_points_vector = i.Get("i_points_vector");
VectorHandler i_points_vector_handler = i_points_vector.GetVectorHandler();

//Add 2 points
i_points_vector_handler->Push();
i_points_vector_handler->Push();

i.Get("i_points_vector[0].x").Set< float >(0.0f);
i.Get("i_points_vector[0].y").Set< float >(2.0f);
i.Get("i_points_vector[1].x").Set< float >(3.0f);
i.Get("i_points_vector[1].y").Set< float >(4.0f);
```
And this is what PrintReflectable(&i) outputs
```
class I
i_points_vector: size 2
 [0]
   x: 0
   y: 2
 [1]
   x: 3
   y: 4
```