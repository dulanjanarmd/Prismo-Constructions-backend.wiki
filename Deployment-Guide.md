# Deployment Guide

The backend can be packaged into a standalone JAR file or deployed via Docker.

## Building for Production
To build an executable JAR without running tests:
\`\`\`bash
mvn clean package -DskipTests
\`\`\`

## Running the JAR
\`\`\`bash
java -jar target/backend-0.0.1-SNAPSHOT.jar
\`\`\`

## Docker Deployment
1. Build the Docker image:
   \`\`\`bash
   docker build -t prismo-backend .
   \`\`\`
2. Run the container:
   \`\`\`bash
   docker run -p 8080:8080 -e DB_PASSWORD=your_secure_password prismo-backend
   \`\`\`

## Environment Variables
In production, ensure you supply the following environment variables rather than hardcoding them:
* `DB_PASSWORD`: Your production database password.
* `JWT_SECRET`: A strong, randomly generated string for signing JWTs.
* `MAIL_PASSWORD`: The password for your SMTP email service.
