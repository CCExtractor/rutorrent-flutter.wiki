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

4. [Set up the .env file](/CCExtractor/rutorrent-flutter/wiki/Setting-up-the-.env-file)	


5. For IOS
- Uncomment ```platform :ios, '10.0'``` from ios/Podfile if commented
- cd into the new ios directory ```cd ios```
- From the ios directory ```pod install --verbose```

6. Run the app:

```bash
flutter run
```

7. Login to a seedbox

- Once you run the app you should be greeted with the [Login Page](https://github.com/CCExtractor/rutorrent-flutter#app-preview)
- You can use the credentials of your Seedbox (URL, username and password) if you have a Seedbox account
- Incase you do not have one, you'll have to run a Seedbox locally using a docker image.
- Refer [this article](https://buildwithmalik.medium.com/%EF%B8%8F-getting-started-with-rutorrent-flutter-setup-and-configuration-be183632cbce) for more info