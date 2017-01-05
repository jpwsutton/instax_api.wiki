## Commands


## Basic Command Packet

<table>
  <tr>
    <td>Byte</td>
    <td>Description</td>
    <td>Hex</td>
    <td>Notes</td>
  </tr>
  <tr>
    <td colspan="4">Header</td>
  </tr>
  <tr>
    <td>Byte 1</td>
    <td>Start Byte</td>
    <td>36</td>
    <td>Always start with 36</td>
  </tr>
  <tr>
    <td>Byte 2</td>
    <td>Command Byte</td>
    <td>c0</td>
    <td>Command 192 - Get Status</td>
  </tr>
  <tr>
    <td>Byte 3</td>
    <td>Packet Length MSB</td>
    <td></td>
     <td rowspan="2">Total length of message (2 bytes)</td>
  </tr>
  <tr>
    <td>Byte 4</td>
    <td>Packet Length LSB</td>
    <td></td>
  </tr>
  <tr>
    <td>Byte 5</td>
    <td>Session Time MSB 24</td>
    <td></td>
    <td rowspan="4">Seconds since epoch picked by client (4 bytes)</td>
  </tr>
  <tr>
    <td>Byte 6</td>
    <td>Session Time MSB 16</td>
    <td></td>
  </tr>
  <tr>
    <td>Byte 7</td>
    <td>Session Time MSB 8</td>
    <td></td>
  </tr>
  <tr>
    <td>Byte 8</td>
    <td>Session Time LSB</td>
    <td></td>
  </tr>
  <tr>
    <td>Byte 9</td>
    <td>Password MSB</td>
    <td></td>
     <td rowspan="2">4 digit Password (2 bytes)</td>
  </tr>
  <tr>
    <td>Byte 10</td>
    <td>Password LSB</td>
    <td></td>
  </tr>
  <tr>
    <td>Byte 11</td>
    <td>End of Header Null Byte</td>
    <td>00</td>
    <td rowspan="2"></td>
  </tr>
  <tr>
    <td>Byte 12</td>
    <td>End of Header Null Byte</td>
    <td>00</td>
  </tr>
 <tr>
    <td colspan="4">Payload</td>
  </tr>
 <tr>
    <td colspan="4">Footer</td>
  </tr>
 <tr>
    <td>Byte 13</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>