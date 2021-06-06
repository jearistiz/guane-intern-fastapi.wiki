# Relevant external resources

## General

* [FastAPI documentation](https://fastapi.tiangolo.com/)
* [@tiangolo](https://github.com/tiangolo/)'s [Full stack FastAPI PostgreSQL github repository](https://github.com/tiangolo/full-stack-fastapi-postgresql)

## Celery

* [**Asynchronous Tasks with FastAPI and Celery** by Michael Herman](https://testdriven.io/blog/fastapi-and-celery/)
* [**Setting up a task queue using celery and rabbitmq** by Krishna Kumar Dey](https://medium.com/@krishnadey30/setting-up-a-task-queue-using-celery-and-rabbitmq-e73f8fd15de0)
* Although it consumes more resources it is recommended to run Celery with RabbitMQ (instead of Redis) as the backend due to Redis' memory leak problems. See [this reddit discussion](https://www.reddit.com/r/FastAPI/comments/nshn5b/fastapipostgresqlceleryrabbitmqredis_backend_with/h0ox9r1/?utm_source=reddit&utm_medium=web2x&context=3).
    * Note: I'm no expert in this Celry stuff but provide this info here for you to take it into account. At this point I'm not aware of its veracity but I take recommendations seriously.