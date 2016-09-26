目前oneproxy-monitor支持两种多复用io操作方法，分别是select 和 epoll。在Linux下面针对epoll方式进行了压测，在我们的环境上面能够压测到35Wtps。下面来介绍下具体压测的情况：
## 1. 部署情况
