### 1) Run Locally

python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python -m pytest -v 

### 2) Run with Docker

docker build -t ai-assignment .
docker run --rm ai-assignment   