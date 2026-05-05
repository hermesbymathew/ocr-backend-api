# OCR Backend Server Plan

## Objective
Create a backend service that reads local image files, performs targeted OCR on specific cropped regions, saves the results to a local JSON database, and serves that data via a REST API to client applications.

## Recommended Tech Stack
- Language: Python 3
- API Framework: FastAPI (with Uvicorn for the server)
- Image Processing: Pillow (PIL)
- OCR Engine: Tesseract (via pytesseract wrapper)
- Storage: Local JSON file (e.g., records.json)

## Architecture Overview
1. Image Loader: Reads the target image from a specified local directory.
2. Cropping Module: Uses predefined bounding boxes (x, y, width, height) to crop out specific zones of interest from the image.
3. OCR Module: Feeds the cropped zones into Tesseract to extract text data.
4. Storage Manager: Parses the extracted text, opens `records.json`, updates or appends the new data, and saves the file.
5. API Server: Exposes a web endpoint (e.g., GET /api/records) that reads and returns the contents of `records.json`.

## Implementation Steps

### Phase 1: Environment Setup
1. Create a Python virtual environment.
2. Install Python dependencies: `pip install fastapi uvicorn pillow pytesseract`.
3. Install system dependencies: Install Tesseract-OCR on the host machine.

### Phase 2: OCR and Processing Logic
1. Define a configuration dictionary mapping field names to crop coordinates.
2. Write a function to load the image and generate the crops.
3. Write a function to run pytesseract on each crop and clean up the extracted text (strip whitespace, etc.).

### Phase 3: JSON Data Management
1. Write a helper to read the current state of `records.json`.
2. Write a helper to merge the new OCR dictionary into the JSON data (e.g., keyed by timestamp or filename).
3. Write the updated data back to disk atomically.

### Phase 4: API Development
1. Initialize a FastAPI application instance.
2. Define a `GET /records` route that returns the parsed JSON file.
3. (Optional) Define a `POST /process` route that accepts a local filepath, triggers the OCR pipeline, and returns the new record.

### Phase 5: Testing & Tuning
1. Provide a sample image and verify that the crop coordinates perfectly align with the target text.
2. Run the OCR and check for accuracy; tweak Tesseract Page Segmentation Modes (PSM) if needed.
3. Start the API server and test the endpoint with curl.
