# healthcare-appointment-attendance-analysis

## overview
An end-to-end healthcare appointment analysis project using Excel and Power BI to identify factors influencing missed appointments, evaluate attendance patterns, and provide data-driven recommendations to improve patient attendance.

<img width="974" height="544" alt="adeyeye healthcare" src="https://github.com/user-attachments/assets/55f37444-9499-4b20-83b3-08c17b48cc81" />

## Introduction

For this project, I worked with a healthcare appointment dataset containing 110,527 appointment records and 14 columns. The dataset provides information about patients, scheduled appointments, appointment dates, age, gender, neighbourhood, medical conditions, SMS reminders and attendance status.

I used this dataset to understand patient attendance patterns and identify factors associated with missed medical appointments. My analysis focuses on how patient characteristics, appointment timing and reminders relate to attendance.

## Problem Statement

Missed medical appointments can lead to wasted hospital resources, disrupted schedules and reduced access to healthcare for other patients. When patients fail to attend their appointments, healthcare providers may struggle to manage their time and serve patients efficiently.
I want to investigate the patterns behind missed appointments by examining patient demographics, neighbourhoods, appointment weekdays, SMS reminders, medical conditions and waiting time. The aim is to identify areas where healthcare providers could improve attendance and appointment management.

## Industry: : Healthcare
Key stakeholders :Hospital management,Doctors and nurses,Appointment and administrative staff

## project structure

Pre-Analysis Board → Where I observe and cleaned my dataset, defined objectives and analytical approach

In-Analysis Board → Where I explored patterns and generated insights

Dashboard Interface → Where I visualized key metrics

Post-Analysis Board → Where I summarized findings and recommendations

## The objectives of my analysis are to:

Measure the overall appointment attendance rate and no-show rate.

Identify the age groups and gender categories with higher no-show rates.

Identify the weekdays with the highest appointment no-show rates.

Examine the relationship between SMS reminders and patient attendance.

Assess whether the number of days between scheduling and an appointment is associated with no-shows.

Provide recommendations that could help healthcare providers improve attendance and manage appointments more effectively.


## Data Cleaning & Transformation:
Before analyzing the data , I cleaned and prepared the dataset to ensure accurate metrics and clear reporting:

Fixed Column Names: Standardized column names so they are easy to read and reference during modeling 

Corrected Negative Ages: Removed an invalid record where a patient's age was listed as -1.

Fixed Handled Dates: Converted both ScheduledDay and AppointmentDay into clean date formats (removing timestamp clutter where necessary) so I could accurately calculate some metrics.

Normalized Binary Flags: Converted columns like SMS_received, Hypertension, Diabetes, and Scholarship into standard numbers (1 for Yes, 0 for No) so they work seamlessly in calculations.

## created new measures and column:
I created new calculated columns and measure in the dataset to allow for better filtering, grouping, and breakdown analysis:

## measures:
SMS Reminder Rate

No-Show Rate %

Attendance Rate %

No-Show Appointments

Completed Appointments

## columns:
Appointment Weekday: Extracts the day of the week (e.g., Monday, Tuesday) from the appointment date.

Weekday Sort: Generates a numerical day order (1 for Monday through 6 for Saturday) to keep charts sorted chronologically instead of alphabetically.

Lead Time Days: Calculates the exact number of days between when the appointment was booked and the actual appointment date.

Age Group: Groups patient ages into clear demographic categories.

Lead Time Group: Categorizes booking wait times into actionable time windows.




## key insights

## Overall Appointment Performance

In analysis insight:

I found that 110,527 appointments were recorded, with 88,208 completed and 22,319 missed. This means approximately one in every five appointments was missed. The overall attendance rate was 79.81%, showing that missed appointments remain an important area for improvement.

## No-Show Rate by Age Group
<img width="402" height="183" alt="adeyeye healthcare 2" src="https://github.com/user-attachments/assets/00f97334-2431-4b82-b8a0-247a5d820139" />

In analysis insight:
Young Adults Have the Highest No-Show Rate

I observed that patients aged 13 to 24 recorded the highest no-show rate at 25.62%, followed by those aged 25 to 39 at 22.51%. Senior patients aged 60 and above had the lowest rate at 15.31%. This suggests that younger patients may need more support or engagement to attend their scheduled appointments.




## Attendance by SMS Reminder Status
<img width="395" height="193" alt="adeyeye healthcare 3" src="https://github.com/user-attachments/assets/e5267f5e-f3de-4665-975a-594ff5a829bb" />


In analysis insight

Patients who did not receive an SMS reminder recorded an attendance rate of 83.30%, compared with 72.43% among patients who received an SMS. The no-show rate was also higher among patients who received SMS reminders, at 27.57%, compared with 16.70% among those who did not.

This indicates that receiving an SMS was not associated with higher attendance in the displayed data. 



## Attendance Rate by booking Lead Time 
<img width="293" height="178" alt="adeyeye healthcare 5" src="https://github.com/user-attachments/assets/bd6b022d-b5aa-4ce0-bb68-730960462f63" />

In analysis insight:
I found that same-day appointments had the highest attendance rate at 95.35%. Attendance declined as the time between scheduling and the appointment increased. Appointments booked 30 or more days in advance had the lowest attendance rate at 67.00%. This suggests that patients may be more likely to forget or miss appointments scheduled far in advance.


## No-Show Appointments by day
<img width="297" height="190" alt="adeyeye healthcare 1" src="https://github.com/user-attachments/assets/c1bf2f64-0720-4221-a75f-2468debdf5ec" />


In analysis insight:
 Saturday Records the Highest No-Show Rate

I observed that Saturday recorded the highest no-show rate at 23.08%, followed by Friday at 21.23%. Thursday had the lowest rate among the weekdays at 19.35%. The difference suggests that appointment attendance varies by day, with Saturday requiring closer attention.


## No-Show Appointments by Gender
<img width="213" height="192" alt="adeyeye healthcare 4" src="https://github.com/user-attachments/assets/2a37a4ca-ba9a-4bb4-9fbe-ffffcf329b2e" />


In analysis insight:
 Missed Appointments Are Nearly Even by Gender

I noticed that females accounted for 50.43% of the no-show appointments displayed, while males accounted for 49.57%. The difference is small, suggesting that missed appointments are almost evenly distributed between the two groups



## Recommendation

1, I recommend that the healthcare facility focus on reducing missed appointments through timely reminders, easier rescheduling, and follow-up with patients who frequently miss appointments. Monitoring the no-show rate monthly would also help measure progress.

2, targeted reminders for younger patients, flexible appointment scheduling, and simple options to confirm or reschedule appointments. The facility should also investigate possible reasons for missed appointments among younger age groups before deciding on specific interventions.

 3, sending reminders at different stages, especially for appointments booked several weeks ahead. A reminder shortly before the appointment, along with an option to confirm or reschedule, may help improve attendanc

4, facility review how SMS reminders are assigned and whether patients receive them on time. It should also compare similar patients who receive and do not receive reminders to better understand their impact. 


## Conclusion

This project provided an opportunity to apply my data analysis skills to a real-world healthcare challenge. From data cleaning and preparation in Excel to data analysis and dashboard development in Power BI, I worked through the different stages of the analytical process to turn raw data into meaningful insights. The findings revealed patterns in patient attendance and highlighted areas where healthcare providers can improve appointment management and reduce missed visits. Overall, this project strengthened my practical experience in data analysis, data visualization, and communicating findings in a way that supports informed decision-making.

