# 스킬을 추가하는 방법

### 1. Assets/Create/Skill을 눌러 새로운 스킬을 추가한다. 추가된 스킬은 Assets/Prefabs/Skill 폴더에서 확인할 수 있다.
<img src="https://github.com/user-attachments/assets/2e0b7e14-b696-496a-b483-c799c550f00b" width="70%" />   

### 2. 생성된 프리펩에 에디터 모드로 진입하여 SkillComponent를 설정한다.
### 2-1. 3번 과정을 통해 만들어진 AttackBoxComponent를 AttackContainer에 연결한다.
### 2-2. Offset, Rotation, Scale을 설정하여 프레임별 히트박스의 트랜스폼을 제어할 수 있다.
<img src="https://github.com/user-attachments/assets/ce0a77e8-5e04-49c5-9353-168cc558471c" width="40%" />   

### 2-3. Freames에서 히트 박스를 설정할 수 있다. 스킬이 발동한 시점을 기준으로 ms초 후에 duration(ms)동안 유지되는 공격을 지정할 수 있다.   
<img src="https://github.com/user-attachments/assets/f7fadaa7-fe6a-42e7-87ba-ba44664d2bb8" width="40%" />   

### 3. 자식 오브젝트로 Attack Box를 추가한다. Box, Capsule, sphere, mesh 등 히트 박스 오브젝트의 콜라이더 타입을 변경할 수 있다.
### 3-1. 그 외 AttackBox의 설정은 아래를 따른다.   
<img src="https://github.com/user-attachments/assets/808224c8-ce6a-4f2b-8af7-74238dbc74a9" width="40%" />   

### 4. 파티클 등을 사용하여 이펙트를 추가한다.
<img src="https://github.com/user-attachments/assets/cc21cb9e-ae55-46f5-970b-5b77408c7587" width="40%" />   

***
### 참고사항
- Skill은 발동시 gameObject를 Enable 시키고 종료되면 Disable한다.