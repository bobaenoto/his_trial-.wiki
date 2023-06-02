# Tariff
**Artemis Tariff system** is designed to manage exclusive tariffs based on the contract with suppliers. 

# Tariff creation
Tariff configures the exclusive fare-related information based on the contract with suppliers.
This use case describes the operations required for configuring tariff fares and associated rules in Artemis. 

# Use-case diagram
### Configuring Tariff creation 
```mermaid  
graph LR  
A((User)) ----> B([Add/Create Tariff])

 
A((User)) ----> C([List/Search Tariff]) 
C([List/Search Tariff]) ----> D([Copy Tariff]) 
C([List/Search Tariff]) ----> E([Modify Tariff]) 
C([List/Search Tariff]) ----> F([Delete Tariff])  
C([List/Search Tariff]) ----> G([Activate/Inactivate Tariff]) 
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

## Workflows

### Tariff Creation
The user is prompted to enter the following data for the basic configuration of the fare.


## Configurations
**Artemis Tariff system** is composed of three sub-systems as follows.

* [Tariff creation](https://github.com/bobaenoto/his_trial-/wiki/Tariff:-Tariff-cretion)   
* [Tariff listing](https://github.com/bobaenoto/his_trial-/wiki/Tariff:-Tariff-listing)    
* [Configurations](https://github.com/bobaenoto/his_trial-/wiki/Tariff:-Tariff-configuration)     

