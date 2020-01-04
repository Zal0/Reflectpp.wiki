```cpp
REFLECTABLE_CLASS(A)
public:
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, int, a_int) \
		SERIALIZED_FIELD(public, float, a_float)
	#include "ReflectDecl.h"
};
```
Use the macro REFLECTABLE_CLASS_INHERITS_x where x is the number of classes you want to inherit from. The first param is the class name and the next ones the inherited classes
```cpp
REFLECTABLE_CLASS_INHERITS_1(B, A)
public:
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, int, b_int) \
		SERIALIZED_FIELD(public, float, b_float)
	#include "ReflectDecl.h"
};
```
```cpp
B b;
b.a_int = 1;
b.a_float = 10.0f;
b.b_int = 2;
b.b_float = 20.0f;

//Iterating class fields
ReflectInfoIterator it(&b);
ReflectField info;
while((info = it.Next()).reflectable)
{
	printf("%s: %s\n", info.infos->id, info.ToString().c_str());
}
```
Output:
```
a_int: 1
a_float: 10
b_int: 2
b_float: 20
```