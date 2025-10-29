Crash Demo Android (WebView wrapper) - Light Theme
==================================================

What this is:
- A minimal Android Studio project that opens a WebView loading a small HTML/JS client.
- The client connects to a crash-style server via Socket.IO. You still need to run the Node.js server (server.js)
  from the earlier instructions and point the app to its address (e.g., http://192.168.1.10:3000).

How to use:
1. Unzip the project and open it with Android Studio.
2. In Android Studio, build & run on a connected Android device or emulator.
3. In the app, enter the server URL (e.g., http://10.0.2.2:3000 for emulator) and press 'اتصل' to connect.
4. The app will show rounds, multiplier ticks and let you press Cash Out.

Build APK (quick):
- In Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s). Then locate the generated APK.
- Alternatively generate a signed APK for distribution via Build > Generate Signed Bundle / APK...

If you want, I can:
- walk you step-by-step to build the APK on a friend/computer cafe,
- or prepare a GitHub Actions workflow to auto-build an unsigned debug APK when you push the project.
