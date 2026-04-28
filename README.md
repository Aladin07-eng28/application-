# application wolva 
# WILOVA App

WILOVA App is a Flutter mobile/web application designed to monitor a smart recycling machine that transforms used cooking oil into liquid soap. The application is part of an entrepreneurship project focused on hotels and restaurants, helping them follow their recycling activity, savings, machine status, and environmental impact in real time.

## Project Overview

The WILOVA machine recycles used frying oil and produces liquid soap through an automated process. The application complements the machine by providing a digital dashboard connected to Firebase Firestore.

Through the app, hotels and restaurants can track how much oil has been recycled, how much soap has been produced, how much money has been saved, and whether the machine is working normally or needs attention.

## Main Features

The application includes a real-time dashboard that displays the current state of the machine, the temperature, recycled oil quantity, produced soap quantity, estimated savings, and alerts.

It also includes a history section where each recycling cycle can be recorded and displayed. This allows users to follow the evolution of recycling activity over time.

An alerts section helps users identify problems such as overheating, open cover, or maintenance needs.

The eco-impact section presents environmental indicators such as total recycled oil and avoided pollution.

## Technologies Used

The application was developed using Flutter and Firebase.

Flutter is used to build the user interface and make the application compatible with web and mobile platforms.

Firebase Firestore is used as a real-time database to store and update machine data.

## Firebase Structure

The application uses two main Firestore collections.

### Collection: machines

Document:

```text
machine_001
