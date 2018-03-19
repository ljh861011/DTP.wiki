# 服务
## 1.标准数据生成服务
       1.配置ASP服务，类名：com.charm.asp.data.send.service.EncodeService,内置任务指向"标准数据分发服务"
       2.编写业务表触发器，触发任务给ASP，refpk格式：增删改标志，msgtype值，主键字段1值、字段2值等、序列号
       3.通过Command-tool工具生成ini配置文件，将配置文件放到asp-dtp-data-encode-0.0.1.jar中的msg目录下
## 2.标准数据分发服务
       1.配置ASP服务，类名com.charm.asp.data.send.service.DistributeService，参数为源表名【业务中间表】,目的表名【发送中间表】
       2.手动配置机构INI文件，文件名随意，放到asp-dtp-data-encode-0.0.1.jar中的org目录下
## 3.将asp-dtp-data-encode-0.0.1.jar中放到ASP中运行