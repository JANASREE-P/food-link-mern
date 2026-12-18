# Food Link – AI-Powered Food Redistribution and Management Platform

## 1. Project Description

Food Link is a web-based food redistribution platform designed to reduce food wastage by connecting food donors with organizations and volunteers who help distribute surplus food to people in need.

Food wastage is a major social and environmental challenge. Large quantities of edible food are discarded by restaurants, hotels, events, and households, while many people struggle to access sufficient food. Food Link aims to bridge this gap through a digital platform that simplifies food donation, collection, and distribution.

The application provides separate interfaces for Donors, NGOs, and Volunteers. Donors can list surplus food, NGOs can browse available donations and request collection, and volunteers can manage pickup and delivery tasks.

The platform also integrates an AI-based rice image classification feature to help donors identify rice varieties while creating donations. Food urgency is determined using expiry information, and available donations can be highlighted to support timely collection.

## 2. Objectives

- Reduce food wastage by encouraging surplus food donation.
- Connect donors with NGOs and food redistribution organizations.
- Simplify the food donation and collection process.
- Improve food collection tracking through volunteer workflows.
- Use AI image classification to assist food identification.
- Promote efficient, transparent, and organized food redistribution.

## 3. Key Features

### Donor Features
- Donor registration and login.
- Create food donations with food details, quantity, expiry time, location, and pickup information.
- Upload food images.
- AI-assisted rice variety identification.
- View, edit, and delete personal donations.
- Track donation and collection request statuses.
- Approve or reject NGO collection requests.

### NGO Features
- NGO registration and login.
- Browse available food donations.
- Search and filter food listings.
- View donation details and urgency information.
- Submit collection requests for available donations.
- Track collection request progress.
- View completed collection activities.

### Volunteer Features
- Volunteer registration and login.
- View approved collection tasks.
- Accept available collection tasks.
- Update task progress to Collected and Delivered.
- Track assigned and completed tasks.

### AI and Smart Features
- Deep learning-based rice variety image classification.
- Displays predicted rice variety and confidence score.
- Automatically fills the food name using the AI prediction.
- Expiry-based food urgency identification.
- Food recommendations and highlighting to support timely collection.

### General Features
- Role-based dashboards.
- Session-based authentication.
- Persistent login sessions.
- Responsive user interface.
- Donation tracking and status management.
- MongoDB-backed data storage.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend user interface |
| Vite | Frontend development and build tool |
| HTML5 | Web page structure |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database storage |
| Mongoose | MongoDB object modeling |
| Express Session | Session-based authentication |
| Connect Mongo | MongoDB session persistence |
| bcryptjs | Password hashing |
| Python | AI service implementation |
| FastAPI | AI prediction API |
| TensorFlow / Keras | Deep learning model |
| Google Colab | Model training environment |
| Git and GitHub | Version control and project hosting |
| Render | Application and API deployment |
| Hugging Face | AI model hosting |

## 5. System Architecture

Food Link follows a client-server architecture using the MERN stack, with an additional Python-based AI service.

### Frontend
The frontend is developed using React and Vite. It provides role-based interfaces for donors, NGOs, and volunteers. Users interact with the platform through dashboards, donation forms, food listings, and collection tracking pages.

### Backend
The backend is developed using Node.js and Express.js. It provides REST API endpoints for user authentication, donation management, collection requests, volunteer task management, and dashboard statistics.

### Database
MongoDB stores user details, donations, collection requests, and application data. Mongoose models define the schemas, validation rules, and relationships between database entities.

### Authentication
The application uses Express Session for authentication. Sessions are stored in MongoDB using Connect Mongo. Passwords are hashed using bcryptjs before storage.

### AI Service
A separate Python FastAPI service handles rice image classification. The React frontend sends the selected image to the AI API, which processes it using a TensorFlow/Keras model and returns the predicted rice variety and confidence score.

## 6. Application Workflow

