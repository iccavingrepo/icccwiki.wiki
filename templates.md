## Template files:
The file penny_falls.svx contains essentially the same data as penny_falls.th, in a slightly different format.

### The key SURVEX template:
```
; Survey of Penny falls
; A continuation of Ave Maria hall

*date 2018.07.22 ; Expedition Klic Globin
*title "Penny Falls"
*team "James Wilson" compass clino tape notes
*team "James Hooper" compass clino tape notes

;Data entered by David Kirkpatrick on 25/07/2018

*begin penny_falls
	
	*data normal from to tape compass clino ignoreall

	;Data
	1	2	4.12	93	56
	...


	;notes
	;STN1 is PSS
	...

*end penny_falls

*equate penny_falls.penny_falls.15 ave_maria.ave_maria.1 
```

### The key THERION template:

```
#Survey of Penny Falls, expedition Klic Globin
#A continuation of Ave Maria hall
#Data entered by David Kirkpatrick on 25/07/2018

survey penny_falls
	
	input "penny_falls-p.th2" # this is our therion 2D file containing lines, points and areas

	map m1-p -projection plan 
		penny_falls-p1 #including our first scrap in penny_falls-p.th2
	endmap

	map m2-p -projection plan
		penny_falls-p2 #including our second scrap in penny_falls-p.th2
	endmap

	join penny_falls-p1 penny_falls-p2

	centreline
		date 2018.07.22
		explo-team "James Wilson"
		explo-team "James Hooper"
		team "James Wilson" insts notes tape
		team "James Hooper" insts notes tape

		units length meters
    	units compass clino degrees
    	data normal from to length compass clino
    	1	2	4.12	93	56
		...


		#notes
		#STN1 is PSS
		...


	endcentreline

endsurvey
```
