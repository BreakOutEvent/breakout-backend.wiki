## Using gradle
In order to use this project with gradle, follow these steps:

1. `git clone https://github.com/BreakOutEvent/breakout-backend.git`
1. `./gradlew bootRun`
1. Enjoy! 🎉

## Using docker
Note: This solution includes building the image from the Dockerfile yourself. In further versions, a prebuilt version will be pushed to docker-hub or something similar.

1. `git clone https://github.com/BreakOutEvent/breakout-backend.git`
2. `docker build -t breakout/backend`
3. `docker run  -p 8082:8082 breakout/backend`