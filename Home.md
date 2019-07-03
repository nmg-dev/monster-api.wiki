# 설치 방법
 (Ubuntu distro 기준)
 ## phalcon 관련 설치
```
 .php 관련 패키지 설치
 $ sudo apt install php7.2 \
  php7.2-curl \
  php7.2-cli \
  php7.2-fpm \
  php7.2-gd \
  php7.2-json \
  php7.2-mbstring \
  php7.2-mysql \
  php7.2-sqlite \
  php7.2-xml

 .php - composer 설치
 $ sudo curl -s http://getcomposer.org/installer | php

 . phalcon 저장소 추가 및 라이브러리 설치
 $ curl -s https://packagecloud.io/install/repositories/phalcon/stable/script.deb.sh | sudo bash \
 && sudo apt update && sudo apt install -y php7.2-phalcon 

 . 프로젝트 폴더 생성
 $ git clone https://github.com/nmg-dev/monster-api.git && cd monster-api

 . 라이브러리 다운로드
 monster-api$ composer install
 . phalcon 개발자 도구 커맨드로 추가
 monster-api$ sudo cp ./vendor/bin/phalcon /usr/sbin/phalcon
 . 프론트엔드 빌드
 monster-api$ npm install && npm run build

 . 데이터베이스 마이그레이션
 monster-api$ phalcon migration run

 . 개발 서버 개시
 monster-api$ phalcon serve
```

# 개발환경
 - Ubuntu bionic (18.04 LTS)
 - MySQL 5.7.26

# 메인 프레임워크
 - [Phalcon](https://phalconphp.com/ko/) v3.4.2 & php 7.2.19
 - [Vuetify](https://vuetifyjs.com/ko/)

