# FastRPC protocol specification

## The FastRPC protocol 4.0 extension specification

FastRPC protocol revision 4.0 changes the DateTime type, removes the deprecated integer types and tightens the rules for decoders. All other types are encoded exactly as in revision 3.0. In the following text, "reject" means that the decoder must fail with an error and must not return any value of the message.

### Changelog

Wire format changes (against revision 3.0):

* DateTime carries only the zone and the zigzag encoded timestamp, 3 - 10 octets instead of 15. The broken-down fields are gone.
* Integer8 positive (```00111```) and Integer8 negative (```01000```) are removed; ```00001``` (zigzag) is the only Integer.
* Every "should" becomes "must"; the decoder behaviour on malformed data is specified.

Specification changes (describe the existing behaviour, valid for all revisions):

* FRPS data streams are documented.
* Version negotiation rules are specified; advertising of the supported versions is proposed.
* The DateTime zone sign of revisions 1.0 - 3.0 is corrected (quarter-hours west of UTC).
* Little endian octet order is stated for all multioctet numbers; typos are fixed.

### Removed types

Decoders must reject the Integer8 positive (```00111```) and Integer8 negative (```01000```) types in a revision 4.0 message. Their type codes are reserved.

### DateTime

The DateTime of revisions 1.0 - 3.0 carries the same instant twice: as the unix timestamp and as the broken-down local time fields (year, month, day, hour, min, sec, week day). The broken-down fields are fully determined by the timestamp and the zone, so they waste 5 octets per value, and nothing says which part wins when the two disagree. Revision 4.0 transfers the timestamp and the zone only.

| 00101 | NLEN (3 bits) | zone (8b) | _unix timestamp (zigzag encoded signed integer, NLEN + 1 octets)_ |
|---|---|---|---|

The overall length is NLEN + 3 octets (3 - 10), including the octet with the type info. Dates of the current era take 6 octets (15 octets in revision 3.0).

The Additional type info is NLEN (it was always ```000``` in revisions 1.0 - 3.0). The type octet alone therefore does not tell the DateTime layout; decoders select the layout by the protocol version of the message.

