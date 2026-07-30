name: APK
on: [push]
jobs:
  b:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.22.0'
      - name: Fix project
        run: |
          if [! -d "app/android" ]; then
            flutter create app --project-name onetap_post --org com.onetap.post --platforms android
          fi
          cd app
          flutter pub get
      - name: Build
        run: |
          cd app
          flutter build apk --release
      - uses: actions/upload-artifact@v4
        with:
          name: apk
          path: app/build/app/outputs/flutter-apk/app-release.apk
