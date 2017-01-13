## Printer Specifications Command

This command returns some information about the capabilities of the printer itself, such as the max image height and width, number of colours as well as some other variables.

#### Command Code: 79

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
     <td colspan="4">Payload - Header</td>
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
      <td colspan="4">Payload - Main</td>
    </tr>
  <tr>
    <td>Byte 16</td>
    <td>Max Height MSB</td>
    <td>02</td>
    <td rowspan="2">Max Image Height: 600 (dec)</td>
  </tr>
  <tr>
    <td>Byte 17</td>
    <td>Max Height LSB</td>
    <td>58</td>
  </tr>
  <tr>
    <td>Byte 18</td>
    <td>Max Width MSB</td>
    <td>03</td>
    <td rowspan="2">Max Image Width 800 (dec)</td>
  </tr>
  <tr>
    <td>Byte 19</td>
    <td>Max Width LSB</td>
    <td>20</td>
  </tr>
  <tr>
    <td>Byte 20</td>
    <td>Number of Colours MSB</td>
    <td>01</td>
    <td rowspan="2">Max Number of Colours: 256 (dec)</td>
  </tr>
  <tr>
    <td>Byte 21</td>
    <td>Number of Colours LSB</td>
    <td>00</td>
  </tr>
  <tr>
    <td>Byte 22</td>
    <td>Unknown MSB</td>
    <td>00</td>
    <td rowspan="2">Unknown 2 Byte Int: 10 (dec)</td>
  </tr>
  <tr>
    <td>Byte 23</td>
    <td>Unknown LSB</td>
    <td>0a</td>
  </tr>
  <tr>
    <td>Byte 24</td>
    <td></td>
    <td>00</td>
    <td>Not used..</td>
  </tr>
  <tr>
    <td>Byte 25</td>
    <td></td>
    <td>00</td>
    <td>Not used..</td>
  </tr>
  <tr>
    <td>Byte 26</td>
    <td></td>
    <td>00</td>
    <td>Not used..</td>
  </tr>
  <tr>
    <td>Byte 27</td>
    <td></td>
    <td>00</td>
    <td>Not used..</td>
  </tr>
  <tr>
    <td>Byte 28</td>
    <td>Max Message Size MSB</td>
    <td>ea</td>
    <td rowspan="2">Max Message size: 60000 (dec)</td>
  </tr>
  <tr>
    <td>Byte 29</td>
    <td>Max Message Size </td>
    <td>60</td>
  </tr>
  <tr>
    <td>Byte 30</td>
    <td>Unknown One Byte Int</td>
    <td>10</td>
    <td>Unknown 1 Byte Int: 16 (dec)</td>
  </tr>
  <tr>
    <td>Byte 31</td>
    <td></td>
    <td>00</td>
    <td>Not Used..</td>
  </tr>
  <tr>
    <td>Byte 32</td>
    <td>Unknown MSB 24</td>
    <td>00</td>
    <td rowspan="4">Unknown 4 Byte Int: 0 (dec)</td>
  </tr>
  <tr>
    <td>Byte 33</td>
    <td>Unknown MSB 16</td>
    <td>00</td>
  </tr>
  <tr>
    <td>Byte 34</td>
    <td>Unknown MSB 8</td>
    <td>00</td>
  </tr>
  <tr>
    <td>Byte 35</td>
    <td>Unknown LSB</td>
    <td>00</td>
  </tr>
  <tr>
    <td>Byte 36</td>
    <td></td>
    <td>00</td>
    <td>Not Used..</td>
  </tr>
  <tr>
    <td>Byte 37</td>
    <td></td>
    <td>00</td>
    <td>Not Used..</td>
  </tr>
  <tr>
    <td>Byte 38</td>
    <td></td>
    <td>00</td>
    <td>Not Used..</td>
  </tr>
  <tr>
    <td>Byte 39</td>
    <td></td>
    <td>00</td>
    <td>Not Used..</td>
  </tr>
  <tr>
    <td>Byte 40</td>
    <td></td>
    <td>00</td>
    <td>Not Used..</td>
  </tr>
  <tr>
    <td>Byte 41</td>
    <td></td>
    <td>00</td>
    <td>Not Used..</td>
  </tr>
  <tr>
    <td>Byte 42</td>
    <td></td>
    <td>00</td>
    <td>Not Used..</td>
  </tr>
  <tr>
    <td>Byte 43</td>
    <td></td>
    <td>00</td>
    <td>Not Used..</td>
  </tr>
</table>
