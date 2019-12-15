To get a string:

```
//getting input from user
string name;
getline(cin, name);
```
Vectors and lists

```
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

```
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

```
#include <cstdio>
string _name = "A Name";
printf("%s", _name.c_str());
```
Size of

```
int num;
sizeof(num); // should return 4 cos int is 4 bytes

const int BUFFER_SIZE = 100;
char myBuffer[BUFFER_SIZE];
memset(myBuffer, 'A', sizeof(char) * BUFFER_SIZE); //init buffer to all A 
```
New keyword
```
int *ptr = nullptr;
ptr = new int[10000];  //pointer which points outside the current stack, to the heap (outside the main fn)

delete[] ptr; //removes link to the memory, otherwise may lead to memory leaks
ptr = nullptr;
```

Random numbers

```
#include <cstdlib>
#include <ctime>

///rest of code
int randNum {};

srand(time(nullptr));

randNum = rand();
```
Passing a default value to a function
```
double calcTotal(double baseCost, double taxRate = 0.15); //only needs to be in the function prototype/header. uses 0.15 as the default if a parameter is not passed into it

```