
the purpose of docker is to solve problems of code working in one machine but not working in the other by reproducing the same environment in the other machine

it packages code, libraries, dependencies to an image so that it can run reliably in different environments, like another workmate's pc/laptop, a server, or cloud

consistency: "it works on my machine" becomes irrelavant
isolation: each app runs in its own contain, so they dont conflicrt
efficiency: lightweight and fast, unlike virtual machines

## Dockerfiles
is a script of instructions on how to build a Docker image.

Example:
```Dockerfile
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "index.js"]

```
This tells Docker to use Node.js, copy your files, install dependencies, and run the app.

## Images
immutable snapshot
codes
technologies
runtime
dependencies
tools and instruction to run the code
An image is a **snapshot of your app and its environment**. It’s built from a Dockerfile and is used to create containers.
## Containers
running process of the image

### Volume

How to use docker