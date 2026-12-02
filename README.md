# LiRa — Learner Information and Registration Assistant

LiRa is a Java 21 + Spring Boot + Thymeleaf + HTML5/CSS3 college guidance and registration platform backed by Supabase PostgreSQL/Storage and server-side Gemini API integration.

## Architecture & Constraints
- **100% Java application logic**: Spring Boot 3.4, Spring MVC, Spring Security, Spring Data JPA, Thymeleaf server-side rendering, HTML5, CSS3. Zero React/Angular/Vue/JS/TS application logic.
- **Deterministic Guidance**: Eligibility, assessment scoring, suitability ranking, and historical cutoff comparisons are computed deterministically in Java (`com.lira.strategy.*`).
- **Gemini Assistant**: Called exclusively from the Java backend (`GeminiAiAssistantClient`) with minimized context and graceful deterministic fallback.
- **Supabase Ready**: Full PostgreSQL schema + Row Level Security policies in [`supabase/schema.sql`](supabase/schema.sql). Local dev defaults to H2 + private `./uploads` directory when `SPRING_PROFILES_ACTIVE=supabase` is not set.

## Running Locally
1. Copy `.env.example` to `.env` if connecting to Supabase and Gemini.
2. Run with Maven:
   ```bash
   mvn spring-boot:run
   ```
   Or with Supabase profile:
   ```bash
   mvn spring-boot:run -Dspring-boot.run.profiles=supabase
   ```
3. Open `http://localhost:8080`.

## Demo Accounts (Seeded on Empty DB)
- **Student**: `student@lira.edu` / `Student@123`
- **Admin**: `admin@lira.edu` / `Admin@123`
- **Counsellor**: `counsellor@lira.edu` / `Counsellor@123`
# java- 
