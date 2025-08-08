# Use official Node.js LTS version
FROM node:22

# Set working directory
WORKDIR /app

# Copy package.json and yarn.lock (if exists)
COPY package*.json ./
COPY yarn.lock ./

# Install dependencies
RUN yarn install --frozen-lockfile || npm install

# Copy the rest of the application code
COPY . .

# Build TypeScript
RUN yarn build || npm run build

# Expose port
EXPOSE 3000

# Start the server
CMD ["yarn", "start"]
