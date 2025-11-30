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
    - [3.1.3 Integration Testing Plan](#313-integration-testing-plan)
  - [3.2 Acceptance Testing](#32-acceptance-testing)
- [4. Deployment Strategy](#4-deployment-strategy)
- [5. Security Considerations](#5-security-considerations)
- [6. Future Enhancements](#6-future-enhancements)


# 1. Document Revision History
| Version | Date | Description |
| --- | --- | --- |
| Rev 1.0 | 2025-10-05 | Initial version |
| Rev 1.1 | 2025-10-19 | Updated DB model |
| Rev 1.2 | 2025-11-16 | Add server side AI image processing |
| Rev 1.3 | 2025-11-30 | Add scrap-based recommendation, RL scoring, NLP intent extraction |

# 2. System Design
## 2.1 System Architecture
### 2.1.1 High-Level Architecture
![alt](https://github.com/user-attachments/assets/15d45887-7028-4292-9979-5bbc2d206367)

Our system architecture is divided into three main layers: Frontend, Backend, and External Services.

The Frontend is built with React Native, supporting both Android and iOS platforms. It manages the user interface and state using MobX, and communicates with the backend via RESTful API requests.

The Backend is implemented in Django 5.2.6+, which handles all business logic and data processing. It interacts with a PostgreSQL database (with Docker setup for local development) through ORM queries for secure and efficient data storage and retrieval.

The External Services layer integrates several third-party APIs to enhance system functionality. AWS S3 is responsible for image and media storage. AWS Cognito handles user authentication. Additionally, external location and distance APIs (such as Naver Place API) are utilized to provide real-time geographical and distance data. The system uses ChromaDB for vector search and CLIP models for image analysis on the server side.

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
- **UserPreference**: Captures taste preferences (spicy/sweet/salty levels), allergies, disliked ingredients, and favorite cuisines for personalized recommendations. Also stores:
  - `rl_weight_vector`: Reinforcement Learning weights for personalized scoring (7 dimensions)
  - `exploration_preference`: User's preference for new vs familiar foods (0-5)

- **UserInteraction**: Logs user interactions for RL-based recommendation tuning:
  - Interaction types: view, click, scrap, hide
  - Reward values for each interaction
  - Context query for search-based interactions

- **RLWeightHistory**: Tracks changes to user's RL weight vectors over time for analysis

- **UserGalleryImage**: Stores AI-analyzed food images from the user's gallery with embeddings for similarity search. Includes:
  - Primary AI label (from CLIP + foodlist.json)
  - Alternative labels (top 5 with confidence)
  - Label confidence score
  - Manual edit tracking
  - 768-dim embeddings for semantic search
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
- **MenuReasonFeatures**: Stores computed reason features for each menu recommendation:
  - Semantic similarity, image similarity, category match score
  - Taste alignment, query alignment, temporal fit score
  - Distance score, popularity score
  - Allergy/dislike penalties
  - Generated explanation text and reason keys

- **MenuExternalMapping** / **RestaurantExternalMapping**: Junction tables linking internal Menu/Restaurant IDs to external UUIDs from PostgreSQL data source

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
- **Image Processing**: ML Kit Image Labeling (@infinitered/react-native-mlkit-image-labeling) for on-device food/non-food classification
- **Storage**: AWS Amplify Storage for S3 integration
- **Media Library**: Expo MediaLibrary for gallery access

#### Key Features Implementation

**Onboarding System**
- 4-step preference collection funnel (taste levels, allergies, dislikes, favorite cuisines)
- Progress indicator with skip option
- Local validation before API submission
- Automatic profile creation upon completion

**Gallery Integration**
- Permission handling using `expo-media-library` with granular permissions
- On-device food image classification using ML Kit Image Labeling with custom TensorFlow Lite model (foodNonFood)
- Batch processing with progress feedback
- AWS S3 integration via AWS Amplify Storage for image storage
- Background processing to avoid UI blocking
- Server-side CLIP + foodlist.json matching for detailed food labeling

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
- **Framework**: Django 5.2.6+ with Django REST Framework
- **Database**: PostgreSQL (with Docker setup for local development)
- **Vector Database**: ChromaDB for semantic search
- **Embeddings**: SentenceTransformers (`jhgan/ko-sbert-sts`) for Korean text
- **Image Analysis**: CLIP models + foodlist.json matching for food labeling
- **Package Management**: UV for dependency management
- **API**: RESTful with session-based authentication (Django sessions)

#### Key Modules

**Recommendation System** (`recommendation_system/`)
- **Document Templates**: Converts restaurant/menu data into Korean text for embedding
- **Embedding Service**: Generates 768-dimensional vectors using ko-sbert-sts model
- **Hybrid Scoring**: Combines text similarity, popularity, distance, price, and penalties
- **MMR Reranking**: Ensures diversity in recommendations using Maximal Marginal Relevance
- **Caching Layer**: `EmbeddingCache` table for performance optimization
- **NLP Intent Extractor** (`nlp_intent_extractor.py`): Extracts structured intents from natural language queries (categories, tastes, textures, avoid items)
- **Explanation Generator** (`explanation_generator.py`): Generates human-readable recommendation reasons using GPT
- **RL Scoring** (`rl_scoring.py`): Reinforcement Learning-based scoring with per-user weight vectors
- **Scoring Strategy** (`scoring_strategy.py`): Strategy pattern for flexible scoring algorithm selection
- **Unified Embeddings** (`unified_embeddings.py`): Unified pipeline for menu/user embedding generation
- **Scrap-based Preference Derivation**: Analyzes user's scrapped restaurants to derive preferred categories
- **Gallery Exploration Analysis**: Computes exploration preference from gallery image category diversity

**User Management** (`users/`)
- Custom User model extending `AbstractUser`
- `UserPreference` for onboarding data (spicy/sweet/salty levels, allergies, dislikes, favorite cuisines)
- `UserGalleryImage` for food photo analysis with:
  - CLIP-based labeling with alternatives and confidence scores
  - Manual label editing support
  - 768-dim embeddings for semantic search
- `UserScrap` for bookmarked restaurants
- Service layer pattern for business logic

**Restaurant & Menu** (`restaurant/`, `menu/`)
- `MenuCandidate` staging table for scraped data
- Menu normalization and embedding generation
- `RestaurantMenu` junction table for many-to-many relationships
- Management commands for data import

#### API Endpoints

**Authentication**
- `POST /api/v1/auth/login/` — User login (session-based)
- `POST /api/v1/auth/logout/` — User logout
- `POST /api/v1/auth/register/` — User registration
- `GET /api/v1/auth/csrf/` — Get CSRF token

**User Management**
- `GET /api/v1/me/` — Get current user profile
- `GET /api/v1/users/` — List users
- `GET /api/v1/users/{id}/` — Get user details
- `GET /api/v1/suggestions/` — Get user suggestions (for follow)
- `POST /api/v1/follows/` — Follow/unfollow users

**Onboarding**
- `GET /api/v1/onboarding/` — Retrieve user preferences
- `POST /api/v1/onboarding/` — Save/update preferences

**Gallery (Photos)**
- `GET /api/v1/photos/` — List user's food photos
- `POST /api/v1/photos/` — Upload food photo (with image bytes, S3 URL, local URI)
  - Server performs CLIP + foodlist.json matching
  - Returns AI label, alternatives, confidence score, and embedding

**Scrap**
- `GET /api/v1/scraps/` — List user's scraps
- `POST /api/v1/scraps/` — Add scrap
- `POST /api/v1/scraps/toggle/` — Toggle scrap status (recommended)
- `DELETE /api/v1/scraps/{id}/` — Remove scrap

**Restaurant**
- `GET /api/v1/restaurants/` — List restaurants
- `GET /api/v1/restaurants/{id}/` — Get restaurant details

**Recommendation**
- `POST /api/v1/recommendation/recommend/menu/` — Get menu recommendations
- `POST /api/v1/recommendation/recommend/place/` — Get restaurant recommendations
- `GET /api/v1/recommendation/health/` — Health check

**Interactions (RL Logging)**
- `POST /api/v1/interactions/log_click/` — Log menu click interaction
- `POST /api/v1/interactions/log_scrap/` — Log scrap interaction
- `POST /api/v1/interactions/log_hide/` — Log hide interaction

**Health**
- `GET /api/v1/health/` — General health check endpoint

---

### 2.3.3 AI Implementation

#### On-Device Image Classification (Frontend)
- **Model**: Custom TensorFlow Lite model (foodNonFood) via ML Kit Image Labeling
- **Library**: @infinitered/react-native-mlkit-image-labeling
- **Purpose**: Filter food images from gallery before upload
- **Processing**: Client-side to preserve privacy and save bandwidth
- **Performance**: ~2 seconds per image
- **Output**: Binary classification (food/non-food)

#### Semantic Search (Backend)
- **Model**: `jhgan/ko-sbert-sts` (Korean Sentence-BERT)
- **Vector Dimension**: 768
- **Database**: ChromaDB with HNSW indexing
- **Query Speed**: < 500ms for similarity search
- **Usage**: Menu/restaurant embeddings and user gallery image embeddings

#### Server-Side Image Analysis (Backend)
- **Model**: CLIP models + foodlist.json matching
- **Purpose**: Detailed food labeling for uploaded images
- **Output**: 
  - Primary label (best match)
  - Top 5 alternative labels with confidence scores
  - Overall confidence score (0.0-1.0)
- **Integration**: Used in `upload_user_photo` service function

#### NLP Intent Extraction (Backend)

- **Module**: `recommendation_system/nlp_intent_extractor.py`
- **Purpose**: Extract structured intent from natural language food queries
- **Output**:
  - Categories (e.g., ['한식', '국밥'])
  - Preferred tastes (e.g., ['매운맛', '얼큰한'])
  - Avoid tastes (e.g., ['느끼한'])
  - Texture preferences (e.g., ['국물'])
- **Integration**: Enhanced preferences merged with user's onboarding data

#### Explanation Generation (Backend)

- **Module**: `recommendation_system/explanation_generator.py`
- **Model**: GPT-based generation
- **Purpose**: Generate human-readable recommendation reasons in Korean
- **Output**: Natural language explanation (e.g., "매운맛을 좋아하시는 분께 딱 맞는 얼큰한 순대국밥이에요!")
- **Features**:
  - Reason feature calculation (semantic similarity, category match, taste alignment)
  - Stored in `MenuReasonFeatures` for analytics

#### Reinforcement Learning Scoring (Backend)

- **Module**: `recommendation_system/rl_scoring.py`
- **Purpose**: Personalize scoring weights based on user interactions
- **Weight Dimensions** (7 total):
  - Text similarity weight
  - Popularity weight
  - Distance weight
  - Price weight
  - Category match weight
  - Freshness weight
  - Diversity weight
- **Learning**: Weights updated based on user interactions (click, scrap, hide)
- **Storage**: `UserPreference.rl_weight_vector` (JSON array)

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
#### Personalization Enhancements

**Scrap-based Category Derivation**
- Analyzes user's scrapped restaurants to extract preferred categories
- Maps Restaurant → DbRestaurant (via source/external_id) → category_normalized
- Top-k categories (default k=3) merged with onboarding preferences

**Gallery-based Exploration Preference**
- Calculates category diversity entropy from user's gallery images
- Formula: `exploration_score = 5.0 * (entropy / max_entropy)`
- Requires minimum 10 images for reliable calculation
- Overrides onboarding exploration_preference when available

**RL Weight Integration**
- Per-user weight vector from `UserPreference.rl_weight_vector`
- Weights applied via `ScoringWeights.from_list()` in Strategy pattern
- Default weights used if RL weights not yet learned

**Query Intent Enhancement**
- Natural language queries processed by NLP Intent Extractor
- Extracted intents merged with user preferences
- Context embedding created for semantic matching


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

### 3.1.1 Frontend Testing Plan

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
- ✓ Permission request flow (granular permissions)
- ✓ Image filtering (food vs non-food) using ML Kit
- ✓ Batch upload progress
- ✓ Upload failure recovery
- ✓ Image display in profile with AI labels
- ✓ Label editing functionality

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

**Testing Result**

<img width="833" height="601" alt="image" src="https://github.com/user-attachments/assets/72d64c4e-289d-46de-8945-5906bbcbc881" />

---

### 3.1.2 Backend Testing Plan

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
- ✓ Vector embedding generation (user profiles, menus, gallery images)
- ✓ Similarity search accuracy (ChromaDB)
- ✓ Hybrid scoring calculation (text similarity, popularity, distance, price, penalties)
- ✓ MMR reranking diversity (λ=0.7)
- ✓ Cache hit/miss behavior (EmbeddingCache model)
- ✓ User profile generation from preferences and gallery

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

**Testing Result**

<img width="617" height="737" alt="KakaoTalk_Photo_2025-11-02-23-09-11" src="https://github.com/user-attachments/assets/29c9c626-008a-4d24-8f7d-0a1512417cba" />

---

### 3.1.3 Integration Testing Plan

Integration tests verify whether different parts of the application work together correctly. They test the app as a whole, including user flows and feature interactions. As they require real devices or emulators (for E2E tests), they are excluded from the CI process, and will be run locally.

---

## Architecture

### Test Framework Stack

| Layer | Framework | Description |
|-------|-----------|-------------|
| **App E2E Tests** | Maestro | YAML-based mobile UI testing framework |
| **Backend API Tests** | Django Test Framework | Python-based API integration testing |
| **Test Orchestration** | PowerShell / Shell scripts | Local execution automation |

### Modular Design

- **Separation of Concerns**: Each test scenario is in its own file
- **Shared Utilities**: Common functions in `helpers/common.yaml` (Maestro) and shared fixtures (Django)
- **Test Orchestration**: `run_integration_tests.ps1` / `.sh` coordinates all tests
- **Maintainability**: Easy to add, modify, or remove individual tests

---

## File Structure

```
app/
├── .maestro/
│   ├── config.yaml                           # Maestro configuration
│   ├── README.md                             # E2E test documentation
│   └── flows/
│       ├── helpers/
│       │   └── common.yaml                   # Shared utilities (login helper)
│       ├── 01_onboarding/
│       │   ├── signup_flow.yaml              # ON-01: Sign Up Success
│       │   ├── location_permission.yaml      # ON-02, ON-03: Location Permission
│       │   ├── gallery_permission.yaml       # ON-04: Gallery Sync Permission
│       │   └── taste_profile.yaml            # ON-05~09: Taste Profile Setup
│       ├── 02_album/
│       │   ├── sync_gallery.yaml             # AL-01: Sync Gallery
│       │   ├── label_toggle.yaml             # AL-02: Toggle Food Labels
│       │   ├── category_edit.yaml            # AL-03, AL-04: Edit/Search Category
│       │   └── delete_photos.yaml            # AL-05: Multi-select Delete
│       ├── 03_recommendation/
│       │   ├── load_recommendations.yaml     # REC-01: Load Initial Recommendations
│       │   ├── pull_refresh.yaml             # REC-02: Pull to Refresh
│       │   ├── infinite_scroll.yaml          # REC-03: Infinite Scroll
│       │   └── taste_search.yaml             # REC-04~06: Taste Search
│       └── 04_scrap/
│           ├── scrap_toggle.yaml             # SC-01, SC-03: Scrap/Unscrap Toggle
│           ├── view_scraps.yaml              # SC-02, SC-04: View Scrap List
│           └── delete_scrap.yaml             # SC-05: Delete from Scraps
server/
├── integration_tests/
│   ├── __init__.py
│   ├── README.md                             # Backend test documentation
│   ├── test_onboarding_flow.py               # Onboarding API tests (4 test classes)
│   ├── test_recommendation_flow.py           # Recommendation API tests (4 test classes)
│   └── test_scrap_flow.py                    # Scrap API tests (5 test classes)
```

---

## Backend API Integration Test Scenarios

### Test File: `test_onboarding_flow.py`

#### Integration 1: Complete Registration to Onboarding Flow

**Class**: `OnboardingFlowIntegrationTest`

| Test | Description |
|------|-------------|
| `test_complete_registration_to_onboarding_flow` | Register → Login → Set Preferences → Verify |
| `test_onboarding_update_preferences` | Create prefs → Update prefs → Verify changes |
| `test_onboarding_validation` | Invalid data type handling |
| `test_get_onboarding_status` | 404 when no prefs, 200 with data |

**Test Flow (Registration to Onboarding):**
1. POST `/api/v1/auth/register/` - Create new user
2. POST `/api/v1/auth/login/` - Authenticate user
3. POST `/api/v1/onboarding/` - Set taste preferences (spicy, sweet, salty levels, allergies, cuisines)
4. GET `/api/v1/onboarding/` - Verify preferences saved
5. GET `/api/v1/me/` - Verify user profile

#### Integration 2: Registration Validation

**Class**: `RegistrationValidationTest`

| Test | Description |
|------|-------------|
| `test_registration_duplicate_username` | Duplicate username → 400 |
| `test_registration_short_password` | Short password → 400 |
| `test_registration_missing_fields` | Missing email → 400 |

---

### Test File: `test_recommendation_flow.py`

#### Integration 3: Recommendation with User Preferences

**Class**: `RecommendationFlowIntegrationTest`

| Test | Description |
|------|-------------|
| `test_recommendation_with_user_preferences` | Auth user with prefs → Get personalized recommendations |
| `test_recommendation_requires_authentication` | No auth → 401 |
| `test_recommendation_requires_location` | No location → 400 |
| `test_recommendation_with_query_text` | Text search query ("가성비 순대국밥") |

**Test Flow:**
1. Create user with preferences (spicy_level=8, allergies=['땅콩', '새우'])
2. POST `/api/v1/recommendation/recommend/menu/` with `user_location`
3. Verify personalized results based on preferences

#### Integration 4: Photo Upload and Labeling

**Class**: `PhotoUploadIntegrationTest`

| Test | Description |
|------|-------------|
| `test_photo_upload_creates_gallery_image` | Upload → Verify `UserGalleryImage` created |
| `test_photo_list_returns_user_photos_only` | User isolation check |
| `test_photo_upload_with_label` | Upload → Update label via `update_label` action |

**Test Flow:**
1. POST `/api/v1/photos/` with `photo_url`, `local_uri`
2. PATCH `/api/v1/photos/{id}/update_label/` with label
3. Verify `ai_label` field updated

#### Integration 5: User Profile Label Aggregation

**Class**: `UserProfileAggregationTest`

| Test | Description |
|------|-------------|
| `test_multiple_photos_aggregate_labels` | Upload 5 photos → Label → Verify aggregation |

#### Integration 6: Recommendation Health Check

**Class**: `RecommendationHealthCheckTest`

| Test | Description |
|------|-------------|
| `test_health_check_returns_healthy` | GET `/api/v1/recommendation/health/` → status='healthy' |

---

### Test File: `test_scrap_flow.py`

#### Integration 7: Scrap Toggle

**Class**: `ScrapToggleIntegrationTest`

| Test | Description |
|------|-------------|
| `test_scrap_toggle_add` | Toggle on → 201, `scrapped=True` |
| `test_scrap_toggle_remove` | Toggle off existing → 200, `scrapped=False` |
| `test_scrap_toggle_invalid_restaurant` | Invalid ID → 404 |
| `test_scrap_toggle_missing_id` | Missing ID → 400 |

**Test Flow (SC-01, SC-03):**
1. POST `/api/v1/scraps/toggle/` with `restaurant_id`
2. Verify `UserScrap` created/deleted in database
3. Verify response `scrapped` boolean

#### Integration 8: Scrap List

**Class**: `ScrapListIntegrationTest`

| Test | Description |
|------|-------------|
| `test_scrap_list_empty` | No scraps → empty list |
| `test_scrap_list_with_items` | 3 scraps → list length 3 |
| `test_scrap_list_user_isolation` | Only current user's scraps returned |

#### Integration 9: Scrap Delete

**Class**: `ScrapDeleteIntegrationTest`

| Test | Description |
|------|-------------|
| `test_delete_scrap` | DELETE `/api/v1/scraps/{id}/` → 204 |
| `test_delete_nonexistent_scrap` | Invalid ID → 404 |
| `test_delete_other_user_scrap` | Other user's scrap → 404/403 |

#### Integration 10: Scrap Interaction Logging (RL)

**Class**: `ScrapInteractionIntegrationTest`

| Test | Description |
|------|-------------|
| `test_scrap_creates_interaction_log` | Scrap → POST `log_scrap` |
| `test_click_interaction_log` | Click → POST `log_click` |
| `test_hide_interaction_log` | Hide → POST `log_hide` |

#### Integration 11: Direct Scrap Creation

**Class**: `ScrapCreateIntegrationTest`

| Test | Description |
|------|-------------|
| `test_create_scrap` | POST `/api/v1/scraps/` → 201 |
| `test_create_duplicate_scrap` | Duplicate → 400 |

---

## Maestro E2E Test Scenarios

### 01_onboarding/

#### ON-01: Sign Up Success (`signup_flow.yaml`)

**Test Flow:**
1. Assert "회원가입" button visible
2. Tap "회원가입" to navigate to Sign Up page
3. Assert "계정 생성" title visible
4. Enter username: `Test251204-UAT`
5. Enter email: `Test251204-UAT@test.com`
6. Enter password: `TestPassword123!`
7. Enter password confirmation
8. Tap "가입하기" button
9. Wait for API response
10. Assert success modal: "회원가입 완료", "맛집 여정을 시작해보세요!"
11. Tap "확인" to dismiss
12. Assert navigation to Location Permission page

#### ON-02 & ON-03: Location Permission (`location_permission.yaml`)

**Test Flow:**
1. Assert "위치 서비스 활성화" visible
2. Tap "위치 접근 허용"
3. Handle system location accuracy dialog (if appears)
4. Assert navigation to Gallery Sync page

#### ON-04: Gallery Sync Permission (`gallery_permission.yaml`)

**Test Flow:**
1. Assert "갤러리 동기화" visible
2. Tap sync button
3. Handle system permission dialog
4. Assert navigation to Taste Profile page

#### ON-05~09: Taste Profile Setup (`taste_profile.yaml`)

**Test Flow:**
1. Sweet level selection: "단맛을 좋아하시나요?" → Select option
2. Spicy level selection: "매운맛을 좋아하시나요?" → Select option
3. Salty level selection: "짠맛을 좋아하시나요?" → Select option
4. Exploration preference: "익숙한 음식 vs 새로운 음식" → Select option
5. Allergy selection: Toggle allergy items
6. Tap "완료" button
7. Assert onboarding completion

---

### 02_album/

#### AL-01: Sync Gallery (`sync_gallery.yaml`)

**Test Flow:**
1. Navigate to Album tab (center navigation button)
2. Assert loading indicator or gallery grid
3. Verify images loaded from device gallery

#### AL-02: Toggle Food Labels (`label_toggle.yaml`)

**Test Flow:**
1. Tap on food image
2. Assert label visibility toggle
3. Verify AI-generated label displayed/hidden

#### AL-03 & AL-04: Edit/Search Category (`category_edit.yaml`)

**Test Flow:**
1. Long press on image
2. Assert bottom sheet appears
3. Search category via text input
4. Select new category
5. Verify category updated

#### AL-05: Multi-select Delete (`delete_photos.yaml`)

**Test Flow:**
1. Enter selection mode (long press)
2. Select multiple images
3. Tap delete button
4. Confirm deletion dialog
5. Verify images removed from list

---

### 03_recommendation/

#### REC-01: Load Initial Recommendations (`load_recommendations.yaml`)

**Test Flow:**
1. Navigate to Recommendation tab
2. Assert loading indicator
3. Verify recommendation list loaded
4. Assert restaurant/menu cards visible

#### REC-02: Pull to Refresh (`pull_refresh.yaml`)

**Test Flow:**
1. Pull down gesture on list
2. Assert refresh indicator
3. Verify list reloaded

#### REC-03: Infinite Scroll (`infinite_scroll.yaml`)

**Test Flow:**
1. Scroll to bottom of list
2. Assert loading more indicator
3. Verify additional items loaded

#### REC-04~06: Taste Search (`taste_search.yaml`)

**Test Flow:**
1. Tap search bar
2. Assert search modal opens
3. Enter query: "얼큰한 순대국밥"
4. Tap search button
5. Verify filtered results
6. Tap X to close modal

---

### 04_scrap/

#### SC-01 & SC-03: Scrap Toggle (`scrap_toggle.yaml`)

**Test Flow:**
1. Find menu card with scrap button
2. Tap scrap button (unfilled → filled)
3. Assert snackbar: "스크랩에 추가되었습니다"
4. Tap "보러가기" to navigate
5. Toggle again (filled → unfilled)

#### SC-02 & SC-04: View Scrap List (`view_scraps.yaml`)

**Test Flow:**
1. Navigate to Scrap tab (via navigation bar)
2. Assert "스크랩한 메뉴" title
3. Verify scrapped items displayed

#### SC-05: Delete from Scraps (`delete_scrap.yaml`)

**Test Flow:**
1. Find scrap card with X button
2. Tap delete button
3. Confirm deletion
4. Verify card removed from list

---

## Running the Tests

### Requirements

#### Backend Tests
- **Python**: 3.10 or higher
- **Django**: 4.2+
- **PostgreSQL**: Running via Docker (`foodigram_db` container)

#### E2E Tests (Maestro)
- **Maestro CLI**: v1.39.x or higher
- **Android Emulator**: API Level 33+ (Android 13)
- **Java**: JDK 11 or higher (required by Maestro)

### Prerequisites

1. PostgreSQL Docker container running:
   ```powershell
   docker start foodigram_db
   ```

2. Django server running:
   ```powershell
   cd server
   ..\venv\Scripts\Activate.ps1
   python manage.py runserver
   ```

3. Android Emulator running with app installed:
   ```powershell
   # ADB port forwarding (for emulator to access localhost)
   adb reverse tcp:8000 tcp:8000
   ```

4. Maestro CLI installed (Windows):
   ```powershell
   # Download from GitHub releases and extract to tools/maestro/
   # Or use: curl -Ls "https://get.maestro.mobile.dev" | bash (Linux/Mac)
   ```

---

### Running Backend Integration Tests

#### All Tests
```powershell
cd server
..\venv\Scripts\Activate.ps1
python manage.py test integration_tests
```

#### Individual Test File
```powershell
python manage.py test integration_tests.test_onboarding_flow
python manage.py test integration_tests.test_recommendation_flow
python manage.py test integration_tests.test_scrap_flow
```

#### Individual Test Class
```powershell
python manage.py test integration_tests.test_onboarding_flow.OnboardingFlowIntegrationTest
python manage.py test integration_tests.test_scrap_flow.ScrapToggleIntegrationTest
```

#### Individual Test Method
```powershell
python manage.py test integration_tests.test_onboarding_flow.OnboardingFlowIntegrationTest.test_complete_registration_to_onboarding_flow
```

---

### Running Maestro E2E Tests

#### All Tests
```powershell
cd app
..\tools\maestro\bin\maestro.bat test .maestro\flows\
```

#### Individual Flow
```powershell
..\tools\maestro\bin\maestro.bat test .maestro\flows\01_onboarding\signup_flow.yaml
..\tools\maestro\bin\maestro.bat test .maestro\flows\03_recommendation\load_recommendations.yaml
..\tools\maestro\bin\maestro.bat test .maestro\flows\04_scrap\scrap_toggle.yaml
```

#### Test by Tag
```powershell
# Smoke tests only
..\tools\maestro\bin\maestro.bat test .maestro\flows\ --include-tags smoke

# Regression tests
..\tools\maestro\bin\maestro.bat test .maestro\flows\ --include-tags regression
```

#### Maestro Studio (Interactive Debugging)
```powershell
..\tools\maestro\bin\maestro.bat studio
```

---

### Running Full Test Suite

#### Windows (PowerShell)
```powershell
.\run_integration_tests.ps1
```

#### Linux/Mac (Bash)
```bash
./run_integration_tests.sh
```

---

## Test Results Summary

### Backend Tests: 31 Total

| Test File | Test Classes | Test Methods |
|-----------|--------------|--------------|
| `test_onboarding_flow.py` | 2 | 8 |
| `test_recommendation_flow.py` | 4 | 10 |
| `test_scrap_flow.py` | 5 | 13 |

### Maestro E2E Tests: 15 Flows

| Flow Category | Test Files |
|---------------|------------|
| `01_onboarding/` | 4 |
| `02_album/` | 4 |
| `03_recommendation/` | 4 |
| `04_scrap/` | 3 |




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
- PostgreSQL database (Docker-based setup)
- Django development server
- Expo development client
- AWS S3 (dev bucket via AWS Amplify)

### Production Environment (Future)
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
- Gallery images processed locally first (ML Kit on-device)
- Only food images uploaded to S3 (non-food filtered out)
- Image bytes sent to server for CLIP analysis (optional, graceful degradation if unavailable)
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
- Redis caching layer for improved performance
- Elasticsearch for full-text search (optional)
- Kubernetes deployment for scalability
- CI/CD pipeline automation
- A/B testing framework for recommendation algorithm tuning
- Real-time recommendation updates based on user behavior