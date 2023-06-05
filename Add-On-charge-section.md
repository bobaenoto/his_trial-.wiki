## Tariff creation: Add-On charge section

### Add-On charge section
* ADD-ON charge is an additional charge when a flight is added to go to a departure point configured in Tariff.<br>
_e.g._ <br>
_HND-DEL: 100,000 yen, add-on charge is 5,000 yen._<br>
_FUK-HND: 5,000 yen_<br>
_FUK-HND-DEL becomes 105,000 yen._<br>  
* Actual screen copy is as shown below.
 
 ![addon](https://github.com/bobaenoto/his_trial-/assets/133837467/e3734f5e-15cd-43a6-8a59-78a342ca1ac2)


|Field name|Descriptions/Remarks|  
|-------------------------------|-----------------------------| 
|**Currency**|Dropdown that configures currency used in airfare. User can choose Japanese Yen/Dollar/Euro/Rupee for now.|
|**Airline**|User can configure the airline.<br>User can exclude code share flights by checking `Not Code Share`button|
|**Add-on charge configuration**|Table configures Add-on charge for specific Departure and Destination cities.<br> User can configure booking class and Add-on charge<br> * User can add multiple settings to click `+` button.<br>*  User can delete settings to click  `-` button <br>* User can also set the charge for children and infants as a percentage of the adult's charge.<br>* User can exclude infants related setting by checking `No Inf` button|
|**Booking class**|User can configure booking class setting to be applied for international and domestic flights.|