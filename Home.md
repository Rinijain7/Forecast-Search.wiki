Welcome to the Forecast-Search wiki!

A user first opens a page, called **Forecast.php** , where he/she can enter an address (street, city, and state) and select the temperature unit (Fahrenheit, Celsius).
The State field includes a list of all US states.
The initial page is shown in InitialSearchScreen.png

The search form has two buttons:

● Search button: This button validates whether the user provided values for street address, city and state. The validation is implemented in a JavaScript function. If the user did not enter one of the data items, then an alert would be shown with an appropriate message prompting the user to provide complete information. An example of the alert is shown in errormessage.png, and an example of valid input is shown in validinput.png. Once the user has provided valid data, script would send a request to the web server for forecast.php with the form data. You can use either GET or POST to transfer the form data to the web server. A PHP script will grab the data and send it to the Google GeoCode and Forecast.io web services in sequence.
● Clear button: This button will clear the result area, all text fields, unselect the State value and reset the “Degree” field to its default value of Fahrenheit. The Clear operation is done using a JavaScript function.
