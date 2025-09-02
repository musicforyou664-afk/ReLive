ReLive/
├── app.json
├── babel.config.js
├── tsconfig.json
├── .env.example
├── src/
│   ├── features/
│   │   ├── memories/
│   │   │   ├── components/
│   │   │   │   ├── MemoryList.tsx
│   │   │   │   └── TimeCapsuleForm.tsx
│   │   │   ├── screens/
│   │   │   │   └── MemoriesScreen.tsx
│   │   │   └── index.ts
│   │   ├── health/
│   │   │   ├── components/
│   │   │   │   ├── HealthSummary.tsx
│   │   │   │   └── ReplayButton.tsx
│   │   │   ├── screens/
│   │   │   │   └── HealthScreen.tsx
│   │   │   └── index.ts
│   │   ├── events/
│   │   │   ├── components/
│   │   │   │   └── EventList.tsx
│   │   │   ├── screens/
│   │   │   │   └── EventsScreen.tsx
│   │   │   └── index.ts
│   │   ├── social/
│   │   │   ├── components/
│   │   │   │   ├── FriendsList.tsx
│   │   │   │   └── ChatStub.tsx
│   │   │   ├── screens/
│   │   │   │   └── SocialScreen.tsx
│   │   │   └── index.ts
│   │   └── profile/
│   │       ├── components/
│   │       │   ├── ProfileSettings.tsx
│   │       │   └── PaywallStub.tsx
│   │       ├── screens/
│   │       │   └── ProfileScreen.tsx
│   │       └── index.ts
│   ├── lib/
│   │   └── firebase.ts
│   ├── hooks/
│   │   ├── useAuth.ts
│   │   ├── useDoc.ts
│   │   └── useCollection.ts
│   ├── navigation/
│   │   └── AppNavigator.tsx
│   ├── components/
│   │   ├── Card.tsx
│   │   ├── Button.tsx
│   │   ├── Chip.tsx
│   │   ├── Avatar.tsx
│   │   └── Progress.tsx
│   ├── store/
│   │   └── index.ts
│   ├── utils/
│   │   ├── theme.ts
│   │   └── helpers.ts
│   ├── fixtures/
│   │   └── dummyData.ts
│   └── App.tsx
├── README.md
└── package.json

{
  "name": "relive",
  "version": "1.0.0",
  "main": "node_modules/expo/AppEntry.js",
  "scripts": {
    "start": "expo start",
    "android": "expo start --android",
    "ios": "expo start --ios"
  },
  "dependencies": {
    "@react-navigation/bottom-tabs": "^6.5.7",
    "@react-navigation/native": "^6.1.6",
    "expo": "~51.0.0",
    "expo-image-picker": "~15.0.0",
    "expo-status-bar": "~1.12.0",
    "firebase": "^10.12.0",
    "react": "18.2.0",
    "react-native": "0.74.0",
    "react-native-reanimated": "~3.10.0",
    "react-native-safe-area-context": "4.10.1",
    "react-native-svg": "15.2.0",
    "victory-native": "^37.0.0",
    "zustand": "^4.5.0",
    "react-native-dotenv": "^3.4.0"
  },
  "devDependencies": {
    "@babel/core": "^7.20.0",
    "@types/react": "~18.2.0",
    "typescript": "^5.1.0"
  }
}

import React from 'react';
import { StatusBar } from 'expo-status-bar';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import { useStore } from './store';
import AppNavigator from './navigation/AppNavigator';
import { ThemeProvider } from './utils/theme';

export default function App() {
  return (
    <useStore.Provider>
      <ThemeProvider>
        <SafeAreaProvider>
          <AppNavigator />
          <StatusBar />
        </SafeAreaProvider>
      </ThemeProvider>
    </useStore.Provider>
  );
}

import React from 'react';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { NavigationContainer } from '@react-navigation/native';
import Animated, { useSharedValue, withSpring } from 'react-native-reanimated';
import MemoriesScreen from '../features/memories/screens/MemoriesScreen';
import HealthScreen from '../features/health/screens/HealthScreen';
import EventsScreen from '../features/events/screens/EventsScreen';
import SocialScreen from '../features/social/screens/SocialScreen';
import ProfileScreen from '../features/profile/screens/ProfileScreen';

