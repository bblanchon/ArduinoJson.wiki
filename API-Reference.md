:construction: Work in progress, feel free to edit :construction:

## JsonArray

### JsonArray::add()

##### Description

Adds items to the array.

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