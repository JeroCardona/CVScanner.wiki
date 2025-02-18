# Scope 🔭

The MVP (Minimum Viable Product) will focus on digitizing and standardizing resume information to optimize the review process for recruiters. The system will allow candidates to scan their physical resumes or upload them in digital formats, use artificial intelligence to verify data integrity and correct inconsistencies, and automatically send the organized version to the recruiter’s email.
Differences between the MVP and the complete **solution**:

### Included in the MVP:

- Resume scanning using OCR.
- Resume upload in digital formats (.pdf, .docx).
- AI-based data analysis to identify and request missing information.
- Generation of a standardized template with validated information.
- Automatic email delivery of the final resume to the recruiter.

🔹**Not included in the MVP (but considered for future versions):**

- Centralized database for storing resumes.
- User profiles with submission history.
- Integration with job platforms for direct applications.
- Employer dashboard with advanced candidate filters.

### This MVP will validate the system’s core functionality and gather user feedback before expanding its capabilities in future iterations.

-------

# System Dimensions & Non-Functional Requirements 📱

The MVP will be designed to efficiently process and standardize resumes while maintaining low operational costs. Since this is a school project, we will prioritize free or low-cost services and ensure that the architecture allows for future scalability with paid solutions if needed.

### System Dimensions 

📌 Expected Response Times:
- OCR processing (Google ML Kit): ~2-4 seconds per page.
- AI validation & standardization: ~3-5 seconds per resume.
- Email delivery confirmation: ~1-3 seconds (dependent on email provider).
- Total expected processing time: ~6-12 seconds per resume.

📌 User Load & Requests Per Second (RPS):
- Initial MVP users: ~100-500 users (students, small recruiters).
- Projected scalability: Up to 10,000 users for larger implementations.
- Requests per second (RPS) during peak usage: 1-5 RPS.

📌 Storage & Data Handling:
- Resumes will not be stored in a centralized database in the MVP.
- Temporary processing storage will be used, but all data is deleted post-processing.
- Email-based transmission ensures no long-term data retention.

### Non-Functional Requirements 

🔒 Security:
- End-to-end encryption for resume transmission via email.
- No storage of sensitive user data to minimize privacy risks.
- Limited access to APIs and services using API keys and authentication.

🛠 Maintainability & Scalability:
- Modular architecture with clear separation of concerns (OCR, AI validation, email delivery).
- Free-tier APIs and services used for MVP, with the ability to switch to premium options in the future.

⚡ Performance:
- Lightweight front-end to ensure smooth performance on mid-range smartphones.
- Optimization of AI processes to reduce processing time and improve battery efficiency.

🌍 Accessibility & Usability:
- Simple UI/UX design ensuring easy navigation for non-tech-savvy users.
- Multi-language support (English & Spanish) for broader accessibility.
- Support for screen readers & high-contrast mode for visually impaired users.

📡 Technology Stack Considerations:
- Front-end: Flutter / React Native (to ensure cross-platform compatibility).
- OCR: Google ML Kit (free, efficient, mobile-optimized).
- AI Processing: Lightweight NLP models for resume validation (potential integration with TensorFlow Lite).
- Email Transmission: SMTP-based services (e.g., Gmail API, SendGrid Free Tier).

### This structure ensures that the MVP remains lightweight, cost-effective, and efficient, while also allowing for future scalability with more robust services if needed. 🚀

-------

# Domain Modeling: Entities & Relationships 📈

![Domain Model](https://github.com/user-attachments/assets/07bf4d94-be7c-4d61-b874-af6e937aed3d)

## User: 
Represents an individual interacting with the application. A user can upload or scan their resume for processing.

> Attributes:

* id (int): Unique identifier for the user.

* name (String): User's full name.

* email (String): Contact email.

* cv (Array[Resume]): List of resumes associated with the user.

> Methods:

* importCv(): Allows the user to upload an existing resume.

* takePhotoCv(): Enables the user to take a picture of a physical resume.

* Getters and Setters for attribute management.

## Resume:
Represents a CV uploaded or scanned by the user, which will be validated and formatted.

> Attributes:

* id (int): Unique identifier for the resume.

* user (User): Reference to the owner of the resume.

* content (String): Extracted text from the resume.

* format (Array): Defines the original format of the document.

* status (boolean): Indicates if the resume has been validated.

* validationAi (ValidationAI): Instance responsible for validation.

> Methods:

* Getters and Setters.

## ValidationAI:
Represents the AI module responsible for analyzing and validating resume content.

> Attributes:

* id (int): Unique identifier for the validation instance.

* user (User): The user whose resume is being validated.

* format (Array): Formats checked for validation.

* resume (Resume): The resume under validation.

> Methods:

* Getters and Setters.

## FinalResume:
Stores the processed and formatted version of a validated resume, ready for submission.

> Attributes:

* id (int): Unique identifier for the final resume.

* user (User): The owner of the resume.

* content (String): The formatted content.

* format (Array): The final format applied.

> Methods:

* changeFormat(): Allows reformatting of the resume.

* sendResume(): Sends the final resume to the recruiter’s email.

* Getters and Setters.

## Relationships Between Entities:

* A User can have multiple Resumes.

* Each Resume belongs to one User.

* A Resume is processed by ValidationAI.

* A FinalResume is created from a validated Resume.

* The FinalResume is formatted and sent via email.


### This structure defines the core interactions within the system, ensuring a streamlined process for resume scanning, validation, formatting, and submission.

------

# Component Description 🧩


The architecture of the system is modular, ensuring scalability and maintainability. The solution is divided into three main subsystems:
- 1️) Mobile Application Subsystem (User-Facing)
- 2️) Processing & AI Subsystem (Backend Services)
- 3️) Email Delivery Subsystem (Resume Transmission)