const Tab = createBottomTabNavigator();

const AppNavigator = () => {
  const animatedValue = useSharedValue(0);

  const handleTabPress = () => {
    animatedValue.value = withSpring(1);
  };

  return (
    <NavigationContainer>
      <Animated.View style={{ flex: 1 }}>
        <Tab.Navigator
          screenListeners={{
            tabPress: handleTabPress,
          }}
          screenOptions={{
            tabBarActiveTintColor: 'blue',
            tabBarInactiveTintColor: 'gray',
          }}
        >
          <Tab.Screen name="Memories" component={MemoriesScreen} />
          <Tab.Screen name="Health" component={HealthScreen} />
          <Tab.Screen name="Events" component={EventsScreen} />
          <Tab.Screen name="Social" component={SocialScreen} />
          <Tab.Screen name="Profile" component={ProfileScreen} />
        </Tab.Navigator>
      </Animated.View>
    </NavigationContainer>
  );
};

export default AppNavigator;

import { initializeApp } from 'firebase/app';
import { getAuth } from 'firebase/auth';
import { getFirestore } from 'firebase/firestore';
import { getStorage } from 'firebase/storage';

const firebaseConfig = {
  apiKey: process.env.FIREBASE_API_KEY,
  authDomain: process.env.FIREBASE_AUTH_DOMAIN,
  projectId: process.env.FIREBASE_PROJECT_ID,
  storageBucket: process.env.FIREBASE_STORAGE_BUCKET,
  messagingSenderId: process.env.FIREBASE_MESSAGING_SENDER_ID,
  appId: process.env.FIREBASE_APP_ID,
};

const app = initializeApp(firebaseConfig);
export const auth = getAuth(app);
export const db = getFirestore(app);
export const storage = getStorage(app);
import { useEffect, useState } from 'react';
import { auth } from '../lib/firebase';
import { GoogleAuthProvider, signInWithPopup } from 'firebase/auth';
import { signInWithPhoneNumber } from 'firebase/auth';

export const useAuth = () => {
  const [user, setUser] = useState(null);

  useEffect(() => {
    const unsubscribe = auth.onAuthStateChanged(setUser);
    return unsubscribe;
  }, []);

  const googleSignIn = async () => {
    const provider = new GoogleAuthProvider();
    try {
      await signInWithPopup(auth, provider);
    } catch (error) {
      console.error('Google Sign-In Error:', error);
    }
  };

  const phoneSignIn = async (phoneNumber: string, appVerifier: any) => {
    try {
      await signInWithPhoneNumber(auth, phoneNumber, appVerifier);
    } catch (error) {
      console.error('Phone Auth Error:', error);
    }
  };

  return { user, googleSignIn, phoneSignIn };
};
import { useEffect, useState } from 'react';
import { collection, onSnapshot, QuerySnapshot } from 'firebase/firestore';
import { db } from '../lib/firebase';

export const useCollection = (path: string) => {
  const [data, setData] = useState<any[]>([]);

  useEffect(() => {
    const unsubscribe = onSnapshot(collection(db, path), (snapshot: QuerySnapshot) => {
      const items = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      setData(items);
    });
    return unsubscribe;
  }, [path]);

  return data;
};
import { useEffect, useState } from 'react';
import { doc, onSnapshot } from 'firebase/firestore';
import { db } from '../lib/firebase';

export const useDoc = (path: string, id: string) => {
  const [data, setData] = useState<any>(null);

  useEffect(() => {
    const unsubscribe = onSnapshot(doc(db, path, id), (docSnap) => {
      if (docSnap.exists()) {
        setData({ id: docSnap.id, ...docSnap.data() });
      }
    });
    return unsubscribe;
  }, [path, id]);

  return data;
};
import { create } from 'zustand';

interface AppState {
  theme: 'light' | 'dark';
  setTheme: (theme: 'light' | 'dark') => void;
}

