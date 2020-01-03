Given a simple class like this one
```cpp
class A 
{
public:
	int a_int;
	float a_float;
};
```
Add reflection data to it following the next steps:
- Include "Reflection.h"
- Declare your class using the macro REFLECTABLE_CLASS (remove the open bracket '{')
- Insert all your reflectable fields between #define REFLECTION_DATA and #include "ReflectDecl.h"
- Declare each field using the macro EXPOSED_FIELD(type, name)
```cpp
REFLECTABLE_CLASS(A)
public:
	int a_int;
	float a_float;

	#define REFLECTION_DATA   \
		EXPOSED_FIELD(int, a_int) \
		EXPOSED_FIELD(float, a_float)
	#include "ReflectDecl.h"
};
```
###### Notice that because REFLECTION_DATA is a macro each line must end in '\' or have everything declared on a single line. 

You can also use SERIALIZED_FIELD(access, type, name) to declare and add reflection info to your fields
```cpp
REFLECTABLE_CLASS(A)
public:
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, int, a_int) \
		SERIALIZED_FIELD(public, float, a_float)
	#include "ReflectDecl.h"
};
```