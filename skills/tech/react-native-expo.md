# React Native + Expo Patterns

## Overview

Production patterns for React Native apps using Expo SDK 52+, including Expo Router for file-based navigation, performance optimizations, and handling floating tab bars.

## Core Principles

1. **Use Expo Router** for file-based navigation
2. **Performance first** - Memoize expensive computations, virtualize lists
3. **Handle floating tab bars** - Proper padding and fade components
4. **Consistent theming** - Single source for colors and spacing
5. **TypeScript throughout** - Strict typing for props and navigation

## File Structure

```
app/
├── (auth)/                 # Auth screens (login, signup)
│   ├── _layout.tsx         # Auth stack layout
│   ├── login.tsx
│   └── signup.tsx
├── (tabs)/                 # Main tab screens
│   ├── _layout.tsx         # Tab bar configuration
│   ├── index.tsx           # Home tab
│   ├── discover/           # Nested stack in tab
│   │   ├── _layout.tsx
│   │   ├── index.tsx
│   │   └── [slug].tsx      # Dynamic route
│   ├── progress/
│   │   ├── _layout.tsx
│   │   └── index.tsx
│   ├── ai/
│   │   └── index.tsx
│   └── profile.tsx
├── onboarding/             # Onboarding flow
├── settings/               # Settings screens
└── _layout.tsx             # Root layout

components/
├── ui/                     # Generic UI components
│   ├── BottomFade.tsx
│   └── Button.tsx
├── home/                   # Home screen components
├── workout/                # Workout components
└── programs/               # Program components

hooks/
├── useTabBarPadding.ts
└── useAuth.ts

lib/
├── supabase.ts
├── theme.ts
└── events.ts
```

## Patterns & Examples

### Expo Router Tab Layout

```typescript
// app/(tabs)/_layout.tsx
import { Tabs } from 'expo-router';
import { Platform } from 'react-native';
import { Colors } from '@/lib/theme';

export default function TabLayout() {
  return (
    <Tabs
      screenOptions={{
        headerShown: false,
        tabBarActiveTintColor: Colors.greenBrand,
        tabBarInactiveTintColor: Colors.textSecondary,
        tabBarStyle: {
          position: 'absolute',  // Floating tab bar
          bottom: Platform.OS === 'ios' ? 25 : 15,
          left: 16,
          right: 16,
          height: 76,
          borderRadius: 38,
          backgroundColor: Colors.surface,
          borderTopWidth: 0,
          elevation: 0,
          shadowColor: '#000',
          shadowOffset: { width: 0, height: 4 },
          shadowOpacity: 0.3,
          shadowRadius: 8,
        },
        tabBarLabelStyle: {
          fontSize: 11,
          fontWeight: '500',
        },
      }}
    >
      <Tabs.Screen
        name="index"
        options={{
          title: 'Home',
          tabBarIcon: ({ color }) => <HomeIcon color={color} />,
        }}
      />
      <Tabs.Screen
        name="discover"
        options={{
          title: 'Discover',
          tabBarIcon: ({ color }) => <CompassIcon color={color} />,
        }}
      />
      {/* ... other tabs */}
    </Tabs>
  );
}
```

### Handling Floating Tab Bar Padding

```typescript
// hooks/useTabBarPadding.ts
import { Platform } from 'react-native';
import { useSafeAreaInsets } from 'react-native-safe-area-context';

const TAB_BAR_HEIGHT = 76;
const TAB_BAR_BOTTOM_IOS = 25;
const TAB_BAR_BOTTOM_ANDROID = 15;

export function useTabBarPadding(extraPadding = 0): number {
  const insets = useSafeAreaInsets();
  const tabBarBottom = Platform.OS === 'ios' ? TAB_BAR_BOTTOM_IOS : TAB_BAR_BOTTOM_ANDROID;

  return TAB_BAR_HEIGHT + tabBarBottom + extraPadding;
}

// Usage in screen:
function HomeScreen() {
  const bottomPadding = useTabBarPadding(24);

  return (
    <FlatList
      contentContainerStyle={{ paddingBottom: bottomPadding }}
      // ...
    />
  );
}
```

