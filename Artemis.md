

# What is Artemis
**Artemis** is the system that manages HIS exclusive fares and acts like GDS. The satellite module in Artemis is designed to create fare products by combining the tariff, ACS and inventory data.

## Configurations
Artemis is composed of three systems as follows
```mermaid
graph LR
A[Artemis] -.- Tariff-- Fare -->C[(HIS exclusive fare product)] 
A[Artemis] -.- Inventory-- Inventory -->C
A[Artemis] -.- ACS-- Flight schedule -->C
```


## Table of contents


* [**Tariff**](https://github.com/bobaenoto/his_trial-/wiki/Tariff)        
*Tariff configures fare related information.*
     * [Tariff creation](https://github.com/bobaenoto/his_trial-/wiki/Tariff:-Tariff-cretion)
     * [Tariff listing](https://github.com/bobaenoto/his_trial-/wiki/Tariff:-Tariff-listing)
     * [Configurations](https://github.com/bobaenoto/his_trial-/wiki/Tariff:-Tariff-configuration)                                                    
     
                                                 
                                                                   
* [**Inventory**](https://github.com/bobaenoto/his_trial-/wiki/Inventory-Management)      
*Inventory configures inventory related information.*  
     * [Inventory creation](https://github.com/bobaenoto/his_trial-/wiki/Inventory:-Inventory-creation)
     * [Inventory management](https://github.com/bobaenoto/his_trial-/wiki/Inventory:-Inventory-management)
     * [Alert profile](https://github.com/bobaenoto/his_trial-/wiki/Inventory:-Alert-profile)
     * [Mapping profile](https://github.com/bobaenoto/his_trial-/wiki/Inventory:-Mapping-profile)                 

                                          
                                          
* [**Air cache**](https://github.com/bobaenoto/his_trial-/wiki/Air-cache)    
*Air cache configures flight schedule related information which acquires from GDS*