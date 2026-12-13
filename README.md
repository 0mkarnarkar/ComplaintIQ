# ComplaintIQ 🧠

> AI-powered bank complaint classifier — categorizes complaints, assesses urgency, and routes to the right team.

## Architecture

```
┌──────────────┐     POST /classify     ┌──────────────────────┐
│   Web UI     │ ───────────────────►   │   Flask REST API     │
│  (HTML/JS)   │ ◄───────────────────   │                      │
└──────────────┘     JSON response      │  ┌────────────────┐  │
                                        │  │  TF-IDF +      │  │
                                        │  │  LogReg Model  │  │
                                        │  └────────────────┘  │
                                        └──────────────────────┘
```

## Features

- **5-Class Classification**: Card Issue, UPI Failure, Loan, Account Access, Fraud
- **4-Level Urgency**: Low, Medium, High, Critical
- **Auto-Routing**: Maps category → responsible bank team
- **Confidence Scores**: Per-prediction probability with animated visualization
- **REST API**: `POST /classify` with JSON request/response
- **Web Interface**: Glassmorphism dark-themed UI with animated results
- **Docker**: Production-ready containerization with health checks
- **CI/CD**: GitHub Actions pipeline with tests and Docker smoke test

## Quick Start

### Local Development

```bash
# Install dependencies
pip install -r requirements.txt

# Run the server
python app.py

# Open http://localhost:5000
```

### Docker

```bash
# Build and run
docker-compose up --build

# Or manually
docker build -t complaintiq .
docker run -p 5000:5000 complaintiq
```

### API Usage

```bash
# Classify a complaint
curl -X POST http://localhost:5000/classify \
  -H "Content-Type: application/json" \
  -d '{"complaint": "My card was declined at the ATM even though I have balance"}'

# Response
{
  "category": "card_issue",
  "category_label": "Card Issue",
  "urgency": "high",
  "urgency_label": "High",
  "confidence": 0.92,
  "category_confidence": 0.95,
  "urgency_confidence": 0.89,
  "routed_to": "Cards & Payments Team"
}

# Health check
curl http://localhost:5000/health

# Force retrain
curl -X POST http://localhost:5000/retrain
```

## ML Pipeline

| Component | Choice |
|-----------|--------|
| Vectorizer | TF-IDF (5000 features, bigrams, sublinear TF) |
| Classifier | Logistic Regression (multinomial, balanced classes) |
| Training Data | 60 samples modeled on CFPB Consumer Complaints |
| Cross-Validation | 3-fold stratified |

## Running Tests

```bash
pytest tests/ -v
```

## Cloud Deployment (IBM Cloud)

See the deployment guide for step-by-step instructions to deploy on IBM Cloud Code Engine.

## Project Structure

```
ComplaintIQ/
├── app.py                      # Flask application
├── model/
│   ├── classifier.py           # TF-IDF + LogReg pipeline
│   └── sample_data.py          # Training dataset
├── templates/
│   └── index.html              # Web interface
├── static/
│   ├── style.css               # Dark theme styles
│   └── script.js               # Frontend logic
├── tests/
│   └── test_api.py             # API tests
├── Dockerfile                  # Container config
├── docker-compose.yml          # Compose config
├── requirements.txt            # Python dependencies
└── .github/workflows/ci.yml    # CI pipeline
```

## Cloud Deployment – IBM Cloud Code Engine

ComplaintIQ can be deployed on IBM Cloud Code Engine using Docker containerization.

### Prerequisites

- IBM Cloud account
- IBM Cloud CLI
- Code Engine CLI plugin
- Docker installed
- IBM Cloud Container Registry access
- ComplaintIQ source code

### Deployment Steps

**Step 1: Prepare the Flask Application**

Configure Flask to listen on all network interfaces and use the port provided by the hosting environment.

```python
import os

port = int(os.environ.get("PORT", 8080))
app.run(host="0.0.0.0", port=port)
```

**Step 2: Build the Docker Image**

Navigate to the ComplaintIQ project directory and build the Docker image.

```bash
docker build -t complaintiq .
```

**Step 3: Log in to IBM Cloud**

Install and configure the IBM Cloud CLI, then authenticate.

```bash
ibmcloud login
```

Select the appropriate account, resource group and region.

**Step 4: Set Up IBM Cloud Container Registry**

Install the Container Registry plugin and log in.

```bash
ibmcloud plugin install container-registry
ibmcloud cr login
```

Create a registry namespace if one does not already exist.

```bash
ibmcloud cr namespace-add complaintiq
```

**Step 5: Tag and Push the Docker Image**

Tag the local image for IBM Cloud Container Registry.

```bash
docker tag complaintiq <REGISTRY_URL>/complaintiq/complaintiq:v1
```

Push the image.

```bash
docker push <REGISTRY_URL>/complaintiq/complaintiq:v1
```

Replace `<REGISTRY_URL>` with the registry hostname for your IBM Cloud region.

**Step 6: Configure IBM Cloud Code Engine**

Install the Code Engine plugin and create a project.

```bash
ibmcloud plugin install code-engine
ibmcloud ce project create --name complaintiq-project
ibmcloud ce project select --name complaintiq-project
```

**Step 7: Deploy the Application**

Create a Code Engine application using the pushed container image.

```bash
ibmcloud ce application create \
  --name complaintiq \
  --image <REGISTRY_URL>/complaintiq/complaintiq:v1 \
  --port 8080
```

Configure registry authentication if the image is private, following the Code Engine image-access instructions.

**Step 8: Verify Deployment**

Retrieve the application details and public URL.

```bash
ibmcloud ce application get --name complaintiq
```

Use the generated application URL to test the health endpoint.

```bash
curl https://<APPLICATION_URL>/health
```

Test complaint classification:

```bash
curl -X POST https://<APPLICATION_URL>/classify \
  -H "Content-Type: application/json" \
  -d '{"complaint":"My card was declined at the ATM even though I have balance"}'
```

### Deployment Architecture

```text
User / External Application
          |
          v
   Public Application URL
          |
          v
 IBM Cloud Code Engine
          |
          v
    Docker Container
          |
          v
   Flask REST API
          |
          v
  TF-IDF + Logistic Regression
          |
          v
  Classification Response
```

### Notes

- The application must listen on `0.0.0.0` and the configured container port.
- Ensure all required Python packages are included in `requirements.txt`.
- Configure environment variables and resource settings as required.
- The container image must be accessible to Code Engine.
- Verify the health and classification endpoints after deployment.
- The deployment instructions describe the intended hosting procedure; a successful live deployment should only be claimed after completing and testing these steps.

## License

MIT
