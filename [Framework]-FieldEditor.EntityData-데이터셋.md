***
### EntryPoint
```
Player Character가 스폰되는 위치.
씬 내에 하나가 존재해야 하며 두 개 이상 존재할 경우 가장 마지막 Entry Point가 사용된다.
```
* Name: 베이스 프리펩의 이름
* Position: 프리펩의 월드 스폰 포지션
* Rotation: 프리펩의 월드 스폰 로테이션
* Size: 프리펩의 크기
<img src="https://github.com/user-attachments/assets/3d0dfde6-4f35-403f-a9dc-532b1d90d467" width="40%" />  

***

### FieldData
```
루트 오브젝트에 하나만 존재해야 한다.
```
* Name: 베이스 프리펩의 이름
* Position: 프리펩의 월드 스폰 포지션
* Rotation: 프리펩의 월드 스폰 로테이션
* Size: 프리펩의 크기
<img src="https://github.com/user-attachments/assets/a3d64e15-d341-47f0-a2d5-94e70eb4735d" width="40%" />  

***
### ActorData
```
필드에 종속되어 플레이어를 공격하는 몬스터.
```
* Name: 베이스 프리펩의 이름
* HP: 체력
* Team: 피직스 레이어
* Position: 프리펩의 월드 스폰 포지션
* Rotation: 프리펩의 월드 스폰 로테이션
* EnterDuration: 생성되었을 때의 대기 시간. 등장 애니메이션 재생 시간을 기준으로 입력.
* ExitDuration: 퇴장할 때의 대기 시간. 퇴장 애니메이션 재생 시간을 기준으로 입력.
<img src="https://github.com/user-attachments/assets/bcf973d7-d0fa-423c-82ab-033cd5fc469c" width="40%" />  

***
### ElementsData
```
사망시 스킬을 발동시키는 오브젝트.
```
* Name: 베이스 프리펩의 이름
* HP: 체력
* Team: 피직스 레이어
* Position: 프리펩의 월드 스폰 포지션
* Rotation: 프리펩의 월드 스폰 로테이션
* EnterDuration: 생성되었을 때의 대기 시간. 등장 애니메이션 재생 시간을 기준으로 입력.
* ExitDuration: 퇴장할 때의 대기 시간. 퇴장 애니메이션 재생 시간을 기준으로 입력.
* ModelPath: Resources 폴더에서 사용할 모델 경로
* ExitSkill: 사망할때 발동시킬 스킬 이름
* SkillOffset: 스킬의 상대 위치
* SkillDirection: 스킬의 상대 회전값
<img src="https://github.com/user-attachments/assets/d26c2d53-81a1-4ca5-846c-cff562e9aca6" width="40%" />  

***