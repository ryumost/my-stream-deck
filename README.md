# My Stream Deck (iPad Web Dashboard)

Windows PC용 Flask 로컬 서버와 iPad 웹 UI를 연동한 커스텀 스트림덱입니다.

## 주요 기능
- **실시간 시스템 모니터링**: CPU, RAM, GPU(`nvidia-smi`) 사용률 및 네트워크 다운/업로드 속도(MB/s)·추이 그래프(최근 30초)
- **날씨 위젯**: Open-Meteo 무료 API를 이용해 10분마다 현재 기온, 날씨 상태, 습도 표시
- **오디오 제어**: 마이크/스피커 음소거 토글, 기본 출력 장치 실시간 동기화 및 전환 (`SoundVolumeView.exe` + `pycaw` `GetDefaultAudioEndpoint`)
- **미디어 컨트롤**: 이전 곡, 재생/일시정지, 다음 곡, 썸네일/제목 표시 (Windows SMTC / `winsdk`)
- **빠른 실행(3x3 그리드)**: 마이크 ON/OFF, 스피커 ON/OFF, 오디오 출력 변경, 메모장, 계산기, 스크린샷, 디스코드, 카카오톡, 유튜브
- **iPad 최적화 UI**: 홈 화면 추가 시 전체화면 지원, Lucide 벡터 아이콘 + 유튜브 공식 SVG 로고, 새로고침 버튼, 연결 끊김 1분 후 자동 검은 화면 절전 및 재연결 시 자동 복귀
- **시스템 트레이 아이콘**: 현재 PC의 로컬 접속 주소 표시 및 종료 메뉴 제공

## 사전 준비
1. Python 패키지 설치:
   ```bash
   pip install -r requirements.txt
   ```
2. `SoundVolumeView.exe`를 `app.py`(또는 빌드된 `MyDeck.exe`)와 같은 폴더에 배치합니다.
   - 오디오 출력 장치 전환 및 음소거 상태 동기화에 사용됩니다.

## 환경 변수 설정 (선택)
날씨 위치는 환경 변수로 변경할 수 있으며, 미설정 시 기본값(Seoul)을 사용합니다.

| 환경 변수 | 기본값 | 설명 |
| --- | --- | --- |
| `WEATHER_LAT` | `37.5665` | 위도 |
| `WEATHER_LON` | `126.9780` | 경도 |
| `WEATHER_LOCATION` | `Seoul` | 화면에 표시할 지역명 |

Windows PowerShell 예시:
```powershell
$env:WEATHER_LAT="37.5665"
$env:WEATHER_LON="126.9780"
$env:WEATHER_LOCATION="Seoul"
python app.py
```

## 실행 및 배포
1. 직접 실행: `python app.py` (또는 `start_deck.vbs`로 콘솔 창 없이 실행)
2. iPad Safari에서 트레이 아이콘에 표시된 `http://<PC_IP>:5000` 접속 후 **홈 화면에 추가**
3. `.exe` 단일 배포 빌드: `build_exe.bat` 실행 후 생성된 `MyDeck_배포용` 폴더 압축
