# Welcome to the docker-elk-fortinet wiki!
## Convert Sent and Receive bytes to mb and kb:
Create scripted fields with below scripts,
* recieved_mb --> doc['bytes_recieved'].value/1048576
* sent_mb     --> doc['bytes_sent'].value/1048576
* recieved_kb --> doc['bytes_recieved'].value/1024
* sent_kb     --> doc['bytes_sent'].value/1024

## Upload existing dashboards and searches,
