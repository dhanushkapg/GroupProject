# SupportBuddy Backend

Backend work for SupportBuddy, a university group project on using language models for mental health support.

## Contents

**`SupportBuddyAPI.zip`**: a Spring Boot 3.2 REST API (Java 17, Spring Data JPA, MySQL).

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/topic/add` | Add a topic |
| GET | `/topic/getTopic` | List all topics |

**`Model_Integration.ipynb`**: a separate practice notebook that trains a K-Nearest Neighbours model on the Wisconsin breast cancer dataset (98% test accuracy). It was used to work out how to serve a trained model.

## Running the API

1. Unzip the project and create a MySQL database called `db_supportbuddy`.
2. Set your own database username and password in `application.yml`.
3. Run `mvnw spring-boot:run`.
