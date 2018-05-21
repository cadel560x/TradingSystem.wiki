Although this application is not intended to interact with end users, it has a simple client interface for
test purposes.  
[[images/SimpleClientWebUI.png|ALT Simple Client Web User Interface]]  
It consists of two main sections. On the right a condensed view of the [Orders](http://52.14.115.233:8080/orders-log.html) and [Matches](http://52.14.115.233:8080/matches-log.html) logs. These help to verify the process of the requests, orders and matches.  
To the left there is a web form in various input controls, that apprear or desappear depending on the type
of order to submit. All inputs are required for proper operation.  
The userId and stockTag inputs have drop down boxes with provisioned mock values. The price and stop price inputs accept float numbers and the volume input accepts integer values. The expiration time values expect timestamps defined by the ISO8601 standard.  
The Results text area displays the outcome of the request and order process.