Search query arround the point. You can put a radius into pramas #2
```
local point = vector3(1.0,1.0,30.0)
local results = tree:query_objects_by_point("egg",point)
print(#results)
```

```
local point = vector3(1.0,1.0,30.0)
local radius = 5.0
local results = tree:query_objects_by_point("ball",point,radius)
print(#results)
for i,v in pairs(results) do 
    print(v.hello)
end 
```