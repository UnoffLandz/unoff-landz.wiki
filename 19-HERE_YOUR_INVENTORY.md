{| class="wikitable" 

!colspan="5"|Server To Client Message

|-
! scope="col"| Position
! scope="col"| Byte
! scope="col"| Value
! scope="col"| Notes
|-

|1
|19
|UInt8
|Protocol
|-

|2
|[Uint8]
|Number of slots
|
|-

rowspan="2"|Uint16
|rowspan="2"|data length +1
|-
|3
|[msb]
|-

|4
|[lsb]
|rowspan="2"|Uint16
|rowspan="2"|the actor id used in YOU_ARE(3) packet
|-
|5
|[msb]
|-

|6
|[lsb]
|rowspan="2"|Uint16 
|rowspan="2"|indicating the X map coordinates at which the actor is to be placed
|-
|7
|[msb]
|-

|8
|[lsb]
|rowspan="2"|Uint16 
|rowspan="2"|indicating the Y map coordinates at which the actor is to be placed
|-
|7
|[msb]
|-

|}