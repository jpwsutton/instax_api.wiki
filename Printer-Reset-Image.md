## Command 80

This command is one of the commands sent immediately before the command that sends a photo to the printer (81 then 82)

Presumably triggers the printer to clear any memory holding an old photo? Called in sp2 send image flow.

In code log: InstaxResetImage start



#### Command Code: 80

### Example Command Payload
No Payload.


### Example Response Payload

No response payload is sent, as all the client needs to do is check that the return code is 0.

<table>
  <tr>
    <td>Byte</td>
    <td>Description</td>
    <td>Hex</td>
    <td>Notes</td>
  </tr>
  <tr>
     <td colspan="4">Payload</td>
   </tr>
   <tr>
     <td>Byte 12</td>
     <td>Return Code</td>
     <td>00</td>
     <td>See [Return Codes](https://github.com/jpwsutton/instax_api/wiki/Return-Codes)</td>
   </tr>
   <tr>
     <td>Byte 13</td>
     <td></td>
     <td>00</td>
     <td>Unknown..</td>
   </tr>
   <tr>
     <td>Byte 14</td>
     <td>Ejecting</td>
     <td>00</td>
     <td>(b14 >> 2 )& 1</td>
   </tr>
   <tr>
     <td>Byte 15</td>
     <td></td>
     <td>3a</td>
     <td>Unknown..</td>
   </tr>

</table>
