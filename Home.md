Welcome to the JsonDialogTree wiki!

This project consists of two parts:
1. Dialog class which implements dialog view model and processing
So in the end user has to indicate which dialog he wants to be display,
maps dialog properties with screen attributes, and dialog class does the rest.

Once dialog is processed (user reached the end of the dialog), event "finalize" will be raised.
During dialog processing, if user reached a place, where progress should be saved,
event "checkpoint" would be raised.

For that, there should be a json file, build according to json model.
To build that file, second and current part of project is in progress:
2. Interface to allow user to create dialog items, check them, test them and export to json format.