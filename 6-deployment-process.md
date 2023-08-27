- release tag의 버전이 올라갈 때 prod용 ec2에 새로 배포됨
- dev branch에 push될 때 dev용 ec2에 새로 배포됨

- 혹시 적용이 안된 경우,
- `ssh -i <42stat.pem 경로> ubuntu@<ec2 public IP>` 으로 접속 후
- `docker-compose -f docker-compose.<dev/prod>.yml down -v && docker-compose -f docker-compose.<dev/prod>.yml up`