* **unix timestamp** is the number of seconds since the Epoch (1970-Jan-01 00:00:00 UTC), a signed 64bit integer stored in zigzag encoding (see revision 3.0 Integer) in little endian octet order with all the zero octets starting from MSB cut off. Encoders should use the minimal NLEN, decoders must accept any NLEN. Every value is valid, there is no "invalid" value (revisions 1.0 - 2.x used -1 for that). Leap seconds are not represented.
* **zone** is a signed 8bit integer (two's complement) - the offset of the local time in quarter-hours **west** of UTC (the sign convention of POSIX ```timezone```, as implemented by all known FastRPC libraries). Valid values are ```-56``` (UTC+14:00) to ```+48``` (UTC-12:00). Decoders must reject other values as a malformed message.

The local time of the value is:

```
local = timestamp - zone * 15 * 60
```

Receivers that need the broken-down fields compute them from ```local``` in the proleptic Gregorian calendar, without any timezone database (the zone is a fixed offset, not a region; DST is already applied by the sender).

A decoder whose native date type cannot hold the received value (e.g. Python ```datetime``` covers years 1 - 9999, JavaScript ```Date``` covers ±8.64e15 ms) must fail with an error; it must not clamp or wrap the value.

Binary octet order (NLEN = 3):

| 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 0010&nbsp;1011 | ZZZZ&nbsp;ZZZZ | UUUU&nbsp;UUUU | UUUU&nbsp;UUUU | UUUU&nbsp;UUUU | UUUU&nbsp;UUUU |

Legend:

 * Z - zone
 * U - zigzag encoded unix timestamp, least significant octet first

Examples:

| Value | timestamp | zone | Octets |
|---|---|---|---|
| 2026-10-05 10:00:00 +02:00 | 1791187200 | -8 | ```2B F8 00 B2 86 D5``` |
| 1969-07-20 20:17:40 +00:00 | -14182940 | 0 | ```2B 00 37 D4 B0 01``` |
| 1600-01-01 00:00:00 +00:00 | -11676096000 | 0 | ```2C 00 FF 2B E6 6F 05``` |

### Data streams

A message sent with HTTP ```Content-Type: application/x-frps``` (FRPS) may carry raw data chunks besides the values. A message sent with ```Content-Type: application/x-frpc``` must not contain them, and decoders must reject the chunk and the end of stream types there.

Data chunk:

| 00000 | LLEN (3 bits) | _data-size (2, 4 or 8 octets)_ | _data (data-size octets)_ |
|---|---|---|---|

LLEN ```001```, ```010``` and ```011``` mean a data-size field of 2, 4 and 8 octets, stored in little endian octet order. Decoders must reject LLEN ```100``` - ```111``` and data-size 0.

End of stream:

| 00000 | 000 |
|---|---|

Rules:

* A data chunk may appear at any place where a type octet of a value is expected (method parameter, array item, struct member value, method response value) and after the last value of the message. It must not appear in place of a struct member name.
* The data of all chunks of a message form one byte stream, in the order of the chunks. It is independent of the values the chunks are interleaved with.
* The end of stream is optional; the end of the HTTP body ends the message as well. Decoders must reject any data after the end of stream.
* A Fault (```01111 000``` + Integer + String) may appear in place of any value of an FRPS message. It aborts the message: the decoder reports the fault, and must reject any data after it.

Data streams are not new in revision 4.0; implementations use the same encoding with revisions 1.0 - 3.0.

### Strictness

Decoders must reject a revision 4.0 message when:

* The additional type info is not zero where the type does not use it (Double, Null, Method call, Method response, Fault response).
* Boolean has additional type info other than ```000``` or ```001```.
* A struct member name or method name is empty (name-size 0).
* A Method response contains other than exactly one value (data chunks aside).
* A Fault response is not followed by exactly an Integer and a String, or any data follows them.
* A length, count or data-size points past the end of the message (the message is truncated).
* Any unknown or reserved type code is found.

Encoders must not produce such messages. Encoders should use the minimal NLEN for integers, lengths and counts; decoders must accept any NLEN.

Encoders must send Strings, struct member names and method names as valid UTF-8. Decoders are not required to validate it; they may pass the octets through as they are, or reject the message.

Encoders must not send the same member name twice in one struct. A decoder receiving it must not reject the message; the last member with that name wins.

### Protocol version negotiation

The protocol version is carried in the header of every message (```0xCA 0x11 0x04 0x00``` for revision 4.0).

* Decoders must reject messages with a protocol version they do not know; they must not fall back to the layout of another revision.
* A server supporting revision 4.0 must still accept requests of revisions 1.0 - 3.0 and must respond in the major revision of the request.
* Clients send revision 4.0 only when explicitly configured to do so (as with revision 3.0), since older servers reject unknown protocol versions.

Note (not part of the wire format): clients cannot find out which revisions a server supports, so each upgrade needs every client configured. Servers should advertise the supported revisions in an HTTP response header, e.g. ```X-FastRPC-Versions: 2.1, 3.0, 4.0``` (the header name is a proposal). A client may then use the highest revision supported by both sides for its following calls, while the first call uses the configured (or default) revision.

### Interoperability with older revisions

Implementations converting a DateTime between revisions (e.g. a proxy, or an application that received the value in one revision and sends it in another) follow these rules:

* **From 1.0 - 3.0 to 4.0:** take the unix timestamp and the zone, ignore the broken-down fields. If the unix timestamp is -1 in a 1.0 - 2.x message, compute the timestamp from the broken-down fields and the zone instead.
* **From 4.0 to 1.0 - 3.0:** compute the broken-down fields from the timestamp and the zone. Encoders must fail for years outside 1600 - 3647, which the old layout cannot hold. In revisions 1.0 - 2.x, the unix timestamp is set to -1 when it does not fit 32 bits.

## The FastRPC protocol 3.0 extension specification

FastRPC protocol revision 3.0 introduces two changes to the protocol - integer unification and timestamp field enlargement in DateTime type.

The integer value is unified again under the originally used type ```00001b```, but uses zig-zag encoding for the value to avoid long octet streams for negative values. The Integer8 types are deprecated, still handled, but should not be present in the stream.

ZigZag encoding uses LSB for sign storage, the value of the signed integer is shifted left by one bit, and bitwise negated in case of negative integers.

| Value | Encoded Value |
|---|---|
| 0 | 0 |
| 1 | 2 |
| -1 | 1 |
| 2 | 4 |
| -2 | 3 |
| 3 | 6 |
| -3 | 5 |
| ... | ... |

### Integer

| 00001 | NLEN | _data (zigzag encoded signed integer, NLEN + 1 octets)_ |
|---|---|---|

### DateTime
DateTime field now contains full 64bit timestamp in place of the original 32bit timestamp. The overall length of the data part is now 14 octets, plus one octet containing the type info.

| 00101 | 000 | zone (8b) | unix timestamp (64b) | week day (3b) | sec (6b) | min (6b) | hour (5b) | day (5b) | month (4b) | year (11b) |
|---|---|---|---|---|---|---|---|---|---|---|


## The FastRPC protocol 2.x extension specification

FastRPC 2.0 uses two new integer types (Integer8 positive and Integer8 negative) instead old integer.

The main change, compared to protocol 1.0, is the use of Add field to encode integer size - Integer values (integer data type and size of multioctet types) are encoded in ```1 - 8``` octets and the additional type info (```000 - 111``` [```0-7```]) says the number of octets used (```1 - 8```), as depicted here:

|Type: 5 bits | NLEN (3 bits) | _LEN (NLEN+1 octets)_ |
|---|---|---|

LEN is stored as an integer with all the zero bytes starting from MSB being cut off. 

Example: number ```256``` is stored as ```0x39 0x00 0x01``` in stream.

### Integer8 positive

| 00111 | NLEN (3 bits) | _data (NLEN+1 octets)_ |
|---|---|---|

Absolute integer value stored in little endian convention. Additional type info says how much octets follows (1 - 8).

### Integer8 negative

| 01000 | NLEN (3 bits) | _data (NLEN+1 octets)_ |
|---|---|---|

Absolute integer value stored in little endian convention. Additional type info says how much octets follows (1 - 8).

### String

| 00100 | NLEN (3 bits) | _data-size (NLEN+1 octets)_ | _data (data-size octets)_ |
|---|---|---|---|

UTF-8 encoded not null terminated strings without any escaping. Additional info specifies length of data-size field.

### Binary

| 00110 | NLEN (3 bits) | _data-size (NLEN+1 octets)_ | _data (data-size octets)_ |
|---|---|---|---|

Binary data are sent as they are. Exact number of octets is stored data-size field. No encoding is used. This type maps to Base64 data type of XML-RPC.

### Null

|01100 | 000|
|---|---|

Null data type, carrying no value.

Note: Null was added in protocol revision 2.1 and does not work with protocol v. 2.0

### Struct

| 01010 | NLEN (3 bits) | _num-members (NLEN+1 octets)_ |
|---|---|---|


Followed by ```num-members``` times:

| _name-size (1 octet)_ | _name (1-255 octets)_ | VALUE |
|---|---|---|
Member name is encoded in the UTF-8 encoding.

### Array

| 01011 | NLEN (3 bits) | _num-items (NLEN+1 octets)_ |
|---|---|---|

Followed by ```num-items``` times ```VALUE```


## The FastRPC protocol 1.0 specification

FastRPC uses 8 data types: 6 scalar (integer, boolean, double, string, date and binary) and 2 structured (struct and array). It also has 3 non-data types (method call, method response and fault response). These types precisely mirror XML-RPC'2 data types.

Every (non-)data type begins with just one octet. This octet identifies the type and also can hold some additional type info and it can even hold the value itself. Integer values (integer data type and size of multioctet types) are encoded in 1, 2 3 or 4 octets and the additional type info says the number of octets used.

All multioctet numbers (integers, lengths, counts, unix timestamp and Double) are stored in little endian octet order.

| Type: 5b | Add: 3b |
|---|---|

### Integer

| 00001 | XXX | _data (1-4 means 1-4 octets)_ |
|---|---|---|

Signed integer value stored in little endian convention. Additional type info says how much octets follows (1, 2, 3 or 4).

### Boolean

| 00010 | 00V |
|---|---|

Value is stored in the least significant bit of type definition octet (bit marked as V).

### Double

| 00011 | 000 | _data (8 octets)_ |
|---|---|---|

Floating-point number in double precision as specified by the IEEE 754 standard. The additional type info should by always zero.

### String

| 00100 | XXX | data-size (1-4 means 1-4 octets) | data (data-size octets) |
|---|---|---|---|

UTF-8 encoded not null terminated strings without any escaping. Additional info specifies length of data-size field. Data-size field is stored in little endian octet order.

### Datetime

| 00101 | 000 | zone (8b) | unix timestamp (32b) | week day (3b) | sec (6b) | min (6b) | hour (5b) | day (5b) | month (4b) | year (11b) |
|---|---|---|---|---|---|---|---|---|---|---|

year is offset (0-2047) from AD 1600
month is 1-12
hour is 0-23
min is 0-59
sec is 0-59 (leap seconds not implemented)
week day is 0 (sunday) - 6 (saturday)
unix timestamp is number of seconds from the Epoch (1970-Jan-01 00:00:00 UTC)
zone is specified as relative number of localtime hour quarters ((-128..+12) * 15 min) added to UTC

Note: all known implementations actually store the zone as quarter-hours **west** of UTC (POSIX ```timezone``` sign convention), i.e. local time = UTC - zone * 15 min; e.g. CET (UTC+01:00) is stored as ```-4```. See revision 4.0 DateTime.

Binary octet order:

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| 0010&nbsp;1000 | ZZZZ&nbsp;ZZZZ | UUUU&nbsp;UUUU | UUUU&nbsp;UUUU | UUUU&nbsp;UUUU | UUUU&nbsp;UUUU | SSSS&nbsp;SWWW | HMMM&nbsp;MMMS | dddd&nbsp;HHHH | yyym&nbsp;mmmd | yyyy&nbsp;yyyy |

Legend (bit index numbers start at _0_, ranges are _inclusive_):

 * Z - timezone
 * U - unix timestamp
 * S - seconds - split: first lowest bits **4..0**, then bit **5**
 * W - weekday
 * H - hours   - split: first lowest bit **0**, then bits **5..1**
 * M - minutes
 * d - day of month - split: first lowest bits **3..0**, then bit **4**
 * m - month
 * y - year - split: first the lowest bits **2..0**, then the rest **10..3**


All values are stored in little endian order. Where split, the lowest bits take precedence. Whole object always holds local time of specified timezone except the unix timestamp which is always in UTC. Unix timestamp is set to -1 (invalid) for dates outside Epoch.

### Binary

| 00110 | XXX | _data-size (1-4 means 1-4 octets)_ | _data (data-size octets)_ |
|---|---|---|---|

Binary data are sent as they are. Exact number of octets is stored data-size field. No encoding is used. This type maps to Base64 data type of XML-RPC. Data-size field is stored in little endian octet order.

### Struct

| 01010 | XXX | _num-members (1-4 means 1-4 octets)_ |
|---|---|---|

Followed by ```num-members``` times:

| _name-size (1 octet)_ | _name (1-255 octets)_ | VALUE |
|---|---|---|

Member name is encoded in the UTF-8 encoding.

### Array

| 01011 | XXX | _num-items (1-4 means 1-4 octets)_ |
|---|---|---|

Followed by ```num-items``` times ```VALUE```

### Non-data types

Every non-data type represents complex data structure returned by the server or sent by the client. Data always start with magic ("CALL" in hex) and protocol version (major/minor octet pair)

| _0xCA_ | _0x11_ | _version major_ | _version minor_ |
|---|---|---|---|

### Method call

| 01101| 000 | _name-size (1 octet)_ | _name (1-255 octets)_ | PARAMETERS |
|---|---|---|---|---|

Method parameters are encoded as a series of values although XML-RPC has a distinct data type for them. Method name should be in the UTF-8 encoding. Additional type info should be zero.

### Method response

| 01110 | 000 | _VALUE_ |
|---|---|---|

Method is allowed to return just one value. Additional type info should be zero.

### Fault response

| 01111 | 000 | _INT (fault number)_ | _STRING (fault message)_ |
|---|---|---|---|

Additional type info should be zero.