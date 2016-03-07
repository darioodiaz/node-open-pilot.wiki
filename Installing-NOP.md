# Installing NOP

## You must have:
* Node/io JS

1. Inside software open a command line or shell
2. Type `npm install`

# Using NOP

1. Turn on your bluetooth device
2. Pair your bluetooth with your drone's BT
3. Type `node nop-server.js BLUETOOTH_PORT_NAME`, where BLUETOOTH_PORT_NAME is the COM port of the paired connection
4. When you see "Server ON in port 3000" on the console there is all ready :)
5. Open [http://localhost:3000/ui](http://localhost:3000/ui) in a browse and start playing :)

# NOTE: 
NOP use port 3000 for webserver, if you are using this port type `node nop-server.js BLUETOOTH_PORT_NAME -p NEW_PORT` where NEW_PORT is your dessired port.

If you have any question or issue, find it in the FAQ setion or make me an issue with th format 'ISSUE - your issue'