### BottomFade Component

```typescript
// components/ui/BottomFade.tsx
import { LinearGradient } from 'expo-linear-gradient';
import { Platform, StyleSheet, View } from 'react-native';

const TAB_BAR_HEIGHT = 76;
const TAB_BAR_BOTTOM = Platform.OS === 'ios' ? 25 : 15;

export function BottomFade() {
  const totalHeight = TAB_BAR_HEIGHT + TAB_BAR_BOTTOM + 30; // Extra fade

  return (
    <View style={[styles.container, { height: totalHeight }]} pointerEvents="none">
      <LinearGradient
        colors={['transparent', 'rgba(0,0,0,0.8)', '#000']}
        locations={[0, 0.5, 1]}
        style={StyleSheet.absoluteFill}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    position: 'absolute',
    bottom: 0,
    left: 0,
    right: 0,
  },
});

// Usage:
function DiscoverScreen() {
  return (
    <SafeAreaView style={{ flex: 1 }}>
      <ScrollView>
        {/* Content */}
      </ScrollView>
      <BottomFade />  {/* Place after ScrollView */}
    </SafeAreaView>
  );
}
```

### Optimized FlatList

```typescript
// components/programs/ProgramList.tsx
import { FlatList, StyleSheet } from 'react-native';
import { useCallback, useMemo } from 'react';
import { useTabBarPadding } from '@/hooks/useTabBarPadding';

interface Props {
  programs: Program[];
  onSelect: (program: Program) => void;
}

export function ProgramList({ programs, onSelect }: Props) {
  const bottomPadding = useTabBarPadding(24);

  // Memoize render function
  const renderItem = useCallback(({ item }: { item: Program }) => (
    <ProgramCard
      program={item}
      onPress={() => onSelect(item)}
    />
  ), [onSelect]);

  // Memoize key extractor
  const keyExtractor = useCallback((item: Program) => item.id, []);

  // Memoize content style
  const contentStyle = useMemo(() => ({
    paddingBottom: bottomPadding,
    paddingHorizontal: 16,
  }), [bottomPadding]);

  return (
    <FlatList
      data={programs}
      renderItem={renderItem}
      keyExtractor={keyExtractor}
      contentContainerStyle={contentStyle}
      showsVerticalScrollIndicator={false}
      // Performance optimizations
      removeClippedSubviews={true}
      maxToRenderPerBatch={10}
      windowSize={5}
      initialNumToRender={8}
      // Item layout for fixed height items
      getItemLayout={(_, index) => ({
        length: CARD_HEIGHT,
        offset: CARD_HEIGHT * index,
        index,
      })}
    />
  );
}
```

### Theme Configuration

```typescript
// lib/theme.ts
export const Colors = {
  // Brand
  greenBrand: '#34D399',
  greenBrandDark: '#10B981',

  // Surface
  background: '#000000',
  surface: '#1A1A1A',
  surfaceElevated: '#2A2A2A',

  // Text
  textPrimary: '#FFFFFF',
  textSecondary: '#9CA3AF',
  textTertiary: '#6B7280',

  // Style colors
  crossfit: {
    primary: '#FF643D',
    secondary: '#FF8A65',
    background: 'rgba(255,100,61,0.22)',
    border: 'rgba(255,100,61,0.6)',
  },
  hyrox: {
    primary: '#FFF04B',
    secondary: '#FFE082',
    background: 'rgba(255,240,75,0.22)',
    border: 'rgba(255,240,75,0.6)',
  },
  strength: {
    primary: '#818CF8',
    secondary: '#A5B4FC',
    background: 'rgba(68,149,255,0.22)',
    border: 'rgba(68,149,255,0.6)',
  },
};

export const Spacing = {
  xs: 4,
  sm: 8,
  md: 16,
  lg: 24,
  xl: 32,
};

export const BorderRadius = {
  sm: 8,
  md: 12,
  lg: 16,
  full: 9999,
};
```

