## Network Throttling Steps (Microsoft Edge)


1. Open DevTools panel by right-clicking on the webpage (use blank space in the header as right-clicking in the map window doesn’t work) and select ‘Inspect’

      <img width="438" height="540" alt="image" src="https://github.com/user-attachments/assets/a6ade355-5d37-435e-b020-565c194f8ebd" />

<br>

2. In the DevTools panel, click on the Wi-Fi symbol to open Network tools
 
     <img width="630" height="106" alt="image" src="https://github.com/user-attachments/assets/649ec59f-4b62-4163-b9a8-4149cad510f7" />

     > _If you don’t see the Wi-Fi symbol, or accidently closed the Network tools tab, you can add it back in by clicking on the plus symbol and selecting ‘Network’ in the dropdown menu_
     >  
     > <img width="224" height="435" alt="image" src="https://github.com/user-attachments/assets/0c5a41bb-3424-469f-8b1a-fbeea3e4d768" />

<br>

3. Click in the ‘No Throttling’ box and select ‘Add…’ under Custom in the dropdown menu

     <p align="left"> <img width="658" height="94" alt="image" src="https://github.com/user-attachments/assets/7cfc5af2-9460-4670-be54-4550ea47af34" /> </p> 
     
     <p align="left"> <img width="226" height="333" alt="image" src="https://github.com/user-attachments/assets/53e73e9b-4c2d-459a-b908-82327ad8eeaf" /> </p>

<br>

4. In the Settings panel that opened, click the ‘+ Add profile’ button under Network throttling profiles 
 
     <img width="728" height="433" alt="image" src="https://github.com/user-attachments/assets/a24c6de8-8f70-46ab-8d32-4bfb602df25d" />

<br>

5. Give your profile a Profile Name, Download value, and Upload value. ***Default Download/Upload measures in kbits/s, not mbit/s, so use a number in the thousands to represent common internet speeds. In this example, I entered 4500 for Download and 1500 for Upload to represent 45mbps down and 15mbps up. Click the ‘Add’ button when finished.
 
     <img width="559" height="273" alt="image" src="https://github.com/user-attachments/assets/5c9c0664-1f75-462c-add4-8d387230b80e" />

<br>

6. You edit or delete your created profile by hovering to the right side of profile to show the edit/delete icons. 

     <img width="565" height="128" alt="image" src="https://github.com/user-attachments/assets/c86c6989-37eb-4df7-996d-69f3f667fd5b" />
 
<br>

7. Click the ‘X’ icon in the top right of the Settings panel to close it, bringing back the DevTools panel.

     <img width="728" height="192" alt="image" src="https://github.com/user-attachments/assets/3444277a-4eda-41d2-8bf9-78613e4c41eb" />

<br>

8. In the Network tab, click in the ‘No Throttling’ box and select your newly created profile in the dropdown menu. Network throttling is now enabled and you can test using your new download/upload speeds!
 
     <img width="171" height="346" alt="image" src="https://github.com/user-attachments/assets/9ebd3933-673d-4c95-bac8-31972d47d18b" />

<br>

9. While Network throttling is enabled you will see a warning icon in the Network tab.

     <img width="334" height="90" alt="image" src="https://github.com/user-attachments/assets/f1f98943-161d-48ff-a535-44fa855e30d5" />

<br>

### <ins>NOTE: Once enabled, Network throttling will be applied across all Microsoft Edge tabs and windows even when you close the DevTools panel. This includes private browsing windows and tabs/windows opened after throttling is enabled. Make sure to revert to ‘No throttling’ once you are done testing!</ins>
