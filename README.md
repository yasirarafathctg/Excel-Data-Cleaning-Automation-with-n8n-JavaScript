
<div align="center">

# YASIR ARAFATH

### AI AUTOMATION & BUSINESS SOLUTIONS

<p>
  <strong>Building Intelligent Automation for Smarter Businesses.</strong>
</p>

<br>

<h1>EXCEL DATA CLEANING AUTOMATION</h1>

<h3>Automated Data Cleaning with n8n & JavaScript</h3>

<p>
  Transforming messy Excel records into clean, structured
  and business-ready data through intelligent workflow automation.
</p>

<br>

<a href="https://drive.google.com/file/d/1gr6Yy1q1AgxQwoGamfhNS-QhNlQ0aTXK/view?usp=drive_link">
  <img src="https://img.shields.io/badge/▶_WATCH_PROJECT_DEMO-FF6B00?style=for-the-badge&logo=google-drive&logoColor=white" alt="Watch Demo">
</a>

<a href="workflow/excel-data-cleaning-workflow.json">
  <img src="https://img.shields.io/badge/DOWNLOAD_WORKFLOW-0B1B3F?style=for-the-badge&logo=n8n&logoColor=white" alt="Download Workflow">
</a>

<br><br>

<img src="https://img.shields.io/badge/n8n-Workflow_Automation-FF6B00?style=flat-square">
<img src="https://img.shields.io/badge/JavaScript-Data_Processing-0B1B3F?style=flat-square">
<img src="https://img.shields.io/badge/Excel-Data_Cleaning-217346?style=flat-square">

</div>

---

## 📌 PROJECT OVERVIEW

<table>
<tr>
<td>

### The Challenge

Messy Excel datasets often contain duplicate records, empty rows, inconsistent formatting, invalid email addresses, incorrect phone numbers and unstandardized dates.

Manually correcting these issues takes time and increases the possibility of human error.

</td>
</tr>
<tr>
<td>

### The Solution

I developed an automated Excel Data Cleaning Workflow using **n8n and JavaScript**.

The workflow reads the original Excel file, extracts records, performs automated cleaning and validation, and generates a new cleaned Excel file.

</td>
</tr>
</table>

## ⚙️ WORKFLOW ARCHITECTURE

The complete automation pipeline follows these steps:

<div align="center">

<table>
<tr>
<td align="center">
<strong>01</strong><br>
⚡<br>
<strong>Manual Trigger</strong><br>
<sub>Start Workflow</sub>
</td>
<td align="center">→</td>
<td align="center">
<strong>02</strong><br>
📂<br>
<strong>Read Excel</strong><br>
<sub>Load Input File</sub>
</td>
<td align="center">→</td>
<td align="center">
<strong>03</strong><br>
📊<br>
<strong>Extract Data</strong><br>
<sub>Extract Records</sub>
</td>
</tr>
<tr>
<td colspan="5" align="center">↓</td>
</tr>
<tr>
<td align="center">
<strong>04</strong><br>
💻<br>
<strong>JavaScript</strong><br>
<sub>Clean & Validate</sub>
</td>
<td align="center">→</td>
<td align="center">
<strong>05</strong><br>
🔄<br>
<strong>Convert to File</strong><br>
<sub>Generate Excel</sub>
</td>
<td align="center">→</td>
<td align="center">
<strong>06</strong><br>
💾<br>
<strong>Save Output</strong><br>
<sub>Cleaned Excel</sub>
</td>
</tr>
</table>

</div>

## 🖥️ WORKFLOW PREVIEW

<div align="center">

<h3>n8n Automation Workflow</h3>

<img
  src="assets/workflow-screenshot.png"
  alt="Complete n8n Excel Data Cleaning Workflow"
  width="100%"
>

<sub>
Complete workflow showing the automated Excel data processing pipeline.
</sub>

</div>

## ✨ KEY FEATURES

