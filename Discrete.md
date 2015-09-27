Available Mouse Commands
========================

For users writing their own algorithms, they should call any one of the
following functions in their code to receive input and generate output (Note
that the commands below assume that the user has a pointer to a MouseInterface
object, and the the variable name for the pointer is "m_mouse"):

    1) m_mouse->wallFront()
    2) m_mouse->wallRight()
    3) m_mouse->wallLeft()
    4) m_mouse->moveForward()
    5) m_mouse->turnRight()
    6) m_mouse->turnLeft()

Functions 1-3 return true or false values corresponding to whether or not there
is a wall to the front, right, or left of the robot. Functions 4-6 instruct the
robot to move forward, turn left, or turn right. No other functions are
provided to the user and all other functionality must be supplied else-where, 
as is the case with the actual MicroMouse robot.
