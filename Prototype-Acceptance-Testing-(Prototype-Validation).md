# Prototype Sketch

[Prototype](https://www.figma.com/proto/fBxD4zqIFwmuukHZf8iEXv/Prototype?node-id=16-34&t=TIwwVOHOpACXaAUU-1&starting-point-node-id=1%3A5)

------

# Prototype Acceptance Testing

### **Scanning and Digitization Module**

| Test Case ID | Scenario | Test Steps | Expected Result | Actual Result | Status | Comments |
|--------------|----------|------------|----------------|---------------|--------|----------|
| HU-001-CP1 | The user can scan their paper resume. | 1. Go to the scanning option. <br> 2. Load a physical document. <br> 3. Confirm the scan. | The system should digitize the resume and display it on screen. | (Record result) | Pending | |
| HU-001-CP2 | The user can upload their resume as a PDF or image. | 1. Go to the file upload option. <br> 2. Select a file in PDF or image format. <br> 3. Confirm the upload. | The system should process the file and display it on screen. | (Record result) | Pending | |
| HU-001-CP3 | The system automatically detects resume fields. | 1. Upload a resume with structured data. <br> 2. Verify that the system identifies name, experience, education, etc. | The system should correctly extract fields without manual intervention. | (Record result) | Pending | |
| HU-001-CP4 | The user receives a notification if their resume is incomplete. | 1. Upload a resume with missing data. <br> 2. Wait for the system response. | The system should display a message indicating missing data. | (Record result) | Pending | |

### **Verification and Validation with AI Module**

| Test Case ID | Scenario | Test Steps | Expected Result | Actual Result | Status | Comments |
|--------------|----------|------------|----------------|---------------|--------|----------|
| HU-002-CP1 | The system suggests corrections to improve the resume. | 1. Upload a resume with writing errors. <br> 2. Wait for improvement suggestions. | The system should highlight errors and suggest corrections. | (Record result) | Pending | |
| HU-002-CP2 | AI verifies the coherence of the information. | 1. Upload a resume with inconsistencies (e.g., overlapping dates). <br> 2. Wait for system verification. | The system should detect and flag inconsistencies. | (Record result) | Pending | |
| HU-002-CP3 | The system recommends additional information to improve the profile. | 1. Upload a resume with minimal data. <br> 2. Wait for system recommendations. | The system should suggest adding relevant information. | (Record result) | Pending | |
| HU-002-CP4 | The user receives a warning if any data is unclear or inconsistent. | 1. Enter ambiguous data in the resume. <br> 2. Wait for the system warning. | The system should alert the user about unclear information. | (Record result) | Pending | |

### **Organization and Standardization Module**

| Test Case ID | Scenario | Test Steps | Expected Result | Actual Result | Status | Comments |
|--------------|----------|------------|----------------|---------------|--------|----------|
| HU-003-CP1 | The system organizes the information into a standard template. | 1. Upload a resume. <br> 2. Select the formatting option. | The system should restructure the document into a uniform template. | (Record result) | Pending | |
| HU-003-CP2 | The user can choose from different predefined templates. | 1. Upload a resume. <br> 2. Choose a design template. | The system should apply the selected template. | (Record result) | Pending | |
| HU-003-CP3 | The user can preview before submitting the resume. | 1. Upload a resume. <br> 2. Access the preview option. | The system should display an editable preview. | (Record result) | Pending | |
| HU-003-CP4 | The user can save their data for future submissions. | 1. Complete the resume data. <br> 2. Save the data in the application. | The system should store the information for future use. | (Record result) | Pending | |

### **Sending and Sharing Module**

| Test Case ID | Scenario | Test Steps | Expected Result | Actual Result | Status | Comments |
|--------------|----------|------------|----------------|---------------|--------|----------|
| HU-004-CP1 | The user can automatically send their resume to the recruiter's email. | 1. Upload a resume. <br> 2. Select the automatic send option. | The system should send the resume to the specified email. | (Record result) | Pending | |
| HU-004-CP2 | The user receives confirmation that their resume was successfully sent. | 1. Send a resume. <br> 2. Verify confirmation. | The system should notify the user of successful sending. | (Record result) | Pending | |
| HU-004-CP3 | The user can download their resume as a PDF after processing. | 1. Generate a resume using the application. <br> 2. Select the download option. | The system should allow downloading the document as a PDF. | (Record result) | Pending | |
| HU-004-CP4 | The administrator can configure the email recipients for resumes. | 1. Access settings. <br> 2. Enter a list of recipient emails. | The system should save and use the configured emails. | (Record result) | Pending | |

### **Security and Authentication Module**

| Test Case ID | Scenario | Test Steps | Expected Result | Actual Result | Status | Comments |
|--------------|----------|------------|----------------|---------------|--------|----------|
| HU-005-CP1 | The user can register with their email or Google account. | 1. Go to the registration screen. <br> 2. Enter email and password or use Google. <br> 3. Confirm registration. | The system should create an account and redirect the user. | (Record result) | Pending | |
| HU-005-CP2 | User data is securely stored. | 1. Register and enter personal data. <br> 2. Verify that the data is not accessible without authentication. | The system should encrypt and protect the information. | (Record result) | Pending | |
| HU-005-CP3 | The administrator can manage access and permissions. | 1. Log in as an administrator. <br> 2. Configure user permissions. | The system should allow modifying permissions based on roles. | (Record result) | Pending | |
| HU-005-CP4 | The administrator can log the history of resume submissions. | 1. Send multiple resumes. <br> 2. Verify the submission history. | The system should display a log of records with dates and recipients. | (Record result) | Pending | |
