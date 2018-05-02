# Tool general information

Profiling and Classification tool is used:
1. In order to acquire the computational footprints of an unknown application or one of its components, on a specific physical host. The footprints consist of average execution metrics concerning CPU, RAM, disk and network utilization.
1. In order to acquire the same type of footprints of a set of test-applications called benchmarks on the same physical host.
1. The results of the aforementioned profiling steps will be served as an input to a classifier, which will decide upon the “type” of the application. Application types are defined according to the categorization of the benchmarks (each pair of benchmark-workload corresponds to a specific application type). 

For an arbitrary application, the general approach is to run the profiling/classification process in three cases (low, medium, high workload case). In this way 3 categories are extracted, which represent the expected application behavior in the three different cases.

The outcome of the aforementioned process (categorization) can be used from the perspective of a Cloud Adopter in the process of selecting the best performing Cloud service (based on the specific category average performance results), and also from the perspective of a Cloud Provider, in order to optimize its infrastructure resource allocation, based on the running application categories extracted.


# Infrastructure and Software Requirements

For running the Profiling and Classification tool a physical machine (1) with Linux will be needed. The tool can be run using only console or through graphical interface, depending on Linux distribution and user preference.The physical machine has the following Software Requirements:

* Linux OS (Ubuntu/Mint/Debian distribution)
* Java installed
* SSH installed
* Check in the /etc/sudoers file that the line: "Default requiretty" does not exist, or comment it if exists
	
The end-user of the tool can be a Cloud Adopter, that needs to profile/categorize a local app, or an IaaS Provider that needs to categorize her infrastructure VMs. Based on the mode of the tool used (Adopter/Provider mode), different Infrastructure Requirements are defined:
## Adopter Mode requirements 
Apart from the local physical machine (1), the tool needs:
-A virtual machine running on (1), configured to host one or more components of your application (2)
-A virtual machine running on (1), configured to host benchmark tests (3)
 ### Configuring the Application VM (2)
	No configurations apart from the ones indicated by the hosted application component/s.
 ### Configuring the Benchmark VM (3)
* CentOS 64-bit V6.5 Server
* SSH installed
* Main Benchmarks installed
* Check in the /etc/sudoers file that the line: "Default requiretty" does not exist, or comment it if exists
## Provider Mode requirements
The physical machine (Controller node) needs to have access (same subnetwork) to an existing Openstack Cloud Node. In specific it requires:
* An Openstack release supporting Ceilometer (check here: https://releases.openstack.org/teams/telemetry.html) with at least one Compute Node
* Ceilometer plugin installed 
* Benchmarking Suite tool pre-installed in the Controller node (https://github.com/benchmarking-suite)
* MariaDB or MySQL installed


# Installation steps

To install the Profiling and Classification tool, you have to run the sh script installer in the Linux physical machine (1). 
sudo sh Profiling_and_Classification-installer.sh

The latest version of the script can be found here: https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/Profiling_and_Classification-installer.sh . 

The installation script will request for a full installation path, which will be also used as the tool workspace:
“Please provide an existing folder as the installation path/workspace (Linux full path)> ”
There the end user has to provide a full path of an existing folder (e.g. “/home/cloud/profiling-workspace”), in which she has access rights.
The installation script will then request for the installation mode, based on the type of the end user:
“Please specify the installation mode (Type 'p' for IaaS Provider and 'a' for Cloud Adopter)>”.

The installation script will create all needed folders and configuration files, and will also install the necessary monitoring tools (tshark, Pidstat) if needed and download the tool latest version from the CloudPerfect GitHub repository. If everything went well you should get a success message. e.g.:
“Profiler successfully installed at  /home/cloud/profiling-workspace”
In the selected path, the folders “profiler” and “classifier” must exist, with various configuration files included.

In the “profiler” folder, the file “benchmark_workloads.txt” is the workloads file containing the list of commands to run in the benchmarks VM, during the profiling of the benchmarks.
