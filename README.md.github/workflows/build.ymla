name: build
on: [push, workflow_dispatch]
jobs:
  jar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: unzip -o phoneshop-forge-1.20.1.zip
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: gradle/actions/setup-gradle@v4
        with: { gradle-version: '8.8' }
      - run: gradle build --no-daemon
      - uses: actions/upload-artifact@v4
        with: { name: phoneshop-jar, path: build/libs/*.jar }
