### Producing a first output

#### Creating a .thconfig file

Let's go back to our compiler window in xtherion, as below.

![the compiler window](https://i.postimg.cc/cH30bvnV/opening_screen.png)

The top window is where we'll be writing the code in the following steps, the bottom window is where the output info, warning and errors are displayed during the compilation of the map.

First, let's open a new file and save it as M19.thconfig.

Then, in the top window, we need to detail the source files we would like to compile, in our case, M19.th, and what kind of output we would like. For starters, let's display the centreline on a pdf. Type the following code: 

```
source M19.th
export map -projection plan -o M19_plan.pdf
```
and click on the clockworks icon in the middle of the screen to run the compilation.

First of all, the compilation should show a green box, indicating a successful render of the centreline. 

![successful compilation](https://i.postimg.cc/DwVsjMMZ/success_compil.png)

Navigate to the tutorial folder and notice that some additional files have appeared. `therion.log`, a transcript of the compilation run and `M19_plan.pdf`, our output file.

![new files created](https://i.postimg.cc/VvpMcGsK/new_files.png)

Let's open the pdf and notice how the the centreline and splays are displayed. There's a north arrow (here magnetic north, we will see later how this can be corrected), a scale and a few summary data about the cave like depth and length.

![overview of centreline](https://i.postimg.cc/V6sX90HW/centreline_pdf.png)

#### Including the scraps

Let's delve into why the drawn walls, blocks etc... we clearly saw in the .th2 file did not appear yet on our survey. 

Opening `M19.th` in a text editor of your choice, find the following lines:

```
# input "M19-1p.th2"
# input "M19-1s.th2"
```

The data recorded in the .th2 files is for the moment commented out. Let's remove the hashes here and look at the following lines:

```
  # map m1p -projection plan
  #   M19-1p
  # endmap
  # map m1s -projection extended
  #   M19-1s
  # endmap
```

These map objects are also commented out. We have a map called `m1p` which contains the `M19-1p` scrap object. Let's also uncomment these six lines and run the compilation again.

Below, we find that the PDF produced now contains a whole lot more information, namely, all the walls, points, pits, blocks etc... are nicely rendered. 

![success_overview](https://i.postimg.cc/nhY9hYHc/plan_first_compil.png)
![fourth pitch pdf](https://i.postimg.cc/HWRyZkZH/fourth_pitch.png)
![fourth pitch therion](https://i.postimg.cc/RZznmbxD/fourth_pitch_xth.png)

[Let's start editing the drawing](EditingTheTh2)

[back to menu](Therion)