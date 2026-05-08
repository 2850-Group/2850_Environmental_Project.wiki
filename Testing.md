Scanning Page Tests


Tests for Scanning page

# Test 1: When the camera is deactivated, the scanning page returns an error message.

Input: Camera permissions are turned off, and the Capture button is pressed

Expected outcome:
An error message is displayed saying "black image captured - try again"

Actual outcome:
<img width="680" height="652" alt="image" src="https://github.com/user-attachments/assets/a2c37dac-1d50-4e07-80f7-0d7292871df8" />

Result:
Test Passed

#Test 2: When the camera is shown a picture of a relatively healthy tomato leaf, and the Capture button is pressed

Input: 
<img width="980" height="980" alt="image" src="https://github.com/user-attachments/assets/0bf5106c-5425-4688-8f7b-a2bd2070f2ab" />

Expected outcome:
Label displayed below the camera stating "Tomato - early blight"

Actual outcome:
<img width="390" height="131" alt="image" src="https://github.com/user-attachments/assets/18d4a918-72c1-4dd3-88bf-e0dca924609f" />

Result: Test passed

#Test 3: When the camera is shown a picture of a diseased tomato leaf, and the Capture button is pressed

Input:
<img width="259" height="194" alt="image" src="https://github.com/user-attachments/assets/3baee3e4-2cf0-44cf-9b76-7f8a19958987" />

Expected label: 
Label displayed below the camera stating "Tomato - Septoria leaf spot"

Actual outcome: 
<img width="411" height="127" alt="image" src="https://github.com/user-attachments/assets/f4eea127-298e-4fc1-bdc9-b3f6ef9fc6c0" />

Result: Test passed

#Test 4: When the camera is shown a picture of a diseased corn (maize) crop leaf, and the Capture button is pressed

Input:
<img width="192" height="262" alt="image" src="https://github.com/user-attachments/assets/41006069-f672-42de-b182-37aadc346eff" />

Expected outcome:
Label displayed below the camera stating "Crop (maize) - Northern leaf blight or Crop (maize) - Cercospora leaf spot Gray leaf spot

Actual output:
<img width="494" height="115" alt="image" src="https://github.com/user-attachments/assets/d506ca8d-deee-46df-9e27-51157b2d0fb8" />

Result: Test passed