export const useStore = create<AppState>((set) => ({
  theme: 'light',
  setTheme: (theme) => set({ theme }),
}));
import React, { createContext, useContext } from 'react';
import { useStore } from '../store';

const ThemeContext = createContext({});

export const ThemeProvider = ({ children }: { children: React.ReactNode }) => {
  const { theme } = useStore();
  const colors = theme === 'light' ? { bg: '#fff', text: '#000' } : { bg: '#000', text: '#fff' };
  const typography = { h1: 24, body: 16, caption: 12 };
  const spacing = (multiplier: number) => multiplier * 8;

  return (
    <ThemeContext.Provider value={{ colors, typography, spacing }}>
      {children}
    </ThemeContext.Provider>
  );
};

export const useTheme = () => useContext(ThemeContext);
export const dummyMemories = [
  { id: '1', title: 'Family Trip', date: '2025-01-01', caption: 'Great times!' }
];

export const dummyHealthData = [
  { day: 'Mon', steps: 8000 },
  { day: 'Tue', steps: 10000 }
];

export const dummyEvents = [
  { id: '1', title: 'Concert', type: 'concert', date: '2025-09-01' }
];

export const dummyFriends = [
  { id: '1', name: 'Friend A' }
];import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { Button } from '../../components/Button';
import { ref, uploadBytes, getDownloadURL } from 'firebase/storage';
import { collection, addDoc } from 'firebase/firestore';
import { storage, db } from '../../lib/firebase';
import * as ImagePicker from 'expo-image-picker';
import { useTheme } from '../../utils/theme';
import { useCollection } from '../../hooks/useCollection';
import MemoryList from '../components/MemoryList';
import TimeCapsuleForm from '../components/TimeCapsuleForm';

export const generateCaption = async (text: string) => {
  // Plug in OpenAI API here, e.g., await openai.createCompletion(...)
  return `AI Caption: ${text}`;
};

const MemoriesScreen = () => {
  const memories = useCollection('memories');
  const { colors } = useTheme();

  const uploadMedia = async () => {
    const result = await ImagePicker.launchImageLibraryAsync();
    if (!result.canceled) {
      const file = result.assets[0];
      const storageRef = ref(storage, `memories/${file.fileName}`);
      const response = await fetch(file.uri);
      const blob = await response.blob();
      await uploadBytes(storageRef, blob);
      const url = await getDownloadURL(storageRef);
      const caption = await generateCaption('Describe this memory');
      await addDoc(collection(db, 'memories'), { url, caption, date: new Date() });
    }
  };

  return (
    <View style={[styles.container, { backgroundColor: colors.bg }]}>
      <Text style={{ color: colors.text }}>Memories</Text>
      <MemoryList memories={memories || dummyMemories} />
      <Button title="Upload Photo/Video" onPress={uploadMedia} />
      <TimeCapsuleForm />
    </View>
  );
};

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16 },
});

export default MemoriesScreen;
import React from 'react';
import { FlatList, Text } from 'react-native';
import { Card } from '../../../components/Card';

const MemoryList = ({ memories }: { memories: any[] }) => (
  <FlatList
    data={memories}
    renderItem={({ item }) => (
      <Card>
        <Text>{item.title || item.caption}</Text>
      </Card>
    )}
    keyExtractor={item => item.id}
  />
);

export default MemoryList;

import React from 'react';
import { View, TextInput } from 'react-native';
import { Button } from '../../../components/Button';
import { collection, addDoc } from 'firebase/firestore';
import { db } from '../../../lib/firebase';

const TimeCapsuleForm = () => {
  const createCapsule = async () => {
    await addDoc(collection(db, 'timeCapsules'), {
      members: [], visibility: 'private', memories: []
    });
  };

  return (
    <View>
      <TextInput placeholder="Capsule Title" />
      <Button title="Create Time Capsule" onPress={createCapsule} />
    </View>
  );
};

export default TimeCapsuleForm;
import React from 'react';
import { View, Text } from 'react-native';
import { VictoryLine } from 'victory-native';
import { useTheme } from '../../utils/theme';
import HealthSummary from '../components/HealthSummary';
import ReplayButton from '../components/ReplayButton';
import { dummyHealthData } from '../../fixtures/dummyData';

