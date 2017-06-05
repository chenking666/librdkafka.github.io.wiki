代码中的调用顺序依次是：

客户端produer->outq_len()  

---->
rdkafkacpp_int.h文件中451行： `int outq_len () { return rd_kafka_outq_len(rk_); };`

---->
rdkafka.c文件中的2469行：
`int rd_kafka_outq_len (rd_kafka_t *rk) {`
	`return rd_kafka_curr_msgs_cnt(rk) + rd_kafka_q_len(rk->rk_rep);`
`}`

返回的是队列中未发送的消息数 与 已被broker确认的消息数!

http://docs.confluent.io/2.0.0/clients/librdkafka/rdkafka_8h.html#ad4b3b7659cf9a79d3353810d6b625bb7

![aa](file:///C:/Users/admin/Desktop/QQ%E6%88%AA%E5%9B%BE20170605182226.png)![aa](file:///C:/Users/admin/Desktop/QQ%E6%88%AA%E5%9B%BE20170605182226.png)![aa](file:///C:/Users/admin/Desktop/QQ%E6%88%AA%E5%9B%BE20170605182226.png)![aa](file:///C:/Users/admin/Desktop/QQ%E6%88%AA%E5%9B%BE20170605182226.png)![aa](http://cdj5426.lofter.com/post/39cbff_4f80987)![aa](http://cdj5426.lofter.com/post/39cbff_4f80987)![aa](http://cdj5426.lofter.com/post/39cbff_4f80987)![](http://cdj5426.lofter.com/post/39cbff_4f80987)![](http://cdj5426.lofter.com/post/39cbff_4f80987)![](http://cdj5426.lofter.com/post/39cbff_4f80987)![](http://cdj5426.lofter.com/post/39cbff_4f80987)