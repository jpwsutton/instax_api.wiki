## Command 196 - Unknown

Unknown, but was sent 8 times before printing a Photo

#### Command Code: 196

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
     <td>Unknown..</td>
     <td>00</td>
     <td></td>
   </tr>
   <tr>
      <td>Byte 2</td>
      <td>Unknown..</td>
      <td>00</td>
      <td></td>
    </tr>
    <tr>
       <td>Byte 3</td>
       <td>Unknown..</td>
       <td>00</td>
       <td></td>
     </tr>
     <tr>
        <td>Byte 4</td>
        <td>Unknown..</td>
        <td>08</td>
        <td></td>
      </tr>
</table>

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
  <tr>
    <td>Byte 16</td>
    <td></td>
    <td>00</td>
   <td></td>
  </tr>
  <tr>
    <td>Byte 17</td>
    <td></td>
    <td>08</td>
    <td></td>
  </tr>
  <tr>
    <td>Byte 18</td>
    <td></td>
    <td>00</td>
<td></td>  </tr>
  <tr>
    <td>Byte 19</td>
    <td></td>
    <td>00</td>
    <td></td>
  </tr>
</table>


### Example Command Payload Pairs

These command and response payloads were recorded just before a picture was printed.

| Command | Response | Notes |
|---------|----------|-------|
| 00000008 | 00080000 |  - |
| 00000005 | 00050001 |  - |
| 00000003 | 00030002 |  - |
| 00000004 | 00040001 |  - |
| 00000001 | 00010002 |  - |
| 00000007 | 00070000 |  - |
| 00000006 | 00060000 |  - |
| 00000002 | 00020002 |  - |
