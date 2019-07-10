# command

 - 기본 명령구조:
 `monster-api$ php app/cli.php <서비스명> <명령> [아이템 수 (옵션, 기본 10개)]
 i.e.
 - 가장 오래전에 확인했던 페이스북 로그인 아이디 10개에 대하여 광고 계정 로딩
 `monster-api$ php app/cli.php facebook access 10`

 - 서비스 목록
   - facebook (페이스북/인스타그램/와츠앱 광고)
   - google   (구글/유튜브 광고)
   - kakao    (카카오 모먼트)
   - naver    (네이버 검색광고 - 소멸예정)

 - 명령
   - access   (로그인 아이디에 연결된 광고 계정 끌어오기)
   - insight  (광고 계정에 연결된 광고 정보 끌어오기)


## 참조: crontab 설정 샘플
```
# m h dom m dow
# 매 시간 4회 각 서비스 광고 계정 끌어오기
*/4 * * * *  cd ~/monster-api
 && php app/cli.php facebook access
 && php app/cli.php google access
 && php app/cli.php kakao access

# 매 시간 6회 광고 정보 끌어오기
*/6 * * * *  cd ~/monster-api
  && php app/cli.php facebook insight
  && php app/cli.php google insight
  && php app/cli.php kakao insight
```



 