1. A donor registers and logs into the platform.
2. The donor creates a food donation by entering food details, quantity, location, pickup time, and expiry time.
3. The donor can upload a food image and use AI-assisted rice identification.
4. The donation becomes available for NGOs to browse.
5. An NGO views the donation and submits a collection request.
6. The donor approves or rejects the collection request.
7. An approved collection request becomes available for volunteer assignment.
8. A volunteer accepts the collection task.
9. The volunteer updates the task status to Collected and then Delivered.
10. The donation and collection request statuses are updated to reflect completion.

## 7. Installation and Setup

### Prerequisites

Ensure the following software is installed:

- Node.js and npm
- MongoDB Atlas account or a local MongoDB instance
- Git
- Python environment for running the AI service separately

### Clone the Repository

```bash
git clone https://github.com/JANASREE-P/food-link-mern.git
```

Navigate to the project directory:

```bash
cd food-link-mern
```

### Install Backend Dependencies

```bash
npm install
```

### Install Frontend Dependencies

```bash
cd client
npm install
```

Return to the project root:

```bash
cd ..
```

### Configure Environment Variables

Create a `.env` file in the project root and configure the required environment variables:

```env
MONGO_DB_URI=your_mongodb_connection_string
SESSION_SECRET=your_secure_session_secret
NODE_ENV=development
```

Replace the placeholder values with your own MongoDB connection string and session secret.

**Note:** Do not commit your `.env` file or database credentials to GitHub.

## 8. Running the Application

### Start the Backend

From the project root:

```bash
npm start
```

The Express backend starts and serves the built React frontend when a production build is available.

### Run the Frontend in Development Mode

Open another terminal:

```bash
cd client
npm run dev
```

Vite starts the frontend development server and displays the local URL in the terminal.

Open that URL in your browser to access the application.

### Build the Frontend for Production

From the `client` directory:

```bash
npm run build
```

This generates the production build in the `client/dist` directory.

### Running the AI Service

The AI rice classification service is maintained separately using Python and FastAPI.

The deployed AI service is available at:

https://foodlink-ai-8qti.onrender.com

API documentation:

https://foodlink-ai-8qti.onrender.com/docs

For local AI service execution, install its Python dependencies and start the FastAPI application using the service's configured entry point.

## 9. Limitations

- The current AI model focuses on identifying five rice varieties: Arborio, Basmati, Ipsala, Jasmine, and Karacadag.
- AI predictions may vary depending on image quality, lighting, background, and similarity between rice varieties.
- The current model has not been validated against a sufficiently broad real-world dataset to guarantee consistent predictions in every situation.
- Food urgency is determined primarily using expiry information and predefined rules rather than a trained predictive model.
- Food recommendations are based on application logic and availability rather than a personalized machine learning recommendation system.
- Donation images are stored as Base64 data within MongoDB documents, which may increase database storage requirements as the application grows.
- The application does not currently provide a fully automated logistics optimization system for pickup routes and volunteer assignments.
- The platform depends on internet connectivity and availability of the deployed backend, database, and AI service.
- Automated unit and integration test coverage can be expanded further.

## 10. Future Improvements

- Expand the AI model to support more rice varieties, vegetables, fruits, and prepared food categories.
- Train and evaluate the model using larger and more diverse datasets.
- Improve prediction accuracy through model optimization and real-world image testing.
- Implement AI-based food freshness and edibility assessment.
- Develop intelligent donor-NGO matching based on location, quantity, urgency, and organizational demand.
- Add geolocation and map integration to support nearby food discovery.
- Implement route optimization for volunteers to reduce pickup and delivery time.
- Add notifications for new requests, approvals, approaching expiry times, and completed deliveries.
- Integrate cloud-based image storage to reduce MongoDB document size.
- Introduce pagination, additional database indexes, and caching to improve performance at scale.
- Strengthen API security through rate limiting, stricter CORS configuration, and additional validation.
- Develop automated backend and frontend testing using Jest, Supertest, and suitable UI testing tools.
- Add analytics dashboards to visualize donation statistics, food waste reduction, and completed redistribution activities.
- Explore mobile application support to make food donation and collection more accessible.

