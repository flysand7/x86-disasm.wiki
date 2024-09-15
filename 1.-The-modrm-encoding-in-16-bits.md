Ever since Odin has gotten the long-awaited `bit_field` feature I started to want to return to working on this disassembler project. The reason being, when I first started working on it, I wanted to make it fast and to make it fast I wanted to compress my decoding tables, which resulted in me simulating bitfields with procedures, which was a lot of effort, especially when I needed to change the amount of bits allocated per field. There were also some scenarios where having bitfields would be "nice", for example not having to read out individual bits of Mod/RM bytes and REX prefixes. In any case, now I feel like writing a dissassembler is a bit easier than it was before.

The series of articles posted here are dedicated to explaining the x86 decoding to folks who are curious about the encoding, but don't have the guts to read the intel SDM, or browse through documentation and internet. Because the encoding is complicated, but at the same time it's not rocket science. There are very few resources that can break it down in an easy-to-digest format. In this article we'll start by examining basic instruction decoding by decoding a stream of `mov` instructions.

## Introduction

The x86 instruction encoding has evolved over the years in a backwards compatible way. The way it has been evolving is that there are specific places where the extensions to the ISA are meant to be added, and otherwise the base process of decoding instructions stays the same. Which is what makes it both a easy and a complicated instruction set. It's easy because the basic ideas are easy. It's complicated because there are a lot of extensions to account for.

For our disassembler we will implement the following features:

- 16-bit mode (8086 .. 80386)
- 32-bit mode
- FPU instructions
- 64-bit mode
- SSE, SSE2, SSE3, SSSE3
- AVX, AVX2
- Maybe some other extensions...

AVX512 will be left out on purpose.

With that said, let's start by examining one of the basic instructions in 16-bit space of x86 instructions, The `MOV` instruction.

## The mod/rm encoding

Instructions in 16-bit mode can have no operands, 1 operand or 2 operands. The way x86 manages these operands is different depending on the instruction, but one way it commonly does so is by using the Mod/RM byte, which stores information about both operands. One operand of the pair is always a register (we'll call this the `rx` operand), the other one can refer either to a register or a memory (we'll call this one the `rm` operand).

The memory operands under 8086 can be one of the following:

- `[disp]`
- `[base (+disp)]`
- `[base + index (+disp)]`

