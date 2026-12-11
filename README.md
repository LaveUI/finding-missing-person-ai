# missing-person-ai/missing-person-ai/README.md

# Missing Person AI

This project is a Flask application designed to assist in the search for missing persons. It provides a web interface and an API for users to report and search for missing individuals.

## Features

- User-friendly web interface for reporting missing persons.
- API endpoints for integrating with other services.
- Search functionality to find missing persons based on various criteria.

## Project Structure

```
missing-person-ai
├── app
│   ├── __init__.py
│   ├── routes.py
│   ├── models
│   │   └── person.py
│   ├── api
│   │   └── v1.py
│   ├── services
│   │   └── search.py
│   ├── utils
│   │   └── helpers.py
│   ├── templates
│   │   └── index.html
│   └── static
│       ├── css
│       │   └── main.css
│       └── js
│           └── main.js
├── tests
│   ├── conftest.py
│   └── test_routes.py
├── migrations
│   └── README
├── instance
│   └── config.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .env
├── run.py
├── wsgi.py
└── README.md
```

## Installation

1. Clone the repository:
   ```
   git clone https://github.com/LaveUI/missing-person-ai.git
   cd missing-person-ai
   ```

2. Create a virtual environment:
   ```
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. Install the required packages:
   ```
   pip install -r requirements.txt
   ```

4. Set up the environment variables in the `.env` file.

5. Run the application:
   ```
   python run.py
   ```

## Usage

- Access the web interface at `http://localhost:5000`.
- Use the API endpoints for programmatic access to the application's features.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request for any improvements or bug fixes.

## License

This project is licensed under the MIT License. See the LICENSE file for details.

I’ll retrieve the full local README text so you can paste it directly into GitHub.

```md
# AI-Based Missing Person Detection System

A Flask web application that registers missing-person records and compares a live camera feed with stored facial images. The system uses DeepFace for face verification, MongoDB for records and detection events, and a background thread to keep video streaming responsive while recognition runs.

> **Responsible-use note:** Facial recognition can produce false matches and is not a substitute for human verification or official investigation. This project is for learning and controlled demonstrations. Obtain consent, comply with local law, and use human review before taking any action based on a detection.

## Why This Project

Finding a missing person often depends on manually comparing surveillance footage, photographs, and reports. This project automates the first-pass matching step:

1. A missing-person record is created with a name, age, contact, description, and reference photo.
2. The application verifies that the reference photo contains a detectable face.
3. A live camera feed is sampled approximately once per second.
4. DeepFace compares each frame with the registered reference images.
5. A match above a configurable threshold is shown as an alert and can be written to the MongoDB detection history.

The result is not a final identification. It is a candidate alert that should be reviewed by an authorized operator.

## Key Features

- Missing-person registration with image validation
- Live OpenCV camera stream
- Facial embedding and verification through DeepFace
- Cosine-distance based matching
- Configurable recognition model, detector, and threshold
- Real-time alert overlay on the video frame
- Detection cooldown to reduce duplicate database entries
- MongoDB collections for victims and detection events
- Dashboard for people and recent detections
- REST API for persons, detections, health, and face verification
- Docker support for the web and MongoDB services

## System Architecture

```mermaid
flowchart LR
    U[Web Browser] -->|Register person| F[Flask Application]
    U -->|View live feed| F
    F -->|Save metadata and photo| M[(MongoDB)]
    F -->|Face validation / verification| D[DeepFace]
    C[Camera] -->|Frames| O[OpenCV]
    O -->|Periodic frame| D
    D -->|Distance and match| W[Detection Worker]
    W -->|Alert and cooldown| F
    W -->|Detection event| M
```

### Recognition Pipeline

```text
Reference photo upload
        |
        v
Face detection validation
        |
        v
MongoDB person and local image storage
        |
        v
Camera frame capture
        |
        v
Frame copied to background worker
        |
        v
DeepFace verify(frame, registered_image)
        |
        v
