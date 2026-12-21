# FINNDL Robotics Facility · Media credits

[English showcase](README.md) · [한국어 쇼케이스](README.ko.md)

## From the editor to the stage · 큐 편집부터 무대 리허설까지

16:9 · 1920 × 1080 · 30 fps

| English | 한국어 |
| --- | --- |
| [![Play the English film. Follow Beni and MicroDuck from the cue editor to a 3D rehearsal.](assets/en/facility-wide-r04.jpg)](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@1af11cc2b696f0c3fc3389ced6228379a3adae76/assets/facility-wide-r04-en.mp4) | [![한국어 소개 영상 재생. 큐 편집부터 베니와 마이크로덕의 3D 리허설까지.](assets/ko/facility-wide-r04.jpg)](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@1af11cc2b696f0c3fc3389ced6228379a3adae76/assets/facility-wide-r04-ko.mp4) |
| **[▶ Watch in English · 1:18](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@1af11cc2b696f0c3fc3389ced6228379a3adae76/assets/facility-wide-r04-en.mp4)**　[MP4 on GitHub](assets/facility-wide-r04-en.mp4) | **[▶ 한국어 소개 영상 · 1분 18초](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@1af11cc2b696f0c3fc3389ced6228379a3adae76/assets/facility-wide-r04-ko.mp4)**　[GitHub에서 MP4 열기](assets/facility-wide-r04-ko.mp4) |

We recorded the Qt app in English and Korean. Both editions use the same English greeting for Beni. We rendered Beni and MicroDuck in 3D and composited them over studio and stage backgrounds generated with Higgsfield. The rehearsal ran in simulation with no robots connected.

Qt 앱의 영어 화면과 한국어 화면을 각각 촬영했습니다. 베니의 인사말은 두 편 모두 영어입니다. 베니와 마이크로덕은 3D로 렌더링해 Higgsfield로 생성한 스튜디오와 무대 배경에 합성했습니다. 실물 기체를 연결하지 않고 소프트웨어로 리허설했습니다.

FINNDL ARTLAB composed the score and synthesized the sound effects. Beni’s greeting uses the F1 voice from [Supertonic 3](https://huggingface.co/supertone-oss-archive/supertonic-3). We generated the two phrases separately, then adjusted the pause and pitch and layered electronic tones. The jump height and landing are animated for this film.

핀들 아트랩이 음악을 작곡하고 효과음을 합성했습니다. 베니의 인사말은 Supertonic 3의 F1 음성으로 두 구절을 나눠 생성한 뒤 간격과 음높이를 조정하고 전자음을 더했습니다. 점프 높이와 착지 자세는 영상에 맞춰 연출했습니다.

The first action pair starts at 52 seconds and the second at 62 seconds. The playhead and cue selection were checked against the app recordings. The floor check tracks each planted foot and each stopped wheel against the stage texture. These checks cover the animation. Physical motion accuracy requires separate tests.

52초와 62초에 시작하는 두 쌍의 큐에 대해 재생선 위치와 실행 중인 항목을 앱 녹화와 대조했습니다. 마이크로덕의 발과 정지한 베니의 바퀴는 무대 바닥 무늬에 맞춰 추적했습니다. 이 검사는 합성 영상의 정렬을 확인하는 데 사용했으며 실물 주행 정밀도를 측정하지는 않았습니다.

## Film and capture notes

FinndlStudio created the demo cues and synthesized calls. *From Sound* uses a generated motion curve. *Night Call* uses hand-placed keyframes.

We automated pointer gestures and stepped through some previews frame by frame. In the edit we cropped selected views and added titles and sound. The comparison graphic pairs two timelines at the same scale with their planned start times. We opened the Pilot panel in an offline test.

편집 예제와 울음소리는 FinndlStudio가 제작했습니다. ‘부리 초안’은 소리에서 만든 곡선을, ‘밤의 부름’은 직접 찍은 키프레임을 사용합니다. Qt 화면에서 일부 조작을 자동화하고 일부 미리보기는 프레임 단위로 촬영했습니다. 편집 과정에서 화면 확대, 자막과 음향을 적용했습니다. 실물 기체를 연결한 장면은 없습니다.

[Film index](REHEARSAL.md) · [시연 영상 목록](REHEARSAL.ko.md)

## MicroDuck

**3D models © [Pollen Robotics](https://github.com/pollen-robotics/microduck_rl)** · [Original STL files](https://github.com/pollen-robotics/microduck_rl/tree/5cb94acc14fdaeca0e0e2b20e076b18761db0aaf/src/mjlab_microduck/robot/microduck/assets) · [Model license notice](https://github.com/pollen-robotics/microduck_rl/blob/5cb94acc14fdaeca0e0e2b20e076b18761db0aaf/LICENSE-MODELS.md)

FinndlStudio converted and simplified 39 original Pollen STL meshes for interactive rendering. The app places the parts in 67 locations using the manufacturer’s [joint assembly](https://github.com/pollen-robotics/microduck_rl/blob/5cb94acc14fdaeca0e0e2b20e076b18761db0aaf/src/mjlab_microduck/robot/microduck/robot_walk.xml). The head, beak and wings retain their original geometry apart from mesh simplification. We added materials, lighting and animation. The display stops the rigid lower jaw at contact when the controller requests a tighter grip.

The MicroDuck model adaptations and all media on this page that show them, including the cover, stills, animated previews and videos, are licensed under [Creative Commons Attribution–NonCommercial–ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/). Please credit Pollen Robotics for the originals and FinndlStudio for the adaptations, link the license, indicate changes and share adaptations under the same terms for noncommercial use.

마이크로덕 원본 모델의 저작권은 Pollen Robotics에 있습니다. FinndlStudio가 원본 STL 39개를 실시간 표시용으로 경량화하고 제조사 조립 명세에 따라 67곳에 배치했습니다. 재질과 조명, 애니메이션을 적용했으며, 물체를 잡기 위해 부리를 더 조이는 구간은 화면에서만 두 면이 닿는 위치까지 표시합니다. 이 모델이 담긴 표지, 화면 캡처, 움직이는 미리보기와 영상에는 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ko)이 적용됩니다.

## Beni

The Beni models are based on [Mondo Robotics Open-Beni](https://github.com/Mondo-Robotics/Open-Beni/tree/4545b86a131d05519050df11a424368ef9f06b4f/assets/beni_base). FinndlStudio adapted the geometry, textures, joints, eye lighting and camera details for rehearsal.

MIT License

Copyright (c) 2026 Open Beni

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
