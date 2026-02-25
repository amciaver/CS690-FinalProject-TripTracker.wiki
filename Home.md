Welcome to the CS690-FinalProject-TripTracker wiki!

Welcome to the CS690-FinalProject-TripTracker wiki!

### Business Requirement


To create a software that aims to organize the user's information documented from photos, costs, and notes while tracking trips. Information such as times, places and names will be stored and records may be reported for insights on a specific trip. 

### Use Cases
* UC1: Track a Photo
  * Description: Store information related to trip photo entries
    * [FR1: Save Photo Information to File](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/1)
    * [FR2: Date and Time Stamp Photo Entry](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/4)
* UC2: Track a Cost
  * Description: Store information related to trip cost entries
    * [FR3: Save Cost Information to File](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/2)
    * [FR4: Date and Time Stamp Cost Entry](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/5)
* UC3: Track a Note
  * Description: Store information related to trip note entries
    * [FR5: Save Note Information to File](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/3)
    * [FR6: Date and Time Stamp Note Entry](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/6)
* UC4: Display Trip Records
  * Description: View a trip's photo, note, and cost entries
    * [FR7: Read File Information From Recorded Trips](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/8)
    * [FR8: Display Information In Table](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/10)
* UC5: Manage Trip Records
  * Description: Edit photo, note and cost entries of a trip's records
    * [FR9: Edit Tracked Entry Information](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/9)
    * [FR10: Remove Tracked Entry](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/11)
* UC6: Total Trip Cost
  * Description: Report the sum of all costs of a selected trip
    * [FR11: Read Cost Entries Information](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/18)
    * [FR12: Display Sum of Cost Entries](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/19)

### Non-Functional Requirements
* [NFR1: User Friendly](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/12)

The software shall have an intuitive interface and will require minimal inputs from the user. 

### Constraints
* The System UI shall be console-based
* The latest dotnet version will be used

### Prioritization
* The features that save photo data and report data will be prioritized to ensure the system is providing core functionality. Once verified, other data sources such as notes and costs can be implemented to prevent any incompatibilities that may occur between data storage and report functions. Reporting trip data will be prioritized over managing data and totalizing trip costs to provide value to the user about a trip's history first. 

* High Priority
    * FR1, FR2, FR7, FR8
* Medium Priority
    * FR3 - FR6
* Low Priority
    * FR9- FR12

### Prototype
[Link to Prototype Page](https://github.com/amciaver/CS690-FinalProject-TripTracker/wiki/Prototype)



### Scenario: A Day in the Life of Marco

**Morning**

Marco sits on the balcony of his beachside hotel, sipping coffee and admiring the sunrise. He takes a photo on his phone, thinking, “This view is unforgettable.” But when he scrolls through his gallery,filled with random shots from other trips, he struggles to remember where and when they were taken.


**Late Morning**

While exploring a local market, Marco buys a handcrafted bowl and scribbles the price and shop name on a scrap of paper. “I’ll want to remember this later,” he says, stuffing the note into his pocket, where it joins other crumpled notes from the past week.


**Lunch**

At lunch, Marco overhears another traveler talking about their blog. “I document every trip with notes, photos, and costs,” they say. Marco nods, wishing he had a simple way to keep track of his experiences without needing a full blog setup.


**Afternoon**

After lunch, Marco hikes up a hill to visit a famous temple. He loves the view but forgets the name of the guide who shared interesting stories about the site. “I should’ve written it down somewhere,” he thinks as he heads back down.


**Evening**

Back at the hotel, Marco flips through his notebook to organize his thoughts about the day. Between half-written entries and missing details,it's hard to make sense of it all. “I need something to help me track my trips better,” he sighs, resolving to find a more structured way to journal.
