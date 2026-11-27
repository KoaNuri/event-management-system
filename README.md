# Event Management & Ticketing System

A full-stack web application for creating, managing, and booking events with role-based access control, dynamic multi-tag filtering, and transactional ticket purchasing. Built with Node.js, Express, EJS, and SQLite.

> **Note:** Source code is kept private in accordance with university academic integrity guidelines. 

## Demo Video

<a href="https://youtu.be/i5sUp4Lc1I0">
  <img src="https://img.youtube.com/vi/i5sUp4Lc1I0/hqdefault.jpg" alt="Watch the Demo Video" width="480" />
</a>

*[Watch on YouTube](https://youtu.be/i5sUp4Lc1I0)*

## Overview

Seeded with sample data for *The Arts Collective* (art workshops, exhibitions, and guided tours), the platform supports two distinct user roles—**Organisers** and **Attendees**—backed by a relational SQLite database and server-side rendering.

<img width="1271" height="618" alt="Event Management System homepage" src="assets/homepage.png" />


## Key Features & Engineering Highlights

### Attendee Portal

<img width="1274" height="620" alt="attendee-homepage" src="assets/attendee-homepage.png" />

- **Browse & Multi-Tag Filtering:** Displays upcoming published events sorted by date, with dynamically constructed parameterized SQL queries (`IN (...)` and `GROUP_CONCAT`) to filter across one or more tags.
- **Transactional Ticket Booking:** Validates ticket quantities and availability before executing atomic SQLite transactions (`BEGIN TRANSACTION`, `COMMIT`, `ROLLBACK`) across Full-price and Concession tiers to prevent overselling.
- **Confirmation & Booking History:** Generates a unique transaction ID per checkout and aggregates past bookings per event for logged-in attendees.

<img width="1271" height="611" alt="attendee-confirmation" src="assets/attendee-confirmation.png" />


### Organiser Dashboard

<img width="1267" height="593" alt="organiser-homepage" src="assets/organiser-homepage.png" />

- **Event Lifecycle Workflow:** Create, edit, publish, unpublish (with `date_created`, `last_modified`, and `date_published` timestamps), and delete events.
- **Ticketing & Tag Management:** Configure Full-price and optional Concession ticket quotas/prices, assign existing tags, or create new tags on the fly.

<img width="1270" height="622" alt="organiser-edit" src="assets/organiser-edit.png" />

- **Global Site Settings:** Dynamically update the site name and description persisted in SQLite.

### Authentication & Security

<img width="544" height="503" alt="login" src="assets/login.png" />

- **Role-Based Access Control (RBAC):** Custom Express middleware separates Organiser and Attendee routes and preserves intended redirect URLs after login.
- **Security Practices:** Passwords hashed with `bcrypt` (10 salt rounds), session management via `express-session`, and parameterized SQL queries throughout to prevent SQL injection.

## Tech Stack

- **Backend:** Node.js, Express.js
- **Frontend:** EJS (Server-Side Rendering), HTML5, CSS3
- **Database:** SQLite (`sqlite3`) with foreign key constraints (`PRAGMA foreign_keys=ON`)
- **Auth & Middleware:** `bcrypt`, `express-session`, `body-parser`

## Architecture & Database Design

- **Three-Tier Architecture:** Client (EJS + CSS) → Server (Express routes + RBAC middleware) → Data (SQLite).

<img width="3174" height="1774" alt="three-tier-architecture" src="assets/three-tier-architecture.png" />

- **Relational Schema (7 Tables):** `users`, `events`, `tickets`, `bookings`, `tags`, `event_tags` (many-to-many join table), and `site_settings`.

<img width="2167" height="2321" alt="er-diagram" src="assets/er-diagram.png" />