export const summarizeHealth = (data: any[]) => {
  // Plug in OpenAI for summary
  return 'Weekly steps summary: Good job!';
};

const HealthScreen = () => {
  const { colors } = useTheme();
  const summary = summarizeHealth(dummyHealthData);

  return (
    <View style={{ flex: 1, backgroundColor: colors.bg }}>
      <Text style={{ color: colors.text }}>Health</Text>
      <HealthSummary summary={summary} />
      <VictoryLine data={dummyHealthData} x="day" y="steps" />
      <ReplayButton />
    </View>
  );
};

export default HealthScreen;
import React from 'react';
import { Text } from 'react-native';
import { Card } from '../../../components/Card';

const HealthSummary = ({ summary }: { summary: string }) => (
  <Card>
    <Text>Weekly Summary: {summary}</Text>
  </Card>
);

export default HealthSummary;
import React from 'react';
import { Button } from '../../../components/Button';
import { summarizeHealth } from '../screens/HealthScreen';

const ReplayButton = () => {
  const handleReplay = () => {
    summarizeHealth([]); // Mock call
  };

  return <Button title="Replay My Week" onPress={handleReplay} />;
};

export default ReplayButton;
import React from 'react';
import { View, Text } from 'react-native';
import { useTheme } from '../../utils/theme';
import { useCollection } from '../../hooks/useCollection';
import EventList from '../components/EventList';
import { dummyEvents } from '../../fixtures/dummyData';

const EventsScreen = () => {
  const events = useCollection('events');
  const { colors } = useTheme();

  return (
    <View style={{ flex: 1, backgroundColor: colors.bg }}>
      <Text style={{ color: colors.text }}>Events</Text>
      <EventList events={events || dummyEvents} />
      <Text>Relive in 360° (WebXR Placeholder)</Text>
    </View>
  );
};

export default EventsScreen;
import React from 'react';
import { FlatList, Text } from 'react-native';
import { Card } from '../../../components/Card';
import { Chip } from '../../../components/Chip';

const EventList = ({ events }: { events: any[] }) => (
  <FlatList
    data={events}
    renderItem={({ item }) => (
      <Card>
        <Text>{item.title}</Text>
        <Chip label={item.type} />
      </Card>
    )}
    keyExtractor={item => item.id}
  />
);

export default EventList;
import React from 'react';
import { View, Text } from 'react-native';
import { useTheme } from '../../utils/theme';
import FriendsList from '../components/FriendsList';
import ChatStub from '../components/ChatStub';
import { dummyFriends } from '../../fixtures/dummyData';

const SocialScreen = () => {
  const { colors } = useTheme();

  return (
    <View style={{ flex: 1, backgroundColor: colors.bg }}>
      <Text style={{ color: colors.text }}>Social</Text>
      <FriendsList friends={dummyFriends} />
      <ChatStub />
      <Text>On This Day Suggestions (Stub)</Text>
    </View>
  );
};

export default SocialScreen;
import React from 'react';
import { FlatList } from 'react-native';
import { Avatar } from '../../../components/Avatar';

const FriendsList = ({ friends }: { friends: any[] }) => (
  <FlatList
    data={friends}
    renderItem={({ item }) => <Avatar name={item.name} />}
    keyExtractor={item => item.id}
  />
);

export default FriendsList;
import React from 'react';
import { View, TextInput } from 'react-native';
import { collection, addDoc } from 'firebase/firestore';
import { db } from '../../../lib/firebase';
import { Button } from '../../../components/Button';

const ChatStub = () => {
  const sendMessage = async () => {
    await addDoc(collection(db, 'messages'), { text: 'Hello', createdAt: new Date() });
  };

  return (
    <View>
      <TextInput placeholder="Type message" />
      <Button title="Send" onPress={sendMessage} />
    </View>
  );
};

export default ChatStub;
import React from 'react';
import { View, Text, Switch } from 'react-native';
import { useTheme } from '../../utils/theme';
import { useStore } from '../../store';
import ProfileSettings from '../components/ProfileSettings';
import PaywallStub from '../components/PaywallStub';

