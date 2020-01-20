This page is for unintuitive behavior of EnTT worth looking out for, and avoiding if you can.

<br>

### Unitialised Entity

Try and initialise your entities with `entt::null`.

- [See issue](https://github.com/skypjack/entt/issues/375)

```cpp
struct MyComponent {
  entt::entity entity { entt::null };
};
```

..otherwise you may run into this.

```cpp
// Somewhere in your project
auto some_entity = registry.create();

// Elsewhere in your project
struct SomeData {
  entt::entity entity;
};

SomeData data;
registry.valid(data.entity);  // Yes
```

Because an unitialised entity carries an integer value of `0`, which is also assigned to the first entity you `registry.create()`, which confuses the registry (and user).

<br>

### Sorting with `on_construct`

It can be tempting to maintain a sorted pool by sorting whenever a new component is introduced.

```cpp
struct Position2i {
  int x { 0 };
  int y { 0 };
};

void sort_position2i() {
  registry.sort<Position2i>([](const entt::entity lhs, const entt::entity rhs) {
      return registry.get<Position2i>(lhs).y < registry.get<Position2i>(rhs).y;
  });
}

registry.on_construct<Position2i>().connect<&sort_position2i>();
```

And although this will work, it can have some subtle reprecussions.

```cpp
registry.view<Position2i>().each([](const auto& position) {
  auto other_entity = registry.create();
  registry.assign<Position2i>(other_entity, position);
});
```

What do you expect will happen?

How about this?

```cpp
registry.view<Position2i>().each([](const auto& position) {
  auto other_entity = registry.create();
  auto& other_position = registry.assign<Position2i>(other_entity);
  other_position.x = position.x;
});
```

The trouble is that sorting may shuffle the pool of `Position2i` components around, breaking any references you already have to it. In the former case, sorting happens after accessing the original position, and *should* be safe. In the latter, sorting happens and then access happens. It may or may not work, depending on whether a reallocation occurs or not. If it doesn't - and it may not - then it'll work. The result is that your program sometimes gets garbage, and sometimes it does not. Gotcha.