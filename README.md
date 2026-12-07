# FirstGame
 
언리얼 엔진 5.6을 처음 배우면서 만든 블루프린트 실습 프로젝트입니다.
기초 실습 모음(`FirstPlugin`)과 그걸 바탕으로 만든 간단한 장애물 코스 게임(`FirstGame`)으로 나뉘어 있습니다.
 
## 장애물 코스 게임 (`Content/FirstGame`)
 
3인칭 캐릭터로 코인을 모으면서 함정을 피해 골 지점까지 가는 게임입니다.
 
- **코인**: 닿으면 PlayerState의 코인 개수가 올라가고 HUD에 바로 반영
- **함정**
  - 닿으면 데미지를 주는 박스
  - 일직선으로 쏘는 대포, 화살 대포
  - 플레이어를 따라오는 유도 미사일과 미사일 발사대
  - 굴러오는 돌
- **골 지점**: 도착하면 GameState의 게임 상태를 바꿈
- **게임 상태 관리**: 상태를 열거형(`EN_GameState`)으로 두고, 상태가 바뀌면 GameState의 이벤트 디스패처로 HUD에 알림
- **HUD**: 코인 개수와 경과 시간(`00:00`) 표시
 
GameMode, GameState, PlayerState, HUD를 각각 나눠서 썼고, 코인과 체력 같은 플레이어 데이터는 PlayerState에, 게임 진행 상태는 GameState에 두는 구조로 연습했습니다.
 
## 기초 실습 (`Plugins/FirstPlugin`)
 
| 주제 | 실습한 것 |
| --- | --- |
| 액터 이동 | 좌우 왕복, 사각형 경로 이동, Timeline으로 부드럽게 이동, Spline 경로 이동 |
| 물리 | Physics Constraint로 만든 문, 철퇴(Flail), 트램펄린, 버튼 |
| 상호작용 | 블루프린트 인터페이스(`BPI_PressF`, `BPI_PlayStop`, `BPI_Weapon`), 스위치, 포탈 |
| 스폰 | 지정한 영역 안에 액터 랜덤 생성, 타이머로 반복 생성 |
| 발사체 | 대포와 포탄 |
| 머티리얼 | 발광, 마스크, 이미지, 거울, 머티리얼 인스턴스 |
 
## 개발 환경
 
| 항목 | 내용 |
| --- | --- |
| 엔진 | Unreal Engine 5.6 |
| 구현 방식 | Blueprint |
| 기반 템플릿 | Third Person |
 
## 실행 방법
 
1. 언리얼 엔진 5.6 설치
2. 레포 클론 후 `FirstGame.uproject` 실행
3. 기본 맵은 `Content/ThirdPerson/Lvl_ThirdPerson`이고, 실습용 액터들은 `Content/FirstGame/Blueprints`와 `Plugins/FirstPlugin`에 있습니다.
 
