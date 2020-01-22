EnTT is mostly templates and lambdas, and neither of those make for very good error messages. Here's how to interpret the various garbage messages you may be presented with.

**Errors**

- [x] [C2440](#c2440)
- [x] [`!has(entt)`](#-has-entt-)

<br>

### C2440

**Output**

```bash
error C2440: '<function-style-cast>': cannot convert from 'initializer list' to 'Type'
```

**Cause**

Likely caused by `assign<A>()` and passing the wrong arguments for initialising `A`.

**Reproducible**

```cpp
struct A {
  float number;
  const char* text;
};

entt::registry registry{};
auto entity = registry.create();
registry.assign<A>(entity, "Hello", 5.0f);  // Notice the reversed arguments
```

### C0000

**Output**

```bash
...
```

**Cause**

Likely caused by `view<A, B, C>` not lining up e.g. `each(A&, B&)`, notice the missing `C&`.

<br>

### `!has(entt)`

You tried `registry.assign<A>(entity)` but `entity` already had `A` assigned. That's undefined behavior. Try either making sure it isn't already assigned, or use `registry.assign_or_replace<A>(entity)` if A pre-existing component is ok.