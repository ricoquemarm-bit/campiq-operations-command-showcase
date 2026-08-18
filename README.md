# CampIQ Operations Command — Portfolio Showcase

![Exact dashboard shown on Rico Integration](screenshots/portfolio-preview.png)

A responsive campsite control-center concept that turns occupancy, bookings, revenue, guest status, maintenance, and site availability into one clear operating view.

## Product preview

| Operations dashboard | Booking centre |
| --- | --- |
| ![CampIQ dashboard](screenshots/dashboard.png) | ![CampIQ bookings](screenshots/bookings.png) |
| Site map | Maintenance workboard |
| ![CampIQ site map](screenshots/site-map.png) | ![CampIQ maintenance](screenshots/maintenance.png) |

![CampIQ performance reports](screenshots/reports.png)

## Product architecture

```mermaid
flowchart LR
  A[Booking channels] --> B[Reservation service]
  C[Site and maintenance records] --> D[Operations API]
  B --> E[CampIQ dashboard]
  D --> E
  E --> F[Occupancy and revenue]
  E --> G[Arrivals and departures]
  E --> H[Site availability]
  E --> I[Priority work queue]
```

## Demonstrated experience

- Decision-ready daily overview
- Visual occupancy and commercial KPIs
- Searchable booking centre and site-state filtering
- Guest workspace, maintenance workboard, and account-security interface
- Visual performance reporting and responsive layout
- Clear operational hierarchy for campground teams

Open `demo/index.html` for the sanitized static preview. All displayed names, sites, times, and commercial values are fictional. The public repository contains no backend, authentication logic, production source, customer data, credentials, or private API contracts. The full implementation is private.

[Rico Integration](https://ricointegration.com/)
