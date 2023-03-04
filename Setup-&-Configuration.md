## Getting Started

1. Clone the repository from GitHub:

```bash
git clone https://github.com/CCExtractor/rutorrent-flutter
```

2. Navigate to project's root directory:

```bash
cd rutorrent-flutter
```

3. Check for Flutter setup and connected devices:

```bash
flutter doctor
```

4. ### [Setting up the .env file](/CCExtractor/rutorrent-flutter/wiki/Setting-up-the-.env-file)	

5. For IOS
- Uncomment ```platform :ios, '10.0'``` from ios/Podfile if commented
- cd into the new ios directory ```cd ios```
- From the ios directory ```pod install --verbose```

6. Run the app:

```bash
flutter run
```