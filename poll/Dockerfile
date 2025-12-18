# Use a specific version of the official Python image
FROM python:3.11-slim

# Set the working directory in the container
WORKDIR /app

# Create a non-root user and group
RUN addgroup --system nonroot && adduser --system --ingroup nonroot nonroot

# Copy the requirements file and install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the application code
COPY . .

# Chown the directory to the new user
RUN chown -R nonroot:nonroot /app

# Switch to the non-root user
USER nonroot

# Set environment variable for Flask
ENV FLASK_APP=app.py

# Expose port 80
EXPOSE 80

# Use gunicorn to run the application
CMD ["gunicorn", "--bind", "0.0.0.0:80", "wsgi:app"]