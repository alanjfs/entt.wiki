This first page is a quick reference for when you're looking to jog your memory. See table of contents to the right for a more detailed look.

<br>

### Members

- **create**
  - [x] [`entt::create<>`](#create)
  - [x] [`entt::assign<>`](#assign)
  - [ ] [`entt::remove<>`](#remove)
  - [ ] [`entt::replace<>`](#replace)
  - [ ] [`entt::destroy<>`](#destroy)
- **query**
  - [ ] [`entt::view<>`](#view)
  - [x] [`entt::has<>`](#get)
  - [x] [`entt::get<>`](#get)
  - [ ] [`entt::try_get<>`](#has)
- **events**
  - [x] [`entt::on_construct<>`](#on_construct)
  - [ ] [`entt::on_replace<>`](#on_replace)
  - [ ] [`entt::on_remove<>`](#on_remove)
  - [x] [`entt::observer()`](#observer)
  - [x] [`entt::collector()`](#observer)

<br>

### `create`

> `#include <entt/entity/registry.hpp>`

Create a new entity.

```cpp
entt::entity entity = registry.create();
```

- Entities are lightweight, akin to an identifier, as opposed to storing any actual data

**Examples**

```cpp
// Create in bulk..
std::vector<entt::entity> entities(10);
registry.create(entities.begin(), entities.end());

// ..with pre-assigned component
std::vector<entt::entity> entities(10);
registry.create<Position, Orientation>(entities.begin(), entities.end());
```

<br>

### `assign`

> `#include <entt/entity/registry.hpp>`

Create a new component.

```cpp
registry.assign<Position>(entity);
```

- Components are initialised on assignment
- Initialiser arguments are optional, but recommended
- Only one component type may exist per entity
- Calling `assign` with an already existing type throws an exception (in Debug)
- Use `replace` to replace a component
- Or `remove` followed by `replace` to re-trigger the `on_construct` handler
- `replace` triggers the `on_replace` handler, *not* `on_construct` (despite also being constructed)

**Examples**

```cpp
struct Position { float x, y, z; };
entt::entity entity = registry.create();
registry.assign<Position>(entity, 1.0f, 2.0f, 4.0f);
```

<br>

### `get`

Components can be explicitly queried from an entity.

```cpp
auto pos = registry.get<Position>(entity);
```

**Example**

```cpp
auto entity = registry.create();
registry.assign<Position>(entity);
registry.view<Position>().each([](auto entity, auto& pos) {
  // Iterating through all assigned Position components
});
```

```cpp
auto entity = registry.create();
registry.assign<Position>(entity);
auto pos = registry.get<Position>(entity);
```

You typically shouldn't `get` components, since you typically won't have an entity to work with. There are however exceptions, and [Event Handling](#event-handling) is one of them.

```cpp
void on_position_created(auto entity) {
  auto ori = registry.get<Orientation>(entity);
}
```

<br>

### `has`

Check whether an entity has a component with `ent::has`

```cpp
if (entt::has<Position>(entity)) {
  // do work..
}
```

**Example**

Iterating over components is both branchless and guaranteed to never hand you a `nullptr`. This is where [`view`](#view) is more pleasant to work with than `get`, but in the few cases where you need `get`, how can you be sure the component you're asking for exists?

```cpp
auto id = registry.try_get<Id>(entity);
if (id) {
  id.name = "Alan";
}

// Equivalent to
if (registry.has<Id>(entity)) {
  auto id = registry.get<Id>(entity);
  id.name = "Alan";
}
```

<br>

### `on_construct`

Call a function or method when a component has been constructed.

```cpp
entt::on_construct<Position>(&onPositionConstructed);
```

**Example**

In object-oriented programming, types have a constructor. Constructors come in handy when there is more to initialisation than just de-nullifying initial values. With `on_construct` you can achieve similar benefit, but in an ECS way.

```cpp
struct Position {
  float x, y, z;
};

void on_position_created(entt::entity ent, entt:registry& reg, Position& pos) {
  pos.x = 0.5;
  pos.y = pos.x / 2.0;
  pos.z = pos.x + pos.z;
}

// Attach event handler
registry.on_construct<Position>().connect<&on_position_created>();

auto player = registry.create();
registry.assign<Position>(player);  // <-- called here (after creation)
```

**Alternatives**

```cpp
// Equally valid argument signatures; less arguments is faster
void on_position_created_1(entt::entity ent, entt:registry& reg, Position& pos) {}
void on_position_created_2(entt::entity ent, entt:registry& reg) {}
void on_position_created_3(entt::entity ent) {}
```

<br>

### `observer`

> `#include <entt/entity/observer.hpp>`

Where `on_construct` executes a callback on the exact moment of a component being constructed, an `ent::observer` can defer a callback until explicitly called.

```cpp
entt::observer newPositions { registry, entt::collector.group<Position>() };

auto entity = registry.create();
registry.assign<Position>(entity);

for (const auto e : newPositions) {
  assert(e == entity);
}
```

| Member          | Description
|:----------------|:--------
| `entt::collector` | A.k.a. "rule", when to consider an event related to a given `observer`. Name inherited from the [Entitas](https://github.com/sschmid/Entitas-CSharp/wiki/Introduction-to-Entitas#Collector) project
| `entt::collector.group` | 