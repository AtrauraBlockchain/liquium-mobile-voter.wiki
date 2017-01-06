First of all you have to download this repository to your computer.

With your console (terminal) you can do this by simply calling this command:

```
git clone git@github.com:AtrauraBlockchain/liquium-mobile-voter.git
```

When the download is completed, you have to enter to the app's directory with the following command:

```
cd liquium-mobile-voter
```

Then, you're ready to build your develop version of the app using the following commands:

```
npm install
bower update
ionic state restore
```

If you want then run the app in your smartphone, you've to follow the next commands depending if you're working in Android or iOS. When the commands are runned, they automatically display the app in your device (if it's connected) or in an emulator.

#### Android

```
ionic platform add android
ionic run android
```

#### iOS

```
ionic platform add ios
ionic run ios
```