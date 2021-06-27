Hack.io is the base class that all libraries use. It's name (as all the other libraries) is a pun on `Hackio` (Super Hackio).

This base class provides Read/Write functionality for the typical FileStream, MemoryStream, and Stream classes.

***

# Table of Contents
1. [Read(int Offset, int Count)](#readint-offset-int-count)
2. [ReadReverse(int Offset, int Count)](#readreverseint-offset-int-count)
3. [WriteReverse(byte[] Array, int Offset, int Count)](#writereversebyte-array-int-offset-int-count)
4. [ReadString()](#readstring)
5. [ReadString(int StringLength)](#readstringint-stringlength)
6. [ReadString(Encoding Encoding)](#readstringencoding-encoding)
7. [ReadString(int StringLength, Encoding Encoding)](#readstringint-stringlength-encoding-encoding)
8. [WriteString(string String)](#writestringstring-string)
9. [WriteString(string String, byte Terminator)](#writestringstring-string-byte-terminator)
10. [ReadChar(int CharLength, Encoding Encoding)](#readcharint-charlength-encoding-encoding)
11. [PeekByte()](#peekbyte)
12. **[Usage Samples](#usage-samples)**


***

## Read(int Offset, int Count)
This function will let you get a byte[] without having to have already created one.
- **Offset**:<br/>Offset from the current stream Position to read at
- **Count**:<br/>How many bytes to read

## ReadReverse(int Offset, int Count)
This function will read a set amount of bytes, and then reverse the array. This is used to do Big-Endian reading
- **Offset**:<br/>Offset from the current stream Position to read at
- **Count**:<br/>How many bytes to read

## WriteReverse(byte[] Array, int Offset, int Count)
This function will write a set of bytes from the provided array backwards. This is used to do Big-Endian writing
- **Array**:<br/>The array of data that is available to use for writing
- **Offset**:<br/>Offset from the current stream Position to write at
- **Count**:<br/>How many bytes to write

## ReadString()
This function will read a NULL-Terminated, SHIFT-JIS Encoded string, starting at the current position of the stream.
- ***An error has occurred while reading the string***:<br/>This error occurs when the process of reading the string has gone past the end of the stream.

## ReadString(int StringLength)
This function will read X amount of bytes and convert it to a SHIFT-JIS Encoded string, starting at the current position of the stream.
- **StringLength**:<br/>How many bytes are in this string

## ReadString(Encoding Encoding)
This function will read a NULL-Terminated string using the provided Encoding, starting at the current position of the stream.
- **Encoding**:<br/>The Encoding to use while decoding the string bytes
- ***An error has occurred while reading the string***:<br/>This error occurs when the process of reading the string has gone past the end of the stream.

## ReadString(int StringLength, Encoding Encoding)
This function will read X amount of bytes and convert it string using the provided Encoding, starting at the current position of the stream.
- **StringLength**:<br/>How many bytes are in this string
- **Encoding**:<br/>The Encoding to use while decoding the string bytes


## WriteString(string String)
This function will write a SHIFT-JIS Encoded string to the stream, starting at the current position of the stream. **This will not be a Terminated string so be sure you know how long it's supposed to be when reading it**
- **String**:<br/>The string to write

## WriteString(string String, byte Terminator)
This function will write a Terminated, SHIFT-JIS Encoded string to the stream, starting at the current position of the stream
- **String**:<br/>The string to write
- **Terminator**:<br/>The byte used to indicate the end of the string in the stream. Set to 0x00 for a NULL-Terminated string

## ReadChar(int CharLength, Encoding Encoding)
This function will read a Char starting at the current position of the stream
- **CharLength**:<br/>The amount of bytes that make up the character
- **Encoding**:<br/>The Encoding to use while decoding character

## PeekByte()
This function will return the next byte in the stream without changing the stream's position

# Usage Samples
For these examples, assume that `FileData` is a Stream, and that the file we're handling is a Big-Endian File

### Reading a String
`string Type = FileData.ReadString(4);`<br/>
`string Name = FileData.ReadString();`

### Reading Numbers
`int ObjectCount = BitConverter.ToInt32(FileData.ReadReverse(0, 4), 0);`<br/>
`uint ObjectOffset = BitConverter.ToUInt32(FileData.ReadReverse(0, 4), 0);`<br/>
`short ObjectType = BitConverter.ToInt16(FileData.ReadReverse(0, 2), 0);`<br/>
`ushort ObjectID = BitConverter.ToUInt16(FileData.ReadReverse(0, 2), 0);`<br/>
`float ObjectPositionX = BitConverter.ToSingle(FileData.ReadReverse(0, 4), 0);`

### Writing a String
`FileData.WriteString(Type);`<br/>
`FileData.WriteString(Name, 0x00);`

### Writing Numbers
`FileData.WriteReverse(BitConverter.GetBytes((int)ObjectCount), 0, 4);`<br/>
`FileData.WriteReverse(BitConverter.GetBytes((uint)ObjectOffset), 0, 4);`<br/>
`FileData.WriteReverse(BitConverter.GetBytes((short)ObjectType), 0, 2);`<br/>
`FileData.WriteReverse(BitConverter.GetBytes((ushort)ObjectID), 0, 2);`<br/>
`FileData.WriteReverse(BitConverter.GetBytes((float)ObjectPositionX), 0, 4);`
