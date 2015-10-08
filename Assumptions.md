Here is a list of implicit assumptions that the simulator makes. I thought it'd
be a good idea to keep a list of them, though I don't imagine this to be
terribly useful to anyone.

* Differential drive
    * Two wheeled
    * Both wheels are parallel
    * Both wheels are perpendicular to the line that connects their centerpoints
    * The motors are mounted opposite - that is, a counter-clockwise rotation of the
      left wheel will pull the robot backwards, which a counter-clockwise rotation of the
      right wheel will pull the robot forward.
* For a discrete interface, we assume that the mouse can rotate freely in a square
