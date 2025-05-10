# Technical Documentation for Lost and Found

## Overview
**Lost and Found** is an Android application designed to help users report and find lost pets. It provides a platform for users to create reports of lost pets and for other users to offer sightings of these pets. The application includes functionalities for account creation, authentication, viewing posts, adding new posts, and managing user profiles.

This technical documentation provides an in-depth look at the application's architecture, its main components, and how to contribute.

----

## Project Structure
The **Lost and Found** project is divided into several key components:

1. **UI Components**: These are the screens and elements that make up the visual interface of the application. They are built using Jetpack Compose.
2. **ViewModels**: These manage UI-related data and business logic, interacting with repositories and the Firebase database.
3. **Repositories**: These interact with Firebase services to handle data operations (e.g., authentication, database interactions).
4. **Firebase**: The app uses Firebase Authentication for user login and Firebase Firestore for storing posts and user data.
5. **Database**: Firebase Firestore stores the data for posts (lost pet reports), including the pet's details, images, and user interactions.
6. **APIs**: External libraries and APIs, such as Glide, are used for image loading and storage.

----

## Architecture

The **Lost and Found** app follows a **Model-View-ViewModel (MVVM)** architecture, which helps in separating concerns and making the application more maintainable and testable.

- **Model**: The Model represents the core data and business logic of the app. For example, `PostData` is a model class that holds the details of a lost pet, such as the pet's name, breed, location, image URL, and the date the pet was lost.
- **View**: The View is responsible for displaying the UI. The UI components are built using **Jetpack Compose**, which allows for declarative, reactive user interfaces.
- **ViewModel**: The ViewModel handles the logic for the UI and acts as the bridge between the View and the Model. It is responsible for managing and transforming data fetched from Firestore and Firebase Authentication, and then updating the UI accordingly.

### Main Components:
1. **AuthViewModel**: Manages all user authentication-related processes, including sign-in, registration, and password recovery. It interacts with **Firebase Authentication** to handle login and registration functionalities.
   
2. **PostViewModel**: Manages the operations related to lost pet reports. It handles the creation, updating, and deletion of pet reports in the app, using data from **Firebase Firestore**. It also manages the display of pet reports in the UI.

3. **Firebase Firestore**: The main data storage for the app. **Firestore** stores data in collections, each representing a different part of the application. The main collections used by the app are:
   - `mascotas_perdidas`: Stores the details of lost pet reports, including the pet’s name, breed, location, and a photo URL.
   - `avistamientos`: Stores sightings of lost pets. This collection is linked to `mascotas_perdidas`, allowing users to report sightings of specific lost pets.
   - `usuarios`: Stores user profiles, including user-specific data such as email and name.

4. **Firebase Storage**: Used for storing images of pets in **Firebase Storage**. When a user creates a new lost pet report, they can upload an image of the pet, which is stored here.

5. **Jetpack Compose**: The UI is fully built using **Jetpack Compose**, a modern UI toolkit for Android that allows building native UIs with Kotlin. It ensures a smooth and responsive user interface.

----

### Data Flow

1. **User Authentication**: 
   - The user signs in or registers using **Firebase Authentication**. Upon successful login, the user is directed to the main screen where they can view and manage lost pet reports.
   
2. **Posting a New Report**: 
   - When a user submits a new lost pet report, the app creates a new entry in the `mascotas_perdidas` collection in **Firestore** and uploads the pet's image to **Firebase Storage**.
   
3. **Reporting a Sighting**: 
   - Users can also report sightings of lost pets. These sightings are stored in the `avistamientos` collection and are linked to the corresponding lost pet report in `mascotas_perdidas`.
   
4. **Displaying Data**: 
   - The **ViewModel** retrieves the data from **Firestore** and **Firebase Storage**, and updates the UI accordingly. The UI displays the list of lost pet reports and allows the user to interact with them.

----

### Firebase and Database Schema

The app uses **Firebase Firestore** for storing data and **Firebase Storage** for images. The Firestore collections are structured as follows:

- **`mascotas_perdidas`**: Contains details of each lost pet.
  - Fields: `nombre` (name), `edad` (age), `raza` (breed), `localidad` (location), `ultimaUbicacion` (last known location), `descripcion` (description), `fotoUrl` (photo URL), `diaPerdido` (date lost), `usuarioId` (user ID).

