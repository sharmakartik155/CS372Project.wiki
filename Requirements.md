# Functional
## Documents
### Saving  
A document is always uploaded to the SQL server and stored with a maximum of 64KB of TEXT. A doc is accessed by decoding the JSON representation of the doc. Documents will not have any saved prefereneces (themes and scale) because documents are uploaded to the SQL database as TEXT ONLY. A document that is being editted will be saved every 5 seconds (this may change) to the database. Those viewing a doc that is being editted will see updates to the doc every 5 seconds (may also change). This is our pseudo-real-time propety, a timed asynchronous upload and retrieval of the document from the SQL database. Documents can also be manually saved via a button.

### Restoring
Users can do a manual restore of a document.

### Locking
Only one person has access to editting a doc at one time. Users can request editting control.

### Access
Users can set permissions to their document in the same way one would set permissions in UNIX. This is an octal code that gives read, write and execute permissions for the user, group and other. 

# Non-functional
## Themes