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
|}