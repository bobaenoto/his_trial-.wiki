# Mapping profile
**Inventory Mapping profile** helps in automatically updating inventory details of IMS blocks with GDS inventory details based on a Booking class mapping logic. This use case describes the operations required for configuring and maintaining the Inventory Mapping profiles to be attached and applied on the inventory blocks.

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
### List/Search Inventory Mapping Profiles
### Edit Inventory Mapping Profile