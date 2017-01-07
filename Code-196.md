## Command 196 - Get Function Version

Unknown, but was sent 8 times before printing a Photo.
The Map that is filled is then sent in an internal Android Handler message. Sadly the decompiler failed to decompile the code that handles the incoming HashMap so I'm not sure what it's used for..

#### Decompiled source investigation:
```
doSomething(Map<Int, Int> map):
    for (int number : map.keys):
        Bytes[4] bytes
        bytes[0] = 0;
        bytes[1] = 0;
        bytes[2] = (num >> 8) & 255;
        bytes[3] = (num >> 0) & 255;

        response = sendCommand(196, bytes, 4); // 4 is the length of bytes
        if(response == OK):
            map[number] = response.getTwoByteInt(2); // Byte 16+2 = byte 18

```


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

### Example Response Payload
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
    <td>Thing MSB</td>
    <td>00</td>
    <td rowspan="2"></td>
  </tr>
  <tr>
    <td>Byte 19</td>
    <td>Thing LSB</td>
    <td>00</td>
  </tr>
</table>


### Example Command Payload Pairs

These command and response payloads were recorded just before a picture was printed. Although they are in an odd order, from looking at the code, they would have been sent in order from 1 to 8. In all cases, only 1-8 is sent, no more no less.

| Command | Response | Notes |
|---------|----------|-------|
| 00000008 | 00080000 |  0 |
| 00000005 | 00050001 |  1 |
| 00000003 | 00030002 |  2 |
| 00000004 | 00040001 |  1 |
| 00000001 | 00010002 |  2 |
| 00000007 | 00070000 |  0 |
| 00000006 | 00060000 |  0 |
| 00000002 | 00020002 |  2 |