<table>
<thead>
<tr>
<th align="center">No.</th>
<th>Feature</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">01</td>
<td><strong>Empty Row Removal</strong></td>
<td>Removes empty records from the dataset.</td>
</tr>
<tr>
<td align="center">02</td>
<td><strong>Duplicate Detection</strong></td>
<td>Identifies duplicate records using Email and Phone information.</td>
</tr>
<tr>
<td align="center">03</td>
<td><strong>Name Standardization</strong></td>
<td>Converts names into Proper Case.</td>
</tr>
<tr>
<td align="center">04</td>
<td><strong>City Standardization</strong></td>
<td>Standardizes city names using Proper Case.</td>
</tr>
<tr>
<td align="center">05</td>
<td><strong>Email Validation</strong></td>
<td>Checks email addresses for invalid entries.</td>
</tr>
<tr>
<td align="center">06</td>
<td><strong>Phone Validation</strong></td>
<td>Checks phone numbers for invalid entries.</td>
</tr>
<tr>
<td align="center">07</td>
<td><strong>Date Standardization</strong></td>
<td>Converts dates into YYYY-MM-DD format.</td>
</tr>
<tr>
<td align="center">08</td>
<td><strong>Excel Export</strong></td>
<td>Generates a new cleaned Excel file.</td>
</tr>
</tbody>
</table>

## 📊 EXECUTION RESULTS

<div align="center">

<h3>Data Cleaning Performance</h3>

<table>
<tr>
<td align="center" width="33%">
<h1>28</h1>
<strong>INPUT RECORDS</strong>
<br>
<sub>Original Dataset</sub>
</td>
<td align="center" width="33%">
<h1>18</h1>
<strong>CLEANED RECORDS</strong>
<br>
<sub>Final Dataset</sub>
</td>
<td align="center" width="33%">
<h1>10</h1>
<strong>RECORDS REMOVED</strong>
<br>
<sub>During Cleaning</sub>
</td>
</tr>
</table>

<img src="https://img.shields.io/badge/Execution-Successful-16A34A?style=for-the-badge">

</div>

<p align="center">
  <strong>28 Input Records → Automated Cleaning → 18 Cleaned Records</strong>
</p>

<blockquote>
  <strong>Result:</strong> The workflow processed 28 input records and produced 18 cleaned records in a structured Excel output file.
</blockquote>

## 📁 PROJECT RESOURCES

All project resources are organized into dedicated folders.

<table>
<thead>
<tr>
<th>Resource</th>
<th>Description</th>
<th align="center">Access</th>
</tr>
</thead>
<tbody>
<tr>
<td>⚙️ Workflow JSON</td>
<td>Exported n8n workflow configuration.</td>
<td align="center">
<a href="workflow/excel-data-cleaning-workflow.json">Download</a>
</td>
</tr>
<tr>
<td>📥 Original Excel</td>
<td>Messy input dataset used for testing.</td>
<td align="center">
<a href="sample-data/">View Files</a>
</td>
</tr>
<tr>
<td>📤 Cleaned Excel</td>
<td>Processed and standardized output dataset.</td>
<td align="center">
<a href="output/">View Files</a>
</td>
</tr>
<tr>
<td>📑 Final Report</td>
<td>Project report and execution documentation.</td>
<td align="center">
<a href="reports/">View Report</a>
</td>
</tr>
<tr>
<td>🖼️ Workflow Screenshot</td>
<td>Visual overview of the automation workflow.</td>
<td align="center">
<a href="assets/workflow-screenshot.png">View Image</a>
</td>
</tr>
</tbody>
</table>

## 🎥 PROJECT DEMONSTRATION

<div align="center">

<h3>Watch the Automation in Action</h3>

<p>
  See how the n8n workflow processes the original Excel
  dataset and generates the cleaned output.
</p>

<a href="https://drive.google.com/file/d/1gr6Yy1q1AgxQwoGamfhNS-QhNlQ0aTXK/view?usp=drive_link">
  <img
    src="https://img.shields.io/badge/▶_WATCH_SHORT_DEMO-FF6B00?style=for-the-badge&logo=google-drive&logoColor=white"
    alt="Watch Short Demo Video"
  >
