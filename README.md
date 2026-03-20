# GigShield
AI-powered parametric insurance platform for gig workers that provides automatic payouts during income loss caused by weather and external disruptions 
# AI-Powered Parametric Insurance for Gig Workers

## Problem Statement
Delivery partners lose income due to external conditions like rain, pollution, and extreme heat. There is no existing system to protect their earnings during such disruptions.

## Proposed Solution
We propose an AI-powered parametric insurance platform that automatically compensates delivery workers when predefined environmental conditions occur.

## Target Persona
Food delivery workers (Swiggy/Zomato partners).

## Scenario
A delivery worker is unable to work due to heavy rainfall. The system detects this and automatically credits compensation.

## System Workflow
- User registers
- Weekly premium is calculated
- System monitors weather and conditions
- Disruption detected
- Claim triggered automatically
- Fraud check performed
- Payout credited

## Weekly Premium Model
- Base premium: ₹20/week
- High-risk area: +₹10
- High pollution zone: +₹5

## Parametric Triggers
- Rain > 50mm → payout
- AQI > 300 → payout
- Temperature > 45°C → payout

## AI/ML Integration
- Risk-based premium calculation
- Fraud detection using location data

## Tech Stack
- Frontend: React
- Backend: Node.js / Flask
- Database: MongoDB
- APIs: Weather API
- Payment: Razorpay (test mode)

## Platform Choice
Web-based platform for easy accessibility.

## Future Scope
- Real payment integration
- Expansion to other gig workers
