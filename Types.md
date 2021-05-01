# Types 🧢👒
Dealing with variables would be a mess without types, landb offers *9 ways to store data. In this chapter you will learn about how to `set()` and how to manually write those variables in landb-structure.

## The `set()` method 📌
The set method is a fast and simple way to create and modify variables of any type in landb. It can be used in multiple forms. 
- setting a variable in the main context
```
// Usage
database.set< data_type >("variable_name" , variable_data, landb_type, override = false);
// Example - creating a variable "fruit" containing "mango"
database.set< std::string >("fruit", "mango", lan::String);
// Example - modifying the value of "fruit" from "mango" to "banana"
database.set< std::string >("fruit", "banana", lan::String, true);

```

## Landb structure (LDS) 📝
When landb writes variables to a file, the data is written in LDS, witch is similar to the syntax of many modern programming languages.
```
variable_name = type_prefix : variable_data

```
## variable naming rules 📜
- "@" cannot be a variable name
- variable names can't have dots, spaces, tabs or endl characters 

### Boolean (`lan::Bool`) 1️⃣ or 0️⃣
Boolean variables store 1 or 0, true or false. when using `set()` to create `lan::Bool` variables, make sure to set the data type to `<bool>`.
- `set()` Example:

```
    // Creating a bool variable called am-i-happy
    database.set< bool >("am-i-happy", true, lan::Bool);

```
- LDS example:

```
am-i-happy=b:1

```

### Integers (`lan::Int`) 2️⃣1️⃣4️⃣7️⃣4️⃣8️⃣3️⃣6️⃣4️⃣7️⃣
Integers variables can store as much your compiler sets `int` variables to store. Generally 4 byte range numbers. When using `set()` to create `lan::Int` variables, make sure to set the data type to `<int>`.
- `set()` Example:

```
    // Creating an int variable called year
    database.set< int >("year", 2010, lan::Int);

```
- LDS example:
```
year=i:2010

```

### Long (`lan::Long`) 
9️⃣2️⃣2️⃣3️⃣3️⃣7️⃣2️⃣0️⃣3️⃣6️⃣8️⃣5️⃣4️⃣7️⃣5️⃣8️⃣0️⃣7️⃣

Long variables can store as much your compiler sets `long` variables to store. Generally 8 byte range numbers. When using `set()` to create `lan::Long` variables, make sure to set the data type to `<long>`.
- `set()` Example:

```
    // Creating a long variable called number-of-cars
    database.set< long >("number-of-cars", 234982, lan::Long);

```
- LDS example:
```
number-of-cars=l:234982

```

### Long Long (`lan::LongLong`) 
1️⃣8️⃣4️⃣4️⃣6️⃣7️⃣4️⃣4️⃣0️⃣7️⃣3️⃣7️⃣0️⃣9️⃣5️⃣5️⃣1️⃣6️⃣1️⃣5️⃣

Long long variables can store as much your compiler sets `long long` variables to store. Generally 8 byte range unsigned numbers. When using `set()` to create `lan::LongLong` variables, make sure to set the data type to `<long long>`.
- `set()` Example:

```
    // Creating an long long variable called number-of-cars
    database.set< long long >("number-of-cars", 234982, lan::LongLong);

```
- LDS example:
```
number-of-cars=x:234982

```

### Float (`lan:: Float `)  3️⃣.1️⃣4️⃣0️⃣0️⃣0️⃣0️⃣
Float variables can store 4 byte range floating numbers. When using `set()` to create `lan::Float` variables, make sure to set the data type to `<float>`.
- `set()` Example:

```
    // Creating a float variable called pi
    database.set< float >("pi", 3.14, lan::Float);

```
- LDS example:
```
pi=f:3.14

```
### Double (`lan::Double `)  3️⃣.1️⃣4️⃣0️⃣0️⃣0️⃣0️⃣
Double variables can store 8 byte range floating numbers. When using `set()` to create `lan::Double` variables, make sure to set the data type to `<double>`.
- `set()` Example:

```
    // Creating an float variable called pi
    database.set< double >("pi", 3.14, lan::Double);

```
- LDS example:
```
pi=d:3.14

```
### Char (`lan::Char `)  🅰️
Char variables are used to store one ascii character. When using `set()` to create `lan::Char` variables, make sure to set the data type to `<char>`.
- `set()` Example:

```
    // Creating a char variable called my-let
    database.set< char >("my-let", 'R', lan::Char);

```
- LDS example:
```
my-let=c:"R"

```

### String (`lan::String `)  🅱️🅾️🅰️
String variables are used to store a group of ascii characters. When using `set()` to create `lan::String` variables, make sure to set the data type to `<std::string>`.
- `set()` Example:

```
    // Creating a string variable called my-name
    database.set< std::string >("my-name", "Muala", lan::String);

```
- LDS example:
```
my-name=s:"Muala"

```

### Unsafe (`lan::Unsafe `)  ⚠️
Unsafe variables are used to store not primitive variables, they can store everything. When using `set()` to create `lan::Unsafe` variables, make sure to not change the data type when getting the variables.
- `set()` Example:

```
    // Creating an unsafe variable called print-hello-func
    // that stores a c++ function
    database.set< void (*)() >("print-hello-func", printHello, lan::Unsafe);

```
- Unsafe variables don't have LDS representation, because they cannot be saved.

Go back to [Home](https://github.com/ReneMuala/landb/wiki).
