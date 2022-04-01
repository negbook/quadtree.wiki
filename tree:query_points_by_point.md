Search query arround the point. You can put a radius into pramas #2
```
local point = GetEntityCoords(PlayerPedId())
local result = tree:query_points_by_point(point)
print("points by point",#result)
for i,v in pairs(result) do 
    print(i,v)
end 
```

```
local point = GetEntityCoords(PlayerPedId())
local searching_radius = 3.0
local result = tree:query_points_by_point(point, searching_radius)
print("points by point",#result)
for i,v in pairs(result) do 
    print(i,v)
end 
```