Cosine distance < configured threshold?
  |                         |
  v                         v
Candidate match        No match / next image
  |
  v
Confidence score + 10-second per-person cooldown
  |
  v
Alert overlay, detection record, last-seen update
```

The main video loop remains independent of the slower recognition loop. A frame is copied to a shared variable every 30 camera frames, and a worker evaluates it once per second. This is a single-process design intended for a single demo camera; it is not a distributed surveillance platform.

## Technology Stack

| Area | Technology |
|---|---|
| Web framework | Flask |
| Facial recognition | DeepFace |
| Face detector | OpenCV backend |
| Embedding distance | Cosine similarity/distance |
| Video processing | OpenCV |
| Database | MongoDB with PyMongo |
| Frontend | Jinja2, HTML, CSS, JavaScript |
| Containerization | Docker and Docker Compose |

## Data Model

### `victims`

```json
{
  "_id": "MongoDB ObjectId",
  "name": "Person name",
  "age": "Person age",
  "contact": "Emergency/contact detail",
  "photo_path": "Timestamped uploaded filename",
  "description": "Additional description",
  "registered_date": "Datetime",
  "status": "missing",
  "last_seen_location": "Location or null",
  "last_seen_time": "Datetime or null"
}
```

### `detections`

```json
{
  "_id": "MongoDB ObjectId",
  "person_id": "Victim ObjectId as string",
  "camera_id": "Camera identifier",
  "location": "Configured camera location",
  "confidence": "Normalized confidence score",
  "timestamp": "Datetime"
}
```

MongoDB indexes are created for victim names and detection history by person and timestamp.

## Project Structure

```text
.
├── app/
│   ├── api/v1.py            # REST API endpoints
│   ├── models/person.py     # MongoDB person and detection operations
│   ├── services/search.py   # DeepFace detection and verification
│   ├── utils/helpers.py     # Upload and formatting helpers
│   ├── templates/           # Flask/Jinja views
│   └── routes.py            # Web routes and video streaming
├── tests/
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── run.py
└── wsgi.py
```

## Getting Started

### Prerequisites

- Python 3.9 or newer
- A webcam or network camera compatible with OpenCV
- MongoDB, or Docker with Docker Compose

### Local Setup

```bash
git clone https://github.com/LaveUI/finding-missing-person-ai.git
cd finding-missing-person-ai

python -m venv .venv
source .venv/bin/activate
# Windows: .venv\Scripts\activate

pip install --upgrade pip
pip install -r requirements.txt
```

Start MongoDB locally, then create a `.env` file:

```dotenv
SECRET_KEY=replace-with-a-random-secret
MONGO_URI=mongodb://localhost:27017/
DATABASE_NAME=missing_persons_db
DEEPFACE_MODEL=VGG-Face
DETECTOR_BACKEND=opencv
DISTANCE_METRIC=cosine
RECOGNITION_THRESHOLD=0.50
DETECTION_COOLDOWN=10
CAMERA_INDEX=0
MIRROR_CAMERA=true
MAX_CONTENT_LENGTH=16777216
```

Run the app:

```bash
python run.py
```

Open `http://localhost:5000`.

### Docker Setup

```bash
docker compose up --build
```

The Compose setup runs the Flask application on port `5000` and MongoDB on port `27017`.

## Configuration

| Variable | Default | Purpose |
|---|---:|---|
| `MONGO_URI` | `mongodb://localhost:27017/` | MongoDB connection URI |
| `DATABASE_NAME` | `missing_persons_db` | MongoDB database name |
| `DEEPFACE_MODEL` | `VGG-Face` | DeepFace embedding model |
| `DETECTOR_BACKEND` | `opencv` | Face detector backend |
| `DISTANCE_METRIC` | `cosine` | Distance metric used for verification |
| `RECOGNITION_THRESHOLD` | `0.50` | Maximum accepted cosine distance |
| `DETECTION_COOLDOWN` | `10` | Seconds before logging the same person again |
| `CAMERA_INDEX` | `0` | Camera device index |
| `MIRROR_CAMERA` | `true` | Mirror the displayed camera frame |
| `MAX_CONTENT_LENGTH` | `16777216` | Maximum uploaded photo size |

