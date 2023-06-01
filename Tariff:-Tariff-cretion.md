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

#### **Subsections** 
Below are the names of the sections and links to their detailed pages. Click on the section you want to view.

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

### **General section**　　

![tariff creation](https://github.com/bobaenoto/his_trial-/assets/133837467/44983a4e-135b-4f6c-8651-fb611fea8998)
_*Fields marked with `*` are Mandatory fields._  
|Field name|Descriptions/Remarks|  
|-------------------------------|-----------------------------|   
|**Tariff Product ID***|Auto generated based on the below conditions:<br>9-digit Unique identifier for the fare product. This is auto-generated for every new tariff added and will start from 1 at the start of a new year. <br>For example. If the new year is 2023, the fare rule ID generated should start from T23000001; if 2025, ID will start from T25000001. The two digits succeeding the letter ‘T’ will be based on the year. <br> The sequence will be up to Txx999999, after which it will be started again from Txx000001<br>|
|**Airline*** |The airline's name as reflected in the Tariff. The user needs to input it as the Airline code.  |  
|**Tariff Name*** |Free text format that sets Tariff's name for easy searching. The name should start with the Airline code followed by ‘-‘ and name.|  
|**Tariff category*** |Dropdown that categorizes as **Draft/Any/Final mode**.<br> **Draft mode(Airline)**: The fare is created based on trust with suppliers. The price is set with assumption, but it still be sellable in this state.<br> **Draft mode(HIS)**: HIS can register the tariff as draft mode even though we have not received it from suppliers yet. You can use it in the same way as the official version, although it is a provisional registration.<br>**Final mode**: HIS has obtained the tariff from suppliers, and it is confirmed by them. <br>Draft(HIS), Draft(Airline) and Final will be considered for product building.<br>Ref: GitHub #42|
|**Cabin class** |Dropdown that configures cabin class as below. *The default value is Economy.<br> * economy<br> * Premium Economy<br> *Business<br> *First class<br> When the user applies tariff general configuration on inventories, tariff cabin class will be matched to inventory cabin class.| 
|**Ticketing POS** |The point of sales where a fair contract has been made with suppliers. The dropdown configures EIHON. You can choose Kanto/Fukuoka/Nagoya/Osaka as of now.| 
|**Trip type** |Radio button to choose One way or Round trip. The default value is One way. When applying tariff general config on inventories, tariff trip type is matched against inventory trip type.| 
|**Pax Type Exclusive** |Dropdown to select the PAX type to which the tariff is applied. The user can select multiple values for PAX type. Valid values are:<br> • Youth<br> • Student<br> • Student studying abroad<br> • Nationality<br> All other types are considered Adult/Child/Infant fares. <span style="color:#0008000"> Fares for these PAX types are unavailable to online customers.**(what fax type?? need to check later!!!!**</span> If the user Nationality is selected, the user should be able to select multiple Nationality| 
|**Minimum pax**|Minimum number of passengers <span style="color:#0008000"> [Adult+Child count]</span> that must be present for the fare to apply.| 
|__Booking Start Date*__|Set the date/time for the start of booking date. It has dd-mm-yyyy input format, a calendar will appear to choose a date.| 
|__Booking End Date*__|Set the date/time for the end of booking date. It has dd-mm-yyyy input format, a calendar will appear to choose a date.|
|**Status**|Radio button to choose the status of tariff. The value is:<br> • Active<br>• Inactive<br> The default value is active. **Active tariff will only be considered for__product building.????<check meaning>__**|
|**Remarks**|Marketing user to enter his/her comments. This is not used anywhere else.|
|**Evidence**|The user can upload the evidence of fare agreement with suppliers such as PDF, word files, etc. This is used as reference for creating tariff fules|
|**Tariff Version***|Auto generated starting from value 1.<br> User has the option to save the modified tariff using next version.|

</br>

### **Fare section**
![tariff creation_fare](https://github.com/bobaenoto/his_trial-/assets/133837467/fca9f71b-1e54-44cd-9cc2-8ca22f059bff)
* The user can enter multiple fares for different seasonality date ranges.
* At least one set of data must be configured. 
* Once the user registers the fare, the data will be sorted by Start Date and End Date in ascending order (i.e., the oldest start date will be displayed first). 

_*Fields marked with `*` are Mandatory fields.(NEED TO CHECK/default value also needs to check)_
|Field name|Descriptions/Remarks|  
|-------------------------------|-----------------------------| 
|**Currency**|Dropdown that configures currency used in airfare.<br> You can choose Japanese Yen/Dollar/Euro/Rupee as of now. **what is default value? Yen?**|
|**Fare Calculation Rule**|Radio buttons that choose either International Rule or LCC Rule.|
|**Fare Pattern**|Radio buttons that choose either Date or Season Code.|
|**Fare configuration**|Table that sets the booking class and rate based on the date range.<br>* User can set Adult/Child/Infant as separate taps.<br> * Select the dates range "Date From" and "Date to."<br>* User can input the booking class and how much the rate will be.<br>* You can also set the airfare for children and infants as a percentage of the adult fare. <br>* User can add multiple booking classes and airfare if you click   **+**   button.|

### On-Day section
![tariff creation_on day](https://github.com/bobaenoto/his_trial-/assets/133837467/904ddd14-8058-4a48-8bec-da00aa7fedd4)
＊ The section allows you to adjust rates (add an additional fee) for specific dates you specify.
_*Fields marked with `*` are Mandatory fields.(NEED TO CHECK/default value also needs to check)
|Field name|Descriptions/Remarks|  
|-------------------------------|-----------------------------| 
|**Currency**|Dropdown that configures currency used in airfare. You can choose Japanese Yen/Dollar/Euro/Rupee as of now.|
|**Going on-day**|Checkbox for going on-day. It is a an active/inactive flag for going on day section.|
|**Going On-day configuration**|Table configures additional charges for a specific date.<br> * e.g., You can set Adult/Child/Infant as separate taps<br>* Select the dates range "Date From" and "Date to." <br> * Select DOW from Monday to Sunday <br> * User can put on-day charge. <br> * User can add multiple settings to click   **+**   button. <br>*  User can delete settings to click  **-** button <br>*  User can also set the airfare for children and infants as a percentage of the adult fare.| 
|**Return on-day**|Checkbox for return on-day. It seems that this sets additional charges on the return trips for active/inactive flag.|          
|**Return on-day configuration**|Table configures additional charges for a specific date. <br>* e.g., You can set Adult/Child/Infant as separate taps.<br> * Select the dates range "Date From" and "Date to." <br>* Select DOW from Monday to Sunday<br> * User can choose date apply on on-day charge from Date applied dropdown.<br>* User can put on-day charge. <br>* User can add multiple settings to click   **+**   button. <br> * User can delete settings to click  **-** button <br> * User can also set the on-day charge for children and infants as a percentage of the adult fare.|       
