# Activity 10: Optimized List - Discovery Challenge

## 📱 Project Overview

This template demonstrates performance optimization techniques for React Native apps. You'll learn to optimize images, tune FlatList performance, and use React memoization to create a smooth, production-ready list experience.

**Completion**: 65-70% pre-built with 7 TODO markers

## 🚀 Quick Start

### 1. Install Dependencies

```bash
npm install --legacy-peer-deps
```

**Why `--legacy-peer-deps`?**
React 19.0.0 is new and some packages haven't updated their peer dependency requirements yet. This flag tells npm to proceed anyway.

### 2. Start Development Server

```bash
npx expo start
```

### 3. Open on Your Device

- **Phone**: Scan QR code with Expo Go app
- **Web**: Press `w` in terminal
- **iOS Simulator**: Press `i` (Mac only)
- **Android Emulator**: Press `a`

## 📁 File Structure

```
activity-10-optimized-list/
├── App.js                          ✅ 100% Complete - Navigation setup
├── app.json                        ✅ 100% Complete - Expo config
├── package.json                    ✅ 100% Complete - Dependencies
├── .gitignore                      ✅ 100% Complete - Git ignore rules
│
├── screens/
│   ├── UnoptimizedList.js          ✅ 100% Complete - Slow demo (compare against this)
│   └── OptimizedList.js            ⚠️ 35% Complete - YOU'LL COMPLETE THIS
│
├── components/
│   ├── HeavyCard.js                ✅ 100% Complete - Unoptimized (for comparison)
│   └── OptimizedCard.js            ⚠️ 40% Complete - YOU'LL COMPLETE THIS
│
├── utils/
│   ├── ImageOptimizer.js           ✅ 100% Complete - Ready to use
│   └── PerformanceMonitor.js       ✅ 100% Complete - Ready to use
│
├── hooks/
│   └── useOptimizedData.js         ⚠️ 30% Complete - YOU'LL COMPLETE THIS
│
└── data/
    └── mockData.js                 ✅ 100% Complete - 1000+ test items
```

## ✅ What's Pre-Built (Use These!)

### ImageOptimizer Utility
**File**: `utils/ImageOptimizer.js`

Compresses and resizes images for optimal mobile performance.

```javascript
import { ImageOptimizer } from '../utils/ImageOptimizer';

// Optimize image for list rendering
const optimizedUri = await ImageOptimizer.optimizeForList(imageUri, 400);

// Create thumbnail
const thumbnail = await ImageOptimizer.createThumbnail(imageUri);

// Optimize for full screen
const fullScreen = await ImageOptimizer.optimizeForFullScreen(imageUri);
```

### PerformanceMonitor Utility
**File**: `utils/PerformanceMonitor.js`

Tracks component render counts and execution timing.

```javascript
import { PerformanceMonitor } from '../utils/PerformanceMonitor';

// Start timing
PerformanceMonitor.startTimer('myOperation');

// End timing
PerformanceMonitor.endTimer('myOperation'); // Logs duration

// Track render count
PerformanceMonitor.logRenderCount('MyComponent');
```

### UnoptimizedList Screen
**File**: `screens/UnoptimizedList.js`

Intentionally slow implementation showing performance problems:
- No memoization
- Large unoptimized images (800x600)
- No FlatList optimization
- Expensive calculations on every render

**Use this as a baseline for comparison!**

### Mock Data
**File**: `data/mockData.js`

Pre-generated dataset with 1000+ items:
- Random images from Unsplash
- Realistic dates, prices, descriptions
- Perfect for testing list performance

## 📝 Your Tasks (7 TODOs)

### TODO #1: Optimize Images Before Display
**File**: `screens/OptimizedList.js` (lines ~30-45)

Use ImageOptimizer to compress and resize images asynchronously.

### TODO #2: Implement FlatList Performance Props
**File**: `screens/OptimizedList.js` (lines ~70-85)

Add advanced FlatList props: `removeClippedSubviews`, `maxToRenderPerBatch`, `windowSize`, etc.

### TODO #3: Memoize OptimizedCard Component
**File**: `components/OptimizedCard.js` (lines ~15-20)

Wrap component with React.memo to prevent unnecessary re-renders.

### TODO #4: Use useMemo for Expensive Calculations
**File**: `screens/OptimizedList.js` (lines ~25-30)

Cache processed data to avoid recomputation on every render.

### TODO #5: Create useOptimizedData Hook
**File**: `hooks/useOptimizedData.js` (lines ~10-40)

Build reusable custom hook for data optimization pattern.

### TODO #6: Implement getItemLayout
**File**: `screens/OptimizedList.js` (lines ~50-55)

Enable FlatList virtualization with pre-calculated item positions.

### TODO #7: Measure Performance Improvements
**File**: `screens/OptimizedList.js` (lines ~20-25)

Use PerformanceMonitor to track and log optimization gains.

## 🎯 Success Criteria

Your completed activity should demonstrate:

- **Image Optimization**: Images compressed and resized appropriately for mobile
- **FlatList Optimization**: All performance props configured correctly
- **Memoization**: React.memo and useMemo prevent unnecessary work
- **Performance Improvement**: Optimized tab loads 2-3x faster than Unoptimized

### Performance Metrics to Check

1. **Load Time**: Optimized should load 50-70% faster
2. **Render Count**: Optimized should have 50-70% fewer renders
3. **Memory Usage**: Optimized should use 30-50% less memory
4. **Scroll Performance**: Optimized should maintain 60 FPS during fast scrolling

## 🔧 Testing Your Work

### Run the App
```bash
npx expo start
```

### Compare Tabs
1. Open **Unoptimized** tab first - note the lag and slow scrolling
2. Switch to **Optimized** tab - should be noticeably faster
3. Check console logs for performance metrics

### Performance Checklist
- [ ] App loads without errors
- [ ] Both tabs display 1000+ items
- [ ] Unoptimized tab is visibly slow
- [ ] Optimized tab scrolls smoothly
- [ ] Console shows performance timing logs
- [ ] Images load quickly in Optimized tab

## 📚 Key Technologies

- **React 19.0.0**: Latest React with improved memoization
- **React Native 0.79.5**: Latest stable RN version
- **Expo SDK ~54.0.0**: Expo development platform
- **expo-image-manipulator**: Image optimization library
- **@react-navigation**: Bottom tabs navigation

## 🐛 Troubleshooting

### Installation Issues
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install --legacy-peer-deps
```

### Metro Bundler Issues
```bash
# Clear Metro cache
npx expo start --clear
```

### Image Optimization Errors
- Ensure expo-image-manipulator is installed
- Check that image URIs are valid
- Verify internet connection for external images

### Performance Not Improving
- Check that React.memo is imported from 'react', not 'react-native'
- Verify getItemLayout returns correct values
- Ensure useMemo dependencies are correct
- Check console for any errors

## 📖 Additional Resources

- [React Native Performance Docs](https://reactnative.dev/docs/performance)
- [FlatList Optimization Guide](https://reactnative.dev/docs/optimizing-flatlist-configuration)
- [React Memoization](https://react.dev/reference/react/memo)
- [Expo Image Manipulator](https://docs.expo.dev/versions/latest/sdk/imagemanipulator/)

## 🎓 Learning Outcomes

After completing this activity, you'll be able to:
- Optimize images for mobile devices with compression and resizing
- Tune FlatList performance with advanced props
- Use React.memo and useMemo to prevent unnecessary re-renders
- Measure and improve app performance with monitoring tools
- Build production-ready, performant mobile applications

---

**Activity 10** | M1: Mobile Apps I Love | React Native & Expo SDK 54
