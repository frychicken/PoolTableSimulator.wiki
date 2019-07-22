Dependencies: ```WriteLogF.java``` and ```DrawAsk.java``` get it [here](https://github.com/frychicken/PoolTableSimulator/tree/master/src/libBezierFiveLines)

**By changing the algorithm, I mean changing ```DrawTheLuigi.java``` because it is the "main" file**.

Download ```DrawTheLuigi.java```, [Customizer.jar](https://github.com/frychicken/PoolTableSimulator/blob/master/Customize/Customizer.jar) and change the following lines (if you want)

**Remember to delete** ```package libBezierFiveLines;``` at the top of each file

change the projected path (reflection line):

```java
	private void getPathSlope() {
		//calculating the intersection of the path and 400 (y)
		dapathx = (400 - toY)/( (supperBigNumber-toY)/((supperBigNumber/find_perpend_tan(toX))-toX)) + toX -4;

		// the slope of the normal line to the tangent line to the curve
		double fpt = ( (supperBigNumber-toY)/((supperBigNumber/find_perpend_tan(toX))-toX));
		// the slope of the tangent line
		double fd = ( (supperBigNumber-toY)/((supperBigNumber/find_derivative(toX))-toX));
                // find the x where they intersect
		double testx = (fpt*(toX-4) - fd*(395) + 395 - toY)/(fpt - fd);
                // find the y where they intersect
		double testy = fd*(testx - 395) + 395;
		// calculating the length 400,400 to the normal line
		double length = Math.sqrt( Math.pow( (395 - testx), 2) + Math.pow( (395 - testy), 2));
		// calculate the x and y of the predicted path of the ball knowing the slope, length between points and the starting coords
		// since it gives two x's and y's
		if (dapathx >= 400) {
			coordsx = testx + length*Math.sqrt(1/(1+ Math.pow(fd, 2)));
			coordsy = testy + fd*length*Math.sqrt(1/(1+ Math.pow(fd, 2)));
		}
		else {
			coordsx = testx - length*Math.sqrt(1/(1+ Math.pow(fd, 2)));
			coordsy = testy - fd*length*Math.sqrt(1/(1+ Math.pow(fd, 2)));	
		}

	}

```

Change paint() 

```java
public void paint(Graphics g) {
		getTopCurve();
		drawInformation(g);
		drawCurve(g);
		drawCoords(g);    	
		drawBall(g);
		drawNormalLineAndPathBall(g); 
		drawPathBounceBack(g);       
		drawStick(g);
		drawTangentLine(g);
		initComponents(g);
		ballAndStickLogic();
		getPathSlope();
		writedalog();
	}

```

After changing, run ```Customizer.jar```

choose ```DrawTheLuigi.java``` and ```PoolSimulator.jar```