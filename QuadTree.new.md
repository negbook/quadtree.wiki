## QuadTree.new 
Init a quadtree for an area

## Example:
```
--Init a game map quadtree
local mapMinX, mapMinY, mapMaxX, mapMaxY = -3700, -4400, 4500, 8000
local mapMinZ, mapMaxZ = 8000, 8000
local mapCenter = vector3(mapMinX + (mapMaxX - mapMinX) / 2, mapMinY + (mapMaxY - mapMinY) / 2, mapMinZ + (mapMaxZ - mapMinZ) / 2)
local mapSize = vector3(mapMaxX - mapMinX, mapMaxY - mapMinY, mapMaxZ - mapMinZ)

local boundary = {
    center = mapCenter, --must
    game_center = mapCenter - vector3(0.0,0.0,mapMinZ + (mapMaxZ - mapMinZ) / 2),
    size = mapSize --vector3(width,length,hight)
}
-- the boundary must have center and size.
local maxcapacity = 4
local gamemap_tree = QuadTree.new(boundary, maxcapacity)

```