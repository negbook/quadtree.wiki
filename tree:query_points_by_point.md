```
local result = tree:query_points_by_point(vector3(1.0,1.0,30.0))
print("point by point",#result)
for i,v in pairs(result) do 
    print(i,v)
end 
```