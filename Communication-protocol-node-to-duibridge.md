Serial Comunication protocol between arduino node and duibrige deamon

| Name          | Code          | value size  | Node <-> Host |
|:------------- |:-------------:| -----:|:-------:|
| start session | HELLO         |     0 | --> |
| DHT result header      | DHT:      |  4 | --> |
| PIN value header  | >>        |    1:5 | --> |
| Ping request  | PING         | 0 | <-- |
| Ping answer   | PING_OK_V:   | 3 | --> |