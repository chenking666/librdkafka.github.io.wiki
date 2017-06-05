
# 注意： 投递回调使用的还是一个进程中的kafka句柄线程rd_kafka_t，即向broker发送消息的主线程rd_kafka_t  *rd_kafka_new

        
 /**
 * rd_kafka_poll() (and similar) op callback handler.
 * Will either call registered callback depending on cb_type and op type
 * or return op to application, if applicable (e.g., fetch message).
 *
 * Returns 1 if op was handled, else 0.
 *
 * Locality: application thread
 */
int rd_kafka_poll_cb (rd_kafka_t *rk, rd_kafka_op_t *rko,
                      int cb_type, void *opaque) { ... } 