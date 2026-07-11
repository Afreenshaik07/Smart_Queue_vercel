# 🚀 SmartQueue - AI-Powered Real-Time Queue Management System

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Flask](https://img.shields.io/badge/Flask-2.0-black)
![Socket.IO](https://img.shields.io/badge/Socket.IO-RealTime-green)
![Supabase](https://img.shields.io/badge/Database-Supabase-success)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-scikit--learn-orange)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-black)

## 📌 Overview

**SmartQueue** is an AI-powered real-time queue management system designed to eliminate long physical waiting lines in hospitals, banks, clinics, government offices, and other service centers.

Users can join a queue remotely using their mobile device, monitor their live queue position, receive automatic email notifications, and get AI-based estimated waiting times powered by Machine Learning.

Administrators can efficiently manage queues through an intuitive dashboard with real-time updates using WebSockets.

---

# ✨ Features

### 👤 User Features

- Join queue digitally
- Live queue position tracking
- AI-based wait time prediction
- Automatic email notifications
- Mobile-friendly interface
- Priority-based queue system
- Real-time queue updates

---

### 🛠 Admin Features

- Secure Admin Dashboard
- View all active queue members
- Serve next customer
- Real-time queue monitoring
- Automatic notification triggering
- Queue analytics
- Dynamic wait time updates

---

# 🧠 Machine Learning

SmartQueue uses **Linear Regression** from **Scikit-learn** to estimate customer waiting time.

### Prediction Features

- Queue Position
- Queue Length
- Hour of Day

### Model Workflow

```
Historical Queue Data
          │
          ▼
Train Linear Regression Model
          │
          ▼
Predict Waiting Time
          │
          ▼
Display Estimated Wait
```

The model retrains periodically using newly collected queue service data to continuously improve prediction accuracy.

---

# ⚡ Real-Time Communication

SmartQueue uses **Flask-SocketIO** for instant updates.

Whenever:

- User joins queue
- Queue advances
- Admin serves customer
- Queue status changes

All connected clients receive updates instantly without refreshing the page.

---

# 📧 Smart Email Notifications

Automatic notifications are sent using Gmail SMTP.

### Notification Types

✅ Queue Joined

✅ Almost Your Turn

✅ You're Next

✅ Queue Completed

This improves customer experience by allowing users to wait remotely instead of standing in line.

---

# 🏗 Tech Stack

## Backend

- Python
- Flask
- Flask-SocketIO

## Frontend

- HTML5
- CSS3
- JavaScript

## Machine Learning

- Scikit-learn
- Joblib
- NumPy
- Pandas

## Database

- Supabase PostgreSQL

## Deployment

- Vercel

## Notifications

- Gmail SMTP

---

# 📂 Project Structure

```
SmartQueue
│
├── app.py
├── config.py
├── ml_model.py
├── queue_manager.py
├── queue_logic.py
├── notifications.py
├── requirements.txt
├── supabase_setup.sql
├── vercel.json
│
├── static/
│   ├── css/
│   ├── js/
│   └── assets/
│
├── templates/
│   ├── index.html
│   └── admin.html
│
└── README.md
```

---

# ⚙️ System Architecture

```
                 User
                   │
                   ▼
          Join Queue Request
                   │
                   ▼
            Flask Backend
                   │
        ┌──────────┴──────────┐
        ▼                     ▼
 Supabase Database     Machine Learning
        │                     │
        ▼                     ▼
 Queue Updated        Predict Wait Time
        │                     │
        └──────────┬──────────┘
                   ▼
           Socket.IO Broadcast
                   │
                   ▼
      Live Dashboard Updates
                   │
                   ▼
        Email Notifications
```

---

# 📊 Queue Priority

Customers are served using the following priority:

| Priority | Level |
|----------|---------|
| 🚑 Emergency | Highest |
| 👴 Senior Citizen | Medium |
| 👤 Normal | Standard |

Sorting Order

1. Emergency
2. Senior
3. Normal
4. Join Time

---

# 🗄 Database

SmartQueue uses **Supabase PostgreSQL**.

Main table:

```
queue_entries
```

Stores

- User Name
- Email
- Queue Position
- Priority
- Join Time
- Served Time
- Estimated Wait Time

---

# 🔌 REST APIs

## Join Queue

```
POST /api/join
```

Adds a customer to the queue.

---

## Queue Status

```
GET /api/status
```

Returns current queue information.

---

## Serve Next Customer

```
POST /api/serve_next
```

Removes current customer and updates queue.

---

# 🔄 Socket.IO Events

### Client → Server

```
join_queue
```

```
serve_next
```

---

### Server → Client

```
queue_updated
```

```
wait_prediction
```

```
notification
```

---

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/Afreenshaik07/Smart_Queue_vercel.git

cd Smart_Queue_vercel
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Configure Environment Variables

```
SUPABASE_URL=

SUPABASE_KEY=

EMAIL_ADDRESS=

EMAIL_PASSWORD=

ADMIN_ID=

ADMIN_PASSWORD=
```

---

## Setup Database

Open Supabase SQL Editor.

Run:

```
supabase_setup.sql
```

---

## Start Application

```bash
python app.py
```

Application runs at

```
http://localhost:5000
```

---

# 🌐 Deployment

SmartQueue is configured for deployment on **Vercel**.

Deployment Steps

1. Push project to GitHub

2. Import repository into Vercel

3. Configure Environment Variables

4. Deploy

---

# 🔒 Security

- Environment variables for secrets
- Admin authentication
- Secure database connection
- Passwords never stored in source code

---

# 📈 Future Enhancements

- QR Code Queue Joining
- SMS Notifications
- WhatsApp Integration
- Voice Announcements
- Multi-Branch Queue Management
- Analytics Dashboard
- Deep Learning Wait Prediction
- Mobile Application
- Appointment Scheduling
- AI Chatbot Support

---

# 📷 Screenshots

> Add screenshots of:

- Home Page
- Queue Dashboard
- Admin Panel
- Live Queue Status
- Email Notification

---

# 🤝 Contributing

Contributions are welcome.

1. Fork Repository

2. Create Feature Branch

```bash
git checkout -b feature-name
```

3. Commit Changes

```bash
git commit -m "Added new feature"
```

4. Push

```bash
git push origin feature-name
```

5. Open Pull Request

---
Vercel:
https://smrtqueue.vercel.app/

GitHub:
https://github.com/Afreenshaik07

---

# 📄 License

This project is licensed under the MIT License.

