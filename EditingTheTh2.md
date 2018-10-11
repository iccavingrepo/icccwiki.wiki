### Editing the .th2 file using Xtherion map editor

#### Wall lines
Let's look again at the rendered pdf of our cave.

![Xtherion](https://i.postimg.cc/RZznmbxD/fourth_pitch_xth.png)
![pdf](https://i.postimg.cc/HWRyZkZH/fourth_pitch.png)

The first thing we notice is that the walls are not all connected as one continuous line. We should fix this, as this will help therion build a 3d model of the cave (a `.lox` file, opened in loch, therion's native 3D cave viewer). 

Notice that when you select a wall line in Xtherion, the selected object becomes red. Also notice the yellow tick appearing at the extremity of the line segment: this yellow tick should point into the cave. 

![wall 1](https://i.postimg.cc/2SC2dLQc/wall_1.png)

If it isn't (as seen above), you should tick the 'reverse' box on the right panel and now, the tick should point in the right direction. 

![wall 1](https://i.postimg.cc/Jhnxvwdj/wall_2.png)
![Wall 3](https://i.postimg.cc/CxJJcMJF/wall_3.png)

Now, to fill the gaps between walls or get rid of any overlap that may have occurred, you should move the end of a segment to coincide with the next, and make your way around the cave in this fashion until all the wall ticks are facing *into* the cave, and all the gaps are filled.

![Wall 4](https://i.postimg.cc/cJbhNDV2/wall_4.png)
![Wall 5](https://i.postimg.cc/wvRVxXzv/wall_5.png)


Recompile and notice the difference.

[![wall_6.png](https://i.postimg.cc/XNc2rgFG/wall_6.png)](https://postimg.cc/9z0PSZLC)

#### Labels and points

It is likely that any labels written whilst surveying with Topodroid will end up in the wrong place, overlapping with passages, etc... This is when I look at the pdf output and decide where to move the labels to, and which size they should appear.

To move the labels, simply hover over a green dot to bring up its attributes, select by clicking and change options such as: `-scale <xs s m l xl>`, `-orientation <0-360>` and `-text <"your text">`.


[Change the basics of the layout!](LayoutBasic)
[back to menu](Therion)