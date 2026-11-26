# Containerized Java Calculator with Jenkins CI Pipeline

A Java servlet calculator, packaged into a Docker image with a multi-stage build and deployed by a Jenkins pipeline.

![Calculator result](Screenshot.png)

![Successful Jenkins run](jenki-success.png)

## Tech Stack

- Java 17, Servlet API, Maven
- Apache Tomcat 9
- Docker (multi-stage Dockerfile)
- Jenkins (Pipeline, run in Docker)

## Project Structure

```
.
├── Dockerfile                 # Two-stage build: Maven, then Tomcat
├── Jenkinsfile                # Pipeline: checkout, build, deploy, health check
├── pom.xml                    # Maven build file
└── src/main/
    ├── java/com/laxmi/calc/CalculatorServlet.java   # Handles /calculate
    └── webapp/index.html      # Input form
```

## How It Works

1. `index.html` sends the two numbers and the operation to `/calculate`.
2. `CalculatorServlet` reads the values, calculates the result, and returns it as HTML.
3. Docker stage 1 compiles the app with Maven into `calculator.war`.
4. Docker stage 2 copies only the WAR into a Tomcat 9 image. Maven and the source code are not in the final image.

## Run It Without Jenkins

```bash
docker build -t java-calculator .
docker run -d -p 8080:8080 --name calc java-calculator
```

Open http://localhost:8080 and calculate .

Stop and remove the container:

```bash
docker stop calc
docker rm calc
```

## CI/CD Pipeline with Jenkins

The `Jenkinsfile` defines four stages:

1. **Checkout:** pulls the latest code from GitHub.
2. **Build Image:** builds the Docker image, tagged with the build number and `latest`.
3. **Deploy:** removes the previous `calc-ci` container and starts a new one on port 8090.
4. **Health Check:** requests the home page every 3 seconds, up to 20 times. If the app never responds, the build fails and prints the container logs.

### Jenkins setup

Jenkins runs in Docker using a custom image that adds the Docker CLI. The Docker socket is mounted into the container, so pipeline commands use the Docker engine on the host.

```bash
docker build -t jenkins-docker .
docker run -d --name jenkins-docker -p 8085:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins-docker
```

Jenkins is at http://localhost:8085.

### Security note

Access to the Docker socket gives Jenkins root-level control of the host. This is acceptable for local practice. A real setup would use separate build agents.

### Trigger

The job starts only when someone clicks **Build Now**. Jenkins on a laptop cannot receive GitHub webhooks, so pushes do not start builds automatically.

## Problems I Hit

1. **Docker commands failed with a pipe error.** Docker Desktop's engine wasn't running. Starting Docker Desktop and waiting for "Engine running" fixed it.
2. **Image pull timed out from Docker Hub (TLS handshake timeout).** Retrying the command worked, since Docker keeps the layers it has already downloaded.
3. **Package folder didn't match the Java package.** The folder was named `calcy`, but the package was `com.laxmi.calc`. I renamed the folder so the path matches the package.
4. **`docker build` rejected `-d` and `-p`.** Those flags belong to `docker run`, not `docker build`.
5. **`docker rm` appeared not to work.** Docker refuses to remove a running container. Stopping it first, or using `docker rm -f`, fixed it.
6. **`docker exec jenkins` returned "No such container."** The container was named `jenkins-docker`. Using the name shown by `docker ps` fixed it.
7. **Screenshot showed as broken in the README.** The image had not been committed. Adding and pushing it fixed the link.

## What I Learned

- The difference between an image (the recipe) and a container (a running copy).
- Why multi-stage builds keep build tools out of the final image.
- Why copying `pom.xml` before `src` speeds up rebuilds through layer caching.
- Port mapping with `-p`, and why a container needs it to be reachable.
- Why Tomcat 9 is required here: this code uses `javax.servlet`, and Tomcat 10 uses `jakarta.servlet`.
- How a Jenkins pipeline stops at the first failing stage, and how a health check confirms a deployment worked.

