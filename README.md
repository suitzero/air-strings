# Air Strings — 허공 현악기

양손으로 허공에 줄을 당겨 고정하고, 검지로 쓸어 튕기는 웹 악기.
인스타그램 릴 [@yurii17k — "playing strings in mid air"](https://www.instagram.com/reel/DhhuCjoB6ds/)를 보고 만들었다.

**바로 해보기:** https://suitzero.github.io/air-strings/

## 노는 법

1. **시작**을 누르고 카메라를 허용한다. (폰 전면 카메라, 거울 모드)
2. **양손** 엄지+검지를 붙인 채로 쭉 당긴다 → 줄이 늘어난다.
3. 손을 떼면 줄이 그 자리에 고정된다. (최대 8개)
4. **검지로 줄을 쓸면** 튕겨져 소리가 난다. 빨리 쓸수록 크게.
5. 줄이 **길수록 낮은 소리, 짧을수록 높은 소리** (A 마이너 펜타토닉으로 양자화).
6. **녹화** 버튼으로 연주를 영상으로 저장할 수 있다. **데모 줄**은 미리 그은 줄 4개, **지우기**는 전부 삭제.

카메라가 없으면 마우스/터치로도 된다: 드래그해서 줄을 만들고, 줄 위를 쓸면 소리가 난다.

## 어떻게 만들었나

- 단일 `index.html`, 빌드 없음, 백엔드 없음.
- 손 추적: [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) HandLandmarker (양손, 21점×2), 브라우저 안에서 실행. 영상은 어디에도 전송되지 않는다.
- 핀치 감지: 엄지–검지 거리를 손 크기로 정규화, 히스테리시스로 떨림 방지.
- 소리: WebAudio Karplus–Strong 현 합성 (녹음 샘플 없음) + 짧은 에코.
- 줄 진동, 스파크, 음이름 표시, 터미널 HUD(hands/points/fps)는 Canvas 2D.
- 녹화: `canvas.captureStream` + WebAudio 스트림을 MediaRecorder로 합쳐 다운로드.

## 로컬 실행

카메라는 보안 컨텍스트가 필요하므로 `file://` 대신 로컬 서버로 연다.

```sh
python3 -m http.server 8000
# http://localhost:8000
```
