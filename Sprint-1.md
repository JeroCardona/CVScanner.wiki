This sprint's purpose was to implement a basic interface for development visualization, as well as making use of google's text recognition with pictures taken from any device hosting the app or PDF Files uploaded directly to it. 
# Evidence
### February 12
Responsibility division, project setup, library and dependency instalation. \
\
<img src="https://github.com/user-attachments/assets/d22cdafa-aa0a-41f1-9e62-a10733d6a5d7" alt="Call1" width="400">
### February 19
Basic interface development. \
\
<img src="https://github.com/user-attachments/assets/7361ac5c-ddc8-422a-a69f-e30b3b95f478" alt="Reunion1" width="400">
### February 26
Interface completion, camera and database integration. \
\
<img src="https://github.com/user-attachments/assets/b97f7124-c755-48ad-828c-55bb1d90cfa5" alt="Call2" width="400">
### March 5
Text recognition from uploaded PDFs and photos. Acquirable via PDF download. \
\
<img src="https://github.com/user-attachments/assets/eb9f5033-2bb1-42e2-a74d-8b06c7475b54" alt="Reunion2" width="400">

# Testing Cases
## TC-001: User Registration
- **Story**: As a new user, I want to register in the application
- **Steps**: Open app → Tap "Register" → Enter data → Confirm
- **Data**: Email: test@example.com, Password: Test123!
- **Expected Result**: User created and stored in DB, redirected to main screen

## TC-002: Login
- **Story**: As a registered user, I want to access the application
- **Steps**: Open app → Enter credentials → Login
- **Data**: Email: test@example.com, Password: Test123!
- **Expected Result**: Access granted, user data loaded

## TC-003: Image Capture
- **Story**: As a user, I want to take a photo of a document
- **Steps**: Access camera function → Frame document → Capture
- **Data**: N/A
- **Expected Result**: Image captured and temporarily stored

## TC-004: Text Detection in Image
- **Story**: As a user, I want to extract text from an image
- **Steps**: Take photo → Wait for processing
- **Data**: Image with legible text
- **Expected Result**: Text correctly extracted from the image

## TC-005: PDF Upload
- **Story**: As a user, I want to upload an existing PDF
- **Steps**: Select "Upload PDF" → Choose file → Confirm
- **Data**: test_file.pdf (valid document)
- **Expected Result**: PDF successfully uploaded to the application

## TC-006: Text Extraction from PDF
- **Story**: As a user, I want to extract text from a PDF
- **Steps**: Upload PDF → Wait for processing
- **Data**: PDF with selectable text
- **Expected Result**: Text correctly extracted from the PDF

## TC-007: PDF Generation from Image
- **Story**: As a user, I want to generate a PDF from a photo
- **Steps**: Take photo → Process text → Generate PDF
- **Data**: Image with legible text
- **Expected Result**: PDF generated with the text extracted from the image

## TC-008: Multiple Photos in One PDF
- **Story**: As a user, I want to include several photos in a single PDF
- **Steps**: Take photo 1 → Take photo 2 → Take photo 3 → Generate PDF
- **Data**: Multiple images with text
- **Expected Result**: PDF generated with separate sections for each image