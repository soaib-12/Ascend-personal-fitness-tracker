# Ascend – Personal Fitness & Health Tracking Platform

**Ascend** is a personal fitness and health tracking platform designed to help individuals build healthier lifestyles through personalized workout recommendations, structured fitness routines, goal tracking, and progress analytics.

The platform brings fitness planning, workout management, and health monitoring together in one place, allowing users to make informed training decisions and track their progress over time.

---

## 1. Problem

Maintaining a healthy lifestyle requires consistency, proper planning, and the ability to monitor personal progress. However, many individuals face difficulties managing their fitness activities because their health information and workout records are scattered across different platforms.

Some of the major challenges include:

- **Scattered Fitness Data:** Weight, BMI, water intake, workout records, and fitness goals are often tracked separately.
- **Difficulty Choosing Workouts:** Individuals struggle to identify exercises that match their fitness goals, experience levels, available equipment, and available time.
- **Lack of Structured Planning:** Without a proper workout plan, maintaining consistency and following a fitness routine becomes difficult.
- **Limited Progress Monitoring:** Tracking improvements over time can be challenging without a centralized record of fitness activities.

There is a need for a unified platform that simplifies fitness planning, workout management, and personal health tracking.

## 2. Our Proposed Solution

We propose **Ascend**, an integrated Personal Fitness & Health Tracking Platform that connects fitness planning, workout execution, and progress monitoring.

Ascend transforms a user's personal fitness profile into a structured fitness experience through:

- Personalized exercise recommendations based on fitness goals, experience levels, muscle groups, and available equipment.
- Automatically generated workout routines with customizable durations, sets, and repetitions.
- Daily and weekly goal tracking to encourage consistency.
- Centralized monitoring of workouts, weight, BMI, and water intake.
- Progress analytics that help users understand their fitness journey.

Our primary objective is to provide a single platform where users can plan their workouts, maintain healthy habits, and monitor their development.

## 3. Target Audience

Ascend is designed for individuals who want to improve their physical fitness and maintain a healthier lifestyle.

**Primary Users – Members**
- Beginners starting their fitness journey.
- Individuals looking to lose weight or gain muscle.
- People who want to maintain a consistent workout routine.
- Fitness enthusiasts who want to monitor their performance and progress.
- Individuals who prefer personalized workout suggestions based on their available equipment and experience.

**Secondary Users – Administrators**
- Administrators responsible for maintaining and managing the exercise library.
- Individuals responsible for managing exercise information, instructions, difficulty levels, and equipment requirements.

## 4. Core Features

### 4.1 User Authentication & Profile Management
- Secure user registration and login.
- Persistent authenticated sessions.
- Personalized fitness profiles.
- Management of personal information, body measurements, and fitness preferences.
- Account settings and notification preferences.

### 4.2 Personalized Exercise Recommendations
- Exercise suggestions based on individual fitness goals.
- Filtering according to experience level, available equipment, and muscle groups.
- Rule-based exercise scoring and ranking.
- Explanations describing why a particular exercise is recommended.

### 4.3 Automatic Workout Generation
- Generate workout routines based on selected durations:
  - 15 minutes
  - 30 minutes
  - 45 minutes
- Automatically select suitable exercises.
- Display sets and repetitions for each exercise.
- Preview, customize, and save generated routines.

### 4.4 Exercise Library
- Centralized collection of exercises.
- Exercise instructions and descriptions.
- Targeted muscle groups.
- Difficulty levels and equipment requirements.
- Exercise search and filtering.
- Administrator-managed exercise information.

### 4.5 Workout Tracking & History
- Record completed workout sessions.
- Track workout duration.
- Maintain workout history.
- Estimate calories burned.
- Monitor weekly workout activity.

### 4.6 Weight & BMI Tracking
- Record and update body weight.
- Calculate BMI using height and weight.
- Maintain weight history.
- Visualize weight changes through progress charts.

### 4.7 Water Intake Tracking
- Set daily water intake targets.
- Record daily water consumption.
- Monitor progress toward hydration goals.

### 4.8 Progress Analytics Dashboard
- Centralized overview of fitness activities.
- Weekly workout statistics.
- Weight progress visualization.
- Daily water intake statistics.
- Goal completion statistics.
- Estimated calories burned.

## 5. User Workflow

Ascend follows a structured journey that guides users from initial profile creation to continuous fitness monitoring.

1. **Create a Fitness Profile:** Register an account and provide personal information, fitness preferences, experience level, and available equipment.
2. **Set Fitness Goals:** Define personal fitness objectives and establish daily or weekly targets.
3. **Receive Exercise Recommendations:** Explore personalized exercise suggestions based on individual preferences and fitness requirements.
4. **Generate a Workout Routine:** Select a preferred duration and generate a structured workout with suitable exercises, sets, and repetitions.
5. **Complete & Track Workouts:** Follow the generated routine, record completed sessions, and maintain workout history.
6. **Monitor Progress:** Review fitness statistics, weight changes, hydration records, and goal completion through the analytics dashboard.

## 6. Exclusive Feature – Goal Tracking

One of Ascend's key features is its dedicated **Goal Tracking System**, designed to help users establish measurable fitness objectives and monitor their progress consistently.

Unlike basic fitness tracking, which primarily records completed activities, Ascend allows users to define personal targets and track their progress toward achieving them.

### Key Capabilities

- **Custom Goal Creation:** Users can create personalized goals with a title, current value, target value, and measurement unit.
- **Daily & Weekly Goals:** Establish short-term objectives to encourage consistent fitness habits.
- **Progress Visualization:** Display progress using percentage-based progress indicators.
- **Completion Status:** Identify completed and pending goals.
- **Automatic Progress Synchronization:** Relevant activities, such as updating body weight, can automatically update corresponding fitness goal progress.
- **Goal Management:** Users can review, modify, and remove their personal goals.

