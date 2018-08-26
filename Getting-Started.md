# Setup a new project
Setup new Daisy project

A Daisy project consist of one shared project area and one (or many) local workareas.

The shared project area is where all the files in your project is stored and the local workarea is where your own setup is stored and where you run Cadence from.

Create shared project area
So lets create an example project. The project area should be placed in ~/Projects/shared, it will be called DaisyExamplePA, the default group will be eks and we will use the ams180 PDK. You can check the available PDKs by running /site/edu/es/DAISY/bin/daisyListPDKs.sh

Open a terminal and write
# /site/edu/es/DAISY/bin/daisySetupNewProj.sh ~/Projects/shared/ DaisyExamplePA eks ams180

This creates the project area under ~/Projects/shared/DaisyExamplePA/daisyProjSetup, take a look and see what's there!

# ls -l ~/Projects/shared/DaisyExamplePA
drwxrws---  2 marni16 eks  3 Feb  9 11:42 bin
drwxrws---  2 marni16 eks  2 Feb  9 11:42 cds
drwxrws---  2 marni16 eks  3 Feb  9 11:42 cshrc
drwxrws---  2 marni16 eks  2 Feb  9 11:42 doc
drwxrws---  2 marni16 eks  4 Feb  9 11:42 info
drwxrws---  2 marni16 eks  3 Feb  9 11:42 m
drwxrws---  2 marni16 eks  4 Feb  9 11:42 oa
drwxrws---  2 marni16 eks  2 Feb  9 11:42 sim
drwxrws---  2 marni16 eks  3 Feb  9 11:42 skill

For now the important folder is “info”. It contains the daisyDdcs.txt file which defines the DDC:s the project will contain. A DDC, or design-data collection/container, is a ???

So our next step is to modify this file and add the DDC:s we want.
# vim ~/Projects/shared/DaisyExamplePA/daisyProjSetup/info/daisyDdcs.txt
(i)
Rectifier
(esc)
:wq

Now it is time to “source” our project, that is, setup all environment variables so we can start working on our project.

# source ~/Projects/shared/DaisyExamplePA/daisyProjSetup/cshrc/tcshrc

This creates one folder for each DDC under ~/Projects/shared/DaisyExamplePA/.

Create workarea
Now we will create our workarea. Do this by running the commands:
# cd ~
# /site/edu/es/DAISY/bin/daisySetupProj.sh $LOCALPARENTDIR $NAME $PROJAREA
Where $LOCALPARENTDIR is the folder which you want to store your workarea under, $NAME the name you want to use and $PROJAREA the directory to the project area, you can use $PROJAREA if you sourced the tcshrc file previously.

Then edit your ~/.$NAME and add (depending on your PDK and preferences):
module load cadence/6.16.120
module load cadence/MMSIM14.10.765

setenv CDS_AUTO_64BIT "EXCLUDE:virtuoso"

Now we can source the workarea source file, ~/.$NAME.
# source $NAME

Next run:
# daisyUpdateDdcs.sh
this setups the DDCs so you can access them.

And to conclude the setup, run:
# daisyOpen
to fix all permissions.

Finally your project is setup and you can start working! Run
# cad
in the same terminal where you sourced your workarea source file and Cadence will start.
