# Universal NVH for Android — 개인정보처리방침 / Privacy Policy

시행일 / Effective: (초안 · draft — 게시하는 날짜로 바꿈 / set to the date of publishing)

## 한국어

Universal NVH for Android(이하 "앱")는 개인 개발자 Jinyoung (Gabriel) Park이 만든 무료 소음 · 진동 측정 · 분석 앱입니다.

1. **개발자가 받는 정보 없음** — 앱에는 계정, 광고, 분석(사용 추적) 도구가 없으며, 개발자는 사용자의 어떤 정보도 받지 않습니다.
2. **측정에 쓰는 정보 (휴대폰 안에 저장)**
   - 마이크: 사용자가 측정(모니터 또는 레코딩)을 시작했을 때만 소리를 측정 채널로 씁니다. 저장한 레코딩은 휴대폰의 공유 폴더(Documents/UniversalNVH)에 저장됩니다. 공유 폴더를 만들 수 없는 기기에서는 앱 폴더(Android/data/com.gabrielpark.universalnvh/files)에 저장됩니다. 사용자가 다른 폴더를 고르면 그곳에 저장됩니다. 공유 폴더의 파일은 휴대폰의 파일 앱과 USB로 연결한 PC에서 보이고, 사용자가 파일 접근을 허용한 다른 앱도 읽을 수 있습니다.
   - 가속도계: 측정 중 진동 채널로 기록합니다.
   - 위치(GPS): 위치 권한은 GPS 차속 채널을 켜고 측정을 시작할 때 묻습니다. 권한을 허용했고 휴대폰의 위치가 켜져 있으면, 그 뒤로는 GPS 차속 채널을 끈 측정에서도 측정하는 동안 정확한 위치를 씁니다. 레코딩을 저장하면 위치 · 고도 · 시각 · 속도 · 진행 방향 · 정확도를 담은 주행 궤적 파일(GPX)이 레코딩과 같은 폴더에 함께 저장되고, 레코딩의 시작 시각에는 위성 시각을 씁니다. 차속은 GPS 차속 채널을 켰을 때만 레코딩 안에 들어갑니다. 레코딩하지 않고 모니터만 한 위치는 화면의 지도에 쓰려고 앱이 끝날 때까지 메모리에만 두고 파일로 저장하지 않습니다. 위치를 기록하지 않으려면 휴대폰 설정에서 이 앱의 위치 권한을 끄거나 휴대폰의 위치를 끄세요.
   - 화면을 끄거나 다른 앱으로 옮겨도 사용자가 시작한 측정은 멈출 때까지 계속되며, 그동안 마이크 · 가속도계 · 위치를 쓰고 '측정 중' 알림을 표시합니다(알림 권한을 허용한 경우). 측정을 멈추면 사용도 끝납니다. 사용자가 시작한 측정 밖에서는 위치를 쓰지 않으며, '항상 허용' 위치 권한은 요청하지 않습니다.
3. **외부로 전달되는 경우 (사용자가 직접 켤 때만)**
   - 배경 지도: 지도를 켜면 화면에 보이는 지도 · 지형 타일을 받으려고 그 타일 번호가 타일 서버(기본: OpenStreetMap, 지형: AWS 공개 데이터, 또는 사용자가 지정한 서버)에 HTTPS로 전달됩니다. 타일 번호는 보고 있는 곳의 위치를 나타내며, 확대하면 수백 m 이내까지 좁혀집니다. 현재 위치를 따라가는 중이면 곧 사용자의 위치입니다. 인터넷 연결의 특성상 IP 주소도 그 서버에 보입니다. 레코딩과 궤적 파일은 보내지 않습니다. 기본값은 꺼짐이며, 켤 때 안내합니다.
   - 공유: 📤 공유를 누르면 지금 화면의 그림과 짧은 설명 글(열린 파일 또는 장비 이름, 탭 이름 포함)을 사용자가 고른 앱 하나에 넘깁니다. 화면에 지도가 보이면 그 지도도 그림에 들어갑니다.
   - 사용자가 직접 파일을 PC로 옮기거나, 저장 · 내보내기 창에서 클라우드 폴더를 고르거나, 다른 앱으로 보내는 경우. 궤적 파일(GPX)에는 정확한 위치가 들어 있으니 파일을 건네기 전에 확인하세요.