const ProfileScreen = () => {
  const { theme, setTheme } = useStore();
  const { colors } = useTheme();

  return (
    <View style={{ flex: 1, backgroundColor: colors.bg }}>
      <Text style={{ color: colors.text }}>Profile</Text>
      <Switch value={theme === 'dark'} onValueChange={() => setTheme(theme === 'light' ? 'dark' : 'light')} />
      <ProfileSettings />
      <PaywallStub />
    </View>
  );
};

export default ProfileScreen;
import React from 'react';
import { View, Text } from 'react-native';
import { Button } from '../../../components/Button';

const ProfileSettings = () => (
  <View>
    <Text>Notifications, Privacy, Data Export</Text>
    <Button title="Export Data" onPress={() => console.log('Export Stub')} />
  </View>
);

export default ProfileSettings;
import React from 'react';
import { Text } from 'react-native';
import { Card } from '../../../components/Card';

const PaywallStub = () => (
  <Card>
    <Text>Subscribe for Premium Features</Text>
  </Card>
);

export default PaywallStub;
import React from 'react';
import { TouchableOpacity, Text, StyleSheet } from 'react-native';
import { useTheme } from '../utils/theme';

const Button = ({ title, onPress }: { title: string; onPress: () => void }) => {
  const { colors, spacing } = useTheme();

  return (
    <TouchableOpacity style={[styles.button, { backgroundColor: 'blue', padding: spacing(2) }]} onPress={onPress}>
      <Text style={{ color: '#fff' }}>{title}</Text>
    </TouchableOpacity>
  );
};

const styles = StyleSheet.create({
  button: { borderRadius: 8, alignItems: 'center' },
});

export default Button;
import React from 'react';
import { View, StyleSheet } from 'react-native';
import { useTheme } from '../utils/theme';

const Card = ({ children }: { children: React.ReactNode }) => {
  const { spacing } = useTheme();

  return <View style={[styles.card, { padding: spacing(2), margin: spacing(1) }]}>{children}</View>;
};

const styles = StyleSheet.create({
  card: { borderRadius: 8, backgroundColor: '#f0f0f0', shadowOpacity: 0.1 },
});

export default Card;
import React from 'react';
import { Text, View, StyleSheet } from 'react-native';

const Chip = ({ label }: { label: string }) => (
  <View style={styles.chip}>
    <Text>{label}</Text>
  </View>
);

const styles = StyleSheet.create({
  chip: { backgroundColor: '#e0e0e0', borderRadius: 16, padding: 8 },
});

export default Chip;
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

const Avatar = ({ name }: { name: string }) => (
  <View style={styles.avatar}>
    <Text>{name[0]}</Text>
  </View>
);

const styles = StyleSheet.create({
  avatar: { width: 40, height: 40, borderRadius: 20, backgroundColor: 'gray', alignItems: 'center', justifyContent: 'center' },
});

export default Avatar;
import React from 'react';
import { View, StyleSheet } from 'react-native';

const Progress = ({ value }: { value: number }) => (
  <View style={styles.progress}>
    <View style={{ width: `${value}%`, backgroundColor: 'blue', height: '100%' }} />
  </View>
);

const styles = StyleSheet.create({
  progress: { height: 10, backgroundColor: '#e0e0e0', borderRadius: 5 },
});

export default Progress;
# ReLive App

React Native (Expo) app with Firebase for life replay features.

## Setup
1. `npm install`
2. Copy `.env.example` to `.env` with Firebase keys.
3. Add permissions in app.json (e.g., NSCameraUsageDescription for iOS).
4. `expo start`

## Features
- Tabs: Memories (upload/AI caption/time capsule), Health (charts/replay), Events (list/360 stub), Social (friends/chat), Profile (settings/paywall).
- Auth: Google/Phone stubs (add reCAPTCHA for phone).
- State: Zustand for theme.
- Animations: Reanimated.

## Plug-ins
- OpenAI: In generateCaption and summarizeHealth.
- Health: Replace dummies with Apple Health/Google Fit SDKs.
- Run on device via Expo Go.
- 
