# 소재 출처

다른 게임에서 추출한 모델·모션·음원은 쓰지 않았습니다.

| 소재 | 출처 | 이용 조건 | 가공 |
|---|---|---|---|
| 캐릭터 바탕 모델 6종 | VRoid Project 의 CC0 샘플 모델 (madjin/vrm-samples 저장소에서 받음) | CC0 | `tools/forge`로 체형, 의상, 색, 텍스처, 장식을 다시 제작 |
| 서월 모델 | 이 게임을 위해 만든 자체 모델 | 자체 제작 | `tools/forge/seowol_tex.py`와 `seowol.mjs`로 삼각형을 줄이고 VRM 1.0으로 변환 |
| 모션 | Quaternius, Universal Animation Library 1·2 Standard (clintcan/3d-fighter 저장소에서 받음) | CC0 | VRM 뼈대로 변환하고 67개 클립을 묶음으로 압축 |
| 글꼴 | Pretendard, Barlow Condensed | SIL OFL 1.1 | 없음 |
| 섬과 도시, 지하 기지, 지도 그림, 무기, 이펙트, 음악, 효과음, 시나리오 | 이 프로젝트에서 제작 | - | 모두 코드로 생성 |

라이브러리: three.js, React Three Fiber, drei, @react-three/rapier, @pixiv/three-vrm, Zustand (MIT), postprocessing (Zlib), Rapier (Apache-2.0).

원본 파일은 `assets-src/`에 있으며 배포 결과에는 들어가지 않습니다.
