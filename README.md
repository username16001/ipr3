## Шаблон для третьего ДЗ по ИПР

grade 4
```
denis@MacBook-Pro-denis hw_3_template % curl http://127.0.0.1:8080/ 
{"greeting": "Hello, Docker!", "count": 0, "hostname": "4915448e9a99", "storage": "sqlite"}%
denis@MacBook-Pro-denis hw_3_template % curl -X POST http://127.0.0.1:8080/increment
{"greeting": "Hello, Docker!", "count": 1, "hostname": "4915448e9a99", "storage": "sqlite"}%
denis@MacBook-Pro-denis hw_3_template % curl http://127.0.0.1:8080/readyz
{"status": "ready", "storage": "sqlite"}%
```

grade 8
![img_1.png](img_1.png)
