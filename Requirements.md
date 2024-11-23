# Requirements

## Functional Requirements

### User Management
1. Users can register/login/logout.
2. User profiles should display:
   - User's posts.
   - Comments.
   - Total upvotes/downvotes.
   - Contribution badges/ranks.
   - Profession and bio.
3. Users can delete their accounts but cannot delete posts if they have comments.
4. Users can choose to remain anonymous, but admins will have access to their identity.

### Posting System
5. Users can post about mysterious objects, and each post must include:
   - **Object properties**:
     - Material (to be selected from the drop-down list).
     - Size as length, width, height (Unit of measure: cm).
     - Color (to be selected from drop-down list).
     - Shape (to be selected from drop-down list).
     - Weight (unit of measure: gram).
     - Time period.
   - Tags linked to Wikidata (e.g., "object domain" tags like history, music, etc.).
   - Description of parts.
   - Title.
6. Users can provide a vague or precise description of the object.
7. Users can upvote/downvote posts and comments.
8. Posts should only cover man-made objects.

### Thread and Discussion System
9. Posts include a thread structure where:
   - Other users can provide:
     - Hints to help solve the mystery.
     - Questions to gain clarity.
     - Answers to address the mystery.
   - Threads maintain a chronological order.
   - Comments can be tagged as:
     - Question.
     - Hint.
     - Answer.
10. Users cannot delete posts if long discussions have taken place.

### Moderation System
11. Moderators should:
    - Manage threads and comments (delete inappropriate content).
    - Ensure tags are used correctly.
    - View user identities (even for anonymous users).

### Feed and Search
12. A personalized "For You" feed displays relevant posts based on user activity.
13. Users can perform advanced searches based on:
    - Object properties (e.g., material, time period, location).
    - Tags (from posts and comments).
    - Date comparisons (e.g., difference between two dates).
14. Image search is optional but not required.

### Incentive System
15. Users gain badges/ranks based on:
    - Quality and accuracy of their contributions.
    - Not solely on popularity or quantity.
16. Top contributors are highlighted on the platform.

### Miscellaneous
17. Login is not mandatory to browse posts or comments.
18. Direct messaging is not required.
19. Posts, comments, and tags must be machine-processable for computational analysis.

---

## Non-Functional Requirements
1. The platform should support high interactivity and user engagement.
2. The interface should prioritize ease of navigation for advanced search options.
3. All object information must be stored in a computational format (e.g., structured database fields).
4. The system must support scalability for handling large threads and user data.

---

## Constraints and Assumptions
1. **Backend**: Use Java Spring or Python Django.
2. **Database**: Use PostgreSQL or MySQL.
3. **Frontend**: No restrictions; the choice of frameworks/tools is open.
4. The application is domain-specific and focuses solely on physical, man-made objects.
5. Anonymous users can browse but not contribute to discussions or posts.
6. The system should avoid becoming a generic forum and maintain a focus on mysterious objects.
7. Posts should only describe physical properties of objects, avoiding generic discussions.
8. The resolution of mysteries must involve tags linked to semantic domains (e.g., history, music).
