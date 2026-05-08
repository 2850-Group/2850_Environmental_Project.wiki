# Frontend:

# Testing:
## Dashboard_test.py
- Claude was used to give a suggested test plan so that we could see if we had missed any tests. We compared the suggested test plan with our own so that we could make sure we covered all areas.
- Claude was also used to help understand how to test Kivy, as this was our front-end library, and it helped form how to do logic-based unit tests, which initially we were unsure how to approach.

## Dashboard.py
- Claude was used for the positioning and layout of all of the Kivy widgets in our application, e.g. size_hint, height, spacing. 
- Claude was used for all redraw, draw, build and binding of widgets in our application.
- Gemini was used to help display the graphs

## Model.py
- Claude was used to help us understand how to prepare the images for training the AI, including caching, shuffling and prefetching the data.
- Claude was also used to understand how to train a MobileNetV2 model (including using an optimiser) and how to create the model itself.