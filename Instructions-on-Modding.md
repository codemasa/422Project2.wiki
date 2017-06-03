# Generally
With the Android setup editing this project should be simple enough if you are familiar with Java and XML style documents. The files are nested deeply in directories. If you are not using Android Studio, this document can help you find and identify all of the proper documents.

----
**The Java files should be found [here](https://github.com/codemasa/422Project2/tree/master/OnTRCK/app/src/main/java/project2/ontrck):**

`422Project2/OnTRCK/app/src/main/java/project2/ontrck/` 

----
**While the page layout XML files should all be found [here](https://github.com/codemasa/422Project2/tree/master/OnTRCK/app/src/main/res/layout):**

`422Project2/OnTRCK/app/src/main/res/layout/`

----
**If you are interested in fiddling with the colors look [here](https://github.com/codemasa/422Project2/tree/master/OnTRCK/app/src/main/res/values):**

`422Project2/OnTRCK/app/src/main/res/values/colors.xml`

----
##   

# More Specifically
* The main menu is created using the MainActivity.java file in conjunction with activity_main.xml
* When scheduling a task, these pages are used in this order:
1. **Code:** ShedulePage.java   
**Layout:** shedule_page.xml
2. **Code:** SecondSchedulePage.java  
**Layout:** second_schedule_page.xml
3. **Code:** EndTimeSchedulePage.java  
**Layout:** end_time_schedule_page.xml
4. **Code:** InsertEvent.java  (This file just saves the input and does not have a display.)
* **TO-DO:** List other features.