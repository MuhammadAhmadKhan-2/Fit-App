# Welcome to your Expo app 👋

This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Get started

1. Install dependencies

   ```bash
   npm install
   ```

2. Start the app

   ```bash
   npx expo start
   ```

In the output, you'll find options to open the app in a

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You can start developing by editing the files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

## Get a fresh project

When you're ready, run:

```bash
npm run reset-project
```

This command will move the starter code to the **app-example** directory and create a blank **app** directory where you can start developing.

## Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.

## Join the community

Join our community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View our open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.











# Fit App: User Profile Weight & Height Storage

## Notes
- User wants to store current weight and height in a separate backend table (UserProfile) when entered in Profile.jsx and saved.
- This requires both frontend (Profile.jsx/tsx) and backend changes (new table, API endpoint).
- Only the logged-in user can view/edit their own weight/height profile data.
- UserDashboard now loads and displays all profile info (name, weight, height, gender, age, BMI) for the current logged-in user from Firebase.
- UserDashboard should allow saving daily calorie needs (based on goal) to a new `totalCalories` attribute in UserProfile.

## Task List
- [x] Add weight and height input fields to Profile.jsx (if not present)
- [x] Create UserProfile table/model in backend
- [x] Implement backend API endpoint for saving weight and height
- [x] Update frontend to call new API on save
- [x] Test end-to-end: entering and saving updates UserProfile table
- [x] Load weight/height from UserProfile node for logged-in user
- [x] Display all profile fields (name, weight, height, gender, age, BMI) in UserDashboard from backend for current user
- [x] Add button in UserDashboard to save calculated calories to UserProfile as `totalCalories` for current user

## Current Goal
Add calorie save button & backend update

## Changes Implemented
- Added weight and height input fields on Profile screen.
- Created new Firebase RTDB path `UserProfile/{uid}` to store weight, height, BMI and timestamp.
- Implemented `handleSave` with validation, async `PUT` to above path and visual success confirmation.
- Updated `loadUserProfile` to fetch weight/height/BMI from dedicated `UserProfile` node in addition to basic user data.
- Added real-time BMI calculation on weight/height change.
- Added BMI category logic (Underweight, Normal, Overweight, Obese).
- Added colored BMI meter bar that scales with BMI value and shows category text.
- Added state resets for BMI and category when inputs cleared.
- Added styled green success message that auto-dismisses after save.
- Updated styles for meter, category text, and success message.
- UserDashboard fetches and displays all profile info for logged-in user (not just from route params or mock data).



























Layout
import { createDrawerNavigator } from '@react-navigation/drawer';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import React, { useState } from 'react';
import CreateDietPlan from './components/CreateDietPlan';
import CreateWorkout from './components/CreateWorkout';

import Chat from './components/ChatBotScreen';
import Diet from './components/Diet';
import Login from './components/Login';
import MyWorkouts from './components/MyWorkouts';
import Profile from './components/Profile';
import Signup from './components/Signup';
import UserDashboard from './components/UserDashboard';
import Workouts from './components/Workouts';

const Drawer = createDrawerNavigator();
const Stack = createNativeStackNavigator();

function AppDrawer() {
  return (
    <Drawer.Navigator initialRouteName="Profile">
      <Drawer.Screen name="Profile" component={Profile} />
      <Drawer.Screen name="UserDashboard" component={UserDashboard} options={{ title: 'Dashboard' }} />
      <Drawer.Screen name="Workouts" component={Workouts} options={{ title: 'Workouts' }} />
      <Drawer.Screen name="Diet" component={Diet} options={{ title: 'Diet Plan' }} />
      <Drawer.Screen name="MyWorkouts" component={MyWorkouts} options={{ title: 'My Workouts' }} />
      <Drawer.Screen name="MyDietPlan" component={require('./components/MyDietPlan').default} options={{ title: 'My Diet Plans' }} />
      <Drawer.Screen name="CreateDietPlan" component={CreateDietPlan} options={{ title: 'Create Diet Plan' }} />
      <Drawer.Screen name="CreateWorkout" component={CreateWorkout} options={{ title: 'Create Workout' }} />
      <Drawer.Screen name="Chat" component={Chat} options={{ title: 'Chat' }} />
    </Drawer.Navigator>
  );
}

function AuthStack({ onLogin }: { onLogin: () => void }) {
  return (
    <Stack.Navigator screenOptions={{ headerShown: false }}>
      <Stack.Screen name="Login">
        {props => <Login {...props} onLogin={onLogin} />}
      </Stack.Screen>
      <Stack.Screen name="Signup" component={Signup} />
    </Stack.Navigator>
  );
}



export default function RootLayout() {
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  return isAuthenticated ? <AppDrawer /> : <AuthStack onLogin={() => setIsAuthenticated(true)} />;
}
