# Introduction
1. kind of deploy tools
2. 'bookflex' needs
3. conclusion

# Content
1. kind of deploy tools
   1. Cehf 
      - 구성 : 마스터 - 워크스테이션 - 클라이언트 - agent
      - 언어 : ruby 언어로 구성
      - 특징 : on-premise infrastructure use it
      - 비용 : 상용, 비상용 존재

   2. Puppet
      - 구성 : 서버 - 클라이언트 - agent 구성
      - 언어 : ruby 언어로 구성
      - 특징 : 마스터 서버는 리눅스로만 구성 됨
      - 비용 : 상용, 비상용 존재

   3. Ansible
      - 구성 : 서버(control) - 클라이언트(managed) - agentless 구성
      - 언어 : python 언어로 구성
      - 특징 : YAML(?) 설정파일 사용
      - 비용 : 상용, 비상용 존재

   4. AWS Elastic Beanstalk
      - 구성 : ?
      - 언어 : PHP, .NET, JAVA, Node.js, python 언어로 구성
      - 특징 : 고급 배포도구. 용량 프로비저닝, 로드밸런싱, 모니터링 등의 작업도 구성
      - 비용 : ?

   5. AWS Code Deploy
      - 구성 : 
      - 언어 : 
      - 특징 : Testing, Staging, Production 단계를 수행
      - 비용 : 

   6. AWS Code Pipeline
      - 특징 : Source, Build, Testing, Staging, Production 단계를 수행

   7. git hook
      - 특징 :  
  

2. bookflex needs
   - github 에서 소스 delivery
   - 


# Examples 
1. [http://cloudacademy.com/blog/the-5-best-tools-for-aws-deployment/](http://cloudacademy.com/blog/the-5-best-tools-for-aws-deployment/)
2. [https://www.slideshare.net/awskorea/aws-code-services-special-amazon-dev-ops-codedeploy-codepipeline-voiceops-chatops](https://www.slideshare.net/awskorea/aws-code-services-special-amazon-dev-ops-codedeploy-codepipeline-voiceops-chatops)
3. [https://www.sitepoint.com/deploying-from-github-to-a-server/](https://www.sitepoint.com/deploying-from-github-to-a-server/)
4. [https://aws.amazon.com/ko/blogs/devops/automatically-deploy-from-github-using-aws-codedeploy/](https://aws.amazon.com/ko/blogs/devops/automatically-deploy-from-github-using-aws-codedeploy/) 
5. [http://fronteer.kr/bbs/view/122](http://fronteer.kr/bbs/view/122)
