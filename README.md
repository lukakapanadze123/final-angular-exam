# Step Railway - Angular App

## Setup Instructions

1. Create a new Angular project:
```
ng new stepRailway --routing true --style css
cd stepRailway
```

2. Generate services and components:
```
ng g s services/railway
ng g c pages/home
ng g c pages/trains
ng g c pages/booking
ng g c pages/payment
```

3. Copy all files from this zip into your project's `src/app/` folder,
   replacing the generated files.

4. Run the app:
```
ng serve -o
```

## Pages
- **Home** (/) - Search trains by route and date
- **Trains** (/trains) - View available trains for your route
- **Booking** (/booking/:id) - Select seats and enter passenger info
- **Payment** (/payment) - Pay and confirm your ticket

## APIs Used (Swagger: https://railway.stepprojects.ge)
- GET /api/stations
- GET /api/departures
- GET /api/getvagon/{id}
- POST /api/tickets/register
- GET /api/tickets/confirm/{ticketId}
"# final-angular-exam" 
