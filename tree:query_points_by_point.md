```
local point = GetEntityCoords(PlayerPedId())
local result = tree:query_points_by_point(point)
print("point by point",#result)
for i,v in pairs(result) do 
    print(i,v)
end 
```