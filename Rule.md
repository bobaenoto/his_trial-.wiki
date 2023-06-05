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
|**Reservation OSI** |OSI stands for **O**ther **S**upplementary **I**nformation and refers to the code that conveys information when booking a ticket.<br> A message sent to an airline by an agent in a standardized format, advising relevant information such as<br>_being a VIP, language difficulty, or passport information._|

***

### **Detailed policy and examples of how the rule applies**

### * **Advanced purchase**
When building the product, the system checks Advance Purchase days for each rule and calculates the available purchase date by the departure date. The system discards any rule with Advance purchase date before Booking Date/Search Date (current date) as it does not match the schedule. <br>
_e.g.<br>_
`Rule 1| Booking date range: 25-04-2023 to 30-04-2023| Advance purchase days: 5 days`<br>
`Rule 2| Booking date range: 25-04-2023 to 30-04-2023| Advance purchase days: 6 days`<br>

_If the user requests the departure date of the first segment in the first slice is_
`05-05-2023`<br>
_Advance purchase days are the number of days before the departure date by which the ticket should be purchased, which means the ticket cannot be purchased after this date. If you look at the above case, <br>_
`Rule 1:The ticket cannot be issued after 30-04-2023`<br> 
`Rule 2:The ticket cannot be issued after 29-04-2023`<br> 

_If a customer starts booking on 30-04-2023, only **rule 2** will be filtered out._<br>
<br>
### * **Minimum Stay Restriction (Min Stay)**
When building the product, the system checks whether the fare has a minimum stay restriction. If there is a restriction, the system calculates the minimum stay date by adding the minimum stay days to the next departure date of the first international segment.<br>
The rule is discarded if the return slice's departure date is before the minimum stay date calculation.    
_e.g.<br>_
`Rule 1| Min stay = 20 days, Max stay = not specified `<br>
`Rule 2| Min stay = 15 days, Max stay = not specified `<br>

_If a customer requests the schedule as follows,_<br>
`Slice1 (Onward slice): Segment1 (international)|Departure date: 1 May`<br>
`Slice2 (Return slice): Segment1 (international)|Departure date: 20 May`<br>

_If you apply each rule to the schedule, the calculation will be as follow,_<br>
`Rule 1| 2 May + 20 days = 22 May `<br>
`Rule 2| 2 May + 15 days = 17 May `<br>
_Only **rule 2** will be filtered out._<br>
<br>
### * **Maximum Stay Restriction (Max Stay)**
When building the product, the system checks whether the fare has a maximum stay restriction. If there is a restriction, the system calculates the maximum stay date by adding the maximum stay days to the next departure date of the first international segment.<br>
The rule is discarded if the return slice's departure date exceeds the maximum stay date calculation.  
_e.g.<br>_
`Rule 1| Min stay = not specified, Max stay = 25 days `<br>
`Rule 2| Min stay = not specified, Max stay = 15 days `<br>

_If a customer requests the schedule as follows,_<br>
`Slice1 (Onward slice): Segment1 (international)|Departure date: 1 May`<br>
`Slice2 (Return slice): Segment1 (international)|Departure date: 20 May`<br>

_If you apply each rule to the schedule, the calculation will be as follow,_<br>
`Rule 1| 2 May + 25 days = 27 May `<br>
`Rule 2| 2 May + 15 days = 17 May `<br>
_Only **rule 1** will be filtered out._<br>
<br>


