# FINNDL Robotics Facility · Media credits

[English showcase](README.md) · [한국어 쇼케이스](README.ko.md)

## Film and capture notes

FinndlStudio created the demo cues and synthesized calls. *From Sound* uses a generated motion curve. *Night Call* uses hand-placed keyframes.

Stills and recordings come from the Qt desktop application. We automated pointer gestures, stepped through some previews frame by frame, cropped selected views, and added titles and sound in the edit. The comparison graphic pairs two timelines at the same scale with their planned start times. The Pilot panel was opened in a disconnected UI test. No robot was connected for the recordings.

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
