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