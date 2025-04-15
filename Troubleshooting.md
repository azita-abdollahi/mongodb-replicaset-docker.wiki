# Troubleshooting

Common issues and solutions.

---

## ❗ MongoServerError: already initialized
This error means the replica set is already configured. You can verify with:
```bash
rs.status()
```
## 🔄 No Primary Elected

    Ensure all nodes are reachable over the network

    Check logs: docker logs mongodbX

## ❌ Healthcheck fails

    Wait a bit longer for all services to initialize

    Inspect logs:
```bash
docker logs mongodb1
```
## 🔧 Helpful Commands
Replica Set Status
```bash
docker exec -it mongodb1 mongosh --eval "rs.status()"
```
Replica Set Configuration
```bash
docker exec -it mongodb1 mongosh --eval "rs.conf()"
```
MongoDB Shell
```bash
docker exec -it mongodb1 mongosh -u root -p yourpass
```

---


