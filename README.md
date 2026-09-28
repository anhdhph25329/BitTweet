# BitTweet

![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Gradle](https://img.shields.io/badge/Gradle-02303A?logo=gradle&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## Table of Contents

- [Description](#-description)
- [Tech Stack](#-tech-stack)
- [Features](#-features)
- [Setup](#-setup)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Development Team](#-development-team)

## Description

**BitTweet** is an Android beverage ordering application built with Java and Firebase. It provides a modern shopping experience with an intuitive interface, order management, and flexible payment options.

The application allows users to register accounts, browse products, add items to their cart, complete payments, and track orders. It also supports staff and administrators in managing products, customers, and orders through Firebase.

This group project was developed by three members.

[![Live Demo](https://img.shields.io/badge/Live-Demo-2ea44f?style=for-the-badge)](https://appetize.io/app/b_pastiojddv2nxmfuob2rfjyfum)

## Tech Stack

- Java
- Android SDK
- Material Design
- Firebase Authentication
- Firebase Firestore
- Firebase Storage
- Glide
- Picasso
- ZXing
- Gradle

## Features

- Login, registration, and password recovery
- Browse beverage listings and product details
- Add products to the cart and manage quantities
- Pay by cash or card
- Generate and save QR codes for transactions
- View order history
- Manage products, customers, and orders for staff and administrators
- Load and display product images from Firebase Storage
- Synchronize user and order data with Firebase Firestore

## Setup

### 1. Clone repository

```bash
git clone https://github.com/katoridao/BitTweet.git
cd BitTweet
```

### 2. Configure Firebase

1. Create a new project in the Firebase Console
2. Enable:
   - Authentication
   - Firestore Database
   - Firebase Storage
3. Download the `google-services.json` file
4. Place the file in:

```text
app/google-services.json
```

### 3. Run the project

1. Open the project in Android Studio
2. Sync Gradle
3. Run the application on an emulator or physical device

### 4. Build APK

```bash
./gradlew assembleDebug
```

On Windows:

```bash
gradlew.bat assembleDebug
```

## Usage

1. Open the application and log in or register an account
2. Browse the beverage catalog and view product details
3. Add products to the cart
4. Choose a suitable payment method
5. Track your order history
6. Staff and administrators can manage products and orders in the system

## Project Structure

```text
BitTweet/
├── app/
│   ├── build.gradle.kts
│   ├── google-services.json
│   ├── src/
│   │   ├── main/
│   │   │   ├── AndroidManifest.xml
│   │   │   ├── java/
│   │   │   │   └── fpt/anhdhph/bittweet/
│   │   │   │       ├── DAO/
│   │   │   │       ├── fragment/
│   │   │   │       ├── model/
│   │   │   │       ├── screen/
│   │   │   │       └── util/
│   │   │   └── res/
│   │   │       ├── layout/
│   │   │       ├── drawable/
│   │   │       ├── values/
│   │   │       └── mipmap/
│   └── proguard-rules.pro
├── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── settings.gradle.kts
└── README.md
```

## Development Team

### Đào Hoàng Anh

- Team Leader
- Backend Development
- Testing & Debugging

GitHub: @katoridao

### Kiều Khánh Duy

- Android Development
- Authentication Flow
- Firebase Integration

GitHub: @codertiger24

### Cao Minh Hiếu

- UI/UX Design
- User Experience
- Interface Implementation

GitHub: @hieuKao
