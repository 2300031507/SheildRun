# ShieldRun

## Inspiration
India has millions of gig workers delivering groceries and food for platforms like Zepto, Blinkit, Zomato, and Swiggy. A gig worker is someone who works on a per-task, per-delivery, or per-ride basis. They are not full-time employees. They get paid per job completed. They work with no fixed salary and no safety net.

External disruptions such as heavy rain, floods, extreme heat, and pollution can reduce their working hours and efficiency, causing **20 to 30 percent income loss**. When these disruptions occur, they are completely outside the rider's control — yet nobody compensates them for the lost time.

What made this personal was a real quote from a delivery partner: *"If the delivery is delayed, I get a pay cut."* When it rains, customers are charged a surge fee but riders get almost nothing extra. Then customers give low ratings because of weather-caused delays, which reduces the rider's future order allocation and cuts their incentives. The rider suffers from every angle — and none of it is their fault.

The challenge that drove us was this — if you charge a full-time rider who earns more and a part-time rider who earns less the same premium, it would not be AI-powered or fair. Our AI had to understand the difference between a part-time student delivering food and a full-time father as the sole breadwinner — and treat them differently. That is what inspired **ShieldRun**.

## What it does
**ShieldRun** is an AI-powered parametric income insurance platform for Q-commerce delivery riders working with Zepto and Blinkit. The rider pays a small weekly premium based on their earnings. When an external disruption is detected in their zone — heavy rain, extreme heat, severe AQI, a dark store shutdown, or a platform outage — ShieldRun automatically triggers a payout. **No forms, no calls, no waiting.**

### Our Persona — Q-Commerce Riders (Zepto / Blinkit)
We chose Q-commerce riders specifically because they work in very small delivery zones of 2 to 3 kilometers around a dark store. They do 10-minute sprint deliveries, so their entire earning potential depends on completing many orders quickly. When their zone floods or shuts down, they cannot shift to another area like a cab driver can. They are a mix of full-time workers supporting families and part-time workers like students — each with very different income levels and risk profiles. They are uniquely vulnerable.

**Rider earnings depend on:**
- Time worked
- Number of orders completed
- Delivery speed

**During disruptions:**
- Orders decrease
- Delivery time increases
- Income drops significantly
- Even if riders continue working, they earn less per hour

## Coverage — Income Loss Only
ShieldRun insures **Loss of Earning Capacity only**. Here is exactly how each scenario is handled:

| Scenario | What ShieldRun does | Why |
| :--- | :--- | :--- |
| **Worker cancels order because of rain** | Payout triggered | The extreme rain parameter was met. The AI assumes they cannot work. |
| **Worker delivers late because of rain** | Payout triggered | Even if they deliver, they are earning less per hour because they are slower. We are insuring their time. |
| **Worker sits at home not logged in** | No payout | If they were not online on their work app, they did not lose income. |

> Even if a rider works during a disruption but earns less, they are still compensated for their reduced earning capacity.

### What if the rider works through the rain?
Even if the rider delivers the order but it takes much longer because of a flood, they are still losing money — because they could have done many more orders in that same time. ShieldRun pays for the reduced earning capacity during the disruption period, not just for orders that were cancelled.

### Rain — A Real and Important Scenario
When heavy rain hits, customers are charged a surge fee by the platform. Riders receive very little extra for braving the rain. Then customers give low ratings because of weather-caused delays. Those low ratings reduce the rider's future order allocation and cut their incentives. ShieldRun steps in to cover the income lost during those hours.

### What ShieldRun strictly does NOT cover
- ❌ Vehicle repairs — no flat tires, engine damage, or accident repairs
- ❌ Medical and health bills — no hospital bills, medicines, or doctor visits
- ❌ Life and accident cover — no payouts for injuries or death
- ❌ Stolen or damaged assets — no cover for phones, bags, or equipment
- ❌ Personal choice absences — if a rider stays home because they are tired with no active disruption in their zone, no payout is issued

## Parametric Trigger System
ShieldRun covers five external disruptions, all detected automatically via APIs. **No rider action is required.**

### How the trigger works — three steps:
1.  **The Threshold** — a rule is set based on predefined conditions.
2.  **The Validation** — the AI checks the Weather API plus the rider's GPS location.
3.  **The Payout** — if the rule is met and the rider is confirmed to be in that area, the money is sent instantly.

**Trigger logic:**
- `Trigger = 1` if `Rain > R_threshold`
- `Trigger = 1` if `AQI > A_threshold`
- `Trigger = 1` if `Temp > T_threshold`
- `Trigger = 0` otherwise

