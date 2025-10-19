# Project: Foodigram

---

## Table of Contents
1. [Document Revision History](#1-document-revision-history)  
2. [Project Abstract](#2-project-abstract)  
3. [System Design](#3-system-design)  
 3.1 [Architecture](#31-architecture)  
  3.1.1 [High-Level Architecture](#311-high-level-architecture)  
 3.2 [Data Model](#32-data-model)  
  3.2.1 [Core Entities](#321-core-entities)  
  3.2.2 [Key Features](#322-key-features)  
  3.2.3 [DB Model](#323-db-model)  
4. [Customer](#4-customer)  
5. [Competitive Landscape](#5-competitive-landscape)  
6. [Functional Requirements](#6-functional-requirements)  
 6.1 [Use Cases](#61-use-cases)  
 6.2 [User Stories](#62-user-stories)  
  6.2.1 [Authentication](#621-authentication)  
  6.2.2 [Personalization](#622-personalization)  
  6.2.3 [Restaurant Discovery & Recommendation](#623-restaurant-discovery-and-recommendation)  
  6.2.4 [Food Record & AI-Based Analysis](#624-food-record-and-ai-based-analysis)  
 6.3 [User Acceptance Test](#63-user-acceptance-test)  
7. [Non-functional Requirements](#7-non-functional-requirements)  
8. [User Interface Requirements](#8-user-interface-requirements)  
 8.1 [Workflow](#81-workflow)  
 8.2 [Views](#82-views)  
9. [Class Diagram](#9-class-diagram)  

---

## 1. Document Revision History

| Version | Date | Description |
|----------|------|--------------|
| 1.0 | 2025-10-02 | Initial draft created for Foodigram project |
| 1.1 | 2025-10-04 | Added Project Abstract and Functional Requirements |
| 1.2 | 2025-10-05 | Completed Use Cases, UI, and Class Diagram |
| 1.3 | 2025-10-19 | Added System Design, updated data model and technical specifications |

---

## 2. Project Abstract

Choosing what to eat and where to dine is a recurring challenge in everyday life. While there are many restaurant and review platforms available, most fail to understand the personal context of the user — their unique taste preferences and eating history.  

**Foodigram** addresses this gap by offering a personalized, context-aware restaurant and menu recommendation service powered by AI. The system analyzes food photos imported from the user's gallery to understand their past meals to augment individual taste profiles. Based on this analysis, the app provides recommendations tailored to each user's preferences, considering contextual factors such as location, time, and weather.

Users can navigate easily through two main tabs — Recommendation and Profile — making food discovery faster and more enjoyable. The former focuses on providing personalized restaurant and menu recommendation, while the latter serves to manage the food history - both the gallery image and images liked/bookmarked by user.

By combining AI analysis for contextual understanding, Foodigram transforms the process of choosing a meal into a smart, personalized, and engaging experience — promoting both convenience and healthier dietary habits.  

---

## 3. System Design

### 3.1 Architecture

#### 3.1.1 High-Level Architecture

**Frontend:**
- Framework: React Native (Expo)
- State Management: MobX State Tree
- UI Components: Custom component library with theme system
- Platform: Android

**Backend:**
- Framework: Django 5.2 + Django REST Framework
- Database: SQLite (development)
- AI/ML: ChromaDB + SentenceTransformers (ko-sbert-sts)
- API: RESTful endpoints with session authentication

**External Services:**
- AWS S3: Image storage for food photos
- AWS Cognito: User authentication
- Location API: Distance calculation and mapping
- Naver Place API: Restaurant data scraping

**Recommendation Engine:**
- Vector Database: ChromaDB for semantic search
- Embedding Model: jhgan/ko-sbert-sts (Korean sentence transformers)
- Algorithm: Hybrid scoring (text similarity + popularity + distance + price) with MMR reranking
- On-device Analysis: TensorFlow Lite for food photo classification

### 3.2 Data Model

#### 3.2.1 Core Entities
- **User Management**: User, Profile, UserPreference, UserGalleryImage, UserScrap
- **Restaurant & Menu**: Restaurant, Menu, MenuCandidate, RestaurantMenu
- **Recommendation**: RecommendationResult, RecommendationRanking, EmbeddingCache

#### 3.2.2 Key Features
- Vector embeddings stored as JSON for semantic food search
- Flexible JSON-based schema for user preferences and recommendation contexts
- Multi-layer caching (embedding cache + query result cache)
- Strategic indexing on frequently queried fields

#### 3.2.3 DB Model

**E-R Diagram**

![Untitled](https://github.com/user-attachments/assets/bfc92044-f57b-4251-bb81-d9f0a3b66af2)


**Database Schema Overview**

Our database architecture is designed to support a personalized food recommendation system with social features. The schema consists of four main domains:

**1. User Management Domain**
- **User**: Extends Django's AbstractUser with additional fields (nickname, email uniqueness)
- **Profile**: Stores user bio and general preferences as JSON
- **UserPreference**: Captures taste preferences (spicy/sweet/salty levels), allergies, disliked ingredients, and favorite cuisines for personalized recommendations
- **UserGalleryImage**: Stores AI-analyzed food images from user's gallery with embeddings for similarity search
- **UserScrap**: Manages user bookmarks/saves for restaurants

**2. Restaurant & Menu Domain**
- **Restaurant**: Core restaurant information with geolocation data (latitude/longitude) and external source tracking
- **Menu**: Normalized menu items with vector embeddings for semantic search and recommendation
- **MenuCandidate**: Staging table for scraped menu data before merging into the main Menu table
- **RestaurantMenu**: Junction table managing many-to-many relationships between restaurants and menus

**3. Recommendation Domain**
- **RecommendationResult**: Logs recommendation queries and results for analytics and caching
- **RecommendationRanking**: Detailed ranking information for each recommendation
- **EmbeddingCache**: Optimizes performance by caching computed vector embeddings for users, menus, images, and restaurants

**4. Key Design Decisions**
- **Vector Embeddings**: JSON fields store high-dimensional vectors for semantic similarity search using ChromaDB and Korean sentence transformers
- **Flexible Schema**: JSON fields for preferences, embeddings, and recommendation contexts allow for easy iteration without schema migrations
- **Performance Optimization**: Strategic indexes on frequently queried fields (user_id, created_at, name) and unique constraints to prevent data duplication
- **External Integration**: `source` field in Restaurant table tracks external data sources (e.g., Naver Place IDs) for data synchronization

---

## 4. Customer

Foodigram is designed for anyone who faces the daily challenge of deciding what to eat or where to go.  
Our main customers include:  

- **People who want personalized restaurant and menu recommendations** that reflect their taste and eating habits.  
- **Users who are aware of allergen information** when searching for new cuisine.  
- **Individuals who seek to maintain healthier diets** while still enjoying diverse dining experiences.  
- **Travelers exploring new areas** who want location-based, context-aware restaurant suggestions.  

---

## 5. Competitive Landscape

While many restaurant recommendation apps (e.g., MangoPlate, Naver Map, and Kakao Map) provide a list of venues,  
they generally rely on aggregated reviews by other people rather than the user.  
Foodigram differentiates itself by focusing on **AI-driven personalization** — analyzing the user's own food history, preferences, and context.  

Unlike conventional services that suggest popular places, Foodigram tailors its recommendations for **each individual**.  
Its core strength lies in the integration of:
- **AI-based food photo analysis**
- **Contextual awareness (time, weather, location)**

**Technical Differentiation:**
- Self-hosted recommendation engine using ChromaDB and Korean language models (jhgan/ko-sbert-sts)
- On-device photo analysis using TensorFlow Lite for privacy and speed
- Hybrid scoring algorithm combining multiple factors (text similarity, popularity, distance, price) instead of just ratings
- Gallery import feature for instant personalization without manual uploads (unique to Foodigram)
- Vector embeddings for semantic search enabling "show me something like this" recommendations

This combination provides a recommendation experience that feels personal, adaptive, and data-driven, rather than generic.

---

## 6. Functional Requirements

---

### 6.1 Use Cases

| Goal | Actor | Pre-conditions | Main Scenario | Extensions (Failure) | Variations |
|------|--------|----------------|----------------|----------------------|-------------|
| Get restaurant recommendations | Registered user | Logged in, location enabled | 1. System analyzes history and context<br>2. AI generates top n menu options<br>3. User surfs through recommended menus | 1a. No data available → fallback message | 3a. User refreshes to get a new list |
| Filter restaurants by category | Registered user | On recommendation page | 1. User selects preferred cuisine filter<br>2. System updates list | 2a. No results match filter | — |
| Filter restaurants by allergen | Registered user | On recommendation page | 1. User selects allergen<br>2. System updates list | 2a. No results match filter | — |
| Upload food photo | Registered user | Logged in, gallery access granted | 1. User uploads photo<br>2. AI auto-tags<br>3. Record saved | 1a. Upload fails → retry | 2a. User edits tags manually |
| Import gallery photos | Registered user | Gallery permission granted | 1. User selects photos to import<br>2. System analyzes with TensorFlow<br>3. Embeddings generated | 2a. Analysis fails → skip photo | 1a. Batch import multiple photos |

---

### 6.2 User Stories

#### 6.2.1 Authentication

- _As a new user,_  
  - I can register and log in using my email and password to access Foodigram.  
- _As a returning user,_  
  - I am automatically logged in for convenience but can log out anytime to protect my privacy.  
  - If I decide to leave the service, I can delete my account, which permanently removes all my data from the system.  

**Acceptance Criteria:**
- When a new user provides valid email and password, the system creates a new account and grants access to the main interface.  
- When a registered user enters valid credentials, the system authenticates them and loads their personalized environment.  
- When the user revisits the app after logging in once, the system automatically authenticates them unless they have explicitly logged out.  
- Upon selecting “Log Out,” the user is redirected to the login screen, and local session data is securely cleared.  
- When “Delete Account” is confirmed, all personal data, credentials, and stored records are permanently erased from the database, with a confirmation prompt shown before deletion.  
- Authentication errors (invalid credentials, duplicate email, network failure) are handled gracefully with clear feedback messages.  

#### 6.2.2 Personalization

- _As a new user,_  
  - I can specify my taste preferences (e.g., spicy/sweet/salty levels), allergens, and disliked ingredients during onboarding so that I receive personalized restaurant and menu recommendations from the beginning.  
- _As a returning user,_  
  - I can update my profile photo, taste preferences, and allergy settings anytime to ensure my recommendations remain aligned with my latest habits and health needs.  

**Acceptance Criteria:**
- After successful registration, the user is guided to an onboarding screen where they can select or skip:  
  - taste intensity levels (spicy/sweet/salty),  
  - allergens (e.g., soy, nuts, sesame),  
  - disliked ingredients (e.g., coriander, onions).  
- When preferences are set, the recommendation engine immediately integrates them into the user’s profile for subsequent suggestions.  
- Users can revisit and edit these preferences in their Profile Settings at any time.  
- Updating profile details (photo, preferences, allergies) reflects instantly in their data model and recommendation results.  
- If the user skips onboarding, default neutral preferences are applied until the user manually updates them later.  
- All changes are saved persistently to the cloud database and retrieved on next login.  

#### 6.2.3 Restaurant Discovery and Recommendation

- _As a user,_
  - I can receive personalized restaurant and menu recommendations based on my taste profile, location, time, and weather, helping me find suitable meals with minimal effort.  
  - I can apply filters such as “Korean,” “Japanese,” or “Healthy” to refine my search results, and also exclude restaurants or menus containing allergens like “Soy” or “Sesame.”  
  - When I turn on the application, the system presents various meal options according to the context, and the provided options can be renewed by refresh button.  
  - If I’m traveling or visiting a new area, the app automatically adjusts recommendations based on my current location, showing nearby restaurants with summarized reviews for quick decision-making.

**Acceptance Criteria:**
- The recommendation engine references the user’s profile (preferences, allergies, and past meal history) when generating results.
- When the user toggles refresh button, a new list of recommendation is provided.
- When category filters (e.g., “Japanese”) are applied, only matching restaurants remain visible.  
- When allergen filters are selected, all menus containing or likely containing those allergens are excluded.  
- When location access is granted, nearby restaurant recommendations update dynamically.  
- For travelers, each recommendation includes summarized reviews, distance, and average rating.  

#### 6.2.4 Food Record and AI-Based Analysis

- _As a user who wants to track my eating history,_  
  - I can import existing food photos from my device’s gallery so that the app can automatically analyze them using TensorFlow Lite-based AI recognition.  
  - The system detects the type of food, associates it with relevant tags (e.g., “Pasta,” “Seafood,” “Spicy”), and updates my taste profile accordingly.  
  - I can also manually edit or correct tags if the AI misclassifies an image.  
  - All of my meal records are stored chronologically, allowing me to review, search, and compare my eating patterns over time.  

**Acceptance Criteria:**
- When the user selects “Import from Gallery,” the app can access photos with permission and process multiple images concurrently.  
- The AI engine analyzes each photo to detect food category and related ingredients.  
- Automatically generated tags are stored with the corresponding photo record.  
- Users can manually modify or delete incorrect tags, and the updated information feeds back into the taste-learning model.  
- When viewing past records, meals are displayed in chronological order, with thumbnail previews, date/time, and recognized tags visible.  
- AI processing must occur locally via TensorFlow Lite, ensuring low latency and privacy.  

---

### 6.3 User Acceptance Test
*(To be conducted after implementation)*  

---

## 7. Non-functional Requirements

| Category | Description |
|-----------|--------------|
| **Performance** | Recommendations generated within 3 seconds on average. |
| **AI Performance** | Food photo analysis completed within 2 seconds per image using on-device TensorFlow Lite. Vector similarity search returns results within 500ms using ChromaDB. |
| **Scalability** | Backend supports 1000+ concurrent users via AWS EC2 and load balancing. |
| **Reliability** | Service uptime maintained above 99%. |
| **Usability** | Main functions accessible within 2 taps. |
| **Security** | HTTPS communication, JWT authentication, encrypted DB storage. |
| **Data Privacy** | Gallery photos processed locally on device. Only embeddings and metadata sent to server. |
| **Maintainability** | Modular code architecture by domain (auth, feed, recommendation). |
| **Portability** | Compatible with Android. |
| **Offline Support** | Core browsing and profile features work without internet connection. |

---

## 8. User Interface Requirements

---

### 8.1 Workflow

Foodigram uses a **2-tab bottom navigation** after login:  
1. **Recommendation Tab** – personalized restaurant suggestions  
2. **Profile Tab** – user's preferences, bookmarks, and history  

#### Workflow Steps
1. Launch app → Login or Register  
2. Onboarding: Set taste preferences and allergens (new users only)
3. Main screen with bottom toolbar appears  
4. Navigate between tabs for discovery and personal management  
5. Access restaurant or record detail pages from any tab  
6. Settings and logout accessible from Profile tab  

---

### 8.2 Views

#### Initialize  
- Splash screen checks login token  
- Redirects to Main or Login page  

#### Login / Register  
- Email and password fields  
- "Sign up" option for new users  
- Auto-login toggle  

#### Onboarding (New Users)
- Step 1: Taste preferences (spicy/sweet/salty levels 0-10)
- Step 2: Select allergens from predefined list
- Step 3: Select disliked ingredients
- Step 4: Choose favorite cuisines
- Progress bar showing 4 steps
- Skip option available

#### Recommendation Tab  
- Top: weather/context summary  
- Main: 3 recommended restaurants (image + reason)  
- Buttons: "Filter," "Regenerate"  
- Gesture: swipe to skip, tap for details  

#### Profile Tab  
- Profile picture, username, short bio  
- Sections: **History**, **Bookmarks**, **Preferences**  
- Buttons: Edit Profile / Edit Preferences / Logout / Delete Account  

#### Record Detail View  
- Photos, tags, captions, timestamps  
- Options to edit or delete  

#### Restaurant Detail View  
- Info: menu, category, distance  
- Actions: Add Bookmark / View on Map  

---

## 9. Class Diagram

---

### 9.1 Overview

The Foodigram data model connects users, restaurants, social relations, and recommendation logic through modular and relational entities.

---

### 9.2 Class Specifications

#### **User / Profile**
- `User`: Basic account information (extends Django AbstractUser).  
  - Additional fields: `email` (unique), `nickname`, `created_at`
- `Profile`: Stores user bio and general preferences.  
  - `preferences`: JSON (e.g. `{ "bio": "Food lover", "theme": "dark" }`)  
- **Relations:** One-to-one (User ↔ Profile), One-to-many (User ↔ Record, Bookmark, GalleryImage)

#### **UserPreference**
- Separate from Profile, stores structured onboarding data:
  - `spicy_level`, `sweet_level`, `salty_level`: 0-10 scale (PositiveSmallIntegerField)
  - `allergies`: JSON array (e.g. `["peanut", "shellfish"]`)
  - `disliked_ingredients`: JSON array (e.g. `["cilantro", "mushroom"]`)
  - `favorite_cuisines`: JSON array (e.g. `["korean", "italian"]`)
- **Relations:** One-to-one with User

#### **UserGalleryImage**
- Stores imported gallery photos with AI analysis
  - `image_url`: AWS S3 URL
  - `ai_label`: TensorFlow classification result (e.g. "ramen", "sushi")
  - `category_tag`: Broader category (e.g. "noodles", "seafood")
  - `embedding`: JSON array of 768-dimensional vector
  - `created_at`: Timestamp for chronological ordering
- **Relations:** Many-to-one with User
- **Indexes:** Composite index on (user_id, created_at)

#### **UserScrap**
- User-saved/bookmarked restaurants
  - Unique constraint: one user can only scrap same restaurant once
- **Relations:** Many-to-one with User and Restaurant
- **Indexes:** Composite index on (user_id, restaurant_id)

#### **Restaurant**
- Core restaurant DB with attributes like `name`, `address`, `latitude`, `longitude`
  - `phone`: Contact information
  - `image_url`: Restaurant photo
  - `source`: Unique external ID (e.g. Naver Place ID "12345678")
- **Relations:** One-to-many with `MenuCandidate`, `UserScrap`, Many-to-many with `Menu` through `RestaurantMenu`
- **Indexes:** Index on `name`, unique constraint on `source`

#### **Menu**
- Normalized menu items
  - `category`: Menu category (e.g. "main", "dessert", "beverage")
  - `description`: Menu description
  - `embedding`: Vector embedding for semantic search (JSON array)
  - `tag_name`: Classification tags
- **Relations:** Many-to-many with `Restaurant` through `RestaurantMenu`
- **Indexes:** Composite index on (name, category)

#### **MenuCandidate**
- Staging table for scraped menu data before normalization
  - `price`: Decimal field for pricing
  - `embedding`: Vector for recommendation engine
  - `created_at`: Import timestamp
- **Relations:** Many-to-one with Restaurant
- **Indexes:** Composite index on (restaurant_id, name)

#### **RestaurantMenu**
- Junction table for Restaurant-Menu many-to-many relationship
- **Constraints:** Unique constraint on (restaurant_id, menu_id) pairs
- **Indexes:** Composite index on (restaurant_id, menu_id)

#### **Record & Photo**
- `Record`: User's meal logs (restaurant, time, category).  
- `Photo`: Multiple per record, AI auto-tags with food type.  

#### **RecommendationResult**
- Stores generated recommendations with contextual data
  - `user`: ForeignKey to User
  - `query_text`: User's search query (optional)
  - `input_context`: JSON with context data
    - Example: `{"weather": "rainy", "time": "lunch", "location": [37.5, 126.9]}`
  - `recommended_menu_ids`: JSON array of Menu IDs
  - `scores`: JSON array of corresponding scores
  - `created_at`: Timestamp for caching
- **Relations:** Many-to-one with User, One-to-many with RecommendationRanking
- **Indexes:** Composite index on (user_id, created_at)

#### **RecommendationRanking**
- Detailed ranking information for each recommendation
  - `recommendation`: ForeignKey to RecommendationResult
  - `menu`: ForeignKey to Menu
  - `rank`: Position in recommendation list (1, 2, 3...)
- **Constraints:** Unique constraint on (recommendation_id, menu_id)
- **Indexes:** Composite index on (recommendation_id, rank)

#### **EmbeddingCache**
- Performance optimization layer
  - Caches computed embeddings for users, menus, images, restaurants
  - `entity_type`: TextChoices enum (user/menu/image/restaurant)
  - `entity_id`: BigInteger ID of the entity
  - `embedding`: JSON array of vector
- **Constraints:** Unique constraint on (entity_type, entity_id)
- **Indexes:** Composite index on (entity_type, entity_id)
- **Relations:** None (independent cache layer)

---

### 9.3 Integration Summary

| Functionality | Involved Classes | Description |
|----------------|------------------|--------------|
| **Recommendation System** | `RecommendationResult`, `UserPreference`, `UserGalleryImage`, `EmbeddingCache`, `Menu`, `Restaurant` | Generates personalized suggestions using vector embeddings, user preferences, and gallery analysis. |
| **Friend Feed** | `Follow`, `Record`, `UserScrap` | Displays friends' activities and favorites. |
| **Profile View** | `Profile`, `UserPreference`, `UserScrap`, `Record` | Combines user info, preferences, and activity history. |
| **Record Management** | `Record`, `Photo`, `UserGalleryImage` | Manages uploaded meal history and visual data. |
| **Gallery Analysis** | `UserGalleryImage`, `EmbeddingCache` | AI-powered food photo analysis and embedding generation. |
| **Restaurant Discovery** | `Restaurant`, `Menu`, `MenuCandidate`, `RestaurantMenu` | Structured data for restaurant and menu information. |

---

### 9.4 Diagram

<img style="max-width: 100%; height: auto;" alt="class_diagram" src="https://github.com/user-attachments/assets/a38d0892-b6bc-4282-acd7-0dbcc2407aa6" />


---