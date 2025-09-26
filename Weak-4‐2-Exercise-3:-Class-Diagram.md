<img width="253" height="694" alt="image" src="https://github.com/user-attachments/assets/4a7d7c28-c324-4fb7-a731-aaf944e96f93" />

## 📄 각 클래스 스펙

### 1. **User / Profile**

- `User`: 기본 회원 정보
- `Profile`: 취향/선호/알레르기 정보 저장
    - `preferences`: JSON (ex. { "likes": ["ramen"], "dislikes": ["sushi"], "allergies": ["peanut"] })

---

### 2. **Follow**

- 팔로우/친구 관계
- `status`: follow 요청 상태 (requested / accepted / blocked)
- 행동 노출: 다른 테이블(Bookmark, Record) 조인으로 feed 제공

---

### 3. **Restaurant**

- 기본 맛집 DB
- `tags`: ["spicy", "casual", "ramen"]
- `category`: main type (한식, 중식, 일식…)

---

### 4. **Bookmark**

- 유저가 북마크한 음식점

---

### 5. **Record & Photo**

- `Record`: 유저의 방문 기록 (음식점 + 시간 + 카테고리)
- `Photo`: 여러 장의 음식 사진 연결
    - AI가 자동 태깅 (`tags`, `ai_category`)

---

### 6. **Recommendation**

- 추천 요청/결과를 저장 (로그/분석 용도)
- `context`: {"weather": "rainy", "situation": "with_friend"}
- `filters`: {"allergy": ["peanut"], "dislike": ["sushi"]}
- `reason`: "친구가 좋아하는 매운 음식점 + 비 오는 날 어울림"
- `score`: float (랭킹 점수)

---

- **추천 시스템**: `Recommendation`이 `User.Profile` + `Record` + `Restaurant` 데이터 조합해서 생성
- **친구 피드**: `Follow` → `Record`/`Bookmark` join으로 구현
- **프로필**: `Profile` + `Bookmark` + `Record`
- **기록**: `Record` + `Photo` + AI 태깅