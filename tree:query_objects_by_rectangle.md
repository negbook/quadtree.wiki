Just like tree:query_points_by_point but we use a rectangle area to search the query.
```
local results = tree:query_objects_by_rectangle("egg",{
    center = vector3(222.0,4000.0,30.0),
    size = vector3(400.0,400.0,400.0)
})
print("object by rectangle",#results)
for i=1,#results do
    print(results[i].whatisthat)
end 
```