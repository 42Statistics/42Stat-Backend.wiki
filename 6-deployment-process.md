### release tag 생성
- prod용 ec2 배포

### dev용 ec2 배포
- dev branch에 push

### 혹시 적용이 안된 경우
- `ssh -i <42stat.pem 경로> ubuntu@<ec2 public IP>` 으로 접속 후,
- `docker-compose -f docker-compose.<dev/prod>.yml down -v && docker-compose -f docker-compose.<dev/prod>.yml up`