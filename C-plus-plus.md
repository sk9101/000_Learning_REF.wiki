Constructor init with list - more efficient as it eliminates an extra copy
```cpp
class Point2D
{
private:
    int _x;
    int _y;
public:
    Point2D() : _x(0), _y(0)
    { }
    //other methods
};
```

To get a string:

```cpp
//getting input line from user, with spaces
string name;
getline(cin, name);
```
Vectors and lists

```cpp
//vectors are like a array which don't need a size declaration
vector<string> names(5, "NoName");
names.push_back("ANAME");
int size = names.size(); //gonna be 6
names.pop_back(); //removes last item


//lists
list<string> items;
items.push_back("item1");
items.push_back("item2");
items.push_back("item3");
items.push_back("item4");

//have to call an iterator to go through list
list<string>::iterator it;
for (it = items.begin(); it != items.end(); i++) 
{
    cout << *it << endl;
}

items.remove("item2");
```

File input/output

```cpp
#include <fstream>
#include <cstdlib>

ofstream outputFile;
ifstream inputFile;

outputFile.open("myFile.txt");
if (outputFile.fail()) 
{
    perror("myFile.txt");
    return 1;
}
outputFile << "HELL WORLD\n";
outputFile.close();
```
String things

```cpp
#include <cstdio>
string _name = "A Name";
printf("%s", _name.c_str());
```
Size of

```cpp
int num;
sizeof(num); // should return 4 cos int is 4 bytes in this particular machine/compiler

const int BUFFER_SIZE = 100;
char myBuffer[BUFFER_SIZE];
memset(myBuffer, 'A', sizeof(char) * BUFFER_SIZE); //init buffer to all A 
```
New keyword
```cpp
int *ptr = nullptr;
ptr = new int[10000];  //pointer which points outside the current stack, to the heap (outside the main fn)

delete[] ptr; //removes link to the memory, otherwise may lead to memory leaks
ptr = nullptr;
```

Random numbers

```cpp
#include <cstdlib>
#include <ctime>

///rest of code
int randNum {};

srand(time(nullptr));

randNum = rand();
```
Passing a default value to a function
```cpp
double calcTotal(double baseCost, double taxRate = 0.15); //only needs to be in the function prototype/header. uses 0.15 as the default if a parameter is not passed into it

```
STL algo's and stuff

```cpp
int main()
{
	std::vector <int> ints(10, 0);
	std::iota(ints.begin(), ints.end(), 5); //populate vector
	printVector(ints);
	std::cout << "Enter number to find: ";
	int findNum;
	std::cin >> findNum;
	findNumber(ints, findNum);
	
	//copying vectors
	std::vector <int> copiedVector;	
	std::copy(ints.begin(), ints.end(), std::back_inserter(copiedVector));
	printVector(copiedVector);

	//accumulate all values of vector
	int sum = std::accumulate(ints.begin(), ints.end(), 0);
	std::cout << "\nSum is: " << sum;
	
}

void findNumber(const std::vector<int> vec, int num)
{
	const auto result = std::find(vec.begin(), vec.end(), num);

	if (result != vec.end())
	{
		std::cout << "The result " << *result << " was found, at this position: "
			<< std::distance(vec.begin(), result) << "\n";
	}
	else
	{
		std::cout << "The result wasn't found..";
	}
}


void printVector(const std::vector<int> vec)
{
	std::cout << "\n\n";
	int length = vec.size();
	for (auto i = 0; i < length; i++)
	{
		std::cout << vec.at(i) << " ";
	}
	std::cout << "\n\n";
}

```
Use string stream

```cpp
#include <sstream>
//other code
std::vector<std::string> vectorWords;
std::string singleWord;
char whiteSpace = ' ';

std::stringstream ss(newString);

while (std::getline(ss, singleWord, whiteSpace))
{
    vectorWords.push_back(singleWord); //or you can print, to see it works.
}

```
Shortening a type to a shorthand, using typedef

```cpp
// say we have a struct called vec3D which is a template class
// instead of:

vec3D<float> a_wordy_vector =  {0.0f, 1.0f, 0.0f};

typedef vec3D<float> vec;
vec a_vector = {0.0f, 1.0f, 0.0f}; 
```
Operator overloading
```cpp
//inside class def
ComplexNumber& operator+=(const ComplexNumber &rhs)
{
    this->realPart += rhs.realPart;
    this->complexPart += rhs.complexPart;
    return *this;
}
const ComplexNumber operator+(const ComplexNumber &rhs) const
{
    ComplexNumber result(this->realPart + rhs.realPart, this->complexPart + rhs.complexPart);
    return result;
}
//usage:
ComplexNumber c1(1, 2);
ComplexNumber c2(2, 3);

c1 += c2;

```
Creating a template class
```cpp
template <typename T>
T max(T a, T b)
{
    return (a > b) ? a : b;
}
```