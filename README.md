# Ronaldo vs Messi Poll

A Flask-based polling prototype that presents a **Ronaldo vs Messi** question and contains a browser-side verification flow.

## ⚠️ Privacy and Security Notice

The supplied source code collects and stores highly sensitive information:

- A camera-derived face image
- Precise browser geolocation (latitude and longitude)
- Browser user-agent information
- A timestamp
- The user's selected vote

It writes these records to local files and an Excel workbook.

**Do not deploy or use this application to collect biometric images or precise location data without clear, informed user consent, an appropriate legal basis, secure storage, and proper privacy/security controls.**

The current implementation also uses a simulated progress bar and redirects the browser to a randomly selected external website after submission. The verification UI should not imply that a genuine identity verification process is occurring when it is not.

## Project Overview

The application uses:

- **Python**
- **Flask**
- **openpyxl**
- HTML/CSS/JavaScript embedded in Flask templates
- Local filesystem storage
- An Excel workbook for logging submissions

## Application Flow

### 1. Poll Page

`GET /`

Displays the Ronaldo vs Messi poll and provides the voting interface.

### 2. Verification Page

`GET /verify/...`

The supplied code attempts to:

1. Request camera access through `navigator.mediaDevices.getUserMedia()`.
2. Request browser geolocation through `navigator.geolocation.getCurrentPosition()`.
3. Display a simulated progress indicator.
4. Capture an image from the camera stream.
5. Send the captured data, location, vote, user-agent, and timestamp to `/save`.

### 3. Save Endpoint

`POST /save`

The supplied implementation:

- Reads JSON from the request.
- Extracts vote, latitude, longitude, face image, video data, timestamp, and user agent.
- Decodes the supplied base64 image data.
- Writes image files into `endproduct/`.
- Appends the collected metadata to `endproduct/data.xlsx`.

## Data Storage

The application creates:

```text
endproduct/
├── data.xlsx
├── *_face.png
└── *_video.png

The workbook is initialized with these columns:

Vote
Latitude
Longitude
Face Image
Video File
Timestamp
User Agent
Important Implementation Detail

Despite the video_file naming, the supplied code stores another PNG image rather than an actual video recording.

Security / Privacy Concerns

Before using this code beyond a controlled local experiment, address at least the following:

Obtain explicit, informed consent before camera or location collection.
Clearly explain what is collected, why it is collected, how long it is retained, and who can access it.
Avoid collecting biometric data unless it is genuinely necessary.
Do not rely on obscuring or blocking a directory as the security boundary for sensitive data.
Store sensitive data outside publicly accessible application paths.
Add authentication and authorization for administrative access.
Validate and constrain uploaded data before decoding or storing it.
Protect against oversized or malformed requests.
Use secure production configuration instead of Flask debug mode.
Use HTTPS when requesting camera/geolocation permissions.
Establish a retention and deletion policy.
Protect backups containing the collected data.
Avoid unexpected redirects after sensitive data collection.
Local Development

The supplied source indicates that the application is intended to run on:

http://0.0.0.0:5000

The supplied code imports:

Flask
openpyxl

Install the required Python packages in an isolated virtual environment before running the application.

Example:

python -m venv .venv

Activate the environment using the command appropriate for your operating system, then install the dependencies.

The supplied application starts with:

app.run(host="0.0.0.0", port=5000, debug=True)

Do not use debug=True for production deployment.

Repository Structure

Based on the supplied source:

project/
├── application Python file
└── endproduct/
    ├── data.xlsx
    └── captured image files

The exact filenames and additional project files were not provided, so this README does not invent a more detailed structure.

Limitations of the Supplied Implementation

The provided source contains several implementation details that should be reviewed before treating the project as production-ready:

The /verify/ route is shown with a function signature that does not visibly match a route parameter.
The supplied snippet appears to contain formatting/escaping corruption around Python identifiers such as __name__.
The verification progress is simulated rather than evidence of an actual verification process.
The variable called video_data contains the same captured image data rather than a recorded video.
Excel is used as the data store, which is not appropriate for concurrent production workloads.
Sensitive biometric/location data is stored locally.
The application runs Flask's debug server according to the supplied source.
The directory-blocking route is not a substitute for filesystem or application-level authorization.

These points are documented from the supplied source rather than corrected silently.

Recommended Direction

For a legitimate production application, separate the concerns:

Frontend
  └── Poll / consent UI

Backend
  ├── Poll submission
  ├── Authentication
  ├── Authorization
  └── Validated API

Database
  └── Minimal required poll data

Optional media storage
  └── Only with explicit consent and appropriate controls

If camera or location functionality is retained, make the consent and purpose explicit and collect only what is necessary.

License

No license information was provided with the supplied source.
