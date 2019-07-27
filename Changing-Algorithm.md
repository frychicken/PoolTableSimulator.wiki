Dependencies: ```WriteLogF.java``` and ```DrawAsk.java``` get it [here](https://github.com/frychicken/PoolTableSimulator/tree/master/makeJar)

**By changing the algorithm, I mean changing ```DrawTheLuigi.java``` because it is the "main" file**.

Download ```DrawTheLuigi.java```, [Customizer.jar](https://github.com/frychicken/PoolTableSimulator/blob/master/Customize/Customizer.jar) and change the following lines (if you want)

**Remember to delete** ```package libBezierFiveLines;``` at the top of each file

change the projected path (reflection line):

```java
// calculate the reflection line by finding the length between perpend line and projected line
	private void getPathSlope() {
		//calculating the intersection of the path and 400 (y)
		dapathx = (395 - toY)/( (supperBigNumber-toY)/((supperBigNumber/find_perpend_tan(toX))-toX)) + toX -4;
		//slope line perpendicular to the path
		double hps = (supperBigNumber-toY)/(supperBigNumber/((-1)*(400 - toX)/Math.abs(400 - toY)) - toX);
		// the slope of the normal line to the tangent line to the curve
		double fpt = ( (supperBigNumber-toY)/((supperBigNumber/find_perpend_tan(toX))-toX));
		// the slope of the tangent line
		double fd = ( (supperBigNumber-toY)/((supperBigNumber/find_derivative(toX))-toX));
		// find the x where they intersect
		double testx = (fpt*(toX-4) - fd*(395) + 395 - toY)/(fpt - fd);
		// find the y where they intersect
		double testy = fd*(testx - 395) + 395;
		double lengthd = 250;
		// calculating the length 400,400 to the normal line
		double length = Math.sqrt( Math.pow( (395 - testx), 2) + Math.pow( (395 - testy), 2));
		// calculate the x and y of the predicted path of the ball knowing the slope, length between points and the starting coords
		// since it gives two x's and y's


		if (dapathx >= 400) {
			// perpendicular to the curve
			coorx[0] = toX - lengthd*Math.sqrt(1/(1+ Math.pow(fpt, 2)));
			coory[0] = toY - fpt*lengthd*Math.sqrt(1/(1+ Math.pow(fpt, 2)));

			//tangent line
			coorx[1] = toX + lengthd*Math.sqrt(1/(1+ Math.pow(fd, 2)));
			coory[1] = toY + fd*lengthd*Math.sqrt(1/(1+ Math.pow(fd, 2)));
			coorx[2] = toX - lengthd*Math.sqrt(1/(1+ Math.pow(fd, 2)));
			coory[2] = toY - fd*lengthd*Math.sqrt(1/(1+ Math.pow(fd, 2)));
			// perpendicular to the path of the ball
			coorx[3] = toX - lengthd*Math.sqrt(1/(1+ Math.pow(hps, 2)));
			coory[3] = toY - hps*lengthd*Math.sqrt(1/(1+ Math.pow(hps, 2)));
			coorx[4] = toX + lengthd*Math.sqrt(1/(1+ Math.pow(hps, 2)));
			coory[4] = toY + hps*lengthd*Math.sqrt(1/(1+ Math.pow(hps, 2)));
			//reflection path
			coordsx = testx + length*Math.sqrt(1/(1+ Math.pow(fd, 2)));
			coordsy = testy + fd*length*Math.sqrt(1/(1+ Math.pow(fd, 2)));
		} 
		else {
			coorx[0] = toX + lengthd*Math.sqrt(1/(1+ Math.pow(fpt, 2)));
			coory[0] = toY + fpt*lengthd*Math.sqrt(1/(1+ Math.pow(fpt, 2)));
			if ((400 - dapathx <= 6.5) && toX >= 400) {
				coorx[0] = toX- lengthd*Math.sqrt(1/(1+ Math.pow(fpt, 2)));
				coory[0] = toY - fpt*lengthd*Math.sqrt(1/(1+ Math.pow(fpt, 2)));
			}
			coorx[1] = toX - lengthd*Math.sqrt(1/(1+ Math.pow(fd, 2)));
			coory[1] = toY - fd*lengthd*Math.sqrt(1/(1+ Math.pow(fd, 2)));
			coorx[2] = toX + lengthd*Math.sqrt(1/(1+ Math.pow(fd, 2)));
			coory[2] = toY + fd*lengthd*Math.sqrt(1/(1+ Math.pow(fd, 2)));

			coorx[3] = toX + lengthd*Math.sqrt(1/(1+ Math.pow(hps, 2)));
			coory[3] = toY + hps*lengthd*Math.sqrt(1/(1+ Math.pow(hps, 2)));
			coorx[4] = toX - lengthd*Math.sqrt(1/(1+ Math.pow(hps, 2)));
			coory[4] = toY - hps*lengthd*Math.sqrt(1/(1+ Math.pow(hps, 2)));

			coordsx = testx - length*Math.sqrt(1/(1+ Math.pow(fd, 2)));
			coordsy = testy - fd*length*Math.sqrt(1/(1+ Math.pow(fd, 2)));	
		}

	}
```

change ball and cue moving logic

```java

	// calculate the slope of the ball and the cue --> find the path of the ball and the cue
	private void ballAndStickLogic() {
		//if the ball moves
		if(ball_go) {
			// if the cue touch the ball
			if (stick_cy <= 400) {
				// ball keeps going until touches the curve
				if ((ball_y) <=toY) {
					ball_go= false;
					ball_kgo = true;
				}else {
					ball_y -= theSub; theSub+=1;
					// equation to find x according to y; shift right 395 and up 395 
					ball_x =  (int) (((ball_y-395)*(400-toX))/Math.abs(400-toY)) + 395;
				}    
			} else {stick_cy -= the_sub; the_sub +=2;} 
		} else if (ball_kgo) {
			// if ball passes 400, stops.
			if (ball_y > 400) {
				ball_kgo= false;
			}
			// ball bounce back 
			ball_y+=theSub; theSub -=1;
			//calculate the path using slope-line equation
			ball_x =  (int) (((ball_y - toY)/((coordsy-toY)/(coordsx - toX))) + toX-7);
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