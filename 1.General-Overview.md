
**Project Structure**  
```
.
├── api
│   ├── controllers
│   ├── middlewares
│   ├── routes
│   └── utils
├── tests
├── uploads
├── .github
│   └── workflows
│       └── nodejs.yml
├── .env
└── README.md
```

**Folder/Files Explanation**

- **api/**: Contains the core backend components, separated into multiple subfolders:
  - **controllers/**: Defines the core logic for each feature (e.g., filtering, downloading) as functions that handle incoming requests.
  - **middlewares/**: Middleware functions that handle request processing, such as logging and error handling.
  - **routes/**: Defines the endpoints of the API and maps them to the appropriate controllers.
  - **utils/**: Contains utility files, such as constant values and helper functions.

- **tests/**: Contains all unit and integration tests for different API endpoints. This ensures that each function behaves as expected and that all features work correctly when integrated.

- **uploads/**: A directory where processed and uploaded images are temporarily stored. This folder is created automatically when the application starts.

- **.github/workflows/**: Contains GitHub Actions workflows for CI/CD, including `nodejs.yml`, which handles code testing, linting, and automated coverage reports.

- **.env**: The environment variables configuration file, which holds sensitive information like the server port. **Note**: Make sure this file is included in `.gitignore` to avoid exposing sensitive data.

- **README.md**: Provides an overview of the project, installation instructions, features, and usage examples.

---

#### **2. Tools and Technologies**

**Overview**  
This page covers the core tools, libraries, and technologies used in the Image Processing API project, explaining their role and why they were chosen.

**Technologies**

1. **Node.js**: The JavaScript runtime used to build the backend API. It is known for its efficiency in handling asynchronous tasks, making it suitable for I/O-heavy applications like this one.
2. **Express.js**: A lightweight framework for building web applications and APIs in Node.js. Express handles routing, request processing, and other core functions of the API.

**Development and Productivity Tools**

- **TypeScript**: A superset of JavaScript that adds static typing. It helps catch errors during development, making the code more reliable and maintainable.
- **Multer**: Middleware for handling file uploads. Multer processes incoming files and makes them accessible in `req.file`, allowing the API to perform transformations.

**Image Processing**

- **Sharp**: A high-performance image processing library that supports resizing, cropping, filtering, and more. It was chosen for its efficiency and extensive feature set for manipulating images.

**Testing and CI/CD**

- **Jest**: A testing framework for Node.js applications, ideal for both unit and integration testing. Jest offers a straightforward syntax and good performance.
- **Supertest**: A library for testing HTTP APIs. It integrates with Jest to allow testing of API routes and response statuses.
- **GitHub Actions**: Used for CI/CD to automate testing, linting, and code quality checks. The `nodejs.yml` workflow runs tests on each commit to the main branch, helping to catch errors early.

