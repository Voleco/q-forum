# q-forum


A open-source forum focused on creating deep, interactive, and narrative-driven dialogues.

---

## 🌟 Vision

`q-forum` is not just another bulletin board. It's a platform designed to foster meaningful conversations through a unique, built-in **Interactive Questionnaire System**. Imagine a place where users can create and experience branching narratives, dialogue-based surveys, and story-driven interactions, all within a community-driven forum.

##  Feature: Open Source & Open Spec

Our development is guided by two core principles.

### 1. Open Source
`q-forum` is free and open-source software, licensed under the [MIT License](LICENSE). We believe in the power of community collaboration. We welcome contributions of all kinds, from code and documentation to ideas and feedback.

### 2. Open Spec: Development via "Spec Coding"
"Open Spec" is our commitment to transparency and precision in the development process. It means that **our code is built upon clear, public, and verifiable specifications**. This is not just a philosophy; it's our development methodology.

For `q-forum`, "Spec Coding" means:

*   **API-First with OpenAPI:** Our backend API is defined and documented using the OpenAPI standard *before* or *during* implementation. This public contract ensures that frontend and backend development can happen in parallel with perfect clarity. The API specification itself is a core, version-controlled artifact of the project. (FastAPI makes this seamless!)

*   **Behavior-Driven with Tests:** The behavior of our system is specified by a comprehensive test suite. Each feature is accompanied by tests that act as a living, executable specification. If the tests pass, the system works as specified. This TDD/BDD approach guarantees quality and makes the system's logic transparent to all contributors.

This dual-spec approach ensures that `q-forum` is not just open in its source code, but also in its design, architecture, and behavior.

## ✨ Features

### 🎯 Core Forum Functionality
*   User Authentication (Register, Login, JWT-based)
*   Create, Read, Update, Delete (CRUD) for Posts and Replies
*   User Profiles

### 💎 Unique Feature: Interactive Questionnaire System
*   **Narrative Builder:** Users can create "scripts" with branching paths, similar to a visual novel or Galgame.
*   **Dialogue Interface:** Present questions and statements in a conversational, chat-like UI instead of cold, static forms.
*   **Smart Branching:** Implement conditional logic based on user input (e.g., keyword matching, number ranges) to create dynamic and personalized experiences.

### 🚀 Planned Enhancements
*   Rich Text Editor
*   Upvote/Downvote System
*   Real-time Notifications
*   Content Moderation Tools
*   Advanced NLP-based branching in questionnaires

## 🛠️ Tech Stack

*   **Backend:** **Python 3.10+**, **FastAPI**
*   **Frontend:** **Vue 3** (using Vite)
*   **Database:** PostgreSQL (Planned)

## 🚀 Getting Started

### Prerequisites
*   Python 3.10+
*   Node.js 18+ and npm
*   Git

### Installation

1.  **Clone the repository:**
   TODO
    
    
3.  **Setup the Backend:**
    TODO
    
4.  **Setup the Frontend:**
    TODO
    
## ❤️ Contributing

TODO

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
