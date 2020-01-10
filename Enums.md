In order to serialize an enum like this one
```cpp
enum Level
{
	LOW,
	MEDIUM,
	HIGH
};
```
you need to change its declaration into this one
```cpp
#define ENUM_NAME Level
#define ENUM_ENTRIES \
	ENUM_ENTRY(LOW) \
	ENUM_ENTRY(MEDIUM) \
	ENUM_ENTRY(HIGH)
#include "ReflectEnumDecl.h"
```
default values can also be assigned like in regular enums
```cpp
#define ENUM_NAME Level
#define ENUM_ENTRIES \
	ENUM_ENTRY(LOW, 1) \
	ENUM_ENTRY(MEDIUM, 5) \
	ENUM_ENTRY(HIGH, 10)
#include "ReflectEnumDecl.h"
```
then you can use it like any other field
```cpp
J j;
j.difficulty_level = LOW;

ReflectField j_difficulty = j.Get("difficulty_level");
Level l = j_difficulty.Get< Level>(); //l = LOW
j_difficulty.Set< Level >(HIGH); //j.difficulty_level == HIGH
PrintReflectable(&j);
```
this outputs
```
class J
difficulty_level: HIGH
```
You can also retrieve some enums special info
```cpp
//Index search
int n = EnumIndex(1, j_difficulty.EnumData()); //n == 0
n = EnumIndex(5, j_difficulty.EnumData()); //n == 1
n = EnumIndex(10, j_difficulty.EnumData()); //n == 2

//To string
j_difficulty.Set< Level >(MEDIUM);
printf("%s\n", EnumStrValue(j_difficulty)); //prints MEDIUM

//Show a list of enums and values
for(EnumReflectData* enum_reflects = j_difficulty.EnumData(); enum_reflects->str != "?"; enum_reflects++) 
{
	printf("%s (%d)\n", enum_reflects->str, enum_reflects->value);
}
```
```
LOW (1)
MEDIUM (5)
HIGH (10)
```