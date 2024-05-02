# App Flow
We’ve created a Google Form for users to send their responses to a Google Sheet. Within the Google Sheet there is a Google Apps Script that makes some calculations then transposes data onto a Google Doc template. After being populated with the user's responses, this Google Doc template then gets converted into a PDF. This PDF is then e-mailed to the user as their Investment Policy Statement.

### Google From
Users begin by filling out a Google Form where they provide responses to a series of questions. Once submitted, these responses are stored in a Google Sheet for further processing.

### Google Sheet
The google sheet stores all of the responses in one sheet and also creates corresponding pie charts in another sheet based off of some of these responses. Both sheets are then used to populate a Google Doc.

### Google Apps Script
An essential component of the system is a Google Apps Script integrated within the Google Sheet. This script not only computes various functionalities but also generates dynamic pie charts based on user inputs. Moreover, it plays a crucial role in personalizing the Investment Policy Statement by replacing template values with user-specific data.

### Google Doc
A meticulously designed Google Doc template awaits, ready to transform into a polished Investment Policy Statement. With data fetched from the Apps Script, the template is populated with personalized information. Once complete, the document converts into a PDF format, ready to be dispatched via email to the users.
