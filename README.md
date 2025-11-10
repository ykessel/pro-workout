# Pro Workout - Interval Workout Tracker

Mobile application for monitoring and executing interval-based physical workouts built with React Native and Expo.

## Features

- **Workout Builder**: Create custom workouts with segments, loops, colors, and icons
- **Workout Runner**: Timer with countdown, alerts, haptic feedback, and background support
- **Calendar & History**: Track workouts with calendar view and detailed history
- **Analytics**: View stats, streaks, and progress over time
- **Firebase Sync**: Offline-first architecture with cloud sync
- **Dark Mode**: Automatic theme switching

## Setup

1. Install dependencies:
```bash
npm install
```

2. Configure Firebase in `src/services/firebase.js`:
   - Replace placeholder values with your Firebase config

3. Start the app:
```bash
npm start
```

## Project Structure

```
src/
  ├── models/          # Data models (Workout, WorkoutSession)
  ├── services/        # Firebase and data services
  ├── context/         # Theme context
  ├── screens/         # Main app screens
  └── components/      # Reusable components
```

## Requirements

- Node.js 16+
- Expo CLI
- Firebase project (optional, works offline)

## Notes

- App works offline with local storage
- Firebase config required for cloud sync
- Sound file needed at `assets/beep.mp3` for alerts

