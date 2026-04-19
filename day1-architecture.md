Customer --> React frontend --> Express backend --> Daraja API --> Customer's phone
                                                 <--  callback  <-- Daraj

Why Daraja calls your server and not the other way around:
I think it so that the backend has no way to know when the customer finishes enering their pin which might takes a few seconds or even minutes and we can't keep a connection open that long, so Daraja comes in, it waits and them sends back the result once it is ready.



Why you need ngrok (or a real server) for the callback:
ngrok is needed because daraja is on the internet and can't access my localhost (localhost:5000 does not exist to them). Ngrok creates a public link so Daraj can send callbacks to my local server



What would happen if you lost the callback (hint: the customer would be charged but you would not know)
Badly: the system does not record the transaction- so my system thinks payment failed, and we have to fix that manually later
