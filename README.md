# Digital Lamp Lighting System

A cross-device lamp lighting system that allows you to control lamp animations from different devices in real-time using Firebase.

## Features

- 🏮 Beautiful animated lamps with realistic flames
- 📱 Cross-device remote control (mobile → laptop/projector)
- 🔥 Real-time synchronization using Firebase
- 🌐 Ready for Vercel deployment
- ⚡ Progressive Web App features
- 🎯 Touch-optimized mobile interface
- 📺 Fullscreen mode for presentations

## How It Works

1. **Main Display** (`index.html`): Shows the animated lamps - open this on your laptop/projector
2. **Remote Control** (`remote.html`): Control interface - open this on your mobile device
3. **Firebase Sync**: Commands from the remote are instantly sent to the main display via Firebase Realtime Database

## Setup & Deployment

### Local Development
```bash
# Clone or download the project
cd SIH-1-main

# Start local server
python3 -m http.server 3000
# or
npx serve .

# Open main display: http://localhost:3000/index.html
# Open remote: http://localhost:3000/remote.html
```

### Deploy to Vercel

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Deploy:
```bash
vercel --prod
```

Or deploy via Vercel Dashboard:
1. Connect your GitHub repository
2. Import project
3. Deploy (no build configuration needed)

### Firebase Setup (Already Configured)

The project comes with Firebase already configured. If you want to use your own Firebase project:

1. Create a Firebase project at https://console.firebase.google.com
2. Enable Realtime Database
3. Update the Firebase config in both `index.html` and `remote.html`

## Usage

1. **Open Main Display**: 
   - Go to your deployed URL + `/index.html` (or locally)
   - This shows the lamp animation
   - Press 'F' for fullscreen mode

2. **Open Remote Control**:
   - Go to your deployed URL + `/remote.html` on your mobile
   - Wait for "Connected to Firebase" status
   - Tap "LIGHT NEXT" to light lamps one by one
   - Tap "Reset" to turn off all lamps

3. **Keyboard Controls** (on both devices):
   - Spacebar: Light next lamp
   - 'R': Reset all lamps
   - 'F': Toggle fullscreen (main display only)

## Project Structure

```
├── index.html          # Main lamp display
├── remote.html         # Remote control interface
├── a.png              # Logo image
├── vercel.json        # Vercel deployment config
├── package.json       # Project metadata
└── README.md          # This file
```

## Technical Details

- **Frontend**: Pure HTML, CSS, JavaScript (ES6 modules)
- **Backend**: Firebase Realtime Database
- **Styling**: CSS Grid, Flexbox, CSS animations
- **Cross-device**: Firebase real-time listeners
- **Mobile-optimized**: Touch events, haptic feedback
- **Performance**: Optimized animations, efficient DOM updates

## Customization

- **Number of lamps**: Use the input field on the main display
- **Lamp styling**: Modify CSS variables in `index.html`
- **Animation speed**: Adjust transition durations in CSS
- **Firebase paths**: Update database references if needed

## Browser Support

- Chrome/Safari/Firefox (desktop & mobile)
- Modern browsers with ES6 module support
- Firebase SDK v10 compatible browsers

## License

MIT License - Feel free to use and modify!