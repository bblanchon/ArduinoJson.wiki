This is the detailed documentation of every class and function of the ArduinoJson library.
Some parts have been simplified to be easier to understand, so if you look at the source code, you might see some differences.



## JsonArray

Represents an array in a JSON object tree.



### Constructor

The constructor is private, you cannot instanciate a `JsonArray` directly, you have to use a `JsonBuffer`.

Because the memory of a `JsonArray` is located a `JsonBuffer`, you always manipulate it through reference and you cannot copy it.

##### Example

```c++
StaticJsonBuffer<200> jsonBuffer;

// create an empty array
JsonArray& array1 = jsonBuffer.createArray();

// parse a JSON array
char json[] = "[1,2,3]";
JsonArray& array2 = jsonBuffer.parseArray(json);
```



### JsonArray::add()

##### Description

Adds a value to end of the array.

##### Signatures

```c++
bool add(bool value);
bool add(float value, uint8_t decimals = 2);
bool add(double value, uint8_t decimals = 2);
bool add(signed char value);
bool add(signed long value);
bool add(signed int value);
bool add(signed short value);
bool add(unsigned char value);
bool add(unsigned long value);
bool add(unsigned int value);
bool add(unsigned short value);
bool add(const char *value);
bool add(const String &value);
bool add(JsonArray &array);
bool add(JsonObject &object);
bool add(const JsonVariant &variant);
```

##### Arguments

`value`: the value to add to the array.

`decimals`: the number of digits to print after the decimal point.

##### Return value

`true` if the value was successfully added.

`false` if there was not enough memory in the `JsonBuffer`.

##### Example

```c++
StaticJsonBuffer<200> jsonBuffer;
JsonArray& array = jsonBuffer.createArray();
array.add("hello");
array.add(3.14156, 4);
array.printTo(Serial);
```

will write

```
["hello",3.1416]
```



### JsonArray::get()

##### Description
Gets the value at the specified index.

##### Signature
```c++
// Non template version
JsonVariant     get                 (size_t index) const;

// Template version
bool            get<bool>           (size_t index) const;
const char*     get<const char*>    (size_t index) const;
double          get<double>         (size_t index) const;
float           get<float>          (size_t index) const;
signed char     get<signed char>    (size_t index) const;
signed int      get<signed int>     (size_t index) const;
signed long     get<signed long>    (size_t index) const;
signed short    get<signed short>   (size_t index) const;
String          get<String>         (size_t index) const;
unsigned char   get<unsigned char>  (size_t index) const;
unsigned int    get<unsigned int>   (size_t index) const;
unsigned long   get<unsigned long>  (size_t index) const;
unsigned short  get<unsigned short> (size_t index) const;
```

##### Arguments

`index`: the index of the the value in the array.

`T`: the type of the value

##### Return value

The value at the specified index. This can be a `JsonVariant` or a value of type T.

The template version of `get()` returns a value of the specified type.
In case of an error (index out of range or incompatible type), the default value of the type `T` is returned.

##### Example

```c++
char json[] = "[1,3.14]";
StaticJsonBuffer<256> jsonBuffer;
JsonArray& array = jsonBuffer.parseArray(json);
int value0 = array.get(0); // implicit cast of the JsonVariant
float value1 = array.get<float>(1); // template version of get()
const char* value2 = array.get(2); // returns NULL
```



### JsonArray::operator[]

##### Description

A shortcut for `JsonArray::get()` and `JsonArray::set()`, with an array-like syntax.

##### Signatures

```c++
JsonVariant& operator[](size_t index);
const JsonVariant& operator[](size_t index);
```

##### Arguments

`index`: the zero-based position of the value in the array.

##### Return value

A reference to the `JsonVariant` in the array.

##### Example

```c++
JsonArray& array = jsonBuffer::createArray();
array.add(42);
int value = array[0];
array[0] = 666;
```


### JsonArray::prettyPrintTo()

##### Description

Serialize the array to an indented JSON string.

This will create a "prettified" JSON, if you want a compact JSON without space or line break, use `JsonArray::print()`

##### Signatures

