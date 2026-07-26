# 🚌 Sequential Multi-Agent Bus Ticket Booking Chatbot

An AI-powered **Bus Ticket Booking Chatbot** developed using a **Sequential Multi-Agent Architecture**. The chatbot understands natural language travel requests, searches available buses, validates seat selection, calculates fare, and generates a booking confirmation. Each AI agent is responsible for a specific task and passes its output to the next agent, ensuring a smooth and organized booking process.

---

# 📌 Project Overview

This project demonstrates how **Sequential Multi-Agent Systems** can automate the complete bus ticket booking process.

Instead of using a single AI model for all tasks, the workflow is divided into multiple specialized agents. Each agent performs one responsibility and communicates with the next agent until the booking is successfully completed.

---

# 🚀 Features

- Natural Language Travel Request Processing
- AI-powered Journey Information Extraction
- Bus Search from Dataset
- Seat Selection and Validation
- Automatic Fare Calculation
- Unique Booking ID Generation
- Booking Confirmation Generation
- Interactive Gradio User Interface
- Sequential Multi-Agent Workflow

---

# 🏗️ System Architecture

```
                User
                  │
                  ▼
     Journey Details Agent
                  │
                  ▼
        Bus Search Agent
                  │
                  ▼
      Seat Selection Agent
                  │
                  ▼
     Fare Calculation Agent
                  │
                  ▼
 Booking Confirmation Agent
                  │
                  ▼
         Final Ticket
```

---

# 🤖 Sequential Multi-Agent Architecture

The project consists of **5 Sequential AI Agents**.

Each agent performs one dedicated task and forwards its output to the next agent.

| Agent | Responsibility |
|--------|----------------|
| Journey Details Agent | Extracts journey information from user input |
| Bus Search Agent | Searches matching buses from dataset |
| Seat Selection Agent | Validates bus and selected seat |
| Fare Calculation Agent | Generates booking details and calculates fare |
| Booking Confirmation Agent | Creates final booking confirmation |

---

# 🔹 Agent Responsibilities

## 1️⃣ Journey Details Agent

### Responsibility

- Reads the user's travel request
- Understands natural language
- Extracts:
  - Source City
  - Destination City
  - Journey Date
- Converts information into structured JSON

### Input

```
I want to travel from Chennai to Madurai on 30 July
```

### Output

```json
{
  "From_City": "Chennai",
  "To_City": "Madurai",
  "Journey_Date": "30 July"
}
```

### Sends Output To

➡️ Bus Search Agent

---

## 2️⃣ Bus Search Agent

### Responsibility

- Receives source and destination
- Searches available buses
- Filters matching routes
- Displays available buses

### Input

- From City
- To City

### Output

- Available Bus List

### Sends Output To

➡️ Seat Selection Agent

---

## 3️⃣ Seat Selection Agent

### Responsibility

- Receives available buses
- Validates Bus ID
- Checks seat availability
- Confirms selected seat

### Input

- Bus List
- Bus ID
- Seat Number

### Output

- Selected Bus
- Selected Seat

### Sends Output To

➡️ Fare Calculation Agent

---

## 4️⃣ Fare Calculation Agent

### Responsibility

- Generates Booking ID
- Retrieves fare
- Collects journey details
- Creates booking information

### Output

- Booking ID
- Bus Name
- Operator Name
- Bus Type
- Departure Time
- Arrival Time
- Seat Number
- Fare

### Sends Output To

➡️ Booking Confirmation Agent

---

## 5️⃣ Booking Confirmation Agent

### Responsibility

- Receives booking information
- Generates booking confirmation
- Displays final ticket

### Output

```
Booking Confirmed

Booking ID
Passenger Details
Journey Details
Bus Details
Seat Number
Fare
```

---

# 🔄 Agent Communication

The project follows a **Sequential Communication Model**.

Each agent receives output from the previous agent and passes processed information to the next agent.

```
User
 │
 ▼
Journey Details Agent
 │
 │ Journey Information
 ▼
Bus Search Agent
 │
 │ Available Buses
 ▼
Seat Selection Agent
 │
 │ Selected Bus
 ▼
Fare Calculation Agent
 │
 │ Booking Details
 ▼
Booking Confirmation Agent
 │
 ▼
Final Booking Ticket
```

---

# 📊 Agent Communication Flow

| Step | Sender | Receiver | Data Passed |
|------|----------|---------------------------|-----------------------------|
| 1 | User | Journey Details Agent | Natural Language Query |
| 2 | Journey Details Agent | Bus Search Agent | From City, To City, Journey Date |
| 3 | Bus Search Agent | Seat Selection Agent | Available Bus List |
| 4 | Seat Selection Agent | Fare Calculation Agent | Selected Bus and Seat |
| 5 | Fare Calculation Agent | Booking Confirmation Agent | Booking Information |
| 6 | Booking Confirmation Agent | User | Booking Ticket |

---

# 🛠️ Technologies Used

- Python
- Groq LLM
- Llama 3.3 70B Versatile
- Gradio
- Pandas
- JSON
- UUID
- Google Colab

---

# 📂 Project Workflow

1. User enters travel request.
2. Journey Details Agent extracts travel information.
3. Bus Search Agent searches matching buses.
4. User selects bus and seat.
5. Seat Selection Agent validates the selection.
6. Fare Calculation Agent prepares booking details.
7. Booking Confirmation Agent generates the final ticket.

---

# 📈 Architecture Summary

| Feature | Description |
|---------|-------------|
| Architecture | Sequential Multi-Agent |
| Total AI Agents | 5 |
| Communication | Sequential (Agent-to-Agent) |
| Parallel Processing | No |
| Memory Sharing | No |
| Supervisor Agent | No |
| Router Agent | No |
| User Interface | Gradio |
| Programming Language | Python |
| Dataset | Bus Information CSV |
| LLM | Groq Llama 3.3 70B Versatile |

---

# 📸 Sample User Query

```
Book a bus from Chennai to Madurai on 30 July
```

---

# ✅ Sample Output

```
Journey Details Extracted

Available Buses

Bus Selected

Seat Confirmed

Fare Calculated

Booking Confirmed

Booking ID : BK1025
Operator : ABC Travels
Bus Type : AC Sleeper
Seat : U5
Fare : ₹850
```

---

# 🎯 Key Learning Outcomes

- Sequential Multi-Agent Architecture
- Agent-to-Agent Communication
- Natural Language Processing using LLM
- AI Workflow Automation
- Bus Ticket Booking System Design
- Gradio-based Interactive Application
- Structured Data Processing
- Real-world Multi-Agent Application

---

# 👨‍💻 Author

**R.Sugumar, M.B.A.,**

Focused on developing intelligent Multi-Agent AI applications for real-world business solutions.

---
