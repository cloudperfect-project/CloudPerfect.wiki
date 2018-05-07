# 1. Cloud Adopters
## Profiling of benchmarks (using the benchmarks VM)
### Preparation
On the physical host:

a. Make sure that the benchmarks VM is up and running. This VM must have all benchmarks and workloads already installed.
b. Find the PID of the benchmarks VM (Open a terminal on the physical machine and type: ps aux|grep "name of the vm" )
c. Find the IP of the benchmarks VM
d. (needed only for console mode execution) Edit the installation-path/profiler/benchmark-info.txt configuration file so that it looks as follows:

_installation-path_ <br>
_VM_PID_  <br>
_Host_IP,Host_interface_ <br>
_VM_IP,VM_User,Workloads_file,VM_User_pass,VM_Root_pass_ 

Where: <br>
	installation-path: The path that the tool is installed (set by default) <br>
 	VM_PID:  PID of the benchmarks VM <br>
 	Host_IP: Physical machine IP <br>
 	Host_interface: Physical machine Network Interface <br>
 	VM_IP: IP of the benchmarks VM <br>
 	VM_User: Benchmark VM Username <br>
 	Workloads_file: Full path of the workloads file (set by default) <br>
 	VM_User_pass: Benchmark VM User password <br>
 	VM_Root_pass: Benchmark VM root password  <br>
	
###  Execution
On the physical host open a terminal and navigate to the installation-path. Type: 
> `	sh profiler-run.sh	`


(a) To execute on console mode:
* When the message “Choose your profiling target. Type [a] for application or [b] for benchmarks>” appears, type “b”.
* When the message “Please type [f] if you want to use the respective configuration txt file, else press enter (GUI will appear)> ” appears type “f” (this will take input values from the file defined in step (d) of preparation).
* Provide the physical machine root password when asked.
* Depending on the benchmarks and the workloads provided the execution may take more than an hour. 
	
(b) To execute with graphical user interface mode:
 
* When the message “Choose your profiling target. Type [a] for application or [b] for benchmarks>” appears type “b”.
* When the message “Please type [f] if you want to use the respective configuration txt file, else press enter (GUI will appear)> ” appears press ENTER. A graphical interface appears which introduces a form with empty text fields.
![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/Profiling-Benchmarks-GUI.png)

* Specification of the fields (see step (d) of preparation):
		 <br>
-Workspace path: The installation path  <br>
	 <br>
Pidstat Info Group: <br>
-Process ID: Process ID of the application VM. <br>
-password: Password for executing commands under root privileges. <br>
 <br> <br>
TShark Info Group: <br>
-IP to monitor: IP of the VM to be monitored. <br>
-Ethernet card to monitor: The ethernet card on which tshark will capture traffic (the eth card of the physical host) <br>
-password: Password for executing commands under root privileges.
 <br> <br>
Benchmark Info Group: <br>
-VM IP: The IP of the Benchmark VM (used for the ssh command) <br>
-VM user: The user for the SSH command <br>
-Input File: The input file containing the commands for the workload execution. <br>
-password: Password for the user used for the SSH command <br>
-root password: Password for running commands under root privileges (in the Benchmark VM) <br>
		
* Fill the fields of the form and press the OK button. Then wait until the whole process is finished. 
	
Note: Execution can be monitored via the terminal. When the whole process has finished you can make sure that every executed command has been terminated with exit value 0.
	
###  Results
Output profiling results will be written in the “BenchmarkProfiles-trainingFile.txt”, which will be used as the training file for the classifier.

The aforementioned results file will contain some labels (benchmark-workload name) and numeric values (profile vector) in each line.
The profile vector is consisted of 23 values which represent the following pidstat and tshark output metrics (in the same order as provided in the results):
%user, %system, %guest, %CPU, CPU, kB_rd/s, kB_wr/s, kB_ccwr/s, minflt/s, majflt/s, VSZ Virtual Size, RSS, %MEM, cswch/s, nvcswch/s, number of packets, data byte rate (bytes/s), average packet size (bytes), average packet rate (packets/s).
Last four values of network metrics are provided both for the monitored IP acting as source as well as acting as destination.
 <br>
Detailed information about profile metrics can be found in CloudPerfect deliverable D2.3, sect. 5.1.1: Monitored Metrics per VM.
 
## Profiling and Categorizing the Application VM
### Preparation
On the physical host:
	
a. Make sure that the application VM is up and running.
b. Find the PID of the application VM (Open a terminal on the physical machine and type: ps aux|grep "name of the vm")
c. Find the IP of the application VM
d. (needed only for console mode execution) Edit the installation-path/profiler/application-info.txt configuration file so that it looks as follows: <br>

_installation-path_ <br>
_VM_PID,Exec_Time_ <br>
_Host_IP,Host_interface_ <br>

