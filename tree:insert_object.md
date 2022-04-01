The object should be a table, must have center and size

```
for i=1,1000 do 
    local x = math.random(0,8000)
    local y = math.random(0,8000)
    local z = math.random(0,8000)
    local coords = vector3(x,y,z)
    local width,length,hight = 1.0,1.0,1.0
    tree:insert_object("egg",{
        center = coords,
        size = vector3(width,length,hight),
        whatisthat = "egg"..(i)
    })
end
```

```
for i=1,1000 do 
    local x = math.random(0,8000)
    local y = math.random(0,8000)
    local z = math.random(0,8000)
    local coords = vector3(x,y,z)
    local radius = 2.0
    tree:insert_object("ball",{
        center = coords,
        size = vector3(radius ,radius ,radius ),
        whatisthat = "ball"
    })
end
```