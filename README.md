# Restaurant Rating System

**INFO 4290 · System design and interface walkthrough**

The project connects a restaurant review app for Android with a web dashboard for administrators. The repository contains the [design report](RRS.tex) and interface screenshots. The application source code and installable builds are separate.

| Component | What it does | Technology |
| --- | --- | --- |
| Mobile app | Browse restaurants and manage reviews | Android, Java |
| Admin dashboard | Manage restaurants, roles, comments and reports | Vue.js, Element Plus |
| Backend | Serve the API and store restaurant and account data | Spring Boot, MyBatis, MySQL |

## Walk through the design

The [system report](RRS.tex) describes how the interfaces share data through the backend. The administration workflow includes importing restaurant information from Yelp and checking for duplicates.

- [Restaurant browsing](rrr.png)
- [Restaurant management](Yelp%20Api1.png)
- [Role management](Role.png)
- [Comment moderation](Comment.png)
