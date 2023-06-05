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
When building the product, the system checks Advance Purchase days for each rule and calculates the available purchase date by the departure date. The system discards any rule with Advance purchase date before Booking Date/Search Date (current date) as it does not match the schedule. <br>
_e.g.<br>_
`Rule 1| Booking date range: 25-04-2023 to 30-04-2023| Advance purchase days: 5 days`<br>
`Rule 2| Booking date range: 25-04-2023 to 30-04-2023| Advance purchase days: 6 days`<br>

_If the user requests the departure date of the first segment in the first slice is_
`05-05-2023`<br>
_Advance purchase days are the number of days before the departure date by which the ticket should be purchased, which means the ticket cannot be purchased after this date. If you look at the above case, <br>_
`Rule 1:The ticket cannot be issued after 30-04-2023`<br> 
`Rule 2:The ticket cannot be issued after 29-04-2023`<br> 

_If a customer starts booking on 30-04-2023, only **rule 2** will be filtered out._
