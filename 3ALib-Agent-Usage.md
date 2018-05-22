Usage instructions

This tool is intended to be used primarily within the QoE Entity, integrated with the respective front-end in order to control agent operation and aquisition of monitoring reports. Thus , this manual refers primarily to its setup in the Docker Swarm enviroment, the Docker Secrets mechanism,all the required background REST calls and most importantly in the setup and configuration of the Calculator instance of 3ALib which is crucial for the correct aquisition of monitoring reports.

The user manual of the QoE Entity can be found here:https://github.com/cloudperfect-project/CloudPerfect/wiki/QoE-User-Manual


# Configuration options
The created 3ALib-Auditor Docker image is expected to be used in the Docker Swarm mode and launched via REST calls at the Docker Swarm manager. Following its creation and availability in the local Docker setup, any spawned instances need to be configured through a properties file. The contents include: location and credentials for the link with the backend DB for storing the samples, target cloud service (provider and service name) along with user credentials on that service, region (if applicable) for the cloud provider. 

The needed information is passed via a properties file that is encrypted using the Docker Secrets mechanism. 
![](https://raw.githubusercontent.com/cloudperfect-project/CloudPerfect/master/3ALib/DocImage/logfile.png)


With the 1.13 version of Docker, a new feature has been introduced, the Secrets mechanism, for passing encrypted information to a container during startup and operation. As mentioned previously, given that a user may have various cloud services, the proper identifier for the backend should be a combination of the front-end user ID, enriched with the provider name and service name as well as the Container type  Auditor or Calculator.An equivalent convention may be applied for the diversification of the secrets files that are needed for each container launch, as retrieved by the front-end input forms
.
Upon receipt of the user credentials of the front-end form, the FE needs to issue the respective Docker command (trough the REST API) in order to create the respective secrets file, using as an identifier the naming convention mentioned above:
`POST http://server_IP:Port/secrets/create
With a body of 
{ 
"Name": " QoEUserID_providerName_serviceName_containerType ",
"Labels": //user defined metadata
		{
                  "label1": "value"
             },
"Data": "VEhJUyBJUyBOT1sdssfsfFMIENFUlRJRklDQVRFCg==" //base64 encoded data 
}
  `


 
# Launch of Agent
In order to start a 3alib auditor, the necessary identifier for finding the secret file name is necessary. The command line Docker start would be in the following form:
`POST http://server_IP:Port/services/create

{"Name":"QoEUserID_providerName_serviceName_containerType","TaskTemplate":{"ContainerSpec":{"Mounts":[],"Image":"example:latest","Args":["java","-jar","3alib.jar"],"Secrets": [ {"File":{"GID": "0", "Mode": 292,"Name":"QoEUserID_providerName_serviceName_containerType","UID": "0"},"SecretID":"26lay1qx5x267lz397l1kubku","SecretName":"secfile"}],"Env":[],"Labels":{}}},"Mode":{"Replicated":{"Replicas":1}},"EndpointSpec":{"Ports":[]},"Labels":{},"UpdateConfig":{"Parallelism":1,"Delay":0,"FailureAction":"continue"}}

`



## Parameter passing- API mapping to Docker REST API
![](https://raw.githubusercontent.com/cloudperfect-project/CloudPerfect/master/3ALib/DocImage/mapping.png)


# Monitoring of operation
Monitoring of the agent operation can be performed via a range of typical Docker plugins and UIs. From our experience the optimal was portainer.io plugin, through which the service's state can be monitored, as well as the printouts inside the container execution.
An indirect monitoring could be achieved through examining the population of the backend storage DB in case samples are actually inserted. However this aspect depends also on the actual deployment mode of the cloud service (no samples will be acquired if the deployment scheme of the cloud service does not conform to the service's SLA requirements). 

# SLA Calculation
Containers of the calculator image will be launched locally and periodically in order to calculate and store the SLA-metric for each User-Provider-Service entity.
To launch a calculator instance we use the command below:
docker run --rm (name of image) java -jar (name of calculator jar).jar (Provider Name-Service Name) 
(period e.g(monthly,daily,hourly))
This command should be run in a periodically manner e.g(every month)
In linux enviroment this could be done with the help of crontab.
An Example of this configuration is given in this link:
https://github.com/cloudperfect-project/CloudPerfect/tree/master/3ALib/Calculator_Configuration_Example

 
