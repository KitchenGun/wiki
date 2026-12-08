---
title: CV
description: 강건의 이력서.
eyebrow: CV
heading: 강건 (Keon Kang) / Unreal Client Programmer
summary: Unreal Engine client programmer focused on gameplay systems, UI, AI, localization, release operations, and AI-assisted tooling.
imageAlt: 강건 프로필 사진
draft: false
visibility: public
tags: []
aliases: []
related: []
status: "evergreen"
source_type: "compiled"
source_url: ""
captured_at: "2026-07-02"
owner: "kang"
decision_summary: "강건의 이력서."
next_actions: []
---

**강건 == 게임 개발과 AI 자동화를 깊이 파고들어, 아이디어를 실제 결과물로 완성하는 개발자**

Public contact and project links are managed through the GitHub profile: [KitchenGun](https://github.com/KitchenGun).

## 수상경력

- 참여작 [골목길: 귀흔] 선정: 2025 스토브인디 어워즈 TOP 10 / 스마일게이트 / 2026.02.11
- 참여작 [금지된 예술] 선정: 2024 하반기 이달의 우수게임 / 문화체육관광부 / 2024.11.01
- 강철포폴 공모전 / SGA 게임 아카데미 / 2021.09.30
- 2020년 제3회 WSU SOL Dream-up+ 창업아이디어 경진대회 / 우송대학교 / 2021.01.12
- 2020년 제2회 WSU SOL Dream-up+ 창업아이디어 경진대회 / 우송대학교 / 2020.10.31
- Learning Concert 경진대회 / 우송대학교 / 2016.12.12
- 2016 2학기 학술제 / 우송대학교 / 2016.11.30
- 대전스마트 콘텐츠 공모전 / 대전정보문화산업진흥원 / 2016.10.27

## 경력사항

### AIXLAB

**개발팀 / 사원 / 클라이언트 프로그래머 (Unreal), 정규직** / 2023.04 ~ 2026.05 (약 3년 1개월, 권고사직)

담당:

- **골목길: 귀흔** (PC/STOVE, 출시 2025.10.29, Smilegate 배급, 참여 2024.04.09~2026.05.01): 챌린지 모드, 핵심 퍼즐 로직, Behavior Tree·Blackboard·AI Perception·EQS 기반 AI, Common UI 기반 UI·포커스 관리, 인벤토리, Custom GameUserSettings, DLSS/FSR, 사운드 옵션, 로컬라이제이션, MetaSound, Sequencer, 콘텐츠 기획·개발
- **Forbidden Art** (PC VR/Steam/STOVE, Steam 출시 2024.03.25, 참여 2023.04.15~2024.05.02): 핵심 퍼즐 로직, 입력, 인벤토리, Steam 도전과제, Depot 관리, 빌드 업데이트·업로드, AI, 로컬라이제이션, 사운드 옵션

두 프로젝트의 초기 개발부터 출시와 운영까지 참여했습니다. GitHub Copilot 사내 도입을 추진하고, Claude Code를 활용한 코드 컨벤션 검토와 로직 최적화, 자연어로 Unreal Editor 작업을 수행하는 Unreal MCP 구현도 진행했습니다.

### 리본 게임즈 (Ribbon Games)

**언리얼 개발팀 / 사원 / 클라이언트 프로그래머, 정규직** / 2022.10 ~ 2022.12 (3개월)

담당:

- 타르코프 스타일 인벤토리 시스템 개발
- Unreal Data Asset과 DataTable 기반 아이템 데이터 테이블 제작
- 인벤토리 Widget, UI, 주요 기능 구현 및 아이템 데이터 분리 구조 설계
- 소규모 개발팀과 협업해 시스템 완성

## 기술 스택

- **프로그래밍 언어**: C++, C#, Python, Verse
- **엔진 / 그래픽스**: Unreal, Unity, DirectX
- **버전 관리 / AI 도구**: Perforce(P4V), GitHub, SVN, Codex, Claude Code, HermesAgent

## 개인 프로젝트

- **FrontLine** (개발 중): Unreal Engine 기반 개인 게임입니다. AI 에이전트와 함께 드론 재머, 샷건의 탄약·재장전·무기 교체, 열상·세대별 야시경, M72 LAW·판저파우스트 3를 기존 전투 흐름에 연결했습니다. 저는 동작 방식과 제작 방향을 정하고 실제 플레이를 보며 수정을 요청했습니다. [전투 시스템](../wiki/frontline-jammer-shotgun/) · [열상·야시경](../wiki/frontline-thermal-night-vision/) · [대전차 무기](../wiki/frontline-law-pzf3/)
- **[LAST MAG](https://kitchengun.github.io/wiki/games/last-mag/)**: Unity WebGL 아레나 슈터 프로토타입입니다. 3개 클래스의 고정 무장과 스킬, 점수·콤보, 적 스폰, 온라인 리더보드를 구성했습니다. 브라우저의 raw 입력 요청과 비정상 마우스 입력 필터링을 적용해 컴파일·WebGL 빌드·배포를 확인했으며, 4kHz 마우스 장시간 검증은 남아 있습니다. [입력 문제 대응 기록](../wiki/last-mag-webgl-4khz-mouse-look/)
- **DualFire** (비공개): Unreal Engine 5.8과 Paper2D 기반 2D 스크롤 슈팅 게임입니다. Enhanced Input 기반 이동·카메라·충돌 구조에 더해, GameInstance와 Subsystem을 통해 DataTable 기반 로드아웃을 적용하도록 정리했습니다. 공식 MCP Toolset을 개발 흐름에 적용하고 Widget Blueprint 자산·C++ 바인딩·컴파일 결과를 대조했습니다. [UI 검증 기록](../wiki/unreal-mcp-umg-mvvm-widget-ui/)
- **[UnrealMCP](https://github.com/KitchenGun/UnrealMCP)**: 자연어 요청을 Unreal Editor의 에셋·Blueprint·DataTable 작업으로 연결하는 개인 R&D입니다. MCP와 Discord bot을 연동한 원격 에디터 작업을 실험하고, 이후 엔진 공식 MCP와 필요한 Toolset을 활용하는 흐름으로 확장했습니다. [개발 기록](../wiki/unreal-mcp/)
- **[personal-hermes-agent](https://github.com/KitchenGun/personal-hermes-agent)**: 개인 에이전트의 Job Registry와 VM 운영 도구를 관리합니다. 공개 채용 공고 정규화·매칭, 개발 동향 수집·평가·Discord 보고를 구성하고, 인증·허용 목록·비밀정보 검사와 smoke test를 적용했습니다. 지원 여부와 개발 환경 적용은 사람이 최종 판단하도록 나눴습니다. [운영 사례](../wiki/personal-hermes-agent/)
- **kis-trading-lab** (비공개): KIS Open API 기반 주식 데이터 수집·연구·모의투자 도구입니다. SQLite 데이터 파이프라인, feature·backtest·paper simulation·report를 구성하고, 운영 환경 차단과 수동 승인 경계를 적용했습니다.

## 학력사항

| 기간 | 학교 | 전공 | 학위 |
|---|---|---|---|
| 2016.02 졸업 | 대광고등학교 (서울) | - | 졸업 |
| 2016.02 ~ 2023.02 | 우송대학교 (대전) | 게임&멀티미디어공학전공 | 졸업 (공학사) |
| 학점 | 3.96/4.5 |||
| 병역 | 병장 만기 전역 |||
