## 2026-12-06
1. **Flutter / Dart SDK 최신화**
   - Flutter `3.50.1` / Dart `3.14.0` 환경 기준으로 업데이트 (`pubspec.yaml`의 `environment.sdk`: `'>=3.2.0 <4.0.0'` -> `^3.14.0`)
   - 더 이상 필요하지 않은 `dependency_overrides` (`win32`) 제거
2. **주요 패키지 업데이트 내역**
   - `cupertino_icons`: `^1.0.8` -> `^2.0.0`
   - `image_picker`: `^1.1.2` -> `^1.2.4`
   - `camera`: `^0.11.1` -> `^0.12.2`
   - `path_provider`: `^2.1.5` -> `^2.1.6`
   - `google_mlkit_face_detection`: `^0.13.1` -> `^1.0.3`
   - `google_mlkit_face_mesh_detection`: `^0.4.1` -> `^0.7.3`
   - `google_mlkit_selfie_segmentation`: `^0.10.0` -> `^1.0.3`
   - `path` (`^1.9.1`), `flutter_lints` (`^6.0.0`) 최신 호환 버전 유지
3. **코드 마이그레이션 및 플랫폼(Android / iOS) 설정 업데이트**
   - `lib/camera_view_page.dart`: `CameraView` 생성자에 `const` 및 `super.key` 적용, 조건문 중괄호 스타일 정리
   - Android (`android/`):
     - Gradle Wrapper: `8.12` -> `9.5.0`
     - Android Gradle Plugin (AGP): `8.7.3` -> `9.3.1`
     - Kotlin: `2.1.0` -> `2.4.20`
     - `android/app/build.gradle.kts`: AGP 9 내장 Kotlin 구성에 맞춰 `id("kotlin-android")` 제거, `JavaVersion.VERSION_17` 및 `kotlin { compilerOptions { jvmTarget = JvmTarget.JVM_17 } }` 적용
   - iOS (`ios/Podfile`): 최신 Google ML Kit 요구 사항에 맞춰 최소 iOS 배포 타겟 `platform :ios, '15.5'` 활성화
4. **정적 분석(`flutter analyze`) 결과**
   - 컴파일/분석 오류 **0 errors** 확인 (강의 시작용 스텁 코드의 미사용 변수/임포트 warning 및 Flutter 3.47+ `material.dart` deprecated info 외 오류 없음)

## 2025-05-31
1. 프로젝트 의존성 최신화
2. 빌드시 win32 오류 관련 수정
3. android 폴더 최신화
4. Flutter 3.32 빌드 확인

```yaml
dependency_overrides:
  win32:
```
