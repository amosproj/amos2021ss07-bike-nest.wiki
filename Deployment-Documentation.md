# How to set up the Deployment of Frontend and Backend?

## Frontend
To build the Frontend one can simply follow the steps stated [here](https://docs.expo.io/distribution/building-standalone-apps/). For example I used the following code line in the `code` directory of the repository: 

`expo build:ios -t simulator --release-channel staging`

Expo then handles the whole building process by itself. Depending on the current workload of the Expo Building-Engine the setup of the build takes around 20 minutes. The current workload of the Building-Engine can be seen [here](https://expo.io/turtle-status). The building status can be followed in the Expo dashboard of the respective user account. 

To automate this we could use Expo GitHub Actions provided [here](https://github.com/expo/expo-github-action). This seems to be straightforward. 

If the Expo project is public, a link to the built .apk can be provided to users and the automated publishing should be done.