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
## TC-001: Image Storage
- **Story**: As a candidate, I want to scan my paper resume to digitize and send it easily.
- **Steps**: Access camera function → Frame document → Capture
- **Data**: N/A
- **Expected Result**: Image captured and temporarily stored

## TC-002: Text Extraction
- **Story**: As a candidate, I want to scan my paper resume to digitize and send it easily.
- **Steps**: Take photo → Wait for processing
- **Data**: Image with legible text
- **Expected Result**: Text correctly extracted from the image

## TC-003: PDF Upload
- **Story**: As a candidate, I want to upload my resume in PDF or image format so the application can process it.
- **Steps**: Select "Upload PDF" → Choose file → Confirm
- **Data**: test_file.pdf (valid document)
- **Expected Result**: PDF successfully uploaded to the application

## TC-004: Text Detection in PDF
- **Story**: As a candidate, I want to upload my resume in PDF or image format so the application can process it.
- **Steps**: Upload PDF → Wait for processing
- **Data**: PDF with selectable text
- **Expected Result**: Text correctly extracted from the PDF

## TC-005: Multiple Photos taken
- **Story**: As a candidate, I want to scan my paper resume to digitize and send it easily.
- **Steps**: Capture photo → Wait for processing → Capture Photo
- **Data**: N/A
- **Expected Result**: Previous image discarded.
- **Result**: Both images were saved, along with their respective extracted texts.

## TC-006: PDF Generation
- **Story**: As a candidate, I want to download my resume as a PDF after the application has processed it.
- **Steps**: Take picture → Wait for processing → Download PDF
- **Data**: PDF with selectable text
- **Expected Result**: Generated PDF File downloaded correctly.

## TC-007: PDF Generation from Image
- **Story**: As a user, I want to generate a PDF from a photo
- **Steps**: Take photo → Process text → Generate PDF
- **Data**: Image with legible text
- **Expected Result**: PDF generated with the text extracted from the image

## TC-008: Multiple Photos in One PDF
- **Story**: As a user, I want to include several photos in a single PDF
- **Steps**: Take photo 1 → Take photo 2 → Take photo 3 → Generate PDF
- **Data**: Multiple images with text
- **Expected Result**: Text overlaps / Replaces last text
- **Result**: PDF Generated with both images separated by section.