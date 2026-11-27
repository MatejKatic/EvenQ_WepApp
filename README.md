<p align="center">
  <img src="Eveq-Oicar-web/wwwroot/logo.png" alt="EvenQ logo" width="170">
</p>

# EvenQ Web App

> Web front end of **EvenQ**, an event-ticketing and membership platform. Members browse events and buy tickets and memberships; administrators manage events and venues. Built with **ASP.NET Core MVC (.NET 5)**.

![.NET](https://img.shields.io/badge/.NET-5.0-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core MVC](https://img.shields.io/badge/ASP.NET%20Core-MVC-5C2D91)
![Firebase Auth](https://img.shields.io/badge/Firebase-Authentication-FFCA28?logo=firebase&logoColor=black)
![PayPal](https://img.shields.io/badge/PayPal-Checkout-00457C?logo=paypal&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google%20Maps-JS%20API-4285F4?logo=googlemaps&logoColor=white)
![NUnit](https://img.shields.io/badge/tests-NUnit-25A162)

## Table of contents

- [About EvenQ](#about-evenq)
- [Features](#features)
- [How it works](#how-it-works)
- [Pages and routes](#pages-and-routes)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Tests](#tests)
- [Project status and limitations](#project-status-and-limitations)

## About EvenQ

EvenQ is a platform for organising events and selling tickets to a community of members. Members join by invitation (referral code), browse upcoming events, buy tickets and memberships, and show a QR-code ticket at the entrance, where staff scan it with the mobile app.

The system consists of three applications:

| Repository | Role | Stack |
|---|---|---|
| [EvenQ_API](https://github.com/MatejKatic/EvenQ_API) | REST API and database | ASP.NET Core 3.1, EF Core 5, SQL Server |
| **EvenQ_WepApp** (this repository) | Web application for members and administrators | ASP.NET Core MVC (.NET 5) |
| [EvenQ_AndroidApp](https://github.com/MatejKatic/EvenQ_AndroidApp) | Android app: events, tickets, chat, ticket scanning | Kotlin |

```mermaid
flowchart LR
    MOB["Android app<br/>Kotlin"]
    WEB["Web app<br/>ASP.NET Core MVC"]
    API["EvenQ REST API<br/>ASP.NET Core 3.1"]
    DB[("SQL Server")]
    AUTH["Firebase Authentication"]
    CHAT["Firebase Realtime Database<br/>event chat"]
    PAY["PayPal checkout"]

    MOB -->|"REST / JSON"| API
    WEB -->|"REST / JSON"| API
    API -->|"EF Core"| DB
    MOB --> AUTH
    WEB --> AUTH
    MOB --> CHAT
    WEB --> PAY
```

## Features

### For members

- **Registration by invitation** — a new user signs up with name, age (18 +), e-mail, password and a referral code. The app creates the Firebase account, stores the member profile through the API and generates a personal 5-character referral code for the new member.
- **Sign in, sign out and password reset** — e-mail / password authentication with Firebase, including a "forgot password" e-mail.
- **Upcoming events** — a card view of upcoming events with date, poster and title.
- **Event details** — poster, description, date, venue address, ticket price and an embedded **Google Map** with a marker at the venue.
- **Buy a ticket** — checkout with **PayPal Smart Buttons**; after the payment is captured, a ticket and a payment record are created for the member.
- **Buy a membership** — PayPal checkout for a one-year membership.
- **My account** — first and last name, personal referral code, invitations left and membership status, with an edit form for the name.

### For administrators

- **Event management** — list all events, create events with a poster upload, edit and delete them.
- **Venue management** — every event has a location (city, street, map coordinates) that is created together with the event and can be edited afterwards.
- **Role-based entry** — after sign-in, administrators are taken to the back office and regular members to the event list.

## How it works

The web app has **no database of its own**. It is a server-rendered MVC application that acts as a client of the [EvenQ API](https://github.com/MatejKatic/EvenQ_API):

- **Data access** — one shared `HttpClient` (`GlobalVariable.cs`) calls the REST API for events, locations, members, tickets and payments.
- **Authentication** — the `Firebase.Auth` library signs users in against Firebase Authentication; the resulting token is kept in the ASP.NET session. The Firebase user ID is the key of the member profile in the API.
- **Roles** — at sign-in the app asks the API whether the user is an administrator and routes them accordingly.
- **Payments** — the PayPal JavaScript SDK creates and captures the order in the browser. When PayPal reports success, the browser is sent to a confirmation action that records the ticket (with the QR payload `eventId:userId`) and the payment through the API.
- **Maps** — the controller turns the stored `latitude, longitude` text into a marker for the Google Maps JavaScript API.
- **Images** — event posters are uploaded as files, sent to the API as binary data and rendered as Base64 data URIs.

## Pages and routes

Routing uses the MVC default `{controller=Home}/{action=Index}/{id?}`.

| Area | Route | Purpose |
|---|---|---|
| Public | `/` | Landing page |
| Public | `/Home/Register` | Registration with referral code |
| Public | `/Home/SignIn` | Sign-in |
| Public | `/Home/ForgotPassword` | Request a password-reset e-mail |
| Member | `/Event` | Upcoming events |
| Member | `/Event/Details/{id}` | Event details with map and "Buy ticket" |
| Member | `/Payment/IndexTicket` | PayPal checkout for a ticket |
| Member | `/Payment/IndexMembership` | PayPal checkout for a membership |
| Member | `/Member` | Account overview |
| Member | `/Member/Edit` | Edit first and last name |
| Admin | `/Admin` | Event overview with create / edit / delete |
| Admin | `/Admin/Create`, `/Admin/Edit/{id}` | Create or edit an event (with poster upload) |
| Admin | `/Admin/CreateLocation/{id}` | Edit the venue of an event |
| Admin | `/Admin/Details/{id}` | Event details with map |
| All | `/Home/LogOut` | Sign out |

## Tech stack

| Area | Technology |
|---|---|
| Framework | ASP.NET Core MVC with Razor views, .NET 5 (`net5.0`) |
| Authentication | Firebase Authentication via `Firebase.Auth` 1.0.0, ASP.NET session state |
| API client | `HttpClient` with `Microsoft.AspNet.WebApi.Client` 5.2.8 (`ReadAsAsync` / `PostAsJsonAsync`) |
| Front end | Bootstrap, jQuery, jQuery Validation (committed under `wwwroot/lib`) |
| External services | PayPal JavaScript SDK, Google Maps JavaScript API |
| Tests | NUnit 3.13.1, Microsoft.NET.Test.Sdk 16.9.4 |

## Project structure

```text
Eveq-Oicar-web.sln
├── Eveq-Oicar-web/                # web application
│   ├── Program.cs, Startup.cs     # host, session, static files, MVC routing
│   ├── GlobalVariable.cs          # shared HttpClient and API base URL
│   ├── Controllers/               # Home, Event, Admin, Member, Payment, Ticket
│   ├── Models/                    # Event, Location, Member, Payment, Ticket, Login, Register
│   ├── Views/                     # Razor views per controller + shared layouts
│   └── wwwroot/                   # css, js, images, logo, client libraries
└── UnitTest/                      # NUnit test project
    ├── LoginTest.cs
    └── RegisterTest.cs
```

## Getting started

### Prerequisites

- [.NET 5 SDK](https://dotnet.microsoft.com/download/dotnet/5.0) (or Visual Studio 2019 +)
- A running instance of the [EvenQ API](https://github.com/MatejKatic/EvenQ_API)
- A Firebase project with e-mail / password sign-in enabled
- Optional: a Google Maps JavaScript API key and a PayPal sandbox client ID

### Configuration

The integration settings are defined directly in the source. Replace them with your own values before running:

| Setting | Where |
|---|---|
| API base URL | `Eveq-Oicar-web/GlobalVariable.cs` |
| Firebase Web API key | constructors of the controllers in `Eveq-Oicar-web/Controllers/` |
| Google Maps API key | `Views/Event/Details.cshtml`, `Views/Admin/Details.cshtml` |
| PayPal client ID | `Views/Payment/IndexTicket.cshtml`, `Views/Payment/IndexMembership.cshtml` |

### Run

```bash
git clone https://github.com/MatejKatic/EvenQ_WepApp.git
cd EvenQ_WepApp
dotnet run --project Eveq-Oicar-web
```

The app listens on `https://localhost:5001` and `http://localhost:5000` (IIS Express profile: `http://localhost:31609`, SSL port `44346`). HTTPS redirection is enabled, so use the HTTPS address.

## Tests

The `UnitTest` project contains 11 NUnit tests for the sign-in and registration actions of `HomeController` (4 in `LoginTest.cs`, 7 in `RegisterTest.cs`). They call the actions with complete input and with individual fields missing and assert that a result is returned — smoke tests rather than full behavioural tests.

```bash
dotnet test
```

## Project status and limitations

EvenQ was built as a software project in 2022 and is kept here as a portfolio piece. It is a functional prototype, not a production-ready service:

- The hosted API that the app points to is no longer online, so the API has to be self-hosted and the base URL changed.
- **Payments are confirmed from the browser.** The ticket or membership is recorded when the PayPal button reports a captured order; the payment is not verified again on the server. The PayPal SDK is loaded with USD as currency while the event pages display prices with a euro sign, and the membership price is fixed at 50.
- Access control is session-based and minimal: only the administrator overview checks the admin role; the other back-office actions only check that a user is signed in or are not protected.
- The entered referral code is validated through the API but not stored with the new member.
- The ticket list page (`/Ticket`) and the member-deletion flow are unfinished scaffolding.
- The interface mixes Croatian and English texts.
- .NET 5 has reached end of support; a current deployment should be migrated to a supported .NET version.

---

Maintained by [MatejKatic](https://github.com/MatejKatic)