### Event-Based Cross-Component Communication

```typescript
// lib/events.ts
type EventType = 'PREFS_CHANGED' | 'LOG_CREATED' | 'ENROLLMENT_UPDATED';

interface Event {
  type: EventType;
  payload?: unknown;
}

type Listener = (event: Event) => void;
const listeners = new Set<Listener>();

export function emit(event: Event) {
  listeners.forEach(listener => listener(event));
}

export function subscribe(type: EventType, callback: (event: Event) => void) {
  const listener: Listener = (event) => {
    if (event.type === type) callback(event);
  };
  listeners.add(listener);
  return () => listeners.delete(listener);
}

// Usage in component:
function ProgressCard() {
  const [progress, setProgress] = useState<Progress | null>(null);

  useEffect(() => {
    // Initial load
    loadProgress();

    // Listen for updates
    const unsub = subscribe('LOG_CREATED', () => {
      loadProgress(); // Refresh when workout logged
    });

    return unsub;
  }, []);
}
```

## Anti-Patterns

### ❌ Inline Styles in Render

```typescript
// BAD - Creates new object every render
function Card() {
  return (
    <View style={{ padding: 16, backgroundColor: '#1A1A1A' }}>
      {/* ... */}
    </View>
  );
}

// GOOD - Use StyleSheet
const styles = StyleSheet.create({
  card: {
    padding: 16,
    backgroundColor: '#1A1A1A',
  },
});

function Card() {
  return <View style={styles.card}>{/* ... */}</View>;
}
```

### ❌ Anonymous Functions in FlatList

```typescript
// BAD - Creates new function every render
<FlatList
  data={items}
  renderItem={({ item }) => <ItemCard item={item} />}  // New function each render
  keyExtractor={(item) => item.id}  // New function each render
/>

// GOOD - Use useCallback
const renderItem = useCallback(({ item }) => <ItemCard item={item} />, []);
const keyExtractor = useCallback((item) => item.id, []);

<FlatList
  data={items}
  renderItem={renderItem}
  keyExtractor={keyExtractor}
/>
```

### ❌ Ignoring Tab Bar Overlap

```typescript
// BAD - Content hidden behind floating tab bar
function Screen() {
  return (
    <ScrollView>
      <Content />
      {/* Last items hidden behind tab bar */}
    </ScrollView>
  );
}

// GOOD - Account for tab bar
function Screen() {
  const bottomPadding = useTabBarPadding(24);
  return (
    <ScrollView contentContainerStyle={{ paddingBottom: bottomPadding }}>
      <Content />
    </ScrollView>
  );
}
```

### ❌ Hardcoded Colors

```typescript
// BAD
<Text style={{ color: '#FF643D' }}>CrossFit</Text>

// GOOD
<Text style={{ color: Colors.crossfit.primary }}>CrossFit</Text>
```

## Proven Benefits

From CoreWOD production:

1. **60 FPS Scrolling**: Virtualized lists with getItemLayout
2. **Clean Navigation**: File-based routing is intuitive
3. **Consistent UI**: Single theme file for all screens
4. **Easy Updates**: Change tab bar once, affects all screens
5. **Type Safety**: Props and navigation fully typed

## Decision Framework

| Scenario | Solution |
|----------|----------|
| Long list (>20 items) | FlatList with optimizations |
| Fixed header with scroll | StickyHeaderComponent or animated header |
| Modal over tab bar | Use react-native Modal |
| Deep linking | Use Expo Router's path-based routing |
| Cross-tab communication | Event emitter pattern |

## Related Skills

- `architecture/service-layer-pattern` - Data flow
- `tech/supabase-backend` - Backend integration
- `tech/typescript-patterns` - Type definitions

## Source Projects

- **CoreWOD**: Full implementation
  - 5-tab floating bar with gradient fade
  - Nested stacks in Discover/Progress tabs
  - Cross-component events for real-time updates

## Version

Last updated: 2026-02-01
Based on: CoreWOD production (Expo SDK 52)
