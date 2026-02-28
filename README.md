Procrastino
Basic Details

Team Name: CodeX

Team Members

Member 1: Devananda S - Model Engineering College Thrikkakara

Member 2: Sreya Jaison - Model Engineering College Thrikkakara

Hosted Project Link

🔗 https://sreyajaison.github.io/procrastino/
Project Description

Procrastino is a calming aesthetic focus timer web application designed to reduce distractions and improve productivity.
It tracks tab switching, calculates a focus score, and provides performance feedback inside a beautifully designed environment.

The Problem Statement

Students and professionals struggle with procrastination and digital distractions while studying or working. Constant tab switching, social media usage, and lack of structured focus time reduce productivity and performance.

The Solution

Procrastino creates a distraction-aware focus environment with:

A countdown-based focus timer

Real-time tab-switch detection

Distraction tracking

Performance scoring system

Motivational feedback & calming UI

It transforms focus sessions into a mindful and visually engaging experience.

Technical Details
Technologies/Components Used
For Software:

Languages used:

HTML5

CSS3

JavaScript (Vanilla JS)

Frameworks used:

None (Pure frontend implementation)

Libraries used:

Google Fonts

Tools used:

VS Code

Git

GitHub

Browser LocalStorage API

Features
⏳ Feature 1: Focus Countdown Timer

Golden bold countdown display

Pause / Resume / Reset buttons

Auto start after motivational popup

⚠️ Feature 2: Distraction Detection

Detects tab switching during active session

Increments distraction counter

Shows alert with warning message

Plays alarm sound

🎵 Feature 3: Calming Atmosphere

Dark blurred nature/ocean background

Calming wave music

Single click → Play

Double click → Stop

📊 Feature 4: Results & Scoring System

Displays number of distractions

Shows most distracted app (logic-based)

Score decreases as distractions increase

Report grading system (Excellent, Very Good, Good, Average)

End session popup with motivational quote

Implementation
For Software
Installation

No installation required.

Simply clone the repository:

git clone https://github.com/your-username/procrastino.git
Run

Open the main file in your browser:

Open index.html

No backend or server setup required.

Project Documentation
Screenshots
Screenshot 1 – Focus Timer Page


Displays the golden countdown timer with pause, resume, reset buttons and calming background.

Screenshot 2 – Distraction Alert


Shows red alert popup when tab switching is detected.

Screenshot 3 – Results Page


Displays distraction count, score, and report grading.

Diagrams
System Architecture

User → Focus Timer (JavaScript Logic)
    ↓
Tab Switch Detection (Visibility API)
    ↓
Distraction Count (LocalStorage)
    ↓
Results Page (Score Calculation & Report)

Explanation:

Timer runs using JavaScript setInterval()

Tab detection uses document.visibilitychange

Distraction data stored using localStorage

Results page calculates score dynamically

Application Workflow

User opens Procrastino

Clicks Focus Timer

Motivational popup appears

Timer starts

If user switches tab → distraction count increases

Timer ends

Results page shows performance

Additional Documentation
API Documentation

Not applicable (Frontend-only project).

Data is stored locally using browser localStorage.

Project Demo
Video

🎥 https://drive.google.com/file/d/1MbZHsPo0ZlzWe5BjmqayE-Q_RSRWgDkQ/view?usp=drive_link

The demo video demonstrates:

Starting a focus session

Triggering distraction alert

Score calculation

Report grading system

Final motivational popup

Additional Demos

Live website link

GitHub repository link

AI Tools Used (For Transparency Bonus)

Tool Used: ChatGPT

Purpose:

UI enhancement suggestions

Debugging JavaScript logic

README structuring

Optimization recommendations

Key Prompts Used:

"Create a distraction tracking system in JavaScript"

"Design a calming focus timer UI"

"Generate scoring logic based on distractions"

Percentage of AI-generated code: ~30%

Human Contributions:

Complete project architecture design

UI theme customization

Business logic implementation

Testing & integration

Feature planning

Team Contributions

Sreya Jaison:

Frontend development

Timer logic

Distraction detection system

Devananda S:

UI/UX design

Results logic implementation

Documentation

License

Made with ❤️ at TinkerHub



