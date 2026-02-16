Welcome to the CS690-FinalProject-TripTracker wiki!

### Business Requirement


To create a software that aims to organize and increase the amount of information documented from photos, costs, and notes by 10% while tracking trips. Information such as times, places and names will be stored and read from separate files and records may be reported for insights on a specific trip. 

### Use Cases
* UC1: Track a Photo
    * [FR1: Save Information to File](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/1)
    * [FR2: Date and Time Stamp Entered Information](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/4)
    * [FR3: Save a Photo](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/7)
    * [NFR1: User Friendly](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/12)
* UC2: Track a Cost
    * [FR4: Save Information to File](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/2)
    * [FR5: Date and Time Stamp Entered Information](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/5)
    * [NFR2: User Friendly](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/13)
* UC3: Track a Note
    * [FR6: Save Information to File](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/3)
    * [FR7: Date and Time Stamp Entered Information](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/6)
    * [NFR3: User Friendly](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/14)
* UC4: Display Trip Records
    * [FR8: Read File Information](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/8)
    * [FR9: Display Information In Table](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/10)
    * [NFR4: User Friendly](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/15)
* UC5: Total Trip Cost
    * [FR10: Read File Information](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/9)
    * [FR11: Display Sum of Costs](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/11)
    * [NFR5: User Friendly](https://github.com/amciaver/CS690-FinalProject-TripTracker/issues/17)

### Constraints
* The UI will be console-based
* The latest dotnet version will be used

### Prioritiziation
* Features that save data will be prioritized over features that report data as data must exist first. As such, functional requirements listed under UC1-UC3 will have priority over requirements listed under UC4 and UC5. Requirements under UC4 will have priority over requirements UC5 as customer did not explicitly state need for summing trip cost. 
* High Priority
    * FR1- FR7
* Medium Priority
    * FR8 and FR9
* Low Priority
    * FR10 and FR11