This document is an outline of how we have thought about and used security & validation throughout the project.

# Security:
As we have used a login system where user details are stored in a database we had to think about how to protect this data.
## Password Hashing:
- We used the python library bcrypt to hash the passwords.
- The hashed value is stored in the database so the original password is only known by the user.
## Password Criteria:
- We have required the password to be more than 8 characters long to reduce brute force attacks and increase security.

***

# Validation:
We have used a lot of raw data to create our analytical information so we have focused on making sure everything we use is valid.

## CSV Data Input:
- There are quite a few data entries from the original CSV file we receive from the LoRaWAN that contain NaN objects meaning they would skew the dataset if applied.
- We decided to add all the data entries from the pest_monitoring.csv into our pest_control.db
- We then designed a function remove_record_null(data) which is used to clean the data after it is received from a query before it is used to calculate a statistic.
- We also designed the dashboard to display the missing data as a '-' to indicate to the user that there was an error for receiving that data at that specific time stamp.

## Timestamp:
- We have a specific format for the timestamp so it must be a valid date in order to work in the system.

## Kivy Camera:
- If the camera receives an all black image this indicates a camera error to kivy and the system will respond with a relevant error message.
