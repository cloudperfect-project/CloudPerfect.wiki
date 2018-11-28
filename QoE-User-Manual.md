# Basic Functions
## Login
In the log in page, user put their credential in order to access the QoE UI 

![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/QoE%20WIKI%20Images/log%20in.PNG?raw=true)
## Navigation
The QoE Ui has a simple interface and every functionality is available at all times in the sidebar menu highlighted in red in the image above, and also in the Dashboard page.

![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/QoE%20WIKI%20Images/navigation.PNG?raw=true)
# SLA and Scalling Functions
This section describes all the functionality QoE Entity regarding the SLA and scaling auditor launching as well as how users can access the results of the SLA and Scaling monitoring.
## View SLA and Scaling Monitoring Results
In the result section of the QoE UI users are able to browse through the results of the calculated Availability in the Cloud services they use. These results are monthly and also yearly and are separated by the provider the type of service. If there is a violation of the SLA a distinct color variation in a specific result can be seen in the last column of the result table. 

![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/QoE%20WIKI%20Images/sla%20results.PNG?raw=true)

In the same manner, as in SLA results, users are also able in the new version of the QoE to have access to the Scaling monitoring Results.
![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/QoE%20WIKI%20Images/Scale_results.PNG?raw=true) 
   
## Tool Controling
In the QoE UI users are able to launch easily new SLA evaluators in order to monitor their SLA’s. By filling the form with the appropriate information and credential (depicted below) users are able to launch new SLA evaluators for many big cloud providers such as Amazon, Microsoft and Google and also launch SLA for custom OpenStack cloud images. Moreover, users can identify custom availability limits for private contracts.

![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/QoE%20WIKI%20Images/sla%20launch.PNG?raw=true)

In the New version of the QoE, Users are able to launch scaling auditors in order to monitor if the VM's are scaled on time based on the SLA contract they have conducted with the private IaaS provider. The Specific scaling parameters can be added in the form provided in the QoE and start the Scaling auditor.

![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/QoE%20WIKI%20Images/scale_auditor.PNG?raw=true)
# Benchmarking Functions
This section describes all the functionality QoE Entity regarding the Benchmark launching and results.
## View Results
Users are able to see all the benchmarks that have been performed in the various cloud providers, all these benchmarks are aggregated and categorized by the provider, service and performed benchmark. In order to perform a full evaluation not only the metrics from the benchmarks are shown in the table but also standardized metrics. By pressing the green plus buttons users are able to see the full results on any given benchmark and also they can use the search bar to find specific benchmarks.

![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/QoE%20WIKI%20Images/bench%20results.PNG?raw=true)     

## Tool Controlling
In order to launch a benchmark, users should fill the form with all the appropriate information. This UI is specially designed to be able to launch benchmarks for various systems. After the user identifies the cloud provider, fields that correspond to the specific provider are shown in the form. When all the information about the system are filled users should specify the interval on which the benchmarks will be executed(every day, month, a specific number of times). Also in this page, there is a dedicated tab for the scheduling of the already configured benchmarks, this functionality allows the user to launch and configure already established benchmarks without the need to configure all the parameters all over again.

![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/QoE%20WIKI%20Images/bench%20launch.PNG?raw=true)
In the New version of the QoE users are able to launch a new benchmark more easily and efficiently by using the Benchmark Wizard, which guides the user step by step towards launching a new benchmark. There are three steps in order to launch a new Benchmark through the wizard:

**Step 1:** In the first Step Users put the information of the Provider, mainly account information and credential in order to get access to the resources available in their account. There are also some Optional fields in case users want to specify more information for the Bench Launching.

**Step 2:** After the initial input of the users cloudHelper is able to retrieve all the important information for configuring the benchmark. In step 2 users select specific VM image, size, and appropriate network on which the benchmark will be conducted. With these three fields, users are able to launch a new benchmark. Never the less extra(optional) parameters can be added such as security group, the operation system of the VM, etc.  

**Step 3:** The last step in order to launch a new benchmark is to define the specific tool and workload they want to run. Users are able to launch multiple types of tool and workloads to their configuration. If the users wish to run all the workloads of a specific benchmark they can leave the workload section of the configuration empty. Finally, users configure the Scheduler which is responsible for periodically running the benchmarks. Users establish the interval of the benchmark tests and also if they wish to make the benchmarks publicly available or only for private usage.

![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/QoE%20WIKI%20Images/Bench_Launch_Wizard.jpg?raw=true)  
     
# Analytics Functions
QoE UI produces analytics an the benchmark and SLA data gathered, this analysis is delivered to the user in the form of charts and graphs, in order to better depict in a more user-friendly way evaluation of the different providers.
## SLA Ranking
Public Cloud providers SLAs are analyzed and by using a standardized method(ISO 19086-2) they are ranked. The ISO 19086-2 is the family of standards for Cloud computing SLA's, this standardization is used to create a strict schema for describing the SLA strictness of a public provider, in order to be evaluated and compared. In the UI users are also able to get a more personalized ranking based on the needs and nature of their application, by using the switches on page they exclude and include parameters to be evaluated.

![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/QoE%20WIKI%20Images/sla%20ranking.PNG?raw=true)
   
## Benchmarking Aggregated Analytics

![](https://github.com/cloudperfect/project/CloudPerfect/blob/master/files/QoE%20WIKI%20Images/Aggregated_Bench_analytics.PNG?raw=true)
## Performance VS Cost Evaluation