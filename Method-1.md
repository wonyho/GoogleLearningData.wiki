**Creating a Flexible Course Evaluation Form Using Google Ecosystem**

This document provides step-by-step instructions to implement a course evaluation system using Google Forms, Google Sheets, and Google Apps Script. The focus is to enable dynamic, decentralized data collection while ensuring simplicity and flexibility for educators and students.

---

### **Overview of Features**  

1. **Dynamic Course Evaluation Form**: Allows students to evaluate courses by embedding a Google Form in a webpage.
2. **Personalized Data Collection**: Students can specify the professor’s spreadsheet for redirection.
3. **Decentralized Storage**: Each professor manages their own data in their Google Sheet.
4. **Automated Workflow**: Uses Google Apps Script to redirect responses dynamically.

---

### **Step-by-Step Implementation**

#### **Step 1: Create the Google Form**

1. **Set Up the Form**:

   - Go to [[Google Forms](https://forms.google.com/)](https://forms.google.com) and create a new form.
   - Add fields:
     - **Student Name**: Short answer.
     - **Professor Name**: Dropdown or short answer.
     - **Spreadsheet URL**: Short answer (students paste the professor’s Google Sheet URL).
     - **Course Feedback**: Paragraph or multiple-choice.
   - Customize form titles and descriptions for clarity.

2. **Link Responses to a Default Google Sheet**:

   - Go to the "Responses" tab in the form and link the responses to a default Google Sheet. This sheet will act as a log for all submissions.

---

#### **Step 2: Embed the Form in a Webpage**

1. **Get the Embed Code**:

   - In the form editor, click "Send," choose the embed icon (`< >`), and copy the HTML iframe code.

2. **Add to Your Webpage**:

   - Paste the embed code into your HTML file:

   ```html
   <iframe src="https://docs.google.com/forms/d/e/<FORM_ID>/viewform?embedded=true" width="640" height="800" frameborder="0">Loading...</iframe>
   ```

   - Replace `<FORM_ID>` with your form’s unique ID.
   - For my MediaWiki case, I set up the localsetting to accept iframe and coded like

```html
   <iframe key="Google" level = "www" path="forms/d/e/1FAIpQLScwhZiI28UDpQhNU95euqYeOjEurJjBdU8SwqaUj6-z0E63WA/viewform?embedded=true" width="640px" height="800px"/>
   ```
---

#### **Step 3: Redirect Responses Using Google Apps Script**

1. **Open Google Apps Script**:

   - In the linked Google Sheet, go to **Extensions > Apps Script**.
   - https://script.google.com/

2. **Add the Script**:

   - Copy and paste the following code:

   ```javascript
   function onFormSubmit(e) {
     if (!e || !e.values) {
       Logger.log("Event object is undefined or missing values.");
       return;
     }
     const responses = e.values; // Array of form responses
     const studentName = responses[1]; // Student Name field
     const professorName = responses[2]; // Professor Name field
     const sheetUrl = responses[3]; // Professor's Spreadsheet URL field

     try {
       const targetSpreadsheet = SpreadsheetApp.openByUrl(sheetUrl);
       const targetSheet = targetSpreadsheet.getSheets()[0];

       // Add headers if the sheet is empty
       if (targetSheet.getLastRow() === 0) {
         const headers = ["Timestamp", "Student Name", "Professor Name", "Spreadsheet URL", "Course Feedback"];
         targetSheet.appendRow(headers);
       }

       // Append the response to the professor’s sheet
       targetSheet.appendRow(responses);
       Logger.log(`Form submitted by ${studentName} directed to ${professorName}'s sheet.`);
     } catch (error) {
       Logger.log(`Error processing form submission: ${error.message}`);
     }
   }

   // Test function to simulate onFormSubmit
   function testOnFormSubmit() {
     const testResponses = [
       "2024-12-23 12:00:00", 
       "Test Student", 
       "Test Professor", 
       "https://docs.google.com/spreadsheets/d/1nArj6t9Gb5Jk76TEc9fkAuicHtS1yjobVphv_30ht10/edit"
     ];
     const e = { values: testResponses }; // Simulating the event object
     onFormSubmit(e);
   }
   ```

3. **Set Up a Trigger**:

   - In Apps Script, go to **Triggers** > "Add Trigger."
   - Choose the function `onFormSubmit`.
   - Set the event source to "From form" and the event type to "On form submit."

4. **Ensure Professors Share Their Spreadsheet**:

   - Professors must share their Google Sheets with the administrator’s Google account (the one running the Apps Script) with **Editor** access.
   - Provide clear instructions for sharing:
     1. Open the spreadsheet.
     2. Click the **Share** button in the top-right corner.
     3. Add the admin’s email (e.g., [admin@example.com](mailto:admin@example.com)) with Editor permissions.

---

#### **Step 4: Test the System**

1. Submit the form with test data:
   - Provide different professor names and spreadsheet URLs.
   - Ensure professors have shared their sheets with the administrator account.

2. Verify that responses are correctly appended to the respective professor’s spreadsheet.
3. Check the default Google Sheet to ensure a backup of all responses is maintained.

---

### **Additional Features (Optional)**

1. **Validation**:

   - Add validation to ensure the spreadsheet URL is accessible and correctly formatted.

2. **Notification System**:

   - Use Google Apps Script to send email notifications to professors when new data is added.

3. **Data Privacy**:

   - Ensure the form submission process complies with GDPR or FERPA if sensitive data is involved.

4. **Backup System**:

   - Create a secondary script to periodically back up all submissions to a master sheet.

---

### **Benefits**

1. **Flexibility**:
   - Each professor manages their data independently, reducing reliance on centralized systems.
2. **Ease of Use**:
   - Students and professors only need basic knowledge of Google Forms and Sheets.
3. **Scalability**:
   - Supports any number of professors and students without significant overhead.

---

### **Next Steps**

- Share the implementation with professors and students.
- Gather feedback on usability and refine the system.
- Expand to include additional features like analytics or quiz capabilities in future methods.

---