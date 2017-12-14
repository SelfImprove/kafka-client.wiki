### 1. 创建topic
```shell
// 创建topic test
bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 3 --partitions 3 --topic test
```
### 2. 查看topic状况
```shell
bin/kafka-topics.sh --zookeeper localhost:2181 --topic test --describe

# 输出
Topic:test	PartitionCount:3	ReplicationFactor:3	Configs:
Topic: test	Partition: 0	Leader: 0	Replicas: 0,2,1	Isr: 0,2,1
Topic: test	Partition: 1	Leader: 1	Replicas: 1,0,2	Isr: 1,0,2
Topic: test	Partition: 2	Leader: 2	Replicas: 2,1,0	Isr: 2,1,0
```
### 3. 修改topic信息
```shell
// 将test分区数改为5
bin/kafka-topics.sh --zookeeper localhost:2181 --topic test --alter --partitions 5
```
注意: 分区数只可增加,不可减小.否则会报如下类似错误!
```text
Error while executing topic command : The number of partitions for a topic can only be increased. Topic test currently has 5 partitions, 3 would not be an increase.
[2017-12-14 10:57:35,397] ERROR org.apache.kafka.common.errors.InvalidPartitionsException: The number of partitions for a topic can only be increased. Topic test currently has 5 partitions, 3 would not be an increase.
 (kafka.admin.TopicCommand$)
```