For example, a user aiming to reduce their weight from 90 kg to 80 kg can monitor their progress as their recorded weight changes.

This feature encourages accountability, consistency, and measurable improvement throughout the user's fitness journey.

## 7. CRUD Operations

Ascend implements Create, Read, Update, and Delete (CRUD) operations to manage user information, fitness records, goals, and workout data.

| Operation | Description | Examples |
|---|---|---|
| **Create** | Add new records to the system. | Register account, create goals, log workouts, record water intake, add exercises. |
| **Read** | Retrieve and display existing information. | View profiles, exercise library, workout history, goals, and analytics. |
| **Update** | Modify previously stored information. | Update profile details, body measurements, fitness goals, and workout records. |
| **Delete** | Remove unwanted records. | Delete personal goals, workout records, and exercise entries. |

These operations ensure that users can manage their fitness information while administrators can maintain the exercise library.

## 8. API Endpoints

The following RESTful API endpoints represent the planned backend interface for Ascend.

### 8.1 Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/signup` | Register a new user. |
| POST | `/api/login` | Authenticate a user. |
| GET | `/api/me` | Retrieve the authenticated user's information. |
| POST | `/api/logout` | Log out the authenticated user. |

### 8.2 User Profile

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/profile` | Retrieve user profile information. |
| PUT | `/api/profile` | Update personal information and fitness preferences. |

### 8.3 Goal Management

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/goals` | Retrieve all user goals. |
| POST | `/api/goals` | Create a new fitness goal. |
| GET | `/api/goals/{id}` | Retrieve a specific goal. |
| PUT | `/api/goals/{id}` | Update an existing goal. |
| DELETE | `/api/goals/{id}` | Delete a goal. |

### 8.4 Exercise Library

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/exercises` | Retrieve available exercises. |
| GET | `/api/exercises/{id}` | Retrieve exercise details. |
| POST | `/api/exercises` | Add a new exercise (Admin). |
| PUT | `/api/exercises/{id}` | Update exercise information (Admin). |
| DELETE | `/api/exercises/{id}` | Remove an exercise (Admin). |

### 8.5 Workout Management

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/workouts` | Retrieve workout history. |
| POST | `/api/workouts` | Create or log a workout. |
| GET | `/api/workouts/{id}` | Retrieve workout details. |
| PUT | `/api/workouts/{id}` | Update workout information. |
| DELETE | `/api/workouts/{id}` | Delete a workout record. |
| POST | `/api/workouts/generate` | Generate a personalized workout routine. |

### 8.6 Health Tracking

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/weight` | Retrieve weight history. |
| POST | `/api/weight` | Record body weight. |
| PUT | `/api/weight/{id}` | Update a weight record. |
| DELETE | `/api/weight/{id}` | Delete a weight record. |
| GET | `/api/water` | Retrieve water intake records. |
| POST | `/api/water` | Log water consumption. |
| PUT | `/api/water/{id}` | Update a water intake record. |
| DELETE | `/api/water/{id}` | Delete a water intake record. |
| GET | `/api/bmi` | Calculate and retrieve BMI information. |

### 8.7 Analytics

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/analytics/dashboard` | Retrieve dashboard statistics. |
| GET | `/api/analytics/weekly` | Retrieve weekly fitness statistics. |
| GET | `/api/analytics/progress` | Retrieve fitness progress data. |

*Note: These endpoints describe the proposed Laravel API structure and may be adjusted during backend implementation.*

## 9. Technology Stack

Ascend follows a three-layer architecture consisting of the frontend, backend, and database.

### Frontend
- **React:** Builds reusable UI components and manages the application interface.
- **TypeScript:** Provides static typing and improves code maintainability.
- **Vite:** Handles frontend development, module bundling, and production builds.
- **Tailwind CSS:** Provides utility-first styling for a responsive and consistent interface.

### Backend
- **Laravel:** Handles server-side application logic, API routing, authentication, validation, and data processing.

### Database
- **PostgreSQL:** Stores user accounts, fitness profiles, goals, exercise information, workout records, and health tracking data.

### Rendering Method
- **Client-Side Rendering (CSR):** React renders the user interface in the browser and communicates with the backend through API requests.

## 10. Development Milestones

The development process follows a structured implementation approach to ensure that each component integrates properly with the overall platform.

| Phase | Milestone | Description |
|---|---|---|
| 01 | Accounts & Profile | Implement user registration, authentication, and personal fitness profiles. |
| 02 | Exercise Library | Develop the exercise database, exercise information, and administrative management. |
| 03 | Recommendations & Workout Generation | Implement rule-based exercise recommendations and automatic workout generation. |
| 04 | Tracking & History | Develop workout history, goal tracking, weight monitoring, and water intake tracking. |
| 05 | Dashboard & Testing | Integrate progress analytics, finalize the dashboard, and perform application testing. |

## 11. Team

| Name | Student ID | Role |
|---|---|---|
| **Tanin Tahsan** | 00724105101008 | Project Lead |
| **Soaib Saifee** | 00724105101016 | Frontend Developer |
| **Zayed Abdullah** | 00724105101025 | Backend Developer |

## 12. UI
https://www.figma.com/design/CQLh0yZJfIwyPFoGeZaeny/Ascend-%E2%80%94-Fitness---Health-Platform-UI?node-id=0-1&p=f&t=zMMGyt3amcSquuRH-0
