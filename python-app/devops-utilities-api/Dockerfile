# Get the base image 
FROM python:3.14-slim

# Get a working Directory 
WORKDIR /app

# Get the code
COPY . .

# Add the libraries 
RUN pip install -r requirements.txt

# Run the main Application 
CMD ["python" , "main.py"]

 
