# Group

Groups are always up-to-date and contain all entities matching the specified matcher.

```csharp
var movables = pool.GetGroup(Matcher.Movable);
var count = movables.count; // count is 0, the group is empty

var entity1 = pool.CreateEntity().IsMovable(true);
var entity2 = pool.CreateEntity().IsMovable(true);

count = movables.count; // count is 2, the group contains the entity1 and entity2

var movableEntities = movables.GetEntities();
foreach (var e in movableEntities) {
    // Do sth
}

pool.DestroyEntity(entity1);
pool.DestroyEntity(entity2);

count = movables.count; // count is 0, the group is empty
```