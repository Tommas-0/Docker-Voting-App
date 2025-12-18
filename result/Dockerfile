# Use a specific version of the official Node.js Alpine image
FROM node:21-alpine

# Set the working directory in the container
WORKDIR /app

# Create a non-root user and group
RUN addgroup --system nonroot && adduser --system --ingroup nonroot nonroot

# Copy package definition and install dependencies
COPY package*.json ./
RUN npm install --production

# Copy the rest of the application code
COPY . .

# Chown the directory to the new user
RUN chown -R nonroot:nonroot /app

# Switch to the non-root user
USER nonroot

# Expose port 80
EXPOSE 80

# Start the application
CMD ["node", "server.js"]