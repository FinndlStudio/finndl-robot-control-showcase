[English](README.md) · [타이밍](#동선과-타이밍) · [리허설](#리허설) · [전체 영상](REHEARSAL.ko.md)

# FINNDL 로보틱스 퍼실리티

FINNDL 로보틱스 퍼실리티는 핀들 아트랩이 개발 중인 **로봇 배우를 위한 공연 제어 소프트웨어**입니다. 베니가 무대를 가로질러 인사를 건네고 마이크로덕이 답하는 장면을 한 큐씩 만들어 봅니다.

[![한국어 소개 영상 재생. 큐 편집부터 베니와 마이크로덕의 3D 리허설까지.](assets/ko/facility-wide-r04.jpg)](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@1af11cc2b696f0c3fc3389ced6228379a3adae76/assets/facility-wide-r04-ko.mp4)

**[▶ 한국어 소개 영상 · 1분 18초](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@1af11cc2b696f0c3fc3389ced6228379a3adae76/assets/facility-wide-r04-ko.mp4)**　[GitHub에서 MP4 열기](assets/facility-wide-r04-ko.mp4)

**52초에** 메인 창에서 GO를 누릅니다. 타임라인의 재생선이 대사 파형에 닿는 순간, 가상 무대 위 베니의 인사말이 들립니다.

## 동선과 타이밍

*“베니 등장을 5초만 늘려 볼까요? 고개는 같은 박자에 들고, 눈빛은 같은 자리에서 바꿔 주세요.”*

고개는 액션 시작 **2초 뒤**에 들고, 눈 조명은 동선을 따라 **2.50m 이동한 지점**에서 바뀌도록 지정합니다. 주행을 10초에서 15초로 늘리면 조명만 3.01초 뒤로 옮겨집니다.

[![같은 15초 눈금에서 초록색 고개 동작은 2초에 고정되고 주황색 눈 조명은 5.98초에서 8.99초로 이동합니다.](assets/ko/mark.png)](assets/ko/mark.png)

[10초 주행](assets/ko/fixed-axis-10.png)과 [15초 주행](assets/ko/fixed-axis-15.png)의 편집 원본을 열면 같은 4.15m 곡선에서 두 설정을 비교할 수 있습니다. 위 시각은 편집기의 계획값입니다. 실물 베니의 진행 거리는 기체에서 수신한 정보로 추정합니다.

## 두 로봇의 장면 만들기

베니가 한곳을 바라보며 무대를 가로지릅니다. 울음소리가 들리면 마이크로덕이 고개를 돌립니다. **액션 하나에 기체 한 대**를 지정하고, 두 액션의 시간을 겹쳐 한 장면을 만듭니다.

[![02번 액션을 선택한 편집 화면. 위에 액션 목록과 무대 도면, 아래에 다섯 트랙과 음향 설정이 보입니다.](assets/ko/cue-sheet.png)](assets/ko/cue-sheet.png)

### 베니의 등장
소품을 돌아갈 수 있게 곡선을 바깥으로 당깁니다. 이 예시에서는 양 끝을 그대로 두고 동선을 4.15m에서 4.41m로 늘립니다. 주행 시간은 8초로 유지한 채 가속과 감속을 다듬습니다.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/entrance-arc.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/path.jpg">
      <img width="100%" src="assets/path.webp" alt="곡선 조절점을 끌어도 베니의 출발점과 도착점은 그대로입니다.">
    </picture>
  </a>
</p>

**[▶ 동선 편집 · 18초](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/entrance-arc.mp4)**　[속도 곡선](assets/ko/acceleration-dialog.png)　[지점 응시](assets/ko/beni-gaze.png)

### 표정의 변화
베니가 고개를 16° 들면서 두 눈에 무지개색이 차례로 켜집니다. 2.5초 뒤에 고개가 멈추고 조명은 1.5초 더 이어집니다. 동선을 유지하면서 두 동작의 길이를 따로 바꿀 수 있습니다.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/beni-motion.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/lights.jpg">
      <img width="100%" src="assets/lights.webp" alt="3D 오디션에서 고개와 눈빛이 함께 바뀝니다. 누르면 편집 과정을 볼 수 있습니다.">
    </picture>
  </a>
</p>

**[▶ 고개와 조명 편집 · 17초](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/beni-motion.mp4)**　[눈 색상 설정](assets/ko/color-cycle.png)　[완성된 트랙](assets/motion-complete.png)

### 마이크로덕의 응답
고개를 돌리는 순간에 맞춰 기울기 클립을 옮깁니다. 울음이 들리는 **4.27초**에 재생 헤드를 놓고, 고개 좌우 클립의 끝을 끌어 거기에 맞춰 붙입니다. 보라색 음향 파형은 제자리에 남습니다.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/timeline.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/trim.jpg">
      <img width="100%" src="assets/trim.webp" alt="음향 파형 아래에서 고개 좌우 클립의 끝을 4.27초 재생 헤드에 맞춥니다.">
    </picture>
  </a>
</p>

**[▶ 타임라인 편집 · 18초](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/timeline.mp4)**　[편집 지점 확대](assets/ko/trim-pointer.png)　[음향 편집창](assets/ko/audio-editor.png)

### 8초 동안 울음소리 열세 번

음향 파형을 읽어 부리 동작의 초안을 만듭니다. 마음에 드는 지점은 남겨 두고 짧은 한 음만 손으로 다듬을 수 있습니다. 아래 초록색 선은 부리가 열리는 정도입니다.

[![보라색 파형의 열세 번 울음에 맞춰 초록색 부리 곡선이 오르내립니다. 누르면 부리 편집창 전체가 열립니다.](assets/ko/wave.png)](assets/ko/beak-auto.png)

**[▶ 파형으로 초안 만들기 · 16초](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/beak-auto.mp4)**　**[▶ 직접 편집한 버전 듣기 · 8초](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/night-call.mp4)**

## 리허설

**3D 오디션**을 열면 메인 GO 버튼이 오디션으로 바뀝니다. 같은 6초를 베니, 마이크로덕, 합동 무대 순서로 보세요. 항상 위에 띄운 오디션 창이 편집창을 가리면 제목 막대만 남기고 접으세요. 재생은 계속됩니다.

[![무대 보기에서 마주 보는 두 기체. 아래 실행 목록에 두 큐가 함께 표시됩니다.](assets/ko/duo48.png)](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/first-light.mp4)

**[▶ 첫 불빛 · 18초](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/first-light.mp4)**　[편집창 위에 띄우기](assets/ko/audition-studio.png)　[접기](assets/ko/audition-folded.png)　[다시 펼치기](assets/ko/audition-restored.png)

### 다음 GO는 언제 누를까요?

**공연 모드**에서 기체로 동작 명령을 보내지 않고 큐 연결을 미리 봅니다. 01번 시작 2초 뒤 02번이 합류해 6초 동안 두 타이머가 함께 흐릅니다. 02번이 끝나면 03번이 이어지고, 04번에서 다음 GO를 기다립니다.

[![공연 모드의 연결 미리보기. 01번과 02번이 동시 실행 중이며 다음 수동 GO는 04번입니다.](assets/ko/overlap.png)](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/call.mp4)

**[▶ 큐 연결 미리보기 · 14초](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/call.mp4)**　[큐시트와 수동 조종, OSC](REHEARSAL.ko.md#공연-진행)

---

**[짧은 시연 영상 9편과 리허설 노트 전체 보기 →](REHEARSAL.ko.md)**

FinndlStudio가 Python과 PySide6로 개발하고 있습니다. **베니는 실물 시험 중**이며 이동 거리, 정지 위치와 타이밍에 오차가 있습니다. **마이크로덕은 시뮬레이션 단계**입니다. 이 저장소는 소개 자료와 영상만 공개하며 소스 코드와 설치 파일은 비공개입니다.

베니는 [Open-Beni](CREDITS.md#beni), 마이크로덕은 Pollen Robotics의 메시를 사용합니다. 마이크로덕이 포함된 자료에는 [CC BY-NC-SA 4.0](CREDITS.md#microduck)이 적용됩니다. [출처와 변경 내역](CREDITS.md) · [English](README.md)
