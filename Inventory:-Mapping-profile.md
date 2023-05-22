# Mapping profile
**Inventory Mapping profile** helps in automatically updating inventory details of IMS blocks with GDS inventory details based on a Booking class mapping logic. This use case describes the operations required for configuring and maintaining the Inventory Mapping profiles to be attached and applied on the inventory blocks.

### Contents        
* [Use-case diagram](#Use-case-diagram)
    * [Configure Inventory mapping profiles](##configure-inventory-mapping-profiles)
    * [Apply Inventory Mapping Profile](##apply-inventory-mapping-profile)   
* [Work flow](#Work-flow)   
    * [Preconditions](###preconditions)
    * [Triggers](###triggers)  
    * [Workflows](##Workflows)  
         * [Create Inventory Mapping Profile](###Create-Inventory-Mapping-Profile)
         * [List/Search Inventory Mapping Profiles](###List/Search-Inventory-Mapping-Profiles)


# Use-case diagram
## Configure Inventory mapping profiles
```mermaid  
graph LR  
A((Ivory user)) ----> B([Add mapping profile])  
A ---->  C([Search/Listing mapping profile])  
A ----> D([Edit mapping profile]) 
A ----> E([Copy mapping profile])
A ----> F([Delete mapping profile])
```
## Apply Inventory Mapping Profile

 1. **Attach Inventory Mapping profile** while creating Dummy Inventory or to each Departure Date Entry in Manage Inventory Screen
 2. **Fetch the mapped ACS and IMS booking class** from the attached profile
 3. **Update Dummy inventory with inventory of the mapped ACS booking class** from the matching ACS schedule only if ‘Update Inventory from ACS’ flag is ON for the Dummy block

# Work flow
### Preconditions
* Artemis system is up and running.
* User is logged in.

### Triggers
This use case is invoked by the IVORY user when he/she chooses the option to Create/List/ Update/Copy/Delete the Inventory Mapping Profiles.

## Workflows

### Create Inventory Mapping Profile
![inventory mapping creation1](https://github.com/bobaenoto/his_trial-/assets/133837467/c10a96d3-3cd1-40b7-867b-412413e721f0)                        
a. Profile Name will be a non-duplicate name provided by IVORY user.                                 
b. Configuration will appear in which mapping values are provided on selecting carrier code.                    
c. Attached OPEN ID will be empty in case of new profile creation.                          
d. IMS values in Configuration will be loaded from master DB for the carrier code selected.                    
e. ACS values can be modified in two ways.                              
Users can click the value’s box and change it manually, or                   
Users can use '>' to shift values to the right side at once.                                                           
![example of shifting bookingclass](https://github.com/bobaenoto/his_trial-/assets/133837467/7ff63d5f-7f17-4ff4-b782-7038be2f225d)              
f. Memo field can be used to add any information related to the profile by IVORY user.                              
g. The value will be reset as the original values if the user clicks the Reset button.                    

### List/Search Inventory Mapping Profiles     
![list search inventory mapping](https://github.com/bobaenoto/his_trial-/assets/133837467/e61ca626-56fc-4845-8444-f81c50ac1ce4)                   
a. Blank search is possible. Search with carrier code and/or profile name also possible.                   
b. Result table will have columns as above with actions column, with icons to edit, copy and delete mapping profile.                           
c. Pagination feature is also available. At a time 20 records will be shown.                        

### Delete Inventory Mapping Profile                     
![delete mapping](https://github.com/bobaenoto/his_trial-/assets/133837467/44755a53-0c92-422d-9028-47564690a2ef)                                
a. A profile can be deleted by clicking the delete icon above a profile in the listing table.                        
b. Each time an IVORY user deletes a profile, the user will be asked to confirm the deletion. Once it is confirmed, the profile is inactive and no longer visible in the listing table.                                                              

### Edit Inventory Mapping Profile   
![edit inventory mapping](https://github.com/bobaenoto/his_trial-/assets/133837467/e2ff6f6d-e577-4052-be3f-615b257b8bc3)                    
a. Profile name is not able to modify in the edit screen.                     
b. Carrier code and Configurations can be modified.                 
c. Attached Open ID field contains the Open ID in which the mapping profile is used during creation. This is a non-editable field, but it will be empty if the mapping profile doesn’t use any Open ID during the creation.                     
d. Memo field can be editable by IVORY users to add profile-related information.                    
e. ‘Created By’ and ‘Last Updated By’ fields will be populated with IVORY user login information. ‘Last Updated By’ will be updated with IVORY username every time the user edits it.                            
f. IVORY user can either Save the updated profile or Cancel the changes as needed.                  

### Copy Inventory Mapping Profile                
![copy mapping profile](https://github.com/bobaenoto/his_trial-/assets/133837467/a0baf3a4-a24a-4072-9f83-9c40a115d09d)            
a. A screen similar to ‘add mapping profile’ will appear with pre-populated carrier code and configuration of the copied profile.             
b. IVORY user has to provide a new profile name, and can edit the carrier code and mapping before saving it.              
c. Duplicated profile names are restricted. A validation will be thrown when duplicate names are used.                     