</a>

<br><br>

<sub>Video hosted on Google Drive.</sub>

</div>

## 🛠️ TECHNOLOGY STACK

<div align="center">

<img src="https://img.shields.io/badge/n8n-Workflow_Automation-FF6B00?style=for-the-badge&logo=n8n&logoColor=white">

<img src="https://img.shields.io/badge/JavaScript-Data_Processing-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E">

<img src="https://img.shields.io/badge/Microsoft_Excel-Data_Management-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white">

<img src="https://img.shields.io/badge/JSON-Workflow_Configuration-0B1B3F?style=for-the-badge&logo=json&logoColor=white">

</div>

## 🚀 HOW TO USE

Follow these steps to import and run the workflow in your own n8n environment.

1. Download the workflow JSON file from the `workflow` folder.
2. Open your n8n instance.
3. Import the downloaded JSON workflow.
4. Review the workflow nodes and configure the input and output file paths.
5. Provide your Excel input file.
6. Execute the workflow.
7. Check the generated cleaned Excel output.

<blockquote>
<strong>Note:</strong> This workflow uses local file operations. Configure file paths according to your operating system and n8n environment. Review the imported nodes and settings before execution.
</blockquote>

## 💼 BUSINESS APPLICATIONS

This automation approach can support several business operations:

<table>
<tr>
<td width="50%">
<strong>📇 Customer Database Management</strong>
<br>
<sub>Organize and standardize customer contact records.</sub>
</td>
<td width="50%">
<strong>📈 Sales & Marketing</strong>
<br>
<sub>Prepare cleaner contact datasets for business activities.</sub>
</td>
</tr>
<tr>
<td width="50%">
<strong>🗂️ CRM Data Management</strong>
<br>
<sub>Improve consistency across customer records.</sub>
</td>
<td width="50%">
<strong>📊 Business Reporting</strong>
<br>
<sub>Prepare structured datasets for reporting and analysis.</sub>
</td>
</tr>
</table>

## 👨‍💻 ABOUT THE AUTHOR

<div align="center">

<h2>Yasir Arafath</h2>

<strong>AI Automation & Business Solutions</strong>

<p>
I focus on building intelligent automation systems
that help businesses reduce repetitive tasks,
improve operational efficiency, and solve practical
business problems through AI and automation technologies.
</p>

</div>

### Professional Focus

- AI Automation
- AI Agent Development
- Agentic AI
- Workflow Automation
- Business Process Automation
- Application & API Integration
- Cloud Automation
- Social Media Automation
- AI-Powered Business Solutions

## 📬 CONNECT WITH ME

<div align="center">

<a href="https://yasirarafat.com">
  <img src="https://img.shields.io/badge/Website-yasirarafat.com-0B1B3F?style=for-the-badge&logo=googlechrome&logoColor=white">
</a>

<a href="mailto:hello@yasirarafat.com">
  <img src="https://img.shields.io/badge/Email-Contact_Me-FF6B00?style=for-the-badge&logo=gmail&logoColor=white">
</a>

<a href="https://wa.me/8801344551939">
  <img src="https://img.shields.io/badge/WhatsApp-Chat_With_Me-25D366?style=for-the-badge&logo=whatsapp&logoColor=white">
</a>

<br>

<a href="https://linkedin.com/in/yasirarafathctg">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white">
</a>

<a href="https://github.com/yasirarafathctg">
  <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white">
</a>

<a href="https://facebook.com/yasirarafathctgbd">
  <img src="https://img.shields.io/badge/Facebook-Follow-1877F2?style=for-the-badge&logo=facebook&logoColor=white">
</a>

<br><br>

<strong>WeChat ID:</strong> yasirarafathctg

</div>

---

<div align="center">

<h3>BUILDING INTELLIGENT AUTOMATION FOR SMARTER BUSINESSES.</h3>

<strong>YASIR ARAFATH</strong>

<sub>AI Automation & Business Solutions</sub>

<br><br>

<a href="https://yasirarafat.com">yasirarafat.com</a>

</div>