4. **보관과 삭제** — 저장한 파일은 사용자가 다른 곳으로 옮기지 않는 한 휴대폰에만 있습니다. 앱에는 저장한 레코딩과 궤적을 지우는 기능이 없으므로(저장하지 않은 레코딩은 앱에서 지울 수 있음) 휴대폰의 파일 앱이나 PC에서 지웁니다.
   - 앱을 삭제하면 앱 폴더(Android/data/com.gabrielpark.universalnvh)의 파일과 설정은 함께 지워집니다.
   - 공유 폴더(Documents/UniversalNVH)의 레코딩 · 궤적 · 결과 파일과 사용자가 다른 위치에 저장한 파일은 앱을 삭제해도 남습니다. 필요 없으면 직접 지우세요.
   - 앱 폴더의 파일은 Android 클라우드 백업에 포함되지 않습니다. 공유 폴더는 사용자가 쓰는 다른 백업 · 동기화 앱이 복사할 수 있습니다.
5. **아동** — 앱은 아동을 대상으로 하지 않습니다.
6. **문의** — anvpjy@gmail.com (Google Play 앱 페이지의 개발자 연락처와 같음)
7. **변경** — 이 방침이 바뀌면 이 페이지와 시행일을 고칩니다. 이번 개정(초안): 실제 동작에 맞게 위치 기록, 저장 폴더, 앱을 삭제한 뒤 남는 파일, 배경 지도와 공유로 전달되는 내용의 설명을 고쳤습니다. 이전 시행일: 2026-12-05.

## English

Universal NVH for Android ("the app") is a free noise and vibration measurement and analysis app by the individual developer Jinyoung (Gabriel) Park.

1. **Nothing is sent to the developer** — the app has no account, no ads and no analytics or tracking; the developer receives no information about you.
2. **Data used for measuring (kept on the phone)**
   - Microphone: used as a measurement channel only while you measure (monitor or recording). Saved recordings go to the phone's shared folder (Documents/UniversalNVH); on a phone where that folder cannot be made, to the app folder (Android/data/com.gabrielpark.universalnvh/files); or to another folder you choose. Files in the shared folder can be seen in the phone's Files app and from a PC over USB, and read by other apps you have given file access.
   - Accelerometer: recorded as vibration channels while measuring.
   - Location (GPS): the app asks for the location permission when you switch the GPS speed channel on and start measuring. Once the permission is granted and the phone's location is on, precise location is used during every measurement, also with the GPS speed channel off. Saving a recording also saves a track file (GPX) with position, altitude, time, speed, heading and accuracy in the same folder, and the recording's start time uses satellite time. The speed itself is stored in the recording only with the GPS speed channel on. Positions from monitoring without recording are kept in memory only, for the map on the screen, until the app ends; they are not saved to a file. To keep location out, take the location permission away from this app in the phone's settings or switch the phone's location off.
   - A measurement you started goes on until you stop it, also with the screen off or another app in front. During that time the microphone, accelerometer and location stay in use and a "measuring" notification is shown (if you allowed notifications). Their use ends when you stop the measurement. The app does not use location outside a measurement you started and does not ask for "Allow all the time" location access.
3. **When something leaves the phone (only when you switch it on)**
   - Background map: with the map on, the numbers of the visible map and terrain tiles are sent over HTTPS to the tile server to load them (default OpenStreetMap; terrain from AWS open data; or a server you set). Tile numbers tell which place you are looking at, down to a few hundred metres or less when zoomed in; while the map follows your position, that is where you are. As with any internet connection, the server also sees your IP address. Recordings and track files are not sent. The map is off by default, and the app explains this when you switch it on.
   - Share: 📤 Share hands a picture of the current screen and a short text (with the name of the open file or device and of the tab) to the one app you pick. If a map is on the screen, it is in the picture.
   - Files you move to a PC, save to a cloud folder picked in the save or export dialog, or send to another app yourself. Track files (GPX) contain precise positions: check them before you pass files on.
4. **Keeping and deleting** — Saved files stay on the phone unless you move them elsewhere. The app has no function to delete saved recordings and tracks (a recording that has not been saved can be deleted in the app); delete them in the phone's Files app or from a PC.
   - Uninstalling the app deletes its settings and the files in the app folder (Android/data/com.gabrielpark.universalnvh).
   - Recordings, tracks and results in the shared folder (Documents/UniversalNVH) and files you saved elsewhere stay on the phone after the app is uninstalled. Delete them yourself if you no longer need them.
   - The app folder is not included in Android cloud backups. The shared folder may be copied by other backup or sync apps you use.
5. **Children** — the app is not directed at children.
6. **Contact** — anvpjy@gmail.com (also the developer contact on the app's Google Play page).
7. **Changes** — if this policy changes, this page and its effective date are updated. This revision (draft): the descriptions of location recording, storage folders, files that stay after uninstalling, and what the background map and Share pass on were corrected to match what the app does. Previous effective date: 2026-12-05.
