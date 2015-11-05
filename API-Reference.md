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
#### JsonArray::size()
#### JsonArray::success()

## JsonBuffer

#### JsonBuffer::createArray()
#### JsonBuffer::createObject()
#### JsonBuffer::parseArray()
#### JsonBuffer::parseObject()
#### JsonBuffer::strdup()

## JsonObject

#### JsonArray::get()
#### JsonArray::operator[]
#### JsonArray::removeAt()
#### JsonArray::set()
#### JsonArray::size()
#### JsonArray::success()

## JsonVariant

#### JsonVariant::get<T>()
#### JsonVariant::is<T>()
#### JsonVariant::set<T>()
#### Implicit conversions