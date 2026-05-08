# User Stories: Ben

## User Story 1
**As a** farming community coordinator,
**I want to** view all disease reports in one central dashboard,
**So that** I can quickly identify patterns and warn unaffected members before the outbreak spreads.

**Acceptance Criteria:**
- Given there are disease reports, when I view the dashboard, I can see all reports and their locations
- Given multiple reports appear in one area, I can identify patterns and alert nearby farms


**Reflection:**
We have successfully implemented a dashboard where a user can switch between farms and can see current alerts and what location they are at. By being able to compare the graphs of data points over different farms a user can identify patterns and would be able to warn other farms.
***


## User Story 2

**As a** farming community coordinator,
**I want to** compare the severity of reported outbreaks across different farms,
**so that** I can prioritise urgent cases and give targeted advice instead of sending generic warnings to everyone.

**Acceptance Criteria:**
- Given multiple outbreak reports, when I use the comparison feature, I can see the severity of each case
- Given some outbreaks are severe, I can prioritise those farms and send targeted advice

**Reflection:**
A user can compare data points across farms and by analysing spikes over the whole period we have data for, the user can see how severe it is. Each alert gives advice on how to help with the problem.
***


## User Story 3

**As a** farming community coordinator,
**I want to** view the trend of past outbreaks in my local area by season,
**so that** anticipate recurring threats.

**Acceptance Criteria:**
- Given historical data exists, when I view the trends section, I can see outbreaks by season
- Given a seasonal pattern appears, I can warn farms in advance.


**Reflection:**
The filter function allows users to filter data by time period to look at different seasons. By seeing data points for the entire time the sensors have been running, a user can see seasonal trends 
***

# User Stories: Dr Charles

## User Story 1
**As a** researcher,
**I want to** filter data by region, timings and type,
**So that** I can see and analyse trends and produce reports.

**Acceptance Criteria:**
- Given that I am viewing the data, when I apply the filters, The data updates to match my selections. 

**Reflection:**
We have implemented filters on all data points so that each data point has a graph that can be filtered by date. A user can then compare data across different sites.
***

## User Story 2
**As a** researcher,
**I want to** export the data provided after I have filtered it,
**So that** I can use other tools to provide data analysis and store it locally to aid my research.

**Acceptance Criteria:**
- After data has been displayed, a button can be clicked to export the data
- When the button is clicked, it will download a csv file with data displayed that can be stored locally


**Reflection:**
When the download csv file button is clicked, it downloads a csv file of the current data.
***

# User Stories: Emma

## User Story 1
**As a** farmer,
**I want to** scan a crop and get a plain language result,
**So that** i know whether it's affected and what to do next.

**Acceptance Criteria:**
- Given i have a taken a photo of a crop, when the scan is complete, I can see a clear result that doesnt use technical, unclear, or hard to understand terminology. 
- Given that the crop is identifies as affected, when I view the result, I can see a simple recommended next step
    - eg: monitor, remove, isolate, etc.


**Reflection:**
When a plant is scanned it provides a confidence percentage and then a simple explanation of what is wrong with the plant. We have not implemented advice as there are a lot of different diseases that we do not have expertise on and it would have been too complex.

***

# User Stories: John

## User Story 1
**As a** shop owner,
**I want to** be able to see if a crop is diseased,
**So that** I can dispose of them.

**Acceptance Criteria:**
- Given I think a crop is diseased, when I scan them, I can see if they are diseased or not
- Given that I have heard that a pest is spreading, when I look at the app, I can see what areas are being affected


**Reflection:**
The scan feature lets the user know what is wrong with the plant. By looking at the app, the user can look at each site and see the alerts to then compare outbreaks across sites.

***


## User Story 2
**As a** shop owner,
**I want to** easily use the app,
**So that** I do not find it too hard to check my crops.

**Acceptance Criteria:**
- Given that I want to check if a crop is diseased, when I go to use the app, I can easily navigate to the relevant section
- Given that I have never used the app before, when I use it for the first time, I want to be able to easily tell what everything does


**Reflection:**
We did not implement  a way to look at which crops are affected as it became too hard to store every possible plant. However, the fact that the scan is so easy to use and also that a user can compare alerts across farms means that a user can easily see what farms are affected. 
By the UX tests and pilot tests we can see that users find the app easy to use.


***


## User Story 3
**As a** shop owner,
**I want to** not buy crops from a diseased area,
**So that** I do not sell bad crops to customers.

**Acceptance Criteria:**
- Given that there is a diseased area, when I look at the app, I want to be able to see areas with diseased crops
- Given that there is an area that is fine, when I look for areas on the app, I want to see that certain areas are fine


**Reflection:**
There is not a clear way to see that areas are ‘locked down’ but by seeing alerts and looking at past trends on the graphs, a user can see if a farm is going through a period of issues.

***

# User Stories: Penelope

## User Story 1
**As a** member of the council,
**I want to** see a summary of the current environmental climate,
**So that** I can advise residents on potential issues.

**Acceptance Criteria:**
- Given that the application has provided new informatiom, I can inform the residents of my council how it will impact their current situation and farming habits.
- Given that there has been a change in the environmental climate, I can see a summary of the situation and impacts to relay back to the other members of the council.


**Reflection:**
Users can see the alerts on the dashboard that describe the changes in the farm climate. There are also graphs that show the progression in each different statistic that allow the users to gather understanding of the past and current trends.

***

# User Stories: Stephanie

## User Story 1 

**As a** Distribution Manager
**I want to** track affected areas,
**so that** I can direct resources there.

**Acceptance Criteria:**
- Given there is an outbreak, when I look at the map on the app, I can see affected areas and nearby farms
- Given that I want to prevent contamination, I can use the app, so that I can mark farms as contaminated


**Reflection:**
These features are not implemented as we did not receive the necessary data from the data set to give exact geographical locations. This limited our ability to use maps and mark other nearby affected areas. Our temporary solution until we receive this data was to separate the site data and compare them so there is still the ability to see what type of plant is affected even without the actual location.

## User Story 2

**As a** Distribution Manager
**I want to** quickly scan plants,
**so that** I can identify breakouts.

**Acceptance Criteria:**
- Given there is a diseased plant, I can use the app, to scan a plant and find the disease
- Given there is a diseased farm, I can use the app, to mark the farm as diseased


**Reflection**:
We have implemented the ability to scan a plant and find any diseases it might have so that the user can identify issues with their crops. However, the user cannot mark the farm as diseased because as we were developing we realised this feature wasn't entirely relevant due to how we approached other issues. The alert system fluctuates quite rapidly so marking the farm as diseased would not be realistic as the diseases change quite rapidly so the farm is never at a completely diseased state.

## User Story 3

**As a** Distribution Manager
**I want to** see all locations on a map,
**so that** I can manage outbreaks.

**Acceptance Criteria:**
- Given there is an outbreak at at farm, I can look at the map, to see exactly where the outbreak is
- Given there is a outbreak, I can look at a map, to see nearby farms and alert them


**Reflection:**
We have not implemented a map to look at the location of the alerts which was mainly due to the data we were given and it not being applicable. Our dataset gave us sites but there was no indication of an actual location on a geographical map so this was not able to be implemented.