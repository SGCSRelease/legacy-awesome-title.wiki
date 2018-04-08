# 개발을 시작할 때

## 1. 소스코드를 받습니다
```bash
git clone https://github.com/SGCSRelease/AwesomeTitle.git
cd AwesomeTitle
```
깃의 기본 설정입니다. 아래의 명령을 한번도 쳐 본 기억이 없다면, (새 컴퓨터에서 작업을 하신다면,) 아래의 명령을 쳐주세요.
```bash
git config --global user.name "자신의 이름을 영어로"
git config --global user.email "자신의 Github이메일"
git config --global core.editor vim
```

[[어떤 소스코드부터 봐야할 지 궁금하시다면, 폴더구조부터 봐보세요!|AwesomeTitle-폴더-구조!]]

## 2. Pyenv를 이용해 자신이 사용할 Python 환경을 맞춥니다!
```bash
pyenv local python3.5.1-awesometitle
```
[(참고) pyenv 설치법](https://minhoryang.github.io/ko/posts/aws-ec2-instance-creation-for-python-dev/)

---

**Windows에서 시작하는 경우**

pyenv의 개발자인 yyuu씨는 Windows "따위"에 시간낭비 하고 싶지 않다고 합니다. [해당 이슈](https://github.com/pyenv/pyenv/issues/62)

대신 pyenv가 아닌 [anaconda](https://www.anaconda.com/download/)를 사용하면 Windows 환경에서도 훌륭한 가상환경을 설정할 수 있습니다.

## 3. 파이선 패키지 설치
```bash
pip install -r requirements.txt
```

## 4. MySQL DB 준비
- localhost
- ID: awesometitle
- PW: awesometitle
- DB: awesometitle

[(참고) mysql 및 phpmyadmin 설정 **(TODO)**](https://github.com/SGCSRelease/AwesomeTitle/wiki/mysql-%EB%B0%8F-phpmyadmin-%EC%84%A4%EC%A0%95)

## 5. AwesomeTitle 설정하기
```bash
FLASK_APP=app.py flask config
```

**아래와 같은 물음에 답을 해주시면 되겠습니다.**

    Use MySQL? [y]:
    MySQL DB Username [awesometitle]:
    MySQL DB Password:
    MySQL DB Server [localhost]:
    MySQL DB Database [awesometitle]:
    Image Upload Folder [./DOWNLOADED/]:
    
# 개발하는 법
## 1. 개발하고 싶은 일감을 이슈에 적습니다.
### [무엇을 개발해야 될지 모르겠다면! (쉬울 이슈 리스트)](https://github.com/minhoryang/AwesomeTitle/issues?q=is%3Aissue+is%3Aopen+label%3A%22%EB%A7%A1%EC%9D%80+%EA%B0%9C%EB%B0%9C%EC%9E%90%EA%B0%80+%EC%97%86%EC%8A%B5%EB%8B%88%EB%8B%A4%21%22+label%3A%22%EC%89%AC%EC%9A%B8+%EC%9D%B4%EC%8A%88%3F%22)
## 2. 자신이 가지고 있는 코드를 최신 코드로 업데이트 합니다.
```bash
git checkout master
git pull origin master
```

(기존에 작업하고 있던 코드가 있을 경우, 업데이트에서 에러가 날 수 있습니다. 깨끗한 상태로 만드시고 진행해주세요.)

```bash
git checkout -- . 
```
## 3. (혹시모르니)
- 패키지도 다시 설치합니다.

```bash
pip install -r requirements.txt
```

- **Config.py 파일도 다시 생성합니다**

```bash
FLASK_APP=app.py flask config
```

- phpmyadmin에서 DB를 초기화합니다.
- 다시 DB를 구성합니다

```bash
FLASK_APP=app.py flask db upgrade
```
- 아래 코드를 개발 전 실행시키면 매번 `FLASK_APP=app.py`를 쓸 필요가 없습니다.
```bash
export FLASK_APP=app.py
```

## 3. 작업할 브랜치를 만듭니다.
```bash
git branch issue_no_10
git checkout issue_no_10
```

## 4. 브랜치에 개발을 진행합니다.

### 4-1. 새 파이선 패키지의 설치가 필요할 때는
해당 패키지 명을 requirements.txt에 추가합니다.

### 4-2. DB구조에 변화를 주었을 때는 Migrate 스크립트를 만듭니다.
```bash
FLASK_APP=app.py flask db migrate
FLASK_APP=app.py flask db edit  # 꼭 확인!
FLASK_APP=app.py flask db upgrade
```
- Migrate 후 꼭 생성된 파일을 edit 명령으로 확인해봅시다.

### 4-3 Config.py의 수정이 필요한 경우에는 Config.py.tmpl과 Manage.py를 수정합니다.

### 4-4. 커밋을 하기 전에, 개발을 끝내기 전에, 잘 돌아가는지 확인해봅시다!
추가적으로, flake8을 이용해 체크를 합시다.
```bash
flake8 파일이름
```

### 4-5. 혹시 다른 개발자에게 알려야 할 일이 있을 경우, README.md를 수정합시다.
mac에서는 macdown프로그램을 추천합니다.

## 5. 커밋메세지에 자신이 작업한 Issue의 번호와 이름을 기록합니다.
```bash
git add 작업한 파일들
git commit -m "Issue #10, '오늘 하루도 수고하셨습니다.'라고 추가하고싶습니다."
git push origin issue_no_10
```

## 6. 선배를 괴롭힙니다.
Issue에 선배를 소환한 후, 코드리뷰를 받습니다.

## 7. 완료 후 master 브랜치에 머지를 합니다.
```bash
git checkout master
git merge issue_no_10
git push origin master
```
이 때 문제가 일어날 수 있습니다.
(선배를 부르세요!)