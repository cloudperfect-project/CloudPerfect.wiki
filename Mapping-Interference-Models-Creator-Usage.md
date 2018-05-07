Online guide for the usage of the Model Creator UI Tool

# Structure of the Tool and relation to provided scripts
The Model Creator is a UI tool (modelcreator.m) in order to guide the creation of prediction models (nnscript.m) based on Artificial Neural Networks. The network design is optimized through the use of a Genetic Algorithm (createmodel.m). The entry point for the user is the modelcreator.m, which can be launched through the Octave environment or by just using the run batch file.

# Usage of the tool
## Mode Selection
In the first screen, the user needs to select the mode of usage, which includes the
* creation of a single, independent model, by providing the training set, consisting of multiple lines of performed indicative executions and the respective outputs
* creation of a cascading model. The cascading model is a combination of baseline models that may feed their output as input to another model. The process of creating the cascading model is exactly the same as the single one, with the difference that information about which model ID it should feed as input or output is provided.
![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/Mapping_Interference/DocImages/cascade_image.png)
* acquisition of prediction, based on a row file that indicates the inputs to the model   
![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/Mapping_Interference/DocImages/menu1.png)

## Mode Execution
### Single model options
The Single model options appear in the following figure:
![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/Mapping_Interference/DocImages/singlemodel.png)

ModelID is the indicator and is assigned by the user arbitrarily. However if an existing modelID is assigned, then the results of this run will overwrite all pre-existing results.

InputFile option is the absolute path to the training dataset file. The input file format should be a csv text file, including the training inputs and outputs as columns. As an example, in the following figure the provided csv has 3 columns (which are the inputs will be defined in the next NumInputs parameter):
![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/Mapping_Interference/DocImages/csvformat.png)

WorkDir is the location of the top level directory in which model storage will be performed. Inside this dir, separate folders per modelID will be created in order to store the execution results.

NumInputs is the number of columns of the training set that refer to the model inputs. The remaining columns will be considered as outputs of the model. For the previous example, the number of inputs is two, therefore the third column will be automatically considered as the predicted output.

During execution, the scripts optimize the design of the network, a process that is printed in the output.

### Cascading models inputs
The options of the cascading models mode appears in the following figure:
![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/Mapping_Interference/DocImages/cascadingmodel.png)

The only difference with relation to the single model creation is the documentation of the ModelIDIn and ModelIDOut parameters, which are stored and used during the get prediction functionality.

### Get prediction
The UI also offers the ability to get predictions based on a given modelID (even though the primary acquisition of predictions is anticipated to be through the respective REST interface of the Estimation Server). 

![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/Mapping_Interference/DocImages/getprediction.png)

The difference in the options case is the fact that now the inputs are an array of input values for the model inputs, for which the respective predicted outputs will be created.

## Results evaluation and storage
Results are stored in a local folder (same as the location of the modelcreator.m script), in a subdirectory /modelID. Inside the directory, all model variations are stored in the subdirectory /variations (if the user opts for the storage in the final menu dialog), while the best model is stored and annotated as netModelID.mat file. This is the model based on which the predictions will be made. At the end of the execution, statistics for the created models are portrayed. 
![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/Mapping_Interference/DocImages/OutputStats_Model_creation.png)

In the end, the user can decide whether they want to keep the created model or delete all outcomes (if the model accuracy is not sufficient). In this case the process needs to be repeated from the beginning.






