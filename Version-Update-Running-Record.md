**This Wiki Entry is a running record of updates done to the current version under construction.**

# 2.9
## Updates
* colour coded tables for grade selections for Know and Grow
* added "Know and Grow Groups" sheet behind the scenes for big-picture by-question results
* Separated Frontier Division into 5 Areas
* Added "Table 4" to generate Achievement Groupings for all grades and Cohorts (included dynamic titles to list exactly which Cohorts are included, included 2018 Baseline data for grades 7 and 8.
* Added "Export Data" button -> creates a .cvs file and a PDF with a summary of the included data.
* Purged some unused sheets and references to them in scripts.


# 2.7
## Updates
CRITICAL UPDATE
*In the previous version of the file the Answer Lookup table had not been sorted after new test events were added. This created errors in the lookup values in the Data table. The tables are now properly sorted and a button was added to the Data sheet to force re-lookup of the values. 

2.71 - June 11, 2019
*Fixed a dislocation of data to tables that caused the Strand Average graph for the student report to remain static
*Added a refresh command to the Re-Lookup script
*Reordered sheets so overall average graph will print immediately after the title page
*Added a SortCriticalPages routine to the packaging script
*Fixed column width on StRptOutcomes to accommodate 100%


# 2.6x
## Updates
## 2.62
* Added new divisions to dropdown selector
* Added 2019 answer sets for grades 5, 6, 7, 8
## 2.65
* Added "Know and Grow" reports to Custom Report Selector
## 2.67
* Set form default year to 2019
* Corrected answer lookup for Grade 7 Question 8 (correct answer was indicated as D, is now B)

# 2.6
## Updates
* Added three sheets for different displays of **achievement groupings**
* Added a new field describing data arising from **one or two years** of participation in the project
* Added a sheet to display **percent achievement** alongside the outcome statement
* Added **Custom Report Selector** for selecting user-determined report sheet sets based on current slicer selections
* Added answer set for **2019 Gr. 9 responses**
* Made **GENDER entry optional** - adjusted data entry window moving Gender last, added "optional" to frame title, and removed code to require entry

## Priority work to do on this file
Add a method (dashboard, PDF report) to display summary of the complete data set in the file - Division, Schools, Teachers, Number of Students, by year
Cleanup interface for Table sheets, or set them for printing remotely
Get start-warning working
Remove mandatory gender indicators - make optional 

## Completed Items
Rebuilt Reports filters
Removed two data tables that made their way in from other versions

# 2.4xx

## Updated School List
Updated school list with information from [2017-2018 Schools in Manitoba](https://www.edu.gov.mb.ca/k12/schools/2018_mb_schools_book.pdf). Specifically: 
`NonFunded	      Old Colony Mennonite School	          2300  Reinfeld`
`Pembina Trails	      Ecole South Pointe School	                  2302	Winnipeg`
`Seven Oaks	      Ecole Riviere Rouge	                  2303	Winnipeg`
`Pembina Trails	      Pembina Trails Alternative High School	  2304	Winnipeg`
`Seven Oaks	      Maples MET School	                          2306	Winnipeg`
`NonFunded	      Assiniboine Valley Christian School	  2307	Brandon`
`NonFunded	      Inspired Explorations Learning Community    2308	Winnipeg`
`Louis Riel	      Ecole Sage Creek School	                  2310	Winnipeg`
`NonFunded	      Gonzaga Middle School	                  2311	Winnipeg`
`Prairie Rose	      Eagle Creek Colony School	                  2312	Elie`
`Park West	      Monarch Colony School	                  2313	Foxwarren`
`Southwest Horizon    Oakland School	                          2314	Carroll`


## Integrating Macro Support at Startup
This edit makes more obvious and accessible one of the more common troubleshooting issues. A start screen showing instructions on how to properly set the security/trust settings. If the settings are already in place, the page disappears and the user is taken to the data tool start screen.