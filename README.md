# Multi-stage-docker
Sharing Learning things
 Multi stage Docker builds use multiple 'FROM' statements to separate build and runtime environments. The application built in build stage in one stage and only the required artifacts are copied to the final image.

This reduces image size, improves security and optimizes performance.

for ex: without multi stage:

FROM node:18

WORKDIR /app
COPY . .

RUN npm install
RUN npm run build

CMD ["npm", "start"]

from the above docker file will be installing all required dependencies for application along with base image itself having larger size(since it has lot of dependencies like pakages such 'ls', 'find' etc), so size is very much higher.


WIth multistage:

# Stage 1: Build
FROM node:18 AS builder

WORKDIR /app
COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# Stage 2: Production
FROM node:18-alpine

WORKDIR /app

# Copy only build output
COPY --from=builder /app/dist ./dist
COPY package*.json ./

RUN npm install --only=production

CMD ["node", "dist/index.js"]


here in multi stage we have 2 different stages as build and runtime, whereas in build stage post building thats been used and alias name 'builder' with all application dependencies, os level dependencies, that has been passed to runtime stage , that means only required files will be passed to next stage and will have distoretd image as base os in 2nd stage, which has only runtime to run an application, eventually application will be build in firsta stage and in second stage will be having runtime to run an application reduces size of image.

We can have multiple stage of docker but will have one final image stage.
