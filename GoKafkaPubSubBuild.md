# 创建 Kafka 订阅发布实例

这里用到了两个重要的包：
* [github.com/Shopify/sarama](https://github.com/Shopify/sarama)
* [github.com/bsm/sarama-cluster](https://github.com/bsm/sarama-cluster)

为什么有了 sarama 还要使用 sarama-cluster ? 

由于本项目实例使用到了 kafka consumer group 的特性，sarama 本身并不支持消费组，

而作为 sarama 的扩展，sarama-cluster 能够有效支持消费组；

本项目采用的是一个发布者（produce）节点、两个消费者（consume）节点（同属一个消费组）的 docker compose 编排配置；

* produce dockerfile 配置文件见：[src/produce/dockerfile](https://github.com/ErikJiang/kafka_cluster_example/blob/master/src/produce/dockerfile)
* consume dockerfile 配置文件见：[src/consume/dockerfile](https://github.com/ErikJiang/kafka_cluster_example/blob/master/src/consume/dockerfile)
* docker-compose 编排配置文件见：[src/docker-compose.yml](https://github.com/ErikJiang/kafka_cluster_example/blob/master/src/docker-compose.yml)

## 关于发布的实现

``` go
// action 创建 Kafka 生产者
func action(c *cli.Context) error {

        ...

        config := sarama.NewConfig()

	config.Producer.RequiredAcks = sarama.WaitForAll

	config.Producer.Partitioner = sarama.NewRandomPartitioner

	config.Producer.Return.Successes = true

	config.Producer.Return.Errors = true

	config.Version = sarama.V2_1_0_0

	log.Info().Msg("start make topic")
	err := createTopic(config, brokerUrls[0], topic)
	if err != nil {
		log.Error().Msgf("%v", err)
		return err
	}

	log.Info().Msg("start make producer")
        // 创建异步的生产者
	producer, err := sarama.NewAsyncProducer(brokerUrls, config)
	if err != nil {
		log.Error().Msgf("%v", err)
		return err
	}
	defer producer.AsyncClose()

        errChan := make(chan error, 1)
	go func(p sarama.AsyncProducer) {
		errChan <- httpServer(p, topic, listenAddr)
	}(producer)
        
        ...

}

// createTopic 创建 Topic 主题
func createTopic(config *sarama.Config, brokerURL, topicName string) error {
	broker := sarama.NewBroker(brokerURL)
	broker.Open(config)
	yes, err := broker.Connected()
	if err != nil {
		log.Error().Msgf("broker connect fail, %v", err)
		return err
	}
	log.Debug().Msgf("broker connect status: %v", yes)

	topicDetail := &sarama.TopicDetail{
		NumPartitions:     2,
		ReplicationFactor: 1,
		ConfigEntries:     make(map[string]*string),
	}

	topicDetails := make(map[string]*sarama.TopicDetail)
	topicDetails[topicName] = topicDetail

	request := sarama.CreateTopicsRequest{
		Timeout:      time.Second * 15,
		TopicDetails: topicDetails,
	}

	response, err := broker.CreateTopics(&request)
	if err != nil {
		log.Error().Msgf("create topics fail, %v", err)
		return err
	}
	log.Debug().Msgf("response length: %d", len(response.TopicErrors))
	for key, val := range response.TopicErrors {
		log.Debug().Msgf("Key is %s", key)
		log.Debug().Msgf("Val is %#v", val.Err.Error())
		log.Debug().Msgf("ValMsg is %#v", val.ErrMsg)
	}
	log.Info().Msgf("create topics response: %v", response)
	broker.Close()
	return nil
}

// httpServer 向 kafka 发布消息
func httpServer(producer sarama.AsyncProducer, topicName, listenAddr string) error {
	gin.SetMode(gin.ReleaseMode)

	router := gin.New()
	router.POST("/api/v1/data", func(ctx *gin.Context) {
		parent := context.Background()
		defer parent.Done()

		...

		// send message to kafka
		msg := &sarama.ProducerMessage{
			Topic:     topicName,
			Key:       sarama.StringEncoder(MakeSha1(form.Text)),
			Value:     sarama.ByteEncoder(formInBytes),
			Timestamp: time.Now(),
		}
		producer.Input() <- msg

                ...

	})
	return router.Run(listenAddr)
}
```

## 关于订阅的实现



## Docker 服务编排



