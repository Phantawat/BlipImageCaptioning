# Image Captioning Web Application

This repository contains a Flask-based web application designed for automated image captioning. It leverages the Salesforce BLIP (Bootstrapping Language-Image Pre-training) model from Hugging Face to generate descriptive captions for user-provided images via a web interface.

## Key Features

- **Modern Web Interface:** A responsive frontend featuring intuitive drag-and-drop functionality for file uploads.
- **Advanced Model Integration:** Utilizes the robust `Salesforce/blip-image-captioning-large` model for high-quality caption generation.
- **Dynamic File Support:** Accommodates various standard image formats, including PNG, JPG, JPEG, GIF, BMP, and WEBP.
- **Real-time Processing:** Provides immediate visual feedback and loading indicators during the inference phase.
- **Robust Architecture:** Implements comprehensive error handling, input validation, and file size limitations (configured for up to 16MB).
- **Hardware Acceleration:** Automatically detects and utilizes GPU resources, if available, optimizing model inference speed.

## Installation and Execution

1. **Install Dependencies:**
   Ensure your Python environment is active, then install the required packages:
   ```bash
   pip install flask werkzeug Pillow torch transformers
   ```

2. **Run the Application:**
   Execute the main Flask application script:
   ```bash
   python app.py
   ```

3. **Access the Interface:**
   Navigate your web browser to the local development server:
   `http://localhost:5000`

## System Workflow

1. The user uploads an image via the web interface (either by clicking the upload area or utilizing drag-and-drop).
2. The backend service validates the file format and size constraints.
3. The image is processed through the integrated BLIP model to produce a descriptive caption.
4. The generated caption and the original image are returned and rendered on the frontend.

## Important Notes

- **Initial Setup:** Upon initial execution, the application will automatically download the BLIP model parameters (approximately 2GB). Sufficient disk space and a stable internet connection are essential for this initial download phase.
- **Performance:** For optimal inference times, running the application on hardware with GPU support (CUDA) is highly recommended. The system includes built-in logging and error handling to ensure a stable operational environment.