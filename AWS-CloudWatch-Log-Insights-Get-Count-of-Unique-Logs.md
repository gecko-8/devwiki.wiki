[Up](https://github.com/gecko-8/devwiki/wiki/AWS-CloudWatch-Log-Insights)

You can use the "| dedup <field name>" filter.

For example, to get the unique message_ids in a list of logs with NullReferenceException in the @message field:  
```
fields message_id, @message 
| filter @message LIKE /NullReferenceException/ 
| sort @timestamp asc 
| dedup message_id
```