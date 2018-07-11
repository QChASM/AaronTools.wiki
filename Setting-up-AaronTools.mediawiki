=Overview=
This tutorial will walk you through setting up AaronTools.

AaronTools is a collection of Perl modules for building, manipulating, and probing molecular structures, parsing Gaussian09 output files, and interacting with HPC queuing systems.

=Requirements for AaronTools=
#Perl (reasonably recent version)
#Perl modules Math::Vector::Real and Math::MatrixReal (available from CPAN)
#AaronTools

=Setting Up AaronTools=
(below, we assume you are using BASH or a related shell)

==Minimal Setup==
If you only wish to use AaronTools to build, manipulate, and probe molecular structures and to parse Gaussian09 output files, but not submit or monitor jobs, the minimal setup is as follows:

==1. Create a directory where you will keep the main files for AaronTools==
 cd /home/group/wheeler
 mkdir QChASM

The preferred way to set up AaronTools is to have one central copy of both codes in a location accessible by all members of a research group.
If group members wish to add their own custom ligands, TS libraries, etc., those are kept in $HOME/Aaron_libs

==2. Define an environmental variable QCHASM==
This will point to the directory you just created
 echo 'export QCHASM=/home/group/wheeler/QChASM' >> ~/.bashrc
==3. Define an environmental variable PERL_LIB==
This points to the directory where Math::Vector::Real and Math::MatrixReal are installed
 echo 'export PERL_LIB=/home/group/wheeler/Perl' >> ~/.bashrc
 source ~/.bashrc
==4. Change into $QCHASM and clone AaronTools from GitHub==
 cd $QCHASM
 git clone https://github.com/QChASM/Aaron.git
==5. Run tests==
To make sure everything is set up correctly and all required software is in place, you can run a series of quick tests
 cd $QCHASM/AaronTools/tests
 ./test_simple_install
This will run X tests, which cover basic functionalities of AaronTools.  Ignore any warnings unless there is an indication of a failed test. 
==6. Add AaronTools to your PATH==
 echo 'export PATH=$PATH:$QCHASM/AaronTools/bin' >> ~/.bashrc