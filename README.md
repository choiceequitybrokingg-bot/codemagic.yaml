# codemagic.yaml
workflows:   android-workflow: name: Android Build   max_build_duration: 60 environment: flutter: stable xcode: latest  scripts:- name: Get Flutter packages script: flutter pub get- name: Build APK script: flutter build apk --release artifacts:- build/app/outputs/flutter-apk/app-release.apk  publishing:email: recipients:- your-email@example.com
