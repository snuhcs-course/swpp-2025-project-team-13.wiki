# Project: Foodigram

### Table of Contents
- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)
  - [2.1 System Architecture](#21-system-architecture)
    - [2.1.1 High-Level Architecture](#211-high-level-architecture)
  - [2.2 Class Diagrams and Data Models](#22-class-diagrams-and-data-models)
    - [2.2.1 Android Class Diagram](#221-frontend-class-diagram)
    - [2.2.2 Backend Class Diagram](#222-backend-class-diagram)
    - [2.2.3 DB Model](#223-db-model)
  - [2.3 Implementation Details(TBD)]
    - [2.3.1 Frontend(TBD)]
    - [2.3.2 Backend(TBD)]
    - [2.3.3 AI(TBD)]
- [3. Testing Plan(TBD)]
  - [3.1 Unit and Integration Testing(TBD)]
    - [3.1.1 Frontend Testing Plan(TBD)]
    - [3.1.2 Backend Testing Plan(TBD)]
  - [3.2 Acceptance Testing(TBD)]


# 1. Document Revision History
| Version | Date | Description |
| --- | --- | --- |
| Rev 1.0 | 2025-10-05 | Initial version |
| Rev 1.1 | 2025-10-19 | Updated DB model |

# 2. System Design
## 2.1 System Architecture
### 2.1.1 High-Level Architecture
![alt](https://github.com/user-attachments/assets/15d45887-7028-4292-9979-5bbc2d206367)

Our system architecture is divided into three main layers: Frontend, Backend, and External Services.

The Frontend is built with React Native, supporting both Android and iOS platforms. It manages the user interface and state using MobX, and communicates with the backend via RESTful API requests.

The Backend is implemented in Django, which handles all business logic and data processing. It interacts with a PostgreSQL database through ORM queries for secure and efficient data storage and retrieval.

The External Services layer integrates several third-party APIs to enhance system functionality. OpenAI’s API is used for AI-based suggestions and text generation, while AWS S3 is responsible for image and media storage. Additionally, external location and distance APIs (such as Google Maps and Naver Maps) are utilized to provide real-time geographical and distance data.

Overall, this architecture ensures a seamless flow of data between the mobile client, backend server, and AI/location services — providing users with intelligent, responsive, and location-aware experiences.

* * *

## 2.2. Class Diagrams and Data Models
### 2.2.1 Frontend Class Diagram

The following class diagram illustrates the architecture of our React Native frontend, which is structured around views, states, and services. The frontend primarily communicates with the backend through REST API requests, while managing user interactions and application states with MobX.

Each screen (such as Home, Feed, and Profile) is connected to corresponding stores that encapsulate observable states and computed values. These stores interact with service classes responsible for handling asynchronous API calls, including fetching recommendations, user feeds, and restaurant data.

This modular separation between the UI layer, state management, and API layer ensures high maintainability and scalability. Furthermore, the dependency flow — from components to stores and finally to API service modules — enforces unidirectional data flow, improving predictability and debugging efficiency.

![alt](https://github.com/user-attachments/assets/1f4b4f18-8ec0-4f52-9cb5-d7032a7c603d)

### 2.2.2 Backend Class Diagram

The backend follows a service-oriented Django architecture, composed of Views, Services, Serializers, and Models.

At the presentation layer, each ViewSet (e.g., RestaurantViewSet, RecommendationViewSet, UserViewSet) defines endpoints for RESTful communication with the frontend. These ViewSets delegate the business logic to corresponding Service classes such as RecommendationService, FeedService, and LocationService.

The Service layer is the core of the backend, orchestrating data retrieval and processing across various domains:

AIService integrates with external AI APIs (OpenAI) for food image recognition and recommendation reasoning.

LocationService communicates with map APIs (Google Maps, Naver Maps) to fetch nearby restaurants and compute distances.

FeedService aggregates personalized feeds and trending restaurant data.

RecommendationService generates tailored food and restaurant recommendations by analyzing user preferences, profiles, and contextual data.

The Model layer defines database entities including User, Profile, Bookmark, Record, Photo, Restaurant, and Recommendation.
Each model encapsulates relevant fields and behaviors (e.g., User.set_password(), Restaurant.calculate_distance(), Photo.analyze_with_ai()), with clear relational mappings to ensure efficient ORM queries via PostgreSQL.

This layered structure — View → Service → Model — promotes clean separation of concerns, making the system easy to extend and maintain. AI integration, location-based features, and personalized recommendation pipelines are all managed cohesively within this architecture.

![alt](https://github.com/user-attachments/assets/7ea026d5-45b2-4abe-8203-71da088e439b)

## 2.2.3 DB Model

### E-R Diagram

![Untitled](https://github.com/user-attachments/assets/247d90a1-dce4-4270-8f37-1782f549a089)


### Database Schema Overview

Our database architecture is designed to support a personalized food recommendation system based on user-provided preference information and food image records. The schema consists of four main domains:

#### 1. User Management Domain
- **User**: Extends Django's AbstractUser with additional fields (nickname, email uniqueness)
- **Profile**: Stores user bio and general preferences as JSON
- **UserPreference**: Captures taste preferences (spicy/sweet/salty levels), allergies, disliked ingredients, and favorite cuisines for personalized recommendations
- **UserGalleryImage**: Stores AI-analyzed food images from the user's gallery with embeddings for similarity search
- **UserScrap**: Manages user bookmarks/saves for restaurants

#### 2. Restaurant & Menu Domain
- **Restaurant**: Core restaurant information with geolocation data (latitude/longitude) and external source tracking
- **Menu**: Normalized menu items with vector embeddings for semantic search and recommendation
- **MenuCandidate**: Staging table for scraped menu data before merging into the main Menu table
- **RestaurantMenu**: Junction table managing many-to-many relationships between restaurants and menus

#### 3. Recommendation Domain
- **RecommendationResult**: Logs recommendation queries and results for analytics and caching
- **RecommendationRanking**: Detailed ranking information for each recommendation
- **EmbeddingCache**: Optimizes performance by caching computed vector embeddings for users, menus, images, and restaurants

#### 4. Key Design Decisions
- **Vector Embeddings**: JSON fields store high-dimensional vectors for semantic similarity search using ChromaDB and Korean sentence transformers
- **Flexible Schema**: JSON fields for preferences, embeddings, and recommendation contexts allow for easy iteration without schema migrations
- **Performance Optimization**: Strategic indexes on frequently queried fields (user_id, created_at, name) and unique constraints to prevent data duplication
- **External Integration**: `source` field in Restaurant table tracks external data sources (e.g., Naver Place IDs) for data synchronization

* * *
## 2.3. Implementation Details
(TBD)

### 3. Testing

### 3.1 Unit & Integration Testing

#### 3.1.1 Frontend Testing Plan (React Native + MST)

- **Scope**
  - Stores: recommendation logic, filters, pagination, error handling
  - UI: list rendering, empty/error states, navigation, permission prompts
  - Services: REST calls, retry/backoff, token refresh

- **Tooling**
  - Jest + React Native Testing Library (unit/UI)
  - MSW (mock REST)
  - Detox (optional E2E on Android emulator)

- **Dependencies**
```bash
# Unit/UI
npm i -D jest @testing-library/react-native @testing-library/jest-native \
         msw whatwg-fetch ts-jest @types/jest
# E2E (optional)
npm i -D detox mocha

  ### Project Scripts (`package.json`)

```json
{
  "scripts": {
    "test": "jest --coverage",
    "test:watch": "jest --watch",
    "test:e2e:build": "detox build -c android.emu.debug",
    "test:e2e": "detox test -c android.emu.debug -w 1"
  },
  "jest": {
    "preset": "react-native",
    "setupFilesAfterEnv": [
      "@testing-library/jest-native/extend-expect",
      "<rootDir>/tests/setupTests.ts"
    ]
  }
}
```

### MSW Setup (`tests/setupTests.ts`)

```ts
import 'whatwg-fetch';
import { server } from './msw/server';

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

### Run

```bash
npm test
# (optional E2E)
npm run test:e2e:build && npm run test:e2e
```

### Result (example)

- Passed **42** unit/UI tests, **4** E2E scenarios on **Pixel 7a (API 35)**
- Screenshot: `rn_test_summary.png`

---

## 3.1.2 Backend Testing Plan (Django + DRF)

### Scope
- Services: `RecommendationService`, `FeedService`, `LocationService`, `AIService`
- API: auth/permissions, validation, pagination, error responses
- ORM: indexing, N+1 guard, transactions

### Tooling
- `pytest`, `pytest-django`, `pytest-cov`, `factory_boy`, `freezegun`, `responses` (HTTP mocks), `moto` (S3)

### Project Structure
```
/foodigram-api
  |-- manage.py
  |-- foodigram/
  |-- apps/
  |   |-- recommendation/
  |   |   |-- services.py
  |   |   |-- views.py
  |   |   |-- tests/
  |   |       |-- test_services.py
  |   |       |-- test_views.py
  |   |-- users/
  |-- tests/
      |-- conftest.py
```

### Run

```bash
pytest --ds=foodigram.settings --cov=apps --cov-report=term-missing
```

### Result (example)

- **128** tests passed · Coverage **82%**
- Coverage report: `backend_coverage.txt`

---

## 3.2 Acceptance Testing

### Quick Recommendation
- **Given** the user has recent history and location permission,  
- **When** the user taps **“Today’s Recommendation”**,  
- **Then** the app shows **three** options excluding recently consumed items, considering weather and dietary balance.

### Filter by Restaurant Category
- **Given** a mixed restaurant list,  
- **When** the user applies the **“Salad/Healthy”** filter,  
- **Then** only matching restaurants remain visible.

### Friend-Based Recommendations
- **Given** connected friends with positive ratings,  
- **When** browsing recommendations,  
- **Then** items liked by friends are highlighted with badges.

### Upload Food Photo with AI Tagging
- **Given** gallery permission and a selected photo,  
- **When** the user uploads it,  
- **Then** the image is stored (S3 mock) and **AI tags** appear on the record detail.

### UAT Result (example)
- **4/4** scenarios passed on Android Emulator (API 35)  
- Document: `UAT_Foodigram_Iteration2.pdf` · Screenshots: `uat_flow_1~4.png`

---

## 3.3 Test Data & Mocks
- **OpenAI/Embeddings**: fixed JSON fixtures for image tags and similarity vectors  
- **Maps/Naver Place**: canned responses (near/far/closed, rate-limit error)  
- **S3**: presigned URL flow with **moto**  
- **Time/Weather**: `freezegun` for time freeze, weather fixtures per scenario

---

## 3.4 CI Pipeline (GitHub Actions)

```yaml
jobs:
  frontend-tests:
    steps:
      - run: npm ci
      - run: npm test -- --ci
  backend-tests:
    steps:
      - run: pip install -r requirements-dev.txt
      - run: pytest --cov
  uat-smoke:
    steps:
      - run: echo "start Android emulator (API 35)"
      - run: npm run test:e2e
  gate:
    steps:
      - run: echo "verify coverage ≥ FE 60% / BE 70% & all jobs green"
```

### Exit Criteria (Iteration-2)
- FE coverage ≥ **60%**, BE coverage ≥ **70%**  
- UAT smoke **100% pass**  
- Recommendation API p95 **< 400 ms** (external APIs mocked)






