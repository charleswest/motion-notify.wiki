Welcome to the motion-notify wiki!
Now that I have messages coming from the Linux box in the garage I propose to refactor this excellent script to remove Google references and to replace that function with either pushBullet or pushOver.  Since my work environment is Windows and I wish to deploy on Debian/Ubuntu via ssh I need to create small self contained scripts that test themselves.

The structure is as follows:
* Notify.py is the runnable version of the main program.  Most systems tests are run from here, unit testing for each sub routine are packaged with the module.
* every module will run independently from the command line, the cfg file is read where appropriate to eliminate the need for global variables.  
