**# Installation **
The Allocation Optimizer is written in Python 2.7.12. For the installation of required prerequisites and software packages, please follow the instructions below.
1)   Ubuntu 16.04;
2)   Install python2 (the current version available in Ubuntu 16.04 is 2.7.12):
sudo apt-get install python
3)   Install Numpy module :
sudo apt-get install python-pip  
sudo pip install numpy

**# User Manual**
1. Tool input 

The user should store the time series throughput metrics of each VM in 2 separate files, one for transmitting and  the other for receiving throughput in the respective host directory. The files should be saved in the following formats, VM1.tx and VM1.rx for VM1. Directories can be named after the hosts. The file should contain only the timestamp and the throughput value and no header. An example of a .rx file has been presented and explained in table 1.

|                       |        |
| --------------------- | -------|
| 2017-12-09T00:00:00Z  | 354.4  |
| 2017-12-09T00:00:10Z  | 248.8  |
| 2017-12-09T00:00:20Z  | 316    |
| 2017-12-09T00:00:30Z  | 248.8  |
| 2017-12-09T00:00:40Z  | 248.8  |

2. Configuration file generation

The user needs to generate a configuration file named ‘configfile.ini’ in order to select and pass parameters to the source code. The parameters have been described in table 2.

| Parameter     | Range/value (in bit)  |     Explanation                                                       |
| ------------- | --------------------  | -------------------                                                   |
| min_edge      | 0                     | The lower edge of the first bin. The first bin depicts the first data rate state |            
| max_edge      | 10000000000           | The upper edge of the last bin or, the last bandwidth state. It should be equal to the maximum capacity of the host |
| bin_size      | 10 - 10000            | The width of the bins                                                 | 
| first_bin     | 10 - 10000            | The size of the first bin and the first data rate state.              |
| x             | 8000000000 or, <10 Gb | The overbooking factor                                                |       

The user should select the parameters and insert them in the ‘config.py’ script. From the command line interface/console, the user then runs ‘config.py’ script to generate the ‘configfile.ini’. The user should run the following command in the console to execute ‘config.py’.

python config.py


3. Execution of source code

After downloading the source code folder from git hub, the user should open the init.py script to insert necessary inputs. The set of inputs that need to be provided to the the script are stated below.

 1) configFile = ''/path to the source code directory/name of the configuration file to be
 generated.ini''
 2) cfgInit.createConfig(configFile, insert values to the parameters defined in config.py
 3) lfp.setPath(''/path to the monitored network throughput values for each running VM'')

The user should open a console and go to the directory of the source code. Then the user should type
the following command in the console to execute the source code.

python __init__.py

4. Tool Output
After starting the execution of the source code, a directory called ‘outputfolder’ will be created and the results will be stored into that particular folder.  The first 7 output files will be generated for each host. In the name of the files, after ‘_’, comes the host number, for example, host_0, host_1.  The output files have been explained in table 3.

| Output file     |            Explanation                     |     Example    |
| -------------   |           --------------------            | ------------------- |
| host_ | This file is a list of all throughput values of all VMs running inside a host|     |            
| hist_ | This file provides the discretised throughput values along with the data rate states | [(array([0,  10, 158, 183,   9,   0,   0,   0,   0,   0]), array([0.,   10000.,   20000.,   30000., 40000., 50000., 60000.,   70000.,   80000.,   90000.,  100000.])),.. |
| countervalues_ | It represents the occurrences of the throughput values for the respective  data rate states |     [array([0.,   10.,  158.,  183.,    9.,    0.,    0.,    0.,    0.,    0.]),.. |
| probabilities_ | This file carries the probabilities of the throughput values with respect to their data rate states | [array([ 0.,  0.02777778,  0.43888889,  0.50833333,  0.025, 0.,  0.,  0.,  0.,  0.        ]),.. |
| overlay_ | It provides the data rate states and the overlay output of the probabilities of all VMs in each host for each data rate state| [array([30000,40000,..,290000,300000]),array([0.00000000e+00,2.73158865e-02,..,0.00000000e+00,0.00000000e+00])] | 
| bwconv_ | This file provides pairs of data rate state with it’s overlay output from the previous output file ‘overlay_’. It depicts, for each data rate state, the probability of the bandwidth usage by all VMs in a host| [[30000,0.0],[40000, 0.027315886488340192], ..,[290000, 0.0], [300000, 0.0]] |
| highest_ | This file contains the maximum data rate state that has non-zero probability value | host_0 [90000, 9.645061728395062e-07] host_1 [80000,0.00016203703703703701] |
|sorted | It represents the hosts which are sorted based on their data rate states. They are sorted in an order where, the host with the least bandwidth usage appears at first and the order continues in that way. The file consists of arrays. In each array, the first element denotes the data rate state, the second element denotes the probability value of that state and the last element indicates the host. | [[80000, 0.00016203703703703701, 1], [90000, 9.645061728395062e-07, 0]] |
| hostsList | This file represents the final result of the tool which is the candidate hostlist. The file also consists of arrays and the structure of the arrays are same as in the file ‘sorted’. Inside the file, the hostlist follows the order from the most suitable host to the least suitable host. | [[80000, 0.00016203703703703701, 1], [90000, 9.645061728395062e-07, 0]] | 