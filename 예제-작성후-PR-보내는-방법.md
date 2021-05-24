>  해당 작업 step은 오픈 소스 기여시 진행하는 step과 동일합니다!

## 1. 저장소 fork

오른쪽 상단 위 fork 버튼을 사용하여 기여하려는 Repository를 자신의 Repository로 찍어옵니다.

자신의 Repository에 정상적으로 왔는지 확인합니다.

## 2.  Local에 Clone하기

fork한 저장소를 Clone하여 Local Repositroy로 가져옵니다.

이 과정에서 반드시 아래 명령어를 사용합니다.

```bash
$ git clone "fork 레포지터리 주소"
```

해당 명령어가 궁금하다면 SOPT 28기 전체 노션 > 파트별 도움되는 자료에 git뿌 스터디 2일차 자료에 설명되어있습니다.

## 3. 원격 저장소 Remote 추가 하기

기본적으로 clone을 진행하면 fork한 온라인 Repository의 Remote는 origin이라는 이름으로 저장됩니다.

해당 작업 단계는 fork한 저장소가 아닌, base가 되는 온라인 Repository 즉 해당 프로젝트로 PR을 보내기 위한 주소를 추가하는 것이라 생각하면 좋습니다.

일반적으로 해당 과정에서 원격 저장소의 이름은 upstream이라고 지정합니다.

```bash
$ git remote add upstream "base 레포지터리 주소"
```

## 4. PR용 Branch 생성하기

clone한 저장소의 첫 branch는 master혹은 main이라는 이름을 가지고 있습니다.

코드를 추가하고 수정할 경우의 PR을 보내는 용도로 사용할 Branch가 필요하기 때문에

아래 명령어를 사용해 branch를 생성하고 해당 브랜치로 이동합니다.

```bash
$ git branch branch이름
$ git switch branch이름
or
$ git checkout branch이름
```

or

```bash
$ git switch -c branch이름
```

or

```bash
$ git checkout -b branch이름
```



## 5. branch에 작업 내용 push

작업 내용을 각각 add, commit 하신 후에는 fork한 Repository로 push합니다

- upstream은 권한이 없어 올리실 수 없습니다.

```bash
$ git push origin branch이름
```

## 6. fork한 github 온라인 repository에서 PR 생성하기

1. fork한 저장소에 들어가 PullRequest를 생성합니다.
2. 상단에 baseRepository와 base라는 부분에서 해당 예제 Reposityory의 main인지 확인합니다.
3. <- 화살표 모양 뒤에  head repository 부분이 fork한 repository인지 확인하고 campare부분에 작업한 branch이름이 맞는지 확인합니다.

위 3가지를 진행한후 Create Pull Request를 눌러 PR을 보냅니다.