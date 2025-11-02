# Project: Foodigram

### Table of Contents
- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)
  - [2.1 System Architecture](#21-system-architecture)
    - [2.1.1 High-Level Architecture](#211-high-level-architecture)
  - [2.2 Class Diagrams and Data Models](#22-class-diagrams-and-data-models)
    - [2.2.1 Frontend Class Diagram](#221-frontend-class-diagram)
    - [2.2.2 Backend Class Diagram](#222-backend-class-diagram)
    - [2.2.3 DB Model](#223-db-model)
  - [2.3 Implementation Details](#23-implementation-details)
    - [2.3.1 Frontend Implementation](#231-frontend-implementation)
    - [2.3.2 Backend Implementation](#232-backend-implementation)
    - [2.3.3 AI Implementation](#233-ai-implementation)
  - [2.4 Development Workflow](#24-development-workflow)
  - [2.5 API Architecture](#25-api-architecture)
- [3. Testing Plan](#3-testing-plan)
  - [3.1 Unit and Integration Testing](#31-unit-and-integration-testing)
    - [3.1.1 Frontend Testing Plan](#311-frontend-testing-plan)
    - [3.1.2 Backend Testing Plan](#312-backend-testing-plan)
  - [3.2 Acceptance Testing](#32-acceptance-testing)
- [4. Deployment Strategy](#4-deployment-strategy)
- [5. Security Considerations](#5-security-considerations)
- [6. Future Enhancements](#6-future-enhancements)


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
## 2.3 Implementation Details

### 2.3.1 Frontend Implementation

#### Technology Stack
- **Framework**: React Native with Expo (~51.0.8)
- **Language**: TypeScript (~5.3.3)
- **State Management**: MobX State Tree (5.3.0)
- **Navigation**: React Navigation v6
- **UI Components**: Custom component library with theme system
- **HTTP Client**: Apisauce (3.0.1) — wrapper around Axios
- **Image Processing**: TensorFlow.js (4.22.0) + TensorFlow Lite for on-device AI

#### Key Features Implementation

**Onboarding System**
- 4-step preference collection funnel (taste levels, allergies, dislikes, favorite cuisines)
- Progress indicator with skip option
- Local validation before API submission
- Automatic profile creation upon completion

**Gallery Integration**
- Permission handling using `expo-media-library`
- On-device food image classification using TensorFlow Lite MobileNet model
- Batch processing with progress feedback
- AWS S3 integration for image storage
- Background processing to avoid UI blocking

**Restaurant Scrap System**
- Toggle-based scrap functionality
- Optimistic UI updates with rollback on error
- Local cache for quick access
- Sync with backend on network availability

**Recommendation UI**
- Swipeable card interface
- Real-time preference filtering
- Lazy loading for performance
- Pull-to-refresh for new recommendations

---

### 2.3.2 Backend Implementation

#### Technology Stack
- **Framework**: Django 5.2+ with Django REST Framework
- **Database**: SQLite (development)
- **Vector Database**: ChromaDB for semantic search
- **Embeddings**: SentenceTransformers (`jhgan/ko-sbert-sts`) for Korean text
- **Package Management**: UV for dependency management
- **API**: RESTful with session-based authentication

#### Key Modules

**Recommendation System** (`recommendation_system/`)
- **Document Templates**: Converts restaurant/menu data into Korean text for embedding
- **Embedding Service**: Generates 768-dimensional vectors using ko-sbert-sts model
- **Hybrid Scoring**: Combines text similarity, popularity, distance, price, and penalties
- **MMR Reranking**: Ensures diversity in recommendations using Maximal Marginal Relevance
- **Caching Layer**: `EmbeddingCache` table for performance optimization

**User Management** (`users/`)
- Custom User model extending `AbstractUser`
- `UserPreference` for onboarding data
- `UserGalleryImage` for food photo analysis
- `UserScrap` for bookmarked restaurants
- Service layer pattern for business logic

**Restaurant & Menu** (`restaurant/`, `menu/`)
- `MenuCandidate` staging table for scraped data
- Menu normalization and embedding generation
- `RestaurantMenu` junction table for many-to-many relationships
- Management commands for data import

#### API Endpoints

**Authentication**
- `POST /api/v1/auth/login/` — User login
- `POST /api/v1/auth/logout/` — User logout
- `POST /api/v1/auth/register/` — User registration

**Onboarding**
- `GET /api/v1/onboarding/` — Retrieve user preferences
- `POST /api/v1/onboarding/` — Save/update preferences

**Gallery**
- `GET /api/v1/photos/` — List user's food photos
- `POST /api/v1/photos/` — Upload food photo

**Scrap**
- `GET /api/v1/scraps/` — List user's scraps
- `POST /api/v1/scraps/` — Add scrap
- `POST /api/v1/scraps/toggle/` — Toggle scrap status
- `DELETE /api/v1/scraps/{id}/` — Remove scrap

**Recommendation**
- `POST /api/v1/recommendation/recommend/menu/` — Get menu recommendations
- `POST /api/v1/recommendation/recommend/place/` — Get restaurant recommendations
- `GET /api/v1/recommendation/health/` — Health check

---

### 2.3.3 AI Implementation

#### On-Device Image Classification (Frontend)
- **Model**: MobileNetV2 via TensorFlow.js
- **Purpose**: Filter food images from gallery
- **Processing**: Client-side to preserve privacy
- **Performance**: ~2 seconds per image

#### Semantic Search (Backend)
- **Model**: `jhgan/ko-sbert-sts` (Korean Sentence-BERT)
- **Vector Dimension**: 768
- **Database**: ChromaDB with HNSW indexing
- **Query Speed**: < 500ms for similarity search

#### Recommendation Algorithm

**Final Score calculation**
```text
Final Score = w1 * TextSimilarity 
            + w2 * PopularityScore 
            + w3 * DistanceScore 
            + w4 * PriceScore 
            + w5 * PenaltyScore 
            + w6 * FreshnessScore
```

Where:
- **TextSimilarity**: Cosine similarity from ChromaDB (0–1)
- **PopularityScore**: Normalized (rating * log(reviews + 1))
- **DistanceScore**: Inverse distance with max threshold
- **PriceScore**: Match with user budget range
- **PenaltyScore**: Allergy/dislike filtering (0 or −∞)
- **FreshnessScore**: Image availability + review count

---

## 2.4 Development Workflow

### Version Control Strategy
- **Main Branch**: `main` — production-ready code
- **Development Branch**: `develop` — integration branch
- **Feature Branches**: `feature/*` — individual features
- **Hotfix Branches**: `hotfix/*` — urgent fixes

### Branch Workflow
1. Create feature branch from `develop`
2. Implement and test feature
3. Submit Pull Request to `develop`
4. Code review by at least one team member
5. Merge after approval
6. Delete feature branch

### Commit Convention
**Format**: `<type>: <subject>`

**Types**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `chore`: Maintenance
- `refactor`: Code refactoring
- `test`: Testing

### Code Review Process
1. Self-review before submitting PR
2. Peer review within 24 hours
3. Run linter and type checker
4. Test critical paths
5. Resolve all comments before merge

### CI/CD Pipeline
- Automatic linting on PR
- Type checking with TypeScript/Pyright
- Unit test execution
- Build verification

---

## 2.5 API Architecture

### REST API Design Principles
- Resource-based URLs
- HTTP methods for CRUD operations
- JSON request/response format
- Consistent error response structure

### Authentication
- Session-based authentication
- CSRF token protection for state-changing operations
- Cookie-based session management

### Request/Response Format

**Success Response**
```json
{
  "success": true,
  "data": { },
  "message": "Operation successful"
}
```

**Error Response**
```json
{
  "success": false,
  "error": "Error message",
  "code": "ERROR_CODE"
}
```

### API Versioning
- URL-based versioning: `/api/v1/`
- Backward compatibility maintained for one version

### Rate Limiting
- 100 requests per minute per user
- 1000 requests per day per user
- Exponential backoff for exceeded limits

### CORS Configuration
- **Allowed origins**: Frontend domains
- **Credentials**: `true` (for cookies)
- **Allowed methods**: `GET, POST, PUT, PATCH, DELETE`
- **Allowed headers**: `Content-Type, X-CSRFToken`

---

## 3. Testing Plan

### 3.1 Unit and Integration Testing

#### 3.1.1 Frontend Testing Plan

**Testing Framework**
- Jest for unit testing
- React Native Testing Library for component testing
- Maestro for E2E testing

**Test Coverage Goals**
- Unit tests: > 70%
- Integration tests: > 50%
- E2E tests: Critical user flows

**Test Cases**

**Onboarding Flow**
- ✓ Step navigation (forward/backward)
- ✓ Data validation (taste levels 0–10)
- ✓ Skip functionality
- ✓ API submission success/failure
- ✓ Error handling and retry

**Gallery Integration**
- ✓ Permission request flow
- ✓ Image filtering (food vs non-food)
- ✓ Batch upload progress
- ✓ Upload failure recovery
- ✓ Image display in profile

**Scrap Functionality**
- ✓ Toggle scrap on/off
- ✓ Optimistic UI updates
- ✓ Sync with backend
- ✓ Conflict resolution

**Recommendation UI**
- ✓ Card rendering
- ✓ Swipe gestures
- ✓ Refresh functionality
- ✓ Filter application

** Testing Result **
<img width="833" height="601" alt="image" src="https://github.com/user-attachments/assets/72d64c4e-289d-46de-8945-5906bbcbc881" />

---

#### 3.1.2 Backend Testing Plan

**Testing Framework**
- Django `TestCase` for unit tests
- DRF `APITestCase` for API tests
- `pytest` for advanced testing

**Test Coverage Goals**
- Models: > 80%
- Views/API: > 70%
- Services: > 80%

**Test Cases**

**Authentication**
- ✓ User registration
- ✓ Login/logout
- ✓ Session management
- ✓ Permission checks

**Onboarding API**
- ✓ Preference creation
- ✓ Preference update
- ✓ Data validation
- ✓ Missing fields handling

**Recommendation System**
- ✓ Vector embedding generation
- ✓ Similarity search accuracy
- ✓ Hybrid scoring calculation
- ✓ MMR reranking diversity
- ✓ Cache hit/miss behavior

**Scrap API**
- ✓ Create scrap
- ✓ Delete scrap
- ✓ Toggle functionality
- ✓ Duplicate prevention

**Restaurant Data Import**
- ✓ JSON parsing
- ✓ `MenuCandidate` creation
- ✓ Menu normalization
- ✓ Embedding generation

** Testing Result **
<img width="838" height="762" alt="KakaoTalk_Photo_2025-11-02-23-03-57" src="https://github.com/user-attachments/assets/f9703cef-f0e5-4c08-b604-33005f142b66" />

---

### 3.2 Acceptance Testing

#### Test Scenarios

**Scenario 1: New User Onboarding**
1. User opens app for first time
2. Completes 4-step onboarding
3. Grants gallery permission
4. System analyzes food photos
5. User receives first recommendations

**Expected**: Recommendations match stated preferences

**Scenario 2: Restaurant Discovery**
1. User views recommendation list
2. Taps on restaurant card
3. Views restaurant details
4. Scraps restaurant for later
5. Checks scrap in profile tab

**Expected**: Scrap appears in profile, can be removed

**Scenario 3: Preference Update**
1. User navigates to profile
2. Edits taste preferences
3. Changes allergies list
4. Saves changes
5. Returns to recommendation tab

**Expected**: New recommendations reflect updated preferences

**Scenario 4: Gallery Sync**
1. User takes food photos
2. Grants gallery access
3. App processes new images
4. Food images appear in profile
5. Recommendations improve over time

**Expected**: AI correctly identifies food, recommendations become more accurate

#### Acceptance Criteria
- All critical paths complete without errors
- Response time < 3 seconds for recommendations
- Image processing < 2 seconds per photo
- UI remains responsive during background tasks
- Data persists across app restarts

---

## 4. Deployment Strategy

### Development Environment
- Local SQLite database
- Django development server
- Expo development client
- AWS S3 (dev bucket)

### Production Environment (Future)
- PostgreSQL database
- Gunicorn + Nginx
- Expo Application Services (EAS)
- AWS S3 (production bucket)
- CloudFront CDN

### Monitoring
- Backend: Django logging + error tracking
- Frontend: Error boundary + crash reporting
- Performance: Response time monitoring
- Usage: Analytics for user behavior

---

## 5. Security Considerations

### Authentication & Authorization
- Password hashing with Django’s PBKDF2
- CSRF protection for state-changing operations
- Session expiration after 2 weeks
- HttpOnly cookies to prevent XSS

### Data Protection
- Gallery images processed locally first
- Only embeddings sent to server
- User data encrypted at rest (production)
- HTTPS for all API communication

### Input Validation
- Server-side validation for all inputs
- SQL injection prevention via ORM
- XSS prevention via template escaping
- Rate limiting to prevent abuse

---

## 6. Future Enhancements

### Planned Features
- Social feed with friend activities
- Real-time location-based recommendations
- AR menu visualization
- Multi-language support beyond Korean
- Voice-based queries
- Collaborative filtering recommendations

### Technical Improvements
- PostgreSQL migration for production
- Redis caching layer
- Elasticsearch for full-text search
- Kubernetes deployment
- CI/CD pipeline automation
- A/B testing framework