```c++
size_t prettyPrintTo(char* buffer, size_t size) const;
size_t prettyPrintTo(Print &) const;
size_t prettyPrintTo(String &) const;
```

##### Arguments

The destination of the JSON string.

Can be either:

* a `buffer` with specified `size`
* an implementation of `Print` (like `Serial`, `EthernetClient`...)
* a `String` 

##### Return value

The number of bytes written

##### Example

```c++
StaticJsonBuffer<200> jsonBuffer;
JsonArray& array = jsonBuffer.createArray();
array.add("hello");
array.add("world");
array.printTo(Serial);
```

will write the following string to the serial output:

```json
[
  "hello",
  "world"
]
```



### JsonArray::printTo()

##### Description

Serialize the array to a JSON string.

This will create a compact JSON, if you want a pretty JSON with spaces and line breaks, use `JsonArray::prettyPrint()`

##### Signatures

```c++
size_t printTo(char* buffer, size_t size) const;
size_t printTo(Print &) const;
size_t printTo(String &) const;
```

##### Arguments

The destination of the JSON string.

Can be either:

* a `buffer` with specified `size`
* an implementation of `Print` (like `Serial`, `EthernetClient`...)
* a `String` 

##### Return value

The number of bytes written

##### Example

```c++
StaticJsonBuffer<200> jsonBuffer;
JsonArray& array = jsonBuffer.createArray();
array.add("hello");
array.add("world");
array.printTo(Serial);
```

will write the following string to the serial output:

```json
["hello","world"]
```



### JsonArray::removeAt()

##### Description

Removes the element at the specified index.

##### Signature

```c++
void removeAt(size_t index);
```

##### Arguments

`index`: the zero-based position of the element in the array.

##### Example

```c++
JsonArray& array = jsonBuffer.createArray();
array.add("A");
array.add("B");
array.add("C");
array.printTo(Serial); // ["A","B"]
```



### JsonArray::set()

##### Description

Sets the value at specified index.

##### Signatures

```c++
void set(size_t index, bool value);
void set(size_t index, float value, uint8_t decimals = 2);
void set(size_t index, double value, uint8_t decimals = 2);
void set(size_t index, signed char value);
void set(size_t index, signed long value);
void set(size_t index, signed int value);
void set(size_t index, signed short value);
void set(size_t index, unsigned char value);
void set(size_t index, unsigned long value);
void set(size_t index, unsigned int value);
void set(size_t index, unsigned short value);
void set(size_t index, const char *value);
void set(size_t index, const String &value);
void set(size_t index, JsonArray &array);
void set(size_t index, JsonObject &object);
void set(size_t index, const JsonVariant &value);
```

##### Arguments

`index`: position to set value in array.
`value`: the value to set in index of array.

##### Example

```c++
StaticJsonBuffer<200> jsonBuffer;
JsonArray& array = jsonBuffer.createArray();
array.set(0,"hello");
array.add(1,3.14156, 4);
array.printTo(Serial); // [3.1416]
```



### JsonArray::size()

##### Description

Returns the number of element in the array.

##### Signature

```c++
size_t size() const;
```

##### Return value

An unsigned integer containing the number of elements in the array.

##### Example

```c++
JsonArray& array = jsonBuffer.createArray();
array.add("hello");
array.add("world");
Serial.println(array.size()); // 2
```



### JsonArray::success()

##### Description

Tells if the array is valid, which can be used:

1. to check if the array was successfully parsed, or
2. to check if the array was successfully allocated.

##### Signatures

```c++
bool success() const;
```

##### Return value

`true` if the array was successfully parsed/allocated.
`false` if the parsing/allocation failed.

##### Examples

Example 1: parsing success:

```c++
StaticJsonBuffer<200> jsonBuffer;
JsonArray& array = jsonBuffer.parse("[1,2]");
Serial.println(array.success()); // true
```

Example 2: parsing failure:

```c++
StaticJsonBuffer<200> jsonBuffer;
JsonArray& array = jsonBuffer.parse("{1,2}");
Serial.println(array.success()); // false
```

Example 3: allocation success:

