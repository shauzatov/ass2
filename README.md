# Weather & News API (Express Backend)

## Project Overview

This project is a backend REST API developed using **Node.js** and **Express**.
The application demonstrates how external APIs can be used on the server side
and how data can be securely provided to the frontend.

All third-party API requests are processed only on the backend.
API keys are stored in environment variables to prevent exposure of sensitive data.

The project implements two main features:
- Fetching top news headlines from the United States
- Fetching current weather data for the city of Astana

---

## Technologies Used

- Node.js
- Express.js
- Axios
- OpenWeather API
- NewsAPI

---

## Installation and Setup

Install dependencies:

bash
npm install
Create a .env file in the root directory and add your API keys:

init
OPENWEATHER_API_KEY=your_openweather_key
NEWS_API_KEY=your_newsapi_key
Start the server:

bash
node server.js
The server will run at:

arduino
http://localhost:3000
API Endpoints
Weather API
GET /api/weather

Returns current weather information for a given city.

Query Parameters:

city — city name

Example Request:

http
GET /api/weather?city=Astana
Screenshot scr2 shows the weather data for Astana returned by this endpoint.
![scr2.png](res/scr2.png)
News API
GET /api/news

Returns top news headlines for a selected country.

Query Parameters:

country — country code (ISO 3166-1)

Example Request:

http
GET /api/news?country=US
Screenshot scr1 demonstrates fetching the latest news from the United States.
![scr1.png](res/scr1.png)
Key Features
API requests handled exclusively on the backend

Secure storage of API keys using environment variables

RESTful architecture

Clear and simple endpoint structure

Easy integration with frontend applications

Conclusion
This project illustrates how to build a basic backend service using Express.
It demonstrates working with external APIs, handling environment variables,
and returning structured JSON data that can be consumed by a frontend.