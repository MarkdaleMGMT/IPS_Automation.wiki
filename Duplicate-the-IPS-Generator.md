1. **Create a new folder in Google Drive:** Manually create a new folder corresponding to the branch name (IPS Generator - "").
2. **Create a sub-folder:** Similarly, manually create a sub-folder called "Generated Templates" within the folder created in the previous step.
3. **Copy the form:** Open the Google Form, make a copy and save it into the folder you created in step 1.
4. **Link the form to a new sheet:** Navigate to the response section of the google form and click "Link To Sheet" and link it to a new sheet.
5. **Add another sheet in associated Google Sheet:** Once your new sheet is linked, click on the "+" icon at the bottom left to add a new sheet, and name it "Relative Percentages".
6. **Add the Google Apps Script:** From the Google Sheet go to Extensions -> App Scripts -> and copy and paste the existing app script in.
7. **Update templateID and folderID declarations:** Manually locate the IDs for the Google Doc template and "Generated Templates" folder.
 - If you have the template and folder open the ID is the long string of characters between /d/ and /edit in the URL
8. **Create trigger:** From the app script create a trigger that should run the function 'On Form Submit'
9. **Test and make sure everything runs smoothly:** After completing the above steps, you would need to manually test each component to ensure everything works as expected.