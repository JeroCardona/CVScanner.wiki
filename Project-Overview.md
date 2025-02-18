# 📝 Product Definition
##  Problem Description and Software Solution
  > Problem: 

The resume review process is slow and tedious for recruiters due to incomplete documents, confusing information, or non-digitalized formats.
This causes delays and requires additional contact with candidates to complete missing details.

  > Solution: 

The mobile application enables users to scan resumes, including physical copies, and utilizes artificial intelligence to verify the information. If any data is missing, the system automatically prompts the user to complete it. Once validated and organized, the information is formatted into a standardized template and sent directly to the company's email, streamlining the hiring process. The application is developed using Google’s ML Kit, React Native, and Flutter to ensure efficient performance.

------

# Team Members and Roles

| Name   | Institutional Mail | Role |  
|------|-----------|--------|  
| Jeronimo Cardona Osorio| jcardonao2@eafit.edu.co  | Analyst / Scrum Master
| Verónica Zapata Vargas| vzapatav@eafit.edu.co  | Product Designer / UX
| Juan Andres Montoya Galeano| jamontoya2@eafit.edu.co  | Developer
| Juan Sebastian Aguilar Carballo| jsaguilarc@eafit.edu.co  | Tester
| Tomas Zuleta Cardona| tzuletac@eafit.edu.co  | Software Architect

------

# Target Audience and System Context

## Target Audience
 1. Job Applicants – Individuals seeking employment who need to submit their resumes to various companies. This group includes recent graduates and experienced professionals. Many may still have physical copies of their resumes, making digitalization a challenge.
 2. Company Recruiters – Professionals responsible for receiving, reviewing, and managing resumes. Their main goal is to speed up the selection process and find candidates that meet the company’s requirements. Recruiters will interact with the system to receive structured and organized resumes.

## System Context
> Software Components
* Mobile Application: Developed using React Native and Flutter, allowing users to scan and manage resumes.
* Artificial Intelligence (AI): Validates and checks for missing or inconsistent resume data. Also suggests missing fields.
* Email Platform: Sends structured resumes directly to recruiters.
> Hardware Components
* Mobile Devices: Users will interact with the application via smartphones or tablets equipped with a camera for scanning.
* Physical Scanners (Optional): Some users may use traditional scanners to digitize resumes before uploading them to the application.

## Context Diagram 

![Context Diagram](https://github.com/user-attachments/assets/6993739e-8809-409f-b07f-5bc3dffe4799)

------

# Interaction Process
## User Interaction Flow
* Resume Scanning

  * Candidate: Opens the mobile app and scans their resume (either digital or physical). If physical, the device camera captures the document.
  * Application: Converts the scanned image into readable digital text.

* Information Validation

  * Application: AI analyzes the scanned resume to check for key information (name, work experience, education, etc.).
  * Application (if incomplete): If missing or inconsistent data is detected, the system requests the candidate to fill in the missing details through a form or guided prompts.

* Data Organization

  * Application: Once completed, the resume data is structured into a standardized template.
  * Candidate: Reviews the final document before submission.

* Resume Submission to Recruiter

  * Application: Uses an email API (e.g., SendGrid or SMTP) to send the formatted resume to the recruiter.
  * Recruiter: Receives the resume via email, already structured and ready for review, reducing manual workload and improving efficiency.

------

# Glossary of Terms
| Term  | Definition | 
|------|-----------|
| Artificial Intelligence (AI)| Technology that enables machines to analyze and process information, in this case, to validate resume data and identify missing details.  
| Machine Learning (ML) Kit| A Google toolset used to enhance mobile apps with AI capabilities, such as text recognition and image processing.  
| React Native| A JavaScript framework for developing cross-platform mobile applications.  
| Flutter| A UI toolkit developed by Google for building natively compiled mobile applications.  
| Resume Parsing| The process of extracting and structuring information from resumes using software.  
| OCR (Optical Character Recognition)| Technology that converts printed or handwritten text into digital text. Used in the application for scanning physical resumes.  
| SMTP (Simple Mail Transfer Protocol)| A communication protocol used to send emails, allowing the application to deliver structured resumes to recruiters. 
|User Experience (UX)|The overall experience a user has when interacting with the application, focusing on ease of use and efficiency.  


