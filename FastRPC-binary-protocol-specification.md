# FastRPC protocol specification

## The FastRPC protocol 4.0 extension specification

FastRPC protocol revision 4.0 changes the DateTime type, removes the deprecated integer types and tightens the rules for decoders. All other types are encoded exactly as in revision 3.0. In the following text, "reject" means that the decoder must fail with an error and must not return any value of the message.

### Changelog

Wire format changes (against revision 3.0):

* DateTime carries only the zone and the zigzag encoded timestamp, 3 - 10 octets instead of 15. The broken-down fields are gone.
* Integer8 positive (```00111```) and Integer8 negative (```01000```) are removed; ```00001``` (zigzag) is the only Integer.
* The decoder behaviour on malformed data is specified (see Strictness).
* The response revision is negotiated via the HTTP Accept header (proposal).
* Fault codes of the protocol layer and decoder limits are specified.

Specification changes (describe the existing behaviour, valid for all revisions):

* Version negotiation rules are specified.
* The DateTime zone sign of revisions 1.0 - 3.0 is documented as implementation-defined (implementations use both west and east of UTC); revision 4.0 defines it as west.
* Little endian octet order is stated for all multioctet numbers; typos are fixed.
* The Integer range, ZigZag encoding and unsigned lengths are stated precisely; test vectors are added.

### Removed types

Decoders must reject the Integer8 positive (```00111```) and Integer8 negative (```01000```) types in a revision 4.0 message. Their type codes are reserved.

### DateTime

The DateTime of revisions 1.0 - 3.0 carries the same instant twice: as the unix timestamp and as the broken-down local time fields (year, month, day, hour, min, sec, week day). The broken-down fields are fully determined by the timestamp and the zone, so they waste 5 octets per value, and nothing says which part wins when the two disagree. Revision 4.0 transfers the timestamp and the zone only.

| 00101 | NLEN (3 bits) | zone (8b) | _unix timestamp (zigzag encoded signed integer, NLEN + 1 octets)_ |
|---|---|---|---|

The overall length is NLEN + 3 octets (3 - 10), including the octet with the type info. Dates of the current era take 6 octets (15 octets in revision 3.0).

The Additional type info is NLEN (it was always ```000``` in revisions 1.0 - 3.0). The type octet alone therefore does not tell the DateTime layout; decoders select the layout by the protocol version of the message.

