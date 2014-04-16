{| class="wikitable" 
! |Class || colspan="3" | server to server
! |Purpose || colspan="3" | sends text to the client
|}

{| class="wikitable" 
|-
! scope="col"| Offset
! scope="col"| Data Type
! scope="col"| Purpose
! scope="col"| Description
|-

|0
|[Uint8]
|Protocol 
|0
|-

|1
|[Uint16]
|data length 
|packet length - 2
|-

|3
|[Uint8]
|channel
|
|-

|4
|[char array]
|Null terminated string 
|-
|}