- **`avistamientos`**: Contains sightings reported by users for lost pets.
  - Fields: `postId` (reference to lost pet report), `reporterId` (user ID of the reporter), `ubicacion` (location), `timestamp` (time of sighting).

- **`usuarios`**: Stores user information.
  - Fields: `nombre` (name), `correo` (email), `uid` (user ID).

This explanation should provide a clear and structured overview of how the **Lost and Found** app works, using MVVM architecture, and integrating Firebase services.

----

## Database Schema
### `mascotas_perdidas` (Lost Pets Collection)
| Field              | Type      | Description                                      |
|--------------------|-----------|--------------------------------------------------|
| `nombre`           | String    | The name of the pet.                            |
| `edad`             | String    | The age of the pet.                             |
| `raza`             | String    | The breed of the pet.                           |
| `localidad`        | String    | The city or locality where the pet was lost.    |
| `ultimaUbicacion`  | String    | The last known location of the pet.             |
| `descripcion`      | String    | A description of the pet.                       |
| `diaPerdido`       | String    | The date the pet went missing.                  |
| `fotoUrl`          | String    | URL of the pet's photo in Firebase Storage.     |
| `usuarioId`        | String    | The ID of the user who posted the report.       |

### `avistamientos` (Sightings Collection)
| Field              | Type      | Description                                      |
|--------------------|-----------|--------------------------------------------------|
| `postId`           | String    | The ID of the related lost pet report.          |
| `reporterId`       | String    | The ID of the user who reported the sighting.   |
| `ubicacion`        | String    | The location where the sighting occurred.       |
| `timestamp`        | Long      | The time when the sighting was reported.        |

### `usuarios` (Users Collection)
| Field              | Type      | Description                                      |
|--------------------|-----------|--------------------------------------------------|
| `nombre`           | String    | The name of the user.                           |
| `correo`           | String    | The email of the user.                          |
| `uid`              | String    | The unique ID of the user in Firebase.          |

----

## Functionality Overview
### 1. User Authentication
Users can register, log in, and recover their password using Firebase Authentication. The app currently supports:
- **Sign Up**: Users can create an account with their email and password.
- **Login**: Users can log in using their credentials.
- **Password Recovery**: Users can recover their password by receiving a recovery email.

### 2. Lost Pet Reports
Users can create and view lost pet reports. A report includes the pet's name, age, breed, last seen location, description, and photo.

### 3. Sightings
Other users can report sightings of lost pets. Each sighting is associated with a specific pet report and includes the location of the sighting.

### 4. Profile Management
Users can view and update their profile information, including their name and email.

----

## Pre-Requisites
To build and run the application locally, ensure you have the following installed:
- **Android Studio**: Latest version (to build and run the APK).
- **Android SDK**: Make sure you have the Android SDK installed in Android Studio.
- **Firebase Project**: Set up a Firebase project for authentication and Firestore.

## Building the APK
To create the APK from Android Studio:
1. Clone the repository or download the project files.
2. Open the project in Android Studio.
3. Build the APK by clicking on **Build > Build Bundle / APK > Build APK**.
4. Once built, the APK can be found in the `apk` directory of the project.

Alternatively, you can download the APK directly from the `apk` directory in this repository.

> **Note**: The app is currently not available on the Play Store, but it may be available in the future.

----

## Running the App on PC
If you want to test the app on your PC, you can use free Android emulators such as **BlueStacks** and run the APK.

----

## Contributing
Contributions are welcome! If you find a bug, want to improve the application, or suggest new features, please feel free to contribute. Make sure to check out the [CONTRIBUTING.md](https://github.com/AdriFdezz/LostAndFound/blob/main/CONTRIBUTING.md) file for guidelines.

----

## License
Lost and Found is licensed under the [MIT License](https://github.com/DavidLMS/aphra/blob/main/LICENSE). You can freely use, modify, and distribute the code for both commercial and non-commercial purposes.

----

## References
- Lost And Found: A platform for lost pets, by AdriFdezz (2025).
- Firebase Documentation: [https://firebase.google.com/docs](https://firebase.google.com/docs)
- Android Documentation: [https://developer.android.com/docs](https://developer.android.com/docs)
- ChatGPT Code Assistance: [https://openai.com/chatgpt](https://openai.com/chatgpt)
