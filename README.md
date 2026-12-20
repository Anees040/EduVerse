# EduVerse

<div align='center'>

![EduVerse](https://img.shields.io/badge/EduVerse-Learning%20Management%20System-blue?style=for-the-badge&logo=flutter&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux-green?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-1.0.0%2B1-informational?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Academic%20Prototype-orange?style=for-the-badge)

**A cross-platform, role-based Learning Management System for Students, Teachers, and Administrators.**

Flutter | Dart | Firebase Authentication | Realtime Database | Cloud Functions | Node.js | Provider

[Overview](#overview) | [Features](#features) | [Screenshots](#screenshots) | [Tech Stack](#tech-stack) | [Architecture](#architecture) | [Getting Started](#getting-started) | [Services](#services-reference) | [Security](#security-and-production-readiness) | [Limitations](#known-limitations-and-roadmap)

</div>

> **Project status:** Active academic full-stack prototype (`1.0.0+1`). The core Student, Teacher, and Admin workflows are implemented. Payments are simulated, push notifications are not integrated, client-side image AI is not wired to a working provider, and production hardening is still required before public deployment. See [Known Limitations and Roadmap](#known-limitations-and-roadmap).

---

## Overview

**EduVerse** is a role-based Learning Management System built with Flutter and Firebase. It brings course delivery, assessment, communication, analytics, rewards, moderation, and platform administration into one product across Android, iOS, Web, Windows, macOS, and Linux.

The application is split into three workspaces:

- **Students** discover and enroll in courses, watch lessons with a custom video player, submit assignments, take timed quizzes, ask questions, track streaks and XP, earn badges and certificates, and use AI study tools.
- **Teachers** complete a verification and onboarding flow, create and manage courses and videos, author quizzes and assignments, track students and engagement, publish course announcements, review revenue, and manage their public instructor profile.
- **Administrators** operate the platform through an 11-module workspace covering users, teacher verification, content moderation, analytics, data export, support, courses, announcements, audit logging, and platform settings.

EduVerse combines a real-time Firebase Realtime Database data layer with Node.js services for email delivery, password reset, AI proxying, and administrative migrations. The project is intentionally broad in scope and demonstrates end-to-end product ownership across UI, state, real-time data, media, assessment logic, backend tooling, security rules, QA, and technical documentation.

### Key Highlights

- **Six platforms from one Flutter codebase:** Android, iOS, Web, Windows, macOS, and Linux.
- **Three distinct role experiences:** Student, Teacher, and Admin portals with dedicated navigation and workflows.
- **Substantial application surface:** 122 Dart files, approximately 97,334 physical lines under `lib/`, 54 view/screen files, and 38 service files.
- **Real-time learning workflows:** live courses, video progress, Q&A, notifications, quizzes, assignments, moderation, and support tickets backed by Firebase Realtime Database streams.
- **Custom media experience:** advanced video player with playback speed, fullscreen, resume position, completion tracking, bookmarks, notes, and offline course pinning.
- **Assessment and progress engine:** timed multiple-choice quizzes, file-based assignments, grading, late penalties, XP, levels, 14 badge definitions, streaks, learning statistics, and certificates.
- **AI-assisted experiences:** multi-provider chat abstraction, persisted chat history, course summaries, AI quiz generation, assignment feedback suggestions, admin insights, and xAI Grok Cloud Function endpoints.
- **Administrative governance:** user suspension, teacher verification queue, unified moderation queue, audit log, support center, announcements, platform settings, and CSV/JSON exports.
- **Offline-aware architecture:** Realtime Database persistence on non-web platforms, connectivity monitoring, TTL caching, query pagination, and pinned-course sync.
- **QA-minded development history:** 325 commits, including 89 fix-prefixed regression and stability commits, documented security checklists, and 31 curated UI screenshots.

---

## Project Snapshot

| Attribute | Verified Detail |
|---|---|
| Application | EduVerse - cross-platform Learning Management System |
| Version | `1.0.0+1` |
| Dart SDK constraint | `^3.10.1` |
| Supported platforms | Android, iOS, Web, Windows, macOS, Linux |
| Frontend | Flutter, Dart, Provider, Material widgets, custom reusable widgets |
| Primary data store | Firebase Realtime Database |
| Authentication | Firebase Authentication with email/password |
| Backend | Firebase Cloud Functions (Node.js 18), local Node.js email/reset server, Firebase Admin scripts |
| AI providers | Google Gemini, OpenRouter, Hugging Face, xAI Grok and Grok Vision (Cloud Functions) |
| Media | Cloudinary uploads, `video_player`, `image_picker`, `file_picker`, `video_thumbnail` |
| Client source scale | 122 Dart files / 97,334 physical lines under `lib/` |
| Screens and views | 54 files: 16 student, 17 teacher, 14 admin, 6 root/auth, 1 teacher registration wizard |
| Services | 38 Dart service files under `lib/services/`, plus `AdminService` and `AdminFeatureService` under `lib/features/admin/services/` |
| Reusable widgets | 16 widget files: 14 shared widgets and 2 analytics widgets |
| Backend source scale | 6 JavaScript files / 1,975 physical lines |
| Security rules | `database.rules.json` (446 lines) and `firestore.rules` (122 lines) |
| Admin navigation | 11 wired modules; 2 additional standalone screens exist, both unwired (content insights are embedded in Analytics) |
| Automated tests | 1 provider-wrapped Flutter smoke widget test (`test/widget_test.dart`) |
| Visual documentation | 31 PNG screenshots in `docs/screenshots/` |
| Git history | 325 commits from 2025-12-18 to 2026-03-15; 89 fix-prefixed commits |

---

## Capability Matrix

| Domain | Student | Teacher | Admin |
|---|---|---|---|
| Identity and access | Sign up, verify email, sign in, reset password, session timeout | Verification/onboarding wizards, approval state | Admin login, user suspension, teacher approval/rejection |
| Course delivery | Browse, search, filter, enroll, watch, bookmark, pin offline | Create, edit, publish, manage videos, preview courses | Review all courses, publish/unpublish, remove students, delete content |
| Assessments | Take timed quizzes, submit and resubmit assignments, view grades | Author quizzes and assignments, grade submissions, generate AI quiz drafts | Flag/remove assessments indirectly through course management |
| Communication | Course Q&A, announcements, notifications, support tickets | Course announcements, student notifications, public instructor profile | Platform announcements, support center, admin email to teachers |
| Progress and insight | Course progress, learning stats, streaks, XP, levels, badges, certificates | Student progress reports, engagement, enrollment and revenue analytics | Platform KPIs, user growth, revenue, content insights, audit log |
| AI | Study chat, course summary, homework image flow | Quiz generation, feedback suggestions | AI platform insights |
| Platform operations | Theme, font size, dashboard layout, profile settings | Theme, focus mode, banners, certificate style, profile settings | Maintenance mode, limits, feature flags, exports, moderation queue |

---

## Features

### Identity, Access, and Platform Experience

- **Role-aware authentication:** Email/password sign-up and sign-in for Student and Teacher accounts, with separate routing for Admin accounts.
- **Account-state enforcement:** Sign-in checks suspended accounts, pending or rejected teacher applications, and role mismatches before opening a portal.
- **Email verification:** Six-digit verification code flow with a 10-minute expiry, resend handling, and HTML email delivery through the Node.js email service.
- **Verified password reset:** Multi-step reset flow using a six-digit code, server-side freshness validation (15 minutes), a two-attempt-per-week limit, Firebase Admin password update, and confirmation email.
- **Session timeout:** `SessionTimeoutWrapper` enforces inactivity limits, responds to app lifecycle changes, and clears session state on timeout.
- **Maintenance and platform flags:** Shared maintenance banner/dialog support, registration control, email-verification requirement, teacher auto-approval, course creation control, reviews, notifications, chat support, and upload/course/student limits.
- **In-app notifications:** Per-user notification stream, notification bell with unread count, notification center, and action-driven notifications for submissions, grading, moderation, support, announcements, and certificates.
- **Offline awareness:** Connectivity indicator, maintenance-aware UI, offline course pinning, and platform-safe storage behavior.
- **Theme and personalization:** Light and dark themes, text-size control, profile banner gradients, certificate style selection, focus mode, and a student dashboard layout editor.
- **Responsive cross-platform UI:** Adaptive layouts for mobile, tablet, and desktop, with shared widgets for loading, empty, error, upload, chart, video, Q&A, and profile states.
- **OAuth implementation status:** Google and GitHub methods exist in `AuthService`, but the current sign-in UI presents those providers as `coming soon` placeholders. Email/password is the active authentication path.

> **Accuracy note:** Push/FCM notifications are not implemented. Study-reminder controls persist user preferences only; they do not schedule local or remote notifications.

---

### Student Portal

#### Home and Personalization

- Bottom navigation between **Home**, **Courses**, and **Profile** using persistent tab state.
- Personalized home dashboard with configurable widget visibility and order:
  - Announcements
  - Study streak card
  - XP and level card
  - Quick statistics
  - Recommended courses
  - Featured courses
  - AI tools
- Dashboard layout editor persisted in user preferences.
- Notification bell with unread badge and dedicated notifications screen.
- Offline banner and maintenance-mode messaging.

#### Course Discovery and Enrollment

- **Explore** and **My Courses** tabs.
- Search across the course catalog.
- Sorting and filtering:
  - Explore: all, recent, rating, video count
  - Pricing: free and paid
  - My Courses: recently enrolled, progress, completed
- Course cards showing key metadata, thumbnails, ratings, and enrollment state.
- Enrollment flow using the simulated payment service:
  - Records payment and enrollment in Firebase.
  - Splits revenue at 20% platform commission and 80% teacher earnings.
  - **Payment processing is a mock flow (`mock_payment`), not a live gateway.**

#### Course Detail and Video Learning

- Course overview, instructor details, progress summary, reviews, and related actions.
- **Advanced custom video player:**
  - Play/pause and buffering indicator
  - Plus/minus 10-second skip controls
  - Progress scrubbing
  - Playback speed from 0.5x to 2x
  - Fullscreen and orientation handling
  - Auto-hiding controls
  - Resume-from-last-position and progress persistence
  - Completion after 30 seconds of playback or reaching the end
  - Preview-video support
  - Minimized playback behavior while scrolling
- Per-course bookmarks.
- Offline course pinning and data-cache priming.
- Per-course and per-video notes with timestamps.
- Instructor public profile modal, including bio, credentials, rating, course/student counts, and verification badge.
- Course progress and completion state.
- Reviews unlocked after course completion.
- Certificate viewing and awarding at 100% completion.
- AI-generated course summary.
- Links to course quizzes, assignments, and Q&A.
- Course Q&A discussion:
  - Ask questions and post replies
  - Upvote/downvote
  - Pin questions and mark a best answer
  - Edit and delete own content
  - Report content
  - Search, filter, and sort by all, unanswered, answered, recent, pinned, votes, and age
  - Content-filter checks on discussion content

#### Assignments

- Browse assignments and filter by All, Pending, Submitted, and Graded.
- View teacher attachments and download links.
- Submit multiple files through file/image pickers.
- Enforce allowed file types and maximum file size.
- Add an optional text response.
- Detect late submissions and apply penalty handling.
- Resubmit before grading; prevent updates after a submission is graded.
- View grade, score, feedback, and grading state.

#### Quizzes

- Four-option multiple-choice question format.
- Timed attempts with automatic submission when time expires.
- Question navigation, progress indicator, and answer selection.
- Optional question and option shuffling with pre-calculated scoring support.
- Configurable passing score and maximum attempts (`0` means unlimited).
- Result summary, score percentage, pass/fail state, and answer review.
- Answer review unlocks after the final allowed attempt when an attempt cap is configured.
- Question explanations displayed where provided.

#### AI Study Tools

- **AI Chat Assistant:**
  - Persistent chat sessions and message history.
  - Create, rename, and delete conversations.
  - Markdown rendering.
  - Typing/loading state.
  - Suggested prompt cards.
  - Role-aware ownership and user-scoped history.
  - Graceful fallback responses when a provider is unavailable.
- **AI Homework / Camera flow:**
  - Camera and gallery image selection.
  - Base64 image submission path through `AiService.analyzeImage`.
  - **Current limitation:** the client provider adapters return an unavailable response for image analysis; the optional xAI Grok Vision endpoint is present in Cloud Functions but is not connected to the client service.
- **Course recommendations:**
  - Weighted heuristic scoring based on category preference, related difficulty, popularity, rating, and recency.
  - New-user fallback.
  - **This is a deterministic recommendation service, not a trained machine-learning model.**

#### Progress, Gamification, and Certificates

- **Study streaks:** daily activity tracking, current streak, longest streak, total active days, and real-time streak updates.
- **XP system:**
  - Video completion: 10 XP
  - Quiz completion: 25 XP
  - Assignment completion: 20 XP
  - Course completion: 100 XP
  - Daily streak activity: 5 XP
  - First-activity bonus: 5 XP
- **Levels and titles:** progression from Beginner through Grandmaster.
- **Badges and achievements:** 14 badge definitions with an achievements screen, unlock checks, and bootstrap from existing learning statistics.
- **Learning statistics dashboard:** total study time, sessions, videos watched, quizzes taken, assignments completed, weekly activity chart, and activity breakdown.
- **Certificates:**
  - Course certificate at 100% course completion.
  - Quiz certificate at a passing score of 60% or higher.
  - Grade labels: Excellent (90%+), Very Good (80%+), Good (70%+), Satisfactory (60%+), Pass.
  - Four visual styles: classic, modern, elegant, and minimal.

#### Student Profile and Settings

- Edit profile details, profile photo, interests, bio, LinkedIn, and GitHub links.
- Dark/light theme selection.
- Text-size control.
- Dashboard widget layout editor.
- Profile banner gradient selection.
- Certificate style selection.
- Study-reminder preference controls.
- Focus mode (currently hides the notification bell).
- Change password.
- Help/FAQ and support dialog.
- Submit support tickets.
- Logout with cache and session cleanup.

---

### Teacher Portal

#### Registration, Verification, and Onboarding

- **Three-step registration wizard:**
  1. Personal information
  2. Professional information
  3. Credentials
- Email verification before account completion.
- Profile image upload.
- Headline, bio, experience, expertise, LinkedIn, and portfolio links.
- Credential document uploads with at least one credential required.
- **Four-step onboarding wizard:**
  1. Professional profile
  2. Credentials
  3. Achievements and links
  4. Profile picture

#### Course Creation and Management

- Bottom navigation between **Home**, **Courses**, **Insights**, and **Profile**.
- **Three-step course creation wizard:**
  1. Identity - title, category, description
  2. Branding - thumbnail, preview video
  3. Pricing - free/paid model, difficulty, price, discount
- Course editing and deletion.
- Single or multiple video uploads.
- Background upload manager with progress, cancel, and retry.
- Automatic duration extraction and upload notifications.
- Public/private video visibility controls.
- Video deletion with undo snackbar.
- Course-level quizzes and assignments tabs.
- Per-course statistics including enrollment, rating, video count, Q&A count, reviews, and student list.

#### Assessments and AI Teaching Tools

- Create and manage quizzes, including four-option multiple-choice questions, timing, shuffling, passing score, and attempts.
- Create and manage assignments with due dates, attachments, file restrictions, and grading.
- Grade student submissions and provide feedback.
- **AI quiz generation:** generates structured quiz drafts and parses structured JSON responses.
- **AI feedback suggestions:** assists with assignment feedback drafting.
#### Students, Engagement, and Reports

- Unique enrolled-student list with search, course, and date filters.
- Student detail sheet with profile and learning summary.
- Progress report with course completion, quiz activity, and assignment performance.
- Course engagement view with:
  - Enrolled count
  - Average rating
  - Video count
  - Q&A count
  - Review list
  - Enrolled student list
  - Links to announcements, student reports, and revenue

#### Analytics and Revenue

- **Teacher analytics workspace** with four tabs:
  - Overview
  - Students
  - Activity
  - Reviews
- Charts built with `fl_chart`.
- Review filtering by rating, course, and date.
- Enrollment, completion, and student-progress views.
- **Accuracy note:** average watch-time and hourly/daily/weekly/monthly/quarterly engagement series are generated or estimated by `AnalyticsService`; they are not measured from raw video playback telemetry.
- **Revenue dashboard:**
  - Period filters
  - Revenue hero/growth summary
  - Quick statistics
  - Per-course revenue
  - Monthly revenue trend
  - Based on simulated payment and earnings records

#### Announcements and Profile

- Create course announcements with an optional target course and priority.
- When no course is selected, notification fan-out targets students across that teacher's courses rather than the entire platform.
- In-app notification delivery.
- Edit onboarding/profile details.
- Theme, font size, profile banner, focus mode, certificate style, password change, help/support ticket, and logout.
- Public instructor profile modal showing bio, education, credentials/documents, rating, course and student counts, and verification badge.

> **Implementation note:** `TeacherFeatureService.duplicateCourse()` exists internally, but no UI invocation was found. Course duplication is therefore not listed as an exposed user feature.

---

### Admin Portal

The admin area uses a responsive `AdminScaffold` with sidebar, navigation rail, or drawer behavior by breakpoint. **11 modules are wired into navigation:**

1. **Dashboard**
   - User, teacher, course, and revenue KPI cards.
   - Quick actions.
   - Live activity stream.
   - AI platform insights generated through the AI service.
2. **Users**
   - Search, role filters, pagination, and user detail view.
   - Suspend and unsuspend users with a reason.
   - Temporary and permanent suspension UI.
   - Verify or reject teacher actions.
   - Email notification and audit entries.
3. **Verification**
   - Pending teacher applications.
   - Credential document viewer and copy-link action.
   - Approve or reject with reason, email notification, and audit log.
4. **Moderation**
   - Aggregates reports from `moderation`, `flagged_content`, legacy Q&A, course reviews, and teacher reviews.
   - Pending and resolved views.
   - Search and filters by category, action, and date.
   - Detail view.
   - Keep/dismiss, delete content, warn author or reporter, and suspend author.
   - Warning count tracking and user notifications.
5. **Analytics**
   - User growth chart with period filters.
   - Platform revenue chart from paid enrollments using the 20% commission calculation.
   - Embedded content insights: publication status, categories, and top courses.
6. **Data**
   - CSV user export and JSON course export through `path_provider`.
   - Timestamped file output on mobile and desktop.
   - **Web limitation:** the current `_saveFile` implementation reports download initiation without performing a browser file download.
7. **Support**
   - Open, In Progress, Resolved, and Closed tabs.
   - Search and ticket detail view.
   - Reply thread.
   - Status updates and reopen flow.
   - Audit log entries and user notifications.
8. **Courses**
   - Search, filters, sorting, and lazy loading.
   - Course detail view.
   - Teacher profile modal and admin email to teacher.
   - Publish/unpublish.
   - Delete course with related videos and reviews.
   - Remove students.
   - Flag or delete videos and reviews.
9. **Announcements**
   - Title and message.
   - Priority.
   - Target audience: all, students, or teachers.
   - Activate, deactivate, and delete.
10. **Activity / Audit Log**
    - Live stream from `admin_audit_log`.
    - Search and category/date filters.
11. **Settings**
    - Maintenance mode, message, start time, and end time.
    - Registration enabled.
    - Email-verification requirement.
    - Teacher auto-approval.
    - New course creation control.
    - Student reviews control.
    - Notifications control.
    - Chat support control.
    - Maximum upload size, maximum courses per teacher, and maximum students per course.
    - Session timeout.
    - Platform name, support email, welcome message, and privacy URL.

**Additional admin screens present in the codebase:**

- `AdminBulkActionsScreen` exists but is not wired into admin navigation.
- `AdminContentInsightsScreen` exists as a standalone screen and duplicates content insights that are also embedded in Analytics.

**State and resilience:**

- `AdminProvider` applies optimistic updates for user suspension, teacher verification/rejection, and moderation actions, with rollback on failure.
- Admin operations write audit entries and in-app notifications where applicable.
- **Maintenance-notification caveat:** `_sendMaintenanceNotifications` reads plural `students` and `teachers` nodes while profiles live under singular `student` and `teacher`. Maintenance notification fan-out should be verified and corrected before relying on it.

---

### AI Integration

EduVerse separates AI capabilities behind an `AiService` abstraction with two operations: `sendMessage` and `analyzeImage`.

#### Client-Side Provider Selection

1. **Google Gemini** (`gemini-2.5-flash`) when configured
2. **OpenRouter** (`gpt-4o-mini`)
3. **Hugging Face** (`mistralai/Mistral-7B-Instruct-v0.2`)
4. Local educational fallback responses when providers are unavailable

#### AI-Assisted Features

- Conversational study assistant with persisted sessions and Markdown rendering.
- Course summary generation.
- Structured quiz generation for teachers.
- Assignment feedback suggestions.
- Admin platform insights.

#### Firebase Cloud Function AI Endpoints

- `askAI` using xAI Grok (`grok-2-latest`)
- `analyzeImage` using xAI Grok Vision (`grok-2-vision-1212`)
- `health` endpoint for service checks

#### Error Handling and Boundaries

- 60-second HTTP timeouts, key/prompt validation, and mapped errors for 401/403/429/network failures.
- JSON code-fence cleanup for structured generation.
- Unsupported-capability fallbacks.
- Image analysis is **not fully wired on the client**; the student camera screen and `AiService.analyzeImage` contract exist, but current adapters report image analysis unavailable.
- Recommendations and revenue/engagement estimates are rule-based or derived, not machine-learning models.

---

### UI/UX and Accessibility Baseline

- Six-platform Flutter UI with responsive layouts:
  - Mobile: below 768 px
  - Tablet: 768-1199 px
  - Desktop: 1200 px and above
- Full light/dark theme system with shared `AppTheme` helpers.
- Text scaling support.
- Animated dark background with gradients, particles, grid, and glow effects.
- Custom `SlideAndFadeRoute` page transitions.
- Engaging loading indicators, quick inline loaders, and empty/error states.
- Cached network images with placeholder and error widgets.
- Optimized video thumbnails.
- Upload progress widgets.
- Charts and KPI cards through `fl_chart` and reusable analytics widgets.
- Reusable dialogs, bottom sheets, public profile modals, and focus-mode presentation.
- Baseline semantics/tooltips on selected controls.
- No formal WCAG or accessibility audit has been completed; treat accessibility as an ongoing improvement area.

---

### Offline, Caching, and Reliability

- Firebase Realtime Database persistence enabled on non-web platforms in `main.dart`.
- `.info/connected` monitoring for online/offline UI.
- Pinned course IDs persisted in `SharedPreferences`.
- `keepSynced(true)` applied to course-related data for pinned courses.
- In-memory TTL cache (`CacheService`):
  - Default: 30 minutes
  - Short: 5 minutes
  - Long: 2 hours
  - Prefix invalidation and logout cleanup
- Parallel startup preloading for student/teacher home, courses, profile, and analytics.
- Bounded Firebase queries using `limitToLast()`.
- Network timeout guards on external HTTP and Cloudinary uploads.
- `mounted` checks and controller/listener/timer disposal across asynchronous screens.
- **Offline scope:** course metadata, quizzes, notes, and cached references can be available through RTDB persistence. Video files themselves are streamed from remote URLs and are not downloadable for offline playback.

---

## Screenshots

To keep the README clean and easy to scan, screenshots are split into a quick preview and an expandable full gallery.

### Authentication
<p align='center'>
        <img src='docs/screenshots/signin_page.png' alt='Sign In' width='280' />
        <img src='docs/screenshots/signup_page.png' alt='Sign Up' width='280' />
</p>

### Student Quick Preview
<p align='center'>
        <img src='docs/screenshots/student_home_dashboard.png' alt='Student Home Dashboard' width='220' />
        <img src='docs/screenshots/student_courses_my_courses.png' alt='Student Courses My Courses' width='220' />
        <img src='docs/screenshots/student_profile_overview.png' alt='Student Profile Overview' width='220' />
</p>

<details>
<summary><strong>View Full Student Gallery (8 Screens)</strong></summary>

<br />

| Courses | Course Detail |
|---------|---------------|
| ![Student Courses My Courses](docs/screenshots/student_courses_my_courses.png) | ![Student Course Detail Overview](docs/screenshots/student_course_detail_overview.png) |

| Discussion | Home |
|------------|------|
| ![Student Course Discussion](docs/screenshots/student_course_detail_discussion.png) | ![Student Home Dashboard](docs/screenshots/student_home_dashboard.png) |

| Quizzes | Assignments |
|---------|-------------|
| ![Student Quizzes List](docs/screenshots/student_quizzes_list.png) | ![Student Assignments List](docs/screenshots/student_assignments_list.png) |

| Profile | Settings |
|---------|----------|
| ![Student Profile Overview](docs/screenshots/student_profile_overview.png) | ![Student Profile Settings](docs/screenshots/student_profile_settings.png) |

</details>

### Teacher Quick Preview
<p align='center'>
        <img src='docs/screenshots/teacher_home_dashboard.png' alt='Teacher Home Dashboard' width='220' />
        <img src='docs/screenshots/teacher_courses_tab.png' alt='Teacher Courses Tab' width='220' />
        <img src='docs/screenshots/teacher_insights_overview.png' alt='Teacher Insights Overview' width='220' />
</p>

<details>
<summary><strong>View Full Teacher Gallery (11 Screens)</strong></summary>

<br />

| Home Dashboard | Courses Tab |
|----------------|-------------|
| ![Teacher Home Dashboard](docs/screenshots/teacher_home_dashboard.png) | ![Teacher Courses Tab](docs/screenshots/teacher_courses_tab.png) |

| Course Detail | Course Engagement |
|---------------|-------------------|
| ![Teacher Course Detail Overview](docs/screenshots/teacher_course_detail_overview.png) | ![Teacher Course Engagement](docs/screenshots/teacher_course_engagement.png) |

| Announcements | Revenue Dashboard |
|---------------|-------------------|
| ![Teacher Announcement Compose](docs/screenshots/teacher_announcement_compose.png) | ![Teacher Revenue Dashboard](docs/screenshots/teacher_revenue_dashboard.png) |

| Insights | Profile Settings |
|----------|------------------|
| ![Teacher Insights Overview](docs/screenshots/teacher_insights_overview.png) | ![Teacher Profile Settings](docs/screenshots/teacher_profile_settings.png) |

| Quizzes | Assignments |
|---------|-------------|
| ![Teacher Quizzes Empty](docs/screenshots/teacher_quizzes_empty.png) | ![Teacher Assignments Empty](docs/screenshots/teacher_assignments_empty.png) |

| Add Videos Modal | - |
|------------------|---|
| ![Teacher Add Videos Modal](docs/screenshots/teacher_add_videos_modal.png) |  |

</details>

### Admin Quick Preview
<p align='center'>
        <img src='docs/screenshots/admin_dashboard_overview.png' alt='Admin Dashboard Overview' width='220' />
        <img src='docs/screenshots/admin_user_management.png' alt='Admin User Management' width='220' />
        <img src='docs/screenshots/admin_platform_settings.png' alt='Admin Platform Settings' width='220' />
</p>

<details>
<summary><strong>View Full Admin Gallery (10 Screens)</strong></summary>

<br />

| Dashboard | Navigation Drawer |
|----------|--------------------|
| ![Admin Dashboard Overview](docs/screenshots/admin_dashboard_overview.png) | ![Admin Navigation Drawer](docs/screenshots/admin_navigation_drawer.png) |

| User Management | Content Moderation |
|-----------------|--------------------|
| ![Admin User Management](docs/screenshots/admin_user_management.png) | ![Admin Content Moderation](docs/screenshots/admin_content_moderation.png) |

| Analytics | Support Center |
|----------|-----------------|
| ![Admin Analytics Overview](docs/screenshots/admin_analytics_overview.png) | ![Admin Support Center](docs/screenshots/admin_support_center.png) |

| Course Management | Course Detail |
|-------------------|---------------|
| ![Admin Course Management List](docs/screenshots/admin_course_management_list.png) | ![Admin Course Detail Videos](docs/screenshots/admin_course_detail_videos.png) |

| Activity Log | Platform Settings |
|--------------|-------------------|
| ![Admin Activity Log](docs/screenshots/admin_activity_log.png) | ![Admin Platform Settings](docs/screenshots/admin_platform_settings.png) |

</details>

---

## Tech Stack

### Frontend

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform UI for Android, iOS, Web, Windows, macOS, and Linux |
| Dart (`^3.10.1`) | Application language and SDK constraint |
| Provider (`^6.1.2`) | Global shared state for theme, customization, and admin provider |
| StatefulWidget / `setState` | Screen-local state, forms, timers, players, and streams |
| Material widgets | Navigation, forms, dialogs, sheets, tables, and responsive shell |
| `fl_chart` | Learning, teacher, and admin charts |
| `flutter_markdown` | Markdown rendering in AI chat |
| `cached_network_image` | Image loading and caching |
| `video_player` | Video playback foundation for the custom player |
| `video_thumbnail` | Video thumbnail generation |
| `image_picker` / `file_picker` | Image, credential, thumbnail, and assignment uploads |
| `shared_preferences` | Local preferences, offline pins, and persisted UI choices |
| `path_provider` | Timestamped data exports on supported platforms |
| `flutter_dotenv` | Client-side environment key loading |
| `http` | REST calls to AI providers, Cloudinary, and email services |
| `intl`, `crypto`, `font_awesome_flutter`, `flutter_svg` | Formatting, hashing, icons, and SVG rendering |

### Firebase and Data

| Technology | Purpose |
|---|---|
| Firebase Authentication | Email/password authentication and account identity |
| Firebase Realtime Database | Primary real-time data store and stream source |
| Firebase Cloud Functions | Node.js HTTPS endpoints for AI, health, and email/reset flows |
| Firebase Admin SDK | Server-side Auth password updates, database scripts, and email service |
| RTDB Security Rules | Node-level access rules and query indexes in `database.rules.json` |
| Firestore Security Rules | Document-level starter rules in `firestore.rules`; primary app data remains in RTDB |

### Backend and Services

| Technology | Purpose |
|---|---|
| Node.js 18+ | Cloud Functions, local email/reset server, and Admin scripts |
| JavaScript | Backend implementation language |
| `firebase-admin` | Auth and Realtime Database administration |
| `firebase-functions` | Cloud Function deployment |
| `nodemailer` | SMTP email delivery fallback |
| Mailjet API | Primary HTML email delivery provider |
| `dotenv` | Backend environment configuration |
| `node-fetch`, HTTP/CORS | AI and service API proxying |

### AI and External APIs

| Technology | Purpose |
|---|---|
| Google Gemini API | Client AI provider (`gemini-2.5-flash`) |
| OpenRouter API | Client AI provider (`gpt-4o-mini`) |
| Hugging Face Inference API | Client AI provider (`mistralai/Mistral-7B-Instruct-v0.2`) |
| xAI Grok / Grok Vision | Cloud Function AI endpoints |
| Cloudinary | Course thumbnails, profile images, credentials, and video uploads |

### Key Flutter Dependencies

```yaml
firebase_core: ^4.2.1
firebase_database: ^12.1.0
firebase_auth: ^6.1.2
provider: ^6.1.2
google_sign_in: ^6.2.2
cached_network_image: ^3.3.1
video_player: ^2.6.0
image_picker: ^1.2.1
fl_chart: ^1.1.1
flutter_markdown: ^0.6.18+2
intl: ^0.18.1
shared_preferences: ^2.3.3
http: ^1.2.0
crypto: ^3.0.6
flutter_dotenv: ^6.0.0
path_provider: ^2.1.2
file_picker: ^8.0.0+1
font_awesome_flutter: ^10.7.0
flutter_svg: ^2.0.10+1
video_thumbnail: ^0.5.3
mailer: ^6.1.2
```

---

## Architecture

### System Overview

```text
+----------------------------------------------------------------------+
|                    Flutter Client (6 platforms)                      |
|  Android | iOS | Web | Windows | macOS | Linux                        |
|                                                                      |
|  Views / Screens / Widgets                                           |
|        |                                                             |
|  StatefulWidget + Provider (Theme, Customization, AdminProvider)     |
|        |                                                             |
|  Service Layer (auth, courses, quizzes, assignments, AI, admin, ...) |
+----+------------------+---------------------+----------------------+--+
     |                  |                     |                      |
     v                  v                     v                      v
Firebase Auth     Realtime Database      Cloudinary         AI Provider APIs
(identity)        (streams / offline)    (media uploads)    Gemini / OpenRouter /
                                                             Hugging Face

Independent client HTTP integrations:
  -> Firebase Cloud Functions: askAI, analyzeImage, health, email/reset
  -> Node.js email/reset server: verification, password reset, admin email
     (currently configured for http://localhost:3001)
```

### Project Structure

```text
.
|-- lib/
|   |-- main.dart
|   |-- firebase_options.dart
|   |-- features/
|   |   |-- admin/
|   |   |   |-- providers/admin_provider.dart
|   |   |   |-- services/admin_service.dart
|   |   |   |-- services/admin_feature_service.dart
|   |   |   |-- screens/            # 14 admin screens
|   |   |   `-- widgets/            # admin scaffold, KPI cards, data table
|   |   `-- teacher/screens/teacher_registration_wizard.dart
|   |-- models/
|   |   |-- course_model.dart
|   |   `-- user_model.dart
|   |-- services/                   # 38 domain/integration services
|   |-- utils/                      # theme, route transitions, analytics helpers
|   |-- views/
|   |   |-- eduverse_app.dart
|   |   |-- splash_screen.dart
|   |   |-- signin_screen.dart
|   |   |-- register_screen.dart
|   |   |-- register_screen_with_verification.dart
|   |   |-- notifications_screen.dart
|   |   |-- student/                # 16 student screens
|   |   |-- teacher/                # 17 teacher screens
|   |   `-- ...
|   `-- widgets/                    # 14 shared widgets + 2 analytics widgets
|-- functions/
|   |-- index.js                    # 6 Cloud Function exports
|   `-- utils/sendEmail.js          # Email templates and Mailjet/SMTP helpers
|-- email-server/
|   `-- server.js                   # Verification, reset, admin email, health
|-- scripts/
|   |-- setup_admin.js
|   |-- populate_registered_emails.js
|   `-- migrate_chat_history.js
|-- test/
|   `-- widget_test.dart            # Provider-wrapped smoke test
|-- docs/screenshots/               # 31 product screenshots
|-- database.rules.json             # RTDB rules and indexes
|-- firestore.rules                 # Firestore rules
|-- firebase.json                   # Firebase project, Functions, Hosting config
`-- pubspec.yaml
```

### Application Startup

`main.dart` performs the following sequence:

1. Initialize Firebase and load `.env` in parallel for faster startup.
2. Enable Realtime Database persistence on non-web platforms.
3. Preload platform settings.
4. Start offline connectivity monitoring.
5. Register global providers:
   - `ThemeService`
   - `UserCustomizationService`
   - `AdminProvider`
6. Launch `EduVerseApp`, which applies theme, font scaling, animated background, and `SessionTimeoutWrapper`.

### State Management

- **Provider:** global app services that must survive navigation and rebuilds.
- **StatefulWidget:** screen-specific state for forms, tabs, timers, controllers, streams, and uploads.
- **Firebase streams:** real-time updates via `.onValue` / `.onChild*` streams for dashboards, requests, notifications, moderation, and support.
- **Optimistic UI:** admin actions update local state immediately and roll back on failure.
- **Caching and preloading:** TTL cache, query limits, image caching, and parallel startup preload.

### Data Flow

```text
User action
   -> Screen widget
      -> Service / Provider
         -> Validation and content filtering
            -> Firebase Auth / RTDB / Cloudinary / HTTP service
               -> Firebase stream or returned result
                  -> setState() or Provider.notifyListeners()
                     -> UI rebuild
```

### Database Overview

EduVerse primarily uses Firebase Realtime Database. The top-level node groups in `database.rules.json` include:

| Group | Nodes |
|---|---|
| Identity and profiles | `admin`, `student`, `teacher`, `registered_emails` |
| Catalog and assessments | `courses`, `quizzes`, `quiz_attempts`, `assignments`, `assignment_submissions` |
| Communication and community | `qa`, `course_announcements`, `platform_announcements`, `notifications`, `support_tickets` |
| Moderation and safety | `moderation`, `moderation_resolved`, `flagged_content`, `warnings`, `content_reports`, `user_reports`, `reports`, `flags` |
| Learning and personalization | `bookmarks`, `study_streaks`, `course_notes`, `learning_stats`, `gamification`, `userPreferences`, `notification_preferences`, `user_customization` |
| AI chat | `chat_history`, `chat_sessions`, `chat_messages` |
| Payments and revenue | `payments`, `revenue`, `revenue_daily`, `revenue_monthly`, `revenue_total` |
| Operations and audit | `platform_settings`, `admin_audit_log`, `admin_logs`, `deleted_courses` |
| Verification and reset controls | `verification_codes`, `password_reset_attempts`, `verification_code_attempts` |

Firestore rules are also present, but the implemented application data layer is centered on Realtime Database.

---

## Getting Started

### Prerequisites

- Flutter SDK with Dart `^3.10.1`
- Node.js 18 or newer
- Firebase CLI
- Platform toolchains for the targets you want to build:
  - Android Studio / Android SDK
  - Xcode and CocoaPods for iOS/macOS
  - Visual Studio desktop workload for Windows
  - Linux desktop build dependencies
- A Firebase project with Authentication and Realtime Database enabled
- Cloudinary account and upload configuration
- Optional AI provider keys (Gemini, OpenRouter, Hugging Face, xAI)

### 1. Clone and Install

```bash
git clone https://github.com/Anees040/EduVerse.git
cd EduVerse
flutter pub get
```

### 2. Configure Firebase

```bash
firebase login
flutterfire configure
```

Update `firebase.json` / `lib/firebase_options.dart` for your Firebase project, then deploy rules:

```bash
firebase deploy --only database,firestore
```

> Do not commit personal Firebase service-account keys. Place local Admin credentials only in ignored paths such as `email-server/serviceAccountKey.json`.

### 3. Configure Client Environment

Create a root `.env` file. Use key names only; never commit real values:

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_PROJECT_ID=your_gemini_project_id
OPENROUTER_API_KEY=your_openrouter_api_key
HF_API_KEY=your_hugging_face_api_key
```

> **Security warning:** `pubspec.yaml` currently lists `.env` as a Flutter asset. Flutter assets are bundled into client builds. Remove `.env` from assets and proxy AI calls through a secure backend before distributing a production build. Also rotate any keys that were shipped in a release.

### 4. Configure Cloudinary

Configure the Cloudinary cloud name and upload preset expected by `lib/services/uploadToCloudinary.dart` for your own environment before testing uploads.

### 5. Run the Email / Password-Reset Server

The client verification, password-reset, and admin-email flows currently call `http://localhost:3001`.

```bash
cd email-server
npm install
copy .env.example .env    # Windows
cp .env.example .env      # macOS / Linux
# Fill in Mailjet/SMTP/Firebase values in .env
# Place serviceAccountKey.json in email-server/ (ignored by git)
npm start
```

Email server environment keys:

```env
FIREBASE_DB_URL=
PORT=
MAILJET_API_KEY=
MAILJET_API_SECRET=
FROM_EMAIL=
FROM_NAME=
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=
```

The server uses Mailjet as the primary delivery path and Nodemailer/SMTP as fallback.

### 6. Configure and Deploy Cloud Functions

```bash
cd functions
npm install
copy .env.example .env    # Windows
cp .env.example .env      # macOS / Linux
# Set XAI_API_KEY and any required deployment settings
firebase deploy --only functions
```

Cloud Functions use Node.js 18 and export six HTTPS functions: `askAI`, `analyzeImage`, `health`, `sendTestEmail`, `sendVerificationCode`, and `resetPassword`.

### 7. Initialize the Admin Account

```bash
cd scripts
npm install
# Review and update setup_admin.js for your own environment before running
node setup_admin.js
```

Other scripts:

```bash
node scripts/populate_registered_emails.js
node scripts/migrate_chat_history.js
```

> Review scripts before execution. The repository contains development credentials in some setup code; remove them and rotate any exposed values before sharing or deploying the project.

### 8. Run the Application

```bash
flutter run
```

Target-specific examples:

```bash
flutter run -d chrome
flutter run -d windows
flutter run -d android
flutter run -d ios
```

### 9. Build and Deploy Web Hosting

```bash
flutter build web --release
firebase deploy --only hosting
```

`firebase.json` configures Flutter Web hosting from `build/web` with SPA rewrites to `/index.html`.

---

## Services Reference

### Core Flutter Services (`lib/services/`)

| Service | Responsibility |
|---|---|
| `ai_service.dart` | AI abstraction, provider selection, chat and image-analysis contract |
| `analytics_service.dart` | Teacher analytics aggregation; some time-series are estimated |
| `assignment_service.dart` | Assignment CRUD, submissions, grading, notifications |
| `auth_service.dart` | Sign-up/sign-in, roles, suspension checks, password reset, OAuth methods |
| `background_upload_service.dart` | Background media upload queue, progress, cancel, and retry |
| `bookmark_service.dart` | Course bookmark state |
| `cache_service.dart` | In-memory TTL cache, prefix invalidation, logout cleanup |
| `certificate_service.dart` | Course/quiz certificate issuing and retrieval |
| `chat_history_service.dart` | Legacy/persisted AI chat history per user |
| `chat_repository.dart` | Session/message chat data access |
| `content_filter_service.dart` | Profanity/obfuscation-aware content filtering and reporting |
| `course_notes_service.dart` | Per-course and timestamped video notes |
| `course_recommendation_service.dart` | Weighted heuristic course recommendation scoring |
| `course_service.dart` | Course catalog, enrollment, search, updates |
| `data_preloader_service.dart` | Parallel preloading of critical home/course/profile data |
| `email_verification_service.dart` | Six-digit verification code lifecycle and resend flow |
| `gamification_service.dart` | XP, levels, badges, achievements, bootstrap |
| `gemini_api_service.dart` | Gemini REST provider adapter |
| `learning_stats_service.dart` | Study time, sessions, weekly activity, aggregate stats |
| `maintenance_service.dart` | Maintenance-mode status handling |
| `moderation_service.dart` | User reporting and content flagging |
| `notification_service.dart` | In-app notification creation and streams |
| `offline_service.dart` | Connectivity stream, pinned courses, `keepSynced` management |
| `openrouter_ai_service.dart` | OpenRouter REST provider adapter |
| `payment_service.dart` | Simulated enrollment payment and 20/80 revenue bookkeeping |
| `platform_settings_service.dart` | Platform configuration read/update access |
| `preferences_service.dart` | User preference persistence |
| `qa_service.dart` | Course Q&A questions, replies, votes, pinning, best answers |
| `quiz_service.dart` | Quiz CRUD, attempts, scoring, randomization, pass/fail logic |
| `study_streak_service.dart` | Daily activity and streak calculations |
| `support_service.dart` | Support ticket creation, replies, status, and reopen flow |
| `teacher_feature_service.dart` | Teacher announcements, revenue, progress, engagement, duplication helper |
| `theme_service.dart` | Light/dark theme persistence |
| `thumbnail_service.dart` | Video thumbnail extraction/optimization |
| `uploadToCloudinary.dart` | Cloudinary uploads with `XFile` support and timeouts |
| `user_customization_service.dart` | Dashboard widgets, banners, text size, certificate style, focus mode |
| `user_service.dart` | Profile reads and updates |
| `video_player_widget.dart` | Reusable video player support layer |

### Admin Services (`lib/features/admin/services/`)

| Service | Responsibility |
|---|---|
| `admin_service.dart` | Users, teachers, moderation, analytics, verification, exports, admin operations |
| `admin_feature_service.dart` | Announcements, audit logging, platform settings, bulk helpers, content insights |

---

## Backend Reference

### Cloud Functions (`functions/index.js`)

| Export | Method | Purpose |
|---|---|---|
| `askAI` | HTTP | Proxy AI chat requests to xAI Grok |
| `analyzeImage` | HTTP | Proxy image analysis to xAI Grok Vision |
| `health` | HTTP | Service health/configuration check |
| `sendTestEmail` | HTTP | Test email delivery |
| `sendVerificationCode` | HTTP | Generate and email six-digit verification code |
| `resetPassword` | HTTP | Validate verification freshness, apply reset, send confirmation |

### Email Server (`email-server/server.js`)

| Route | Method | Purpose |
|---|---|---|
| `/send-verification` | POST | Send verification code email |
| `/reset-password` | POST | Validate reset code and update password via Firebase Admin |
| `/send-admin-email` | POST | Send administrative email to a teacher/user |
| `/health` | GET | Health check |

### Maintenance Scripts (`scripts/`)

| Script | Purpose |
|---|---|
| `setup_admin.js` | Seed an initial admin account |
| `populate_registered_emails.js` | Backfill registered email uniqueness data |
| `migrate_chat_history.js` | Dry-run/apply migration with ownership and timestamp preservation |

---

## Testing and Quality

### Automated Checks

```bash
# Run the available Flutter test suite
flutter test

# Run static analysis
flutter analyze

# Format Dart code
dart format .
```

### Current Automated Coverage

- `test/widget_test.dart`: provider-wrapped smoke test that builds `EduVerseApp` inside `MaterialApp`, drains the splash timer, and suppresses expected Firebase initialization errors in the test environment.
- `flutter_lints: ^6.0.0` configured through `analysis_options.yaml`.
- Five analyzer diagnostics are currently ignored in `analysis_options.yaml`: `deprecated_member_use`, `use_build_context_synchronously`, `unnecessary_underscores`, `prefer_interpolation_to_compose_strings`, and `file_names`.

### Manual QA and Repository Evidence

- 24 designed auth/OAuth/reset/security scenarios in `CHANGES_SUMMARY.md`; checkbox status is not a verified execution report.
- 9-point Firebase Rules checklist and Rules Playground guidance in `SECURITY_RULES_GUIDE.md`.
- 31 screenshots across auth, student, teacher, and admin states.
- 89 fix-prefixed commits across the 325-commit history, covering auth, role/account states, quiz scoring, assignment dates, payment payloads, realtime cache invalidation, rules/index permissions, web file handling, async lifecycle safety, responsive overflow, and dark/light visibility.

### Known Test Gaps

- No unit tests for services or models.
- No feature/widget tests beyond the smoke test.
- No Flutter integration tests, golden tests, or coverage report.
- No Firebase Emulator security-rules test suite.
- No Node.js tests for Cloud Functions or the email server.
- No CI workflow or automated deployment pipeline.
- Do not interpret this repository as having a production-grade automated test suite.

---

## Security and Production Readiness

### Implemented Security Controls

- Role-based portal routing after authentication.
- Suspension, pending-teacher, rejected-teacher, and role-mismatch checks during login.
- Six-digit verification codes with 10-minute expiry.
- Reset-code freshness validation (15 minutes) and two-attempt-per-week limit.
- Input validation and error handling across forms and services.
- Content filtering in Q&A flows.
- Audit logging for administrative actions.
- Moderation warnings and notifications.
- Admin optimistic updates with rollback.
- RTDB/Firestore rules with role/ownership checks and default-deny tails for several nodes.
- Secrets referenced through environment variables in the local email server.
- Service account files and `.env` patterns ignored in `.gitignore`.

### Required Hardening Before Public Deployment

1. **Remove and rotate hardcoded development credentials** found in backend/setup code (`functions/index.js`, `scripts/setup_admin.js`) and rotate any credentials that were committed or distributed.
2. **Stop bundling `.env` as a Flutter asset.** Flutter assets are readable by anyone with the client build. Move AI/provider calls to a server-side proxy, remove `.env` from `pubspec.yaml` assets, and rotate client API keys.
3. **Tighten Firebase rules.** Several collaborative, assessment, moderation, payment, and chat nodes currently permit broad authenticated read/write access. `verification_codes`, `password_reset_attempts`, and `verification_code_attempts` have overly permissive read/write paths, and `registered_emails` is readable. Restrict these to owner/role/server-only access and add emulator tests.
4. **Move email/reset services off localhost.** The client hardcodes `http://localhost:3001` in multiple flows. Deploy an HTTPS service, update endpoints, and add origin/authentication/abuse controls.
5. **Protect Admin SDK credentials.** Never ship `email-server/serviceAccountKey.json`; use managed secrets or application default credentials in deployment.
6. **Move trust-sensitive logic server-side.** Enrollment, payment, grading, attempt validation, and profile updates should be validated server-side rather than trusted from client state.
7. **Replace the mock payment flow** with a real payment provider and server-side webhook verification before handling money.
8. **Add abuse protection and monitoring:** request rate limits, anomaly alerts, dependency scanning, audit review, backups, and a documented incident response process.
9. **Expand automated tests and CI:** unit tests, widget/integration tests, Cloud Function tests, rules tests, and automated analyze/test gates.
10. **Verify maintenance notification fan-out** after correcting the plural/singular profile node mismatch.

> Security rules in this repository are a starting point and must be treated as incomplete until audited and tested against the deployed schema.

---

## Known Limitations and Roadmap

### Known Limitations

| Area | Current Limitation |
|---|---|
| Payments | Simulated `mock_payment` flow; no real gateway, settlement, refunds, or PCI scope |
| Offline video | Course data can be pinned, but video files are not downloadable for offline playback |
| Push notifications | No FCM or scheduled local notifications; study reminders are preference UI only |
| AI image analysis | Client adapters report unavailable; xAI Vision Cloud Function is not wired into `AiService` |
| Recommendations | Heuristic weighted scoring, not trained machine learning |
| Teacher analytics | Average watch time and several engagement time-series are estimated, not raw playback telemetry |
| OAuth | Google/GitHub service methods exist, but sign-in UI buttons are placeholders |
| Web data export | Current web `_saveFile` path does not trigger a real browser download |
| Maintenance notifications | Admin fan-out uses legacy plural nodes and needs correction |
| Admin bulk actions | `AdminBulkActionsScreen` is present but not wired to navigation |
| Course duplication | Internal service method exists but is not exposed in teacher UI |
| Content filtering | Applied in Q&A but not uniformly to every user-generated content path |
| Email endpoints | Client uses `localhost:3001`; not deployment-ready |
| Security rules | Broad authenticated access remains in several nodes; not production-hardened |
| Automated testing | One Flutter smoke test; no unit/integration/rules/backend suites or CI |

### Roadmap

- [ ] Replace mock payments with a verified payment provider and server-side webhooks.
- [ ] Add FCM push notifications and scheduled study reminders.
- [ ] Wire xAI Vision image analysis through a secure backend proxy.
- [ ] Add downloadable offline video support where licensing permits.
- [ ] Harden RTDB/Firestore rules and add Firebase Emulator rules tests.
- [ ] Move email/reset and AI endpoints to deployed HTTPS services.
- [ ] Add service unit tests, widget/integration tests, and Node.js function tests.
- [ ] Add GitHub Actions CI for format, analyze, tests, and rules checks.
- [ ] Complete real OAuth sign-in flows for Google and GitHub.
- [ ] Fix web file export and maintenance notification fan-out.
- [ ] Add multi-language/RTL support and fuller accessibility audit.
- [ ] Add production observability, backups, and abuse monitoring.

---

## Project Documentation

| File | Purpose |
|---|---|
| `README.md` | Product overview, setup, architecture, features, and operational notes |
| `RESUME_PROJECT_BRIEF.md` | Verified resume/ATS source material and role-tailored content brief |
| `CAREER_EVIDENCE_EDUVERSE.md` | Supporting repository audit dossier; use `RESUME_PROJECT_BRIEF.md` for authoritative resume claims |
| `SECURITY_RULES_GUIDE.md` | RTDB/Firestore rules explanation and manual testing checklist |
| `SETUP_INSTRUCTIONS.md` | Environment and authentication setup notes |
| `CHANGES_SUMMARY.md` | Feature/change summary and QA scenario checklist |
| `QUICK_START.md` | Short onboarding guide |

---

## Contributing

1. Fork the repository and create a feature branch.
2. Keep changes focused and consistent with existing Flutter/Dart conventions.
3. Run formatting and static checks before opening a pull request:

```bash
dart format .
flutter analyze
flutter test
```

4. Preserve light/dark theme behavior and responsive layouts.
5. Add `mounted` checks after asynchronous gaps in `StatefulWidget` code.
6. Never commit `.env`, service-account JSON files, API keys, or credentials.
7. Add tests when changing services, scoring, permissions, or shared widgets.

---

## Author

**Muhammad Anees**

- **University:** COMSATS University Islamabad
- **Roll Number:** SP23-BSE-030
- **Email:** sp23-bse-030@isbstudent.comsats.edu.pk
- **GitHub:** [@Anees040](https://github.com/Anees040)

---

## License

No open-source license file is included in this repository. EduVerse was developed as part of an academic program at COMSATS University Islamabad. Contact the author for usage permissions.

---

<div align='center'>

**Built with Flutter and Firebase**

</div>
