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

This MVP will validate the system’s core functionality and gather user feedback before expanding its capabilities in future iterations.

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

This structure ensures that the MVP remains lightweight, cost-effective, and efficient, while also allowing for future scalability with more robust services if needed. 🚀

-------

# Domain Modeling: Entities & Relationships 📈

------

# Component Description 🧩


The architecture of the system is modular, ensuring scalability and maintainability. The solution is divided into three main subsystems:
1️) Mobile Application Subsystem (User-Facing)
2️) Processing & AI Subsystem (Backend Services)
3️) Email Delivery Subsystem (Resume Transmission)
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