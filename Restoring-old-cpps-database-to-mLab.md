```
mongorestore 
--db cpps-main {path-to-db-backup} 
--host {hostId}.mlab.com:{portId} 
--username {username} 
--password {password} 
--authenticationDatabase cpps-main

db.users.find().snapshot().forEach( 
  function(e) {  e.roles = [ e.status ];  db.users.save(e); } 
)
```