Arrays are defined as any other field
```cpp
REFLECTABLE_CLASS(D)
public:
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, int, d_int_array[8]) 
		
	#include "ReflectDecl.h"
};
```
Initialization can be done as usual
```cpp
D d;
for(int i = 0; i < 8; ++i)
	d.d_int_array[i] = i;
```
Or using reflection
```cpp
D d;
ReflectField d_field = d.Get("d_int_array");
for(int i = 0; i < d_field.GetNumElems(); ++i)
{
	d_field.GetElem(i).Set< int >(i);
}
```
you can access an specific elemement like this
```cpp
ReflectField d_int_array_3 = d.Get("d_int_array[3]");
int n = d_int_array_3.Get< int >(); //n == 3
d_int_array_3.Set< int >(999);
```
this is the result of PrintReflectable(&d)
```
class D
c_int_array[8]: size 8
 [0] 0
 [1] 1
 [2] 2
 [3] 999
 [4] 4
 [5] 5
 [6] 6
 [7] 7
```

## Multidimensional arrays
Multidimensional arrays are supported too
```cpp
REFLECTABLE_CLASS(F)
public:
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, int, f_int_array[2][3][4]) 
		
	#include "ReflectDecl.h"
};
```
Make sure that you initialize them properly
```cpp
int idx = 0;
for(int i = 0; i < 2; ++i)
	for(int j = 0; j < 3; ++j)
		for(int k = 0; k < 4; ++ k)
			f.f_int_array[i][j][k] = idx ++;
```
or by using reflection
```cpp
int idx = 0;
ReflectField i_r = f.Get("f_int_array");
for(int i = 0; i < i_r.GetNumElems(); ++i)
{
	ReflectField j_r = i_r.GetElem(i);
	for(int j = 0; j < j_r.GetNumElems(); ++j)
	{
		ReflectField k_r = j_r.GetElem(j);
		for(int k = 0; k < k_r.GetNumElems(); ++ k)
		{
			k_r.GetElem(k).Set< int >(idx ++);
		}
	}
}
```
Accessing an specific element is posible too
```cpp
ReflectField f_int_array_1_2_3 = f.Get("f_int_array[1][2][3]");
int n = f_int_array_1_2_3.Get< int >(); //n == 47
f_int_array_1_2_3.Set< int >(999);
```
this is the result of PrintReflectable(&f)
```
class F
f_int_array[2][3][4]: size 2
 [0] size 3
   [0] size 4
     [0] 24
     [1] 25
     [2] 26
     [3] 27
   [1] size 4
     [0] 28
     [1] 29
     [2] 30
     [3] 31
   [2] size 4
     [0] 32
     [1] 33
     [2] 34
     [3] 35
 [1] size 3
   [0] size 4
     [0] 36
     [1] 37
     [2] 38
     [3] 39
   [1] size 4
     [0] 40
     [1] 41
     [2] 42
     [3] 43
   [2] size 4
     [0] 44
     [1] 45
     [2] 46
     [3] 999
```

## The type of the array can be any reflectable class
You could have a reflectable Point class and a class that contains an array of Points
```cpp
REFLECTABLE_CLASS(Point)
public:
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, float, x) \
		SERIALIZED_FIELD(public, float, y) 
		
	#include "ReflectDecl.h"
};

REFLECTABLE_CLASS(G)
public:
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, Point, g_points_array[2])
		
	#include "ReflectDecl.h"
};

```
you  could then initialize it like this
```cpp
G g;
float v = 0.0f;
ReflectField g_point_array = g.Get("g_points_array");
for(int i = 0; i < g_point_array.GetNumElems(); ++i)
{
	g_point_array.GetElem(i).Get("x").Set< float >(v ++);
	g_point_array.GetElem(i).Get("y").Set< float >(v ++);
}
```
and this is the result of PrintReflectable(&g)
```cpp
class G
g_points_array[2]: size 2
 [0]
   x: 0
   y: 1
 [1]
   x: 2
   y: 3
```
