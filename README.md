# DarkRuins Bridge Cinematic

`LS_WeaponShot02_Bridge` 시퀀스를 중심으로 정리한 Unreal Engine 5.8 프로젝트입니다. 원래 Bridge 프로젝트는 보존하고, 별도 사본에서 시퀀스 주변의 환경과 캐릭터·차징·발사 효과에 필요한 의존성을 모았습니다. 기존 `/Game/...` 패키지 경로를 유지하므로 원본 프로젝트를 함께 복사할 필요가 없습니다.

## 프로젝트 열기

1. Unreal Engine **5.8**, Git, Git LFS를 준비합니다. 엔진 자체는 저장소에 포함하지 않습니다.
2. 아래 명령으로 프로젝트와 실제 바이너리를 받습니다. 공개 저장소이므로 별도 초대는 필요하지 않습니다. GitHub ZIP만 내려받으면 LFS 포인터만 들어 있을 수 있습니다.

   ```powershell
   git lfs install
   git clone https://github.com/MINJUNG-29703/darkruins-bridge-cinematic.git
   cd darkruins-bridge-cinematic
   git lfs pull
   git lfs fsck
   ```

3. LFS 검사 성공 후 `DarkRuins_Bridge_Cinematic.uproject`를 UE 5.8로 엽니다. 최초 셰이더·캐시 생성에는 시간이 필요합니다.
4. 맵 **`/Game/Main`**을 엽니다. 기본 시작 맵도 Main입니다.
5. 콘텐츠 브라우저의 **`/Game/mY/Sequence/LS_WeaponShot02_Bridge`**를 열고 Sequencer의 **카메라 컷 잠금**을 켜서 재생합니다.

프로젝트에 선언된 플러그인은 Water, WaterExtras, AlembicImporter, CableComponent, PythonScriptPlugin, EditorScriptingUtilities, SequencerScripting, MovieRenderPipeline입니다. 의존성 검사에서 사용한 엔진 측 경로는 Engine, Script, Niagara, ACLPlugin, InterchangeAssets입니다. 해당 구성요소를 포함한 UE 5.8 설치가 필요합니다.

## 폴더 구조

```text
DarkRuins_Bridge_Cinematic.uproject
Config/                 프로젝트 설정
Content/
  Main.umap             시퀀스용 맵
  mY/Sequence/          주 시퀀스 LS_WeaponShot02_Bridge
  mY/Sound/Bridge/      시퀀스용 사운드 웨이브 17개
  mY/Resource/          맵에서 쓰는 메시·머티리얼·텍스처
  __ExternalActors__/   World Partition 액터 패키지
  __ExternalObjects__/  World Partition 외부 오브젝트
  mY/, Paragon*/, MS/, CustomAssets/, ...  필요한 원래 경로의 자산
Docs/                   파일 manifest, 의존성, 검증 기록
```

`__ExternalActors__`와 `__ExternalObjects__`는 필수 맵 데이터입니다. 직접 삭제하거나 자산 폴더를 탐색기에서 옮기지 마세요. 경로 변경이 필요하면 Unreal 에디터에서 참조를 유지하며 처리해야 합니다.

`Saved`, `Intermediate`, `DerivedDataCache`, 렌더 결과, 로그는 Git에서 제외합니다. 에디터가 이 폴더를 다시 만들어도 프로젝트 자산이 늘어난 것은 아닙니다.

## 사운드

2026-12-29 주 시퀀스에 오디오 트랙 5개와 사운드 17개를 추가했습니다.

| 트랙 | 내용 |
|---|---|
| `SFX_Ambience` | 협곡 바람, 횃불 |
| `SFX_Movement` | 카메라 통과, 괴물·주인공의 팔 동작 |
| `SFX_Monster` | 괴물의 움직임, 포효, 비명 |
| `SFX_Impact` | 포효 충격파, 피격, 소멸 |
| `SFX_Weapon` | 무기 생성, 장착, 충전, 발사 |

원음은 Unreal Engine Starter Content와 템플릿, Epic Games의 Paragon Rampage 음성, Unreal 샘플의 폴리 소리이며, 자르고 피치·필터·잔향을 가공해 만들었습니다.

## 포함 범위와 용량

2026-12-29 `7eb5e16` 기준 LFS 파일은 1,791개, 약 7.05GiB입니다. 아래 수치와 Docs의 목록은 **2026-10-24 초기 배포 기준**이며 이후 변경은 반영하지 않습니다.

초기 배포 payload는 **1,804개 파일 / 7,567,000,541 bytes**입니다. 이 중 Unreal 자산 1,799개의 고유 LFS 내용은 **7,566,937,322 bytes**입니다. README·Docs·Git 메타데이터와 로컬에서 재생성되는 캐시는 별도입니다.

별도 작업 사본에서 시퀀스 밖 환경 액터와 불필요한 생성 HLOD를 정리한 뒤, 최종 맵·시퀀스의 의존성을 다시 계산했습니다. 당시 Main에는 액터 912개가 있었고, 2026-11-26 화면에 보이지 않는 먼 액터를 정리해 현재는 538개입니다. 자유 탐험용 전체 환경이나 다른 카메라 구도를 모두 보존하는 배포본은 아닙니다. 원본 Bridge 프로젝트의 자산은 수정하지 않았습니다.

파일별 경로·크기·SHA-256은 [PAYLOAD_MANIFEST.csv](Docs/PAYLOAD_MANIFEST.csv), 패키지 의존성은 [DEPENDENCIES.json](Docs/DEPENDENCIES.json)에 있습니다.

## 검증 범위

2026-12-29 UE 5.8 Movie Render Queue로 현재 시퀀스 전체 228프레임(30fps, 7.6초)과 소리를 렌더해, 소리가 의도한 믹스와 맞는지 확인했습니다. 아래는 2026-10-24 초기 배포본의 검증 기록입니다.

최종 사본을 새 UE 프로세스의 NullRHI 환경에서 열어 액터 912개 자동 로드, 누락 패키지 0개, 제거한 패키지 참조 0개를 확인했습니다. 223개 프레임의 카메라 값과 시퀀스 키, Actor2 부모 관계, SHOOT2의 차징·발사 바인딩 및 Niagara 참조도 대조했습니다.

이는 **엔진 데이터·참조 검사 통과**입니다. 초기 배포 당시에는 GPU 화면·실시간 효과 외관·전체 영상 렌더를 검증하지 않았습니다. NullRHI 평가 중 SHOOT2 관련 외부 액터 한 개가 메모리에서 dirty 상태가 되었지만 저장 호출 없이 종료했으며 배포 파일은 유지했습니다. 상세 근거와 Git 재현 검증은 [VALIDATION.json](Docs/VALIDATION.json), [PROJECT_NOTES.md](Docs/PROJECT_NOTES.md)에 기록합니다.

## 저장소 운영

이 [GitHub 저장소](https://github.com/MINJUNG-29703/darkruins-bridge-cinematic)는 과제 제출용으로 공개되어 있습니다. 누구나 내려받을 수 있고, 수정해서 올리는 권한은 소유자와 초대된 협업자에게만 있습니다.

Megascans·Paragon 등 외부 자산의 권리는 각 권리자에게 있으며 원래 이용 조건을 따릅니다. 이 저장소는 외부 자산에 새 라이선스를 부여하지 않습니다. 과제 확인 외의 용도로 쓰거나 자산만 따로 재배포하지 마세요.

LFS 파일은 수정하거나 폴더를 옮겨 다시 저장할 때마다 전체 용량이 새로 추가될 수 있습니다. 추가 업로드 전에는 계정의 LFS 저장·전송 한도를 확인하세요.
