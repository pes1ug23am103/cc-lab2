# 🧪 Monolithic Application Performance Optimization Lab  
**Course:** Cloud Computing  
**Student SRN:** PES1UG23AM103  
**Framework:** FastAPI  
**Load Testing Tool:** Locust  

---

## 📌 Objective of the Lab
The objective of this lab is to:
- Build a **monolithic FastAPI application**
- Identify **performance bottlenecks**
- Perform **load testing using Locust**
- Optimize slow endpoints
- Validate performance improvement using metrics and screenshots

---

## 🧰 Technologies Used
- Python 3.x  
- FastAPI  
- Uvicorn  
- SQLite  
- Jinja2 Templates  
- Locust  

---

## 📂 Project Structure
```
Monolith_CC_Lab-2/
│
├── main.py
├── database.py
├── checkout/
│   └── __init__.py
├── locust/
│   ├── events_locustfile.py
│   ├── myevents_locustfile.py
│   └── checkout_locustfile.py
├── templates/
│   ├── register.html
│   ├── login.html
│   ├── events.html
│   ├── my_events.html
│   ├── checkout.html
│   └── error.html
├── requirements.txt
└── README.md
```

---

## ⚙️ Step 1: Environment Setup

### Create virtual environment
```bash
python -m venv .venv
```

### Activate virtual environment (Windows)
```powershell
.\.venv\Scripts\Activate.ps1
```

### Install dependencies
```bash
pip install -r requirements.txt
```

---

## ▶️ Step 2: Run FastAPI Server
```bash
python -m uvicorn main:app --reload
```

Open browser:
```
http://localhost:8000
```

---

## 🧪 Step 3: Load Testing with Locust

### Start Locust
```bash
python -m locust -f locust/<locust_file>.py
```

Open:
```
http://localhost:8089
```

---

## 🧪 Step 4: Checkout Optimization

### Run test
```bash
python -m locust -f locust/checkout_locustfile.py
```

- Optimized inefficient logic in `checkout_logic()`
- Improved response time

Screenshots: **SS4, SS5**

---

## 🧪 Step 5: `/events` Optimization

### Before Optimization
CPU-intensive loop caused delay.

Run test:
```bash
python -m locust -f locust/events_locustfile.py
```

Screenshot: **SS6**

### Optimization
Removed unnecessary loop.

Screenshot: **SS7**

---

## 🧪 Step 6: `/my-events` Optimization

### Before Optimization
Dummy loop slowed response.

Run test:
```bash
python -m locust -f locust/myevents_locustfile.py
```

Screenshot: **SS8**

### Optimization
Removed dummy loop.

Screenshot: **SS9**

---

## 📊 Conclusion
- Performance bottlenecks were identified
- APIs were optimized successfully
- Load testing validated improvements

---

## 👨‍🎓 Student Details
- **SRN:** PES1UG23AM103
- **Lab:** Cloud Computing – Monolithic Applications
