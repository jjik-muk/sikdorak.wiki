## 프론트엔드 팀 CI/CD

### 프론트엔드 - CI

1.0 CI는 dev 브랜치에 PR이 생성될 때 GitHub Actions 독립된 환경에서 시작됩니다.   
1.1 Jest를 사용하여 테스트 코드를 실행합니다.  
1.2 테스트 결과를 sonarcloud에 전송합니다.   
1.3 sonarcloud는 테스트/정적분석 결과를 해당 PR에 자동으로 댓글을 추가합니다.  
1.4 프론트엔드 팀원은 코드 리뷰를 합니다  
1.5 코드리뷰가 종료된 후 개발 브랜치에 Merge하게 됩니다.  
+) CI 결과 알림을 메신저(Discord)에 전송합니다.  

### 프론트엔드 - CD

2.0 CD는 dev 브랜치에 Merge 될 때 GitHub Actions 독립된 환경에서 시작됩니다.   
2.1 GitHub Actions 독립된 환경에서 npm을 사용하여 리액트 프로젝트를 빌드합니다.  
2.2 AWS S3 저장소에 빌드된 정적 리소스 파일을 업로드합니다.  
2.3 AWS CloudFront 에서 새롭게 생성된 정적 리스소 파일을 적용하기 위해 캐시 무효화 명령을 실행합니다.  
+) CD 결과를 알림을 메신저(Discord)에 전송합니다   



![image](https://user-images.githubusercontent.com/57086195/190076391-fdb1622c-aa30-4d86-8b28-1ce373da6da6.png)