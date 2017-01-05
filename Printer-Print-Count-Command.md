## Printer Print Count Command

Returns the number of prints printed, as well as some other unknown / unused information

#### Command Code: 193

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
     <td>Battery & Available Papers</td>
     <td>27</td>
     <td>Battery: (b15 >> 4) & 7.Available Prints: (b15>>0) & 15</td>
   </tr>
   <tr>
     <td>Byte 16</td>
     <td>Print Count MSB 24</td>
     <td>00</td>
     <td rowspan="4">3 Prints in history</td>
   </tr>
   <tr>
     <td>Byte 17</td>
     <td>Print Count MSB 16</td>
     <td>00</td>

   </tr>
   <tr>
     <td>Byte 18</td>
     <td>Print Count MSB 8</td>
     <td>00</td>
   </tr>
   <tr>
     <td>Byte 19</td>
     <td>Print Count LSB</td>
     <td>03</td>
   </tr>
   <tr>
     <td>Byte 20</td>
    <td></td>
     <td>00</td>
     <td rowspan="12">Seemingly unused bytes..</td>

   </tr>
   <tr>
     <td>Byte 21</td>
     <td></td>
     <td>f3</td>
   </tr>
   <tr>
     <td>Byte 22</td>
     <td></td>
     <td>c0</td>
   </tr>
   <tr>
     <td>Byte 23</td>
     <td></td>
     <td>48</td>
   </tr>
   <tr>
     <td>Byte 24</td>
     <td></td>
     <td>00</td>
   </tr>
   <tr>
     <td>Byte 25</td>
     <td></td>
     <td>00</td>
   </tr>
   <tr>
     <td>Byte 26</td>
     <td></td>
     <td>16</td>
   </tr>
   <tr>
     <td>Byte 27</td>
     <td></td>
     <td>45</td>
   </tr>
   <tr>
     <td>Byte 28</td>
     <td></td>
     <td>00</td>
   </tr>
   <tr>
     <td>Byte 29</td>
     <td></td>
     <td>1e</td>
   </tr>
   <tr>
     <td>Byte 30</td>
     <td></td>
     <td>00</td>
   </tr>
   <tr>
     <td>Byte 31</td>
     <td></td>
     <td>00</td>
   </tr>

</table>

00f3 c048 0000 1645 001e 0000
