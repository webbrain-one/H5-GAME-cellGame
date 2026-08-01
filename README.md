

# H5-GAME-cellGame

A cross-platform HTML5 mobile game built with Cocos2d-x JavaScript. Players guide and multiply cells in a dynamic environment, competing for high scores with built-in WeChat social sharing. Originally developed as an H5 showcase project with full native export support.

## 🌟 Features
- **Cross-Platform**: Runs on Web (H5), Android, iOS, Windows, Mac, and Linux
- **WeChat Integration**: Native sharing callbacks, social data tracking, and Weibo/Friend/Timeline support
- **Responsive Design**: Adapts to multiple screen resolutions with an included web-based device simulator
- **Multiple Game Modes**: Normal, Infinite/God Mode, and customizable difficulty settings
- **Optimized Build Pipeline**: Google Closure Compiler integration for production JS compression and minification

## 🛠 Tech Stack
- **Framework**: Cocos2d-x HTML5 / JavaScript Bindings (JSB)
- **Language**: JavaScript (ES5), C++ (Native Bridges & AppDelegate)
- **Build Tools**: Apache Ant, Google Closure Compiler
- **External APIs**: WeChat JS-SDK, Cocos2d Extensions, SimpleAudioEngine

## 📦 Installation & Setup

### Prerequisites
- Local HTTP Server (required for web testing due to WeChat API & XHR CORS policies)
- Cocos2d-x Engine (v3.x compatible structure)
- Platform SDKs: Android Studio, Xcode, or Visual Studio (for native builds)

### Web Version (H5)
1. Clone the repository:
   ```bash
   git clone https://github.com/AddBean/H5-GAME-cellGame.git
   cd H5-GAME-cellGame/cellGame
   ```
2. Ensure the Cocos2d-x HTML5 framework is placed at `../../frameworks/cocos2d-html5/` relative to the project root (standard Cocos Console layout).
3. Start a local development server:
   ```bash
   # Python
   python -m http.server 8080
   # Node.js
   npx http-server
   ```
4. Open `http://localhost:8080/index.html` in your browser.
5. For multi-resolution testing, open `simulator.html` to toggle device sizes, orientations, and zoom levels.

### Native Builds (Android / iOS / Desktop)
Native configurations are located in `project/proj.*`. Use the official Cocos2d-x JSB workflow:
- **Android**: Import `project/proj.android` into Android Studio or build via Cocos Console
- **iOS**: Open `proj.ios` in Xcode and build
- **Windows/Mac/Linux**: Compile using the respective IDEs in `proj.win32`, `proj.mac`, `proj.linux`

## 🚀 Usage & Gameplay
- **Controls**: Touch/click to navigate the cell, tap to fire/interact
- **Objective**: Multiply your cell count, survive enemy waves, and maximize your score
- **Sharing**: Trigger WeChat sharing via the integrated SDK to broadcast your cell count and gameplay messages
- **Simulation**: Use `simulator.html` to preview responsive layouts, test touch events, and verify scaling before native deployment

## 🔨 Build & Compression
The project includes an Ant build script (`build.xml`) for minifying and optimizing JavaScript for production:
```bash
ant compile_test_advanced
```
*Note: Requires Google Closure Compiler (`compiler.jar`) to be placed in the expected tools directory relative to the build path.*

## 📜 License
This project is released under the **MIT License**. See source file headers for full copyright notices.

## 🙏 Credits
- Original Development: `html5china` / `AddBean`
- Engine: [Cocos2d-x](https://www.cocos2d-x.org)
- Designed as an educational/demo H5 game project
