Welcome to the mandarin-app wiki

This is a new version of the original mandarin training app. 

Below is suggestions to bring some of those earlier ideas into the current release:

1. Tab Navigation for Lessons, Chat, and Progress

    Earlier App: Used a simple tab navigation for "Lessons", "AI Teacher (Chat)", and "Progress".
    Current App: Uses currentSection and bottom navigation, but doesn't have explicit "AI Teacher Chat" or a dedicated progress dashboard.

How to Integrate:

    Add a "Lessons" section to house modular lessons.
    Add an "AI Teacher" section using the ChatInterface.
    Add a "Progress" section/dashboard, similar to ProgressTracker.
    These can become new currentSection options and buttons in your BottomNav.

2. Lesson System

    Earlier App: Defined a static list of lessons, each with title, description, difficulty, words, and completion status.
    Current App: Focused on SRS, rural vocab, and phrase drills, but not structured lesson progress.

How to Integrate:

    Create a lessons array (could live in a JSON or database for scalability).
    Implement a new LessonsSection or LessonsHome component to map and display lessons.
    Use a LessonCard component for each lesson.
    Track lesson completion in user progress (SRS could also reflect lesson progression).

3. AI Teacher (ChatInterface)

    Earlier App: Chat tab with ChatInterface for conversational practice or Q&A.
    Current App: No direct conversational AI teacher interface shown.

How to Integrate:

    Add a new section for "AI Teacher" and render the ChatInterface component.
    Optionally, connect this to lesson context or pronunciation drills for an interactive feel.

4. Progress Dashboard

    Earlier App: Progress tab with ProgressTracker, showing level, XP, streak, and lessons completed.
    Current App: Streak, level, and accuracy are shown, but not as a dedicated dashboard.

How to Integrate:

    Add ProgressTracker or a similar dashboard as a section.
    Show XP, streak, lessons completed, and SRS stats for a more complete user profile.

5. Pronunciation Practice Card

    Earlier App: Card with microphone icon, "Pronunciation Practice", and a button to start.
    Current App: Has tone drills, audio controls, but not a dedicated "start practice" card.

How to Integrate:

    Add a "Pronunciation Practice" card or button in the lessons or home section, tied to your tone drills or speaking drills.
    Hook up the button to launch the appropriate drill or voice recognition module.

6. Component Reuse

    Earlier App: Uses LessonCard, ChatInterface, and ProgressTracker.
    Current App: Modular, so you can bring these over or adapt them.

Example Integration Plan

Add to your current section navigation:
TSX

const sectionMap = {
  home: <HomeSection ... />,
  lessons: <LessonsSection ... />,
  aiTeacher: <ChatInterface />,
  progress: <ProgressTracker progress={userProgress} />,
  // ...other existing sections
}

Add to your BottomNav or menu:

    Lessons
    AI Teacher
    Progress