`RECOGNITION_THRESHOLD` affects the precision/recall tradeoff. A lower threshold is more restrictive and may miss matches, while a higher threshold can accept more false matches. The selected threshold must be validated against representative demographic and lighting conditions.

## REST API

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/v1/health` | Service health |
| `GET` | `/api/v1/persons` | List registered persons |
| `GET` | `/api/v1/persons/<person_id>` | Get one person |
| `GET` | `/api/v1/detections?limit=50` | Get recent detections |
| `GET` | `/api/v1/detections/person/<person_id>` | Get detections for a person |
| `POST` | `/api/v1/verify_face` | Check whether an uploaded image contains a face |

Example:

```bash
curl -X POST \
  -F "photo=@reference.jpg" \
  http://localhost:5000/api/v1/verify_face
```

## Testing

```bash
pytest -q
```

The current tests cover the home page, API route behavior, and 404 handling. Because MongoDB is an external dependency, tests should use a mocked database or dedicated test database before CI is considered production-ready.

## Design and Interview Talking Points

### 1. Why DeepFace?

DeepFace provides face detection and embedding verification with interchangeable models and backends. It reduces implementation complexity while keeping model choice configurable.

### 2. Why run recognition in a background thread?

Face verification is slower than frame capture. Keeping recognition out of the frame encoding loop prevents the webcam stream from blocking for every database and model operation.

### 3. How is a match represented?

The system uses cosine distance. DeepFace verification returns a distance for each reference image. A smaller distance means a closer match, and the implementation compares it with `RECOGNITION_THRESHOLD`.

### 4. What happens after a match?

The application calculates a normalized confidence value, suppresses repeated logs with a per-person cooldown, creates a detection event, updates the person's last-seen fields, and overlays an alert on the video.

### 5. How does this scale?

Current behavior compares each frame against every registered image, making recognition cost grow approximately linearly with the number of registered people. A production design would add an embedding index, batch inference, camera workers, a message queue, and horizontal workers.

### 6. How would you evaluate the system?

Use a held-out test set with multiple demographics, poses, ages, lighting conditions, cameras, and occlusions. Report false accept rate, false reject rate, threshold curves, precision, recall, and the primary failure modes. Do not report accuracy alone.

### 7. What are the most important risks?

- False matches and false misses
- Demographic bias
- Poor-quality reference images
- Lighting and angle variation
- Duplicate alerts
- Model and database latency
- Unauthorized monitoring
- Privacy and secure handling of biometric data
- Exposure of sensitive person and contact information

## Known Limitations

- Recognition scans every stored reference image rather than using a vector database or embedding index.
- Detection and alert rules run in one Python process.
- Camera location is currently hard-coded for the live demo.
- Matching only identifies persons in the uploaded reference set.
- The test suite does not currently validate the recognition algorithm or database behavior.
- No authentication or role-based authorization is implemented.
- The UI exposes sensitive information and should not be deployed publicly without access control.
- Detection history and confidence values are not accompanied by independent human verification.
- The Docker base image and recognition dependencies may require additional system libraries on different operating systems.

## Future Improvements

- Add face embeddings and an approximate-nearest-neighbor vector index
- Add worker queues and distributed camera ingestion
- Encrypt or isolate biometric references and apply retention policies
- Add authentication, RBAC, audit logs, and consent workflows
- Send verified alerts through email, SMS, or authorized case-management systems
- Calibrate thresholds per camera and model
- Add calibrated accuracy and bias evaluation
- Replace browser polling/stream behavior with a scalable media gateway
- Add batch and export operations for case history
- Add a database-backed test environment and CI pipeline

## Contributing

Contributions are welcome. Open an issue describing a bug or enhancement, then submit a pull request with focused changes and tests.
```
