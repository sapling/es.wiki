## 安装依赖
> zabbix
> 
> grafana + zabbix插件

* 我的zabbix安装在/opt/zabbix/，监控脚本部分文件路径需要根据你的安装目录有所调整
* 导入zabbix的template
* scripts放到你的zabbix脚本目录。zabbix_agentd.conf.d/monitor-es.conf放到你的zabbix配置目录
* 导入grafana dashboard模版

## 模块分类
![](https://github.com/sapling/es/raw/master/zabbix/grafana/%E5%88%86%E7%B1%BB%E6%88%AA%E5%9B%BE.png)
## 截图
**集群信息**
![](https://raw.githubusercontent.com/sapling/es/master/zabbix/grafana/%E9%9B%86%E7%BE%A4%E4%BF%A1%E6%81%AF%E6%88%AA%E5%9B%BE.png)
**索引TOP-N统计**
![](https://raw.githubusercontent.com/sapling/es/master/zabbix/grafana/%E7%B4%A2%E5%BC%95TOP-N%E7%BB%9F%E8%AE%A1%E6%88%AA%E5%9B%BE.png)