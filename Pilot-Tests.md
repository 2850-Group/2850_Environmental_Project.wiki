## Privacy and Ethics Statement
* I confirm all participant data is anonymous (session IDs use P1_xxxx format, not real names) 
* I confirm all screenshots are cropped/blurred to remove PII (no names, emails, student IDs visible).
* I confirm all participants gave informed consent.
* I confirm that all results are real and not fabricated. 
* I confirm this work is our own.

## Pilot Study – Planning & Consent Gathering 

### Task 1 
Scenario: You are a farmer that wishes to sign up for the app. Use the sign up page to create an account. 

Action: Sign up

Success Criteria:
*  Participant navigates to the sign up page 
*  Participant enters name, username and password 
*  Participant selects farmer 
*  User account is created 
Target Time: 60 seconds 
Linked to story: ‘John’ User Story 2
 
### Task 2
Scenario: You wish to filter temperature by region over the period between 2022-10-18 and 2022-10-25 at the Brassica site. (User is already logged in)

Action: Filter

Success Criteria:
* Participant selects the correct site
* Participant clicks on the graphs
* Participant filters by the dates
* Filtered graph is displayed
Target Time: 60 seconds 
Linked to story: ‘Dr Charles’ User Story 1

### Task 3
Scenario: You are a coordinator who needs to compare the number of pests in each site all on one graph. (User is already logged in)

Action: Comparison

Success Criteria:
* Participant navigates to the graph for pests
* Participant selects all 3 sites
* Graph for all 3 sites is displayed
Target Time: 60 seconds 
Linked to story: ‘Ben’ User Story 2

### Task 4
**Only Done On the Second Pilot**

Scenario: You are a farmer that wishes to scan a crop they have found. (User is already logged in)

Action: Scan

Success Criteria:
* Participant navigates to the scan section
* Participant clicks the button to scan
* Plant is scanned and a simple explanation is returned
Target Time: 60 seconds 
Linked to story: ‘Emma’ User Story 1



## Consent Script 
Introduction: “Thank you for participating in our HCI evaluation. This will take about 15 minutes. We are testing our Environmental Dashboard, not you. There are no right or wrong answers.”
Rights:
* “Your participation is voluntary. You can stop at any time without giving a reason.”
* “Your data will be anonymous. I’ll use a code (like P1) instead of your name.”
* “I may take screenshots and notes. I’ll remove any identifying information.”
* “Do you consent to participate?” [Wait for verbal yes]

<img width="1528" height="285" alt="image" src="https://github.com/user-attachments/assets/c438233c-b666-4625-bb42-15863c18c1b2" />

## First Pilot

### Participant 1
* Time: 21.48, Confidence: 5
* Time: 68.57, Confidence: 2
* Time: 7.18, Confidence: 4

Debrief:
* Did not know that I could click on the widgets to see the graphs
* Sign up page was very easy to use and select if I was farmer or Researcher
* Once I knew how to access graphs they were very intuitive

### Participant 2
* Time: 18.39, Confidence: 5
* Time: 45.21, Confidence: 3
* Time: 7.92, Confidence: 5

Debrief:
* I got lucky and clicked the widget but it was not obvious that was what I had to do
* I really liked the colour scheme
* Some of the text was quite small

### Participant 3
* Time: 20.32, Confidence: 5
* Time: 130.21, Confidence: 1
* Time: 8.91, Confidence: 3

Debrief:
* Took me ages to realise I could even view a graph
* Once I found the graphs they looked really good 
* The filtering was very cool
* It would be good if the icons actually displayed

### Participant 4
* Time: 17.32, Confidence: 5
* Time: 65.39, Confidence: 3
* Time: 20.35, Confidence: 4

Debrief:
* Signing up was very intuitive with clear buttons
* The graphs were hard to find and if I did not know there were graphs I would not have been able to find them
* Being able to switch through the sites was easy

<img width="1526" height="240" alt="image" src="https://github.com/user-attachments/assets/fd80aaf4-d55f-48cd-bea3-e6a66f7f27ed" />


## Reflection/Initial Thoughts

The main issue that we can see is the fact that it is not clear and obvious as to how to view the graphs. Task 3 had a much shorter mean time than task 2 even though they both involve looking at the graphs. This will be to do with the fact that the users now know how to view the graphs and so this shows us that the app is easy to use, we just need to make the graphs more obvious. Apart from this, everything else was fine. We will now do a first run through of the WCAG checklist and then make all the changes to the UI we need to do. The second run of pilot tests will have a smaller number of participants but will help us in seeing if the UI is complete.


## First WCAG run through

Please see WCAG section

## Fixes to Implement 

### Fix 1

Finding: Hard to know how to find the graphs

Source: Every pilot test

Fix: We have added a button in to clearly demonstrate where to click on the widget

### Fix 2

Finding: Some of the text is too small

Source: Participant 2

Fix: We have increased the size of most of the text 

### Fix 3

Finding: Icons do now show 

Source: Participant 3

Fix: We have switched to a library that has icons that we can display 

_**Please look at Design & Planning page to see incremental UI design**_

## Second Pilot

<img width="1531" height="204" alt="image" src="https://github.com/user-attachments/assets/3139e14a-36cd-4585-bbb5-1e35121961ef" />


### Participant 1
* Time: 19.38, Confidence: 5
* Time: 16.53, Confidence: 5
* Time: 8.23, Confidence: 5
* Time: 27.34, Confidence: 4

Debrief:
* Very intuitive to find everything 
* The scan feature was very cool and easy to use
* The colours of arrows stay red even if there is no change

### Participant 2
* Time: 16.29, Confidence: 5
* Time: 18.51, Confidence: 5
* Time: 7.34, Confidence: 5
* Time: 34.32, Confidence: 4

Debrief:
* The graphs were very easy to filter
* The scan results were very simple to interpret 
* I liked how large and easy to see everything is


<img width="1529" height="284" alt="image" src="https://github.com/user-attachments/assets/4db43d7e-9ddc-49dc-a082-70e736701c1d" />


## Comparison to Original Pilot 

For the re-pilot, we fixed all of the issues that were mentioned in the previous pilot. We also completely changed the look of the dashboard to comply with the WCAG regulations. The fact that we only did 2 participants will impact the results a little bit, but we can clearly see that the app is easier to use after our fixes. We also added in the scan feature which works really well and is easy to use and understand. We saw a much faster completion of task 2 and task 3 which shows us that our fixes made the UI more easily usable. We also saw all of our tests be far under the target time which shows how quick it is to access the various parts of our app.
