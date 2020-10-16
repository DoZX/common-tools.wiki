# elasticsearch容器启动失败

## 进入容器，查看报错日志
```
docker exec -it ct-elasticsearch-test-01 tail -100f /usr/share/elasticsearch/logs/ct-elasticsearch.log
```
## 异常及解决方案汇总
### 报错日志-01：
```
[2020-10-16T05:27:32,626][ERROR][o.e.b.Bootstrap          ] [ct-node-1] node validation exception
[1] bootstrap checks failed
[1]: max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]
[2020-10-16T05:27:32,633][INFO ][o.e.n.Node               ] [ct-node-1] stopping ...
[2020-10-16T05:27:32,632][INFO ][c.a.o.s.a.s.SinkProvider ] [ct-node-1] Closing InternalESSink
```
解决方案：
1. 在宿主机`/etc/sysctl.conf`文件中增加或修改`vm.max_map_count=262144`
2. 使配置生效`sysctl -p`