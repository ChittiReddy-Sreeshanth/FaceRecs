# Face Authentication & Crowd Analysis System

A web-based face authentication platform built with **React, Node.js, MongoDB, Flask, and computer-vision models**. The application supports account-based access, individual face enrollment, one-to-one and group face matching, authentication history, and crowd detection from uploaded images and videos.

> **Project status:** This README documents the implementation found in the repository. The project currently contains machine-specific Windows paths and hard-coded configuration values that must be corrected before it can be deployed or safely shared as a production application. See [Known limitations and security notes](#known-limitations-and-security-notes).

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [System architecture](#system-architecture)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Installation and setup](#installation-and-setup)
  - [1. Clone the repository](#1-clone-the-repository)
  - [2. Configure MongoDB](#2-configure-mongodb)
  - [3. Start the React frontend](#3-start-the-react-frontend)
  - [4. Start the Node.js API](#4-start-the-nodejs-api)
  - [5. Start the face-embedding service](#5-start-the-face-embedding-service)
  - [6. Start the crowd-detection service](#6-start-the-crowd-detection-service)
- [Application workflows](#application-workflows)
- [API overview](#api-overview)
- [Machine-learning approach](#machine-learning-approach)
- [Configuration](#configuration)

---

## Overview

The system combines a MERN-style web application with two Python services:

1. **Face authentication service** – detects faces in camera frames and generates feature embeddings.
2. **Crowd detection service** – runs a YOLO-based detector on uploaded images and videos.

The React application provides the user interface. The Express API manages accounts, protected operations, stored face embeddings, and verification records. MongoDB stores application data.

The face-matching implementation includes two embedding paths:

- **FaceNet / PTM path** – uses the `keras-facenet` FaceNet embedder.
- **Custom CNN path** – loads the repository's `face_model_74.h5` model to generate embeddings.

The backend compares a submitted embedding with the embeddings registered by the authenticated user and selects the closest match using Euclidean distance.

## Features

### Account and profile management
- User registration and login.
- Password hashing with `bcryptjs`.
- JWT-based authentication for protected routes.
- User profile retrieval and name update.
- Face labels associated with the logged-in account.

### Individual face enrollment
- Capture a frame from the browser camera.
- Detect a face and generate an embedding through the Python service.
- Register a person's name and roll number.
- Store FaceNet and CNN embeddings separately.
- Update an existing label's embedding when the same roll number is registered again.

### Individual face authentication
- Generate a face embedding from a camera frame.
- Compare it with the current user's registered embeddings.
- Return the closest match, roll number, distance, and an application-calculated confidence value.
- Supports both FaceNet and custom-CNN embedding paths.

### Group authentication
- Detect multiple faces in a frame using MTCNN.
- Generate an embedding for each detected face.
- Compare each embedding against the current user's registered FaceNet embeddings.
- Return a match result for each detected face.

### Authentication history
- Store verification events for a user.
- View recorded verification information in the application.

### Crowd analysis
- Upload an image for YOLO-based detection.
- Upload a video for frame-by-frame detection.
- Draw bounding boxes and confidence values on detections.
- Return detection totals and video processing statistics.
- Stream processing log events to the frontend using Server-Sent Events (SSE).

---

## System architecture

```text
                         ┌─────────────────────────┐
                         │      React Frontend     │
                         │       localhost:3000    │
                         └────────────┬────────────┘
                                      │
                    ┌─────────────────┼──────────────────┐
                    │                 │                  │
                    ▼                 ▼                  ▼
          ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
          │ Node.js / Express│ │ Flask Face      │ │ Flask YOLO      │
          │ API :5000       │ │ Embedding :5001 │ │ Crowd API :5002 │
          └────────┬────────┘ └─────────────────┘ └────────┬────────┘
                   │                                       │
                   ▼                                       ▼
          ┌─────────────────┐                    ┌─────────────────┐
          │    MongoDB      │                    │ YOLO model and  │
          │   faceauth DB   │                    │ media processing│
          └─────────────────┘                    └─────────────────┘
```

### Service responsibilities

| Component | Port | Responsibility |
|---|---:|---|
| React frontend | `3000` | User interface, camera capture, navigation, uploads |
| Node.js / Express | `5000` | Accounts, JWT-protected APIs, face records, verification data |
| Flask face service | `5001` | Face detection and embedding generation |
| Flask crowd service | `5002` | Image/video crowd detection and processed media |

MongoDB is configured in `backend/db.js` with the local connection string `mongodb://localhost:27017/faceauth`.

---

## Technology stack

| Area | Technologies |
|---|---|
| Frontend | React 18, React Router, Axios, React Webcam, CSS |
| Backend | Node.js, Express 4, Mongoose, MongoDB |
| Authentication | JSON Web Token (JWT), bcryptjs |
| Face processing | Python, Flask, OpenCV, NumPy, Pillow |
| Face embedding | FaceNet (`keras-facenet`), TensorFlow/Keras, custom CNN |
| Face detection | OpenCV Haar Cascade, MTCNN |
| Crowd detection | PyTorch, Torchvision, YOLO implementation included in the repository |
| Media processing | OpenCV |
| Live processing updates | Server-Sent Events (SSE) |

---

## Repository structure

```text
Face-Authentication/
│
├── public/                         # React public assets
│
├── src/
│   ├── components/
│   │   ├── Signup.js               # User registration
│   │   ├── Login.js                # User login
│   │   ├── Dashboard.js             # Main dashboard
│   │   ├── ProtectedRoute.js        # Route access control
│   │   ├── IndividualReg.js         # FaceNet face enrollment
│   │   ├── IndividualRegCNN.js      # CNN face enrollment
│   │   ├── AuthenticationCard.js   # FaceNet authentication
│   │   ├── AuthenticationCardCNN.js# CNN authentication
│   │   ├── Groupauthentication.js  # Group face authentication
│   │   ├── CrowdUpload.js           # Crowd media upload
│   │   ├── crowdimage.js            # Crowd image results
│   │   ├── History.js               # Verification history
│   │   └── UserProfile.js           # User profile
│   ├── App.js
│   └── index.js
│
├── backend/
│   ├── index.js                    # Express application entry point
│   ├── db.js                       # MongoDB connection
│   ├── face_auth.py                # Face embedding Flask service
│   ├── face_model_74.h5            # Custom CNN model
│   ├── face_model_embeddings.h5    # Additional model artifact
│   ├── middleware/
│   │   └── fetchuser.js             # JWT verification middleware
│   ├── models/
│   │   ├── UserSchema.js
│   │   ├── FaceSchema.js
│   │   ├── FaceSchemaCNN.js
│   │   └── VerificationData.js
│   ├── routes/
│   │   ├── auth.js                  # Account and profile endpoints
│   │   └── faceAuth.js              # Face registration/matching endpoints
│   └── yolo/
│       ├── app.py                   # Crowd detection Flask service
│       ├── requirements.txt
│       ├── yolo-crowd.pt            # Crowd detection weights
│       ├── models/                  # YOLO model definitions
│       └── utils/                   # YOLO utilities
│
├── package.json
└── README.md
```

The repository also contains sample media, generated outputs, and YOLO support files that are not all shown in this abbreviated tree.

---

## Prerequisites

Install the following before running the project:

- **Node.js** and npm.
- **MongoDB Community Server**, running locally or an accessible MongoDB instance.
- **Python 3** with pip.
- A compatible Python environment for the TensorFlow, PyTorch, OpenCV, and FaceNet dependencies.
- A webcam for live face enrollment and authentication.
- Sufficient disk space for the model weights and Python packages.

> Python machine-learning packages can have strict version and platform requirements. Use a dedicated virtual environment and install compatible versions rather than mixing them with system Python packages.

---

## Installation and setup

The commands below assume that the repository is cloned and that each service is run in a separate terminal.

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Face-Authentication
```

Use the actual repository URL and folder name when cloning.

### 2. Configure MongoDB

Start MongoDB locally. The current code connects to:

```text
mongodb://localhost:27017/faceauth
```

The database is created by MongoDB when the application first writes data. If you use a remote MongoDB instance, update the connection configuration in `backend/db.js`.

### 3. Start the React frontend

From the project root:

```bash
npm install
npm start
```

The React development server should be available at:

```text
http://localhost:3000
```

### 4. Start the Node.js API

Open another terminal:

```bash
cd backend
node index.js
```

The Express API listens on:

```text
http://localhost:5000
```

The current CORS configuration allows the frontend origin `http://localhost:3000`.

### 5. Start the face-embedding service

Create and activate a Python virtual environment from the project root:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Then install the Python packages required by `backend/face_auth.py`. The repository does **not** include a dedicated requirements file for this service, so install and pin compatible versions for at least the imports used by the script:

```bash
pip install flask flask-cors keras-facenet numpy pillow opencv-python facenet-pytorch tensorflow
```

Start the service:

```bash
cd backend
python face_auth.py
```

The service listens on:

```text
http://localhost:5001
```

**Important:** `backend/face_auth.py` currently loads `face_model_74.h5` using an absolute Windows path. Change that line to a path relative to the script before running it on another machine. For example:

```python
from pathlib import Path

MODEL_PATH = Path(__file__).resolve().parent / "face_model_74.h5"
custom_model = load_model(MODEL_PATH)
```

### 6. Start the crowd-detection service

Install the dependencies listed in the YOLO folder:

```bash
cd backend/yolo
pip install -r requirements.txt
```

Start the service:

```bash
python app.py
```

The service listens on:

```text
http://localhost:5002
```

**Important:** `backend/yolo/app.py` contains absolute Windows paths for the model weights, upload directory, and output directory. Update these paths for your local environment before starting the service. The model weights file `yolo-crowd.pt` must be present at the configured model path.

---

## Application workflows

### 1. Create an account and sign in

1. Open the React application.
2. Register with a name, email, and password.
3. Sign in with the registered credentials.
4. Access the protected dashboard.

### 2. Register a face

1. Open the individual registration page.
2. Allow camera access in the browser.
3. Capture a frame containing the person to enroll.
4. Enter the person's name and roll number.
5. Select the FaceNet or CNN registration workflow.
6. Submit the generated embedding for storage.

### 3. Authenticate an individual

1. Open the corresponding authentication page.
2. Capture a face using the camera.
3. Generate the embedding using the selected model path.
4. The Node.js API compares it with the signed-in user's stored embeddings.
5. Review the match result and returned identity details.

### 4. Authenticate a group

1. Open the group authentication page.
2. Capture or submit a frame containing multiple people.
3. The Python service detects faces and generates embeddings.
4. The backend compares each embedding with the signed-in user's FaceNet records.
5. Review the individual match results.

### 5. Analyze a crowd

1. Open the crowd analysis page.
2. Upload a supported image or video.
3. The YOLO service processes the media and draws detection boxes.
4. Review the returned detection information and processed output.

### 6. Review history and profile

Use the profile page to view account information and registered face labels. Use the history page to review verification records saved by the application.

---

## API overview

The following routes are mounted by the Express server.

### Account routes

Base URL: `http://localhost:5000/api/auth`

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/createuser` | Create an account |
| `POST` | `/login` | Authenticate an account and return a JWT |
| `POST` | `/getuser` | Get the signed-in user's details |
| `GET` | `/profile` | Get profile and registered face labels |
| `PUT` | `/profile/update-name` | Update the signed-in user's name |

### Face routes

Base URL: `http://localhost:5000/api/face`

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/register-face` | Register/update a FaceNet embedding |
| `POST` | `/register-face-cnn` | Register/update a CNN embedding |
| `POST` | `/authenticate` | Match a FaceNet embedding |
| `POST` | `/authenticate-cnn` | Match a CNN embedding |
| `POST` | `/groupauthenticate` | Match multiple FaceNet embeddings |
| `DELETE` | `/delete-labels/:label` | Delete a registered label |
| `POST` | `/store-verification` | Store a verification event |

Face routes use the `auth-token` request header for JWT authentication. The exact request bodies and additional routes can be inspected in `backend/routes/faceAuth.js`.

### Face-embedding service

Base URL: `http://localhost:5001`

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/generate-embedding` | Generate a FaceNet embedding |
| `POST` | `/generate-embedding-cnn` | Generate a custom-CNN embedding |
| `POST` | `/generate-embedding-group` | Detect multiple faces and generate embeddings |

The embedding endpoints accept a JSON frame payload containing a base64-encoded image.

### Crowd-detection service

Base URL: `http://localhost:5002`

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/detect` | Process an uploaded image |
| `GET` | `/get-output-image` | Retrieve the processed image |
| `POST` | `/video-detect` | Process an uploaded video |
| `GET` | `/get-output-video/<filename>` | Retrieve a processed video |
| `GET` | `/logs` | Receive processing log events over SSE |

---

## Machine-learning approach

### Face detection and embedding generation

The face service uses OpenCV's Haar Cascade to detect a face in the individual FaceNet and CNN workflows. The implementation rejects frames with no detected face in the FaceNet path and reports when multiple faces are found. The CNN endpoint uses the first detected face.

For group processing, the service uses MTCNN to detect multiple face regions. Each detected face is resized and passed to the FaceNet embedder.

### FaceNet matching

The FaceNet service produces an embedding vector for a detected face. The Node.js API compares the submitted vector against stored vectors belonging to the authenticated user using Euclidean distance:

\[
d(a,b) = \sqrt{\sum_{i=1}^{n}(a_i-b_i)^2}
\]

The current matching threshold in the route implementation is **0.75**. A candidate with the smallest distance is selected, and a match is returned when that distance is within the threshold.

### Custom CNN matching

The CNN workflow loads `face_model_74.h5`, resizes the detected face to `96 × 96`, normalizes pixel values, and uses the model output as the embedding. The backend stores and compares these embeddings separately from FaceNet embeddings.

### Crowd detection

The crowd service loads the included YOLO weights and processes images or video frames. It applies non-maximum suppression, draws bounding boxes, and reports detection counts. Video processing also reports the number of processed frames, total detections, and average detections per frame.

> The threshold and confidence value are implementation details, not proof of biometric accuracy. Evaluate the models on representative data before relying on them in a real access-control environment.

---

## Configuration

The current source code contains several settings directly in Python and JavaScript files. Review these before running the project outside the original development machine.

| Setting | Current location | Current behavior |
|---|---|---|
| MongoDB URI | `backend/db.js` | Local `faceauth` database |
| Express port | `backend/index.js` | `5000` |
| Frontend CORS origin | `backend/index.js` | `http://localhost:3000` |
| Face service port | `backend/face_auth.py` | `5001` |
| Crowd service port | `backend/yolo/app.py` | `5002` |
| JWT secret | `backend/routes/auth.js` and `backend/middleware/fetchuser.js` | Hard-coded value |
| CNN model path | `backend/face_auth.py` | Absolute Windows path |
| YOLO model/media paths | `backend/yolo/app.py` | Absolute Windows paths |

For a maintainable deployment, move secrets, database URLs, ports, and file paths into environment variables, and load them through a configuration layer. Use the same JWT secret in token creation and token verification.

---

## License

No license file was present in the inspected repository. Add a `LICENSE` file before distributing or accepting external contributions. Until then, do not assume that the project is licensed for reuse.
