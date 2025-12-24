Unfortunately there is very little space available in the C116, so the board must be built in a special way, in order to fit into this machine.

Essentially two changes are necessary:
- The 4464 DRAM chips must be soldered directly to the board, without sockets. Make sure to use known-good chips.
- Spare cut resistors legs must be used rather than male pin headers: for proper sizing, use a spare DIP socket, insert the wires through the board into the socket until it does not go any further and solder it off:
<img width="1600" height="783" alt="image" src="https://github.com/user-attachments/assets/6abf007f-59e2-40d7-b9b0-7a6138135e96" />

This shows that quite some vertical space can be saved this way:
<img width="1600" height="476" alt="image" src="https://github.com/user-attachments/assets/3eca6c90-56a3-40e6-be50-ae40f56bb4a2" />

(_Thanks to [text](https://www.forum64.de/index.php?thread/52749-heute-so-gebastelt/&postID=2370928#post2370928) user manfred.moser!_)