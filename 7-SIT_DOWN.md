{| class="wikitable" 

!colspan="5"|Client To Server Message

|-
! scope="col"| Byte
! scope="col"| Protocol
! scope="col"| Byte
! scope="col"| Explanation
! scope="col"| Notes
|-

|-
|7
|SIT_DOWN
|[bool]
|uint8 - 0=stand up, 1=sit down
|on receipt, is then necessary to send a message back to client telling the actor to sit stand
|-
|rowspan="4"|51
|rowspan="4"|ADD_NEW_ENHANCED_ACTOR

|[lsb]
|rowspan="2"|uint16 - the actor id used in YOU_ARE(3) packet
|rowspan="2"|
|-
|[msb]
|-

|[x]
|rowspan="2"|uint16 indicating the x/y map coordinates at which the actor is to be placed
|rowspan="2"|
|-
|[y]
|-