Where: <br>
	installation-path: The path that the tool is installed (set by default) <br>
	VM_PID:  PID of the benchmarks VM <br>
	Exec_Time: The time that the profiling of the application will run (in seconds) <br>
	Host_IP:  IP of the VM to be monitored <br>
	Host_interface: Physical machine Network Interface 
	
	
### Execution
On the physical host open a terminal and navigate to the installation-path. Type: 
> `	sh profiler-run.sh	`


(a) To execute on console mode:
* When the message “Choose your profiling target. Type [a] for application or [b] for benchmarks>” appears, type “a”.
* When the message “Please type [f] if you want to use the respective configuration txt file, else press enter (GUI will appear)> ” appears, type “f” (this will take input values from the file defined in step (d) of preparation).
* Provide the physical machine root password when asked.

The profiling will run based on the Exec_Time parameter provided in the configuration file and will then generate two profile result files in the profiler folder (Pidstat.txt and Tshark.txt).
Those files will be automatically provided to the classifier, along with the “BenchmarkProfiles-trainingFile.txt” (profiling of benchmarks must have already ran), which will finally return the application Category in the console.

(b) To execute on graphical user interface mode:
* When the message “Choose your profiling target. Type [a] for application or [b] for benchmarks>” appears, type “a”.
* When the message “Please type [f] if you want to use the respective configuration txt file, else press enter (GUI will appear)> ” appears, type ENTER.
* Then a graphical interface appears which introduces a form with empty text fields.
![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/Profiling-app-GUI.png)

* Specification of the fields:
		 <br>
-Workspace path: The workspace directory (see step (d) of preparation)  <br>
	 <br> <br>
Pidstat Info Group: <br>
-Process ID: Process ID of the application VM. <br>
-password: Password for executing commands under root privileges. <br>
 <br> <br>
TShark Info Group: <br>
-IP to monitor: IP of the VM to be monitored. <br>
-Ethernet card to monitor: The ethernet card on which tshark will capture traffic (the eth card of the physical host) <br>
-password: Password for executing commands under root privileges. <br>

* Fill the fields of the form and press the OK button.
	
* Two buttons (Start/Stop) will appear on the screen.	Press the Start button, wait until enough time  has passed (for the application to execute the defined workload) and then press the Stop button to save the profiles.
	
* Finally, in the Linux terminal, run the classifier script:
> `	sh ../classifier/classifier-run.sh	`
	
* The following GUI will appear. Please provide the training file (BenchmarkProfiles-trainingFile.txt) along with the profiling result files (Pidstat.txt and Tshark.txt) to calculate the application Category
![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/Classification-Tool-GUI.png)
Note: Execution can be monitored via the terminal. When the whole process has finished make sure that every executed command has been terminated with exit value 0. For other errors see the errors section.
	 
# 2. Cloud Providers
## Profiling of benchmarks (using Benchmarking Suite tool)
### Preparation
On the physical host:

a. Make sure that the Benchmarking Suite tool is properly installed, with its REST service up and running. <br> 
b. Create the PROFILES and CATEGORIES tables in MariaDB, by running the following SQL commands:
* CREATE TABLE CATEGORIES (id MEDIUMINT NOT NULL AUTO_INCREMENT,  vm_id CHAR(50),  category CHAR(30),  PRIMARY KEY(id));
* CREATE TABLE PROFILES (vm_id CHAR(50) NOT NULL PRIMARY KEY, usr FLOAT, system FLOAT, cpu DOUBLE, cpu_util FLOAT, cache_hits INT, cache_misses INT, VSZ FLOAT, RSS INT, MEM FLOAT, kB_rds FLOAT, kB_wrs FLOAT, d_rds FLOAT, d_wrs FLOAT, cpu_cycles FLOAT, Src_packs INT, Src_avBytess FLOAT, Src_avPacketSize FLOAT, Src_avPacketss FLOAT, Dest_packs INT, Dest_avBytess FLOAT, Dest_avPacketSize FLOAT, Dest_avPacketss FLOAT);
 
c. Find the Provider ID of the current Openstack service, as defined in the Benchmarking Suite tool configuration file <br>
d. Get a valid authentication token for Ceilometer API <br>
e. Edit the installation-path/profiler/benchmark-provider-info.txt configuration file so that it looks as follows:
 <br>
_installation-path_ <br>
_Benchmark_Suite_URL_ <br>
_Benchmark_Suite_Provider_ID,NeededVM_Type_Size,Workloads_file_ <br>
_Ceilometer_Host_IP,Ceilometer_Auth_token_
<br> <br>
where: <br>
installation-path: The path that the tool is installed (set by default) <br>
Benchmark_Suite_URL:  The REST API of the installed Benchmarking Suite tool <br>
Benchmark_Suite_Provider_ID: The Provider ID defined in the Bench Suite configuration file <br>
NeededVM_Type_Size: The type and size of the VMs that will execute the benchmarks (usually you can set “centos_micro”) <br>
Workloads_file: Full path of the workloads file (set by default) <br>
Ceilometer_Host_IP: The IP of the host where Ceilometer is installed (usually it is the same node, so you can set “localhost”) <br>
Ceilometer_Auth_token: A valid authentication token for accessing Ceilometer REST API  <br>
 <br>
