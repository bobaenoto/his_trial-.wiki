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
|**Airline*** |The airline's name as reflected in the Tariff. The user needs to input it as the Airline code.  |  
|**Tariff Name*** |Free text format that sets Tariff's name for easy searching. The name should start with the Airline code followed by ‘-‘ and name.|  
|**Tariff category*** |Dropdown that categorizes as **Draft/Any/Final mode**.<br> **Draft mode(Airline)**: The fare is created based on trust with suppliers. The price is set with assuming, but it still be sellable in this state.<br> **Draft mode(HIS)**: HIS can register the tariff as draft mode even though we have not received it from suppliers yet. You can use it in the same way as the official version, although it is a provisional registration.<br>**Final mode**: HIS has obtained the tariff from suppliers and it is confirmed by them. <br>Draft(HIS), Draft(Airline) and Final will be considered for product building.<br>Ref: GitHub #42|
|**Cabin class** |Dropdown that configures cabin class as below. *The default value is Economy.<br> * economy<br> * Premium Economy<br> *Business<br> *First class<br> When the user applies tariff general configuration on inventories, tariff cabin class will be matched to inventory cabin class.| 
|**Ticketing POS** |Tariff name starts with the Airline code followed by ‘-‘ and name.| 
|**Trip type** |Tariff name starts with the Airline code followed by ‘-‘ and name.| 
|**Tariff Name*** |Tariff name starts with the Airline code followed by ‘-‘ and name.| 
|**Tariff Name*** |Tariff name starts with the Airline code followed by ‘-‘ and name.| 
|**Tariff Name*** |Tariff name starts with the Airline code followed by ‘-‘ and name.| 