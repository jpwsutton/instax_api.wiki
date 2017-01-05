## Change Password Command

This command allows you to change the 4 digit pin that is can be used to secure the Instax SP2.

#### Command Code: 182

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
    <td>Empty Byte</td>
    <td>0</td>
    <td></td>
  </tr>
  <tr>
    <td>Byte 2</td>
    <td>Empty Byte</td>
    <td>0</td>
    <td></td>
  </tr>
  <tr>
    <td>Byte 3</td>
    <td>New Pin Code MSB</td>
    <td>04</td>
    <td rowspan="2">New Pin Code: 1111</td>
  </tr>
  <tr>
    <td>Byte 4</td>
    <td>New Pin Code LSB</td>
    <td>57</td>
  </tr>
</table>

### Example Response
Plain Response, no payload
