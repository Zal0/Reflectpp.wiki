```cpp
REFLECTABLE_CLASS(A)
public:
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, int, a_int) \
		SERIALIZED_FIELD(public, float, a_float)
	#include "ReflectDecl.h"
};
```
Just add any reflectable class to your Reflectable class like any other field
```cpp
REFLECTABLE_CLASS(C)
public:
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, int, c_int) \
		SERIALIZED_FIELD(public, float, c_float) \
		SERIALIZED_FIELD(public, A, c_a)
	#include "ReflectDecl.h"
};
```
```cpp
C c;
c.c_int = 3;
c.c_float = 30.0f;
c.c_a = a;

//Getting and setting values
ReflectField c_field = c.Get("c_a.a_int");
c_field.Set(50);
int c_a_a_int = c.c_a.a_int; //c_a_a_int == 50

PrintReflectable(&c); //See Main.cpp
```
Output:
```
class C
c_int: 3
c_float: 30
c_a:
 a_int: 50
 a_float: 10
```
Notice that because c_a is a class we have to iterate all its fields recursively. The function PrintReflectable available in Main.cpp is a good example of how to iterate all kind of fields properly, you can use it as a template for functions where you need to iterate through all class fields