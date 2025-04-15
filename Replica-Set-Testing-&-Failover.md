# Replica Set Testing & Failover

---

## ✅ Write to Primary
```bash
docker exec -it mongodb1 mongosh -u root -p yourpass --eval '
use testdb;
db.test.insertOne({ message: "Hello from Primary" });
```
## 🔍 Read from Secondary
```bash
docker exec -it mongodb2 mongosh -u root -p yourpass --eval '
rs.secondaryOk();
use testdb;
db.test.find().pretty();
'
```

## 🔁 Simulate Failover
```bash
docker stop mongodb1
```
Check if `mongodb2` or `mongodb3` becomes the new primary.
## 🔎 Check Replica Set State
```bash
docker exec -it mongodb2 mongosh -u root -p yourpass --eval "rs.status()"
```