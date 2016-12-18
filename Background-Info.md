This file has code for a Python calculator. It was originally a Python experiment(I was new to Python at that point), but the objective slowly changed. The first few lines are part of my experimenting, so if you are using this for calculating purposes, please ignore them. They appear as little meaningless strings of numbers and forward slashes propping up before the menu.  I  have based some of this code off some sample code from the [Raspberry Pi site](https://www.raspberrypi.org/learning/secret-agent-chat/). 

I have made a modification to how the loop exits. This modification is made so that the loop exits cleanly. The old code said this:

    while True:
        while choice not in choices:


    exit()
            choice = '0'
While the new code says this:

    while not readytoquit:
        while not readytoquit and choice not in choices:

    readytoquit = True
            choice = '0'
If not for this modification, the Python IDE asks to kill the application, which is the result of the loop not exiting cleanly. Also, the loop might keep running while the app is closed, because the conditions for it to keep going might be met. This means it could unintentionally keep the processor running.

I hope you like my calculator!

P.S. I could not separate the lines of code between the while true statements and the code closing lines, though I meant to.
     