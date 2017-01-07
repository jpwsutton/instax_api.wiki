## Command 179 - Change Lock State

This command is sent before and after a photo is printed. Before the photo is printed, `1` is sent to lock the device, and after `0` is sent to unlock the device. This is presumably used to prevent other users or clients attempting to send photos whilst a print is in progress.



#### Command Code: 179

### Example Command Payload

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
     <td>Byte 1</td>
     <td>Lock Byte</td>
     <td>01</td>
     <td>Either 1 for Lock, or 0 for unlock</td>
   </tr>
   <tr>
      <td>Byte 2</td>
      <td></td>
      <td>00</td>
      <td></td>
    </tr>
    <tr>
       <td>Byte 3</td>
       <td></td>
       <td>00</td>
       <td></td>
     </tr>
     <tr>
        <td>Byte 4</td>
        <td></td>
        <td>00</td>
        <td></td>
      </tr>
</table>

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
