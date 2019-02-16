# pyenv 사용 방법
### 설치가능한 파이썬 리스트 들 보기
`pyenv install -list`


### 설치된 파이썬 리스트 보기
`pyenv versions`

참고로 pyenv --version 은 pyenv 의 버전을 나타낸다

### pyenv 로 새로운 환경 설치 하기

ex) 3.5.3 python 설치

`pyenv install 3.5.3`

### 삭제는 uninstall

`pyenv uninstall 3.5.3`

### pyenv 로 virtualenv 만들기
`pip install virtualenv`

또는

`brew install pyenv-virtualenv`


`pyenv virtualenv <version> <가상환경 이름>`

예시) pyenv virutalenv 3.6.1 dot

### 가상 환경 삭제하기
`pyenv uninstall dot`


### pyenv global 3.5.3
### pyenv local 3.5.3
