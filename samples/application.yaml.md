```yaml
server:
    port: 8083
    address: localhost

nodes:
  this:
    name: myselft
    agentPort: 7801
  others:
    - name: second
      host: second.mycompany.com
      agentPort: 7802
    - name: third
      host: third.mycompany.com
      agentPort: 7803
      serverPort: 8080
```