# 기술스택 정하기

![image](https://user-images.githubusercontent.com/45350356/188373467-a3b7166c-02d1-4d80-b4e3-d573bbd26077.png)  

### SQLite
[iOS 5.0+](https://sqlite.org/c3ref/enable_shared_cache.html)  
![](https://i.imgur.com/KACHlmJ.png)  

#### 장점
- Swift와 호환되는 오픈 소스 관계형 데이터베이스
- 파일 기반 시스템을 사용하기 때문에 iOS 및 Android와 같은 여러 플랫폼에서 사용할 수 있음
#### 단점
- 동시 쓰기 작업 시 데이터베이스가 잠김.
- Date Time 같은 필드가 존재하지 않음

### CoreData
[iOS 3.0+](https://developer.apple.com/documentation/coredata)  
#### 장점
- 독립적으로 작성되어 유지보수가 편리
- CloudKit을 사용하여 다른 기기들과 연동 가능
#### 단점
- thread-safe 하지 않음(single thread 환경)
- 메모리 누수 가능

### iCloud
[iOS 8.0+](https://developer.apple.com/documentation/cloudkit)  
#### 장점
- apple first party
- apple 기기라면 사용자의 어떠한 기기에서도 데이터 공유 가능
#### 단점
- android 지원하지 않음
- migration 지원하지 않음

### Dropbox
[iOS 11.0+](https://github.com/dropbox/SwiftyDropbox)  
![](https://i.imgur.com/CUT2eiX.png)  
#### 장점
#### 단점

### Firebase
[Xcode 13.3.1+](https://github.com/firebase/firebase-ios-sdk)  
[iOS 9.0](https://developer.apple.com/kr/support/xcode/)  
![](https://i.imgur.com/1ka9zzI.png)  

#### 장점
- 콘솔을 제공하여, 서버 관리가 용이함
-  인증, 데이터베이스, 푸시 알람, 스토리지, API 등 프로젝트를 생성할 때 자동적으로 만들어줌
#### 단점
- 서버의 응답속도가 종종 느려짐
- 쿼리가 빈약함

### Realm
[Xcode 11.x+](https://github.com/realm/realm-swift)  
[iOS 8.0+](https://developer.apple.com/kr/support/xcode/)  
![](https://i.imgur.com/Pvd5Zkf.png)  

#### 장점
- 성능이 SQLite, CoreData에 비해 좋다
- Android, iOS DB 공유
- Realm Studio가 있어 실시간 변경이 가능하다.
#### 단점
- 바이너리 용량이 커진다.
- main thread 이용하고 있는데 다른 thread 접근하면 에러 발생, 그래서 사용할 때 thread 지정해줘야 함
- 다양한 쿼리 지원 안함

### MongoDB
[MongoDB docs](https://www.mongodb.com/docs/drivers/swift/)  
[iOS 8.0+](https://developer.apple.com/kr/support/xcode/)  
![](https://i.imgur.com/T34RbWK.png)  
#### 장점
- 다양한 형태의 데이터 저장 가능
- reae/write 성능이 뛰어남
#### 단점
- 데이터 업데이트 중 장애 발생 시, 데이터 손실 가능
- 많은 인덱스 사용 시, 충분한 메모리 확보 필요


기타 본인 희망 기술
아래의 고민 포인트를 토대로 고민해봅시다.
---

> 내부 DB와 외부 DB를 나눠야 하나??  
> - 내부 DB: CoreData, SQLite, Realm  
> - 외부 DB: firebase, dropbox, MongoDB, iCloud  
1안: 내부DB: Realm, 외부: iCloud  
2안: 내부DB: CoreData, 외부: iCloud  
3안: 내부DB: Realm, 외부: firebase  
**iCloud - 개발자 계정 필요**  
그럼 연동은 어떻게??  
일정 시간마다 내부DB에 있는 것을 외부DB로 업데이트 해주는 방식으로??  
default 저장은 내부DB??  
그럼 내부DB는 어떤 DB를 사용할 것인가?  
그 DB는 외부 DB와 호환에 문제가 되나??  