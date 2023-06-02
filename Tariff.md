# Tariff
**Artemis Tariff system** is designed to manage exclusive fare-related information based on the contract with suppliers.
This use case describes the operations required for configuring tariff fares and associated rules in Artemis. 

# Use-case diagram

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
This use case is invoked by the user when he/she chooses the option to **Creat/List/Copy/Modify/Delete/Activate/Inactivate** Tariff data.     
Tariff holds the N-Net amount. After applying rules in the S2 layer, N-Net will be changed to A-Net.  
* N-Net amount(Natural Net):N-NET stands for Natural NET. It is an origin NET for airlines 
* A-Net(Additional Net): A-NET stands for Additional NET. It is a NET marked up by HIS. HIS uses A-NET within the HIS group.

## Workflows

### Basic workflow
Basic flow starts when the user selects the option to Create Tariff.   
The user is prompted to enter the data for the basic configuration of the fare.

### Alternative workflow
Alternate flow starts when the user selects to list/search Inventory records.  
Depending on the option chosen by user, the following alternate flows are executed.  
* Copy Tariff
* Modify Tariff
* Delete Tariff
* Active/Inactive Tariff

   

