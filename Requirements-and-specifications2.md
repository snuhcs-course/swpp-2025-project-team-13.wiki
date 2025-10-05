# Project: Foodigram

---

## Table of Contents
1. [Document Revision History](#1-document-revision-history)  
2. [Project Abstract](#2-project-abstract)  
3. [Customer](#3-customer)  
4. [Competitive Landscape](#4-competitive-landscape)  
5. [Functional Requirements](#5-functional-requirements)  
 5.1 [Use Cases](#51-use-cases)  
 5.2 [User Stories](#52-user-stories)  
  5.2.1 [Authentication](#521-authentication)  
  5.2.2 [User](#522-user)  
  5.2.3 [Restaurant & Recommendation](#523-restaurant--recommendation)  
  5.2.4 [Record & Photo](#524-record--photo)  
  5.2.5 [Feed](#525-feed)  
 5.3 [User Acceptance Test](#53-user-acceptance-test)  
 5.4 [User Stories and Acceptance Criteria](#54-user-stories-and-acceptance-criteria)  
6. [Non-functional Requirements](#6-non-functional-requirements)  
7. [User Interface Requirements](#7-user-interface-requirements)  
 7.1 [Workflow](#71-workflow)  
 7.2 [Views](#72-views)  
8. [Class Diagram](#8-class-diagram)  

---

## 1. Document Revision History

| Version | Date | Description |
|----------|------|--------------|
| 1.0 | 2025-10-05 | Initial draft created for Foodigram project |
| 1.1 | 2025-10-06 | Added Project Abstract and Functional Requirements |
| 1.2 | 2025-10-07 | Completed Use Cases, UI, and Class Diagram |

---

## 2. Project Abstract

Choosing what to eat and where to dine is a recurring challenge in everyday life. While there are many restaurant and review platforms available, most fail to understand the personal context of the user — their unique taste preferences, eating history, and health balance.  

**Foodigram** addresses this gap by offering a personalized, context-aware restaurant and menu recommendation service powered by AI. The system analyzes food photos imported from the user’s gallery to understand their past meals and extract individual taste profiles. Based on this analysis, the app provides recommendations tailored to each user’s preferences, considering contextual factors such as location, time, and weather.  

Users can navigate easily through three intuitive tabs — Recommendation, Social, and Profile — making food discovery faster and more enjoyable. Foodigram also integrates social features that allow users to share their food records, view friends’ dining histories, and receive recommendations inspired by their friends’ tastes.  

By combining AI analysis, contextual understanding, and social connectivity, Foodigram transforms the process of choosing a meal into a smart, personalized, and engaging experience — promoting both convenience and healthier dietary habits.  

---

## 3. Customer

Foodigram is designed for anyone who faces the daily challenge of deciding what to eat or where to go.  
Our main customers include:  

- **People who want personalized restaurant and menu recommendations** that reflect their taste and eating habits.  
- **Users who enjoy capturing and sharing their meals** through photos on social platforms.  
- **Individuals who seek to maintain healthier diets** while still enjoying diverse dining experiences.  
- **Travelers exploring new areas** who want location-based, context-aware restaurant suggestions.  

---

## 4. Competitive Landscape

While many restaurant recommendation apps (e.g., MangoPlate, Naver Map, and Kakao Map) provide lists or ratings, they generally rely on aggregated reviews rather than personal data.  
Foodigram differentiates itself by focusing on **AI-driven personalization** — analyzing the user’s own food history, preferences, and context.  

Unlike conventional services that suggest popular places, Foodigram tailors its recommendations for **each individual**.  
Its core strength lies in the integration of:
- **AI-based food photo analysis**
- **Contextual awareness (time, weather, location)**
- **Social discovery through friends’ meal records**

This combination provides a recommendation experience that feels personal, adaptive, and data-driven, rather than generic.

---

## 5. Functional Requirements

---

### 5.1 Use Cases

| Goal | Actor | Pre-conditions | Main Scenario | Extensions (Failure) | Variations |
|------|--------|----------------|----------------|----------------------|-------------|
| Get restaurant recommendations | Registered user | Logged in, location enabled | 1. User clicks “Today’s Recommendation”<br>2. System analyzes history and context<br>3. AI generates top 3 menu options | 3a. No data available → fallback message | 1. User refreshes to get new set |
| Filter restaurants by category | Registered user | On restaurant list page | 1. User selects “Healthy” filter<br>2. System updates list | 2a. No results match filter | — |
| View friend’s record | Registered user | Logged in, friend connected | 1. User opens friend profile<br>2. System retrieves records | 2a. No records found | — |
| Upload food photo | Registered user | Logged in, gallery access granted | 1. User uploads photo<br>2. AI auto-tags<br>3. Record saved | 2a. Upload fails → retry | 1. User edits tags manually |

---

### 5.2 User Stories

#### 5.2.1 Authentication

##### Register and Login  
As a new user, I can register and log in using my email and password, so that I can access Foodigram.  

##### Automatic Login  
As a returning user, I can be automatically logged in, so that I don’t have to re-enter credentials each time.  

##### Logging Out  
As a privacy-conscious user, I can log out to ensure my account security.  

##### Unregister  
As a leaving user, I can delete my account, so that all my data is permanently removed.  

---

#### 5.2.2 User

##### Customize Profile  
As a user, I can edit my profile photo, preferences, and allergies, so that I can personalize my experience.  

##### Search Users & Follow  
As a social user, I can search other users and follow them to view their food records.  

##### Accept or Reject Follow Requests  
As a user, I can control who follows me by accepting or rejecting requests.  

---

#### 5.2.3 Restaurant & Recommendation

##### Get Personalized Recommendations  
As a user, I can receive personalized restaurant suggestions based on my taste and context.  

##### Filter by Category  
As a user, I can apply filters such as “Healthy” or “Dessert” to refine results.  

##### Friend-Based Recommendations  
As a user, I can view restaurants my friends liked to discover new spots.  

##### Context-Aware Recommendations  
As a user, I can get recommendations that adapt to time, weather, and location.  

---

#### 5.2.4 Record & Photo

##### Upload Food Photo  
As a user, I can upload food photos to record my dining history.  

##### Automatic AI Tagging  
As a user, I can have my photos auto-tagged by the AI system.  

##### View Past Records  
As a user, I can review all my previous meals chronologically.  

---

#### 5.2.5 Feed

##### View Friends’ Feeds  
As a user, I can view posts from my friends’ recent meals.  

##### Like or Comment  
As a user, I can interact with others’ posts to share opinions or appreciation.  

##### Share Restaurant Recommendations  
As a user, I can share restaurants I enjoyed with friends.  

---

### 5.3 User Acceptance Test
*(To be conducted after implementation)*  

---

### 5.4 User Stories and Acceptance Criteria

#### Story 1: Quick Lunch Recommendation
_As an office worker who struggles to decide on a lunch menu,_  
I want to get three lunch menu options recommended by the app based on my location and past meal history,  
so that I can reduce decision-making time and make a quick, reasonable choice.  

**Acceptance Criteria:**  
- Given it is lunchtime and the user has lunch history from the past week  
- When the user presses “Today’s Lunch Recommendation”  
- Then the system shows three options excluding recently eaten meals, considering weather and dietary balance  

---

#### Story 2: Filtering by Restaurant Category
_As a customer who manages their diet,_  
I want to filter restaurants by categories such as “Salad Shop” or “Healthy Food,”  
so that I can quickly discover suitable restaurants for my diet.  

**Acceptance Criteria:**  
- Given a mixed list of restaurant results  
- When the user applies a “Salad” filter  
- Then only matching restaurants remain visible  

---

#### Story 3: Friend-Based Recommendations
_As a user choosing a menu with friends,_  
I want to view my friends’ food history and reviews  
so that I can get menu recommendations based on their choices and ratings.  

**Acceptance Criteria:**  
- Given that the user has connected friends with meal histories  
- When browsing recommendations  
- Then the app highlights dishes friends have tried with positive ratings  

---

#### Story 4: Traveler Context-Aware Recommendations
_As a traveler visiting a new area,_  
I want personalized restaurant recommendations based on my current location and food preferences  
so that I can easily find a good place to eat without confusion.  

**Acceptance Criteria:**  
- Given that the traveler has enabled location access  
- When they request recommendations  
- Then the system displays nearby restaurants matching their profile and shows summarized reviews  

---

## 6. Non-functional Requirements

| Category | Description |
|-----------|--------------|
| **Performance** | Recommendations generated within 3 seconds on average. |
| **Scalability** | Backend supports 1000+ concurrent users via AWS EC2 and load balancing. |
| **Reliability** | Service uptime maintained above 99%. |
| **Usability** | Main functions accessible within 3 taps. |
| **Security** | HTTPS communication, JWT authentication, encrypted DB storage. |
| **Maintainability** | Modular code architecture by domain (auth, feed, recommendation). |
| **Portability** | Compatible with both Android and iOS. |

---

## 7. User Interface Requirements

---

### 7.1 Workflow

Foodigram uses a **3-tab bottom navigation** after login:  
1. **Recommendation Tab** – personalized restaurant suggestions  
2. **Social Tab** – friends’ food records and posts  
3. **Profile Tab** – user’s preferences, bookmarks, and history  

#### Workflow Steps
1. Launch app → Login or Register  
2. Main screen with bottom toolbar appears  
3. Navigate between tabs for discovery, social, and personal management  
4. Access restaurant or record detail pages from any tab  
5. Settings and logout accessible from Profile tab  

---

### 7.2 Views

#### Initialize  
- Splash screen checks login token  
- Redirects to Main or Login page  

#### Login / Register  
- Email and password fields  
- “Sign up” option for new users  
- Auto-login toggle  

#### Recommendation Tab  
- Top: weather/context summary  
- Main: 3 recommended restaurants (image + reason)  
- Buttons: “Filter,” “Regenerate”  
- Gesture: swipe to skip, tap for details  

#### Social Tab  
- Feed view of friends’ posts (photo, caption, restaurant)  
- Actions: Like ❤️, Comment 💬, Share 🔁  
- Filter toggle: “Friends only” / “All public”  

#### Profile Tab  
- Profile picture, username, short bio  
- Sections: **History**, **Bookmarks**, **Preferences**  
- Buttons: Edit Profile / Logout / Delete Account  

#### Record Detail View  
- Photos, tags, captions, timestamps  
- Options to edit or delete  

#### Restaurant Detail View  
- Info: menu, category, distance  
- Actions: Add Bookmark / View on Map  

---

## 8. Class Diagram

---

### 8.1 Overview

The Foodigram data model connects users, restaurants, social relations, and recommendation logic through modular and relational entities.

---

### 8.2 Class Specifications

#### **User / Profile**
- `User`: Basic account information.  
- `Profile`: Stores user preferences and allergy data.  
  - `preferences`: JSON (e.g. `{ "likes": ["ramen"], "dislikes": ["sushi"], "allergies": ["peanut"] }`)  
- **Relations:** One-to-one (User ↔ Profile), One-to-many (User ↔ Record, Bookmark)

#### **Follow**
- Represents user relationships with status (`requested`, `accepted`, `blocked`).  
- **Relations:** Bidirectional link with `User`, joinable with `Record` for feed view.  

#### **Restaurant**
- Core restaurant DB with attributes like `tags` and `category`.  
- **Relations:** One-to-many with `Record`, `Bookmark`.  

#### **Bookmark**
- User-saved restaurants.  
- **Relations:** Many-to-one with `Restaurant`, one-to-many with `User`.  

#### **Record & Photo**
- `Record`: User’s meal logs (restaurant, time, category).  
- `Photo`: Multiple per record, AI auto-tags with food type.  

#### **Recommendation**
- Stores generated recommendations with contextual data.  
  - `context`: {"weather": "rainy", "situation": "with_friend"}  
  - `filters`: {"dislike": ["sushi"]}  
  - `reason`: "Friend likes spicy food + suitable for rainy day"  
  - `score`: float  

---

### 8.3 Integration Summary

| Functionality | Involved Classes | Description |
|----------------|------------------|--------------|
| **Recommendation System** | `Recommendation`, `User.Profile`, `Record`, `Restaurant` | Generates personalized suggestions based on context and history. |
| **Friend Feed** | `Follow`, `Record`, `Bookmark` | Displays friends’ activities and favorites. |
| **Profile View** | `Profile`, `Bookmark`, `Record` | Combines user info and preferences. |
| **Record Management** | `Record`, `Photo` | Manages uploaded meal history and visual data. |

---

### 8.4 Diagram
*(Attach the actual image once uploaded to the repository)*  
