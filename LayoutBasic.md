### Basic elements of the layout

#### Short layout in the .thconfig file

To start personalising what you wish to display in the final pdf, let's look at the following code:

```
layout local
  legend on 
  map-header se 0 100
endlayout
```

Let's add this code to the `.thconfig` file, as below and recompile, comparing the results with the previous map.

```
source M19.th

layout local
  legend on 
  map-header se 0 100
endlayout

export map -projection plan -o M19_plan.pdf -layout local
```

Notice we've added the option `layout local` to our export line, to tell the compiler which layout options to use when processing the data files.

[next lesson: advanced map generation](AdvancedMaps)

[back to the menu](Therion)
