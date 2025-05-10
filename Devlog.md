# 🐶🔎 Devlog 1: Project Decision and Tool Selection

**Date**: January 20, 2025

### Why I Decided to Build Lost and Found

The idea for **Lost and Found** came to me after thinking about the way pets are an integral part of many people's lives today. Losing a pet can be a heartbreaking experience, and I wanted to create something that could help alleviate the stress and confusion that often comes with searching for a lost animal. The motivation was not only to learn about mobile app development but also to build something that could have a positive real-world impact.

There are many tools out there for pet tracking and recovery, but most of them are either too expensive or too complicated for an average user to navigate. I saw an opportunity to create a simple, accessible solution for people to post, search, and collaborate on finding lost pets. The vision was to create a platform where anyone could help by reporting sightings and share information to reunite pets with their owners. Thus, **Lost and Found** was born.

The focus of this project is on ease of use, ensuring that anyone – even those without technical expertise – can navigate the app. The goal was to make it available for mobile users with a straightforward, intuitive design and functionality. As for the tools, I had to decide on the technologies that would allow me to efficiently build the app and handle user data and media files. After some research, I settled on **Firebase** as the backend for authentication, data storage, and media management, while I chose **Android Studio** as the integrated development environment (IDE) due to its powerful features and strong community support.

### Choosing the Right Tools

For this project, I considered a number of tools to ensure the app would be scalable, secure, and simple to develop. Here’s a breakdown of the tools I chose:

- **Firebase**: Firebase was an easy choice for backend services. It offers a suite of features that were perfect for the project, including **Firebase Authentication** for handling user sign-ups and logins, **Firestore** for storing data related to lost pets, and **Firebase Storage** for hosting the pet photos. Firebase’s ability to handle real-time data synchronization also made it ideal for the project, even though I faced challenges with notifications later on.
  
- **Android Studio & Jetpack Compose**: To develop the mobile app, I chose **Android Studio**, as it’s the official IDE for Android development. I also decided to use **Jetpack Compose**, which is a modern UI toolkit for Android. It made UI development faster and more flexible, allowing me to build the app’s interface in a declarative manner.

- **Firebase Cloud Messaging (FCM)**: Initially, I hoped to implement real-time notifications through **Firebase Cloud Messaging** to keep users updated on new sightings or updates to lost pets. This was a key feature I planned for later, but it would end up presenting some challenges that I would later address.

### Challenges Faced in Tool Selection

One challenge I faced early on was figuring out the best way to manage the user data. Firebase was an excellent choice for managing authentication and data storage, but I was cautious about how it would scale if the app grew significantly. However, Firebase’s scalability and ease of use outweighed the concerns, and the development process was smooth from the start.

Another challenge was that I needed to ensure the app could run smoothly on different Android devices. Given that not all devices are the same, it was important to ensure that the app’s design was adaptable and could handle different screen sizes and resolutions. Jetpack Compose was extremely helpful here, as it allows for responsive design that automatically adapts to the screen size.

---

# 🐶🔎 Devlog 2: Project Structure and Development Focus

**Date**: January 25, 2025

### Project Structure: Planning for Success

With the decision to use **Firebase** for the backend and **Android Studio** with **Jetpack Compose** for the frontend, the next step was to lay out the project structure. The architecture needed to be clean, maintainable, and scalable, so I decided to go with a **Model-View-ViewModel (MVVM)** architecture. This structure would separate the app’s logic, UI, and data, making it easier to manage.

- **Model**: This part would handle all data-related operations. I created a class `PostData` that would represent the lost pet reports, containing properties like pet name, description, location, lost date, and image URL. Firebase’s **Firestore** would be used to manage this data, while **Firebase Storage** would store the images.
  
- **View**: The UI of the app was built using **Jetpack Compose**. It’s a modern, declarative UI toolkit that makes it easier to build responsive interfaces. Each screen in the app would be composed using `@Composable` functions, making the UI modular and maintainable. 

- **ViewModel**: I used **ViewModels** to manage UI-related data in a lifecycle-conscious way. **AuthViewModel** would manage authentication data, while **PostViewModel** would handle all the operations related to lost pet reports. The **ViewModel** would interact with the **Model** and pass data to the **View**. It would also observe changes in the UI and update it accordingly.