* **unix timestamp** is the number of seconds since the Epoch (1970-Jan-01 00:00:00 UTC), a signed 64bit integer stored in zigzag encoding (see revision 3.0 Integer) in little endian octet order with all the zero octets starting from MSB cut off. Encoders should use the minimal NLEN, decoders must accept any NLEN. Every value is valid, there is no "invalid" value (revisions 1.0 - 2.x used -1 for that). Leap seconds are not represented.
* **zone** is a signed 8bit integer (two's complement) - the offset of the local time in quarter-hours **west** of UTC (the sign convention of POSIX ```timezone```, as implemented by libfastrpc, pyfastrpc and the JavaScript library). Valid values are ```-56``` (UTC+14:00) to ```+48``` (UTC-12:00). Decoders must reject other values as a malformed message. An encoder whose offset is not a whole number of quarter-hours (e.g. historical local mean times) keeps the timestamp exact and rounds the offset toward zero to whole quarter-hours (as libfastrpc does in revisions 1.0 - 3.0). The local time computed by the receiver then differs from the original by less than 15 minutes.

Note: a value built from the timestamp only (seconds since the Epoch in UTC) has no other local time than UTC, so its zone is ```0```. Encoders must not fill in the zone of the machine they run on.

The local time of the value is:

```
local = timestamp - zone * 15 * 60
```

Receivers compute ```local``` without overflowing; a value whose local time does not fit is not representable (see below).

Receivers that need the broken-down fields compute them from ```local``` in the proleptic Gregorian calendar, without any timezone database (the zone is a fixed offset, not a region; DST is already applied by the sender).

A decoder whose native date type cannot hold the received value, both the instant and its local time with the zone (e.g. Python ```datetime``` covers years 1 - 9999, JavaScript ```Date``` covers ±8.64e15 ms), must fail with an error; it must not clamp or wrap the value.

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

### Message structure

A revision 4.0 message is exactly one method call, method response or fault response. The grammar uses ABNF ([RFC 5234](https://www.rfc-editor.org/rfc/rfc5234)); every terminal is one octet.

```abnf
message         = header body
header          = %xCA %x11 version-major version-minor
version-major   = %x04
version-minor   = %x00
body            = method-call / method-response / fault-response
method-call     = %x68 name *value          ; parameters up to the end of the message
method-response = %x70 value
fault-response  = %x78 integer string
name            = name-size 1*255OCTET      ; name-size (%x01-FF) octets of UTF-8
name-size       = %x01-FF
value           = integer / boolean / double / string / datetime
                / binary / null / struct / array
struct          = struct-type num-members *member  ; exactly num-members members
member          = name value
array           = array-type num-items *value      ; exactly num-items values
```

The data types (```integer``` ... ```array```, ```struct-type```, ```num-members```, ```array-type```, ```num-items```) are encoded as described in their sections.

* Struct members and Array items are values; the Method call, Method response and Fault response types appear only at the top level.
* The message boundary comes from the transport: over HTTP the message is the whole HTTP body (after removing any ```Content-Encoding```, e.g. gzip or deflate). Other transports must carry the message length.
* The parameters of a method call continue up to the end of the message.

### Strictness

Decoders must reject a revision 4.0 message when:

* The additional type info is not zero where the type does not use it (Double, Null, Method call, Method response, Fault response).
* Boolean has additional type info other than ```000``` or ```001```.
* A struct member name or method name is empty (name-size 0).
* The message is shorter than the header, or it does not start with the magic ```0xCA 0x11```.
* The message is not exactly one method call, method response or fault response as described in Message structure (e.g. a non-data type in place of a value, or any data after the response value or the fault).
* A length, count or data-size points past the end of the message (the message is truncated).
* Any unknown or reserved type code is found.

Encoders must not produce such messages. Encoders should use the minimal NLEN for integers, lengths and counts; decoders must accept any NLEN.

Encoders must send Strings, struct member names and method names as well-formed UTF-8 (no overlong encodings, no surrogate code points), and must not send U+0000 in struct member names and method names. Decoders are not required to validate it; they may pass the octets through as they are, or reject the message, but must not replace or drop any octets. All lengths count octets, not characters.

Encoders must not send the same member name twice in one struct. A decoder receiving it must not reject the message; the last member with that name wins. Decoders are not required to detect duplicates. Names are equal when their octets are equal (no case folding, no Unicode normalization).

Limits: decoders may limit the message size, String and Binary size, the number of items and members, and the nesting depth. Every implementation must support a nesting depth of at least 1024. A message over a limit is not malformed; a server rejects it with a Fault response ```-509``` (over HTTP it may reject an oversized body with ```413 Content Too Large``` before reading it). Before allocating, a decoder must check that a count or length fits the rest of the message (each value takes at least 1 octet, each struct member at least 3), comparing with the remaining octets rather than computing ```position + length```.

### Fault codes

FastRPC implementations report errors of the protocol layer with these fault codes. Codes -500 to -599 are reserved for FastRPC implementations; applications must not send them. Clients must not rely on the fault message text.

| Code | Name | Meaning |
|---|---|---|
| -500 | Internal error | The method failed with an unexpected error. |
| -501 | Type error | The parameters have a wrong type or count. |
| -502 | Index error | A required struct member or array item of the parameters is missing. |
| -503 | Parse error | The request is malformed (see Strictness). |
| -504 | | Reserved. |
| -505 | | Reserved. |
| -506 | No such method | The method is not known to the server. |
| -507 | | Reserved. |
| -508 | | Reserved. |
| -509 | Limit exceeded | The request is well-formed, but exceeds a limit of the server (see Limits). |
| -510 | Invalid UTF-8 | The request contains invalid UTF-8 and the server validates it. |

### Protocol version negotiation

The protocol version is carried in the header of every message (```0xCA 0x11 0x04 0x00``` for revision 4.0). A revision is the (major, minor) pair of the header; revisions are ordered by major, then by minor. The revisions defined by this specification are 1.0, 2.0, 2.1, 3.0 and 4.0.

* Decoders must reject messages with a protocol version they do not know or do not support; they must not fall back to the layout of another revision. A server rejects such a request before calling the method.
* Servers and clients may drop support for older revisions. A server rejects a request in a revision it does not support in the same way as a request with an unknown protocol version.
* A server responds in the revision of the request (both major and minor), unless the client stated a higher revision it can decode (see HTTP transport below).
* A server responding in a revision must accept requests in that revision.
* A client must decode responses in the revision of its request and in every revision defined by this specification between it and the one it stated as the highest (see HTTP transport below).
* The first request uses the configured revision; clients send revision 4.0 only when explicitly configured to do so (as with revision 3.0), since older servers reject unknown protocol versions. The client may use the revision of a response for its following requests.

HTTP transport:

* A client states the highest revision it can decode in the request: ```Accept: application/x-frpc; version=4.0```. The ```version``` parameter is ```major.minor```, both decimal numbers 0 - 255. It may name a revision the server does not know (e.g. a newer one).
* A server responds in a revision not lower than the one of the request and not higher than the one in ```Accept```. It should choose the highest revision it supports, but may choose a lower one.
* Without the ```version``` parameter (no ```Accept``` header, no ```application/x-frpc``` media range, a wildcard such as ```*/*```, or a range with ```q=0```) the server responds in the revision of the request.
* A server rejects a request with an unknown or unsupported protocol version with HTTP status ```415 Unsupported Media Type```.
* A server rejects a request with HTTP status ```400 Bad Request``` when the ```version``` parameter is malformed, when more than one ```application/x-frpc``` media range carries it, or when it is lower than the revision of the request.
* The response has ```Content-Type: application/x-frpc``` without parameters; the revision is given by the message header only.
* All these checks happen before the method is called.
* Older servers ignore the ```version``` parameter and respond in the revision of the request, so the client keeps using the configured revision.

Note (not part of the wire format): a client that uses the revision of a response for its following requests may reach an older backend of the same service (e.g. behind a load balancer during a deploy) and get its request rejected. Clients must report such an error and must not retry the request automatically in another revision. Services should upgrade all backends before their clients start using the higher revision.

### Interoperability with older revisions

Implementations converting a DateTime between revisions (e.g. a proxy, or an application that received the value in one revision and sends it in another) follow these rules:

* **From 1.0 - 3.0 to 4.0:** take the unix timestamp and the zone, ignore the broken-down fields. If the unix timestamp is -1 in a 1.0 - 2.x message, compute the timestamp from the broken-down fields and the zone (converted to the west convention, see the next rule) instead: ```timestamp = local + zone * 15 * 60```, where ```local``` is given by the fields in the proleptic Gregorian calendar. The week day is ignored. The conversion fails when the fields do not form a valid date and time (e.g. month 0 or February 30).
* **From 1.0 - 3.0 to 4.0:** the zone of a 1.0 - 3.0 message has no defined sign (see revision 1.0 Datetime). The converter takes it in the sign convention of the implementation that produced the message, or uses ```0``` when that is not known. The conversion fails when the resulting zone is outside ```-56``` - ```+48```; the zone is never changed otherwise.
* **From 4.0 to 1.0 - 3.0:** compute the broken-down fields from the timestamp and the zone. Encoders must fail for years outside 1600 - 3647, which the old layout cannot hold. In revisions 1.0 - 2.x, the unix timestamp is set to -1 when it does not fit a signed 32bit integer.

These rules describe the correct conversion. Existing implementations of revisions 1.0 - 3.0 differ from them (e.g. libfastrpc computes the broken-down fields in the local time of the machine and recomputes the timestamp from them, whatever the zone says), and their peers rely on that behaviour. An implementation of revision 4.0 may therefore keep the existing behaviour of its implementation of revisions 1.0 - 3.0 when it reads or writes a message in such a revision; the rules above then apply only where a value is converted into or out of a revision 4.0 message.

## The FastRPC protocol 3.0 extension specification

FastRPC protocol revision 3.0 introduces two changes to the protocol - integer unification and timestamp field enlargement in DateTime type.

The integer value is unified again under the originally used type ```00001b```, but uses zig-zag encoding for the value to avoid long octet streams for negative values. The Integer8 types are deprecated, still handled, but should not be present in the stream.

ZigZag encoding uses LSB for sign storage. A signed integer n is encoded as an unsigned 64bit integer:

* ```2n``` when n >= 0,
* ```-2n - 1``` when n < 0.

These are mathematical expressions, not instructions for signed arithmetic: computing them with signed 64bit operations overflows (e.g. ```-n``` for -2^63). Implementations usually compute ```(n << 1) ^ (n >> 63)``` on the bit pattern, with the left shift done on an unsigned type.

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
| 2^63-1 | 2^64-2 |
| -2^63 | 2^64-1 |

### Integer

| 00001 | NLEN | _data (zigzag encoded signed integer, NLEN + 1 octets)_ |
|---|---|---|

Integer is a signed 64bit integer, its range is -2^63 to 2^63-1.

Examples:

| Value | Encoded |
|---|---|
| 0 | ```08 00``` |
| -1 | ```08 01``` |
| 2^63-1 | ```0F FE FF FF FF FF FF FF FF``` |
| -2^63 | ```0F FF FF FF FF FF FF FF FF``` |

### DateTime
DateTime field now contains full 64bit timestamp in place of the original 32bit timestamp. The overall length of the data part is now 14 octets, plus one octet containing the type info.

| 00101 | 000 | zone (8b) | unix timestamp (64b) | week day (3b) | sec (6b) | min (6b) | hour (5b) | day (5b) | month (4b) | year (11b) |
|---|---|---|---|---|---|---|---|---|---|---|


## The FastRPC protocol 2.x extension specification

FastRPC 2.0 uses two new integer types (Integer8 positive and Integer8 negative) instead old integer.

The main change, compared to protocol 1.0, is the use of Add field to encode integer size - Integer values (integer data type and size of multioctet types) are encoded in ```1 - 8``` octets and the additional type info (```000 - 111``` [```0-7```]) says the number of octets used (```1 - 8```), as depicted here:

|Type: 5 bits | NLEN (3 bits) | _LEN (NLEN+1 octets)_ |
|---|---|---|

LEN is stored as an integer with all the zero bytes starting from MSB being cut off. Lengths and counts are unsigned integers (0 to 2^64-1). A NLEN larger than needed means additional zero octets at the most significant (last) end.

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

Note: implementations differ in the sign of the zone. libfastrpc, pyfastrpc, the JavaScript library and go/fastrpc store it as quarter-hours **west** of UTC (POSIX ```timezone``` sign convention), i.e. local time = UTC - zone * 15 min; e.g. CET (UTC+01:00) is stored as ```-4```. The Android library (SznHttpTools), the Kotlin Multiplatform library, java-fastrpc and corvus store it **east** of UTC, as the text above says; e.g. CET is stored as ```+4```. The sign is therefore implementation-defined in revisions 1.0 - 3.0. See revision 4.0 DateTime.

Binary octet order:

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| 0010&nbsp;1000 | ZZZZ&nbsp;ZZZZ | UUUU&nbsp;UUUU | UUUU&nbsp;UUUU | UUUU&nbsp;UUUU | UUUU&nbsp;UUUU | SSSS&nbsp;SWWW | HMMM&nbsp;MMMS | dddd&nbsp;HHHH | yyym&nbsp;mmmd | yyyy&nbsp;yyyy |

Legend (bit index numbers start at _0_, ranges are _inclusive_):

 * Z - timezone
 * U - unix timestamp
 * S - seconds - split: first lowest bits **4..0**, then bit **5**
 * W - weekday
 * H - hours   - split: first lowest bit **0**, then bits **4..1**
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