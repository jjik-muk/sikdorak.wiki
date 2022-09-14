# 백엔드 팀 CI/CD 파이프라인

## 백엔드 - CI
1.0 CI는 dev 브랜치에 PR이 생성될 때 GitHub Actions의 독립된 환경에서 시작됩니다.   
1.1 CheckStyle, PMD를 사용하여 정적 분석을 합니다.  
1.2 테스트 코드를 실행합니다.  
1.3 정적 분석/테스트코드 결과를 sonarcloud에 전송합니다.  
1.4 sonarcloud는 테스트/정적분석 결과를 해당 PR에 자동으로 댓글을 추가합니다.  
1.5 백엔드 팀원은 코드 리뷰를 합니다    
1.6 테스트 서버에 배포하고 QA과정을 거칩니다.  
1.7 코드리뷰가 종료된 후 개발 브랜치에 Merge하게 됩니다.  
+) CI 결과 알림을 메신저(Discord)에 전송합니다.  

## 백엔드 - CD
2.0 CD는 Merge가 된 이후 시작됩니다.  
2.1 스프링부트 프로젝트를 도커 이미지로 빌드합니다.  
2.2 빌드한 이미지를 AWS ECR에 push 합니다.  
2.3 ECS에 Deploy 합니다.  
+) CD 결과를 알림을 메신저(Discord)에 전송합니다.   

<img width="947" alt="image" src="https://user-images.githubusercontent.com/57086195/189293173-9fe7cad3-5c0d-440f-9dc3-3d84b4278556.png">
