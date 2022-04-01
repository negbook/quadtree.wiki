Just like tree:query_points_by_point but we use a rectangle area to search the query.
```
print("get near points by rectangle",#tree:query_points_by_rectangle({
    center = vector3(222.0,4000.0,30.0),
    size = vector3(400.0,400.0,400.0)
}))
```