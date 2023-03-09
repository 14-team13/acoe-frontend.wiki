# git-flow
#### [Vincent Driessen "A successful git branching model"](https://nvie.com/posts/a-successful-git-branching-model/)
![gitflow](https://user-images.githubusercontent.com/58020354/223918105-02638156-1d65-473b-87d3-f44a5f65e755.png)


## 우리의 브랜치 전략
### master - develop - feature

### 1. master
    - 최종 테스트 이후 배포 버전
    - commit msg에 resolve: #? / resolved: #? 등 입력하고, main으로 merge 되면  자동으로 issue가 닫힙니다 :)

### 2. develop

    - feature branch에서 pr한 코드를 모으는 branch

### 3. feature
    - 기능별로 코드 추가 삭제하는 branch
    - 작업 전 develop branch기준으로 생성
    - 작업 후 develop branch로 pr, code review이후 develop branch로 병합

## 이슈 기반 브랜치 전략

### 1. 이슈, 브랜치 생성
    - 체크박스를 사용하면 이슈 목록에서 마일스톤 처럼 확인 가능
    - 작업자, 라벨 설정

![issue](https://user-images.githubusercontent.com/58020354/223918878-af170003-874f-4b60-83c7-1191a642808a.png)

---

### 2. feature-~~ 로시작하는 branch명 설정, branch source 선택 창

![popup1](https://user-images.githubusercontent.com/58020354/223919022-edd75f79-96f8-43f6-b1bd-3dabe3847bac.png)

---

### 3. develop으로 branch source 설정

![popup2](https://user-images.githubusercontent.com/58020354/223919098-cc133786-f383-4d41-9d8e-bcd231ec0ed5.png)

---

### 4. 복사 버튼 클릭

![copy](https://user-images.githubusercontent.com/58020354/223919432-ca3aeaae-818b-43c9-8f91-0290d9b59012.png)

---

### 5. 터미널에서 붙여넣기


![terminal](https://user-images.githubusercontent.com/58020354/223919521-321100bc-cf5d-4742-b9b5-72d0205335ab.png)

---

### 6. coding

### 7. 기능별 commit

### 8. push, pr(develop branch)

### 9. code review

### 10. 수정사항이 있을 시 pr 그대로 두고 수정, commit, push, 다시 code review

### 11. merge(pr한 사람이 merge)

### 12. deploy 하는 경우 main으로 pr


---

# 브랜치 정리

```
git fetch --all --prune
```
