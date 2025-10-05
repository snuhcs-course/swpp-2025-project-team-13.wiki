# Project: Foodigram

---

## Table of Contents
1. [Document Revision History](#1-document-revision-history)  
2. [Project Abstract](#2-project-abstract)  
3. [Customer](#3-customer)  
4. [Competitive Landscape](#4-competitive-landscape)  
5. [Functional Requirements](#5-functional-requirements)  

---

## 1. Document Revision History

| Version | Date | Description |
|----------|------|--------------|
| 1.0 | 2025-10-05 | Initial draft created for Foodigram project |
| 1.1 | 2025-10-06 | Updated Project Abstract and Functional Requirements |
| 1.2 | 2025-10-07 | Added User Stories and Acceptance Criteria |

---

## 2. Project Abstract

Choosing what to eat and where to dine is a recurring challenge in everyday life. While there are many restaurant and review platforms available, most fail to understand the personal context of the user — their unique taste preferences, eating history, and health balance.  

**Foodigram** addresses this gap by offering a personalized, context-aware restaurant and menu recommendation service powered by AI. The system analyzes food photos imported from the user’s gallery to understand their past meals and extract individual taste profiles. Based on this analysis, the app provides recommendations tailored to each user’s preferences, considering contextual factors such as location, time, and weather.  

Users can interact with the recommendation system through intuitive gestures or a conversational chat interface to refine their results, making food discovery faster and more enjoyable. Foodigram also integrates social features that allow users to share their food records, view friends’ dining histories, and receive recommendations inspired by their friends’ tastes.  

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

### 5.1 Overview

Foodigram aims to deliver a seamless, context-aware recommendation experience through its core functionalities.

### 5.2 Functional Requirements List

1. The system provides **personalized restaurant and menu recommendations** based on user location, meal history, and contextual factors such as weather and time.  
2. The system allows users to **filter restaurants by category** (e.g., salad, Korean, dessert) to match dietary preferences.  
3. The system enables users to **view and share friends’ meal records and reviews** for socially informed recommendations.  
4. The system supports **photo-based analysis**, automatically tagging foods and extracting user taste profiles.  
5. The system provides **AI-based summarization of restaurant reviews** into concise insights (e.g., “Taste: great, Atmosphere: cozy, Recommended dish: ramen”).  

---

### 5.3 Non-Functional Requirements

- **Performance:** The recommendation results should be generated within 3 seconds on average.  
- **Scalability:** The backend must support up to 1000 concurrent users through AWS EC2 and load balancing.  
- **Reliability:** The system should maintain 99% uptime and automatically recover from minor service interruptions.  
- **Usability:** The mobile interface must provide intuitive interaction (recommendation, filtering, sharing) within three taps.  
- **Security:** All communication should be encrypted via HTTPS, and user authentication handled using JWT tokens.  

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
