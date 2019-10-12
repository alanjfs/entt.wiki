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