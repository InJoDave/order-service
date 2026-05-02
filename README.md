# order-service

### DATABASE
* Service name : Order Service
* Port: 8083
* Database: order_db
* Purpose: Order management

### Health Check Endpoints

curl http://localhost:8083/actuator/health

### Docker Logs

docker-compose logs --tail=20 order-service