Where `disp` is an 8-bit or a 16-bit signed integer, and `base` and `index` are registers. The `base` register can be one of `BX`, `BP`, `SI`, `DI`, and the `index` register can be either `SI` or `DI` (they can't repeat, so no `SI+DI` addressing). When base or index registers are used an optional displacement can be used.

Whether or not mod/rm byte is present depends on the opcode. If the mod/rm byte is present in the instruction encoding, it will follow the opcode. Let's look at the binary representation of the mod/rm byte. If the mod/rm byte has displacement, the displacement will directly follow the mod/rm byte in the byte stream.

2 bits | 3 bits | 3 bits
-------|--------|--------
 mod   |   rx   |   rm

The `rx` operand is always a register operand, so the `rx` field directly stores the register number (i.e. `0` for `AX`, `1` for `CX` and so on).

The `mod` field contains the interpretation of the `rm` operand, as well as the size of displacement.

`mod`| Interpretation
-----|------------------
0b00 | Memory, no displacement (*)
0b01 | Memory, 8-bit displacement
0b10 | Memory, 16 bit displacement
0b11 | Register

If `mod` is `0b11`, the `rm` field stores the register number. Otherwise `rm` represents a pair of registers `base+index` or `base` depending on its value.

When `mod` represents a memory operand, `rm` will represent a pair of `base` and `index` registers, depending on its value

`rm`   | `base` + `index`
-------|------------------
0b000  | `bx` + `si`
0b001  | `bx` + `di`
0b010  | `bp` + `si`
0b011  | `bp` + `di`
0b100  | `si`
0b101  | `di`
0b110  | `bp` (*)
0b111  | `bx`

(*) If mod is `0b00` and `rm` is `0b110`, the memory is represented as `[disp16]`, without base and index registers. This also means that `[bp]` address is not encodeable directly and needs to be encoded as `[bp+0]`.

Here's the data flow diagram for how mod/rm byte can be decoded in case of a 2-operand instruction:

![image](https://github.com/user-attachments/assets/56535120-7c2d-42f6-a115-6239b43ab78c)

## Instruction encoding

Let's look at how x86 encodes various `MOV` instructions. Here are the ones we're interested in right now.

Encoding  | Mnemonic
----------|--------------
89 /r     | mov r/m16, r16
8b /r     | mov r16, r/m16
b8+ imm16 | mov r16, imm16
a1        | mov ax, moffs16
a3        | mov moffs16, ax
c7 /0     | mov r/m16, imm16

First, we'll look at the "Encoding" column. The format of the column is `opcode[+] [/modrm] [extra operand]`. If the opcode is followed by the `+` sign, it means that the RX operand of the instruction is encoded in the low 3 bits of the encoding. So `b8` would have AX as the operand, `b9` would have CX as the operand and so on.

The `/modrm` specifies the mod/rm byte interpretation. In the section above we discussed that mod/rm can encode two operands, `rx` and `rm`. If the mod/rm is spelled as `/r`, that means the opcode has a mod/rm byte that encodes two operands. If it's written as `/n`, where `n` is a number between 0 and 7, then this says that an instruction has a mod/rm byte but it does not have the `rx` operand. Instead those 3 bits are used to extend the opcode. You can also see how in the "Mnemonic" column for `c7 /0`, there's only one `rm` operand.

An instruction can only have one extra operand. The extra operands in the table above are `imm16` (16-bit immediate) and `moffs16` (16-bit memory offset, aka displacement). A keen reader would notice that you don't need a separate encoding for `mov ax, moffs16`, because `mov rx, rm` encoding handles this case, however the reason this encoding exists is for us to be able to save one extra mod/rm byte when we're moving from a specific offset into `ax`. Which I'm not sure is useful, but whatever.

## All you need is encoding

The next thing I would like to show is that the "mnemonic" column is not needed to decode an instruction. The reason I'm doing that is to emphasize how simple the encoding really is and to set us up for future, where we table drive our decoder. The way we're going to do that is we're going to take the table above and look at the differences, then either move a part from right side of the column to the left side, or make a simplifying assumption.

### Mnemonic

First, we'll move the mnemonic to the other side of the table, that's how we'll tell which mnemonic to use for a given encoding.

Encoding      | Operands
--------------|--------------
mov 89 /r     | r/m16, r16
mov 8b /r     | r16, r/m16
mov b8+ imm16 | r16, imm16
mov a1        | ax, moffs16
mov a3        | moffs16, ax
mov c7 /0     | r/m16, imm16

### Direction

Let's look at the following table entries:

Encoding  | Operands
----------|--------------
mov 89 /r | r/m16, r16
mov 8b /r | r16, r/m16

If you flip the 3rd bit of the opcode, you would change the ordering of the operands. This is called the direction bit, which is present in some of the opcodes that use the mod/rm byte. We cant represent the direction bits directly, so let's add another concept to our encoding column. **Encoding flags**, that will tell us some additional information about the direction.

The `rm` operand is the first (destination) by default, and `rx` as the second (source) by default. If the direction flag is present the order of the operands is flipped. This matches the direciton bit in the opcode (see `mov 89`, direction bit not set).

We'll have all encoding flags starting with `+`, and for direction bit we'll define a `+d` flag. Our table would look like this:

Encoding     | Operands
-------------|--------------
mov 89 /r    | r/m16, r16
mov 8b /r +d | r16, r/m16

### Implicit operands

Now let's look at the following encodings:

Encoding         | Operands
-----------------|--------------
mov a1 disp +d | ax, moffs16
mov a3 disp    | moffs16, ax

I had added `disp` as an extra operand, to make it clear that it is present. I will explain why this is not a "disp16" in the next chapters, but for now let's just accept that we don't need to know what it is when specifying the encoding. Ideally, we want to say that `ax` is the `rx` operand, `disp16` is the `rm` operand and that a direction bit can flip the two, which I also added into the table.

Now all that's left to do is to say that `rx` implicitly represents the `AX` register, which we'll do with a new flag: `+rx=ax`. This would make the table above look like this:

Encoding                | Operands
------------------------|--------------
mov a1 disp16 +rx=ax +d | ax, moffs16
mov a3 disp16 +rx=ax    | moffs16, ax

### Final touches

Encoding                |
------------------------|
`mov 89 /gr`            |
`mov 8b /gr +d`         |
`mov b8+ imm16`         |
`mov a1 disp +rx=ax +d` |
`mov a3 disp +rx=ax`    |
`mov c7 /0`             |

This iteration replaces `/r` with `/gr` (stands for General-purpose Register), and that's pretty much it.

To recap, we added instruction flags for direction bit and implicit operands, and the mnemonic to the encoding column, and this is all we needed to do to eliminate differences between the two columns! This sounds pretty powerful if you ask me, and we will definately use this style of notation going forward, and to create our decoding tables.

## Let's write a mov disassembler

First order of business is to define a struct that will hold our disassembled instructions. We could disassemble to text, however that is less useful if we want, for example, to handle different printing styles or do code analysis instead.

First, we'll define the values for register constants

```odin
REG_NONE :: u8(0xff)
REG_AX :: u8(0b000)
REG_CX :: u8(0b001)
REG_DX :: u8(0b010)
REG_BX :: u8(0b011)
REG_SP :: u8(0b100)
REG_BP :: u8(0b101)
REG_SI :: u8(0b110)
REG_DI :: u8(0b111)
```

RX operands are straightforward, since they're just registers. I decided to split up the register kind and the register size, but it's possible to encode size of the register in gpreg kind. For now will keep them separately.

```odin
RX_Op_Kind :: enum u8 {
    None,
    GPReg, // General-purpose Register
}

// The struct that holds RX operands.
RX_Op :: struct {
    // Type of register
    kind: RX_Op_Kind,
    // Size of register
    size: u8,
    // Register number
    reg: u8,
}
```

To initialize them we'll use these kinds of initializers, this should make the code less verbose, and will help us abstract from the details of how kind and size play around with each other.

```odin
rx_gpreg16 :: proc(reg: u8) -> RX_Op {
    return RX_Op {
        kind = .GPReg,
        size = 2, // 16 bits
        reg = reg,
    }
}
```

RM operands are a bit more complicated, since they can represent a memory as well as a register. For this we'll just put in all the fields we need to represent both, and use a `raw_union` to give base reg a different alias. Similarly to the above, we'll also add some initializer functions.

```odin
RM_Op_Kind :: enum u8 {
    None,
    Mem_Addr16, // RM holds the 16-bit address (may be misnamed, i'll revisit that later)
    GPReg,      // RM holds a general purpose register
}

// Struct to hold RM operands.
RM_Op :: struct {
    // Type of RM operand
    kind: RM_Op_Kind,
    // Size of the operand (in case of register, specifies register size,
    // otherwise specifies the size of referenced value)
    size: u8,
    // If memory, base register number, if register specifies register number.
    using _: struct #raw_union {
        reg: u8,
        base_reg: u8,
    },
    // Index register number
    index_reg: u8,
    // Scale of the index (1,2,4,8)
    scale: u8,
    // Displacement (always upto 32-bit integer, always signed)
    disp: i32,
}

// Initialize as gpreg
rm_gpreg16 :: proc(reg: u8) -> RM_Op {
    return RM_Op {
        kind = .GPReg,
        size = 2,
        reg = reg,
    }
}

// Initialize from 16-bit addressing.
rm_mem16_addr16 :: proc(base_reg: u8, index_reg: u8, disp: i32) -> RM_Op {
    return RM_Op {
        kind = .Mem_Addr16, // 16-bit addressing
        size = 2, // Referencing a 16-bit value
        base_reg = base_reg,
        index_reg = index_reg,
        scale = 1, // No scae in 16-bit addressing
        disp = disp,
    }
}

rm_disp16 :: proc(disp: i32) -> RM_Op {
    return RM_Op {
       kind = .Mem_Addr16,
       size = 2,
       disp = disp,
       base_reg = REG_NONE,
       index_reg = REG_NONE,
    }
}
```

And we'll do the same for extra operands. Unlike the discussion above, `disp` will not be an extra operand, as we want to encode it as `rm` to be able to swap with implicit `rx`.

```odin
EOP_Kind :: enum {
    None,
    Imm, // Immediate value
}

EOP :: struct {
    // Type of the extra operand
    kind: EOP_Kind,
    // Size, in bytes of the extra operand
    size: u8,
    // At most a 16-byte value packed into two integers, so the values are split
    // into two 64-bit integers, hi and lo. Looking out for the future here.
    lo: u64,
    hi: u64,
}

eop_imm16 :: proc(value: u16le) -> EOP {
    return EOP {
        kind = .Imm,
        size = 2,
        lo = u64(value),
        hi = 0,
    }
}
```

And finally, our instruction struct. There's nothing particularly interesting about it, but one thing to note is that we don't store operands in an array. The reason being is that operands don't repeat in an instruction. There can be only one `rx` operand, one `rm` operand, and one extra operand, but no more. A few instructions are an example, and we'll handle them separately when they come up.

```odin
Mnemonic :: enum {
    Mov,
}

Instruction_Flag :: enum {
    Direction_Bit,
}

Instruction :: struct {
    mnemonic: Mnemonic,
    flags: bit_set[Instruction_Flag],
    rx_op: RX_Op,
    rm_op: RM_Op,
    extra_op: EOP,
}
```

### 16-bit addressing, mod/rm decoding

The decoding of mod/rm byte in 16-bit addressing is simple. I'll be using this function:

```odin
decode_modrm :: proc(bytes: []u8, modrm: ModRM_Byte) -> (RX_Op, RM_Op, int, bool) {
    Addr16_RM_Entry :: struct {
        base: u8,
        index: u8,
    }
    addr16_rm_table := []Addr16_RM_Entry {
        { base = REG_BX, index = REG_SI },
        { base = REG_BX, index = REG_DI },
        { base = REG_BP, index = REG_SI },
        { base = REG_BP, index = REG_DI },
        { base = REG_SI, index = REG_NONE },
        { base = REG_DI, index = REG_NONE },
        { base = REG_BP, index = REG_NONE },
        { base = REG_BX, index = REG_NONE },
    }
    rx_op := rx_gpreg16(modrm.rx)
    rm_op: RM_Op = ---
    modrm_size := 0
    if modrm.mod == 0b11 {
        rm_op = rm_gpreg16(modrm.rm)
    } else {
        entry := addr16_rm_table[modrm.rm]
        base := entry.base
        index := entry.index
        disp := i32(0)
        switch modrm.mod {
        case 0b00:
            if modrm.rm == 0b110 {
                if len(bytes) < 2 {
                    return {}, {}, 0, false
                }
                base = REG_NONE
                index = REG_NONE
                disp := cast(i32) ((cast(^i16le) &bytes[0])^)
                modrm_size = 2
            }
        case 0b01:
            if len(bytes) < 1 {
                return {}, {}, 0, false
            }
            disp = cast(i32) ((cast(^i8) &bytes[0])^)
            modrm_size = 1
        case 0b10:
            if len(bytes) < 2 {
                return {}, {}, 0, false
            }
            disp = cast(i32) ((cast(^i16le) &bytes[0])^)
            modrm_size = 2
        }
        rm_op = rm_mem16_addr16(base, index, disp)
    }
    return rx_op, rm_op, modrm_size, true
}
```

Also pretty simple. Early return on `mod=0b11`, then decode index, and base registers, check mod for displacement, handle exception of `mod=0b00 && rm=0b110`, then return both operands, parsed size and the ok value.

### Decoder

For now we'll just use if-else chains to decode our movs.

```odin
disasm_one :: proc(bytes: []u8) -> (Instruction, int, bool) {
    if len(bytes) == 0 {
        return {}, 0, false
    }
    idx := 0
    opcode := bytes[idx]
    idx += 1
    if opcode == 0x89 { // MOV r/m16,r16
        if len(bytes[idx:]) < 1 {
            return {}, 0, false
        }
        modrm := (cast(^ModRM_Byte) &bytes[idx])^
        idx += 1
        rx_op, rm_op, modrm_len, ok := decode_modrm(bytes[idx:], modrm)
        if !ok {
            return {}, 0, false
        }
        idx += modrm_len
        res := Instruction {
            mnemonic = .Mov,
            flags = {.Direction_Bit},
            rx_op = rx_op,
            rm_op = rm_op,
        }
        return res, idx, true
    } else if opcode == 0x8b { // MOV r16,r/m16
        if len(bytes[idx:]) < 1 {
            return {}, 0, false
        }
        modrm := (cast(^ModRM_Byte) &bytes[idx])^
        idx += 1
        rx_op, rm_op, modrm_len, ok := decode_modrm(bytes[idx:], modrm)
        if !ok {
            return {}, 0, false
        }
        idx += modrm_len
        res := Instruction {
            mnemonic = .Mov,
            rx_op = rx_op,
            rm_op = rm_op,
        }
        return res, idx, true
    } else if opcode & 0xf8 == 0xb8 { // MOV r16,imm16
        if len(bytes[idx:]) < 2 {
            return {}, 0, false
        }
        r16 := opcode & 0x07
        imm16 := (cast(^u16le) &bytes[idx])^
        idx += 2
        res := Instruction {
            mnemonic = .Mov,
            extra_op = eop_imm16(imm16),
            rx_op = rx_gpreg16(r16)
        }
        return res, idx, true
    }
    return {}, 0, false
}
```

In the future if/else chains will be replaced with a table-driven decoder. For now we'll stick to if/else chains, as this allows us to iterate quicker while developing the table format.

In the next part we'll look at some other parts of the instruction encoding, the address and data override bytes and prefix bytes
