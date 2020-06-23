This page describes how to run a subject through Virtual Brain Experiment 1.

First, download the builds and scripts needed for Experiment 1 [here](https://github.com/SchlossVRL/UW-Virtual-Brain-Project/releases/tag/v1.0).

Edit the `VirtualBrain.py` script so it has the correct filepaths for your system. It needs to know where the builds are located, where to write data to on the local machine, and where to write data to on the network drive. You'll need to change values of the 'BuildsFolder', 'LocalOutputDataFolder', and 'NetworkOutputDataFolder' variables in the 'VirtualBrain' class. If you're not interested in writing data to the network drive, just change that variable to a filepath on your local machine.

The 'VirtualBrain.py' script needs to be run once for each subject. 