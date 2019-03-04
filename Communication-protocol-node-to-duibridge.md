Serial Comunication protocol between arduino node and duibrige deamon

| Name          | Code          | value size  | Node <-> Host |
|:------------- |:-------------:| -----:|:-------:|
| Start session | HELLO         |     0 | --> |
| DHT result header      | DHT:      |  4 | --> |
| PIN value header  | >>        |    1..5 | --> |
| Ping request  | PING         | 0 | <-- |
| Ping answer   | PING_OK_V:   | 3 | --> |
| Set Pin       | SP           |Pin 2c pad with 0 value 3c pad 0 ex: SP13001  | <-- |
|Configure Pin| CP  | 1..128   | <--> |
|         |   |    | <--> |
|         |   |    | <--> |
|         |   |    | <--> |

| Pin type      | Code          | 
|:------------------- |:-----:| 
| Transmeter | t          | 


