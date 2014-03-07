作者：范宜坚 <br>
 <br>
注意：1.本文档针对的安装包只在64位CentOS 6.3操作系统测试通过！ <br>
      2.更加系统的安装方法，请看https://github.com/alibaba/mdrill <br>
 <br>
1.配置操作系统 <br>
1.1 # vi /etc/sysconfig/network <br>
        修改HOSTNAME=master.chinaj.com <br>
         <br>
1.2 # vi /etc/hosts  <br>
        增加192.168.1.8 master.chinaj.com <br>
 <br>
1.3 # vi /etc/selinux/config <br>
        修改SELINUX=disabled <br>
 <br>
1.4 配置好yum(/etc/yum.repos.d) 注：非常重要，很多软件都是基于yum安装 <br>
 <br>
1.5 设置无密码登录 <br>
    # ssh-keygen -t rsa <br>
    # mv /root/.ssh/id_rsa.pub /root/.ssh/authorized_keys <br>
    # ssh master.chinaj.com uptime  注：测试配置是否正确，建议一定要执行 <br>
 <br>
1.6 安装java <br>
    # yum install java-1.6.0-openjdk java-1.6.0-openjdk-devel <br>
 <br>
1.7 增加环境变量 <br>
    # vi /root/.bashrc <br>
        alias grep="grep --color=always" <br>
        export HADOOP_HOME=/usr/local/hadoop-0.20.2 <br>
        export HADOOP_CONF_DIR=$HADOOP_HOME/conf <br>
        export JAVA_HOME=/usr/lib/jvm/java-1.6.0-openjdk-1.6.0.0.x86_64 <br>
        export PATH=$PATH:$HADOOP_HOME/bin:$JAVA_HOME/bin:/usr/local/mdrill-0.20.9/bin <br>
     <br>
    # source /root/.bashrc 注：使用环境变量生效 <br>
 <br>
1.8 上传src.tgz到/root，并解压到/usr/local <br>
    # tar zxvf /root/src.tgz -C /usr/local <br>
    # cd /usr/local/src <br>
    # tar zxvf install.tgz -C /usr/local <br>
    # yum localinstall zeromq-2.1.7-1.el6.x86_64.rpm jzmq-2.1.0-1.el6.x86_64.rpm <br>
 <br>
1.9 重启服务器 <br>
    # reboot <br>
 <br>
2.配置支撑软件 <br>
2.1 配置zookeeper <br>
    # vi /usr/local/zookeeper-3.4.5/conf/zoo.cfg # 下方两个参数，可以根据自己的情况进行定制 <br>
        dataDir=/data/zookeeper <br>
        server.1=master.chinaj.com:2888:3888 <br>
 <br>
    # mkdir -p /data/zookeeper <br>
 <br>
    # cd /usr/local/zookeeper-3.4.5/bin/ <br>
    # ./zkServer.sh start <br>
    # ./zkServer.sh status 注：正常情况下的显示 <br>
    JMX enabled by default <br>
    Using config: /usr/local/zookeeper-3.4.5/bin/../conf/zoo.cfg <br>
    Mode: standalone <br>
 <br>
2.2 配置hadoop <br>
    # mkdir -p /data/hadoop <br>
    注：以下几个配置文件内容很简单，需要改的内容只有目录和域名 <br>
    # vi /usr/local/hadoop-0.20.2/conf/core-site.xml <br>
    # vi /usr/local/hadoop-0.20.2/conf/hdfs-site.xml <br>
    # vi /usr/local/hadoop-0.20.2/conf/mapred-site.xml <br>
    # vi /usr/local/hadoop-0.20.2/conf/masters <br>
    # vi /usr/local/hadoop-0.20.2/conf/slaves <br>
 <br>
    # hadoop namenode -format <br>
    # start-all.sh <br>
    # hadoop dfsadmin -report 注：正常情况下的显示 <br>
    Configured Capacity: 20639866880 (19.22 GB) <br>
    Present Capacity: 16372936704 (15.25 GB) <br>
    DFS Remaining: 16372203520 (15.25 GB) <br>
    DFS Used: 733184 (716 KB) <br>
    DFS Used%: 0% <br>
    Under replicated blocks: 0 <br>
    Blocks with corrupt replicas: 0 <br>
    Missing blocks: 0 <br>
 <br>
    ------------------------------------------------- <br>
    Datanodes available: 1 (1 total, 0 dead) <br>
 <br>
    Name: 192.168.1.8:50010 <br>
    Decommission Status : Normal <br>
    Configured Capacity: 20639866880 (19.22 GB) <br>
    DFS Used: 733184 (716 KB) <br>
    Non DFS Used: 4266930176 (3.97 GB) <br>
    DFS Remaining: 16372203520(15.25 GB) <br>
    DFS Used%: 0% <br>
    DFS Remaining%: 79.32% <br>
    Last contact: Fri Mar 07 15:06:34 CST 2014 <br>
 <br>
