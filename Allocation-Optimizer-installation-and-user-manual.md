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
| min_edge      | 0                     | The lower edge of the first bin. The first bin depicts the first data 
                                          rate state                                                            |                                                                                    
| max_edge      | 10000000000           | m                                                                     |
| bin_size      | 10 - 10000            |                                                                       |
| first_bin     | 10 - 10000            |                                                                       |
| x             | 8000000000 or, <10 Gb |                                                                       |