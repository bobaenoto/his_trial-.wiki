## Tariff creation: Rule
### **Rule**
* User applies rules for restriction and advance purchase details to specific booking classes.
* Rule is an optional section in tariff configuration.  
* Booking class is automatically populated in Rule section from fare section. Also, user can specify the booking class to which Rule is to be applied. 
* Actual screen copy is as shown below. 
                                    
![rule](https://github.com/bobaenoto/his_trial-/assets/133837467/5060f4e0-a200-49ba-bd7c-4086785d5fc5)



|Field name|Descriptions/Remarks|  
|-------------------------------|-----------------------------| 
|**Booking class**|Booking class which automatically populated from fare section. |
|**Min Stay**|* This is not a mandatory rule.<br> It is only applicable when the trip type is RT.<br>* The user configures the minimum stay restrictions for the fare.<br>* It is the minimum number of days, counted from the next day of departure or the number of months, from the next day of departure on the first international sector of the pricing unit, to the earliest day on which the return trip may begin.<br> * In other words, there must be a gap of at least this interval between an outward and return journey.|
|**Max Stay**|* This is not a mandatory rule.<br>* It is only applicable when the trip type is RT.<br>* The user configures the maximum stay restrictions for the fare. <br>* It is the maximum number of days, counted from the next departure day or months, from the next departure day of the first international sector of the pricing unit to the earliest day of the return trip.<br>* In other words, there should be no more than this interval between an outward and return journey.<br>* User can select to fix this setting by `FIX` dropdown|
| **AP**<br>**(Advanced purchase)**|* Advance purchase days means how many days before the ticket sale closes. This means the ticket cannot be purchased after this date.<br>* The advance purchase date is calculated by subtracting the advance purchase days from the departure date of the 1st segment of the 1st leg.|
|**Reservation OSI** |XXX  |

### **Detailed policy and examples of how the rule applies**