### Execution
To execute the profiling/classification for all benchmarks, the execution script has to be called with the following parameters:
> `	sh profiler-run.sh passw benchmarks file -p	`
* passw should be replaced with the password of the respective Linux user 
* file should be replaced with the full path and name of the benchmark-provider-info.txt configuration file  
* Depending on the benchmarks and the workloads provided the execution may take more than an hour. 
	
Note: Execution can be monitored via the terminal. When the whole process has finished make sure that every executed command has been terminated with exit value 0.
### Results
Output profiling results will be saved in the local MariaDB. The profile vector is consisted of 22 values that represent the following Ceilometer metrics (slightly differentiated from the Cloud Adopter case):

* compute.node.cpu.user.percent
* compute.node.cpu.kernel.percent
* cpu 
* cpu_util
* perf.cache.references 
* perf.cache.misses
* memory.usage
* memory.resident
* hardware.memory.used /hardware.memory.total
* disk.read.bytes.rate
* disk.write.bytes.rate
* disk.read.requests.rate
* disk.write.requests.rate
* perf.cpu.cycles 
* network.outgoing.packets
* network.outgoing.bytes.rate
* network.outgoing.bytes / network.outgoing.packets
* network.outgoing.packets.rate
* network.incoming.packets
* network.incoming.bytes.rate
* network.incoming.bytes / network.incoming.packets
* network.incoming.packets.rate.

Detailed information about provider-mode profile metrics can be found in Openstack documentation:
https://docs.openstack.org/ceilometer/latest/admin/telemetry-measurements.html

*********************************************************************************
## Profiling and Categorizing an Openstack VM
### Preparation
On the physical host:
	
a. Retrieve the Virtual Machine ID that will be profiled/classified from the administrative environment of Openstack
b. Get a valid authentication token for Ceilometer API
c. Edit the installation-path/profiler/application-provider-info.txt configuration file so that it looks as follows:

_installation-path_ <br>
_VM_ID,Exec_Time_ <br>
_Ceilometer_Host_IP,Ceilometer_Auth_token_ <br>
 <br>
Where: <br>
installation-path: The path that the tool is installed (set by default) <br>
VM_ID:  The ID of the VM <br>
Exec_Time: The time that the profiling of the application will run in seconds (usually set to 300) <br>
Ceilometer_Host_IP: The IP of the host where Ceilometer is installed (usually it is the same node, so you can set “localhost”) <br>
Ceilometer_Auth_token: A valid authentication token for accessing Ceilometer REST API <br>
	
### Execution
To execute the profiling/classification for all benchmarks, the execution script has to be called with the following parameters: <br>
> `	sh profiler-run.sh passw application file -p		 `

* passw should be replaced with the password of the respective Linux user 
* file should be replaced with the full path and name of the application-provider-info.txt configuration file  

The profiling will run based on the Exec_Time parameter provided in the configuration file and will then generate new record in the table PROFILES (the VM profile vector) and will automatically trigger the classification function to categorize the retrieved profile (profiling of benchmarks must have already ran). A new record in the table CATEGORIES (where the classification of each VM is saved) will provide the calculated category. 

The primary key of those records is the VM id. 

# 3. Monitor Execution and Cases of Misuse
This section describes possible reasons for failure of the profiling process, together with some monitoring advice for solving them.
Note: Every execution detail is printed on the terminal (System commands, actions). Monitor the exit values of the system commands.
Execution was successful only if every command terminated with exit value: 0. 

Possible error messages:
 <br>
-Invalid workspace! Exiting... : Error meaning that the workspace path provided by the user does not exist.  <br>
-Wrong password (Pidstat or Tshark)! Exiting... : Error meaning that the password the user provided for running the corresponding commands under root privileges was wrong.  <br>
-Wrong Process ID! Exiting... : Error meaning that the PID the user provided does not correspond to a valid process of the OS. <br>
-Wrong network device! Exiting... : Error meaning that the name of the ethernet card was not valid. <br>
-Error in command. Exiting ... : Error meaning that one or more of the system commands executed were not terminated with 0 exit value (Unexpected error, the profiling process must be repeated) <br>
-Please enter argument: application/benchmarks : Error meaning that the command for executing the jar file was incorrect. User must retype the command correctly. <br>
-Wrong number of arguments! : Error meaning that the number of arguments provided when running the execution script were wrong. User must retype the command correctly. <br>

# 4. Quick start guide
To quickly run and experiment with this tool, firstly run the installation script (https://github.com/cloudperfect-project/CloudPerfect/wiki/Profiling-and-Classification-tool-Installation-guide) on your Linux and choose 'a' for adopter mode. After installed, you can run the profiler-run.sh script under /workspace/profiler to open profiler GUI and acquire profiles of simple VM processes running on your PC.
