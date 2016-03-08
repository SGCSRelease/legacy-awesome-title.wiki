## 바뀐 디렉토리 구조
```
.
├── AwesomeTitleServer/   (서버를 구현하는 코드들)
│   ├── __init__.py
│   ├── config.py
│   ├── db.py
│   ├── nickname.py
│   ├── photo.py
│   ├── static
│   ├── templates
│   ├── url.py
│   └── user.py
├── README.md
├── RUN.sh        (AwesomeTitle를 Release 모드로 키는 **파이썬 실행파일**)
├── app.py        (AwesomeTitle를 Debug 모드로 키는 **파이썬 실행파일**)
├── confs/
│   ├── __gunicorn__.py    (Release 모드 설정)
│   └── config.py.tmpl     (AwesomeTitle의 설정 템플릿)
├── datas/
│   ├── DOWNLOADED    (업로드된 파일 폴더)
│   └── SQLite.db     ((선택) SQLite DB를 사용할 경우, 파일이 생성되는 위치)
├── manage.py         (AwesomeTitle을 관리하기 위한 **파이썬 실행파일**)
├── migrations/
│   └── versions      (AwesomeTitie의 DB 마이그레이션 폴더)
├── requirements.txt  (AwesomeTitle에서 사용하는 Python 패키지 목록)
└── tests/            (AwesomeTitle 테스트용 패키지)
```

[Issue #93 에서 진행하고 있습니다. 패키지에 대한 설명은 여기서 확인하세요.](https://github.com/minhoryang/AwesomeTitle/issues/93)