# Installation Guide for Model Creator Tool

## Install dependencies
The Model Creator tool is a UI tool on top of GNU Octave, exploiting the latter's nnet (for neural networks) and ga (Genetic Algorithms) packages. Thus the dependencies for the tool include:
* GNU Octave version 4.0.3 (installation instructions at: https://www.gnu.org/software/octave/download.html)
* ga-0.9.8 forge package
* nnet-0.1.13 forge package

For installing  individual packages, generic instructions can be found here: 
* https://www.gnu.org/software/octave/doc/interpreter/Installing-and-Removing-Packages.html

In a nutshell, from within the Octave environment, installation of the aforementioned packages can be performed as follows:
* pkg install -forge ga-0.9.8.tar.gz
* pkg install -forge nnet-0.1.13.tar.gz

Alternatively, the user can download manually the tar.gz files, set the working dir of Octave to the location of local storage of the files and use the following commands:
* pkg install ga-0.9.8.tar.gz
* pkg install nnet-0.1.13.tar.gz
 
## Download of Model Creator tool
The tool's script bundle can be downloaded as a zip file (ModelCreator.zip) from 
* https://github.com/cloudperfect-project/CloudPerfect/tree/master/Mapping_Interference/ModelCreator

You can extract it in any location on the local disk.

### Run scripts through Octave GUI
In order to set the working directory in Octave to target the downloaded bundle, you need to navigate to the target location through the respective browser box in the Octave UI
![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/Mapping_Interference/DocImages/setworkingdir.png?raw=true)

Following this, the Model Creator tool can be launched through the Octave UI with the following command:
* modelcreator

and the result should be:
![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/Mapping_Interference/DocImages/launch.png?raw=true)

### Run scripts through a batch file
In the extracted files just double-click the run batch file and the GUI of the tool will be popped-up.
(The intallation path of the Octave should be C:\Octave\Octave-4.0.3 If not just edit the OCT_HOME variable in the batch file) 
