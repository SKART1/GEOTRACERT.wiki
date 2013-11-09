jWebSocket - это технология, предназначенная для разработки [realtime web](http://en.wikipedia.org/wiki/Real-time_web) приложений, с открытым исходным кодом. Как видно из названия, используется протокол [WebSocket](https://github.com/321SKART123/GEOTRACERT/wiki/WebSocket).

Каждый клиент соединяется с интерфейсом (connector) на сервере. Эти интерфейсы управляются различными движками (engine), например, внутренним TCP-движком jWebSocket или движками других производителей (Netty, Jetty и пр.). Ядро jWebSocket сервера может управлять сразу несколькими движками, чтобы использовать особенности каждого из них, например поддержку SSL. На рисунке ниже показана общая инфраструктура связей в jWebSocket.

![jWebSocket communication infrastructure](http://jwebsocket.org/sites/default/files/infra_server_1.jpg)
