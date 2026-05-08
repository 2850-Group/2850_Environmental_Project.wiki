## Dashboard_test.py
- Claude was used to give a suggested test plan so that we could see if we had missed any tests. We compared the suggested test plan with our own so that we could make sure we covered all areas.
- Claude was also used to help understand how to test Kivy, as this was our front-end library, and it helped form how to do logic-based unit tests, which initially we were unsure how to approach.

## Dashboard.py
- Claude was used for the positioning and layout of all of the Kivy widgets in our application, e.g. size_hint, height, spacing. 
- Claude was used for all redraw, draw, build and binding of widgets in our application.
- Gemini was used to help display the graphs
- Claude was used to help understand how to include comparison site columns in the exported CSV file, as the primary site and comparison sites are stored separately.
- Claude was used to understand how to implement a toggle pattern for site comparison feature. It suggested using a dictionary so a site key's existence determines if it should be added/removed.

## Model.py
- Claude was used to help us understand how to prepare the images for training the AI, including caching, shuffling and prefetching the data.
- Claude was also used to understand how to train a MobileNetV2 model (including using an optimiser) and how to create the model itself.

## Bridge.py
- Claude was used to understand how to structure the Bridge class, in particular: tick simulation loop, rolling average window, and callback pattern for each tick.
- Claude was used to help implement graph data retrieval, making sure the graph doesn't display data that hasn't yet been reached in the simulation. Also suggested using step-based downsampling for graph rendering.
- Claude was used to help fix the floating point precision issue in _compute_flags and _format_deltas, values were flagged as different when they should have been equal. Fixed by rounding to 1 d.p.
