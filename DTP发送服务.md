# DTP服务
## 表数据发送服务
      1.类名：com.charm.dtp.comp.DtpDBDataSend，参数有sleeptime服务休眠时间单位秒，tablename源表表名，desttablename目的端表名，ipcol 放IP的字段名称，portcol放端口的字段名称
      配置示例：com.charm.dtp.comp.DtpDBDataSend|sleeptime[1],tablename[dtp_snapsend],desttablename[dtp_snaprcv],ipcol[ipa],portcol[porta]|1|表数据上传服务