2.3 配置mdrill <br>
    # mkdir -p /data/disk/mdrill <br>
    # vi /usr/local/mdrill-0.20.9/conf/storm.yaml <br>
 <br>
    # nohup bluewhale nimbus & <br>
    # nohup bluewhale supervisor & <br>
    # nohup bluewhale mdrillui 1107 ../lib/adhoc-web-0.18-beta.jar ./ui & <br>
    启动完之后，查看/usr/local/mdrill-0.20.9/logs/里面的日志，检查是否有报错。 <br>
 <br>
3. 导入离线数据 <br>
    # hadoop fs -mkdir /group/tbads/p4pdata/hive_data/rpt/rpt_p4padhoc_product/dt=20140306 <br>
    # hadoop fs -put /usr/local/src/001.txt /group/tbads/p4pdata/hive_data/rpt/rpt_p4padhoc_product/dt=20140306/001.txt <br>
    # hadoop fs -cat /group/tbads/p4pdata/hive_data/rpt/rpt_p4padhoc_product/dt=20140306/001.txt          注：正常情况下的显示 <br>
    20140306        子落1   test@alipay.com P4P-客户 <br>
    20140306        子落2   test@alipay.com P4P-客户 <br>
    20140306        子落3   test@alipay.com P4P-客户 <br>
    20140306        子落4   test@alipay.com P4P-客户 <br>
 <br>
    # bluewhale mdrill create /usr/local/src/rpt_p4padhoc_product.sql       注：正常情况下的显示 <br>
    higo execute [create, /usr/local/src/rpt_p4padhoc_product.sql] <br>
 <br>
    <field name="thedate" type="string" indexed="true" stored="false"  omitTermFreqAndPositions="true" /> <br>
    <field name="name" type="string" indexed="true" stored="false"  omitTermFreqAndPositions="true" /> <br>
    <field name="email" type="string" indexed="true" stored="false"  omitTermFreqAndPositions="true" /> <br>
    <field name="is_p4pvip" type="string" indexed="true" stored="false"  omitTermFreqAndPositions="true" /> <br>
 <br>
    create succ at /group/tbdp-etao-adhoc/p4padhoc/tablelist/rpt_p4padhoc_product <br>
     <br>
    # bluewhale mdrill index rpt_p4padhoc_product /group/tbads/p4pdata/hive_data/rpt/rpt_p4padhoc_product 1 20140306 txt tab         注：正常情况下的显示 <br>
    higo execute [index, rpt_p4padhoc_product, /group/tbads/p4pdata/hive_data/rpt/rpt_p4padhoc_product, 1, 20140306, txt, tab] <br>
    11111111 vertify:>>>last>>>>>current>>partionV201301008@001@201403@1@1@-1950960726@20140307@20140306@176@1@20140307_141317_657@20140307_141317_657<<<< <br>
    22222  vertify:201403>>>partionV201301008@001@201403@1@1@-1950960726@20140307@20140306@176@1@20140307_141317_657@20140307_141317_657<<<< <br>
    333333 vertify:201403>>>partionV201301008@001@201403@1@1@-1950960726@20140307@20140306@176@1@20140307_141317_657@20140307_141317_657>>>partionV201301008@001@201403@1@1@-1950960726@20140307@20140306@176@1@20140307_141317_657@20140307_141317_657>>>><<<< <br>
    tmpjars:/usr/local/mdrill-0.20.9/lib/adhoc-solr-0.18-beta.jar,/usr/local/mdrill-0.20.9/lib/commons-httpclient-3.0.1.jar,/usr/local/mdrill-0.20.9/lib/commons-io-1.4.jar,/usr/local/mdrill-0.20.9/lib/slf4j-api-1.5.6.jar,/usr/local/mdrill-0.20.9/lib/adhoc-public-0.18-beta.jar,/usr/local/mdrill-0.20.9/lib/adhoc-wrapper-0.18-beta.jar@@@@@file:/usr/local/mdrill-0.20.9/lib/adhoc-solr-0.18-beta.jar,file:/usr/local/mdrill-0.20.9/lib/commons-httpclient-3.0.1.jar,file:/usr/local/mdrill-0.20.9/lib/commons-io-1.4.jar,file:/usr/local/mdrill-0.20.9/lib/slf4j-api-1.5.6.jar,file:/usr/local/mdrill-0.20.9/lib/adhoc-public-0.18-beta.jar,file:/usr/local/mdrill-0.20.9/lib/adhoc-wrapper-0.18-beta.jar <br>
    /group/tbads/p4pdata/hive_data/rpt/rpt_p4padhoc_product/*20140306*/* <br>
    output:/group/tbdp-etao-adhoc/p4padhoc/tablelist/rpt_p4padhoc_product/tmp/d93727c0-d54d-46b1-a9f7-8205a90089fb/201403@*p4padhoc/tablelist/rpt_p4padhoc_product/tmp*201403 <br>
    tmp:/group/tbdp-etao-adhoc/p4padhoc/tablelist/rpt_p4padhoc_product/tmp/d93727c0-d54d-46b1-a9f7-8205a90089fb/201403_smallIndex <br>
    thedate string true false <br>
    name string true false <br>
    email string true false <br>
    is_p4pvip string true false <br>
    higo_uuid tlong true true <br>
    14/03/07 14:13:59 INFO input.FileInputFormat: Total input paths to process : 1 <br>
    14/03/07 14:13:59 INFO mapred.JobClient: Running job: job_201403071409_0001 <br>
    14/03/07 14:14:00 INFO mapred.JobClient:  map 0% reduce 0% <br>
    14/03/07 14:14:11 INFO mapred.JobClient:  map 100% reduce 0% <br>
    14/03/07 14:14:26 INFO mapred.JobClient:  map 100% reduce 100% <br>
    ... 省略大部分 <br>
    14/03/07 14:14:58 INFO mapred.JobClient:     Map input records=1 <br>
    14/03/07 14:14:58 INFO mapred.JobClient:     Reduce shuffle bytes=0 <br>
    14/03/07 14:14:58 INFO mapred.JobClient:     Reduce output records=1 <br>
    14/03/07 14:14:58 INFO mapred.JobClient:     Spilled Records=2 <br>
    14/03/07 14:14:58 INFO mapred.JobClient:     Map output bytes=138 <br>
    14/03/07 14:14:58 INFO mapred.JobClient:     Combine input records=0 <br>
    14/03/07 14:14:58 INFO mapred.JobClient:     Map output records=1 <br>
    14/03/07 14:14:58 INFO mapred.JobClient:     Reduce input records=1 <br>
    44444 vertify:201403>>>partionV201301008@001@201403@1@1@-1950960726@20140307@20140306@176@1@20140307_141317_657@20140307_141317_657<<<partionV201301008@001@201403@1@1@-1950960726@20140307@20140306@176@1@20140307_141317_657@20140307_141317_657<<<< <br>
    11111111 vertify:>>>last>>>partionV201301008@001@201403@1@1@-1950960726@20140307@20140306@176@1@20140307_141317_657@20140307_141317_657>>current>>partionV201301008@001@201403@1@1@-1950960726@20140307@20140306@176@1@20140307_141317_657@20140307_141317_657<<<< <br>
 <br>
    # bluewhale mdrill table rpt_p4padhoc_product     注：正常情况下的显示 <br>
    higo execute [table, rpt_p4padhoc_product] <br>
    14/03/07 14:15:33 INFO imps.CuratorFrameworkImpl: Starting <br>
    14/03/07 14:15:33 INFO zookeeper.ZooKeeper: Client environment:zookeeper.version=3.4.5-1392090, built on 09/30/2012 17:52 GMT <br>
    14/03/07 14:15:33 INFO zookeeper.ZooKeeper: Client environment:host.name=master.chinaj.com <br>
    14/03/07 14:15:33 INFO zookeeper.ZooKeeper: Client environment:java.version=1.6.0_24 <br>
    ... 省略大部分 <br>
    14/03/07 14:15:33 INFO storm.StormSubmitter: Finished submitting topology: adhoc <br>
    start complete  <br>
 <br>
4. 测试 <br>
4.1 # service iptables stop <br>
 <br>
4.2 http://192.168.1.8:1107/mdrill.jsp <br>
海狗数据表 --> 能够看到rpt_p4padhoc_product和adhoc;点击rpt_p4padhoc_product监控的查看，可以看到 <br>
    进程数:2 <br>
    总记录数=5 <br>
    分区记录数： <br>
    201403=5 <br>
    =0 <br>
    起始分区每天记录数： <br>
    day:20140306@0=4 <br>
    起始分区每天有效shard数： <br>
    20140306@0=1 <br>
     <br>
4.3 http://192.168.1.8:1107/sql.jsp 点击提交查询，能够查出数据来，则说明安装已经大功告成！ <br>