### Trigger Categories:
-   **Environmental Triggers**:
    -   **Heavy Rain and Floods**: Detected via OpenWeatherMap API. The most common trigger. If a zone is waterlogged, deliveries stop.
    -   **Extreme Heat**: Triggers when temperature crosses dangerous outdoor working levels. The AI triggers a payout so the rider can rest during the hottest hours without losing the day's earnings.
    -   **Severe AQI**: Detected via AQICN API. In cities like Delhi, if the AQI crosses the Severe category, it becomes a health hazard to be outside. ShieldRun covers the income lost during Red Alert hours, adjusted for the local 30-day baseline.
-   **Social and Civic Triggers**:
    -   **Zone Shutdown and Curfews**: Detected via mock civic alert API. Covers unplanned curfews, local strikes and bandhs, and dark store closures by authorities.
    -   **Dark Store Closure**: Detected when the rider's assigned pickup point is flagged as closed by authorities.
-   **Technical Trigger**:
    -   **Platform Outage**: Detected when the delivery platform API shows downtime above a minimum threshold during the rider's active hours. Since this is an external disruption out of their control, ShieldRun triggers a payout for those hours.

## Weekly Premium Model — Income Linked
**Why weekly?** Q-commerce riders are paid weekly by their platforms. Structuring the premium on a weekly cycle means it feels natural and affordable. Every Monday the rider pays their premium. Every Sunday ShieldRun settles the weekly payout.

Instead of a fixed amount, ShieldRun uses a personalized pricing model called **Sachet Insurance** — it is always proportional to what they earn.

**Step 1 — Calculate Weekly Income:**
`Weekly Income = Total Earnings (last 4 weeks) / 4`

**Step 2 — Calculate Premium:**
`Premium = α × Weekly Income`
*(Where α is between 0.02 and 0.03)*

-   **Worker A** (Full-timer): Higher weekly earnings → pays a higher premium → receives higher protection.
-   **Worker B** (Part-timer): Lower weekly earnings → pays a lower premium → receives proportional coverage.

> **Higher earners → pay more → get more protection**
> **Lower earners → pay less → get less protection**

## Payout Model — Dynamic Hourly Replacement
ShieldRun replaces the rider's actual time value.

**Step 1 — Calculate Average Hourly Rate:**
`AHR = Weekly Income / Total Working Hours`

**Step 2 — Calculate Payout:**
`Payout = Hours Lost × AHR`

**Step 3 — Apply Tiered Severity Factor:**
- `Payout Factor = 0.2` for Light disruption
- `Payout Factor = 0.5 to 0.8` for Moderate disruption
- `Payout Factor = 1.0` for Severe disruption / Red Alert / Flood

**Final Payout = Payout × Payout Factor**

A higher earning rider gets a higher payout for the same storm. A lower earning rider gets a proportional payout. It is always fair.

**Weekly Payout Cap**: Every policy has a maximum payout per week. This protects the business while still giving the rider a meaningful safety net.

**Adaptive Thresholds**: The AI looks at the 30-day local average for weather and AQI. A disruption is only triggered when conditions cross significantly above that baseline. This prevents paying for routine bad weather.

## Hybrid Payout System
An instant advance hits the rider's UPI within minutes of the trigger firing. Every Sunday the AI calculates total hours lost across all disruptions that week, multiplies by the rider's Average Hourly Rate, applies the severity factor, deducts advances already paid, and settles the remaining balance.

## The Onboarding — How the AI builds the plan
-   **Step 1: Data Sync** — the rider connects their platform account or uploads a screenshot of their earnings.
-   **Step 2: AI Analysis** — the AI reads the numbers and calculates their Average Hourly Rate.
-   **Step 3: Custom Plan** — the AI generates a personalized shield showing exactly what they pay this week and what their hourly income protection rate is.

## Distress Protection Feature
When the AI detects a disruption, it immediately notifies the rider that their income loss is being calculated and a payout is on the way. The rider does not panic. They do not rush dangerous deliveries through flooded roads — because ShieldRun already has them covered.

**Hidden Impact — Ratings**: When a customer gives a low rating because of a weather-caused delay, the rider gets fewer future orders and their incentives reduce. ShieldRun's Distress Protection notifies the rider the moment a disruption is detected, so they stay calm and ride safely.

## How we built it

### Tech Stack
-   **Mobile App**: Kotlin, Android Studio
-   **Backend AI Engine**: Python, FastAPI
-   **Insurer Web Dashboard**: Next.js
-   **Database**: Supabase (PostgreSQL)
-   **Weather Data**: OpenWeatherMap API
-   **Air Quality Data**: AQICN API
-   **Zone and Traffic Data**: Mock APIs
-   **Payout Processing**: Razorpay test mode (UPI simulation)

