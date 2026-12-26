# One UI 9.0 (Android 17) Lenovo Tablet Port — Changelog

> **Supported Devices:** **Lenovo Legion Y700 4Gen (`TB322FC`)** · **YogaPad Pro 12.7 (`TB520FU`)**  
> Locked Bootloader (`Verified Boot Green`) · **Play Integrity `3/3 STRONG` & Play Protect Certified (Non-Root)** · Widevine L1 · SELinux Enforcing · Unified Local OTA (Stock & KernelSU)

> 💡 **웹 버전 (기기 필터 · 한국어/English 전환 · Play Integrity 적용 원리 통합):** 👉 [패치내역 웹페이지 바로가기 (Korean)](https://xoey0814.github.io/oneui9-lenovo-changelog/) · [English](https://xoey0814.github.io/oneui9-lenovo-changelog/?lang=en) · [Play Integrity 원리](https://xoey0814.github.io/oneui9-lenovo-changelog/?tab=pi)
>
> **지원 범위:** 갤럭시 스토어·Good Lock·DeX(유선)·세컨드 스크린·**Smart View(무선 디스플레이)**·**보안 폴더**·**직장 프로필**·**삼성 헬스**·**삼성 TV 플러스**·**비루팅 Play Integrity `3/3 STRONG` & Play 프로텍트 기기 인증** 정상 작동  
> *(제외: 하드웨어 TEE/VaultKeeper/SAK 필수 Knox 서비스[삼성 패스·삼성 월렛·자동 차단·보안 Wi-Fi·갤러리 비공개 앨범], 퍼스널 데이터 인텔리전스, 온디바이스 오프라인 AI, 갤럭시 아바타 카메라, 무선 DeX — 무선 데스크탑 용도는 `scrcpy` 권장)*

---

## 한국어 패치내역 (버전을 클릭해 펼치기)

<details open>
<summary><strong>Release v1.10 (2026-12-26 · 최신)</strong> — 앱→홈·최근 앱 165/144Hz 풀 주사율 복원 · 손전등 5단계 먹통 크래시 해결 · 게임 볼륨 찢어짐 4B 해결 · 수동 밝기 저조도 정밀화 · Adaptive 3주기 &amp; 60fps 정착 · 시스템음 스테레오 · 펜↔OHO+ 공존 · Wi-Fi QR 복구 · 배터리 실스펙 교정 · USB-C DP/HDMI 외부 모니터 오디오</summary>

#### 양 기기 공통 (`/system` + 정적 RRO 1개 최소 침습 · `/vendor`·`/odm`·`framework.jar`·`SystemUI`·`TouchWizHome`·`SecSettings`·`persist` 100% 무변조)
- **앱→홈 / 최근 앱 제스처 165Hz·144Hz 절반 주사율 저하(82.5Hz / 72Hz) 완전 해결 (`/system/bin/surfaceflinger` 인플레이스 0-cave `High` 전용 패치):**
  - `최적화`·`144Hz`·`165Hz` 모드에서 앱→홈 스와이프·최근 앱 드래그 시 실제 `FrameInterval`이 120Hz 고정(`8.33ms`)보다 못한 **`82.5Hz(12.12ms)` (`TB322FC`) / `72.0Hz(13.89ms)` (`TB520FU`)**로 강제 꺾이던 원인을 규명했습니다. 삼성 One UI 9.0 `/system/bin/surfaceflinger` `RefreshRateSelector::getFrameRateOverrides`에 `FrameRateCategory::High` 상한이 `120.0f`로 하드코딩돼 `165Hz`(0.69) < `82.5Hz`(0.92), `144Hz`(0.60) < `72.0Hz`(0.80)로 감점 처리되며 `system_server`·`SystemUI`·`LiveWallpaper`·`TouchWizHome` 전체에 절반 주사율 오버라이드가 걸리고 있었습니다.
  - `0x382fc0..0x382fe4` 인플레이스 0-cave 패치(`FrameRateCategory::High` 전용 상한 해제, 340만 float32 전수 검증 `Low`/`Normal` 무변조)로 **`TB322FC` 앱→홈 `165.0fps(6.06ms)`**, **`TB520FU` 앱→홈 `144.0fps(6.94ms)`**로 완전 복원했습니다(`Low`/`Normal` 혼합 UID 절전·60fps 영상·유휴 `30Hz` 하강·`TouchWizHome_2017.apk` 삼성 서명 100% 보존).
- **퀵패널 손전등 밝기 조절 시 화면 먹통·손전등 꺼짐 수정 (`/system/bin/cameraserver` 28B 패치):**
  - 순정 삼성(`strengthMaximumLevel = 5`) 기준의 `SystemUI` 5단계 손전등 슬라이더가 레노버 순정 Camera HAL(`strengthMaximumLevel = 4`)에 `torchStrength = 5`를 전송하면 `ILLEGAL_ARGUMENT (-22)` 미처리 예외로 `SystemUI`가 크래시·재시작되던 버그를 해결했습니다.
  - `/system/bin/cameraserver` `AidlDeviceInfo3::turnOnTorchWithStrengthLevel`(`0x19d264` + 기존 `.text` 패딩 `0xd2fc0`)에서 벤더 HAL 호출 직전 `w1 = min(w19, mTorchStrengthMaxLevel)`로 클램프해 1~5단계 전 구간 무크래시(`SystemUI.apk`·`/vendor`·ELF 헤더 무변조)로 정상 동작합니다. *(참고: 레노버 순정 카메라 벤더 HAL 자체의 토치 출력 전류가 고정되어 있어 단계 이동 시 크래시·꺼짐 없이 안정 유지되며, 물리 LED 밝기 변화가 없는 것은 레노버 순정 하드웨어/HAL 사양입니다.)*
- **모든 게임에서 볼륨 슬라이더(퀵패널·OHO+) 조작 시 소리 찢어짐·음 지연 완전 해결 (`/system/lib64/libaudiopolicymanagerdefault.so` 4B 패치):**
  - 유튜브·치지직(`DEEP_BUFFER`, 40 ms)은 정상인데 오투잼 등 모든 저지연 게임(`PRIMARY|FAST`, 4 ms `FastMixer`)에서만 볼륨 드래그 시 소리가 찢어지고 밀리던 원인을 22회 실기 계측으로 특정했습니다. 삼성 Exynos 전용 `checkAndSetGainTableAnalogGain()`이 레노버 QTI HAL에서 100% 거부되는 `volumeDevice`/`volumeIndex`/`volumeStreamType`을 매 미세 볼륨 스텝마다 동기 `setParameters()`로 전송해 `AudioOut_D`를 건당 18 ms씩 정지시키고 있었습니다.
  - `0x0f8c88`에 4바이트 분기(`b 0xf9048`)를 적용해 불필요한 메타데이터 전송만 우회했습니다. 실기 검증 결과 25Hz 연속 스윕 누적 지연 **`+188.6 ms → +0.15 ms` (`TB322FC`) / `0.03 ms` (`TB520FU`)**, `FastMixer` overrun **`392 → 0건`**으로 해소되었으며, 실제 0~150 미세 게인·음소거·Dolby Atmos·BT 듀얼 오디오·통화 음량은 100% 유지됩니다.
- **수동 밝기 저조도(취침 전 0~4%) 급변 해소 (`services.jar` `DisplayDeviceConfig` 256점 지각 곡선):**
  - 선형 슬라이더/DDC와 선형 LCD PWM이 겹쳐 `0→1` 한 칸에 `TB322FC` `+1,600%` (`PWM 1→17/4095`), `TB520FU` `+450%` (`PWM 2→11/2047`)로 급변하던 구간에 **256점 하이브리드 지각 곡선 `g(f) = 0.08·f + 0.92·f²`** 를 원자적·멱등 적용했습니다.
  - `SystemUI`/`SecSettings`/RRO 무변조로 퀵패널·설정·OHO+·서드파티 슬라이더에 일괄 적용되며, 실물 PWM `0~4%`가 **`TB322FC` `[1,2,3,5,7,8,10,12,14,17,19]`**, **`TB520FU` `[2,3,4,5,6,6,7,8,9,11,12]`**로 정교하게 제어됩니다. 자동밝기 물리 휘도(오차 `<0.02 nits`, `NO-WIPE` 무영향), `Dim`/`Default`, 최대 밝기(`4095`/`2047`)를 100% 보존합니다.
- **Adaptive 165Hz/144Hz 3주기 SF 파이프라인 최적화 · 연속 스크롤 1000ms 유지 &amp; 60fps 영상 60Hz 정착 수정 (`/system/bin/surfaceflinger` + `/product/etc/build.prop` + `/system/etc/init/zz_oneui_display.rc`):**
  - **연속 스크롤 끊김 해소 &amp; 60fps 영상 60Hz 정착:** 기존 `set_touch_timer_ms=550ms`는 짧은 읽기 간격(0.6s)마다 LCD 주사율이 `165/144→30→165/144Hz`로 출렁이며 끊김을 유발하고, `mTouchControlTimer=250ms` 역전으로 60fps 영상이 고주사율에 영구 고착되던 문제가 있었습니다. `/product/etc/build.prop`의 **`set_touch_timer_ms=1000ms`**와 `/system/bin/surfaceflinger`(`0x52811c`)의 **`mTouchControlTimer=1200ms`(`mov w8, #0x4b0`)**로 200ms 안전 여유를 확보해 읽기·웹서핑 중 스와이프 끊김을 해소하고, 60fps 영상 `60.0 Hz` 정착 및 유휴 `30.0 Hz` 절전(딥슬립 `0 mAh`)을 모두 완벽히 유지합니다.
  - **기종별 3주기 SF 파이프라인 정렬:** `/vendor` 무변조로 `on post-fs-data`에서 **`TB322FC`(`165Hz`)는 `app=9.50ms / sf=8.00ms` (합계 `17.50ms < 3T=18.18ms`)**, **`TB520FU`(`144Hz`)는 `app=10.33ms / sf=10.00ms` (합계 `20.33ms < 3T=20.83ms`)**로 각 기기 피크 주사율의 3주기(`3T`) 이내에 정밀 정렬해 파이프라인 지연을 1프레임 단축했습니다(`TB322FC` `slow_drag 163.64fps · fast_fling 165.02fps` / `TB520FU` `fast_fling 144.00fps · 2+ 0.00%` 양 기기 실증).
- **설정 → 연결 → Wi-Fi 우측 상단 QR 코드 스캔 버튼 정상화 (`services.jar` `ActivityStarter$Request` 안전 폴백):**
  - 비활성화된 삼성 카메라(`com.sec.android.app.camera`)를 호출해 `ActivityNotFoundException`으로 무반응이던 Wi-Fi QR 스캔 인텐트를 `resolveInfo == null` 및 시스템 UID(`1000`)일 때만 One UI `SecSettings` 자체 내장 Wi-Fi QR 스캐너(`WifiDppEnrolleeActivity`, Camera 0 + ZXing 직접 연결)로 자동 연결하도록 수정했습니다(`SecSettings.apk` 서명 100% 무변조, 일반 앱 실행 오버헤드 0).
- **시스템 소리·알림음 USB 단자 쪽 단일 스피커 출력 수정 (`/system/bin/audioserver` 4B 패치):**
  - `DualSpeakerOutConfig::getMonoMixMode()`(`0xb7c38`)의 폰용 수화기 보호 `mode 3 → mode 0` 수정으로 시스템 소리·알림음도 정상 스테레오 출력되도록 복원했습니다(접근성 스피커 모노 `mode 2`·좌우 밸런스·Dolby Atmos·BT·`Widevine L1` 무영향).
- **펜 4종(`AP602U` 포함) `StylusEraserFilter` ↔ One Hand Operation+ · 접근성 · MultiControl 100% 공존 (`services.jar` 2-슬롯 투명 체이닝):**
  - 기존 `mInputFilter`를 외부 앱 전용으로 100% 순정 보존하고 펜 전용 슬롯 `mOneUiStylusFilter`를 추가해 `외부 필터(F) → 펜 필터(Stylus)` 다운스트림 투명 체이닝(`event.copy()` 격리 + 예외 폴백), 비필기 0-홉 패스트패스, `onUninstalled()` 고착 버그 해소를 구현했습니다.
- **설정 → 태블릿 정보 → 배터리 정보 용량 오표기 수정 (`/product/overlay/OneUiBatteryProfileOverlay.apk`, 무프로세스 정적 RRO):**
  - 기존 탭 S11(`gts11wifixx`) RRO의 `power_profile.xml`(`8400 mAh`)이 그대로 노출되던 문제를 `priority=200` 정적 RRO(`hasCode=false`, 백그라운드 프로세스 0개)로 교정해 **`TB322FC` `7600 mAh` / `TB520FU` `10200 mAh`**(실기 BMS `charge_full_design` 일치)로 정확히 표기되도록 수정했습니다.
- **USB-C DP/HDMI 외부 디스플레이(스피커 내장 모니터) 오디오 출력 지원 (`services.jar` `OneUiQcomDpAudioObserver` + `TB322FC` PAL XML 바인드마운트):**
  - 기존 One UI `WiredAccessoryManager`가 Qualcomm `soc:qcom,msm-ext-disp` DP/HDMI extcon을 감지하지 못하고 `address=""`를 전달해 `AUDIO_DEVICE_OUT_HDMI` 포트가 미연결되며 DeX 설정의 **`연결된 디스플레이에서 소리 재생`** 스위치가 비활성화되던 문제를 해결했습니다.
  - 1초 폴링·루팅 없이 **100% 커널 Netlink `UEventObserver` 이벤트 기반**(`OneUiQcomDpAudioObserver`, `controller=X;stream=Y` 동적 매핑, 미연결 시 CPU/배터리 오버헤드 `0`)으로 구현했고, `TB322FC`는 `/vendor` 무변조로 `PAL_DEVICE_OUT_HDMI` 백엔드(`DISPLAY_PORT-RX-0`) 1줄 보정 XML을 `on early-boot` 바인드마운트했습니다(`TB520FU`는 순정 `DISPLAY_PORT-RX` 일치). 실물 C-to-C DP 모니터(`Acer XB323QK NV`)에서 DeX 설정 ON/OFF 스위치 즉시 활성화 및 모니터 스피커(`DISPLAY_PORT-RX-0`) ↔ 태블릿 내장 스테레오 스피커 실시간 전환·SELinux AVC `0건`을 검증했습니다.
- **로컬 OTA 안내:** `v1.9` 사용자는 `v1.9 → v1.10` 단독 Delta OTA(순정/KSU 공용) 1회로 데이터 유지 업그레이드할 수 있습니다. (`v1.8` 이하는 풀 EDL `NO-WIPE` 1회 또는 순차 OTA 적용)

#### 추가 사용자 피드백 감사 결과 (미적용 안내)
- **`aptX Adaptive` 네이티브 ROM 통합 검토:** `oneui_libbluetooth_jni_v14.so`에 코덱 본체가 부재하고 `GalaxyCodecTools`(MIT) 구현을 네이티브 이식하려면 19개 런타임 C++ 심벌 훅·vtable 합성·HCI VSC 변조가 필요해 `v1.7` 삼성 듀얼 오디오·LDAC·LE Audio·`APK Sig Block 42` 안정성을 훼손하므로 비루팅 네이티브 통합은 미채택했습니다. (양 기종 벤더 ADSP/BT NVM은 무손상이므로 루팅 사용자는 기존처럼 `GalaxyCodecTools`를 선택 사용 가능합니다.)

</details>

<details>
<summary><strong>Release v1.9 (2026-12-25)</strong> — TB520FU 비루팅 Play Integrity persist 의존성 영구 제거 · 편안하게 화면 보기(블루라이트 필터) 네이티브 복원 · TB520FU 실내 자동밝기 Y700 수준 정렬</summary>

#### 양 기기 공통
- **편안하게 화면 보기 (Eye Comfort Shield / 블루라이트 필터) 네이티브 정상화 (`OneUiEyeComfortOverlay.apk`):**
  - 레노버 `/vendor` 무변조 환경에서 삼성 `framework-res.apk` 내 `config_ColorMatrix_RGB_Values*` 10개 색온도 배열이 1항목 스텁(`7000,255,255,255`)으로 남아 색온도가 변하지 않던 문제를 코드 패치 없는 정적 RRO(`/product/overlay/OneUiEyeComfortOverlay.apk`, `priority=100`)로 근본 해결했습니다.
  - 7000K→2300K 전 구간 색온도·강도 슬라이더가 정상 작동하며, 기존 `선명한 화면 고급 설정(RGB)` · `자연스러운 화면` · `Widevine L1` · 자동밝기에 전혀 영향을 주지 않습니다.
- **비루팅 네이티브 Play Integrity 지문 해석 공용 보강 (`framework.jar` `OneUiSamsungIdentity`):**
  - `ro.oneui.vendor.fingerprint` 우선 조회 → 비어 있을 때만 `ro.vendor.build.fingerprint` 폴백 구조로 보강했습니다 (`TB322FC`는 기존 정적 `/vendor/build.prop` 폴백 동작 100% 유지).
- **로컬 OTA 안내:** `v1.8` 사용자는 `v1.8 → v1.9` 단독 Delta OTA(`~15.8 MiB`, 순정/KSU 공용) 1회로 데이터 유지 업그레이드할 수 있습니다. (`v1.7` 이하는 풀 EDL `NO-WIPE` 1회 또는 순차 OTA 적용)

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **비루팅 Play Integrity `persist/fingerprint.txt` 의존성 영구 제거:**
  - 순정 `18.5.10.037`을 한 번도 부팅하지 않은 기기(PixelOS · `17.5.10.096` · 내수 ZUI 출발)에서 `/mnt/vendor/persist/fingerprint.txt` 부재·구버전으로 `BASIC ONLY` / Play 프로텍트 미인증이 발생하던 문제를 `/system/build.prop` 1줄(`ro.oneui.vendor.fingerprint=Lenovo/TB520FU/TB520FU:17/CQ2A.260712.001/ZUI_18.5.10.037_260929_ROW:user/release-keys`)로 영구 해결했습니다 (`/mnt/vendor/persist` 및 `/vendor` 완전 무변조, `ro.vendor.build.fingerprint` 구버전/미존재 상태에서도 `3/3 STRONG` + `기기가 인증됨` 실기 검증 완료).
- **실내 자동밝기 Y700(`TB322FC`) 수준 상향 정렬 (`TB520FUBrightnessV2Overlay.apk` + 첫 부팅 1회 SBS 리셋):**
  - `TB520FU` 실내 자동밝기 곡선(`100/180/400 lux → 145/180/215 nits`, 예: `334 lux` 기준 `141.7 → 205.3 nits`)을 `TB322FC`와 균형 정렬하고, `NO-WIPE` 업그레이드에서도 즉시 반영되도록 첫 부팅 1회성 `cmd display reset-brightness-configuration` 시드를 적용했습니다. 어두운 환경(`0/5 lux → 14/22 nits`), 수동 밝기 구간(`26..255`), 650 nits 패널 상한 및 `2026-08-05` 롤백 트랙은 그대로 유지됩니다.

#### 사용자 피드백 감사·확인 안내 (미적용/사용 안내)
- **Dolby Atmos:** 양 기기(`TB322FC` AIDL / `TB520FU` HIDL) 모두 `v1.8`부터 `libswdap_legacy.so` `DlbDap2Process::process()` DSP가 오디오 믹서에서 실동작(ON↔OFF 및 프로필별 파라미터 전환 확인)하고 있어, `audioserver` `LD_PRELOAD`/벤더 `.so` 복사 방식의 비공식 패치는 안정성·`TB520FU` 비호환 사유로 미채택했습니다.
- **`AP602U` 펜 지우개 전환 관련 안내 (알려진 이슈):** 엄지 더블탭/테일 버튼은 기본값이 지우개가 아니므로 펜 설정에서 지정해야 하며, 스퀴즈 홀드 지우개는 **필기 중 길게 누르기 + 삼성노트 `S펜 버튼으로 지우기` ON + 에어 리모컨 OFF** 조건이 필요합니다. 또한 **One Hand Operation+ · 접근성 · MultiControl 등 외부 입력 필터가 슬롯을 점유·교체하면 지우개 필터가 해제된 뒤 고착되는 버그**가 1차 확인되어, 다음 업데이트(`v1.10`)에서 2-슬롯 투명 체이닝 방식으로 근본 수정할 예정입니다.

</details>

<details>
<summary><strong>Release v1.8 (2026-12-24 · Prep Tool v1.3.4)</strong> — 비루팅 네이티브 Play Integrity 3/3 STRONG & Play 프로텍트 기기 인증 · 보안 폴더/직장 프로필/삼성 헬스/삼성 TV 플러스 · Smart View · Wi-Fi 통계/배터리 SOH/Dolby/안정화 통합</summary>

#### 양 기기 공통
- **비루팅 네이티브 Play Integrity `3/3 STRONG` & Google Play 프로텍트 `기기가 인증됨` 기본 지원:**
  - 별도 루팅, PIF, TrickyStore, AlwaysStrong, 유출 키박스 없이 부트로더 잠금(`Verified Boot Green`) + 각 기기 출고 순정 `StrongBox`만으로 **Play Integrity `BASIC / DEVICE / STRONG (3/3)`**과 **Play 스토어 `기기가 인증됨`**을 기본 통과합니다.
  - `com.google.android.gms` 및 `com.google.android.gms.unstable` 2개 프로세스에만 기기 순정 벤더 지문을 동적 정합하고, 나머지 모든 앱과 시스템 UI는 기존 One UI 모델(`SM-X840` / `SM-X940`)을 그대로 유지합니다. ([적용 원리 기술 참고](https://xoey0814.github.io/oneui9-lenovo-changelog/?tab=pi))
  - *※ **기존 루팅 우회 모듈 사용자 필수 안내:** `PlayIntegrityFix` · `AlwaysStrong` · `TEESimulator` · `TrickyStore` 등이 활성화돼 있으면 네이티브 경로와 충돌합니다. ① 해당 모듈을 **반드시 비활성화 또는 삭제 후 재부팅** → ② **`Google Play 서비스`와 `Google Play 스토어` 2개 앱 데이터 삭제** → ③ Play 스토어 재실행 후 `기기가 인증됨` 및 Integrity Checker `3/3 STRONG` 통과를 확인하세요. (클린 풀 EDL 설치자는 별도 작업 불필요)*
- **삼성 보안 폴더(`User 150+`) · 직장 프로필 · 삼성 헬스 · 삼성 TV 플러스 네이티브 지원:**
  - 별도 루팅/KnoxPatch 모듈 없이 비루팅 순정 상태에서 **보안 폴더**, **직장 프로필**, **삼성 헬스**, **삼성 TV 플러스**가 정상 작동하며 스토어 앱 업데이트도 그대로 유지됩니다. *(삼성 패스·월렛·자동 차단·보안 Wi-Fi·갤러리 비공개 앨범은 하드웨어 TEE/VaultKeeper/SAK 의존으로 제외)*
- **Smart View (무선 디스플레이 / Miracast) 비-HDCP 호환 지원:**
  - `wlan.wfd.hdcp=disable` 적용으로 Windows 11 무선 디스플레이 등 외부 Miracast 기기와의 Smart View 화면 미러링이 정상 작동합니다 (`Widevine L1` / `HDCP-2.3` DRM 무영향 실측 확인). *(세컨드 스크린은 기존과 동일하게 정상 작동하며, 무선 DeX는 `desktopmode` 구조상 제외되어 `scrcpy` 데스크탑 모드를 권장합니다.)*
- **삼성 Wi-Fi 상태·트래픽 통계 복원 (`semwifi-service.jar`):**
  - Wi-Fi 연결 중 `SemClientModeImpl`이 `DisconnectedState`에 고착되어 분당 ~60회 발생하던 `mSemTrafficStats is null` 오류를 해소하고 정상 연결 상태(`ConnectedState`) 및 트래픽 통계를 복원했습니다.
- **배터리 `SOH`(배터리 수명) 커널 연동 & 예외 로그 정리 (`services.jar`):**
  - 커널 `/sys/class/power_supply/battery/soh` 값을 삼성 배터리 상태(`mSavedBatteryAsoc`, Android 속성 `10`, 삼성 속성 `107`)에 연동하고 미존재 삼성 노드 파싱 예외(`BattUtils` `NumberFormatException`)를 제거했습니다 (기존 80% 충전 보호 및 `TB520FU` 펜 부착 Doze 정상화 100% 유지).
- **잠금 PIN 변경 시 `KmxService` 백그라운드 크래시 억제 & 시스템 로그 정리:**
  - `FabricCryptoLib.jar` 상태 가드로 PIN 설정·변경 시 `KmxService` 백그라운드 크래시를 제거(`KmxService.apk` 서명 무손상)하고, 레노버 `vold` 미지원 F2FS 노드 조회 `Slog.wtf` 및 `HyPer` 미지원 HAL 반복 로그(`HyPerHalVersion is not Exist`)를 정리했습니다.
- **로컬 OTA 안내:** `v1.7` 사용자는 `v1.7 → v1.8` 단독 Delta OTA 1회로 데이터 유지 업그레이드 가능하며, `v1.6` 이하 사용자는 풀 EDL(`NO-WIPE`) 1회 적용을 권장합니다.

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **Dolby Atmos HIDL 정책(`:lazy`) 정렬:** `stage_policy.conf`에 `STAGE_EFFECT_DOLBY_PROXY:lazy`를 적용해 오디오 재생 중 반복 발생하던 `DlbEffectParamParser` / `Invalid data` / `unknown parameter 22` 오류를 0건으로 해소했습니다 (`2026-08-05` 롤백 트랙 · Goodix 측면 지문 · `/odm`·`/vendor`·`vendor_boot`·`dtbo` 무변조 유지).

</details>

<details>
<summary><strong>Release v1.7 (2026-12-23)</strong> — 2계층 OTA 루팅 모듈 자동 보호막 · 삼성 듀얼 오디오 & 블루투스 코덱 완전 해결 · 스타일러스 4종/120Hz VRR 락 · 북커버 프리징 예방 · ART 자동 최적화</summary>

#### 양 기기 공통
- **2계층 `OTA Safe-Merge Guard` (루팅 모듈 자동 보호막 & 재부팅 안내):**
  - OTA 재부팅 직전(`1계층`) 및 새 슬롯 초기 부팅(`2계층`)에서 현재 활성화된 KernelSU 모듈만 일시 비활성화하고, Virtual A/B 병합(`4초대`)이 안전하게 끝난 뒤 **원래 켜져 있던 모듈만 자동 복원 + 1회 자동 재부팅**합니다 (`AlwaysStrong` 등 루팅 모듈에 의한 OTA 부트루프 원천 예방).
  - **※ 안내:** 루팅 모듈이 활성화된 기기는 안전 병합 후 모듈 복원을 위해 **자동으로 1회 더 재부팅(총 2회)**되며, 비루팅 또는 활성 모듈이 없는 기기는 기존과 동일하게 **1회 재부팅**으로 완료됩니다. (`[설정 → 소프트웨어 업데이트]` 완료 화면에도 안내 문구 추가)
- **삼성 듀얼 오디오 & 블루투스 코덱(버즈4 프로 · LDAC · AAC · SBC · LE Audio) 전면 해결:**
  - 삼성 **듀얼 오디오** 2대 동시 재생 시 무음·지지직 노이즈 문제와 **듀얼 ↔ 단독 기기 반복 전환 후 무음·SBC 고착·유튜브 고속 스킵** 현상(`keep_dual_playing` `2→1` 잔류 버그)을 근본 해결했습니다.
  - 부팅 초기(`on load-bpf-programs`)에 AAC VBR 및 QTI 듀얼모드 트랜스포트 충돌 프로퍼티를 정리해 버즈4 프로·샥즈·LDAC 스피커 단독/듀얼 모두 안정적으로 출력됩니다.
- **스타일러스 4종(`AP500U`/`AP501U`/`AP600U`/`AP602U`) & 주사율 '최적화' 모드 개선:**
  - **`AP501U` 버튼 인식 보완** (삼성노트·스타노트 버튼 라우팅 개선, `BTP-131` 호환 유지).
  - **`AP600U` 에어 리모컨 중복 수정:** `두 번 두드리기(327)`를 재생/정지(`SLOT_MAIN`)로, `위/아래 밀기(334/335)`를 이전/다음으로 명확히 분리.
  - **주사율 '최적화' 모드 펜 간헐 끊김 해결:** 펜 호버·필기 활성 중 `120Hz` 고정 락(`min=120/max=120`)을 걸어 VRR 하강 순간의 끊김을 차단.
  - **`AP602U` 테일 길게 누르기 `지우개 홀드` 선택 추가** (기본값은 `에어 리모컨 전환` 유지) 및 **에어 리모컨 기본값 OFF**(`Settings.Global` 이관으로 삼성 기본 `ON` 오염 차단).
- **잠금화면 프리징·발열 예방 (`FolioCover`) & 버전별 1회성 ART 최적화:**
  - 북커버 홀 센서 400ms 디바운스·연타 차단 가드 추가로 잠금화면 비정상 기상/프리징·발열 위험을 예방했습니다.
  - 새 릴리스 업그레이드 후 첫 정상 부팅에서 **딱 1회**만 OTA 미커밋 고아 `.staged` ART 캐시(`170~346 MB`)를 자동 정리하고, 패치/바인드마운트된 핵심 5종(`설정`·`LenovoPenKB`·`블루투스`·`홈`·`SDHMS`)을 **`speed-profile` 네이티브 AOT**로 즉시 컴파일합니다.
  - 불필요한 레거시 스크립트/RC 데드파일 정리 및 10분 자동 실사용 + 10분 딥슬립(양 기기 `0 mAh`, 크래시/ANR/툼스톤 0건) 검증 완료.

#### Lenovo Legion Y700 4Gen (`TB322FC`) 전용
- **듀얼 오디오 노이즈(치지직) 완전 해결:** QTI AIDL 오디오 HAL(`libaudiohal@aidl.so`) SW A2DP 부분 쓰기 보정 및 QTI BT AIDL 세션 정합성 패치로 듀얼 오디오 동시 재생 시 발생하던 지지직 노이즈·무음을 해결했습니다.

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **듀얼 오디오 QTI 오프로드/AIDL 세션 정합화:** `TB520FU` 전용 `btaudio_offload_if.so` 및 `libbluetooth_audio_session_aidl_qti.so` 바인드 마운트 패치로 듀얼 오디오 노이즈·무음을 완전 해결했습니다 (`/odm`·`/vendor`·`vendor_boot`·`dtbo` 무변조 유지).

</details>

<details>
<summary><strong>Release v1.6 (2026-12-21 · Prep Tool v1.3.3)</strong> — 스타일러스 4종·에어 리모컨 완성 · 요가패드 펜 부착 대기 광탈 해결 · 로컬 OTA 안정화/온라인 확인 · Y704 NTFS SD & GPU 최적화</summary>

#### 양 기기 공통
- **레노버 스타일러스 4종(`AP500U`/`AP501U`/`AP600U`/`AP602U`) 통합 지원 & 에어 리모컨:**
  - `AP602U` 실물 튜닝(연속 필기 연필 진동, 스퀴즈 1회 에어 커맨드·호버 펜 전환·홀드 지우개, 테일 1회 삼성노트·2회 실행취소·길게누름 에어 리모컨 토글) 및 `AP500U`/`AP501U`/`AP600U` 버튼·제스처 통합 지원.
  - **One UI 통합 에어 리모컨:** 미디어 재생/다음곡/이전곡, 카메라 촬영/줌, PPT·갤러리·이북 슬라이드 넘기기, 유튜브 쇼츠·릴스·틱톡 스와이프 지원(길게 누름 = 이전).
  - **주요 필기 앱 버튼 완벽 호환:** 삼성노트(갤럭시 스토어 최신판) 홀드-투-지우개·호버 펜 전환, 스타노트·플렉슬 펜 전환 및 가상 지우개 동시 지원.
- **로컬 OTA 안정화 & 온라인 최신 버전 확인 (`v1.6`부터 버튼 1회 확인 지원):**
  - Virtual A/B 병합 안정화(`4초대` 단일 머지 완료), `[설정 → 소프트웨어 업데이트]`에 **'최신 버전 확인'** 버튼 추가(GitHub `ota.json` 연동 → 최신 내역 및 Google Drive 바로가기).
  - **Delta OTA 이중 안전 가드:** 기반 버전 불일치 및 비활성 슬롯(`vbmeta`/`vendor_boot`) 오염 감지 시 Delta OTA를 사전 차단하고 `OneUI Prep Tool` 1회 풀 EDL(`NO-WIPE`) 복원 안내.
- **시스템 안정성·UI·편의성 대폭 개선:**
  - **첫 부팅 직후 자동회전 센서 멈춤 자동 복구** · **돋보기 딥슬립 중 충전기 분리 크래시(패스트부트 재부팅) 해결** · **부팅 `SvcAgent` 크래시 제거**.
  - **홈/독바·Good Lock Home Up 85% 및 3버튼 고정 태스크바 하단 잘림 해결**, One UI 9 순정 카메라 아이콘 자동 반영, 기기 전체 초기화(공장초기화) 안정화.
  - **Win11 휴대폰과 연결 개별 앱 가로모드 지원** · **Wi-Fi 태블릿 비GMS 앱 위치 폴백** · **Dolby Atmos 설정 초기화 오류 교정**.

#### Lenovo Legion Y700 4Gen (`TB322FC`) 전용
- **외장 microSD 카드 NTFS 네이티브 지원** (삼성 내 파일·시스템 레벨 바로 인식).
- **GPU DVFS 성능 최적화 (`1100/900/607 MHz` `IPerf2`)**, 게임 모드 해상도 스케일 보호, 전원 버튼·게임 패널 복귀(`PanelReturn`) 및 LegionSpace `'메모'` 표시 수정.
- **수동 BLE 펜 스캔·페어링 UI** 및 삼성 순정 **에어 커맨드** 활성화.

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **[치명적 수정] 펜 부착 시 대기 배터리 광탈(Doze 영구 차단) 원천 해결:** 펜 역방향 무선충전(`wls_tx`)이 본체 무선충전으로 오인되어 Doze가 막히던 문제를 수정해 펜을 붙인 상태에서도 정상 Doze 및 10분 딥슬립 `0 mAh` 달성.
- **양 슬롯 `vbmeta` 자동 동기화 가드** 내장(PRC/ROW/순정/KSU 통합 Delta OTA 안정성 강화), Qi 자석 부착 BLE 자동 페어링 보강, 중복 펜 입력 설정 정리.

#### PC 도구 (`OneUI_Prep_Tool v1.3.3`) & 참고
- **`TB520FU` 1클릭 `fastboot oem clearindex` 초고속 롤백 0 초기화** (잠금 상태 `8ms` 완료, 기존 EDL+TWRP 폴백 유지).
- **루팅 기기 `Shell` 루트 권한 미승인 정밀 감지·권장 알림** (공식/스푸핑 매니저 구분, 미루팅 오탐 0).
- **C-to-C USB 3.0+ 케이블 USB 2.0 오탐 수정** (유선 실측 벤치마크 우선 적용으로 불필요한 Wi-Fi 우회 방지).
- **구버전·비활성 슬롯 오염 감지 및 1회 풀 EDL(`NO-WIPE`) 복원 안내** · 보안/EDL/복원 P0·P1 전면 보강.
- Play Integrity 우회는 루팅 후 [주딱 가이드 글](https://gall.dcinside.com/mgallery/board/view/?id=andtabcus&no=26488) 참고.

</details>

<details>
<summary><strong>Release v1.5 (2026-12-16 · Prep Tool v1.3.1)</strong> — OTA 무한부팅 해결 · 북커버 순정 일원화 · 고정모드 앱별 주사율 · 홈/독바 확대 · 요가패드 롤백 0 초기화</summary>

#### 양 기기 공통
- **로컬 OTA 무한 재부팅·비행기모드 먹통 3단계 근본 해결:** Pre-reboot Dexopt + 안전 체크포인트 + 삼성 복구모드 오작동 차단 → '지금 다시 시작' 1회로 약 20초 만에 데이터·앱 그대로 정상 부팅.
- **북커버(폴리오 커버) 삼성 순정 메뉴 일원화:** 펜 설정 중복 제거 → `[설정 → 유용한 기능 → 액세서리]`('화면을 자동으로 켜고 끄기'·'자동 잠금해제') 직접 연동, OFF 시 센서 즉시 해제.
- **주사율 고정모드 앱별 설정 지원 & 최적화모드 전환 개선:** 고정모드에서도 앱별 주사율 적용·복귀, 최적화모드 홈↔앱 전환 부드러움 개선(절전 즉시 하강 유지), 유휴 폴링 제거로 10분+ 딥슬립 `0 mAh` 확인.
- **기본 홈·하단 독바 아이콘 확대(+14~15%) & 가로모드/Home Up 1:1 동기화.**
- **블루투스 오디오 호환성 영구 유지** (AAC/LDAC/게임 무음 방지 패치 향후 자동 유지).

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **`OneUI_Prep_Tool v1.3.1` — 고보안패치(픽셀OS 11월 등) 롤백 인덱스 0 자동 초기화:** `lapiSwitch`(GPLv3) 이식, 원클릭 롤백 0 초기화 → 순정 리커버리 원복 → One UI 9(8월) 연속 설치.
- **비공식 펜 `AP602U`(Tab Pen Pro 2) 진동 & 엄지 더블클릭 1차 개선.**

</details>

<details>
<summary><strong>Release v1.4 (2026-12-15)</strong> — BT 게임 오디오·AAC/LDAC · Dolby Atmos · 외장 모니터/DeX 터치패드 · 게임 부스터 FPS · 요가패드 통합 OTA</summary>

#### 양 기기 공통
- **블루투스 게임 오디오 먹통·지지직·무음 전면 해결 & AAC/LDAC 복구** (에어팟·버즈2/3/4 프로·샥즈 정상 출력 / 충돌 원인 SSC·UHQ 비활성화).
- **Dolby Atmos (돌비 애트모스) 정상 복구.**
- **외장 모니터(USB-C DP) 정상화 & DeX 터치패드 커서 완전 복구:** 4K 60Hz / QHD·FHD 120Hz 실제 출력, 1/4 잘림 해결, `[외부 디스플레이]` 메뉴 이동.
- **선명한 화면 고급 설정 색상 튐 해결** · **삼성 게임 부스터 실시간 FPS 복구** · **레노버 게임 보기 여백 순수 검정색** · **Play 스토어 디바이스 케어 숨김** · **화면 자동 꺼짐 30분/사용 안 함 추가.**

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **PRC/ROW 단일 통합 Delta OTA 도입** (v1.2→v1.3 설치 루프 해결).
- **펜 충전 팝업 1초 무한 깜빡임 수정** 및 `AP602U` 모델명·1차 진동 보강.

</details>

<details>
<summary><strong>Release v1.3 (2026-12-14 · Prep Tool v1.2.7)</strong> — Zero-LSPosed 내장 · 갤러리 AI · 대기 배터리 최적화 · 펜/S펜/모니터 통합 · 세컨드 스크린</summary>

#### 양 기기 공통
- **Zero-LSPosed 전 기능 네이티브 내장** (비루팅 순정 100% 동일 동작).
- **클린 설치 후 USB MTP·디버깅 오류 수정** · **BT 음향/LDAC/멀티포인트 개선** · **갤러리 AI 4모드 정상화.**
- **대기 배터리(Deep Doze)·발열 대폭 최적화** · **펜/키보드/S펜/외부 모니터 통합 설정** · **PC 세컨드 스크린 직접 연결 복구** · **홈/독바 연동 1차** · **게임 부스터 CPU/GPU/RAM 갱신 & PDI 크래시 제거.**
- **`OneUI_Prep_Tool v1.2.7`:** 풀롬 기본값 `WIPE · 순정` 변경 (기존 One UI 9 기기는 자동 `NO-WIPE`).

#### Lenovo Legion Y700 4Gen (`TB322FC`) 전용
- **유튜브 등 영상 일시정지 후 화면 멈춤 해결** · **삼성 '내 파일' microSD 표시 복구** · **레노버 게임 패널 바깥 터치 닫기.**

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **Tab Pen Pro 필기 진동·소리·제스처 & 전용 키보드 매핑 내장** · **대기 누수 백그라운드 추가 정리** · **2026-08 보안패치 유지 및 9월+ 사전 경고.**

</details>

<details>
<summary><strong>Release v1.2 (2026-12-10)</strong> — PIN 영구 잠금 해결 · 게임 부스터/성능모드 · 듀얼 앱 전체 해제 · 펜 120Hz · Wi-Fi 6E</summary>

#### 양 기기 공통
- **PIN/비밀번호 변경 시 영구 잠금 해결** · **삼성 게임 부스터 정상화** · **듀얼 메신저 모든 앱·게임 복제 해제.**
- **펜 사용 시 120Hz 자동 최적화** · **선명한 화면 RGB 화이트밸런스 수정** · **게임 소리 찢어짐 / `scrcpy` 끊김 / 한국 Wi-Fi 6E 개선.**

#### Lenovo Legion Y700 4Gen (`TB322FC`) 전용
- **레노버 성능 모드(4.32GHz 등) 정상화** · **레노버 성능 모니터 강제 종료 수정** · **21:9 울트라 와이드 화면 깨짐 해결.**

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **어두운 곳 오동작 방지 팝업 해결** · **퀵쉐어 실패 해결** · **빅스비 먹통 수정** · **전용 키보드 오른쪽 Alt 한/영 전환** · **충전 바이패스 실기 검증 완료.**

</details>

<details>
<summary><strong>Release v1.1 (2026-12-09 · Prep Tool v1.2.6)</strong> — USB 디버깅 OFF MTP 해결 · 충전 바이패스 개선 · 60% 충전 제한 해제</summary>

#### 양 기기 공통
- **USB 디버깅 OFF 상태 PC 파일 전송(MTP) 잠김·끊김 해결** · **충전 바이패스 전면 개선** · **기존 ZUI 60% 충전 제한 자동 해제.**
- **`OneUI_Prep_Tool v1.2.6`:** 느린 USB 2.0 백업 차단(USB 3.0 / LAN 전용), 통신 안정화 및 불필요 경고 숨김.

#### Lenovo Legion Y700 4Gen (`TB322FC`) 전용
- **레노버 게임 도우미 UI 쏠림·겹침 수정.**

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **전용 펜(`AP600U`) 및 키보드 한/영 키 초기 지원 추가** *(v1.2~v1.3에서 완성)*.

</details>

<details>
<summary><strong>Release v1.0 (2026-12-08 · 첫 정식 배포 · Prep Tool v1.2.5)</strong> — Verified Boot Green · Widevine L1 · 통합 로컬 OTA · 고속 부팅</summary>

#### 양 기기 공통
- **부트로더 잠금(`Verified Boot Green`) · Widevine L1 · SELinux Enforcing 정식 달성** (Knox 관련 서비스·퍼스널 데이터 인텔리전스·오프라인 AI 제외 대부분의 One UI 핵심 기능 작동).
- **순정/KernelSU 통합 단일 로컬 OTA** & **`OneUI_Prep_Tool v1.2.5`**(9008 드라이버 + 내장 6-LUN EDL 플래셔).
- 첫 부팅 46초 지연 해결(20초대 부팅) · 안면 인식 · 순정 ZuiCamera · RAM Plus 진성 ON/OFF · 30Hz 유휴 드롭 & 앱별 주사율 · 제스처 · SD/OTG · SMB3.

#### Lenovo Legion Y700 4Gen (`TB322FC`) 전용
- `SM-X840` 모델 정합 · 순정 750니트 밝기/자동밝기 곡선 · 전용 독바 RRO · 홀센서 북커버.

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- `SM-X940` 모델 정합 · **상단 전원버튼 Goodix 측면 지문인식 완전 활성화** · 순정 650니트 144Hz 밝기 곡선 · PRC/ROW 듀얼 리전 지원.

</details>

---

## English Changelog (Click to Expand)

<details>
<summary><strong>🌐 View Full English Changelog (v1.0 ~ v1.10)</strong></summary>

<br>

<details open>
<summary><strong>Release v1.10 (2026-12-26 · Latest)</strong> — Full 165/144Hz App→Home &amp; Recents Gesture Fix · Flashlight Step-5 Crash Fix · Game Volume 4B Fix · Smooth Low-End Manual Brightness · Adaptive 3-Period &amp; 60fps Settle · System Stereo · Stylus 2-Slot Coexistence · Wi-Fi QR Fix · Battery Spec Fix · USB-C DP/HDMI Audio</summary>

- **Common (Minimal-Invasion `/system` + 1 Zero-Process Static RRO · `/vendor`, `/odm`, `framework.jar`, `SystemUI`, `TouchWizHome`, `SecSettings` &amp; `persist` 100% Untouched):**
  - **App→Home / Recents Gesture >120Hz Half-Rate Throttle Fix (`/system/bin/surfaceflinger`, zero-cave in-place `High`-only patch):** Fixed the hardcoded `120.0f` upper cap in `RefreshRateSelector::getFrameRateOverrides` strictly for `FrameRateCategory::High` (`0x382fc0..0x382fe4`, verified across 3.4M float32 values with zero `Low`/`Normal` regression). Restores full **`165.0 fps (6.06 ms)` on `TB322FC`** and **`144.0 fps (6.94 ms)` on `TB520FU`** while preserving mixed-UID `Normal`/`Low` power savings, `30Hz` idle drop &amp; untouched `TouchWizHome_2017.apk` signature.
  - **Quick Panel Flashlight Brightness Slider Step-5 SystemUI Crash Fix (`/system/bin/cameraserver`, 28B patch):** Samsung `SystemUI` assumes `strengthMaximumLevel = 5` and sends `torchStrength = 5`, causing Lenovo's `maxLevel = 4` Camera HAL to throw unhandled `ILLEGAL_ARGUMENT (-22)` that crashes `SystemUI` (screen black flash + torch off). A 28B clamp at `AidlDeviceInfo3::turnOnTorchWithStrengthLevel` (`0x19d264` + `.text` padding `0xd2fc0`) caps `w1 = min(w19, mTorchStrengthMaxLevel)` before HAL invocation, eliminating the crash across all 1–5 slider steps with `SystemUI.apk` &amp; `/vendor` untouched. *(Note: Lenovo's stock vendor Camera HAL outputs a fixed physical torch current, so moving steps 1–5 stays safely lit without crashing, while physical LED brightness remains constant per stock hardware/HAL behavior.)*
  - **Game Audio Volume-Slider Crackling &amp; Latency Fix (`/system/lib64/libaudiopolicymanagerdefault.so`, 4B patch):** Eliminated dead Samsung-only `volumeDevice`/`volumeIndex`/`volumeStreamType` parameters rejected 100% by Lenovo QTI HAL that stalled `PRIMARY|FAST` game audio by ~18 ms per fine-volume tick (`0x0f8c88: b 0xf9048`). Live 25Hz sweep drift dropped from **`+188.6 ms` to `+0.15 ms` (`TB322FC`) / `0.03 ms` (`TB520FU`)** and FastMixer overruns `392 → 0`, preserving full 0–150 software gain, mute, Dolby Atmos &amp; BT Dual Audio.
  - **Smooth Low-End Manual Brightness Perceptual Curve (`services.jar` `DisplayDeviceConfig`, 256-pt spline):** Applied an idempotent 256-point hybrid curve `g(f) = 0.08·f + 0.92·f²` fixing the linear-on-linear 0–4% cliff (`TB322FC` 1→17 +1,600% → `[1,2,3,5,7,8,10,12,14,17,19]`; `TB520FU` 2→11 +450% → `[2,3,4,5,6,6,7,8,9,11,12]`) uniformly across Quick Panel, Settings, OHO+ &amp; 3rd-party sliders while keeping auto-brightness nits (`<0.02 nits`) and peak 750/650 nits invariant.
  - **Adaptive 165/144Hz 3-Period SF Pipeline, 1000ms Swipe Continuity &amp; 60fps Video 60Hz Settle Fix (`/system/bin/surfaceflinger` + `/product/etc/build.prop` + `/system/etc/init/zz_oneui_display.rc`):**
    - Raised `/product/etc/build.prop` `ro.surface_flinger.set_touch_timer_ms` from `550ms` → **`1000ms`** and synced `surfaceflinger` `mTouchControlTimer` (`0x52811c`) from `250ms` → **`1200ms`** (`200ms` safety buffer), eliminating mid-reading LCD mode-switch hitching while keeping 60fps video `60.0 Hz` settle and `30.0 Hz` idle drop (0 mAh deep sleep) fully intact.
    - Applied per-device `/vendor`-free `on post-fs-data` SF durations: **`TB322FC` (`165Hz`): `9.50 / 8.00 ms` (`17.50 ms < 3T=18.18 ms`)** and **`TB520FU` (`144Hz`): `10.33 / 10.00 ms` (`20.33 ms < 3T=20.83 ms`)**, achieving true 3-period (`3T`) pipelines on both panels (`TB322FC` `slow_drag 163.64 fps · fast_fling 165.02 fps`; `TB520FU` `fast_fling 144.00 fps · 0.00% 2+ skips`).
  - **Settings → Connections → Wi-Fi Top-Right QR Scan Button Fix (`services.jar` `ActivityStarter$Request` fallback):** Redirects unresolved (`resolveInfo == null`) system-UID Wi-Fi QR scan intents targeting disabled `com.sec.android.app.camera` to One UI's built-in `WifiDppEnrolleeActivity` (Camera 0 + ZXing auto-connect) with zero `SecSettings.apk` modification and zero hot-path overhead.
  - **System Sound / Notification Single-Speaker Fix (`/system/bin/audioserver`, 4B patch):** Patched `DualSpeakerOutConfig::getMonoMixMode()` at `0xb7c38` (`mode 3 → 0`) for full stereo system/notification audio (Accessibility Mono `mode 2`, balance, Dolby Atmos, BT &amp; `Widevine L1` unaffected).
  - **Stylus Eraser Filter (`AP602U` &amp; 4 Lenovo Pens) ↔ OHO+ / Accessibility / MultiControl 100% Coexistence (`services.jar` 2-slot chaining):** Preserves stock `mInputFilter` for external apps, adds dedicated `mOneUiStylusFilter` with `F → Stylus` `event.copy()` chaining, 0-hop non-stylus fast path, and `onUninstalled()` stuck-state fix.
  - **Settings → About Tablet → Battery Capacity Fix (`/product/overlay/OneUiBatteryProfileOverlay.apk`, zero-process static RRO):** Overrides the inherited Tab S11 `power_profile.xml` (`8400 mAh`) with each tablet's actual BMS hardware capacity (**`7600 mAh`** on `TB322FC`, **`10200 mAh`** on `TB520FU`) with zero running processes (`hasCode=false`) and zero `framework.jar`/`SecSettings.apk` changes.
  - **USB-C DP/HDMI External Display Audio Output (`services.jar` `OneUiQcomDpAudioObserver` + `TB322FC` PAL XML bind-mount):** Replaced the missing Qualcomm `soc:qcom,msm-ext-disp` detection in One UI `WiredAccessoryManager` with a **100% kernel Netlink `UEventObserver`** (zero polling, dynamic `controller=X;stream=Y` mapping, zero idle overhead) plus a `/vendor`-untouched 1-line `PAL_DEVICE_OUT_HDMI → DISPLAY_PORT-RX-0` bind-mount on `TB322FC` (`TB520FU` stock already matches `DISPLAY_PORT-RX`). Enables One UI DeX's native **"Play audio on connected display"** ON/OFF switch with instant hardware switching between monitor speakers and internal tablet stereo speakers (`SecSettings.apk` untouched, 0 SELinux AVCs).
- **Evaluated &amp; Intentionally Unchanged:**
  - **`aptX Adaptive` native ROM integration:** Declined for non-root ROM integration because `oneui_libbluetooth_jni_v14.so` lacks the codec implementation and requires 19 runtime C++ hooks/vtable synthesis/HCI VSC rewriting that would jeopardize `v1.7` Dual Audio/LDAC/LE Audio &amp; APK signature integrity (vendor ADSP/BT NVM untouched; rooted users may optionally use MIT `GalaxyCodecTools`).

</details>

<details>
<summary><strong>Release v1.9 (2026-12-25)</strong> — TB520FU Non-Root Play Integrity Persist Independence · Native Eye Comfort Shield Fix · TB520FU Indoor Auto-Brightness Alignment</summary>

- **Common:**
  - **Native Eye Comfort Shield (Blue Light Filter) Fix (`OneUiEyeComfortOverlay.apk`):** Restored the 10 missing `config_ColorMatrix_RGB_Values*` (7000K→2300K) lookup tables via a zero-code static RRO (`/product/overlay/OneUiEyeComfortOverlay.apk`, `priority=100`). Color temperature and strength sliders work natively with zero impact on Vivid RGB, Natural screen mode, auto-brightness, or `Widevine L1`.
  - **Hardened Non-Root Play Integrity Lookup (`framework.jar` `OneUiSamsungIdentity`):** Checks `ro.oneui.vendor.fingerprint` first and falls back to `ro.vendor.build.fingerprint` (`TB322FC` static `/vendor/build.prop` fallback preserved 100%).
- **YogaPad Pro 12.7 (`TB520FU`):**
  - **Eliminated `persist/fingerprint.txt` Dependency for Non-Root Play Integrity:** Added `ro.oneui.vendor.fingerprint=Lenovo/TB520FU/TB520FU:17/CQ2A.260712.001/ZUI_18.5.10.037_260929_ROW:user/release-keys` to `/system/build.prop` so users coming from PixelOS / `17.5.10.096` / CN ZUI pass `3/3 STRONG` and Play Protect Certified automatically without touching `persist` or `/vendor`.
  - **Aligned Indoor Auto-Brightness With Y700 (`TB520FUBrightnessV2Overlay.apk` + 1-Time Boot SBS Reset):** Raised indoor auto-brightness curve (`100/180/400 lux → 145/180/215 nits`, ~`205 nits` at `334 lux`) with a one-time `cmd display reset-brightness-configuration` seed so `NO-WIPE` upgrades adopt it immediately while keeping dark-room `0/5 lux` (`14/22 nits`), manual scaling, 650 nits panel cap, and the `2026-08-05` rollback track intact.
- **Audit / Known-Issue Notes:** Verified Dolby Atmos DSP (`DlbDap2Process::process()`) is already active on both devices (no invasive `audioserver` preload needed). For `AP602U` pen eraser, assign eraser to double-tap/tail in Pen Settings or hold squeeze while writing with Samsung Notes *Use S Pen button to erase* ON & Air Remote OFF; a known conflict/stuck-state bug when another `InputFilter` (One Hand Operation+, Accessibility, MultiControl) takes over the single filter slot has been confirmed and is scheduled for a 2-slot transparent chaining fix in `v1.10`.

</details>

<details>
<summary><strong>Release v1.8 (2026-12-23)</strong> — Native Non-Root Play Integrity 3/3 STRONG &amp; Play Protect Certified · Secure Folder / Work Profile / Samsung Health / Samsung TV Plus · Smart View · Wi-Fi / Battery SOH / Dolby / Stability</summary>

- **Common:**
  - **Native Non-Root Play Integrity `3/3 STRONG` &amp; Play Protect Certified:** Aligns hardware vendor identity dynamically inside `com.google.android.gms` and `com.google.android.gms.unstable` only (no root, PIF, TrickyStore, or external keybox required; all other apps keep `SM-X840`/`SM-X940`). See [technical notes](https://xoey0814.github.io/oneui9-lenovo-changelog/?tab=pi). *(Important for rooted users with `PlayIntegrityFix` / `AlwaysStrong` / `TEESimulator` / `TrickyStore`: disable or remove those modules and reboot, then clear app data for both `Google Play services` and `Google Play Store` and relaunch Play Store to confirm Certified & `3/3 STRONG`.)*
  - **Native Secure Folder (`User 150+`), Work Profile, Samsung Health &amp; Samsung TV Plus:** Works natively without root/KnoxPatch while keeping store updates intact. *(Hardware TEE/VaultKeeper/SAK-dependent services—Samsung Pass, Wallet, Auto Blocker, Secure Wi-Fi, Gallery Private Album—remain excluded.)*
  - **Smart View (Wireless Display / Non-HDCP Miracast):** Added `wlan.wfd.hdcp=disable` for external Miracast displays (verified on Windows 11 Wireless Display with zero impact on `Widevine L1` / `HDCP-2.3`). *(Second Screen works normally; Wireless DeX is excluded—`scrcpy` desktop mode recommended.)*
  - **Samsung Wi-Fi State &amp; Traffic Stats (`semwifi-service.jar`):** Restored `SemClientModeImpl` `ConnectedState` and eliminated ~60/min `mSemTrafficStats is null` errors.
  - **Kernel Battery `SOH` Sync &amp; Exception Cleanup (`services.jar`):** Wired `/sys/class/power_supply/battery/soh` into `mSavedBatteryAsoc` / Android prop 10 / Samsung prop 107 and fixed `BattUtils` empty-node `NumberFormatException` (80% charge limit &amp; `TB520FU` pen Doze fix preserved).
  - **KmxService PIN-Change Crash Guard &amp; Log Cleanup:** Guarded `FabricCryptoLib.jar` to prevent background `KmxService` crashes when changing PIN (`KmxService.apk` signature untouched), and silenced unsupported `StorageManagerService` F2FS `Slog.wtf` and `HyPer` HAL missing logs.
- **YogaPad Pro 12.7 (`TB520FU`):** Aligned `stage_policy.conf` (`STAGE_EFFECT_DOLBY_PROXY:lazy`) to eliminate Dolby Atmos HIDL parameter errors during audio playback (`2026-08-05` rollback track, Goodix fingerprint, `/odm`/`/vendor`/`vendor_boot`/`dtbo` untouched).

</details>

<details>
<summary><strong>Release v1.7 (2026-12-23)</strong> — 2-Layer OTA Safe-Merge Guard · Samsung Dual Audio & BT Codec Overhaul · 4-Model Stylus & 120Hz VRR Lock · FolioCover Guard · Post-OTA ART Auto-Optimization</summary>

- **Common:** Added **2-Layer OTA Safe-Merge Guard** (auto-pauses active KernelSU modules before OTA reboot and auto-restores them after Virtual A/B merge with 1 automatic restore reboot — **2 reboots total for rooted devices with active modules, 1 reboot for non-root/no-active-module devices**, with clear in-UI notice in `Software update`); **resolved Samsung Dual Audio & Bluetooth codec issues** (Buds4 Pro/LDAC/AAC/SBC/LE Audio, Dual↔Solo switch silence/SBC lock/YouTube fast-skip via `keep_dual_playing` fix, boot-time AAC VBR/QTI dualmode prop hardening); **4-model stylus & Adaptive refresh fixes** (`AP501U` button routing, `AP600U` Air Remote double-tap vs slide split, `PenRefreshBridge` 120Hz lock during stylus activity, `AP602U` tail Hold-to-Erase option & Air Remote default OFF via `Settings.Global`); added `FolioCover` 400ms Hall debounce guard, **one-shot post-upgrade ART optimization** (auto-cleans `170–346 MB` orphaned `.staged` caches + compiles 5 core packages to `speed-profile`), legacy dead-file cleanup, and passed 10-min active + 10-min deep-sleep (`0 mAh`, 0 crashes/ANRs/tombstones) validation on both devices.
- **Lenovo Legion Y700 4Gen (`TB322FC`):** Patched QTI AIDL Audio HAL (`libaudiohal@aidl.so` SW A2DP partial-write handling) & QTI BT AIDL session to eliminate Dual Audio static noise and silence.
- **YogaPad Pro 12.7 (`TB520FU`):** Added dedicated `btaudio_offload_if.so` & `libbluetooth_audio_session_aidl_qti.so` bind-mount fixes for clean Dual Audio playback while keeping `/odm`, `/vendor`, `vendor_boot`, and `dtbo` 100% untouched.

</details>

<details>
<summary><strong>Release v1.6 (2026-12-21 · Prep Tool v1.3.3)</strong> — 4-Model Stylus & Air Remote · YogaPad Pen Standby Drain Fix · Online OTA Check & Slot Guard · Y704 NTFS SD & GPU DVFS</summary>

- **Common:** Unified 4-model Lenovo stylus support (`AP500U`/`AP501U`/`AP600U`/`AP602U`) with real `AP602U` hardware tuning (pencil haptics, squeeze/tail gestures, Air Command, Air Remote for media/camera/slides/Shorts) and full Samsung Notes / StarNote / Flexcil button & Hold-to-Erase compatibility; hardened Virtual A/B OTA (~4s merge), on-demand "Check for updates" button (GitHub `ota.json`), base-version & inactive-slot mismatch pre-OTA guard; fixed boot auto-rotate sensor stall, Magnifier deep-sleep crash, `SvcAgent` boot crash, Home Up 85% & 3-button taskbar clipping, factory reset BCB fallback, Windows Phone Link landscape mode, and Wi-Fi tablet location fallback.
- **Lenovo Legion Y700 4Gen (`TB322FC`):** Native external microSD NTFS support, GPU DVFS optimization (`1100/900/607 MHz` `IPerf2`), Game Mode scaling protection & `PanelReturn`, manual BLE pen scan UI & native Air Command.
- **YogaPad Pro 12.7 (`TB520FU`):** Critical fix for fake wireless-charging (`wls_tx`) state while pen is attached that blocked Doze and caused standby battery drain (verified `0 mAh` in 10-min deep sleep); automatic `vbmeta` slot sync guard & Qi BLE auto-pairing fallback.
- **PC Tool (`OneUI_Prep_Tool v1.3.3`):** 1-click locked `fastboot oem clearindex` (~8ms) for `TB520FU` (EDL+TWRP fallback kept), accurate rooted-but-ungranted Shell (`UID 2000`) backup prompt (Official & spoofed KernelSU, zero false positives), USB-C 3.0+ speed benchmark fix, and old-version / inactive-slot mismatch detection recommending 1-time Full EDL (`NO-WIPE`).

</details>

<details>
<summary><strong>Release v1.5 (2026-12-16 · Prep Tool v1.3.1)</strong> — Local OTA Bootloop Fix · Native Folio Cover · Fixed-Mode Per-App RR · Larger Home/Dock Icons · YogaPad Rollback-0 Reset</summary>

- **Common:** 3-layer Local OTA fix (Pre-reboot Dexopt + checkpoint + RescueParty neutralization — clean ~20s single reboot); native Samsung Folio Cover settings under `Advanced features → Accessories`; per-app refresh rate in Fixed mode + smoother Adaptive transitions (`0 mAh` 10-min deep sleep); +14–15% larger default Home/Dock icons with landscape & Home Up 1:1 sync; future-proof BT audio policy.
- **YogaPad Pro 12.7 (`TB520FU`):** `OneUI_Prep_Tool v1.3.1` automatic RPMB rollback-0 reset (`lapiSwitch` GPLv3) for locked higher-SPL devices (PixelOS / newer ZUI); initial `AP602U` BLE GATT, haptics & thumb double-tap improvements.

</details>

<details>
<summary><strong>Release v1.4 (2026-12-15)</strong> — BT Game Audio & AAC/LDAC · Dolby Atmos · External Monitor & DeX Touchpad · Game Booster FPS · Unified YogaPad OTA</summary>

- **Common:** Fixed BT game audio silence/crackling and restored AAC/LDAC; restored Dolby Atmos (`eac3-joc`); fixed USB-C DP external display scaling (4K 60Hz / QHD & FHD 120Hz) and DeX touchpad cursor; fixed Vivid advanced color flicker; restored Game Booster live FPS; pure-black Game View margins; hid blocked Device Care in Play Store; added 30-min/Never screen timeout.
- **YogaPad Pro 12.7 (`TB520FU`):** Unified PRC+ROW Delta OTA (fixed v1.2→v1.3 loop); fixed 1-sec stylus charging popup flicker & initial `AP602U` support.

</details>

<details>
<summary><strong>Release v1.3 (2026-12-14 · Prep Tool v1.2.7)</strong> — Zero-LSPosed Native Build · Gallery AI · Deep Doze Optimization · Unified Pen/Display Settings · Second Screen</summary>

- **Common:** All features built natively without LSPosed/root; fixed clean-flash USB MTP & debugging; improved BT/LDAC/multipoint; restored all 4 Gallery AI modes; major Deep Doze standby optimization; unified Pen/S-Pen/External Display settings; fixed Windows Second Screen; initial Home/Dock sync & Game Booster telemetry.
- **Lenovo Legion Y700 4Gen (`TB322FC`):** Fixed video pause-resume freeze; restored microSD in Samsung My Files; tap-outside to close Lenovo Game Panel.
- **YogaPad Pro 12.7 (`TB520FU`):** Built-in Tab Pen Pro haptics/sound/gestures & keyboard mapping; extra standby drain cleanup; preserved Aug 2026 SPL track.

</details>

<details>
<summary><strong>Release v1.2 (2026-12-10)</strong> — PIN Lockout Fix · Game Booster & Performance Modes · All-App Dual Messenger · Pen 120Hz · Wi-Fi 6E</summary>

- **Common:** Fixed PIN/password change lockout; restored Samsung Game Booster; unlocked Dual Messenger for all apps/games; auto 120Hz stylus mode; fixed Vivid RGB white balance; improved game audio, `scrcpy`, and KR/6GHz Wi-Fi.
- **Lenovo Legion Y700 4Gen (`TB322FC`):** Fixed Lenovo Performance Modes (4.32 GHz), Performance Monitor crash, and 21:9 Ultrawide scaling.
- **YogaPad Pro 12.7 (`TB520FU`):** Fixed low-light accidental touch popups, Quick Share, Bixby audio, Right-Alt key toggle, and verified bypass charging.

</details>

<details>
<summary><strong>Release v1.1 (2026-12-09 · Prep Tool v1.2.6)</strong> — MTP Without USB Debugging · Bypass Charging · Clear ZUI 60% Cap</summary>

- **Common:** Fixed PC MTP disconnects/locks with USB Debugging OFF; overhauled bypass charging; auto-cleared legacy ZUI 60% charge cap; `Prep Tool v1.2.6` USB 3.0/LAN enforcement.
- **Lenovo Legion Y700 4Gen (`TB322FC`):** Fixed Lenovo Game Assistant UI alignment.
- **YogaPad Pro 12.7 (`TB520FU`):** Initial `AP600U` stylus & keyboard language-key support.

</details>

<details>
<summary><strong>Release v1.0 (2026-12-08 · Initial Release · Prep Tool v1.2.5)</strong> — Verified Boot Green · Widevine L1 · Unified Local OTA · Fast Boot</summary>

- **Common:** Locked Bootloader (`Verified Boot Green`), Widevine L1, SELinux Enforcing, unified Stock/KSU local OTA, `OneUI_Prep_Tool v1.2.5`, ~20s boot fix, Face Unlock, ZuiCamera, real RAM Plus, 30Hz idle drop, gestures, SD/OTG, SMB3.
- **Lenovo Legion Y700 4Gen (`TB322FC`):** `SM-X840` alignment, stock 750-nit brightness curve, hotseat RRO, Hall-sensor folio cover.
- **YogaPad Pro 12.7 (`TB520FU`):** `SM-X940` alignment, working Goodix side fingerprint sensor, stock 650-nit 144Hz brightness curve, PRC/ROW dual region.

</details>

</details>

---

## Open Source Credits

| Project | License | Role |
|---|---|---|
| [LTBox](https://github.com/miner7222/LTBox) (`miner7222`) | GPL-3.0 | EDL 6-LUN flashing & `persist` protection design/compatibility for `OneUI_Prep_Tool` |
| [DynoBox](https://github.com/miner7222/DynoBox) (`miner7222`) | Apache-2.0 | 6-LUN dynamic `super` partition repacking & `dynobox-manifest.json` pipeline |
| [lapiSwitch](https://github.com/corrupt3904/lapiSwitch) (`corrupt3904` / `miner7222`) | GPL-3.0-or-later | `TB520FU` RPMB rollback index 0 reset engine |
| [TWRP for TB520FU](https://github.com/lenovo-sm8650/android_device_lenovo_TB520FU-twrp) (`lenovo-sm8650`) | GPL-3.0 | Official recovery image used during `TB520FU` rollback reset |
| [android_hardware_lenovo](https://github.com/lenovo-sm8650/android_hardware_lenovo) (`lenovo-sm8650`) | Apache-2.0 | Lenovo stylus GATT/haptics, keyboard & folio bridge reference |
| [android_device_lenovo_TB520FU](https://github.com/lenovo-sm8650/android_device_lenovo_TB520FU) (`lenovo-sm8650`) | Apache-2.0 | `TB520FU` stylus keylayout, haptics & device tree reference |
| [KnoxPatch](https://github.com/salvogiangri/KnoxPatch) (`salvogiangri`) | GPL-3.0 | Native Secure Folder, Work Profile, Samsung Health & Smart View (`wlan.wfd.hdcp`) patch reference |
