Usage instructions

# Configuration options
The created 3ALib Docker image is expected to be used in the Docker Swarm mode and launched via REST calls at the Docker Swarm manager. Following its creation and availability in the local Docker setup, any spawned instances need to be configured through a properties file. The contents include: location and credentials for the link with the backend DB for storing the samples, target cloud service (provider and service name) along with user credentials on that service, region (if applicable) for the cloud provider. Furthermore, a unique UserID needs to be passed as a command line argument upon launch of the agent. Other needed information includes type of agent (auditor or calculator). The needed information is passed via a properties file that is encrypted using the Docker Secrets mechanism, 

With the 1.13 version of Docker, a new feature has been introduced, the Secrets mechanism, for passing encrypted information to a container during startup and operation. As mentioned previously, given that a user may have various cloud services, the proper identifier for the backend should be a combination of the front-end user ID, enriched with the provider name and service name. An equivalent convention may be applied for the diversification of the secrets files that are needed for each container launch, as retrieved by the front-end input forms.
Upon receipt of the user credentials of the front-end form, the FE needs to issue the respective Docker command in order to create the respective secrets file, using as an identifier the naming convention mentioned above:
docker secret create QoEUserID_providerName_serviceName_containerType  

 
# Launch of Agent
In order to start a 3alib auditor, the front-end should acquire the necessary user input from a respective web form and parse it to create the necessary service call. A command line Docker start would be in the following form:
docker service create --replicas 1 --name (QoEUserID_providerName_serviceName_containerType) --restart-condition any --secret=" QoEUserID_providerName_serviceName_containerType " --network=static_overlay_network_name 3alib_auditor
or via the Docker REST API option. 


## Parameter passing- API mapping to Docker REST API
Parameter	Static/Dynamic	Sensitive	Way of passing
DBuser	Dynamic, inherited from QoE user ID (Front-End)	No	Argument of docker create service command, also included in secret file (for one universal way of configuration of the agent)
DBkey	Dynamic, inherited from QoE Front-End	Yes	Included in secret file
databaseIP	Static	No	 included in secret file (for one universal way of configuration of the agent)
APIKey	Dynamic, retrieved from QoE Front-End	Yes	Included in secret file
UserName(@Provider account)	Dynamic, retrieved from QoE Front-End user form	Yes	Included in secret file
ProviderName	Dynamic, retrieved from QoE Front-End user form	No	included in secret file (for one universal way of configuration of the agent)
ServiceName	Dynamic, retrieved from QoE Front-End user form	No	included in secret file (for one universal way of configuration of the agent)
Region	Dynamic, retrieved from QoE Front-End user form	No	included in secret file (for one universal way of configuration of the agent)
Overlay Network name (new)	Static	No	Argument of docker create service command
Docker Service Name (new)	Dynamic (combination of DBUser-ProviderName-ServiceName)	No	Argument of docker create service command
Container or action type (new)	Dynamic (SLA Auditor or Calculator)	No	Argument of docker create service command
Duration (new)	For Calculator type	No	Previously runtime argument, now argument of launch command


# Monitoring of operation