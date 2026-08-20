# KEMSA-Tiati Inventory Sync (Retry/Backoff Prototype)

**The Meridian Pivot — Sprint 2, Assignment 1**

## 🌍 Live Demo
🔗 **[https://kemsa-tiati-sync.onrender.com]**  
*(Visit `/sync?drug=AL20` to trigger the retry simulation and watch the logs)*

## 🎯 What it does
This is a fault-tolerant Python prototype designed for the Kenyan health sector, specifically addressing intermittent network connectivity in rural areas like **Tiati Sub-County, Baringo**. 

It implements an **Exponential Backoff with Jitter** decorator to ensure that critical drug inventory requests (e.g., Anti-Malarials) to the Kenya Medical Supplies Authority (KEMSA) do not fail permanently due to transient network drops. 

## ⚙️ Tech Stack
- Python 3.11
- Flask (Lightweight web framework for live demo)
- Native `time` and `random` modules for backoff/jitter logic

## 🚀 How to Run Locally
1. Create a virtual environment: `python -m venv venv`
2. Activate it: `source venv/bin/activate` (Mac/Linux) or `venv\Scripts\activate` (Windows)
3. Install dependencies: `pip install -r requirements.txt`
4. Run the app: `python app.py`
5. Open your browser to: `http://localhost:5000/sync?drug=AL20`

## 📓 Learning & Blocker Journal
The complete log of my independent learning process is documented in [BLOCKER_JOURNAL.md](./BLOCKER_JOURNAL.md).

## 👤 Author
[Austine Brian] | Solo Build — Days 1 and 2