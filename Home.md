### Creating a new HL7 message object.
`var oHL7 = new HL7.Message("Full Path to HL7 File");`

### Getting a segment value. 
`string accountNumber = oHL7.GetSegmentValue("PID 18");`

### Setting a segment value.
`oHL7.SetSegmentValue("PID 18", "Some new value");`

### Get a segment object. 
`var PID = oHL7.Segments.Find(seg => seg.SegmentCode == "PID");`

### Save message. 
`oHL7.Save();`<br />
_or_ <br />
`oHL7.Save("A new file name");`

### Find all segments of a type.
`var obxList = oHL7.Segments.FindAll(seg => seg.SegmentCode == "OBX");` <br />
`foreach (var OBX in obxList)`<br />
    `{ `<br />                
    `}`



