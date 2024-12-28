== 3.2 Method 2: Behavior Tracking ==

The second method extends the system's functionality by implementing JavaScript-based data tracking to monitor learner behavior on educational platforms. This method provides educators with valuable insights into engagement levels and interaction patterns by capturing behavioral metrics and dynamically transferring them to Google Sheets.

=== System Configuration ===
1. **Tracking Metrics**:
   * **Page Visit Duration**: Time spent on each page.
   * **Scrolling Depth**: Percentage of the page scrolled by the user.
   * **Click Frequency**: Number of clicks on specific elements.
2. **Data Storage**:
   * Behavioral data is sent to a Google Apps Script Web App URL, which processes the data and appends it to a designated Google Sheet.

=== Implementation Details ===

==== JavaScript-Based Tracking ====
The tracking mechanism is implemented using JavaScript embedded within the webpage. Below is a sample script:

<syntaxhighlight lang="javascript">
// Track time spent on the page
let startTime = Date.now();

// Capture behavior before the user leaves the page
window.addEventListener('beforeunload', () => {
  const duration = Date.now() - startTime;
  const trackingData = {
    page: location.href,
    duration: duration, // Time spent in milliseconds
    user: "Student Name or ID", // Optional user identification
  };

  // Send data to Google Apps Script Web App
  fetch('https://script.google.com/macros/s/your-script-id/exec', {
    method: 'POST',
    body: JSON.stringify(trackingData),
    headers: { 'Content-Type': 'application/json' },
  });
});
</syntaxhighlight>

==== Google Apps Script for Data Processing ====
A Google Apps Script is deployed as a Web App to receive and process the tracking data. Below is the Apps Script code:

<syntaxhighlight lang="javascript">
function doPost(e) {
  const params = JSON.parse(e.postData.contents);
  const sheet = SpreadsheetApp.openById("your-google-sheet-id").getActiveSheet();

  // Append data to Google Sheet
  sheet.appendRow([new Date(), params.page, params.duration, params.user]);
  return ContentService.createTextOutput("Data recorded successfully.");
}
</syntaxhighlight>

==== Deploy the Script as a Web App ====
1. In the Google Apps Script editor, click **Deploy** > **New deployment** > **Web App**.
2. Set the Web App to allow anyone to access it.

=== Example Use Case ===

An educator embeds the tracking script into their course materials to monitor how students interact with specific sections of an online textbook. Data collected may include:
* **Which chapters were accessed.**
* **How much time was spent on each chapter.**
* **Whether students scrolled through the entire content or left midway.**

The collected data is stored in a Google Sheet, which the educator can analyze to identify topics that may require additional explanation or engagement efforts.

=== Benefits ===
1. **Actionable Insights**:
   * Behavioral data provides insights into learner engagement and content effectiveness.
2. **Ease of Integration**:
   * JavaScript-based tracking can be easily added to any webpage or learning material.
3. **Customizable**:
   * Educators can track additional metrics, such as specific button clicks or hover events, by modifying the JavaScript code.

=== Challenges ===
1. **Data Privacy**:
   * Ensure compliance with data protection regulations like GDPR or FERPA.
2. **Script Deployment**:
   * Requires access to the learning platform's HTML and permission to add JavaScript code.

---

This method enables educators to transition from static evaluations to dynamic, behavior-driven insights.
