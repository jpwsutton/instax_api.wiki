## Printer Status Command

This command requests the Firmware and Hardware versions of the printer. It's usually used as a quick way to check that the Password is correct. This Command does not provide a payload.

#### Command Code: 192

### Example Command Payload
No Payload

### Example Response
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
     <td>27</td>
     <td>Unknown..</td>
   </tr>
  <tr>
    <td>Byte 16</td>
    <td>Unused MSB</td>
    <td>01</td>
    <td rowspan="2">Decoded in app, unused.</td>
  </tr>
  <tr>
    <td>Byte 17</td>
    <td>Unused LSB</td>
    <td>01</td>
  </tr>
  <tr>
    <td>Byte 18</td>
    <td>Firmware Version MSB</td>
    <td>01</td>
    <td rowspan="2">Firmware Version</td>
  </tr>
  <tr>
    <td>Byte 19</td>
    <td>Firmware Version LSB</td>
    <td>13</td>
  </tr>
  <tr>
    <td>Byte 20</td>
    <td>Hardware Version MSB</td>
    <td>00</td>
    <td rowspan="2">Hardware Version</td>
  </tr>
  <tr>
    <td>Byte 21</td>
    <td>Hardware Version LSB</td>
    <td>00</td>
  </tr>
  <tr>
    <td>Byte 22</td>
    <td></td>
    <td>00</td>
    <td>Unknown..</td>
  </tr>
  <tr>
    <td>Byte 23</td>
    <td></td>
    <td>00</td>
    <td>Unknown..</td>
  </tr>
</table>
