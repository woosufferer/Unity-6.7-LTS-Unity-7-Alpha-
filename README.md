# Unity 6.7 LTS & Unity 7 (Alpha) 핵심 변경점 · 공식 로드맵 정리

> **참고 자료**
> - 🎥 [대격변의 유니티7이 온다 — 오늘코딩 Todaycoding](https://www.youtube.com/watch?v=YywX3ubXG-c) (`2026.12.03` · 7분 32초)
> - 🗺️ [Unity 공식 제품 로드맵 — Unite 도쿄 2026](https://unity.com/kr/roadmap) (`Unity 6.7 LTS` & `Unity 7`)

---

## 📌 한눈에 보기 (기존 Unity vs Unity 7)

| 영역 | 기존 Unity | Unity 6.7 LTS → Unity 7 |
|---|---|---|
| **렌더 파이프라인** | Built-in / URP / HDRP 공존 | **Built-in 제거 · HDRP Deprecated → URP 단일화** + UGK · Neural Rendering |
| **C# / 런타임** | C# 9 · Mono · Domain Reload | **C# 14 · .NET 10 (CoreCLR)** · `AssemblyLoadContext` 부분 리로드 고속화 |
| **ECS 아키텍처** | `EntityManager` 기반 복잡한 접근 | **ECS for All**: GameObject/Prefab에 ECS 데이터 직접 직렬화 · `Get/SetComponentData` |
| **2D 렌더링·물리** | GameObject + `SpriteRenderer` 중심 | **`RenderSprite` 직접 렌더** → Tilemap/SpriteShape 확장 + 멀티스레드 `Physics Core 2D` |
| **AI · 파이프라인** | 에디터 중심 수동 작업 | **Unity CLI & AI Agents** · Unity Pipeline(웹/API 접근) · **Sentis 온디바이스 NPU 추론** |

---

## Part 1. Unity 7 알파 핵심 체감 변화 (영상 요약)

### 1. 렌더 파이프라인 단일화 (`00:00`)
- **Built-in** 완전 제거, **HDRP** Deprecated → **URP 단일 파이프라인**으로 통합

### 2. C# 9 → C# 14 업그레이드 (`00:28`)
- **`field` 키워드**: 별도 `private` 필드 선언 없이 `set` 내부에서 `field`로 바로 유효성 검사 처리
  ```csharp
  public int Hp
  {
      get => field;
      set => field = Mathf.Clamp(value, 0, 100);
  }
  ```
- **확장 프로퍼티 (`extension`)**: 원본 클래스를 수정하지 않고 외부에서 프로퍼티 추가 (예: `PlayerState`에 `IsKnockedOut` 추가)
- **Null 조건부 대입 (`?. =`)**: 대상이 `null`이면 대입 자체를 스킵해 한 줄로 축약
  ```csharp
  slot?.SavedHp = GetCurrentHp();
  ```
- **AI 코딩 팁**: 프로젝트의 AI 규칙 파일(`.md` / Rules)에 *"C# 14 문법 사용 가능"*을 명시해 두면 AI가 최신 문법을 자동 활용

### 3. Mono → CoreCLR (.NET 10) & 코드 리로드 고속화 (`02:32`)
- **`.NET 10` 표준 API 즉시 사용**: `PriorityQueue` 등 최신 컬렉션을 직접 구현하거나 외부 라이브러리 없이 바로 사용
- **최신 JIT & GC**: 실행 속도 및 메모리 관리 구조 전면 개편
- **부분 리로드 (`AssemblyLoadContext`)**: 코드를 독립 공간에 분리 로드해 스크립트 수정 시 변경된 코드만 빠르게 리로드

### 4. ECS 데이터 통합 & 사용성 혁신 (`04:02`)
- **성능**: 5,000개 오브젝트 기준 기존 ~23 FPS → ECS 적용 시 **50+ FPS**
- **일반 컴포넌트와 동일한 UX**: ECS 데이터 컴포넌트(예: `Health Data`)를 인스펙터 편집·커스텀 에디터·다중 선택 편집 지원 (SubScene·Baking 스크립트 불필요)
- **MonoBehaviour 하이브리드 연동**: `EntityManager` 대신 **`GetComponentData` / `SetComponentData`**로 바로 읽기·쓰기 가능

### 5. 2D 스프라이트 직접 렌더링 (`05:18`)
- **Unity 6.5**: `RenderSprite` / `RenderSpriteInstanced`로 GameObject 없이 수백 개 스프라이트 직접 렌더링
- **Unity 7**: **Tilemap**과 **SpriteShape**까지 GameObject 없는 고성능 렌더링으로 확장

### 6. 기타 실무 편의 기능 (`06:06`)
- **Inspector Transform**: 로컬(Local) / 월드(World) 좌표계 즉시 전환
- **Build Analysis**: 특정 에셋(예: 텍스처)이 빌드에 포함된 원인(참조 머티리얼 등) 역추적
- **2D 물리 반발(Bounce) 정확도 개선**: 접촉 연산 완료 후 반발을 계산하도록 순서 개선
- **Device Simulator**: CPU / GPU 사용률을 개별 설정해 자동 그래픽 품질 조절 테스트 가능

---

## Part 2. Unity 공식 제품 로드맵 (Unite 도쿄 2026)

### 1. 엔진 기반 (Engine Foundations)
- **CoreCLR** `6.7 LTS` `Unity 7`: `6.7 LTS` 실험적 Desktop CoreCLR / iOS IL2CPP → `Unity 7`에서 `AssemblyLoadContext`, `.NET 10 / C# 14`, MSBuild/`csproj` 컴파일 정식 도입
- **ECS for All** `Unity 7`: 엔진 코어에 Entities 통합("Performance by default"), GameObject/Prefab에 ECS 데이터 컴포넌트 직접 부착
- **Project Auditor** `6.7 LTS` `Unity 7`: `6.7 → 7.0` 업그레이드, URP 마이그레이션, CoreCLR 전환 자동 점검 워크플로우
- **Unified Netcode** `6.7 LTS` `Unity 7`: Netcode for GameObjects + Netcode for Entities를 단일 `Unity Netcode Package`로 통합 (클라이언트 예측·대규모 스케일·델타 압축)
- **CloudBehaviours** `6.7 LTS` `Unity 7`: 상태 동기화·RPC·동기화 변수·브로드캐스팅을 지원하는 Unity 네이티브 클라우드 로직
- **Web Requests Profiler** `6.7 LTS` `Unity 7`: 네트워크 요청 타이밍·지연·에러·실시간 대역폭 프로파일링
- **Unity Core Standards** `6.7 LTS`: Package Manager 프로젝트 단위 공급망 보안 기준 적용

### 2. 그래픽스 & 렌더링 — URP 단일화 여정 (Graphics & Rendering)
- **조명·반사·AO 고도화** `6.7 LTS`:
  - **Surface Cache GI**: 하드웨어 전반에서 성능과 품질 균형을 맞춘 동적 간접광(Diffuse GI)
  - **Screen Space Reflections (SSR)**: 모바일 포함 최소 설정 실시간 반사
  - **GTAO (Ground Truth Ambient Occlusion)**: Volume 시스템 통합 물리 기반 접지 음영
  - **Light Falloff Mode**: Built-in 마이그레이션용 Quadratic 감쇠 모드 지원
- **물리 기반 렌더링 & 차세대 그래픽스** `Unity 7`:
  - 물리 광원 단위(Physical Light Units), Auto Exposure, Physically Based Sky, **Volumetric Fog**
  - **Unity Graphics Kernel (UGK)**: 최신 GPU 기능·안정성·검증 레이어를 갖춘 차세대 그래픽스 백엔드
  - **Neural Rendering**: URP 내 신경망 추론, DX12 Cooperative Vectors, **Neural Texture Compression (NTC)**
  - **Shader Compilation**: DXC, HLSL 2021, 고속 셰이더 빌드 프로필, DX12 Advanced Shader Delivery (ASD)
- **업스케일링 & 셰이더 그래프** `6.7 LTS` `Unity 7`:
  - **Modern Upscaling**: STP(기본), **DLSS 4.5**, **FSR 2/3/4**, MetalFX, 콘솔 업스케일러, Qualcomm ANF
  - **Shader Graph Stencil 지원** `6.7 LTS`: 커스텀 셰이더/레이어 없이 머티리얼별 Stencil(그림자 맵 포함) 설정

### 3. 저작 도구 (Authoring)
- **Graph Toolkit** `6.7 LTS`: 상태 머신·라이브 디버깅·커스터마이징 가능한 그래프 툴
- **Scriptable Audio Pipeline** `6.7 LTS`: Burst/Jobs 기반 스레드 정지 없는 오디오 파이프라인 (Generator / Effects / Root Output)
- **Navigation & Pathfinding** `6.7 LTS`: Job-safe 저수준 `NavWorld` API, Terrain Trees 지원, 병렬 NPC 길찾기
- **Input System** `6.7 LTS` `Unity 7`: 중복 바인딩 우선순위 처리, 센서(위치·나침반·방향·펜/터치) 및 레거시 Input Manager 호환 완성
- **New Unity Animation Foundation** `Unity 7`: Burst C# 기반 저수준 애니메이션 API (ECS 호환, 대규모 시뮬레이션 **2배+ 성능**) 및 교체 가능한 Animator 백엔드

### 4. CLI · 파이프라인 · AI 에이전트 (CLI & Pipeline)
- **Method Reload** `6.7 LTS`: 게임 실행 중 C# 코드를 수정해 리빌드 없이 **IL2CPP 기기에 즉시 반영** (`[MethodReload]`)
- **Content Directories** `6.7 LTS` `Unity 7`: Asset Bundle 후속 시스템 (빠른 빌드, 의존성 트리, 빌드 분석, 원격 배포 확장)
- **Unity CLI & Agents** `6.7 LTS` `Unity 7`: 터미널/CI/AI 코딩 에이전트용 CLI 확장·가드레일·전문가 스킬 및 플러그인
- **Unity Pipeline** `Unity 7`: 에디터 없이 웹 대시보드·CLI/API·웹 프리뷰로 프로젝트 접근 및 협업
- **Automation / Merge Requests / Accelerator V2** `6.7 LTS` `Unity 7`: Nintendo Switch 1/2 클라우드 빌드, UVCS 기반 코드 리뷰·머지 봇, 고속 재임포트 캐시

### 5. 2D & UI 시스템 (2D & UI Systems)
- **2D** `6.7 LTS` `Unity 7`: 커스텀 2D 라이트/그림자, `RenderSprite` API, 멀티스레드 **Physics Core 2D**, 2D 전용 프로파일러, Unity 7에서 Tilemap/SpriteShape 직접 렌더 및 2D 물리 보조 모션 확장
- **UI Toolkit** `6.7 LTS` `Unity 7`: 씬 뷰 저작·키프레임 애니메이션·USS 효과·UI 프로파일러, 기본 **Advanced Text Generator** 및 내장 로컬라이제이션, 실험 기능으로 **Grid 레이아웃 · Shader Graph UI 필터 · VR/월드스페이스 곡면 UI(Curved UI) · Figma 커넥터**

### 6. 플랫폼 & 온디바이스 AI (Platforms & On-Device AI)
- **PC / 콘솔 / 모바일**: Steam 빌드 프로필(Win/Mac/Linux), 통합 Xbox 프로필, 내장 `External Dependency Manager` (`2022.3+` 호환), Android `ApplicationStartInfo` 진단, 2027년 **Googlebook 공식 지원** `Unity 7`
- **XR / 공간 컴퓨팅** `6.7 LTS` `Unity 7`: **Meta VR Glasses** 지원, 7.1.4 공간 오디오, 2D 앱 공간화(스테레오 뎁스), Android XR 멀티앱 Spatial Containers, 마이크로제스처
- **Unity Sentis (On-Device AI)** `Unity 7`: ONNX 모델을 통합 `MLAsset`(`.sentis`) 인터페이스로 변환해 **WindowsML / Android LiteRT NPU 직접 실행**

---

## 💡 프로젝트 적용 시 체크포인트

1. **URP 전환 준비**: Built-in 제거 및 HDRP Deprecated가 확정되었으므로 신규·장기 프로젝트는 URP 기준으로 설계
2. **CoreCLR & C# 14 대비**: Unity 6.7 LTS의 **Project Auditor**를 활용해 URP·CoreCLR·Unity 7 전환 이슈를 사전 점검
3. **AI 워크플로우 활용**: 프로젝트 규칙 파일에 엔진 버전과 C# 버전을 명시하고, Unity CLI / MCP / 에이전트 도구와 연계해 반복 작업 자동화
