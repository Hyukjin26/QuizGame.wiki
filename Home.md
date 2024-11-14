# Quiz Game Project

Welcome to the Quiz Game Project! This project implements a simple quiz game using Java sockets, featuring a multi-threaded server and a graphical client interface.

## Features
- **Multi-threaded Server**: Supports multiple clients simultaneously.
- **Graphical User Interface (GUI)**: User-friendly client interface for answering questions.
- **Dynamic Question Handling**: Displays questions and evaluates answers in real-time.
- **Score Tracking**: Provides feedback and calculates the final score for each client.

# Getting Started

## System Requirements
- **Java Development Kit (JDK)**: Version 17 or higher
- **Git**: For version control
- **Operating System**: Windows, macOS, or Linux

## Installation
1. Clone the repository:
2. Navigate to the project directory:
3. Compile the code:

## Running the Application
### Server
1. Start the server:
2. The server will listen on port `1234`.

### Client
1. Start the client GUI:
2. Enter the answers via the graphical interface.

# Project Structure

The project consists of the following key files:

- **QuizServer.java**: Multi-threaded server handling multiple client connections and managing quiz questions.
- **QuizClientGUI.java**: GUI-based client interface for answering quiz questions.
- **QUESTIONS (Optional)**: External file to store quiz questions (if implemented).
- **README.md**: Basic documentation for the project.


# How It Works

## Server
1. The server listens on port `1234` for incoming client connections.
2. For each client, the server creates a separate thread to handle the quiz session.
3. The server:
   - Sends quiz questions.
   - Receives answers.
   - Evaluates the answers and sends feedback.
   - Tracks the client's score and provides a final score at the end.

## Client
1. The client connects to the server using the GUI.
2. The client:
   - Receives questions and displays them in the GUI.
   - Sends selected answers back to the server.
   - Receives feedback and score updates.

### Server-Client Communication
- Communication is based on predefined message formats:
  - **QUESTION**: Sent by the server to display a question.
  - **ANSWER**: Sent by the client to submit an answer.
  - **FEEDBACK**: Sent by the server to provide feedback.
  - **END**: Sent by the server to indicate the end of the quiz.

# FAQ

### 1. How do I change the server port?
- Modify the `PORT` constant in `QuizServer.java` and recompile the code.

### 2. Can I add more questions to the quiz?
- Yes, add questions to the `QUESTIONS` array in `QuizServer.java` and ensure that the corresponding answers are added to the `ANSWERS` array.

### 3. What should I do if the client cannot connect to the server?
- Ensure that:
  - The server is running on the specified IP and port.
  - The client is using the correct server IP and port.
  - There are no firewall or network restrictions.

### 4. Can I run this project on macOS or Linux?
- Yes, as long as the system meets the Java requirements.