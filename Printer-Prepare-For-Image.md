## Prepare for Image command

This command is sent just before the command that actually sends the image, it contains the format, options and size of the upcoming payload.

#### Command Code: 81

### Example Command Payload
1. Image Format
2. Image Options
  - If does not contain `FUJIFILMOPTION`: `0`
  - If contains `CLEARALL`, start as `16` else `0`
  - If contains `FORCEPRT` i |= 32
  - If contains `NOREPRINT` i |= 64
  - If contains `NOSAVE` i |= 128
  - ```
  int indexOf = toUpperCase.indexOf("LUT");
       if (indexOf != -1) {
           int parseInt;
           try {
               parseInt = Integer.parseInt(toUpperCase.substring(indexOf + 3, indexOf + 4));
           } catch (NumberFormatException e) {
               parseInt = 0;
           }
           i |= parseInt;
           ```
  - However, only NOREPRINT and NOSAVE are used in the app
3. Image Payload Length

10 80 0015f900

0000003a0000ea60fb700d0a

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
    <td>Image Format</td>
    <td>10</td>
    <td>1, 2 or 16: 16(dec)</td>
  </tr>
  <tr>
    <td>Byte 2</td>
    <td>Image Options</td>
    <td>80</td>
    <td>64 or 128: 128 (dec)</td>
  </tr>
  <tr>
    <td>Byte 3</td>
    <td>Length MSB 24</td>
    <td>00</td>
    <td rowspan="4">Picture Payload Length: 1440000 (dec)</td>
  </tr>
  <tr>
    <td>Byte 4</td>
    <td>Length MSB 16</td>
    <td>15</td>
  </tr>
  <tr>
    <td>Byte 5</td>
    <td>Length MSB 8</td>
    <td>f9</td>
  </tr>
  <tr>
    <td>Byte 6</td>
    <td>Length LSB</td>
    <td>00</td>
  </tr>
  <tr>
    <td>Byte 7</td>
    <td></td>
    <td>00</td>
    <td rowspan="6">Unused.</td>
  </tr>
  <tr>
    <td>Byte 8</td>
    <td></td>
    <td>00</td>
  </tr>
  <tr>
    <td>Byte 9</td>
    <td></td>
    <td>00</td>
  </tr>
  <tr>
    <td>Byte 10</td>
    <td></td>
    <td>00</td>
  </tr>
  <tr>
    <td>Byte 11</td>
    <td></td>
    <td>00</td>
  </tr>
  <tr>
    <td>Byte 12</td>
    <td></td>
    <td>00</td>
  </tr>
</table>

### Example Response

If the response is 20 bytes long, then the value returned should be     `480`, otherwise, bytes 18 and 19 should be extracted.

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
     <td>00</td>
     <td></td>

   </tr>
   <tr>
     <td>Byte 18</td>
     <td></td>
     <td>ea</td>
     <td rowspan="2">Two Byte Int: 60000 (dec)</td>
   </tr>
   <tr>
     <td>Byte 19</td>
     <td></td>
     <td>60</td>
   </tr>

</table>
