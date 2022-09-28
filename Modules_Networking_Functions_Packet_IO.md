<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_net_packet_get_data

  Copies the contents of last received packet to the given buffer. Data is copied to the start of the buffer (position remains unaffected), meaning that if you reuse the same buffer, you should &quot;rewind&quot; it prior to reading.

> **:information_source: NOTE**
>
> If the buffer is not big enough to fit data, it will be resized automatically (the buffer needs to be created using the using the `buffer_grow` type).

<br>

**Syntax:**

```gml
steam_net_packet_get_data(buffer)
```

|Argument|Type|Description|
|----|----|----|
|buffer|real|The buffer to write the incoming data to.|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
while (steam_net_packet_receive())
{
    steam_net_packet_get_data(inbuf);
    buffer_seek(inbuf, buffer_seek_start, 0);
    switch (buffer_read(inbuf, buffer_u8))
    {
        case 1: show_debug_message("packet ID 1"); break;
        case 2: show_debug_message("packet ID 2"); break;
        default: show_debug_message("unknown packet"); break;
    }
}
```
  The code above will check for an incoming packet and get its data into a buffer (resizing if necessary) and reads from it.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_net_packet_get_sender_id

  Returns Steam ID of the user that sent the last received packet.
  Can be used in conjunction with [steam_net_packet_send](#steam_net_packet_send) to send something back and for just telling the senders apart.

<br>

**Syntax:**

```gml
steam_net_packet_get_sender_id();
```

<br>

**Returns:**

```gml
int64
```

<br>

**Example:**

```gml
while(steam_net_packet_receive())
{
    var sender = steam_net_packet_get_sender_id();

    buffer_seek(outbuf, buffer_seek_start, 0);
    buffer_write(outbuf, buffer_u8, test_network_packet.ping);

    steam_net_packet_send(sender, outbuf);
}

```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_net_packet_get_size

  Returns the size of last received packet, in bytes.

<br>

**Syntax:**

```gml
steam_net_packet_get_size();
```

<br>

**Returns:**

```gml
real
```

<br>

**Example:**

```gml
while (steam_net_packet_receive())
{
    var size = steam_net_packet_size();
    show_debug_message("Received " + string(size) + " bytes.");
}
```
  The code above will display the size of each incoming packet.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_net_packet_receive

  Attempts to get the next packet from Steam API and returns whether successfully done so.
  Other <tt>steam_net_</tt> functions can then be used to get packet information/contents.

<br>

**Syntax:**

```gml
steam_net_packet_receive();
```

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
while (steam_net_packet_receive())
{
    // process the received packet
}
```
  The code above will attempt to get the next packet from Steam API, would be used every step while in lobby or with less frequency otherwise.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_net_packet_send

  Sends a packet to the given endpoint, returns whether successful (as opposed to incorrect arguments/invalid ID). If no packet type is passed in then default value will be used, the default value can be set using the [steam_net_packet_set_type](#steam_net_packet_set_type) function. Returns whether or not the packet was successfully sent.

<br>

**Syntax:**

```gml
steam_net_packet_send(user_id, buffer, size, packet_type)
```

|Argument|Type|Description|
|----|----|----|
|**user_id**|int64|The target user to send the packet to|
|**buffer**|real|Buffer that contains the raw byte array for the packet data to send|
|size|real|The size of data to send (default -1, sends the entire buffer) :eight_pointed_black_star: OPTIONAL|
|packet_type|[PacketType](../wiki/../wiki/Constants#PacketType)|The type of packet to be used :eight_pointed_black_star: OPTIONAL|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
var buf = buffer_create(16, buffer_grow, 1);
buffer_write(buf, buffer_string, "Hello!");
steam_net_packet_send(steam_id, buf, -1);
buffer_delete(buff);
```
  The code sample will create a buffer and write to it, sending the total length of it to the given `steam_id`, the buffer is then deleted.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# steam_net_packet_set_type

  Set the default connection protocol used when sending the data packets (using the [steam_net_packet_send](#steam_net_packet_send) function). Returns whether or not the default protocol was successfully set.

<br>

**Syntax:**

```gml
steam_net_packet_set_type(protocol);
```

|Argument|Type|Description|
|----|----|----|
|protocol|[PacketType](../wiki/../wiki/Constants#PacketType)|The default connection protocol to be used|

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
steam_net_packet_set_type(steam_net_packet_type_reliable)
```
  The above code will set the current connection to use the `steam_net_packet_type_reliable` protocol to send data packages.


<br><br>

---