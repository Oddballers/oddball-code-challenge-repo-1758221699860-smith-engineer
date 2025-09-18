# oddball-code-challenge-repo-1758221699860-smith-engineer

# Coding Challenge

## Problem Description
Hello John, welcome to your coding challenge for the Engineer position at Oddball. In this challenge, you will be tasked with developing a simple FastAPI application that simulates a CI/CD pipeline for deploying Docker containers. This challenge is designed to assess your abilities at an intermediate level.

## Requirements
- Create an API that allows users to submit a Docker image for deployment.
- Implement endpoints for:
  - Submitting a deployment request.
  - Checking the status of a deployment.
- Use asynchronous programming to handle requests.
- Include error handling for invalid inputs and deployment failures.

## Technical Specifications  
- Language: Python
- Framework: FastAPI
- Asynchronous features: Use async and await as necessary.
- Database: SQLite for storing deployment requests.
- Docker: Simulate Docker deployment without actual containerization.
- Time to complete: 90 minutes.

## Starter Files

### File 1: `main.py`
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import sqlite3

app = FastAPI()

# Database setup
def init_db():
    conn = sqlite3.connect('deployments.db')
    cursor = conn.cursor()
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS deployments (
            id INTEGER PRIMARY KEY,
            image TEXT,
            status TEXT
        )
    ''')
    conn.commit()
    conn.close()

init_db()

class DeploymentRequest(BaseModel):
    image: str

@app.post("/deploy")
async def deploy_image(request: DeploymentRequest):
    if not request.image:
        raise HTTPException(status_code=400, detail="Image name must not be empty")
    
    # Simulate deployment process
    conn = sqlite3.connect('deployments.db')
    cursor = conn.cursor()
    cursor.execute("INSERT INTO deployments (image, status) VALUES (?, ?)", (request.image, "pending"))
    conn.commit()
    conn.close()
    
    return {"message": "Deployment started", "image": request.image}

@app.get("/status/{image_id}")
async def get_status(image_id: int):
    conn = sqlite3.connect('deployments.db')
    cursor = conn.cursor()
    cursor.execute("SELECT status FROM deployments WHERE id=?", (image_id,))
    result = cursor.fetchone()
    conn.close()
    
    if result is None:
        raise HTTPException(status_code=404, detail="Deployment not found")
    
    return {"image_id": image_id, "status": result[0]}
```

### File 2: `requirements.txt`  
```plaintext
fastapi
uvicorn
pydantic
sqlite3
```

### File 3: `README.md`  
```markdown
# FastAPI CI/CD Simulation

## Overview
This is a simple FastAPI application that simulates a CI/CD pipeline for deploying Docker containers.

## How to Run
1. Install the dependencies from `requirements.txt`
2. Run the application using:
   ```
   uvicorn main:app --reload
   ```
3. Use the `/deploy` endpoint to submit a Docker image for deployment.
4. Check the deployment status using the `/status/{image_id}` endpoint.

## Endpoints
- `POST /deploy`: Submit a Docker image for deployment.
- `GET /status/{image_id}`: Check the status of a deployment.
```

## Sample Data (if applicable)
No specific sample data required for this challenge. Use any valid string for Docker image names when submitting requests.

## Evaluation Criteria
- Functionality: Does the code work as intended?
- Code Quality: Is the code well-structured and easy to read?
- Error Handling: Are edge cases and errors properly managed?
- Asynchronous Implementation: Are async features used effectively?

## Submission Instructions
Please submit your completed files (`main.py`, `requirements.txt`, and `README.md`) as a zipped folder. Ensure that the application is runnable with the provided instructions.