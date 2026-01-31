## PROJECT OVERVIEW
The project is aimed at helping the company determine the most suitable aircraft to invest based on its durability in checking factors such as incident rates, number of fatalities and level of damage

## BUSINESS UNDERSTANDING
The main stakeholders for the company are the investors. The investors seek to determine the best aircraft to invest in based on cost and risk. 


## DATASET USED
To establish the most suitable aircraft, I have used python to analyse the flight.csv data and tableau to visualize the data.

## DATA STRUCTURE OF THE DATASET
| Column | Description |
| :--- | :--- |
| `acc.date` | Date of the accident |
| `type` | Aircraft type  |
| `operator` | The airline or organization flying the craft |
| `fat` | Fatality count (formatted as 'Total' or 'Crew+Pax') |
| `dmg` | Damage severity (Non, Min, Sub, W/O) |

## DATA ANALYSIS WITH METHODOLOGY
The data analysis and graphical representation of the data was done using python libraries. The jupyter notebook is labelled as Phase_1_project.ipynb. Data visualization was done using tableau public through the link "https://public.tableau.com/app/profile/jackline.wangithi/viz/project1project/Dashboard2"

## RESULT
![alt text](image-1.png) is a bar graph that shows the top 15 aircrafts with most incidents but zero fatalities
![  ](image-2.png) is a bar graph shows the top 15 aircrafts with minimum damage after an incident.

## DISCUSSION
From the analysis, the top 3 aircraft type with the highest non or minimal damage incidents are Boing 737-8AS(WL), Airbus A320-232 and Airbus A330-243.
The top most safe aircraft types by analyzing the most incidents against zero fatalities are Boing 737-8AS(WL), Airbus A320-232 and ATR 72-600(72-212A).
Based on the analysis of the aircraft types with the minimum number of total accident are Boing 767-3S2FER, Airbus A320-211 and Cessna 208 Grand Caravan

## RECOMMENDATIONS
In making our investment decisions, we prioritize Boing 737-8AS(WL) because it has zero fatalities and minimal damage incidences.
The Cessna 208 Grand Caravan is also considered because it is the mostly used aircraft type with the low damage incidents.
Another aircraft type that is highly recommended is Airbus A320-232 due to its low accident record and minimal damage. 
The three aircraft types recommended save on costs of repairs, insurance and mantainance costs hence more economical for the company to invest in.

## Conclusion
Therefore, I would recommend the company to purchase the Boing 737-8AS(WL) due to its low risk of fatalities and low mantainance costs. 