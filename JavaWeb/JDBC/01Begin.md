JDBC入门级操作，注意，新版本的 MySQL 驱动会通过 SPI（服务提供者接口）自动注册驱动，手动会报错且无意义  
所以注册驱动的这一句话  
Class.forName("com.mysql.jdbc.Driver");————可以不写
![alt text](JDBC_1.png)