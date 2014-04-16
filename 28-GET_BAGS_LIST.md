{| class="wikitable" 
! |Class || colspan="3" | server to client
! |Purpose || colspan="3" | sends bag list to client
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
|'28'
|-

|1
|[Uint16]
|data length 
|packet length - 2
|-

|3
|[Uint8]
|bag count
|
|-

|4
|[array]
|for each bag :
[Uint16] x axis of bag<br>
[Uint16] y axis of bag<br>
[Uint8] bag index number in the bag list
|
|}
