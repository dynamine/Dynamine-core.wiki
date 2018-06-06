Welcome to the Dynamine-core wiki!

This is where we plan to keep pertinent development information requiring more explanation than what is in the code.

### What is Dynamine?
Dynamine will be a tool to help people unlock the full potential of their machines to mine for different cryptocurrencies. When completed it will be an easily used and simply set up cryptocurrency mining. This will allow for people with less technological prowess to mine easily.

### Getting Started
Dynamine core is a Windows Service in C++ that is used to create a easy to use interface around cryptocurrency miners and their APIs provided by websockets or TCP connections. Currently to get started you need to pull the repository down and then use something like Visual Studio 2015 or higher to run it. CCMiner is included and other support for miners can be added fairly easily.

### Windows Service
All windows service code can be found in the services folder. This contains the Windows Service interface which houses all the logic for running a windows service while the MiningService holds the bulk of the logic for this application.
MSDN is the main documentation source for this all and is useful for extending any features.

### MiningService
This consists of a TCPServer that runs on port 4001 for all communication which spins off new threads for each connection that are kept alive as long as the daemon is told. The UI Communicates through these threads and then spins off other threads for starting a miner. After a miner is started or device information is retrieved it is stored in class variables miners_ and devices_ to be referenced at a later time. Everything is referenced by the resources that it is using currently denoted by the cuda integer of "0", "1", etc. Miner interfaces are done through tcp client sockets to get the hashrate but this can be extended to be used for a lot more.