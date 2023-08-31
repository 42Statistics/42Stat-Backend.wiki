배포 방식
---
### release tag 생성
- prod용 ec2 배포

### dev용 ec2 배포
- dev branch에 push

### 혹시 적용이 안된 경우
- `ssh -i <42stat.pem 경로> ubuntu@<ec2 public IP>` 으로 접속 후,
- `docker-compose -f docker-compose.<dev/prod>.yml down -v && docker-compose -f docker-compose.<dev/prod>.yml up`

설정들
---

### ec2의 ip가 바뀐 경우
- 서브도메인의 DNS A 레코드 (dev 의 경우 route53 에서 설정 가능)
- MongoDB Compass, 터널링 등의 mongodb 접속 주소
- github action에서 사용하는 ip 주소
- (dev 의 경우) nginx의 proxy_pass 주소