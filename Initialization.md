## Project template

An ideal project setup could look something like this.

- Code repository: GitHub
- Software repository: Docker Hub
- Hosting: Amazon Web Services
- Orchestration: ContainerShip
- DNS: AWS Route53
- SSL: Let's Encrypt

### Typical system built from scratch

- 2x nodejs projects
- 1x DB (postgres)
- 1x ElasticSearch
- 1x Kibana

## Init. checklists

### Customer

```
- [ ] Setup GitHub organization
- [ ] Setup Docker Hub organization
- [ ] Setup AWS organization
- [ ] Setup ContainerShip organization
- [ ] Enter payment details on each organization
- [ ] Invite Iteam members to each organization
- [ ] Order domain name via Route53 OR give Iteam access to other DNS zone edit
- [ ] Configure external system to fetch backup files from S3
```

### Iteam

```
- [ ] Setup git repositories
- [ ] Setup docker repositories
- [ ] Setup nodes and network environments
- [ ] Setup DNS records
- [ ] Setup automated builds
- [ ] Setup backups to S3
```

## Time allocation

What | Time
------------ | -------------
AWS/Docker Hub/GitHub/ContainerShip | 2 h
Team & access setup | 2 h
Domain setup | 2 h
Setup test/ci environment | 4 h
Setup production environment | 4 h
Setup automated builds and reporting | 4 h
Setup backup to S3 | 2 h
*Total estimate* | *20 h*

## AWS cost

Typical cluster.

Instance role | Instance type | Monthly cost
------------ | ------------- | -------------
Cluster manager | t2.large | $74
Application host | t2.large | $74
Database host | m4.large | $81
Database mirror | m4.large | $81
ElasticSearch host | m4.xlarge | $163
 &nbsp; | *Total cost* | *$473*