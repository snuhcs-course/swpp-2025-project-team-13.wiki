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
    - [3.1.3 Frontend Integration Tests](#313-frontend-integration-tests)
    - [3.1.4 Backend Integration Tests](#314-backend-integration-tests)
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
| Rev 1.4 | 2025-12-07 | Add Naver Map integration, unit and integration test documentation |

# 2. System Design
## 2.1 System Architecture
### 2.1.1 High-Level Architecture
![alt](https://github.com/user-attachments/assets/15d45887-7028-4292-9979-5bbc2d206367)

Our system architecture is divided into three main layers: Frontend, Backend, and External Services.

The Frontend is built with React Native, supporting both Android and iOS platforms. It manages the user interface and state using MobX, and communicates with the backend via RESTful API requests.

The Backend is implemented in Django 5.2.6+, which handles all business logic and data processing. It interacts with a PostgreSQL database (with Docker setup for local development) through ORM queries for secure and efficient data storage and retrieval.

The External Services layer integrates several third-party APIs to enhance system functionality. AWS S3 is responsible for image and media storage. AWS Cognito handles user authentication. Additionally, external location and distance APIs (such as Naver Place API) are utilized to provide real-time geographical and distance data. Naver Map integration enables direct navigation to restaurants from menu recommendations. The system also uses CLIP models for image analysis on the server side.

Overall, this architecture ensures a seamless flow of data between the mobile client, backend server, and AI/location services — providing users with intelligent, responsive, and location-aware experiences.

* * *

## 2.2. Class Diagrams and Data Models

### 2.2.1 Frontend Class Diagram

The following class diagram illustrates the architecture of our React Native frontend, which is structured around **Screens**, **MobX State Tree Stores**, and **Services**. The frontend communicates with the Django backend through REST API requests while managing user interactions and application states with MobX State Tree.

The application consists of seven main screens:
- **WelcomeScreen**: Entry point for unauthenticated users
- **LoginScreen / SignUpScreen**: User authentication flows
- **OnboardingScreen**: Collects user taste preferences (spicy, sweet, salty levels, allergies, etc.)
- **FoodigramScreen**: Main recommendation feed with natural language search
- **ScrapScreen**: Displays saved/bookmarked menu items
- **ProfileScreen**: User gallery management with AI-powered food image labeling

Each screen connects to corresponding stores that encapsulate observable states and computed values:
- **RootStore**: Central store managing `FoodHistoryStore` and `MenuScrapStore`
- **MenuScrapStore**: Manages scrapped menu items with add/remove/toggle actions
- **FoodHistoryStore**: Legacy store for backward compatibility

The service layer handles external communications:
- **Api**: REST API client (apisauce) for all backend calls including authentication, scraps, photos, and menu recommendations
- **UserAuthFacade**: Facade pattern encapsulating Django session + AWS Cognito dual authentication
- **useImageClassifier**: React hook wrapping ML Kit for on-device food/non-food image classification
- **useAlbumScanner**: React hook for scanning device photo albums

This modular separation between the UI layer, state management, and API layer ensures high maintainability and scalability. The dependency flow — from Screens to Stores and Services — enforces unidirectional data flow, improving predictability and debugging efficiency.

**Navigation** is handled by React Navigation v6 with Native Stack Navigator, providing smooth screen transitions with custom bottom tab UI implemented within each main screen.

![alt](https://github.com/user-attachments/assets/b29d5b7e-63cd-4930-ba57-bf8179d0a8e2)

---

### 2.2.2 Backend Class Diagram

The backend follows a service-oriented Django architecture, composed of **Views**, **Services**, **Serializers**, and **Models**.

At the presentation layer, each ViewSet defines endpoints for RESTful communication with the frontend:
- **MeViewSet**: Current user information
- **UserViewSet**: User CRUD operations
- **ScrapViewSet / RemoteScrapViewSet**: Menu scrapping with AWS S3 sync
- **OnboardingViewSet**: User preference management
- **PhotoViewSet**: Gallery image management with CLIP-based labeling
- **InteractionViewSet**: User interaction logging for RL-based personalization
- **RLWeightViewSet**: Reinforcement learning weight management

The **Service layer** orchestrates data retrieval and processing across various domains:

- **CLIP Image Analysis Service**: Processes uploaded food images using OpenAI CLIP models combined with `foodlist.json` to generate accurate Korean food labels with confidence scores and alternative suggestions.

- **ChromaDB Vector Search**: Semantic search engine storing menu embeddings for natural language query matching (e.g., "오늘 매운 거 먹고 싶어").

- **OpenAI Recommendation Reasoning**: Generates personalized Korean explanations for why each menu item is recommended based on user preferences, query context, and menu characteristics.

- **AWS S3 Storage Service**: Handles cross-device data synchronization for user scraps and gallery metadata, enabling seamless experience across multiple devices.

The **Model layer** defines database entities organized into four domains:

**User Domain:**
- `User` (Django AbstractUser with email, nickname)
- `Profile` (bio, preferences JSON)
- `UserPreference` (spicy/sweet/salty levels, allergies, disliked ingredients, favorite cuisines, RL weight vector)
- `UserGalleryImage` (AI labels, confidence scores, label alternatives, embeddings)
- `UserScrap` / `UserRemoteScrap` (bookmarked menus with full metadata for restoration)
- `UserInteraction` (scrap/click/view/hide events with reward values for RL)
- `RLWeightHistory` (weight vector history per update cycle)

**Restaurant Domain:**
- `Restaurant` (name, address, coordinates, source)
- `RestaurantMenu` (many-to-many relationship with Menu)

**Menu Domain:**
- `Menu` (name, category, description, embedding, tag)
- `MenuCandidate` (candidate menus with price and embedding)

**Recommendation Domain:**
- `RecommendationResult` (query, context, recommended menu IDs, scores)
- `RecommendationRanking` (menu rankings per recommendation)
- `EmbeddingCache` (cached embeddings for users, menus, images, restaurants)
- `MenuReasonFeatures` (detailed scoring breakdown: semantic similarity, taste alignment, distance, popularity, etc. + GPT-generated explanations)

Each model encapsulates relevant fields and behaviors with clear relational mappings to ensure efficient ORM queries via SQLite (development) / PostgreSQL (production).

This layered structure — **View → Service → Model** — promotes clean separation of concerns, making the system easy to extend and maintain. AI integration (CLIP + OpenAI), location-based features, and personalized recommendation pipelines powered by Reinforcement Learning are all managed cohesively within this architecture.
![alt](https://github.com/user-attachments/assets/a78d37f5-e388-4a23-870a-268d1f5af811)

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
- **Navigation**: React Navigation v6 (Native Stack Navigator with custom bottom tabs UI)
- **UI Components**: Custom component library with theme system
- **HTTP Client**: Apisauce (3.0.1) — wrapper around Axios
- **Image Processing**: ML Kit Image Labeling (@infinitered/react-native-mlkit-image-labeling) for on-device food/non-food classification
- **Storage**: AWS Amplify Storage for S3 integration
- **Media Library**: Expo MediaLibrary for gallery access
- **Build System**: EAS (Expo Application Services) for production builds
- **Map Integration**: Naver Map deep linking for restaurant navigation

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
- Naver Map integration: Click scrap items to navigate to restaurant location
- Scrap category preferences automatically sync with recommendation system

**Recommendation UI**
- Swipeable card interface
- Real-time preference filtering
- Lazy loading for performance
- Pull-to-refresh for new recommendations
- Streaming recommendations with progressive loading
- Naver Map integration: Click menu items to open restaurant location in Naver Map app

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
- **Unified Embeddings** (`unified_embeddings.py`): Unified pipeline for menu/user embedding generation with batch processing support
- **Parallel Scoring**: ThreadPoolExecutor-based concurrent menu scoring for improved performance
- **Batch Embedding Processing**: Batch processing of menu embeddings (batch_size=32) for optimization
- **Scrap-based Preference Derivation**: Analyzes user's scrapped restaurants to derive preferred categories via `scrap_category_service.py`
- **Gallery Category Analysis**: Computes category preferences and exploration preference from gallery images via `gallery_category_service.py`
- **Enhanced Streaming**: Phase 1/Phase 2 split architecture for progressive recommendation delivery

**User Management** (`users/`)
- Custom User model extending `AbstractUser`
- `UserPreference` for onboarding data (spicy/sweet/salty levels, allergies, dislikes, favorite cuisines)
- `UserGalleryImage` for food photo analysis with:
  - CLIP-based labeling with alternatives and confidence scores
  - Manual label editing support
  - 768-dim embeddings for semantic search
- `UserScrap` for bookmarked restaurants
- Service layer pattern for business logic
- **Gallery Category Service** (`gallery_category_service.py`): Analyzes gallery images to compute category preferences and exploration preference
- **Scrap Category Service** (`scrap_category_service.py`): Analyzes scraped restaurants to derive category preferences for recommendations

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
- `POST /api/v1/recommendation/recommend/menu/` — Get menu recommendations (streaming NDJSON with Phase 1/Phase 2 architecture)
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

**Scrap-based Category Derivation** (`scrap_category_service.py`)
- Analyzes user's scrapped restaurants to extract preferred categories
- Maps Restaurant → DbRestaurant (via source/external_id) → category_normalized
- Top-k categories (default k=3) merged with onboarding preferences
- Category preferences automatically sync with recommendation scoring
- Service calculates category preference scores based on scrap frequency and recency

**Gallery-based Category Preferences** (`gallery_category_service.py`)
- Analyzes gallery images to compute category preference scores
- Calculates category diversity entropy from user's gallery images
- Formula: `exploration_score = 5.0 * (entropy / max_entropy)`
- Requires minimum 10 images for reliable calculation
- Overrides onboarding exploration_preference when available
- Recency-weighted scoring: Recent images (within 90 days) have higher weight
- Category preferences integrated into recommendation scoring algorithm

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

---

### 3.1.1 Frontend Testing Plan

**Testing Framework**
- **Jest** (v29.2.1) for unit testing
- **React Native Testing Library** for component testing
- **MobX State Tree** test utilities for store testing

**Test Coverage Goals**
- Unit tests: > 70%
- Integration tests: > 50%

**How to Run**
```bash
cd app
npm run test:coverage
```

---

#### Test Structure

```
app/
├── app/
│   ├── __tests__/
│   │   └── integration/                    # Integration tests
│   │       ├── auth-routing.integration.test.tsx
│   │       ├── foodigram-recommendations.integration.test.tsx
│   │       ├── gallery-upload.integration.test.tsx
│   │       ├── login-flow.integration.test.tsx
│   │       ├── navigation-tabs.integration.test.tsx
│   │       ├── onboarding-flow.integration.test.tsx
│   │       ├── profile-settings.integration.test.tsx
│   │       ├── scrap-management.integration.test.tsx
│   │       └── signup-flow.integration.test.tsx
│   ├── models/
│   │   ├── FoodHistoryStore.test.ts        # Store unit tests
│   │   ├── MenuScrapStore.test.ts
│   │   ├── RootStore.test.ts
│   │   └── helpers/
│   │       ├── getRootStore.test.ts
│   │       ├── setupRootStore.test.ts
│   │       ├── useStores.test.tsx
│   │       └── withSetPropAction.test.ts
│   ├── screens/
│   │   ├── FoodigramScreen.test.tsx        # Screen unit tests
│   │   ├── LoginScreen.test.tsx
│   │   ├── OnboardingScreen.test.tsx
│   │   ├── ProfileScreen.test.tsx
│   │   ├── ScrapScreen.test.tsx
│   │   ├── SignUpScreen.test.tsx
│   │   └── WelcomeScreen.test.tsx
│   └── services/
│       ├── api/
│       │   ├── api.test.ts
│       │   └── apiProblem.test.ts
│       └── registration/
│           └── UserAuthFacade.test.ts
└── test/
    ├── setup.ts                            # Jest setup
    └── i18n.test.ts
```

---

#### Frontend Test Cases

**Authentication Flow**
- ✓ Login screen renders correctly
- ✓ Login validation (empty fields, invalid credentials)
- ✓ Login success navigation to Foodigram
- ✓ SignUp screen renders correctly
- ✓ SignUp validation (password mismatch, existing user)
- ✓ Logout clears user data and navigates to Welcome
- ✓ Auth routing (protected routes redirect to Login)

**Onboarding Flow**
- ✓ Step navigation (forward/backward)
- ✓ Data validation (taste levels 0–5)
- ✓ Skip functionality
- ✓ API submission success/failure
- ✓ Error handling and retry
- ✓ Preference persistence after completion

**Gallery Integration**
- ✓ Permission request flow (granular permissions)
- ✓ Image filtering (food vs non-food) using ML Kit
- ✓ Batch upload progress
- ✓ Upload failure recovery
- ✓ Image display in profile with AI labels
- ✓ Label editing functionality
- ✓ Image deletion

**Scrap Functionality**
- ✓ Toggle scrap on/off
- ✓ Optimistic UI updates
- ✓ Sync with backend
- ✓ Scrap list display
- ✓ Remove scrap from list
- ✓ Persistence across sessions

**Recommendation UI**
- ✓ Card rendering with menu info
- ✓ Swipe gestures (scrap/dismiss)
- ✓ Refresh functionality
- ✓ Natural language search
- ✓ Loading states
- ✓ Error handling

**Navigation**
- ✓ Bottom tab navigation (Foodigram, Scrap, Profile)
- ✓ Screen transitions
- ✓ Back button handling
- ✓ Exit confirmation modal

---

#### Frontend Testing Result

<img width="1136" height="816" alt="Frontend Unit Tests" src="https://github.com/user-attachments/assets/018171db-0949-4a64-b3d4-2b90bd13619e" />

<img width="1119" height="904" alt="Frontend Coverage" src="https://github.com/user-attachments/assets/c1885b88-a2cc-4b52-8601-0c3505e0fdae" />

---

### 3.1.2 Backend Testing Plan

**Testing Framework**
- **pytest** with `pytest-django` for test execution
- **Django TestCase** / **TransactionTestCase** for database tests
- **DRF APIClient** for API endpoint testing

**Test Coverage Goals**
- Models: > 80%
- Views/API: > 70%
- Services: > 80%

**How to Run**
```bash
cd server
python manage.py test tests --settings=config.settings_test
coverage report
```

---

#### Test Structure

```
server/
├── tests/
│   ├── __init__.py
│   └── integration/
│       ├── __init__.py
│       ├── conftest.py                     # Shared fixtures
│       ├── test_auth_flow.py               # Authentication tests
│       ├── test_onboarding_flow.py         # Onboarding tests
│       ├── test_scrap_management.py        # Scrap tests
│       └── test_gallery_management.py      # Gallery tests
├── pytest.ini                              # Pytest configuration
└── config/
    └── settings_test.py                    # Test-specific settings
```

---

#### Backend Test Configuration

**pytest.ini**
```ini
[pytest]
DJANGO_SETTINGS_MODULE = config.settings_test
python_files = test_*.py
python_classes = *Test *Tests
python_functions = test_*
testpaths = tests
addopts = -v --tb=short
filterwarnings =
    ignore::DeprecationWarning
    ignore::PendingDeprecationWarning
```

**Test Settings** (`config/settings_test.py`)
- SQLite database for fast test execution
- Migration bypass for speed
- MD5 password hasher for performance
- Session-based authentication
- Mock AWS credentials

---

#### Backend Integration Test Suites

| No. | Test Suite File | Description | Test Count |
|-----|-----------------|-------------|------------|
| 1 | `test_auth_flow.py` | Authentication lifecycle | 13 |
| 2 | `test_onboarding_flow.py` | User preference onboarding | 21 |
| 3 | `test_scrap_management.py` | Menu scrap/bookmark | 15 |
| 4 | `test_gallery_management.py` | Gallery image management | 13 |
| **Total** | | | **68** |

---

#### Backend Test Cases

**Authentication (`test_auth_flow.py`)**
- ✓ User registration with validation
- ✓ Login/logout flow
- ✓ Session persistence across requests
- ✓ Account deletion with password confirmation
- ✓ Password validation (minimum length)
- ✓ Duplicate username prevention
- ✓ User info retrieval (`/api/v1/me/`)

**Onboarding API (`test_onboarding_flow.py`)**
- ✓ Taste preference creation (spicy/sweet/salty levels)
- ✓ Exploration preference setting (0-5 scale)
- ✓ Allergy selection (none/single/multiple)
- ✓ Disliked ingredients selection
- ✓ Favorite cuisines selection
- ✓ Preference update (back button scenario)
- ✓ Preference retrieval
- ✓ Authentication requirement

**Scrap API (`test_scrap_management.py`)**
- ✓ Empty scrap list state
- ✓ Create scrap
- ✓ Delete scrap (X button)
- ✓ Toggle functionality
- ✓ Duplicate prevention
- ✓ Persistence after logout/login
- ✓ User isolation (can't see others' scraps)
- ✓ Remote sync for cross-device

**Gallery API (`test_gallery_management.py`)**
- ✓ Food image import to gallery
- ✓ Image list display
- ✓ Category/label modification
- ✓ Food name search
- ✓ Image deletion (single/multiple)
- ✓ User isolation
- ✓ Authentication requirement

---

#### UAT Coverage Mapping

| UAT Scenario | Backend Test Coverage |
|--------------|----------------------|
| Onboarding Steps 5-16 | `test_onboarding_flow.py` - All taste/allergy/cuisine preferences |
| Integrating Album Image Steps 1-12 | `test_gallery_management.py` - Import, category, search, delete |
| Menu Scraping Steps 1-5 | `test_scrap_management.py` - Empty state, list, remove, toggle, persistence |
| Authentication (implicit) | `test_auth_flow.py` - Register, login, logout, delete |

---

#### Backend Testing Result

```
Found 68 test(s).
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
....................................................................
----------------------------------------------------------------------
Ran 68 tests in 0.808s

OK
```

<img width="642" height="878" alt="Backend Tests" src="https://github.com/user-attachments/assets/a984c2e1-33df-4c4d-91cc-78e6880b209f" />

---

## 3.1.3 Frontend Integration Tests

The frontend has 9 integration test suites located in `app/app/__tests__/integration/`.

| No. | Test Suite File | Description | Key Features Tested |
|-----|-----------------|-------------|---------------------|
| 1 | `auth-routing.integration.test.tsx` | Tests navigation logic based on user authentication state. | • Token-based authentication check<br>• Redirect to Login when unauthenticated<br>• Redirect to Onboarding for new users<br>• Navigate to Foodigram for authenticated users |
| 2 | `signup-flow.integration.test.tsx` | Tests user registration flow. | • Sign up form rendering<br>• Button disabled state with empty/invalid fields<br>• Successful registration with API call<br>• Success modal display ("회원가입 완료")<br>• Error modal on duplicate username |
| 3 | `login-flow.integration.test.tsx` | Tests user authentication. | • Login form rendering<br>• Navigation to signup screen<br>• Successful login API call<br>• Navigation after successful login |
| 4 | `onboarding-flow.integration.test.tsx` | Tests the multi-step onboarding process. | • Step 1: Location permission screen<br>• Step 2: Gallery sync permission<br>• Step 3: Taste preferences (spicy/sweet/salty)<br>• Location and media library permission mocks |
| 5 | `gallery-upload.integration.test.tsx` | Tests gallery photo selection and AI labeling. | • Gallery permission handling<br>• Album scanner integration<br>• Image classifier mock<br>• Photo upload flow |
| 6 | `foodigram-recommendations.integration.test.tsx` | Tests the food recommendation system. | • Screen rendering with bottom tabs<br>• API call for recommendations (Phase 1)<br>• Empty recommendations handling<br>• API error graceful handling<br>• Location service integration<br>• Store initialization |
| 7 | `scrap-management.integration.test.tsx` | Tests scrap (bookmark) functionality. | • Empty scrap list display<br>• Single/multiple scrapped items display<br>• Bottom navigation tabs<br>• Placeholder for missing images |
| 8 | `navigation-tabs.integration.test.tsx` | Tests bottom tab navigation between main screens. | • ScrapScreen rendering and navigation<br>• ProfileScreen rendering and navigation<br>• Tab labels display (추천, 스크랩, 마이페이지)<br>• Navigation to Foodigram/Profile/Scrap |
| 9 | `profile-settings.integration.test.tsx` | Tests user profile management. | • Profile screen rendering<br>• Settings button availability<br>• Personalization button availability<br>• Bottom navigation tabs<br>• Refresh button functionality<br>• Navigation between tabs |

### Running Frontend Integration Tests

```bash
cd app
npm run test:integration
```

### Test Results

```
Test Suites: 9 passed, 9 total
Tests:       76 passed, 76 total
```

---

## 3.1.4 Backend Integration Tests

The backend has 4 integration test suites located in `server/tests/integration/`.

| No. | Test Suite File | Description | Key Features Tested |
|-----|-----------------|-------------|---------------------|
| 1 | `test_auth_flow.py` | Tests complete authentication lifecycle. | • User registration with validation<br>• Login/logout flow<br>• Session persistence<br>• Account deletion<br>• Password validation<br>• Duplicate username prevention |
| 2 | `test_onboarding_flow.py` | Tests user preference onboarding (UAT Steps 5-16). | • Taste preferences (sweet/spicy/salty levels)<br>• Exploration preference setting<br>• Allergy selection (single/multiple)<br>• Disliked ingredients selection<br>• Favorite cuisines selection<br>• Preference update (back button scenario)<br>• Authentication requirement |
| 3 | `test_scrap_management.py` | Tests restaurant scrap/bookmark functionality (UAT Menu Scraping). | • Empty scrap list state<br>• Scrap list display<br>• Remove scrap (X button)<br>• Toggle scrap from recommendation<br>• Scrap persistence after logout/login<br>• User isolation (can't see others' scraps)<br>• Remote scrap sync for app reinstall |
| 4 | `test_gallery_management.py` | Tests gallery image integration (UAT Integrating Album Image). | • Food image import to gallery<br>• Image list display<br>• Category/label modification<br>• Food name search<br>• Image deletion<br>• User isolation<br>• Authentication requirement |

### Test Classes Summary

#### 1. Authentication Flow (`test_auth_flow.py`)

| Test Class | Test Count | Description |
|------------|------------|-------------|
| `AuthenticationFlowIntegrationTest` | 1 | Complete auth cycle: register → logout → login → me → logout → delete |
| `RegisterValidationIntegrationTest` | 3 | Registration validation (missing fields, short password, duplicate username) |
| `LoginValidationIntegrationTest` | 3 | Login validation (wrong password, nonexistent user, success) |
| `DeleteAccountIntegrationTest` | 3 | Account deletion (wrong password, not authenticated, success) |
| `SessionPersistenceIntegrationTest` | 1 | Session maintains across multiple API calls |
| `UserMeEndpointIntegrationTest` | 2 | User info retrieval (authenticated/not authenticated) |

#### 2. Onboarding Flow (`test_onboarding_flow.py`)

| Test Class | Test Count | Description |
|------------|------------|-------------|
| `OnboardingTastePreferenceIntegrationTest` | 5 | Complete taste preference flow, individual taste settings |
| `OnboardingAllergyIntegrationTest` | 3 | Allergy settings (none, single, multiple) |
| `OnboardingDislikedIngredientsIntegrationTest` | 3 | Disliked ingredients settings |
| `OnboardingFavoriteCuisinesIntegrationTest` | 2 | Favorite cuisines settings |
| `OnboardingPreferenceUpdateIntegrationTest` | 4 | Preference modification (back button scenario) |
| `OnboardingPreferenceRetrievalIntegrationTest` | 2 | Preference retrieval (set/not set) |
| `OnboardingAuthenticationIntegrationTest` | 1 | Authentication requirement check |
| `NewUserOnboardingFlowIntegrationTest` | 1 | New user complete onboarding (register → preferences → verify) |

#### 3. Scrap Management (`test_scrap_management.py`)

| Test Class | Test Count | Description |
|------------|------------|-------------|
| `ScrapEmptyStateIntegrationTest` | 1 | Empty scrap list display |
| `ScrapListDisplayIntegrationTest` | 1 | Scrap list with items |
| `ScrapRemoveByXButtonIntegrationTest` | 1 | Remove scrap via DELETE |
| `ScrapToggleFromRecommendationIntegrationTest` | 2 | Toggle scrap on/off from recommendation |
| `ScrapPersistenceAfterLogoutIntegrationTest` | 1 | Scraps persist after logout/login |
| `ScrapCreateIntegrationTest` | 3 | Create scrap, validation, duplicate prevention |
| `ScrapUserIsolationIntegrationTest` | 2 | User can only see/delete own scraps |
| `ScrapAuthenticationIntegrationTest` | 1 | Authentication requirement check |
| `RemoteScrapSyncIntegrationTest` | 2 | Remote sync for app reinstall |
| `ScrapCompleteFlowIntegrationTest` | 1 | Complete scrap flow (UAT full scenario) |

#### 4. Gallery Management (`test_gallery_management.py`)

| Test Class | Test Count | Description |
|------------|------------|-------------|
| `GalleryImageImportIntegrationTest` | 1 | Food image import to gallery |
| `GalleryImageListIntegrationTest` | 2 | Image list display (empty/with items) |
| `GalleryCategoryModificationIntegrationTest` | 2 | Category update to alternative |
| `GalleryFoodSearchIntegrationTest` | 2 | Food name search (found/not found) |
| `GalleryImageDeletionIntegrationTest` | 2 | Single/multiple image deletion |
| `GalleryUserIsolationIntegrationTest` | 2 | User can only see/delete own images |
| `GalleryAuthenticationIntegrationTest` | 1 | Authentication requirement check |
| `GalleryCompleteFlowIntegrationTest` | 1 | Complete gallery flow (UAT full scenario) |

### Running Backend Integration Tests

```bash
cd server
python manage.py test tests.integration --settings=config.settings_test
```

### Test Results

```
Found 68 test(s).
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
....................................................................
----------------------------------------------------------------------
Ran 68 tests in 0.808s

OK
```

### Test Configuration

**pytest.ini**
```ini
[pytest]
DJANGO_SETTINGS_MODULE = config.settings_test
python_files = test_*.py
testpaths = tests
addopts = -v --tb=short
```

**Test Settings** (`config/settings_test.py`)
- SQLite database for fast test execution
- Migration bypass for speed
- MD5 password hasher for performance
- Session-based authentication
- Mock AWS credentials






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

### Production Environment
The following were deployed in the classroom GPU server:
- PostgreSQL database
- Django server

Also, AWS S3 was used for image storage.

### Monitoring
- Backend: Django logging + error tracking
- Frontend: Error boundary + crash reporting
- Performance: Response time monitoring
- Usage: Analytics for user behavior
- Streaming: Real-time recommendation delivery tracking
- Performance metrics: Parallel scoring execution time, batch embedding processing time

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