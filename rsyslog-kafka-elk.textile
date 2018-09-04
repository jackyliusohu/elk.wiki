思考：
1.调研Graylog 觉的不错，但我们有现成的es集群，并不符合Graylog 的版本要求，所以不想多维护一套ES。
2.filebeat kafka 搭配不错，但部分服务器已有filebeat 所以也不想掺合，另多行很麻烦配置，想到syslog 系统原生性能也是不错。
解决：
      syslog 数据转发kafka，但默认不支持，以下模块可以解决。
一、环境准备
通过对 rsyslog官方文档 查看,得知 rsyslog对 kafka的支持是 v8.7.0版本后才提供的支持.通过 ChangeLog 也可以看出 V8.X的版本变化.
最新V8稳定版已经提供RPM包的Rsyslog-kafka插件了,直接yum安装即可,添加yum源：


[rsyslog_v8]
name=Adiscon CentOS-$releasever - local packages for $basearch
baseurl=http://rpms.adiscon.com/v8-stable/epel-$releasever/$basearch
enabled=1
gpgcheck=0
gpgkey=http://rpms.adiscon.com/RPM-GPG-KEY-Adiscon
protect=1

添加后 yum install rsyslog rsyslog-kafka.x86_64即可完成安装。


二、配置环境 

vim /etc/rsyslog.d/syslog-kakfa.conf 

module(load="imudp")
input(type="imudp" port="5514")
template(name="outfmt" type="list" option.jsonf="on") {
         property(outname="@timestamp" name="timereported" dateFormat="rfc3339" format="jsonf")
         property(outname="host" name="hostname" format="jsonf")
         property(outname="severity" name="syslogseverity-text" caseConversion="upper" format="jsonf")
         property(outname="facility" name="syslogfacility-text" format="jsonf")
         property(outname="syslog-tag" name="syslogtag" format="jsonf")
         property(outname="source" name="app-name" format="jsonf")
         property(outname="message" name="msg" format="jsonf")

 }
module(load="omkafka")
#module(load="imfile")

main_queue(
  queue.workerthreads="1"      # threads to work on the queue
  queue.dequeueBatchSize="100" # max number of messages to process at once
  queue.size="10000"           # max queue size
)

if $inputname == "imudp"then {
        action(type="omkafka"
            template="outfmt"
            broker=["v-opskafka-03:9092"]
            topic="syslog-t"
            partitions.auto="on"
            confParam=[
                "socket.keepalive.enable=true"
            ]
        )
}
#input(type="imfile" Tag="wdxtub" File="/data/nginx/logs/kanzhun_admin_access.log" Ruleset="kafka")
#*.* @localhost:5514


三、客户端配置
vim /etc/rsyslog.conf 
*.* @host/ip:5514

四、此时kafka topic 已经自动创建，配置logstash 进行消费写入ES

vim syslog_conf 
input {
    kafka  {
      topics => ["syslog-t"]
      bootstrap_servers => "v-opskafka-03:9092"
      auto_offset_reset => "latest"
      group_id => "kz-syslog"
      codec => "json"
    }
}

output {
      elasticsearch {
        hosts => ["es-host"]
        index => "kz-syslog-%{+YYYY.MM.dd}"
        template_name => "syslog"
      }
    #stdout { codec => rubydebug }
    }

./bin/logstash -f syslog_conf 

五、验证ES 是否有数据，并kibana 显示查询。