# Use official Node.js 20 image
FROM node:20

# Set working directory inside the container
WORKDIR /app

# Copy package.json and package-lock.json first
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the app source code
COPY . .

# Build the React app
RUN npm run build

# Expose port for the frontend
EXPOSE 3001

# Install a lightweight web server to serve static files
RUN npm install -g serve

# Command to serve the build folder on port 3001
CMD ["serve", "-s", "build", "-l", "3001"]
