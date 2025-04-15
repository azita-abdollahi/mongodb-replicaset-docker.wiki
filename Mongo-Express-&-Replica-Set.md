# Mongo Express & Replica Set Support

Mongo Express supports replica sets via the `ME_CONFIG_MONGODB_URL` environment variable.

### 🔧 Example
```env
ME_CONFIG_MONGODB_URL=mongodb://user:pass@mongodb1:27017,mongodb2:27017,mongodb3:27017/?replicaSet=rs0
```
### Additional Config
```env
ME_CONFIG_MONGODB_ENABLE_ADMIN=true
ME_CONFIG_BASICAUTH_USERNAME=yourUser
ME_CONFIG_BASICAUTH_PASSWORD=yourPass
```

### Access

Open your browser to:
```arduino
http://localhost:8081
```