### AI and ML Integration
**Income Profiling:**
`Predicted Income = f(history, time, location)`
The AI recalculates the rider's premium weekly based on updated data, historical risk scores, and weather forecasts.

**Risk Estimation:**
`Risk Score = f(weather, AQI, zone data)`
The AI monitors the 30-day rolling average per city zone. Thresholds move with local conditions.

**Fraud Detection:**
`Fraud Score = f(GPS, behavior, activity patterns)`
*If Fraud Score > Threshold → Block Payout*

### Fraud Detection — Multi-Layer AI
**Valid Claim Logic:**
- `Valid Claim = 1` if user is active and moving near work zone
- `Valid Claim = 0` if user is inactive at home

## Market Crash Resilience – Handling GPS Spoofing & Fraudulent Claims
During Phase 1, a market crash scenario highlighted the risk of delivery partners manipulating GPS locations to trigger false claims. To address this, our system is designed with a robust multi-layer fraud detection mechanism that goes beyond simple GPS validation.

Instead of relying on a single data source, our platform performs cross-verification using multiple signals to ensure claim authenticity:
- **GPS & Weather Cross-Validation**: Ensures that the user’s location matches actual environmental conditions from trusted APIs.
- **Behavioral Analysis**: Detects unusual patterns such as claims only during disruptions or inconsistent activity.
- **Platform Activity Check**: Validates whether the user was actively working before the disruption occurred.
- **Sensor Fusion**: Uses accelerometer, gyroscope, and barometer data to detect fake movement patterns.
- **Network Verification**: Cross-checks location using IP, Wi-Fi, and cellular data.
- **Device Integrity Checks**: Detects mock location apps and rooted devices.
- **AI-Based Anomaly Detection**: Flags suspicious claims based on historical behavior and activity trends.

Only when all validation layers are satisfied does the system approve a claim. This ensures that payouts are issued only for genuine income loss, making the platform secure, reliable, and resistant to manipulation.

This design directly addresses the market crash scenario and demonstrates our system’s ability to adapt to real-world risks.

1.  **Layer 1 — GPS Validation**: No payout if the rider has not moved from home during the disruption.
2.  **Layer 2 — Historical Work Pattern**: Flags unusual activity (e.g., logging in only during a cyclone alert).
3.  **Layer 3 — Platform Activity Check**: Checks if the rider was online and accepting orders before the disruption.
4.  **Layer 4 — Sensor Fusion**: Uses Accelerometer, Gyroscope, and Barometer to detect faked movement.
5.  **Layer 5 — Network-Based Verification**: Uses IP, Wi-Fi, and cell tower data via Google's Geolocation API.
6.  **Layer 6 — Device Integrity Check**: Detects mock location apps and rooted devices.
7.  **Layer 7 — Physical Proof (High Risk)**: Requires a timestamped photo or scanning a location QR/NFC code.
8.  **Layer 8 — AI Behavioral Tracking**: Analyzes speed, route consistency, and stop times to detect spoofing rings.

## Challenges we ran into
-   Fair pricing across different income levels without overcomplicating for riders.
-   Building adaptive thresholds that adjust per city and season.
-   Designing strict but fair fraud detection.
-   Preventing GPS spoofing while keeping the app lightweight.
-   Handling real-time data from multiple sources in a single decision engine.
-   Balancing payout cost versus coverage sustainability.

## Accomplishments that we're proud of
-   Built a **zero-touch claim system** — no forms, no calls, fully automated.
-   Designed a dynamic income-linked pricing model.
-   Implemented real-time parametric triggers across five disruption types.
-   Developed an eight-layer fraud detection system.
-   Created the Distress Protection feature for psychological safety.
-   Built adaptive thresholds that understand local weather baselines.
-   Designed a scalable architecture for expansion to Zomato and Swiggy.

## What we learned
-   Parametric insurance relies entirely on data triggers, not claims.
-   AI must be practical and explainable to the user.
-   Gig workers are not a single persona; coverage models must be diverse.
-   Fraud in income insurance is subtle (inflated loss, wrong timing).
-   Adaptive thresholds are critical for cross-city fairness.
-   Simplicity improves adoption — the best product is one you never think about.
-   Weather impacts future earning potential via ratings.

## What's next for ShieldRun
-   Integration with real delivery platforms to sync earnings data directly.
-   Expanding to food delivery riders on Zomato and Swiggy.
-   Advanced ML models for hyperlocal risk prediction and income forecasting.
-   Hyperlocal risk mapping per delivery zone across Indian cities.
-   Adding a rider reputation protection feature (disruption certificates).
-   Building predictive risk alerts to help riders plan shifts.
-   Launching a micro-investment feature for unused weekly coverage.
-   Expansion to other gig sectors beyond delivery.
