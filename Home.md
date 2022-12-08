# Introduction

Panyapati is a cloud based enterprise grade trading suite. Features will be:

- Ingestion and Display of Symbol Chart Data (OHLCV)
- Analysis of Chart Data
- Reaction to price changes
- Automated trading
- Predefined bot templates
- Adjustable bot templates


The Work-In-Progress architecture can be found in [this](https://miro.com/app/board/uXjVP7Gs2Dc=/?share_link_id=858002127616) Miro board.


Panyapati is Sanskrit and means something in the lines of "someone with a lot of wares".


### Trading Bot

VERY BASIC flow chart

![Trading Bot Flow Chart](https://prodigy-cdn-g4597h.s3.eu-central-1.amazonaws.com/panyapati/RP1BJWCn44JtVOfIzha02nGD5nZbSu36RWQBO9jsEnAtfnqO3OjiB5bLxvNbGpDMwvzN8WvM59ScIfNLKaYLis5tLeufBpY9tb8Gp5fkAOhkm0tdq_ouFHNxBKn4mudz_jalU7AFzGg6_JLVYv478tUR5uxorQKPL9P-PKNLCTjhP9D6j6XntlquzfpTG3J0_mCvOhv3bpla-RJ5B-yIFf3.png)
```plantuml
@startuml

actor User
participant "Trading Service Provider" as TSP
participant "Trading Bot" as TB

User --> TB : Setup a trading bot
TB --> TSP : Request regular price updates

group Bot Running

 TSP --> TB : Send Price Update
 TB --> TB : Check if action required
 TB --> TSP : Send order updates if necessary

end

@enduml
```