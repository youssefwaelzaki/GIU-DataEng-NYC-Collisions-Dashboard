# Folder Structure Setup

This section of the project explains the simple folder‑generation step used to prepare the structure of a NestJS application.

---

##  What This Step Does

* Creates all required directories for authentication, users, todos, common utilities, and configuration.
* Prepares the backend structure before adding modules, controllers, services, and schemas.
* Ensures the project follows a clean, organized NestJS architecture.

---

## Folders Created

```bash
mkdir -p src/common/guards src/common/decorators src/config \
         src/users/schemas src/users/dto \
         src/auth/strategies src/auth/dto \
         src/todos/schemas src/todos/dto
```

This command generates the entire folder structure in one step.

---

## Tools Used

* **Shell / Terminal** – to run the folder creation command
* **NestJS project structure** – follows best‑practice backend organization

---

##  What This Step Prepares For

* Adding DTOs for authentication, users, and todos
* Creating schemas for MongoDB or other databases
* Setting up guards and decorators
* Adding configuration files in `/src/config`
* Building out full NestJS modules afterwards

---

## Output

The resulting output is a complete backend directory structure ready for code implementation.

---

## My Contribution

I created the entire folder structure using a single optimized terminal command that organizes the NestJS project into clear sections for:

* users
* authentication
* todos
* shared/common utilities
* configuration

This prepares the codebase for clean, maintainable development.
