## Print Photo 82

This is by far the most complicated payload to figure out.

What I know so far:

#### Number of messages for the Photo
It seems that the SP-2 can only receive messages of a specified  size.
It requires a value that is received from the [79 - Printer Specifications](https://github.com/jpwsutton/instax_api/wiki/Printer-Info) message payload (Bytes 28 & 29)
The specified size is calculated the following way:
```
numberOfMessages = ((height x width) x 3) / maxImageSize

i = ((600 x 800) x 3) / 60000
i = 1440000 / 60000
i = 24
```

From this, we can also identify that the size of an image once encoded is `(height x width) x 3`




#### Command Code: 82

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
     <td>Sequence No. MSB</td>
     <td>00</td>
     <td rowspan="4">The sequence Number of this payload from 0 to `numberOfMessages - 1` </td>
   </tr>
   <tr>
     <td>Byte 2</td>
     <td>Sequence No. MSB+1</td>
     <td>00</td>
   </tr>
   <tr>
     <td>Byte 3</td>
     <td>Sequence No. MSB+2</td>
     <td>00</td>
   </tr>
   <tr>
     <td>Byte 4</td>
     <td>Sequence No. LSB</td>
     <td>00</td>
   </tr>
   <tr>
     <td>Byte 5 to n-4</td>
     <td>Image Chunk Payload</td>
     <td>..</td>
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
     <td>3a</td>
     <td>Unknown..</td>
   </tr>
   <tr>
      <td colspan="4">Payload - Main</td>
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
    <td>00</td>
    <td></td>
  </tr>
  <tr>
    <td>Byte 18</td>
    <td></td>
    <td>00</td>
    <td ></td>
  </tr>
  <tr>
    <td>Byte 19</td>
    <td></td>
    <td>02</td>
    <td></td>
  </tr>

</table>
