Sometimes instead of directly accesing class fields it is necessary to use properties (get/set pair functions)
```cpp
class K {
private:
	int max_score;
	int score;

public:
	K() : max_score(0), score(0) {}

	int GetScore() const {return score;}
	void SetScore(const int& score){
		this->score = score;
		if(score > max_score)
			max_score = score;
	}
};
```
This way, max_score always keeps the max value that has ever been assigned to score
```cpp
K k;
k.SetScore(100); // max_score = 100;
k.SetScore(25);  // max_score = 100;
k.SetScore(225); // max_score = 225;
```
Reflectpp supports serialization of properties
```cpp
REFLECTABLE_CLASS(K)
#define REFLECTION_DATA   \
		SERIALIZED_PROPERTY(int, Score, GetScore, SetScore)
		
	#include "ReflectDecl.h"

private:
	int max_score;
	int score;

public:
	K() : max_score(0), score(0) {}

	int GetScore() const {return score;} // important: the function must be const
	void SetScore(const int& score){ // important: the entry param must be a const reference
		this->score = score;
		if(score > max_score)
			max_score = score;
	}
};
```
you can access properties like any other field, using Reflectfield
```cpp
K k;
ReflectField k_score = k.Get("Score");

k_score.Set< int >(100); // max_score = 100;
k_score.Set< int >(25);  // max_score = 100;
k_score.Set< int >(225); // max_score = 225;
```