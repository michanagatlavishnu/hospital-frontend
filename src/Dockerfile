# Stage 1: Build the React application
# Use a Node.js image to create the static files for our app
FROM node:20-alpine AS build

# Set the working directory inside the container
WORKDIR /app

# Copy package files and install dependencies
# This step is separated to leverage Docker's caching
COPY package*.json ./
RUN npm install --ignore-scripts && npm rebuild esbuild

# Copy the rest of the application source code
COPY . .

# Build the application for production
# This creates an optimized 'dist' folder with static assets
RUN npm run build


# Stage 2: Serve the application in a production environment
# Use a fresh, lightweight Node.js image
FROM node:20-alpine

# Set the working directory
WORKDIR /app

# Install 'serve', a simple static file server
RUN npm install -g serve

# Copy ONLY the built files from the 'build' stage
COPY --from=build /app/dist .

# Expose the port that 'serve' will run on
EXPOSE 3000

# The command to start the server when the container launches
# '-s' handles routing for single-page applications
CMD ["serve", "-s", ".", "-l", "3000"]