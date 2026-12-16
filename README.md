# One UI 9.0 (Android 17) Lenovo Tablet Port — Changelog

> **Supported Devices:** **Lenovo Legion Y700 4Gen (`TB322FC`)** · **YogaPad Pro 12.7 (`TB520FU`)**  
> Locked Bootloader (`Verified Boot Green`) · Widevine L1 · SELinux Enforcing · Unified Local OTA (Stock & KernelSU)

> 💡 **더 깔끔한 웹 버전 (기기 필터 · 한국어/English 전환 지원):** 👉 [패치내역 웹페이지 바로가기 (Korean)](https://xoey0814.github.io/oneui9-lenovo-changelog/) · [English](https://xoey0814.github.io/oneui9-lenovo-changelog/?lang=en)
>
> **지원 범위:** 갤럭시 스토어·Good Lock·DeX·세컨드 스크린 등 대부분 정상 작동 (제외: **Knox 관련 서비스**, **퍼스널 데이터 인텔리전스**, **온디바이스 오프라인 AI** — 원본 SM-X840/X940이 미디어텍 기반이라 스냅드래곤용 오프라인 AI 다운로드 불가로 갤럭시 스토어 업데이트 차단)

---

## 한국어 패치내역 (버전을 클릭해 펼치기)

<details open>
<summary><strong>Release v1.5 (2026-12-16 · 최신 · Prep Tool v1.3.1)</strong> — OTA 무한부팅 해결 · 북커버 순정 일원화 · 고정모드 앱별 주사율 · 홈/독바 확대 · 요가패드 롤백 0 초기화</summary>

#### 양 기기 공통
- **로컬 OTA 무한 재부팅·비행기모드 먹통 3단계 근본 해결:** Pre-reboot Dexopt + 안전 체크포인트 + 삼성 복구모드 오작동 차단 → '지금 다시 시작' 1회로 약 20초 만에 데이터·앱 그대로 정상 부팅.
- **북커버(폴리오 커버) 삼성 순정 메뉴 일원화:** 펜 설정 중복 제거 → `[설정 → 유용한 기능 → 액세서리]`('화면을 자동으로 켜고 끄기'·'자동 잠금해제') 직접 연동, OFF 시 센서 즉시 해제.
- **주사율 고정모드 앱별 설정 지원 & 최적화모드 전환 개선:** 고정모드에서도 앱별 주사율 적용·복귀, 최적화모드 홈↔앱 전환 부드러움 개선(절전 즉시 하강 유지), 유휴 폴링 제거로 10분+ 딥슬립 `0 mAh` 확인.
- **기본 홈·하단 독바 아이콘 확대(+14~15%) & 가로모드/Home Up 1:1 동기화.**
- **블루투스 오디오 호환성 영구 유지** (AAC/LDAC/게임 무음 방지 패치 향후 자동 유지).

#### YogaPad Pro 12.7 (`TB520FU`) 전용
- **`OneUI_Prep_Tool v1.3.1` — 고보안패치(픽셀OS 11월 등) 롤백 인덱스 0 자동 초기화:** `lapiSwitch`(GPLv3) 이식, 원클릭 롤백 0 초기화 → 순정 리커버리 원복 → One UI 9(8월) 연속 설치. (공식 OTA 수신·순정 8월 복원권 유지·NO-WIPE 호환·언락 차단)
- **비공식 펜 `AP602U`(Tab Pen Pro 2) 진동 & 엄지 더블클릭 대폭 개선:** PixelOS 최신 코드 대조 GATT 끊김·호버 종료 진동 꺼짐 수정. *(공식 펜 `AP600U` / 후면 테일 버튼 미지원)*

#### PC 도구 (`OneUI_Prep_Tool v1.3.1`) & 참고
- One UI 홈·퀵패널·주요 설정 백업/복원 보강, 전체 소스·GPLv3 라이선스 동봉.
- 미지원 확정: 비공개 폴더(Knox 의존), 삼성 듀얼 오디오(SW 출력 모듈 부재).
- Play Integrity 우회는 루팅 후 [주딱 가이드 글](https://gall.dcinside.com/mgallery/board/view/?id=andtabcus&no=26488) 참고.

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
<summary><strong>🌐 View Full English Changelog (v1.0 ~ v1.5)</strong></summary>

<br>

<details>
<summary><strong>Release v1.5 (2026-12-16 · Latest · Prep Tool v1.3.1)</strong> — Local OTA Bootloop Fix · Native Folio Cover · Fixed-Mode Per-App RR · Larger Home/Dock Icons · YogaPad Rollback-0 Reset</summary>

- **Common:** 3-layer Local OTA fix (Pre-reboot Dexopt + checkpoint + RescueParty neutralization — clean ~20s single reboot); native Samsung Folio Cover settings under `Advanced features → Accessories`; per-app refresh rate in Fixed mode + smoother Adaptive transitions (`0 mAh` 10-min deep sleep); +14–15% larger default Home/Dock icons with landscape & Home Up 1:1 sync; future-proof BT audio policy.
- **YogaPad Pro 12.7 (`TB520FU`):** `OneUI_Prep_Tool v1.3.1` automatic RPMB rollback-0 reset (`lapiSwitch` GPLv3) for locked higher-SPL devices (PixelOS / newer ZUI); improved unofficial `AP602U` BLE GATT, haptics & thumb double-tap.
- **PC Tool (`v1.3.1`):** Enhanced One UI Home/Quick Panel/settings backup & restore with full open-source code & GPLv3 license.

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
