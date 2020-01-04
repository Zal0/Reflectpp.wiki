Given the class A 
```cpp
REFLECTABLE_CLASS(A)
public:
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, int, a_int) \
		SERIALIZED_FIELD(public, float, a_float)
	#include "ReflectDecl.h"
};
```
initialized like this
```cpp
A a;
a.a_int = 1;
a.a_float = 10.0f;
```
```cpp
//Iterating class fields
ReflectInfoIterator it(&a);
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
```