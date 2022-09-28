<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Packet Type

  These constants specify the type of a steam packet and should be used with the function [steam_net_packet_set_type](../wiki/Functions/Packet_IO#steam_net_packet_set_type).

|Packet Type Constant|Description|
|----|----|
|`steam_net_packet_type_unreliable`|Equivalent to UDP the data may or may not be delivered, will not be resent automatically.|
|`steam_net_packet_type_unreliable_nodelay`|Similar to "unreliable" type, but always sent instantly (as soon as function is called). Intended for things like streaming voice data, where you want lowest latency possible and only care about the current data.|
|`steam_net_packet_type_reliable`|Equivalent to TCP, the data is warranted to be delivered in order and intact.|
|`steam_net_packet_type_reliable_buffer`|Similar to "reliable" type, but utilizes [Nagle's algorithm](https://en.wikipedia.org/wiki/Nagle's_algorithm) to reduce the number of packets at cost of potential delay while the data accumulates until the sending threshold.|


<br><br>

---