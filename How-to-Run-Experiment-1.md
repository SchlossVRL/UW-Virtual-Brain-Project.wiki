This page describes how to run a subject through Virtual Brain Experiment 1.

First, download the builds and scripts needed for Experiment 1 [here](https://github.com/SchlossVRL/UW-Virtual-Brain-Project/releases/tag/v1.0).

Edit the `VirtualBrain.py` script so it has the correct filepaths for your system. It needs to know where the builds are located, where to write data to on the local machine, and where to write data to on the network drive. You'll need to change values of the `BuildsFolder`, `LocalOutputDataFolder`, and `NetworkOutputDataFolder` variables in the `VirtualBrain` class. If you're not interested in writing data to the network drive, just change that variable to a filepath on your local machine.

The `VirtualBrain.py` script needs to be run once for each subject. The script will ask for a PID and then a Subject Code. Enter them now.

![PID](https://github.com/SchlossVRL/UW-Virtual-Brain-Project/blob/master/Images/pid.png)

![Subject Code](https://github.com/SchlossVRL/UW-Virtual-Brain-Project/blob/master/Images/subject_code.png)

The order of lessons is determined by the PID. There are 4 orders total. Each lesson begins with a practice room, followed by the lesson itself. The script will display which section of the lesson is about to begin, and which display (**PC** monitor or **Oculus** headset) it will run on. When the participant is ready, press **Enter** to launch the lesson.

![Begin PC practice](https://github.com/SchlossVRL/UW-Virtual-Brain-Project/blob/master/Images/practice.png)

![Practice room](https://github.com/SchlossVRL/UW-Virtual-Brain-Project/blob/master/Images/practice_room.png)

Each section of the lesson starts paused. Press **Spacebar** to begin. When the participant has reached the end of the lesson, press **Escape** to exit the lesson.

After each section is finished, the script will ready the next section. Again, press enter when ready.

![Begin PC lesson](https://github.com/SchlossVRL/UW-Virtual-Brain-Project/blob/master/Images/lesson.png)

This will continue with the next lesson on the next platform

![Begin Oculus practice](https://github.com/SchlossVRL/UW-Virtual-Brain-Project/blob/master/Images/vr_practice.png)

After all lessons are done, the experiment is over!