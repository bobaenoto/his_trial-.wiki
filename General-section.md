## Tariff creation: General section

### **General section**　　

![tariff creation](https://github.com/bobaenoto/his_trial-/assets/133837467/44983a4e-135b-4f6c-8651-fb611fea8998)
_*Fields marked with `*` are Mandatory fields._  
|Field name|Descriptions/Remarks|  
|-------------------------------|-----------------------------|   
|**Tariff Product ID***|Automatically generated based on the following conditions:<br>* Tariff Product ID is the 9-digit unique identifier for the fare product.<br>* Newly added tariff at the beginning of the year will have ID starting from 1, automatically generated.<br>*The two digits following "T" shall be based on the year.<br>_For example, if the new year is 2023, Tariff Product ID will start from T23000001; if it is 2025, ID will start from T25000001._<br>_The sequence continues up to Txx9999999, after which it restarts from Txx00000001._<br>|
|**Airline*** |The airline's name as reflected in the Tariff. The user needs to input it as the Airline code.  |  
|**Tariff Name*** |Free text format that sets Tariff's name for easy searching. The name should start with Airline code followed by ‘-‘ and name.|  
|**Tariff category*** |Dropdown that categorizes as **Draft/Any/Final mode**.<br> **Draft mode(Airline)**: The fare is created based on trust with suppliers. The price is set with assumption, but it is still sellable in this state.<br> **Draft mode(HIS)**: HIS can register tariff in draft mode even though they have not received an official tariff from suppliers. Draft tariff will be used the same way as final tariff, although it is a provisional registration.<br>**Final mode**: HIS has obtained tariff from suppliers with their confirmation. <br>Draft(HIS), Draft(Airline) and Final will be considered for product building.<br>Ref: GitHub #42|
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
