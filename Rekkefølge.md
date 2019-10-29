||GameDataReceiver

||DispatcherThread #
1. Deserialize data
2. Get current playerstate of executing player from mastergamestate
3. Update playerstate with cmd from executing player

run new thread

||MasterGameStateUpdater
1. Put projectiles from playerstate of executing player to a list in mastergamestate
2. Update the state of all projectiles in mastergamestate
3. Remove all projectiles from playerstate executing player
4. Set direction and speed on all projectiles in mastegamestate
5. Check for collions on all projectiles in mastergamestate


||GameDataSender#
1. create new datagrampacket
2. send it to given connection
3. after sending is complete, increment updatedCount
4. clear all projectiles from mastergamestate if all connections have received one packet each

