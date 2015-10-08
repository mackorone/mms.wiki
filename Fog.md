Tile fog is a mechanism for determining exactly where the mouse has and hasn't
been. It's implemented as a partially transparent polygon that's overlayed over
each tile. It can be controlled programatically as follows:

```c++
mouse-setTileFogginess(true);
```

However, most users won't find it super 
