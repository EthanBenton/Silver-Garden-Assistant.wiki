# Landing/Home Page 
**Author:**  Ethan Benton, James Tieu

## Purpose
On this page, you will see the navigation bar 4 clickable boxes, and a download database button. Each of the graphs is a clickable box that takes you to a different graph. Thanks to React updating by itself this file can be changed and updated on the fly. When we generate new data and a new graph they are updated on the website based on the new data. At the top, you will see a navigation bar that wraps used to navigate the website. The slides are there to if a more in-depth look is wanted at the project and who made it. There are text boxes at the bottom of the home page that shows updates and suggestions based off the data shown in the graphs, but is solely a visual addition in the prototype.

![HomePageLight](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/73c39617-5b25-4398-9211-f95bb4896cce)
![HomePageDark](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/336a793b-4807-488b-b9d5-eac2207075d3)

# Downloading Database
**Author:** James Tieu, Jonah Peterson

## Purpose
Through this downloadable link, you will be able to download the data yourself to view on your own. Just clicking the link will download the database (.db) file to your computer. From there, you can use any database browser to view the database on your own machine.

![DBDownload](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/69412478/8ef2c20f-77fb-4b25-816c-a6ea17e3bd24)
![DBBrowser](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/69412478/fce99e0d-dbc8-4d64-8e75-9716485b5753)

## Raw Data Graphs
### Purpose
The graphs generated with the PRIA website are both visible on the site itself and can be located in "user_interface/src/frontend/src/graphs" for use and display offsite. These graphs are generated alongside the sample data at the user's request, and display humidity, temperature, and both. The scale used in these graphs ranges from the minimum value to the maximum value recorded.
![graphing_toolLight.py](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/107955f6-984f-4517-91b7-c31da6da6809)
![graphing_toolDark](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/280c2f9d-1b8f-451f-be02-2065d32730dc)

## Josh
### Purpose
This table is to display all of the data points gathered from the sensor. It is separated into 3 categories; temperature, humidity, and all data points with timestamps. Both the temperature and humidity come with a total data point tally at the end of the table and are organized from lowest value to highest.
![htmlDataLight.py](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/793f28ce-9080-40a8-97b0-1e4bc571257d)
![htmlDataDark.py](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/c4334d1e-5fca-4cb8-afce-8d263861d0f3)

## Josh
### Purpose
This table displays the watering schedule based on how many days of data has been collected. There are two tables, the watering schedule and the watering time. The watering schedule table provides which days should be used to water your plant while the time table tells users to either water during the morning or evening.
![WateringScheduleLight.py](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/ac3f6b73-95c8-4d70-a342-5a22d2b95cbd)
![WateringScheduleDark.py](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/0985d00b-7951-4651-a116-c2e550cbf4b7)

## Justin & Aamr
### Purpose
This page is made for graphing the regression model
![RM Graphs](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/112897120/278c242b-daa1-4dec-a306-976da8ad587e)

![RANSAC](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/112897120/5daeedb5-035a-44b0-a798-1e104a962564)

![Ploy Regression](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/112897120/f444366d-c952-4197-b72d-3179f008bb89)
![K-means clustering](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/112897120/d86544c7-828a-4f8d-a39a-155726f21d49)







# Settings Page
**Author:**  Ethan Benton

## Purpose
This page is made for the sole function of switching between dark and light mode

![SettingsLight](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/448f7aa0-5583-4f29-9ed5-d616134bde6c)
![SettingsDark](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/df210812-690e-4771-9a0e-4ae819d5dd05)

# About Page 
**Author:**  Ethan Benton

## Purpose
The purpose of the About page is to inform the user about what PRIA is and also how data flows through the app using the MFCD image.

![AboutLight](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/bc8ac503-1a7e-4a0c-bd45-6d0ca14c1c85)
![AboutDark](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/9858de14-709f-4ab4-ae81-8e39d26f00b5)

# ChooseYourPlant Page 
**Author:**  Ethan Benton

## Purpose
The purpose of the Choose Your Plant page is to track your garden you can add or remove whatever you want but only a select number of plants have a picture and description with them. If you click on the plants with pictures you will receive a description. The plants will save after you close the app.

![ChooseYourPlantLight](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/1aeb8a4d-967a-4a18-8020-ff7d75010504)
![ChooseYourPlantDark](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/16685dd1-5728-4bfc-9536-38cb6e33a37b)

# Simulation Page 
**Author:**  Ethan Benton, Seth Groves

## Purpose
The Simulation Page serves as hub to test varying parameters to your liking including but not limited to:
1. Time Interval and Time Unit: Any non-negative, whole number that acts as a numerical modifier to the time unit ranging from a minute to a month
2. Temperature Range: A slider from 0 to 50 degrees Celsius
3. Humidity Range: A slider from 0% to 100% Humidity
4. Polling Rate: The simulated rate which data is collected, in increments ranging from 10 seconds to 10 minutes
5. Noise Mean: Any non-negative number that adjust the rate in which noise is introduced to the data
6. Noise Standard Deviation: Any number that adjust how far or close the data is to the mean

After all the parameters have been adjusted to your standard, press "Generate Data" which will then allow you to use the two following buttons:
1. Download JSON File: Upon button press, your browser will download a JSON file with the specified parameters
2. Generate Graph: Upon button press, a graph that represents the JSON file will open in a new tab, allowing visualization of the data


![SimulationDark](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/2e05d727-7454-4e41-b41a-8e44a9a96369)
![SimulationDark](https://github.com/EthanBenton/Silver-Garden-Assistant/assets/134439715/e7b8ecd5-195c-4ac1-8361-64a00205c00c)

