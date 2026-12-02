# Workout Coach – Android App (Kotlin)

## Project Overview

Workout Coach is an Android application designed to support the interaction between personal trainers and their clients. It allows coaches to manage their clients and create personalised workout plans, while clients can view their assigned plans and track their training activities.

The application was developed as an individual university project, with feedback and input from a professional gym coach.

This repository contains the Kotlin implementation of the application. A second implementation, developed with Flutter, is available in the [Flutter repository](https://github.com/balzimattia/flutter_woc).

## Main Features

- **User authentication:** registration and login, with separate roles for coaches and clients.
- **Coach-client management:** users can establish coaching relationships and manage connection requests.
- **Workout plan management:** coaches can create and edit workout plans organised into weeks, days and exercises.
- **Workout plan viewing:** clients can access their assigned training programmes and related exercise information.
- **Push notifications:** Firebase Cloud Messaging is used to deliver notifications.
- **Spreadsheet import and export:** workout plans can be imported from CSV and Excel files and exported to Excel format.

## Technologies and Libraries

- **Kotlin** – Main programming language.
- **Jetpack Compose** – Declarative UI toolkit.
- **ViewModel** – UI-related state management.
- **Kotlin Coroutines and Flow** – Asynchronous operations and reactive data handling.
- **Hilt** – Dependency injection.
- **Supabase** – Authentication and PostgreSQL database access through Supabase Auth and PostgREST.
- **Firebase Cloud Messaging (FCM)** – Push notifications.
- **Kotlin DataFrame and Apache POI** – Spreadsheet parsing and Excel file generation.
- **JUnit and AndroidX UI Testing** – Unit and UI testing.

## Project Structure

The source code is organised into feature-oriented packages, including:

- `auth` – Authentication and user registration.
- `coaching` – Coach-client relationships and requests.
- `programs` – Workout plan management.
- `notifications` – Push notifications and notification preferences.
- `users` – User information and settings.
- `supabase` – Supabase client and database table definitions.

## Project Documentation

The project documentation is available in Italian:

[View Project Documentation (PDF)](docs/documentazione_prog__mobile.pdf)

## Requirements and Setup

To build and run the application, you need:

- Android Studio.
- JDK 17.
- Android SDK with the required platform tools.
- An Android device or emulator running Android 13 (API 33) or later.
- A configured Supabase project.
- Firebase project configuration for Firebase Cloud Messaging.

Clone the repository:

```bash
git clone https://github.com/balzimattia/kotlin_woc.git
```

Open the project in Android Studio, configure the required backend services and build the application using the Gradle wrapper.

## Testing

The repository includes unit testing dependencies and Android instrumentation tests for authentication screens, including login and registration UI tests.

## Academic Context

This application was developed individually as part of a university project at the Università Politecnica delle Marche, Italy.

It is an educational project intended to demonstrate mobile application development, backend integration and software design concepts. It is not intended to be a production-ready commercial application.
