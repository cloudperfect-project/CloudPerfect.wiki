# Structure of the Tool



# Usage of the tool

## Usage considerations
Usage considerations include the following aspects
* In order to enquire about a model ID, the aforementioned model should first be created through the Model Creator UI and uploaded on the server.
* In order to know the number of inputs needed by the model, the function GetModelInfo should be used first.
* For cases of multiple needed predictions, it is substantially faster to use the batch estimation mode, by providing an array of inputs for which predictions are needed. 

## Configuration options

## Model Upload
The overall folder <ModelID> created by the Model Creator UI tool should be uploaded to the server, since it includes except for the main model a set of model information on normalization intervals, needed inputs etc.

## API documentation
