# DTP服务
## 表数据发送服务
      1.类名：com.charm.dtp.comp.DtpDBDataSend，参数有sleeptime服务休眠时间单位秒，tablename源表表名，desttablename目的端
        表名，ipcol 放IP的字段名称，portcol放端口的字段名称
        配置示例：
com.charm.dtp.comp.DtpDBDataSend|sleeptime[1],tablename[dtp_snapsend],desttablename[dtp_snaprcv],ipcol[ipa],portcol[porta]|1|表数据上传服务
      2.接收端DTP需要配置服务MinaMTReceive
        配置示例：com.cvicse.mqclient.comp.MinaMTReceive|port[12890],bizclass[com.cvicse.transport.business.DatabaseDataDiscardSyncBusiness],protocol[com.cvicse.transport.protocol.XmlProtocolFitTableProtocolServer]|1|MIna消息存表服务
      3.部署配置：在文件comp.cfg中配置dtp服务，将dtp-db-data-send-0.0.1.jar放到module文件夹中