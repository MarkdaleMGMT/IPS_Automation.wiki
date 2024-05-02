# Steps to duplicate the IPS Generator Files so they function:
1. In Google Drive, create a new folder corresponding to the branch name (IPS Generator - "")
2. Within this new folder, create a sub-folder called "Generated Templates"
3. Open Google Form file, choose responses, choose kebab menu and change destination Sheet
4. Open associated Google Sheet and add another sheet titled "Relative Percentages"
5. Open script editor, open associated Google Doc template and locate the IDs (the long string of characters between /d/ and /edit in the URL)
6. Update templateID and folderID declarations to associate with the newly copied files 
7. Create trigger to run the function ‘On Form Submit’
8. Test and make sure everything runs smoothly
