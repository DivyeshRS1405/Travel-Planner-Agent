
# 🧳 Travel Planner Agent – AI-Based Smart Trip Planner

## 📌 Project Overview

**Travel Planner Agent** is an **AI-powered assistant** designed to simplify and personalize the travel planning experience. It helps users discover destinations, build intelligent itineraries, recommend transport and accommodation, and manage real-time trip adjustments.

This project is built using **IBM Granite AI models** and **IBM Cloud Lite** for intelligent processing and cloud deployment.

---

## 🧠 Key Features

- ✈️ Personalized destination and itinerary suggestions
- 📍 Real-time integration with APIs (Flights, Hotels, Weather, Maps)
- 🧠 Natural language processing using IBM Granite for user intent detection
- 📆 Dynamic itinerary building and optimization
- 📲 Alerts and notifications for bookings, delays, and weather changes
- ☁️ Cloud-based deployment using IBM Cloud Lite

---

## 🔧 Technologies Used

- **Frontend**: React.js / HTML5 / CSS3 (or any web frontend)
- **Backend**: Python / Node.js (Flask or Express)
- **AI/NLP**: IBM Granite Foundation Models
- **Cloud**: IBM Cloud Lite (Functions, Cloudant/DB2, API Connect)
- **APIs Integrated**: 
  - Flight & Hotel Booking APIs (e.g., Amadeus/RapidAPI)
  - Google Maps API
  - OpenWeatherMap API

---

## 🏗️ System Architecture

```
User Interface (Web/Mobile)
      ↓
IBM Granite NLP Engine
      ↓
Business Logic Layer (Trip Generator, Recommendations)
      ↓
Data Integration Layer (Flight/Hotel/Weather APIs)
      ↓
Database (IBM Cloudant / DB2)
      ↓
Deployment (IBM Cloud Lite + Functions)
```

---

## 🚀 How to Run the Project

1. **Clone the Repository**
   ```bash
   git clone https://github.com/your-username/travel-planner-agent.git
   cd travel-planner-agent
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt  # For Python backend
   npm install                      # For frontend (if using React)
   ```

3. **Setup IBM Cloud Services**
   - Create an IBM Cloud account
   - Deploy serverless functions (IBM Cloud Functions)
   - Configure Granite model access and API keys
   - Set up Cloudant/DB2 database

4. **Run the Application**
   ```bash
   python app.py                    # Backend server
   npm start                        # Frontend server
   ```

---

## 📊 Sample Screenshots (Optional)

- User Input Form
- Generated Itinerary
- Real-time Alerts / Notifications

---

## 🔮 Future Enhancements

- Voice Assistant Integration
- Multi-language support
- Collaborative group travel planning
- AR previews for locations
- Machine learning-based budget optimization

---

## 📚 References

- [IBM Granite Foundation Models](https://www.ibm.com/blog/ibm-granite-foundation-models)
- [IBM Cloud Docs](https://cloud.ibm.com/docs)
- [Google Maps API](https://developers.google.com/maps)
- [OpenWeatherMap API](https://openweathermap.org/api)

---

## 👨‍💻 Authors

- **Divyesh** – Final Year B.Tech Computer Engineering  

