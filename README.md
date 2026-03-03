# alestalert-poc
Sample to run alest alert with ELK stack

To run use command
```
docker-compose up -d
```

Log and command should be send through logstash via API
```
POST http://localhost:9200/{index-name}
```

Note: Some times ElastAlert start up before elastic search server so it need to manually start.
