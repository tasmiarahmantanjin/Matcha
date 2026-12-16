# Dockerfile for Match Frontend

FROM node:22-alpine

WORKDIR /client

# copy Dependencies
COPY package*.json ./

# intall dependencies
RUN npm install

# Copy app source code
COPY . .

# Exports
EXPOSE 3000

# Run app

CMD ["npm", "start", "--", "--host"]


# How to Build
# docker build -t matcha/client:1.0 .

# How to run
# docker run -p 3002:3000 --name matcha_frontend matcha/client:1.0