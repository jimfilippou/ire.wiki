# Welcome to the ire wiki!

You can create the ire index with the following command assuming you have a local docker instance

```bash
curl -XPUT 'http://localhost:9200/ire' -H 'Content-Type: application/json' -d '{}' 
```