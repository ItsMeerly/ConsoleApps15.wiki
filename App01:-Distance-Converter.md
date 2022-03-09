# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
### Class Diagram
*The student should add a Class diagram of their completed App01 here*

## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data

![Imgur](https://i.imgur.com/x8DzelC.png)

### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.

![Screen Shot](https://i.imgur.com/En8Et3F.png)

### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.

![Imgur](https://i.imgur.com/ImoKHzq.png)

### Screen Shot 4
Screen shots showing that the outstanding features are working

![Screen Shot](https://i.imgur.com/kqsIgvT.png)

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Imgur](https://i.imgur.com/t2M3eRk.png)

*For some reason I cannot find any tests, I've tried a handful of different methods to access them, or for the IDE to recognise that they exist, but nothing I have done has unlocked them*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 | 10560 | |
| 02 | Feet to Miles | feet = 10560 | 2.0 | 2 | |
| 03 | Miles to Metres | metres = 2.0 | 3218.69 | 3218.68 | My result was 0.01 off |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 | 2 | |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56 | |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | 2 | |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| Error Message & Repeat | |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | Error Message & Repeat | This did actually work granting me a negative number, but I proceeded to fix it by adding (0 <= 1) to my code |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | Error Message & Repeat | |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
1. An Improvement on this code would be to optimise the conversions for all 30 conversions.
2. Improvement, Extension or limitation
2. A Limitation of this program would be the fact that it's limited to only units of distance / measurements when the concept could work for any unit conversion.
3. Improvement, Extension or limitation
3. A useful extension that could be added to the application could be a library of pre-determined conversion rates, thus having the capability to optimise code and increase the potential usability of the application.
4. Improvement, Extension or limitation
4. Another limitation of the application would be it's UI, since it is console based all you have to interact with is a text box.
5. Improvement, Extension or limitation
5. An Improvement to this application would be having it be re-playable after finishing a full execution.
