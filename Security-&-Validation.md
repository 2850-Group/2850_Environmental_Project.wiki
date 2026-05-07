This document is an outline of how we have thought about and used security & validation throughout the project.

# Security:
As we have used a login system where user details are stored in a database we had to think about how to protect this data.
## Password Hashing:
- We used the python library bcrypt to hash the passwords.
- The hashed value is stored in the database so the original password is only known by the user.

# Validation:
We have used a lot of raw data to create