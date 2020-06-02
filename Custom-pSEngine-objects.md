On this page, you can find a description of every objects handled by pSEngine that makes things easier. Here, we will talk about two classes : `Vector` and `Point`.

# Vectors
pSEngine implements an easy for you to create and manage 2D Vectors (3D is currently not supported for each functions). You can create a 2D Vector by running the following command :
```javascript
  // pointing 2 meters to the right (X axis) and 3 meters to the top (Y axis)
  // Vector will be drawn in red (default color is white) and displays his name (r)
  let v = new Vector(2, 3, 'red', '\\vec{r}');
```

## Drawing
To draw a vector to the screen, just use the following command inside your `draw` object loop :
```javascript
  // Draw the v Vector to the screen (from (0, 0) to (2, 3) meters)
  v.draw();

  // Draw the v Vector, starting at (3, 3) meters and ending at (3+2, 3+3)=(5, 6) meters
  v.draw(new Vector(3, 3));
  
  // Draw the v Vector with a head size of 10 pixels (default 5 px)
  // and with a stroke weight of 2 pixels (default 1 px)
  v.draw(new Vector(0, 0), 10, 2);
```

## Usual functions
Vector allows you to use the following commands :
 - `v.set(x, y, z)` to set the Vector coordinates
 - `v.setName(name)` to change the name
 - `v.copy()` to get a copy of the Vector (warning : these function only copies coordinates)
 - `v1.equals(v2)` or `v1.equals(x, y, z)` to check if the coordinates between the two parameters are the same
 - `v.clear()` return this Vector with coordinates set to (0, 0, 0)
 - `v.toString()` return A String representation of the object

## Usual math functions

## Advanced math Vector operations
