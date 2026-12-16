# BiletFlow — Mobile App

An event ticketing platform: people buy tickets, organizers run their events, and door staff check guests in by scanning QR codes. This repository contains the **Flutter mobile app**: one app for all four user roles.

> University team project. I ([Dias Kaussov](https://github.com/diaskaussov)) built the entire mobile app. The backend (Spring Boot, REST API) was developed by teammates.

<!--
Screenshots: put PNG files into docs/screenshots/ and remove this comment.

| Events | Event page | Ticket | Scanner |
|---|---|---|---|
| <img src="docs/screenshots/events.png" width="200"> | <img src="docs/screenshots/event.png" width="200"> | <img src="docs/screenshots/ticket.png" width="200"> | <img src="docs/screenshots/scanner.png" width="200"> |
-->

## What the app does

After sign-in, the app opens the section that matches the account's role.

| Role | What they can do |
|---|---|
| **Attendee** | Browse events, choose seats on a seat map, apply promo codes (including Campaign QR), check out with sandbox payment, get tickets with a QR code — save as PDF, print, or add to the calendar; view orders and contact support |
| **Organizer** | Manage events: ticket types, seat map, orders with refunds, promo campaigns, staff, sales activation, history and check-in stats; notifications and support inbox |
| **Event admin** (door staff) | Scan tickets, see a full-screen verdict, undo a check-in with a reason, browse the guest list, view shift statistics |
| **Platform admin** | Moderate events, manage users, view orders |

## Highlights

- **One app, four roles.** The router has a role guard, and each role has its own routes, tabs, and dependency setup.
- **Clean Architecture, feature-first.** Domain, data, and presentation layers in each feature; MVVM with `ChangeNotifier` + Provider; dependency injection with get_it.
- **60+ REST endpoints** through Dio, with a request log in debug builds. The session token is kept in secure storage.
- **Reliable QR check-in.** The same valid code scanned again within 10 seconds counts as a repeat, not a second check-in. Campaign and foreign codes are rejected on the device. Without a connection, verification is blocked instead of silently queued.
- **Three languages:** Russian (default), Kazakh, and English. **Light and dark themes** follow the system by default.
- **98 automated tests** for the key business rules, plus an integration test that signs in as every role, opens every screen with live data, and fails on any exception or layout overflow.

## Tech stack

Flutter · Dart · Provider · get_it · Dio · go_router · mobile_scanner · qr_flutter · printing · flutter_secure_storage · shared_preferences · connectivity_plus · flutter_localizations / intl

## Architecture

```
mobile/lib/
  app/        root widget, router with role guard, per-role routes and tabs
  core/       config, DI, errors (Failure / Result), network (Dio), theme, shared widgets
  shared/     entities and models used by several roles
  features/<feature>/
    domain/        entities, repository interfaces, use cases (pure Dart)
    data/          JSON models, data sources, repository implementations
    presentation/  ViewModels, pages, widgets
```

Dependencies point inward only: presentation → use cases → repository interfaces. Data implementations are bound to their interfaces in one place, the DI setup.

## Getting started

You need Flutter and a running BiletFlow backend.

```bash
cd mobile
flutter pub get
flutter run        # iOS simulator expects the backend at http://localhost:8080
```

On a real phone, point the app at the computer that runs the backend:

```bash
flutter run --dart-define=API_BASE_URL=http://<your-computer-ip>:8080
```

Run the tests:

```bash
flutter test
flutter test integration_test/all_screens_test.dart -d <simulator-id>
```

Demo accounts, server settings, and more details are in [`mobile/README.md`](mobile/README.md).

## Repository layout

| Path | Contents |
|---|---|
| `mobile/` | The Flutter app (the main part of this repository) |
| `mobile/docs/BACKEND_GAPS.md` | What the app still needs from the backend and how each screen handles it |
| `docs/design/` | Screen designs and the mobile app spec (HTML) |
