# 配置tls

生成证书 see https://docs.docker.com/engine/security/https/

CA只用创建一次，之后在不同的结点上分别创建csr然后到CA的server上去签署证书

修改`/etc/default/docker`
```
DOCKER_OPTS+=" -H unix:///var/run/docker.sock --tlsverify --tlscacert=/var/docker/ca.pem --tlscert=/var/docker/server-cert.pem --tlskey=/var/docker/server-key.pem -H tcp://<ip>:2376"
```
重启docker服务
```
sudo service docker restart
```
如果遇到任何问题可以查看`/var/log/upstart/docker.log`来检查错误信息

## 配置swarm

```
swarm:
  image: swarm:1.1.3
  command: manage --tlsverify --tlscacert=/certs/ca.pem --tlscert=/certs/server-cert.pem --tlskey=/certs/server-key.pem -H 0.0.0.0:3376 --replication --advertise <manager-ip>:3376 consul://<consul-ip>:8500 
  volumes:
    - /var/docker:/certs:ro
  ports:
    - "<manager-ip>:3376:3376"
  restart: always
agent:
  image: swarm:1.1.3
  command: join --advertise=<docker-ip>:2376 consul://<consul-ip>:8500
  restart: always
```