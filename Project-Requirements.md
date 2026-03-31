# Main Goal: 

Database for people of the holocaust and their attributes with a UI to interact with the data for research and educational purposes 


## MVP Requirements ("shall") - Non-functional  
* Shall only include information from the USHMM Encyclopedia of Camps and Ghettos  
* Interpreter shall be tested on at least 15% of the people in the ECG 


## MVP Requirements ("shall") - Functional  

Frontend shall... 
* Have a people directory page that lists all the people in the ECG 
* Have a place directory page that lists all the places in the ECG 
* Have a home page that includes information about the project and the ECG 
* Have a keyword search to find people or places 
* Have a person page for each person that includes their name and any associated information 
* Have a place page for each place that includes its name 
* Communicate with database to get people and place data 

Backend shall... 
* Communicate with database via psycopg2 to input and organize people and place data 
* Have a basic interpreter that finds associations between people and places 
* Store connections between ECG text and people 
* Identify key sentences - sentences that mention a person
* Convert each key sentence into an activity/action that can be displayed on the frontend

Database shall... 
* Have three tables – people table, activity table, place table – connected via keys 
* Communicate with frontend and backend separately 
* Accessible by only those with proper access – senior design team, USHMM 


## Feature Requirements ("should") - Non-functional 

* Frontend should be user-friendly 
    * Should be tested with history professors/researchers 


## Feature Requirements ("should") - Functional 

Frontend should... 
* Have a place page for each page that includes a pin point on the map 
* Have a person page for each person that includes a map with associated locations 
* Have time frames associated with each location for each person 
* Have a map where marker color changes based on the amount of impacted people from the ECG in that area, such that severity of clusters is measurable 
* Have a map where camps appear and disappear based on a interactive timeline control

Backend should... 
* Have an interpreter that finds attributes of people (role, title, etc.) 
* Have an algorithm that can expand to future volumes of the Encyclopedia 

Database should... 
* Hold all of the data about people in relation to attributes 
* Store the article numbers for pages with information about a person (for manual review) 