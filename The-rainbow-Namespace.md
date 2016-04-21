By default RaibowJS will expose a global variable in the browser named rainbow which is an object used as a namespace to hold all the rainbow functionality.

##Functions
rainbow will provide some functions to operate with colors.

rgb to hsv conversion
```
let hsv = rainbow.rgb2hsv(r,g,b);
```

hsv to rgb conversion
```
let rgb = rainbow.hsv2rgb(h,s,v);
```

#Constructors (classes)
rainbow also has two constructors to create color and scheme objects.

color constructor
```
let myColor = new rainbow.Color([config]);

```

scheme constructor
```
let myPalette = new rainbow.Scheme([config]);
```