11.Code0 activities

### Activity 1: Project Architecture Analysis

**AI Development Tool:** Code0 VS Code Extension

**Objective:** Understand the overall structure, architecture, and interaction between the frontend, backend, and database of the Food Link MERN application.

**AI Assistance:**
Code0 analyzed the project directory and explained the purpose of the major files and folders. It identified the React frontend, Node.js and Express backend, MongoDB database integration, Mongoose models, API routes, and session-based authentication.

The analysis covered:
- React frontend structure using Vite.
- Express backend setup and API routing.
- MongoDB connection and Mongoose models.
- User authentication using Express sessions.
- Password hashing using bcryptjs.
- MongoDB session storage using connect-mongo.
- Serving the React production build through Express.

**Independent Verification:**
I independently checked the project files, including `index.js`, `package.json`, model files, route files, and React components. I verified the architecture explanation against the existing implementation.

**Outcome:**
This activity helped me understand the overall application architecture, the communication between frontend and backend, database integration, and the authentication workflow. It improved my ability to navigate and maintain the existing MERN project.

**Code Changes:** No source files were modified during this analysis.


### Activity 2: React Component Analysis and Code Review

**Tool Used:** Code0 AI IDE

**Component Analyzed:** `client/src/components/DonationForm.jsx`

**Objective:** To review the React donation form for code quality, validation, state management, image handling, AI integration, and error handling.

**AI Assistance:** Code0 analyzed the component's React state variables, form validation, image upload using FileReader, AI rice classification API integration, and donation submission through the backend API. It also identified potential maintainability and error-handling improvements.

**Independent Verification:** The findings were reviewed against the existing component implementation, including its state variables, file validation, AI prediction request, and donation submission workflow.

**Outcome:** The analysis provided a clearer understanding of the donation form's implementation and identified potential improvements in validation, loading indicators, error recovery, accessibility, and separation of concerns.

**Changes Made:** No source code was modified during this review.


### Activity 3: Backend API Analysis and Security Review

**AI Development Tool:** Code0 VS Code Extension  
**File Reviewed:** `routes/api.js`  
**Objective:** Review backend API functionality, CRUD operations, authentication, role-based authorization, validation, error handling, and maintainability.

**AI Assistance:**
Code0 analyzed the Express backend and identified the API workflows for user authentication, donations, collection requests, dashboards, and todo operations. It reviewed input validation, session-based authentication, role restrictions, and error-handling patterns.

The review highlighted potential concerns such as:
- Public donation endpoints potentially exposing donor information.
- Missing rate limiting on login and registration.
- Unauthenticated todo endpoints.
- Repeated role-checking logic across routes.
- Lack of pagination on list endpoints.
- A large API router containing multiple responsibilities.
- Missing automated tests and centralized error handling.

Code0 also suggested improvements such as reusable role middleware, pagination, stronger validation, modular route files, rate limiting, and integration testing.

**Independent Verification:**
I reviewed the Code0 findings against the backend route structure, authentication middleware, request validation, and API workflows. I distinguished existing implementation details from suggested improvements and potential security risks.

**Outcome:**
The review improved my understanding of backend API design, authentication, authorization, validation, and security considerations. It also helped identify areas for future improvement without modifying the existing source code.

**Code Changes:** No source files were modified during this review.

### Activity 4: MongoDB Integration and Mongoose Schema Review

**AI Development Tool:** Code0 VS Code Extension  
**Files Reviewed:** `models/User.js`, `models/Donation.js`, `models/CollectionRequest.js`, `models/todo.js`  
**Objective:** Analyze database schema design, field validation, relationships, indexes, data consistency, and database operations.

**AI Assistance:**

Code0 reviewed the MongoDB integration and Mongoose models used in the Food Link application.

