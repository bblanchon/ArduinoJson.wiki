:construction: Work in progress, feel free to edit :construction:

## JsonArray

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

#### JsonArray::get()
#### JsonArray::operator[]
#### JsonArray::removeAt()
#### JsonArray::set()

##### Description

set a value to index position of the array.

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
void set(size_t index, const T &value);
```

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

## JsonBuffer

#### JsonBuffer::createArray()
##### Description
##### Signatures
##### Arguments
##### Return value
##### Example

#### JsonBuffer::createObject()
##### Description
##### Signatures
##### Arguments
##### Return value
##### Example
#### JsonBuffer::parseArray()
##### Description
##### Signatures
##### Arguments
##### Return value
##### Example
#### JsonBuffer::parseObject()
##### Description
##### Signatures
##### Arguments
##### Return value
##### Example
#### JsonBuffer::strdup()
##### Description
##### Signatures
##### Arguments
##### Return value
##### Example

## JsonObject

#### JsonArray::get()
##### Description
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