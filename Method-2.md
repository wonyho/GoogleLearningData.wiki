**Method 2: Behavior Tracking**

This method implements JavaScript-based data tracking to monitor learner behavior on educational platforms. It provides educators with valuable insights into learner engagement levels by capturing user activity metrics and dynamically storing them in Google Sheets using Google Apps Script.

---

### **Overview of Features**
1. Dynamic Behavior Tracking: Automatically captures and records user interactions, such as time spent on pages and scrolling depth.
2. Customizable Metrics: Tracks various behaviors like click frequency, engagement time, or specific page interactions.
3. Automated Data Transfer: Sends collected data directly to a Google Sheet for analysis.

---

### **Step-by-Step Implementation**

#### **Step 1: JavaScript-Based Tracking**

To collect user behavior data:

1. Include the following JavaScript snippet on the webpage to track user interactions:

```javascript
// Start tracking time
let startTime = Date.now();

// Monitor user behavior before page unload
window.addEventListener('beforeunload', () => {
  const duration = Date.now() - startTime; // Time spent on the page
  const trackingData = {
    page: location.href, // Page URL
    duration: duration, // Time in milliseconds
    user: "Student Name or ID" // Optional user information
  };

  // Send data to Google Apps Script Web App
  fetch('https://script.google.com/macros/s/your-script-id/exec', {
    method: 'POST',
    body: JSON.stringify(trackingData),
    headers: { 'Content-Type': 'application/json' },
  });
});
```

2. Ensure the fetch URL (your-script-id) is replaced with your deployed Google Apps Script Web App ID.

#### **Step 2: Google Apps Script Setup**

Create a New Script:

Open the target Google Sheet.
Go to Extensions > Apps Script to open the script editor.
Add the Following Code:

```javascript
function doPost(e) {
  const params = JSON.parse(e.postData.contents);
  const sheet = SpreadsheetApp.openById("your-google-sheet-id").getActiveSheet();

  // Append data to the spreadsheet
  sheet.appendRow([new Date(), params.page, params.duration, params.user]);
  return ContentService.createTextOutput("Data recorded successfully.");
}
```

Replace "your-google-sheet-id" with the ID of your Google Sheet where you want the data to be stored.

Deploy the Script as a Web App:

Click Deploy > New Deployment > Web App.
Set Who has access to "Anyone with the link."
Save the Web App URL for the JavaScript snippet.
Step 3: Test the System
Embed the JavaScript code on a test webpage.
Visit the webpage and perform various actions (e.g., spend time on the page, scroll, click buttons).
Check the Google Sheet to verify that the tracking data (time spent, page visited, etc.) has been recorded.
Example Use Case
An instructor embeds the tracking script into their course materials to analyze:

Time spent on each chapter of an online textbook.
Engagement with additional resources (e.g., videos or exercises).
Overall participation in optional activities.
By analyzing this data, the instructor can identify chapters that require further clarification or determine which activities are most engaging.

---

### **Benefits**

- Enhanced Engagement Insights:
> Helps identify trends in user behavior to improve course design.
- Easy Integration:
> The lightweight JavaScript snippet can be embedded in any webpage.
- Customizable Tracking:
>  Allows educators to monitor a wide range of metrics.
---

### **Challenges**

Data Privacy:
Ensure compliance with data regulations like GDPR or FERPA, especially if user identification is collected.
Script Management:
Requires access to the webpage source code for JavaScript implementation.

---

### **Next Steps**

Share the tracking implementation with educators.
Analyze the collected data to refine course content and improve learner engagement.
Consider additional features, such as integrating analytics tools for automated reporting.

---
This is for my MediaWiki implementation:
1. Enable the Gadgets Extension
Open your MediaWiki LocalSettings.php file (found in the root directory of your MediaWiki installation).

Add the following line to load the Gadgets extension:

```php
wfLoadExtension('Gadgets');
```
Save the file and reload your MediaWiki site. This activates the Gadgets extension.

2. Create the Gadgets Definition Page
The MediaWiki:Gadgets-definition page is where you define all your gadgets.

Go to https://your-wiki-url/wiki/MediaWiki:Gadgets-definition on your wiki.<br>
https://okmindmap.org/KoreanWiki/index.php?title=MediaWiki:Gadgets-definition for my case.<br>

Add a definition for your behavior tracking script. For example:

```plaintext
* BehaviorTracking[ResourceLoader|default]|BehaviorTracking.js
```
BehaviorTracking: Name of the gadget.
[ResourceLoader|default]: Specifies that the script will use the ResourceLoader and will load by default for all users.
BehaviorTracking.js: Name of the JavaScript file containing the tracking code.

Save the page.

3. Create the Gadget JavaScript File
Go to https://your-wiki-url/wiki/MediaWiki:Gadget-BehaviorTracking.js.<br>
https://okmindmap.org/KoreanWiki/index.php?title=MediaWiki:Gadget-BehaviorTracking.js for my case.<br>
Add your JavaScript code. For example:

```javascript

// Start tracking time
let startTime = Date.now();

// Monitor user behavior before page unload
window.addEventListener('beforeunload', () => {
  const duration = Date.now() - startTime; // Time spent on the page
  const trackingData = {
    page: location.href, // Page URL
    duration: duration, // Time in milliseconds
    user: mw.config.get('wgUserName') || "Anonymous" // Optional user information
  };

  // Send data to Google Apps Script Web App
  fetch('https://script.google.com/macros/s/your-script-id/exec', {
    method: 'POST',
    body: JSON.stringify(trackingData),
    headers: { 'Content-Type': 'application/json' },
  }).catch(err => console.error('Error sending tracking data:', err));
});
```
Save the JavaScript file.

4. (Optional) Customize Gadget Loading
By default, the gadget will load for all users if you included default in the definition. However, you can make it optional:

Remove |default from MediaWiki:Gadgets-definition:

```plaintext
Copy code
* BehaviorTracking[ResourceLoader]|BehaviorTracking.js
```

Instruct users to enable the gadget via their preferences:

Users can go to https://your-wiki-url/wiki/Special:Preferences.
Under the Gadgets tab, they can enable the BehaviorTracking gadget.

5. Test the Gadget
Clear your browser cache (to ensure the latest JavaScript loads).
Visit a page on your wiki to confirm the tracking behavior is active.
Perform actions like spending time on the page and reloading it.
Verify the tracking data is being sent to your Google Sheet.

6. Optional: Restrict Gadget to Certain Pages
If you want the tracking script to run only on specific pages, modify the JavaScript to include page-based conditions:

```javascript
if (mw.config.get('wgPageName') === 'Target_Page') {
  // Tracking logic here
  console.log('Tracking enabled for this page.');
}
```

Replace Target_Page with the page's title.

Summary of Steps
Enable Gadgets in LocalSettings.php.
Define the gadget in MediaWiki:Gadgets-definition.
Write the tracking script in MediaWiki:Gadget-BehaviorTracking.js.
Test the implementation.
With this setup, the gadget will work seamlessly on MediaWiki. If you need help with testing or debugging, let me know! 😊