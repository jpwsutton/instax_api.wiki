## Printer Name Command

Returns a string containing the printer's model name e.g. SP-2

#### Command Code: 194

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
     <td></td>
     <td>00</td>
     <td>Unknown..</td>
   </tr>
   <tr>
     <td>Byte 15</td>
     <td></td>
     <td>27</td>
     <td>Unknown..</td>
   </tr>
   <tr>
     <td>Byte 16</td>
     <td>S (ASCII)</td>
     <td>53</td>
     <td rowspan="4">SP-2</td>
   </tr>
   <tr>
     <td>Byte 17</td>
     <td>P (ASCII)</td>
     <td>50</td>

   </tr>
   <tr>
     <td>Byte 18</td>
     <td>- (ASCII)</td>
     <td>2d</td>
   </tr>
   <tr>
     <td>Byte 19</td>
     <td>2 (ASCII)</td>
     <td>32</td>
   </tr>

</table>
