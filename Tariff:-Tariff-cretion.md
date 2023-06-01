# Tariff creation
Tariff configures the exclusive fare-related information based on the contract with suppliers.
This use case describes the operations required for configuring tariff fares and associated rules in Artemis. 

# Use-case diagram
### Configuring Tariff creation 
```mermaid  
graph LR  
A((User)) ----> B([Add/create mapping profile])  

```
# Work flow
### Pre-conditions
* Artemis system is up and running.
* Purchasing department user is logged in.

### Triggers
This use case is invoked by the user when he/she chooses the option to **Add Tariff data**.     
Tariff holds the N-Net amount. After applying rules in the S2 layer, N-Net will be changed to A-Net.  
* N-Net amount(Natural Net):N-NET stands for Natural NET. It is an origin NET for airlines 
* A-Net(Additional Net): A-NET stands for Additional NET. It is a NET marked up by HIS. HIS uses A-NET within the HIS group.

## Work flows

### Tariff creation
The user is prompted to enter the following data for the basic configuration of the fare.

### Sections in the creation 
Below are the names of the sections and links to their detailed pages. Click on the section you want to read.

* [General section](https://github.com/bobaenoto/his_trial-/wiki/General-section)
* [Fare section](https://github.com/bobaenoto/his_trial-/wiki/Fare-section)
* [On-day section](https://github.com/bobaenoto/his_trial-/wiki/On-day-section)
* [Sector charge section](https://github.com/bobaenoto/his_trial-/wiki/Sector-charge-section)
* [Stopover Charge section](https://github.com/bobaenoto/his_trial-/wiki/Stop-over-charge-section)
* [Cover City Charge section](https://github.com/bobaenoto/his_trial-/wiki/Cover-city-charge-section)
* [Buy Up Charge section](https://github.com/bobaenoto/his_trial-/wiki/Buy-up-charge-section)
* [Add-on section](https://github.com/bobaenoto/his_trial-/wiki/Add-On-charge-section) 
* [Specific Flight Charge section](https://github.com/bobaenoto/his_trial-/wiki/Specific-flight-charge-section) 
* [Advanced Purchase Days section](https://github.com/bobaenoto/his_trial-/wiki/Advanced-Purchase-Days) 
* [Blackout Dates section](https://github.com/bobaenoto/his_trial-/wiki/Blackout-Dates-section)  

