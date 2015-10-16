### Why parsing fails?

The parsing functions, `parseArray()` and `parseObject()`, may fail for 3 reasons:

1. The input is not a valid JSON
2. The `StaticJsonBuffer` is too small
3. The `DynamicJsonBuffer` fails to allocate memory

If you're is case 2., you can solve the problem by increasing the size of the `StaticJsonBuffer`or by switching to a `DynamicJsonBuffer`.

If you're in case 3., you may have a memory leak, it up to you to find it. You can try to switch to `StaticJsonBuffer` which is more efficient.

### What are the differences between `StaticJsonBuffer` and `DynamicJsonBuffer`?

                 | `StaticJsonBuffer`  | `DynamicJsonBuffer`
---------------- | ------------------- | -------------------
Size             | fixed               | variable :+1:
Location         | stack<sup>(1)</sup> | heap
Memory overhead  | small :+1:          | big
Code size        | small :+1:          | big
Speed            | fast :+1:           | slow
Cleanup          | automatic<sup>(2)</sup> | automatic
Reusable         | no<sup>(3)</sup>   | no<sup>(3)</sup>

<sup>(1)</sup> usually, but you can allocate it in the heap with `new StaticJsonBuffer<200>()`

<sup>(2)</sup> if allocated on the stack, see <sup>(1)</sup>

<sup>(3)</sup> there is a workaround (see issues [#72](https://github.com/bblanchon/ArduinoJson/issues/72) and [#115](https://github.com/bblanchon/ArduinoJson/issues/115)) for those who are looking for troubles.

### Why does my ESP8266 crashes?

There is a known bug in [Arduino core for ESP8266 WiFi chip](https://github.com/esp8266/Arduino) that has been fixed on [August 25th 2015](https://github.com/esp8266/Arduino/commit/47b7bcbeb5d8640205a4d9c2acd8b3817fd3caaa).

Please make sure you're using a newer version before posting a new issue.
As I'm writing theses lines, you need to use the "staging" version because the "stable" version is too old.

See also: [issue #101](https://github.com/bblanchon/ArduinoJson/issues/101) and [issue #125](https://github.com/bblanchon/ArduinoJson/issues/125).

### The Serial console if empty!

Some platforms need some time to initialize the serial port.
In that case, you need to add a `delay()` in the setup.

See issue [#112](https://github.com/bblanchon/ArduinoJson/issues/112).

### I found a memory leak in the library!

This is very unlikely. You're probably using the library incorrectly.

The typical problem comes from reusing a `JsonBuffer` several time.
Each time you call `parseArray()`, `parseObject()`, `createArray()` and `createObject()`, you consume memory in the `JsonBuffer`.
To avoid running out of memory, you should discard unused data as soon as possible.

The recommended practice is to do the JSON handling in a dedicated function, with a local `JsonBuffer` that will be automatically reclaimed when the function exits.
This means that you cannot return a `JsonArray` or a `JsonObject` from that function, because they would contains dangling pointers to what used to be the `JsonBuffer`.
Instead, you should convert the content of the `JsonArray` to a custom array or `vector`; or the content of the `JsonObject` to your own data structure.

This seems like a constrain, but remember that you're programming for an embedded platform with very limited resources; and that requires special techniques.

A positive side effect of following this recommandation is that the code is safe and memory efficient. It also encourage the separation of responsibilities: the function is only in charge of the JSON serialization an no specific JSON data leaks elsewhere is the program.