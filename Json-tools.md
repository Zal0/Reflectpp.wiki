One of the coolest features of reflection is automatic serialization. Reflectpp comes with some json utilities to serialize/deserialize jsons. Given the next classes
```cpp
#define ENUM_NAME Level
#define ENUM_ENTRIES \
	ENUM_ENTRY(LOW, 1) \
	ENUM_ENTRY(MEDIUM, 5) \
	ENUM_ENTRY(HIGH, 10)
#include "ReflectEnumDecl.h"

REFLECTABLE_CLASS(N)
	#define REFLECTION_DATA   \
		SERIALIZED_FIELD(public, int, n_int)\
		SERIALIZED_FIELD(public, float, n_float)\
		SERIALIZED_FIELD(public, std::string, n_string)\
		SERIALIZED_FIELD(public, Vector3, n_vector3)\
		SERIALIZED_FIELD(public, std::vector< int >, n_float_vector_array[2])\
		SERIALIZED_FIELD(public, Level, level)
	#include "ReflectDecl.h"

	N() : n_int(0), n_float(1.0f), n_string("str"), level(LOW) {
		n_float_vector_array[0].push_back(1);
		n_float_vector_array[0].push_back(2);

		n_float_vector_array[1].push_back(10);
		n_float_vector_array[1].push_back(20);
		n_float_vector_array[1].push_back(30);
	}
};
```
Serializing to json is as simple as
```cpp
N n;
Serialize(&n, "n.json");
```
This will create a n.json file with the next content
```json
{
	"n_int" : 0,
	"n_float" : 1,
	"n_string" : "str",
	"n_vector3" : {
		"x" : 0,
		"y" : 0,
		"z" : 0
	},
	"n_float_vector_array" : [
		[ 1, 2 ],
		[ 10, 20, 30 ]
	],
	"level" : 1
}
```
You can duplicate this file into n_mod.json and modify some of its values like this
```json
{
	"n_int" : 0,
	"n_float" : 1,
	"n_string" : "modified_str",
	"n_vector3" : {
		"x" : 100,
		"y" : 200,
		"z" : 300
	},
	"n_float_vector_array" : [
		[ 1, 2, 3, 4, 5, 6 ],
		[ 10 ]
	],
	"level" : 10
}
```
And then load its content into n
```json
Deserialize(&n, "n_mod.json");
PrintReflectable(&n);
```
This will print
```
class N
n_int: 0
n_float: 1
n_string: modified_str
n_vector3:
 x: 100
 y: 200
 z: 300
n_float_vector_array[2]: size 2
 [0] size 7
   [0] 1
   [1] 2
   [2] 3
   [3] 4
   [4] 5
   [5] 6
   [6] 0
 [1] size 1
   [0] 10
level: HIGH
```
Notice how enum values are serialized as their corresponding int values for performance reasons
