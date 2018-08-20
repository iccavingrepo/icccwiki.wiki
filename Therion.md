# Wiki entry on Therion.

## A short introduction on Therion.

Why choose Therion? 

#### Loop closures
One of the main symptoms of the limitations of Inkscape arises when we need to close a survey loop. We might explore a new branch of cave or resurvey an older part and connect two stations on the mainline. The errors are redistributed all along the branches. Have a look at a .3d file of sistem Migovec coloured by loop closure error and you will see many of the branches have more than 10% error. 

When this happens the drawn walls of the cave may end up in the wrong place and therefore should be rescaled and rotated in a non-trivial way to match the new centreline, which ends up taking a lot of time. 

In Therion, the walls, pitch head, formations, areas of water or breakdown are tied to the centreline and automatically rescaled and rotated depending on the loop closures. In brief, once a bit of cave is drawn, it rarely needs to be manually redrawn again. 

#### Data and its representation
Therion keeps the data (what is there) and its representation (how we should display it) completely separate, hence the need for data files (.th and .th2) and compiler files (th.config*). In Therion, the visualisation of the data is added in METAPOST at a later phase of data processing. In Inkscape, one would simply draw a wall with a given line thickness attribute etc...

#### Modular and flexible display of the cave systems
Choosing what to show and what to hide on the surveys is very flexible on Therion. It is very simple to isolate one part of the cave and display a specific branch. Similarly, a single passage could be displayed with or without survey lines, with different symbols for the water. All this information on how to display the map is located in the .thconfig* file.

 
See the website for further details. The therion book is available on:

*  [How xTherion works](HowXTherionWorks)

*  [Template files](templates)

*  [Differences between SURVEX and THERION (some...)](SvxThDifferences)

* [The Migovec project on Therion](MigOnTherion)

## Useful links

* [A therion tutorial](http://wscc.darkgem.com/footleg/therion/Therion%20Tutorial%2015thMar2016.pdf)
* [the migovec resurvey project repository (GitHub)](https://github.com/tr1813/migovec-resurvey-project)
* [The Therion Book](https://therion.speleo.sk/downloads/thbook.pdf)
* [the SURVEX project](https://survex.com)
* [the THERION project](https://therion.speleo.sk)