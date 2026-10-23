# Medical Chatbot

A Retrieval-Augmented Generation (RAG) medical question-answering chatbot built with Flask, LangChain, Pinecone, Hugging Face embeddings, and Google Gemini.

The application uses the medical reference PDF in `Data/Medical_book.pdf` as its knowledge base. User questions are converted into embeddings, matched against relevant document chunks stored in Pinecone, and answered by Gemini using the retrieved context.

> **Medical Disclaimer:** This project is for educational purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment.

## Features

- Flask-based web application
- Chat-style browser interface
- Retrieval-Augmented Generation (RAG)
- Medical document ingestion from PDF files
- Hugging Face `all-MiniLM-L6-v2` embeddings
- Pinecone vector database for similarity search
- Google Gemini for response generation
- Docker support
- GitHub Actions CI/CD deployment to AWS EC2 through Amazon ECR

## Project Structure

```text
Medical_ChatBot/
├── .github/
│   └── workflows/
│       └── cicd.yaml              # Docker build and AWS deployment workflow
├── Data/
│   └── Medical_book.pdf           # Medical knowledge source
├── src/
│   ├── __init__.py
│   ├── helper.py                  # PDF loading, text splitting, and embeddings
│   └── prompt.py                  # RAG system prompt
├── static/
│   └── style.css                  # Chat interface styling
├── templates/
│   └── chat.html                  # Frontend chat page
├── testing/
│   └── test.ipynb                 # Manual data-ingestion and RAG experiments
├── app.py                         # Flask application
├── store_index.py                 # Creates Pinecone index and uploads documents
├── setup.py                       # Python package configuration
├── requirements.txt               # Python dependencies
├── Dockerfile                     # Container configuration
├── .env                           # Local environment variables (do not commit)
└── README.md                      # Project documentation
```

## Technologies Used

- **Programming Language:** Python 3.10
- **Web Framework:** Flask
- **LLM Framework:** LangChain
- **Vector Database:** Pinecone
- **Embedding Model:** Hugging Face Sentence Transformers
- **Language Model:** Google Gemini
- **Containerization:** Docker
- **Container Registry:** Amazon ECR
- **Cloud Infrastructure:** AWS EC2
- **CI/CD:** GitHub Actions

## Prerequisites

Before running the application, ensure you have the following:

- Python 3.10
- Conda or a Python virtual environment
- A Pinecone account and API key
- A Google Generative AI API key
- Docker, if you want to run the application in a container
- AWS credentials and an appropriately configured EC2 instance, if deploying to AWS
- Git

## Local Installation

### 1. Clone the Repository

```bash
git clone https://github.com/mdasmar/Medical_ChatBot.git
cd Medical_ChatBot
```

### 2. Create and Activate the Conda Environment

```bash
conda create -n medical python=3.10 -y
conda activate medical
```

### 3. Install Dependencies

Upgrade pip and install the required packages:

```bash
python -m pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file in the project root directory:

```env
PINECONE_API_KEY=your_pinecone_api_key
GOOGLE_API_KEY=your_google_api_key
```

Replace the placeholder values with your actual credentials.

The application and deployment process use the following environment variables:

| Variable | Description |
|---|---|
| `PINECONE_API_KEY` | API key for accessing Pinecone |
| `GOOGLE_API_KEY` | API key for Google Gemini |
| `AWS_DEFAULT_REGION` | AWS region used for deployment |
| `AWS_ACCESS_KEY_ID` | AWS access key used by the deployment workflow |
| `AWS_SECRET_ACCESS_KEY` | AWS secret access key used by the deployment workflow |
| `ECR_REPO` | Amazon ECR repository name |

> **Security Note:** Never commit your `.env` file or real API keys to source control. Store deployment credentials in GitHub Actions Secrets and use secure credential management practices for production deployments.

## Create the Pinecone Knowledge Base

The `store_index.py` script prepares the medical document and uploads its embeddings to Pinecone.

### How It Works

1. Loads PDF files from the `Data/` directory.
2. Extracts text from the PDF documents.
3. Splits the extracted text into chunks of 500 characters.
4. Uses a chunk overlap of 20 characters.
5. Generates embeddings using the `sentence-transformers/all-MiniLM-L6-v2` model.
6. Creates the Pinecone index named `medbot`.
7. Uploads the document chunks and their embeddings to Pinecone.

### Pinecone Index Configuration

| Setting | Value |
|---|---|
| Index Name | `medbot` |
| Embedding Model | `sentence-transformers/all-MiniLM-L6-v2` |
| Embedding Dimension | `384` |
| Similarity Metric | `cosine` |
| Cloud Provider | AWS |
| Region | `us-east-1` |

### Run the Ingestion Script

Execute the following command from the project root:

```bash
python store_index.py
```

Run this script when creating the knowledge base or rebuilding the index. Avoid unnecessary re-ingestion, as it may create duplicate records or incur additional costs depending on your implementation.

## Run the Application Locally

After creating the Pinecone index, start the Flask application:

```bash
python app.py
```

Open the following URL in your browser:

**http://localhost:8080**

You can now interact with the medical chatbot through the web interface.

## Application Workflow

The chatbot follows a Retrieval-Augmented Generation (RAG) pipeline.

```text
                  User Question
                        |
                        v
                Flask Chat Endpoint
                        |
                        v
                Generate Embedding
                        |
                        v
                Pinecone Similarity Search
                        |
                        v
             Retrieve Top 3 Document Chunks
                        |
                        v
               Build Contextual Prompt
                        |
                        v
                  Google Gemini
                        |
                        v
                 Generated Answer
                        |
                        v
              Display in Chat Interface
