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
    <td colspan="4">**Header**</td>
  </tr>
  <tr>
    <td>Byte 1</td>
    <td>Start Byte</td>
    <td>24</td>
    <td>Always start with 36 (dec)</td>
  </tr>
  <tr>
    <td>Byte 2</td>
    <td>Command Byte</td>
    <td>c0</td>
    <td>Command 192 (dec) - Get Status</td>
  </tr>
  <tr>
    <td>Byte 3</td>
    <td>Packet Length MSB</td>
    <td>00</td>
     <td rowspan="2">Packet Length: 16 (dec)</td>
  </tr>
  <tr>
    <td>Byte 4</td>
    <td>Packet Length LSB</td>
    <td>10</td>
  </tr>
  <tr>
    <td>Byte 5</td>
    <td>Session Time MSB 24</td>
    <td>e7</td>
    <td rowspan="4">Seconds since epoch picked by client (4 bytes) 3881430750</td>
  </tr>
  <tr>
    <td>Byte 6</td>
    <td>Session Time MSB 16</td>
    <td>59</td>
  </tr>
  <tr>
    <td>Byte 7</td>
    <td>Session Time MSB 8</td>
    <td>ee</td>
  </tr>
  <tr>
    <td>Byte 8</td>
    <td>Session Time LSB</td>
    <td>de</td>
  </tr>
  <tr>
    <td>Byte 9</td>
    <td>Password MSB</td>
    <td>04</td>
     <td rowspan="2">4 digit Password (2 bytes): 1111</td>
  </tr>
  <tr>
    <td>Byte 10</td>
    <td>Password LSB</td>
    <td>57</td>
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
    <td colspan="4">**Payload**</td>
  </tr>
  <tr>
     <td colspan="4">*Payload bytes go here...*</td>
   </tr>
 <tr>
    <td colspan="4">**Footer**</td>
  </tr>
 <tr>
    <td>Byte 13</td>
    <td>Checksum MSB</td>
    <td>fb</td>
    <td></td>
  </tr>
  <tr>
     <td>Byte 14</td>
     <td>Checksum LSB</td>
     <td>a4</td>
     <td></td>
   </tr>
  <tr>
      <td>Byte 15</td>
      <td>Payload End Byte 1</td>
      <td>0d</td>
      <td>13 (dec)</td>
    </tr>
<tr>
       <td>Byte 16</td>
       <td>Payload End Byte 1</td>
       <td>0a</td>
       <td>10 (dec)</td>
     </tr>
</table>
