Just like tree:query_points_by_point but we use a rectangle area to search the query.
```
local results = tree:query_points_by_rectangle({
    center = vector3(222.0,4000.0,30.0),
    size = vector3(400.0,400.0,400.0)
})
print("get near points by rectangle",#results)
for i,v in pairs(results) do 
    print(i,v)
end 
```