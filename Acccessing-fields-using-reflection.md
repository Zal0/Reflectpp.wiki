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
```

```cpp
//Getting and setting values
ReflectField a_field = a.Get("a_int");
int a_int = a_field.Get< int >(); //a_int == 1
a_field.Set(2); //a.aint == 2

//Retriving field basic info
const char* id = a_field.infos->id; //id == "a_int"
Reflectpp::Type type = a_field.GetTypeReflectInfo()->reflect_type; //type == REFLECT_TYPE_INT (supported types are in ReflectConfig.h)
unsigned int size = a_field.GetTypeReflectInfo()->size; //size == sizeof(int)
```