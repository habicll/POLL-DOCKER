# result 
FROM node:21-alpine
WORKDIR /result
COPY package*.json ./
RUN npm install --only=production
COPY . .
EXPOSE 80
CMD ["node","server.js"]



#compilation
FROM maven:3.9.6-eclipse-temurin-21-alpine AS builder
WORKDIR /worker
COPY pom.xml .
RUN mvn dependency:resolve

#copy
COPY src ./src
RUN mvn package

#run
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /worker/target/worker-jar-with-dependencies.jar .
CMD ["java","-jar","worker-jar-with-dependencies.jar"]