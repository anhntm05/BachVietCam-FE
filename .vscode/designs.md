This file tells your AI *what* it is building. It defines the business logic, actors, features, and the specific UI/UX vibe.

```markdown
# Product Design Document: Traditional Instrument E-Learning

Project Owner: Nguyen Thi Minh Anh

## Project Vision
An interactive e-learning platform designed to guide beginners through the lifecycle of learning Vietnamese traditional instruments. The UX should reflect a "modern-traditional fusion"—using clean, contemporary web design (AntD) to present classical cultural heritage.

## User Roles (Actors)
1. Guest: Can view the Home page, browse basic instrument history, and see platform features. Prompted to sign up to access theory lessons and the AI evaluator.
2. Accounted User (Learner): Has full access to instrument theory pages, how-to-play guides, and the core AI Audio Evaluation feature. Their progress and evaluation history are tracked in their profile.
3. Admin: Has a dashboard to manage users, update theory content, and view platform usage statistics.

## Core Features
1. Instrument Hubs: Dedicated, structured learning pages for 7 specific instruments:
   - Đàn Bầu (Monochord)
   - Đàn Nhị (Two-stringed fiddle)
   - Sáo Trúc (Bamboo flute)
   - Trống Dân Tộc (Traditional drums)
   - Đàn Nguyệt (Two-stringed moon lute)
   - Đàn Tranh (16-string zither)
   - Đàn Tỳ Bà (Four-stringed lute)
2. AI Audio Evaluator: The killer feature. Users record their playing directly in the browser. The audio is sent to an AI backend, which returns specific feedback on pitch, rhythm, and technique.

## Page Specifications

### 1. Home Page (`/`)
- Hero Section: High-quality background image/video of traditional instruments with a modern, bold CTA ("Start Your Musical Journey").
- Instrument Grid: AntD Cards showcasing the 7 instruments. Clicking one navigates to its specific page.
- Feature Highlight: A section demonstrating how the AI audio evaluation works (mockup/graphic).
- Target Vibe: Inviting, structured, bridging the gap between ancient art and modern tech.

### 2. Theory Pages (`/instruments/:name`)
*Each of the 7 instruments follows this identical layout structure for consistency:*
- Header: Instrument name and a hero image.
- Section 1: History & Origins: Typography-heavy section explaining cultural significance.
- Section 2: Anatomy & Theory: Diagram of the instrument (using AntD Image component) and basic music theory specific to it (e.g., tuning).
- Section 3: How to Play: Step-by-step text/video guidelines on posture and basic notes.
- Section 4: Practice & AI Evaluation (Protected Route):
  - An interactive component where the user selects an exercise.
  - An Audio Recorder UI (Start/Stop/Playback).
  - A results container that displays the AI feedback (Score out of 100, Pitch accuracy, Rhythm accuracy, and textual advice).