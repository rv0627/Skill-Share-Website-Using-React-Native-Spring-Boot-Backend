## SkillShare Backend

Spring Boot 3 REST API that powers a social-learning platform where creators post multimedia content, follow peers, react/comment, and get real-time style notifications across devices.

### Highlights
- **Auth & Security:** Email/password login, Google OAuth2, JWT decoder hook, and permissive-but-configurable CORS/web security (`SecurityConfig`) for React clients.
- **User Graph:** Follow/unfollow operations with guardrails, profile updates with media uploads, soft-deactivation, and active-user search.
- **Content Sharing:** Rich post pipeline supporting up to three media items per post, server-side video duration validation, and DTO-based feed responses.
- **Engagement:** Reactions, threaded comments, and a centralized notification service that deduplicates self-events and exposes unread counts + mark-read flows.
- **Trust & Recovery:** Email-powered password reset via verification codes, plus OTP persistence to MySQL.

### Tech Stack
- Java 17, Spring Boot 3.4 (Web, Data JPA, Security, OAuth2 Client, Mail, Thymeleaf)
- MySQL (dev URL `jdbc:mysql://localhost:3306/craftShare_db`)
- Maven, Lombok, H2 (optional/dev), MP4Parser for video metadata
- Static uploads served from `/uploads/**`

### Project Structure
```
src/main/java/com/skillshare/skillsharebackend
├─ config/            # Security + JWT beans, static resource exposure
├─ controller/        # REST controllers for auth, posts, users, reactions, etc.
├─ dto/               # Request/response DTOs (User, Post, Notification, etc.)
├─ model/             # JPA entities (User, Post, PostMedia, Follow, Notification...)
├─ repository/        # Spring Data JPA interfaces
├─ service/           # Business logic (posts, follows, notifications, email, OAuth2)
└─ SkillsharebackendApplication.java
```

### Running Locally
1. **Configure environment**  
   Duplicate `src/main/resources/application.properties`, move secrets (DB creds, Gmail app password, Google OAuth client) into environment variables or a local override before committing.
2. **Start MySQL & create DB**  
   ```sql
   CREATE DATABASE craftShare_db CHARACTER SET utf8mb4;
   ```
3. **Build & run**  
   ```bash
   ./mvnw spring-boot:run
   ```
4. **Access**  
   REST API defaults to `http://localhost:8080`. React client is expected at `http://localhost:3000` with session cookies enabled.

### Key Endpoints (selection)
| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/user/register` | Register user with profile metadata + optional photo |
| POST | `/api/user/login` | Email/password login (session backed) |
| GET  | `/api/user/profile?id=` | Fetch user profile DTO |
| GET  | `/api/user/search?query=` | Search active users |
| POST | `/api/posts/upload` | Create captioned post with up to 3 files; validates video length |
| GET  | `/api/posts/all` | Feed of `PostResponseDTO`, newest first |
| POST | `/api/comments` | Add comment (triggers notification) |
| GET  | `/api/comments?postId=` | Comment thread |
| POST | `/api/reactions` | Toggle/update reactions | 
| GET  | `/api/reactions?postId=` | Aggregate reaction counts |
| POST | `/api/follow/follow` | Follow user (notification fan-out) |
| POST | `/api/follow/unfollow` | Remove follow (optional notify) |
| POST | `/api/auth/send-code` | Start forgot-password flow (email OTP) |
| POST | `/auth/google` | Google OAuth login via token payload |

### Notifications Workflow
- Controllers (`CommentController`, `ReactionController`, `FollowController`) call `NotificationService#createNotification`, which guards against self-notifies and persists a `Notification` entity.
- Consumers retrieve unread notifications via `/api/notifications?userId=` and mark as read through `/api/notifications/mark-read`.

### Media Handling
- `PostService#saveMediaFile` writes uploads to `uploads/` and returns `/uploads/{uuid}_{filename}`.
- `SecurityConfig` exposes the `uploads` folder through Spring MVC resource handlers.
- Video uploads are validated with `VideoUtil` (MP4 parser) to cap duration at 30 seconds.

### Password Recovery
1. `/api/auth/send-code` generates a six-digit OTP, stores it in `verification_codes` table, and emails the user through `EmailService`.
2. `/api/auth/verify-code` confirms OTP + TTL.
3. `/api/auth/reset-password` writes the new password and clears the verification code entry.

### OAuth2 Login
- Spring Security OAuth2 client is configured for Google. Successful logins redirect to `http://localhost:3000/oauth-success`, and `/api/user/me` exposes the authenticated profile attributes.

### Testing & Tooling
- Includes a placeholder `SkillsharebackendApplicationTests`.
- Recommend running `./mvnw test` before pushing changes.
- Linting/formatting follows default Spring conventions; Lombok reduces boilerplate in entities/DTOs.

### Contribution Guidelines
1. Create feature branch: `git checkout -b feature/<name>`
2. Add tests or update API docs when touching business logic
3. Ensure secrets never land in commits (use env vars or `.env` loading)
4. Submit PR with summary + testing notes

### Future Enhancements
- Replace plain-text password storage with BCrypt hashing + Spring Security authentication provider.
- Expand notification delivery (websocket or push) and add pagination.
- Harden media pipeline with S3/object storage + virus scanning.
- Introduce rate-limiting and request validation for public endpoints.