```c++
StaticJsonBuffer<200> jsonBuffer;
JsonArray& array = jsonBuffer.createArray();
Serial.println(array.success()); // true
```

Example 4: allocation failure:

```c++
StaticJsonBuffer<1> jsonBuffer;
JsonArray& array = jsonBuffer.createArray();
Serial.println(array.success()); // false
```


:construction:

:construction: Below this line, the writing is still in progress...

:construction:



## JsonBuffer (DynamicJsonBuffer and StaticJsonBuffer) 

`JsonBuffer` is the entry point for using the library: it handle the memory management and calls the parser.

It implements a speed efficient memory pool and comes in two flavors:

1. `DynamicJsonBuffer` which is allocated on the heap and grows automatically
2. `StaticJsonBuffer` which is (most likely) allocated on the stack and has a fixed size.

`JsonBuffer` is optimized of fast allocation, but doesn't allow to free the allocated memory block.
To free a `JsonBuffer`, you must discard the entire object.

This is the source of a lot of question, please read the [FAQ in the wiki](https://github.com/bblanchon/ArduinoJson/wiki/FAQ) for clarifications.

#### JsonBuffer::createArray()
##### Description
Allocates an empty JsonArray.

##### Signatures
##### Arguments
##### Return value
Returns a reference to the new JsonArray or JsonArray::invalid() if the allocation fails.
##### Example
```c++
```
#### JsonBuffer::createObject()
##### Description
Allocates an empty JsonObject.

##### Signatures
```c++
```
##### Arguments
##### Return value
Returns a reference to the new JsonObject or JsonObject::invalid() if the allocation fails.
##### Example

#### JsonBuffer::parseArray()
##### Description
Allocates and populate a JsonArray from a JSON string.
  // 
  //
  // 
  //
  // 
##### Signatures
```c++
```
##### Arguments
The First argument is a pointer to the JSON string, the memory must be writable because the parser will insert null-terminators and replace escaped chars.
The second argument set the nesting limit (see comment on )

Default value of nesting limit of parseArray() and parseObject().
DEFAULT_LIMIT: 
   The nesting limit is a contain on the level of nesting allowed in the JSON string.
   If set to 0, only a flat array or objects can be parsed.
   If set to 1, the object can contain nested arrays or objects but only 1 level deep.
   And bigger values will allow more level of nesting.
   The purpose of this feature is to prevent stack overflow that could lead to a security risk.

##### Return value
Returns a reference to the new JsonObject or JsonObject::invalid() if the allocation fails.
##### Example

#### JsonBuffer::parseObject()
##### Description
##### Signatures
```c++
```
##### Arguments
##### Return value
##### Example

#### JsonBuffer::strdup()
##### Description
##### Signatures
```c++
```
##### Arguments
##### Return value
##### Example

## JsonObject

#### JsonArray::get()
##### Description
Gets the value at the specified index.
##### Signatures
##### Arguments
##### Return value
##### Example

#### JsonArray::operator[]
##### Description
##### Signatures
##### Arguments
##### Return value
##### Example

#### JsonArray::removeAt()
##### Description
Removes element at specified index.
##### Signatures
##### Arguments
##### Return value
##### Example

#### JsonArray::set()
##### Description
##### Signatures
##### Arguments
##### Return value
##### Example

#### JsonArray::size()
##### Description
##### Signatures
##### Arguments
##### Return value
##### Example

#### JsonArray::success()
##### Description
##### Signatures
##### Arguments
##### Return value
##### Example

## JsonVariant
A variant that can be a any value serializable to a JSON value.
 It can be set to:
 - a boolean
 - a char, short, int or a long (signed or unsigned)
 - a string (const char*)
 - a reference to a JsonArray or JsonObject

#### JsonVariant::get<T>()
##### Description
##### Signatures
##### Arguments
##### Return value
##### Example

#### JsonVariant::is<T>()
##### Description
##### Signatures
##### Arguments
##### Return value
##### Example

#### JsonVariant::set<T>()
##### Description
##### Signatures
##### Arguments
##### Return value
##### Example

#### Implicit conversions