### Firebase Firestore and Storage Structure

I planned the Firestore database structure as follows:
- **mascotas_perdidas**: This collection would store the lost pet reports. Each document in this collection would represent a lost pet post.
- **avistamientos**: This collection would store sightings of lost pets. It’s an important feature, as it allows users to report sightings and help locate lost pets.
- **usuarios**: This collection would store user profile data, such as the user’s email and name.

Using **Firestore** and **Firebase Storage**, I ensured that the data was well-organized, easy to access, and synced in real-time across all devices. This would allow users to see updated information without refreshing their screens.

### Building the Foundation

At this stage, I focused on:
- Setting up **Firebase Authentication** for user management, enabling users to register, log in, and reset their passwords.
- Developing the **Add Post** functionality, which allows users to create lost pet reports by entering details like the pet’s name, breed, last seen location, and a photo.
- Implementing the **View Posts** functionality, where users can see all the lost pets they’ve reported and the ones others have reported.

### Reflections

By the end of this phase, I had set up a strong foundation for the app. The structure was clean and modular, and Firebase was handling the backend operations smoothly. However, I knew there were more features to implement, such as notifications and managing sightings, which would come in the next phases of development.

---

# 🐶🔎 Devlog 3: Development Progress and Challenges

**Date**: February 20, 2025

### Developing the Sightings Feature

After completing the basic functionality for lost pet reports, I decided to add a critical feature: the ability for users to report sightings of lost pets. This would turn **Lost and Found** into a community-driven app where people can actively help find lost pets.

This feature involved the following steps:
- **Creating Sightings**: Users could now report when they spot a lost pet, helping the pet owner by providing more leads on the pet’s location.
- **Linking Sightings to Posts**: Each sighting would be linked to an existing lost pet post, allowing users to view all sightings of a particular pet in one place.
- **Firebase Firestore Updates**: I had to modify the Firestore structure to accommodate sightings. I added a collection called `avistamientos` to store these reports, with each document containing details like the location of the sighting and the timestamp.

### Real-Time Notifications (Challenges)

One of the biggest hurdles I encountered was implementing real-time notifications. Firebase **Cloud Messaging (FCM)** seemed like the perfect tool for this, but I ran into issues. I wanted users to be notified immediately when a new sighting was reported or when a new lost pet post was created. However, the notifications were not working reliably, especially when the app was in the background or closed.

I spent considerable time trying to configure **Firebase Cloud Messaging (FCM)** to send notifications when the app was closed, but despite my best efforts, it was inconsistent. I looked for solutions online and consulted Firebase documentation, but I eventually decided to delay this feature until later, as it was taking more time than I anticipated.

### User Interface and Final Features

Once the sightings feature was working, I focused on refining the user interface. I made sure that the app was responsive and provided clear navigation to users, so they could easily switch between reporting lost pets, reporting sightings, and viewing their posts.

### Reflections

The development process was progressing well, but real-time notifications were a challenge that I had to put aside for the time being. I realized that adding features while maintaining a stable foundation was crucial. I decided to focus on getting all the core functionalities working first, with plans to revisit the notification system later.

---

# 🐶🔎 Devlog 4: Finalizing the Project and Retrospective

**Date**: March 12, 2025

### Finalizing Core Features

The app was now able to let users:
- Register and log in with Firebase Authentication.
- Report lost pets with photos and descriptions.
- Report sightings of lost pets.
- View and manage their lost pet posts.

I made sure that all features were working well, and I added some final polishing to the user interface. The app’s functionality was solid, and I was happy with how everything was coming together.

### Retrospective

Looking back at the development process, I learned a lot about mobile development, Firebase, and how to structure an app to be both user-friendly and scalable. Although I encountered some challenges, like the real-time notifications issue, I was able to overcome them by adapting and focusing on what was most important for the app.

While **Lost and Found** is not yet on the **Google Play Store**, I have plans to publish it there once I finish adding some final features and ensure everything is working smoothly. 

### Final Thoughts

I'm proud of what I have built with **Lost and Found**, and I'm excited to see where the project goes from here. The app has the potential to grow, and I plan on continuing to improve it and possibly adding more features in the future.
