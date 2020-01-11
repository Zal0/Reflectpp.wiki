Pointers are supported in Reflectpp like any other field
```cpp
class M;
REFLECTABLE_CLASS(L)
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, M*, l_mptr)
		
	#include "ReflectDecl.h"
};

REFLECTABLE_CLASS(M)
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, L*, m_lptr)
		
	#include "ReflectDecl.h"
};
```
you can use them as usual
```cpp
L l;
M m;
ReflectField l_field = l.Get("l_mptr");
l_field.Set< M* >(&m); //l.l_mptr = &m
ReflectField m_field = m.Get("m_lptr");
m_field.Set< L* >(&l); //m.m_lptr = & l

PrintReflectable(&l);
PrintReflectable(&m);
```
but the output is probably not what you were expecting
```
class L
l_mptr: "Ptr"

class M
m_lptr: "Ptr"
```
instead of showing the classes pointed by the pointers a weird "Ptr" string is  shown.  Why is this happening? Imagine that actually the pointed classes were shown, then becuase class L is pointing to M and M is pointing back to L we would enter an infinite loop

Notice also this probem does not happen when using composition because in that case one class is contained inside the other one

The way Reflectpp lets you handle this is by overriding the function ToReflectString returning something that you should now how to handle in your specific application
```cpp
class M;
REFLECTABLE_CLASS(L)
public:
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, M*, l_mptr)
		
	#include "ReflectDecl.h"

	virtual const char* ToReflectString() {
		return "I am a L ptr";
	}
};

REFLECTABLE_CLASS(M)
public:
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, L*, m_lptr)
		
	#include "ReflectDecl.h"

	virtual const char* ToReflectString() {
		return "I am a M ptr";
	}
};
```
Now the previous code will output
```cpp
class L
l_mptr: "I am a M ptr"

class M
m_lptr: "I am a L ptr"
```
Imagine for example the tree scene. A pointer to a 3d object in that scene  should return its scene path so it can be easily located by your application
