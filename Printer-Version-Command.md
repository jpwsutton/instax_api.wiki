## Printer Status Command

This command requests the Firmware and Hardware versions of the printer. It's usually used as a quick way to check that the Password is correct. This Command does not provide a payload.

#### Command Code: 192

### Example Response
<table>
  <tr>
    <td>Byte</td>
    <td>Description</td>
    <td>Hex</td>
    <td>Notes</td>
  </tr>
  <tr>
    <td>Byte 1</td>
    <td>Unused MSB</td>
    <td>36</td>
    <td rowspan="2">Unused in App, unknown..</td>
  </tr>
  <tr>
    <td>Byte 2</td>
    <td>Unused LSB</td>
    <td>36</td>
  </tr>
  <tr>
    <td>Byte 3</td>
    <td>Firmware Version MSB</td>
    <td>36</td>
    <td rowspan="2">Firmware Version</td>
  </tr>
  <tr>
    <td>Byte 4</td>
    <td>Firmware Version LSB</td>
    <td>36</td>
  </tr>
  <tr>
    <td>Byte 5</td>
    <td>Hardware Version MSB</td>
    <td>36</td>
    <td rowspan="2">Hardware Version</td>
  </tr>
  <tr>
    <td>Byte 6</td>
    <td>Hardware Version LSB</td>
    <td>36</td>
  </tr>
</table>
