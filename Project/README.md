# FoundIt: campus lost-and-found board
Java 17, HTML, CSS, MongoDB.

## Run locally
    docker compose up --build
Open http://localhost:8080

Without Docker (MongoDB running locally):
    mvn package
    java -jar target/foundit.jar

## Deploy (for example on Render)
1. Create a free MongoDB Atlas cluster, add a database user, allow your host's IP, copy the connection string.
2. Push this folder to GitHub.
3. On Render, create a Web Service from the repo and choose Docker.
4. Add the environment variable MONGODB_URI with the Atlas string.

Posts and contact details are public, so don't post anything private.
