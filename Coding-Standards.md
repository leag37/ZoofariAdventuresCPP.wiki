

# Naming
### Class Names
1. Classes, structs and enums shall be prefixed with their type.
```cpp
class CMyClass // compliant
{};

class MyClass // non-compliant
{};
```
2. Only one class will be declared per file (excluding inner classes)
3. Classes should be defined in the following order: typedefs, inner-classes/structs, functions, variables. Within each category things should be ordered public, protected, private;
```cpp
class CMyClass
{
public:
typedef uint u32;

public:
struct SMyStruct{};

public:
MyClass();
void PublicFunction();

protected:
void ProtectedFunction();

private:
void PrivateFunction();

private:
int m_MyVar;
};
```

### Variables
### Files
1. Files shall have the same name as the class it contains
2. Files shall only contain one class definition per .cpp
3. Files shall be placed according to the namespace, followed by the file subject.



# Includes

