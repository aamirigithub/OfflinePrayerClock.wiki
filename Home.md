# Offline Prayer Time clock

There are four parts of this project
1. SBC - Raspberry PI
2. LAMP server
3. Two excel sheets. There are two excel sheets, first is to calculate iqama time and other will be uploaded to clock database
4. Code in PHP

# STEPS
1. Open "yearly-prayer-time-calculator.xlsx", on line one add the iqama difference from actual time, e.g., you want iqama time after 15 minutes of Azan time then enter in column C, it will calculate the iqama for whole year. In similar way calculate iqama for other azan timings
2. Open "prayerTime_Offline.csv" and add the whole column of iqama from first sheet and accordingly rest of the iqama's time for other columns
3. Make sure "prayerTime_Offline.csv" Date format is yyyy/m/d, use yyyy-mm-dd and time format is hh:mm:ss

# Data import instructions
1. In web browser http://<192.168.1.101>/phpmyadmin/
2. Date format should be yyyy/m/d, use yyyy-mm-dd on excel and time format should be hh:mm:ss
3. Login to phpMyAdmin 
4. select data table
5. Click on SQL and execute DELETE FROM `prayersTime`; and click Go
6. It will delete whole data from table
7. Click on import, and choose a file
8. Make sure uncheck all other boxes
9. click Go button
10. Data should be uploaded with any error