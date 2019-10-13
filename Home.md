### Event Handling

When you've got a component requiring more complex initalisation, it can be a good idea to attach an event handler to its creation.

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
// Equally valid argument signatures; less is faster
void on_position_created_1(entt::entity ent, entt:registry& reg, Position& pos) {}
void on_position_created_2(entt::entity ent, entt:registry& reg) {}
void on_position_created_3(entt::entity ent) {}
```

<br>

### Iterate or Get

Components can either be iterated or retrieved from an entity.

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

### Checking for Liveliness

Iterating over components is both branchless and guaranteed to never hand you a `nullptr`. This is where `view` is more pleasant to work with than `get`, but in the few cases where you need `get`, how can you be sure the component you're asking for exists?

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