# Tariff creation
Tariff configures the exclusive fare-related information based on the contract with suppliers.
This use case describes the operations required for configuring tariff fares and associated rules in Artemis. 

# Use-case diagram
## Configuring Tariff creation 

```mermaid  
graph LR  
A((User)) ----> B([Add/create mapping profile])  

```
# Work flow
### Preconditions
* Artemis system is up and running.
* Purchasing department user is logged in.

### Triggers
This use case is invoked by the user when he/she chooses the option to Add Tariff data.     
Tariff holds the N-Net amount(Natural Net) i.e. the original amount from airlines.    
After applying rules in the S2 layer, N-Net will be changed to A-Net(Additional Net).  

## Work flows

### Tariff creation
The user is prompted to enter the following data for the basic configuration of the fare.

### **General section**　　
_*Fields marked with `*` are Mandatory fields._
![tariff creation](https://github.com/bobaenoto/his_trial-/assets/133837467/44983a4e-135b-4f6c-8651-fb611fea8998)
  
|Field name|Descriptions/Remarks|  
|-------------------------------|-----------------------------|   
|**Airline*** |The name of the airline as reflected in the Tariff. The user needs to input it as the Airline code.  |  
|**Tariff Name*** |Tariff name starts with the Airline code followed by ‘-‘ and name.|  
|**Tariff category** |Tariff name starts with the Airline code followed by ‘-‘ and name.| 
|**Cabin class** |Tariff name starts with the Airline code followed by ‘-‘ and name.| 
|**Ticketing POS** |Tariff name starts with the Airline code followed by ‘-‘ and name.| 
|**Trip type** |Tariff name starts with the Airline code followed by ‘-‘ and name.| 
|**Tariff Name*** |Tariff name starts with the Airline code followed by ‘-‘ and name.| 
|**Tariff Name*** |Tariff name starts with the Airline code followed by ‘-‘ and name.| 
|**Tariff Name*** |Tariff name starts with the Airline code followed by ‘-‘ and name.| 