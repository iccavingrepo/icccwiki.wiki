## How xTherion works

The xtherion compiler makes use of three types of files, cave.th, cave-p.th2 and cave.thconfig*

cave.th contains the basic data of where survey stations are relative to one another, this is the equivalent of the .svx file in survex with some minor differences.
cave-p.th contains the information about where the cave walls are, which areas are water etc... almost everything you see on the final pdf output.
cave.thconfig* contains the compiling commands and controls which types of output we generate from the data.
All are written in THERION language.