The analysis covered:
- User schema validation, email normalization, password protection, and role-based fields.
- Donation schema validation for food type, quantity, unit, pickup time, expiry time, and donation status.
- Collection request relationships between donations, NGOs, and volunteers.
- MongoDB references using Mongoose `ObjectId` and `ref`.
- Automatic timestamps and unique email indexing.
- CRUD operations and session storage using MongoDB.

Code0 identified potential improvement areas:
- Missing indexes on frequently queried donation and collection request fields.
- Possible inconsistency between collection request status and volunteer task status.
- Race conditions when multiple collection requests are created simultaneously.
- Expiry updates occurring during GET requests.
- Limited password-strength and phone-number validation.
- Large MongoDB documents due to Base64 image storage.

**Independent Verification:**

I reviewed the findings against the existing Mongoose schemas and database operations. I checked the model fields, validation rules, references, status values, and MongoDB session configuration to understand how the database supports the application workflows.

**Outcome:**

The analysis improved my understanding of MongoDB schema design, Mongoose validation, relationships, CRUD operations, data consistency, and database performance. It also highlighted potential scalability and security improvements.

**Code Changes:** No source files were modified during this review.


### Activity 5: Test Case Generation and Workflow Validation

**AI Development Tool:** Code0 VS Code Extension

**Objective:** Generate a structured testing checklist to validate the functionality, security, role-based access, error handling, and edge cases of the Food Link MERN application.

**AI Assistance:**

Code0 generated a detailed test checklist covering the major application workflows and API endpoints.

The checklist included:
- User registration, login, logout, and session persistence.
- Donor workflows such as creating, updating, deleting, and viewing donations.
- NGO workflows including food browsing and collection requests.
- Volunteer workflows such as accepting tasks and updating collection status.
- Donor approval and rejection of collection requests.
- AI-based rice image classification and frontend integration.
- Role-based access control and unauthorized access prevention.
- MongoDB validation, database errors, and concurrent requests.
- Edge cases involving invalid inputs, expired sessions, image uploads, and API failures.

**Independent Verification:**

I reviewed the generated test cases against the existing application workflows and API endpoints. I checked whether the expected results matched the implemented features and identified scenarios that require additional testing.

**Outcome:**

This activity helped me understand systematic software testing, functional validation, security testing, regression testing, and edge-case handling. The checklist provides a foundation for manual testing and future automated testing using tools such as Jest and Supertest.

**Code Changes:** No source files were modified during test checklist generation.

12.Live Demo Link   https://food-link-mern.onrender.com

13.Github Repositry Link  https://github.com/JANASREE-P/food-link-mern.git

14.Screenshots

<img width="1655" height="866" alt="Screenshot 2026-11-06 200945" src="https://github.com/user-attachments/assets/bf96a840-a37f-49bb-a46f-73a50380a826" />

<img width="797" height="737" alt="Screenshot 2026-11-06 201127" src="https://github.com/user-attachments/assets/a4c6fc1d-7dc6-4c78-bd17-2e15c272b210" />
<img width="797" height="737" alt="Screenshot 2026-11-06 201127" src="https://github.com/user-attachments/assets/d7325ae7-b6ec-4195-9c1d-c47697d12af9" />
<img width="797" height="737" alt="Screenshot 2026-11-06 201127" src="https://github.com/user-attachments/assets/737e2fb5-0e1d-45c8-8640-19b5fed7bb37" />





15.Conclusion

Food Link provides a digital solution for managing surplus food redistribution by connecting donors, NGOs, and volunteers through a unified platform.

By combining a MERN-based web application with AI-assisted food identification and expiry-based urgency management, the project aims to make food donation more organized, accessible, and efficient.

The platform demonstrates the practical integration of full-stack web development, database management, authentication, REST APIs, and deep learning to address a real-world social problem.



## Project Documentation Update

This README includes the project overview, installation instructions, system architecture, limitations, future improvements, and Code0 AI development activity logs.