Each subsystem contains several components responsible for specific functionalities.

### 1️) Mobile Application Subsystem (Flutter/React Native)
This is the front-end layer where candidates interact with the system.

🔹 📱 UI/UX Component
- Provides an intuitive interface for scanning, uploading, and verifying resumes.
- Implements accessibility features (high-contrast mode, screen readers).

🔹 📄 OCR Component (Google ML Kit)
- Converts scanned resumes (physical documents) into editable text.
- Extracts structured data such as name, contact details, and work experience.

🔹 📤 Resume Upload Component
- Allows users to upload digital resumes (.pdf, .docx).
- Converts documents into a format compatible with AI validation.

🔹 🔗 API Communication Component
- Manages communication between the app and backend services.
- Ensures secure transmission of data via encrypted API requests.

### 2️) Processing & AI Subsystem (Cloud-Based)
This backend layer processes resumes, validates their content, and generates structured outputs.

🔹 🧠 AI Validation Component
- Analyzes resume content for missing or inconsistent data.
- Suggests corrections or requests additional input from the user.
- Uses lightweight NLP (Natural Language Processing) models.

🔹 📑 Resume Standardization Component
- Formats validated resume data into a standardized template.
- Ensures consistency in structure and readability for recruiters.

🔹 📎 Temporary Storage Component
- Stores resumes only during processing (data is deleted post-transmission).
- Uses serverless storage to minimize costs.

### 3️) Email Delivery Subsystem (Automated Resume Submission)
Once processing is complete, this subsystem sends the structured resume to the recruiter's email.

🔹 📧 Email Formatting Component
- Converts the final resume into a well-structured email attachment.
- Adds metadata such as timestamps and unique resume IDs.

🔹 📨 Email Transmission Component
- Uses SMTP-based services (Gmail API, SendGrid Free Tier).
- Implements retry logic to handle failed email deliveries.

------

# System Component Diagram

![System Component Diagram](https://github.com/user-attachments/assets/d42b3dad-d2c1-4de6-b0bf-fbe108e2eef6)

### System Architecture Justification

The proposed architecture is designed to ensure modularity, scalability, and efficiency in handling resume processing and validation. The system is structured into three main subsystems, each with well-defined responsibilities and communication pathways.

1. Mobile Application Subsystem

- This subsystem serves as the user interface, providing an intuitive and accessible platform for candidates to submit their resumes.
- The UI/UX Component ensures a seamless user experience with accessibility features.
- The OCR Component extracts text from scanned resumes, enabling digital processing.
- The Resume Upload Component handles document uploads in various formats (.pdf, .docx) for further validation.
- The API Communication Component securely transmits resume data to the backend via RESTful API requests.
- This separation allows independent updates to the mobile app without affecting backend operations.

2. Processing & AI Subsystem

- This cloud-based subsystem is responsible for resume validation, standardization, and temporary data storage.
- The AI Validation Component performs data integrity checks, identifying inconsistencies and missing details using NLP techniques.
- The Resume Standardization Component ensures all resumes follow a uniform structure, improving recruiter readability.
- The Temporary Storage Component minimizes storage costs by only retaining resumes during processing.
- This subsystem optimizes resource usage by leveraging cloud-based computation and transient storage.

3. Email Delivery Subsystem

- Once resumes are processed, this subsystem ensures structured email delivery to recruiters.
- The Email Formatting Component structures resumes into professional email attachments with metadata.
- The Email Transmission Component ensures reliable email delivery via SMTP/Gmail API, with retry logic for failed attempts.
- This separation ensures email functionality remains independent from core processing, facilitating future integration with other communication channels.

### Architectural Benefits

- ✅ Scalability: The cloud-based AI processing allows dynamic resource allocation based on workload.
- ✅ Modularity: Each subsystem operates independently, enabling easier maintenance and updates.
- ✅ Security: API communication enforces encrypted data transmission, ensuring confidentiality.
- ✅ Efficiency: Temporary data storage minimizes resource consumption, optimizing cost and performance.

### By adopting this structured approach, the system ensures a seamless, secure, and scalable resume processing solution.