```

## API Endpoints

### `GET /`

Renders the chatbot's web interface.

### `POST /get`

Accepts a user question through a form field named `msg` and returns the generated answer as plain text.

#### Example Request

```text
msg=What is acne?
```

The response contains the chatbot's generated answer.

## Docker Deployment

Docker allows you to package the application and its dependencies into a container.

### 1. Build the Docker Image

Run the following command from the project root:

```bash
docker build -t medical-chatbot .
```

### 2. Run the Container

```bash
docker run --rm -p 8080:8080 \
  -e PINECONE_API_KEY="your_pinecone_api_key" \
  -e GOOGLE_API_KEY="your_google_api_key" \
  -e AWS_DEFAULT_REGION="us-east-1" \
  medical-chatbot
```

Replace the placeholder API keys with your actual credentials.

### 3. Access the Application

Open the following URL in your browser:

**http://localhost:8080**

> **Note:** Ensure that your Dockerfile configures the Flask application to listen on `0.0.0.0` and port `8080` so that it is accessible through the published container port.

## GitHub Actions CI/CD Deployment

The GitHub Actions workflow is located at:

```text
.github/workflows/cicd.yaml
```

The workflow runs when changes are pushed to the `main` branch, subject to the event triggers configured in the workflow file.

### Continuous Integration (CI)

The CI process performs the following steps:

1. Checks out the repository.
2. Configures AWS credentials.
3. Authenticates with Amazon Elastic Container Registry (ECR).
4. Builds the Docker image.
5. Tags the image using the Git commit SHA.
6. Pushes the image to Amazon ECR.

### Continuous Deployment (CD)

The deployment job runs on a self-hosted runner and performs the following steps:

1. Pulls the latest specified image from Amazon ECR.
2. Stops the previously running application container.
3. Removes the previous container.
4. Starts a new container named `my-python-app`.
5. Exposes the application on port `8080`.

### Required GitHub Actions Secrets

Configure the following secrets in your GitHub repository under **Settings → Secrets and variables → Actions**.

| Secret | Purpose |
|---|---|
| `AWS_ACCESS_KEY_ID` | AWS access key |
| `AWS_SECRET_ACCESS_KEY` | AWS secret access key |
| `AWS_DEFAULT_REGION` | AWS deployment region |
| `ECR_REPO` | Amazon ECR repository name |
| `PINECONE_API_KEY` | Pinecone API key |
| `GOOGLE_API_KEY` | Google Gemini API key |

### EC2 Self-Hosted Runner Requirements

The EC2 instance used by the deployment workflow must have:

- A compatible operating system and Python/Docker runtime where required.
- Docker installed and running.
- Network connectivity to Amazon ECR and the services used by the application.
- Appropriate AWS permissions to authenticate with ECR and pull container images.
- Access to the required application environment variables.
- The GitHub Actions self-hosted runner configured and registered with the repository.

> **Deployment Security:** Prefer IAM roles and temporary credentials over long-lived AWS access keys wherever possible. Restrict inbound access to the application port and configure HTTPS through an appropriate reverse proxy or load balancer before exposing the chatbot publicly.

## Testing and Experiments

The Jupyter notebook containing manual data-ingestion and RAG experiments is located at:

```text
testing/test.ipynb
```

Use this notebook to experiment with document loading, embeddings, Pinecone retrieval, and response generation.

To launch Jupyter Notebook, run:

```bash
jupyter notebook
```

Open `testing/test.ipynb` from the Jupyter interface.

Ensure the required dependencies and environment variables are configured before running the notebook.
