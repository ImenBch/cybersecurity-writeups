
<div align="left">
  <table>
    <tr>
      <td width="120">
        <img src="images\icon.png" width="100" alt="Room icon">
      </td>
      <td>
        <h2>0x41haz</h2>
        <p>A Simple Reversing Challenge.</p>
        <strong>TryHackMe</strong>
      </td>
    </tr>
  </table>
</div>

## 1. Initial Reconnaissance

The objective of this room is to analyze a downloaded binary file and understand its behavior.

The first step when analyzing an unknown file is to identify its type. For this, I used the `file` command:

![file_command](images/file_command.png)

The output identified the file as an ELF (Executable and Linkable Format), a standard binary format used by Linux and other Unix-like systems.

However, the output contained an unusual architecture identification:

```text
ELF 64-bit MSB *unknown arch 0x3e00* (SYSV)
```

Instead of recognizing the architecture, `file` reported an unknown architecture value. This was my first indication that something might be wrong with the **ELF header**.

Another useful initial step is to run the `strings` command to extract readable strings from the binary:

![strings_command](images/strings.png)

The extracted strings suggested that the program prompts the user to enter a password and compares it against an expected value.

## 2. Inspecting the ELF Header

To investigate the unusual output, I used `readelf -h` to examine the ELF header, which contains the file's metadata.

```bash
readelf -h 
```

![readelf_command](images/readelf_1.png)

The command generated several errors related to the ELF header size, program headers, and section headers.

By consulting the ELF specification, I learned that an ELF64 header normally has a size of 64 bytes.

However, the output indicated:

```text
Size of this header: 16384 (bytes)
```

This is clearly inconsistent with the expected value of 64 bytes.

## 3. Inspecting the Raw ELF Header

I decided to inspect the raw bytes of the ELF header to understand how `readelf` was interpreting them.

I used `xxd`:

![xxd_command](images/hex_1.png)

The `-l 64` option displays the first 64 bytes of the file, corresponding to the standard ELF64 header.

By consulting the ELF64 header specification, I identified the offsets of the metadata fields.

For example:

| Offset | Size (bytes) | Field | Purpose |
|---|---:|---|---|
| `0x10` | 2 | `e_type` | Identifies the ELF file type |
| `0x12` | 2 | `e_machine` | Specifies the target architecture |
| `0x18` | 8 | `e_entry` | Entry-point virtual address |
| `0x20` | 8 | `e_phoff` | Program-header table offset |
| `0x28` | 8 | `e_shoff` | Section-header table offset |
| `0x34` | 2 | `e_ehsize` | ELF header size |

The `e_ehsize` field is particularly interesting because it is normally `64` (`0x0040`) for an ELF64 file.

In the current binary, the raw bytes at offset `0x34` are:

```text
40 00
```

Interpreted as a big-endian value, these bytes represent:

```text
0x4000 = 16384
```

This explains the unusual value reported by `readelf`.

However, if interpreted as little-endian, the same bytes represent:

```text
0x0040 = 64
```

This is the expected ELF64 header size.

This suggested a possible byte-order inconsistency.

## 4. Investigating the Byte Order

To investigate further, I looked back at the `readelf -h` output and noticed that two additional metadata fields were reported as unknown:

```text
Type:     <unknown>: 300
Machine:  <unknown>: 0x3e00
```

I examined these fields in the raw ELF header.

### 4.1. ELF Type (`e_type`)

The `e_type` field is located at offset `0x10` and occupies 2 bytes.

Some standard ELF types are:

| Value | Type | Meaning |
|---|---|---|
| `0x0000` | `ET_NONE` | Unknown type |
| `0x0001` | `ET_REL` | Relocatable file |
| `0x0002` | `ET_EXEC` | Executable file |
| `0x0003` | `ET_DYN` | Shared object or PIE executable |
| `0x0004` | `ET_CORE` | Core file |

The raw bytes were:

```text
03 00
```

Interpreting them as big-endian gives:

```text
0x0300 = 768
```

This does not correspond to a standard ELF type.

However, interpreting them as little-endian gives:

```text
0x0003 = ET_DYN
```

This is a valid ELF type.

### 4.2. Machine Architecture (`e_machine`)

The `e_machine` field is located at offset `0x12` and also occupies 2 bytes.

The raw bytes were:

```text
3e 00
```

Interpreted as big-endian:

```text
0x3e00
```

Interpreted as little-endian:

```text
0x003e
```

The latter corresponds to `EM_X86_64`, identifying the AMD x86-64 architecture.

These observations provided further evidence that the ELF metadata was being interpreted using the wrong byte order.

## 5. Identifying the Suspicious Endianness Indicator

I then examined another important field in the ELF identification structure: `EI_DATA`.

It is located at offset `0x05` and specifies the **byte order** used to interpret multi-byte ELF fields.

| Value | Meaning |
|---|---|
| `0x01` | Little-endian |
| `0x02` | Big-endian |

The current binary contains:

```text
EI_DATA = 0x02
```

This indicates that the ELF file declares itself as big-endian.

However, the previous observations showed that several multi-byte fields, including `e_ehsize`, `e_type`, and `e_machine`, produce valid values when interpreted as little-endian.

This inconsistency suggested that the ELF header might have been deliberately modified.

The room description also provided an interesting hint:

> There may be anti-reversing measures in place!

This made the suspicious endianness indicator a particularly interesting lead.

## 6. Modifying the ELF Header

To test my hypothesis, I created a copy of the original binary `binary_test`
rather than modifying the original file.


I then modified the `EI_DATA` field at offset `0x05`, changing its value from `0x02` (big-endian) to `0x01` (little-endian).

I ran `readelf -h` again on the modified binary:

![xxd_command](images/binary_test.png)

The output was now much more consistent with a valid ELF64 x86-64 binary.

This confirmed my hypothesis that the incorrect endianness indicator was responsible for the misleading interpretation of the ELF header.

## 7. Decompilation with Ghidra

With the modified binary, I proceeded to analyze the program using Ghidra.

![xxd_command](images/ghidra_2.png)

The important discovery is that **the expected password is hardcoded in the binary in plaintext**, meaning it can be recovered through static analysis.

## 8. Key Takeaways

This challenge helped me practice several reverse-engineering techniques:

- Identifying ELF binaries using `file`.
- Extracting readable strings using `strings`.
- Inspecting ELF metadata using `readelf`.
- Understanding the ELF64 header structure and field offsets.
- Interpreting raw bytes using `xxd`.
- Understanding little-endian and big-endian representations.
- Recognizing how a modified ELF identification field can mislead analysis tools.
- Using Ghidra to decompile a binary and understand its password-checking logic.
