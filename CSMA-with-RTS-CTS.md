CSMA with RTS/CTS is a MAC protocol that uses everything regular CSMA uses and adds 2 new messages on top: RTS and CTS. Before sending large packets senders transmit an RTS packet, if the receiver replies with a CTS packet Data transmission starts. Every node that hears RTS, CTS, or DATA packets refrains from sending packets until the sender's transmission is complete. Exactly how long to wait when an RTS, CTS, or DATA packet is sensed is in the NAV (Network allocation vector).

The MAC controller implemented from CSMA with RTS/CTS basically only uses 1 function, handle_frame, to decide on everything. from_top and from_bottom functions add messages to 2 different queues. Namely, framequeue for messages to be sent (From TOP) and received_framequeue for messages received (from BOTTOM).

Handle_frame has 3 major parts. It firsts checks if a message has been received If so it enters Receive Logic.

Receive Logic handles everything other than the initial frame. During any state, if a message is received handle_frame enters receive logic. First, it cancels the timer if it was running then it checks if the received message was for itself. If the message was not for that node it looks at the message type, for every message other than the ACK the controller enters a waiting state depending on the message type that is NAV(RTS), NAV(CTS), or NAV(DATA).

If the frame was for this controller it immediately sends the corresponding reply frame back to the sender and then sets the NAV timer for 1 slot time since it should get the reply by then.

The reason nodes except for the sender and receiver wait the full NAV time even if the channel is sensed idle for DIFS is because nodes in the AHC test setup cannot reliably hear one another. In an RTS/CTS exchange, some nodes only hear RTS while others only hear the CTS, so they always wait the entire time. The sender and receiver do not wait the full amount, instead, they wait 1 slot time. For example; a node sends an RTS, the receiver hears and sends CTS back but a third node is quite likely to miss one or both messages in the USRP setup. Hence, the third node will most likely collide his RTS with the sender's DATA, even if there is no collision if the sender hears RTS it will go into the Blocked state.

If the NAV timer expires or ACK is received controller moves to the contention state and does an exponential backoff. If a message is not received during this time controller state becomes idle. If a message is received we go into the receive logic as described above.

![RTS_CTS_flowchart_receive](https://user-images.githubusercontent.com/80825222/174429519-0f5ab5d8-7b7f-4c2f-ae84-cbf95809e81b.png)

If a message is not received handle_frame checks if the state is "Contention". In contention, handle_frame does an exponential back-off and sets the state as "Blocked" for its duration.

If there are no frames received and the state is "Idle" handle_frame enters Send Logic.

In Send Logic handle_frame first checks if the channel is idle for the DIFS (Inter Frame Spacing) amount of time. If the channel is not idle controller does exponential backoff and increases the backoff counter. The backoff counter cannot exceed a set maximum value.

If the channel is idle controller checks the size of the payload message. If the payload is greater than a threshold RTS message is sent otherwise directly the DATA message is sent. One thing to note here is that MAC frames encapsulate the upper layer packets and the packet to be sent is only present in the DATA frame. All the other frames only contain the bare minimum information, that is destination address, source address, and message type.
![RTS_CTS_flowchart_send](https://user-images.githubusercontent.com/80825222/174429714-23e064a1-9e71-496d-be88-63f6ba5e237f.png)

In addition to all this, a re-transmission method is in place. Every frame has a set amount chances of being sent. If the re-transmission count reaches maximum without receiving an ACK, the frame is dropped.

The controller continuously calls the handle_frame function by registering it as a new Event type and queuing this event while exiting handle_frame.

Every parameter except for DIFS is configurable with the "MacCsmaRTS\_CTS\_ConfigurationParameters" class as in the regular CSMA. This class contains

* Slot time
* NAV(RTS)
* NAV(CTS)
* NAV(DATA)
* message threshold
* CCA threshold for CSMA

These parameters are used in the initialization of the MAC layer, they do not change in the runtime.

Of course, these are not the only parameters. Notably, there are:
* Max retry count for messages
* Contention backoff exponent
* Initial Backoff exponent
* Max Backoff exponent

These parameters are not included in the configuration class but they are soft-coded so they can easily be added.