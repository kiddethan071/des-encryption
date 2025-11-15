# DES Encryption Algorithm Implementation

A complete implementation of the Data Encryption Standard (DES) cipher in Python. This project demonstrates understanding of cryptographic algorithms, bit manipulation, and low-level data processing.

## Overview

DES (Data Encryption Standard) is a symmetric-key block cipher that was a federal standard for encrypting sensitive data. This implementation includes the complete encryption process with key generation, permutations, and the Feistel network structure.

## Features

- **Complete DES Implementation**: Full 16-round Feistel cipher
- **Key Generation**: PC-1 and PC-2 permutations with left rotation schedule
- **S-Box Substitution**: All 8 S-boxes for confusion
- **Permutations**: Initial permutation (IP), expansion (E), and final permutation (IP⁻¹)
- **Hexadecimal I/O**: Accepts hex input for messages and keys

## How DES Works

### High-Level Process
1. **Key Generation**: 64-bit key → 16 subkeys (48 bits each)
2. **Initial Permutation**: Rearrange input bits
3. **16 Rounds**: Feistel network with substitution and permutation
4. **Final Permutation**: Inverse of initial permutation

### Components Implemented

#### 1. Key Schedule
- PC-1 permutation (64 → 56 bits)
- 16 left rotations following specific pattern
- PC-2 permutation (56 → 48 bits per round)

#### 2. Feistel Function (f)
- **Expansion (E)**: 32 → 48 bits
- **XOR with round key**
- **S-Box Substitution**: 48 → 32 bits (confusion)
- **P-Permutation**: 32 → 32 bits (diffusion)

#### 3. Encryption Process
- Split plaintext into left/right halves
- Apply 16 rounds of Feistel function
- Swap and apply final permutation

## Usage

```bash
# Run the program
python DES.py

# Example:
Input message in hex: 0123456789ABCDEF
hexadecimal key: 133457799BBCDFF1
Output: 85E813540F0AB405
```

### Using as a Module

```python
from DES import hex_to_binary, create_keys, encode

# Convert hex to binary
message_binary = hex_to_binary("0123456789ABCDEF")
key_binary = hex_to_binary("133457799BBCDFF1")

# Generate round keys
round_keys = create_keys(key_binary)

# Encrypt
ciphertext = encode(message_binary, round_keys)

# Convert back to hex
ciphertext_hex = hex(int(ciphertext, 2))[2:].upper()
```

## Technical Details

### Bit Manipulation Techniques
- String-based binary representation for clarity
- Permutation tables for bit rearrangement
- XOR operations for key mixing
- S-box lookups using row/column indexing

### Algorithm Complexity
- **Time**: O(1) for fixed 64-bit blocks (16 rounds, constant operations)
- **Space**: O(1) for encryption, O(16) for key storage

## Example Encryption

```
Plaintext (hex):  0123456789ABCDEF
Key (hex):        133457799BBCDFF1
Ciphertext (hex): 85E813540F0AB405
```

## Security Note

⚠️ **DES is considered cryptographically broken** and should not be used for real security applications. This implementation is for **educational purposes only**. Modern applications should use AES-256 or other contemporary standards.

## Challenges Overcome

1. **Complex Bit Manipulation**: Managing 64-bit operations and permutations
2. **S-Box Logic**: Correctly implementing row/column selection from 6-bit inputs
3. **Key Schedule**: Understanding and implementing the rotation pattern
4. **Debugging**: Verifying correct output against test vectors

## What I Learned

- **Cryptographic Principles**: Confusion and diffusion in symmetric ciphers
- **Bit-Level Operations**: Permutations, substitutions, and XOR operations
- **Algorithm Implementation**: Translating mathematical specifications into code
- **Historical Cryptography**: Understanding the evolution of encryption standards

## Future Enhancements

- Implement Triple DES (3DES) for improved security
- Add decryption functionality
- Support for CBC, ECB, and other modes of operation
- Performance optimization with bitwise operations
- Command-line interface with file I/O

## Testing

Test with known DES test vectors:
```
Message: 0123456789ABCDEF
Key:     133457799BBCDFF1
Result:  85E813540F0AB405 ✓
```

## Technologies Used

- **Language**: Python 3
- **Concepts**: Cryptography, Bit Manipulation, Algorithm Implementation
- **Algorithm**: DES (Data Encryption Standard)

## References

- [FIPS PUB 46-3: Data Encryption Standard](https://csrc.nist.gov/publications/detail/fips/46/3/archive/1999-10-25)
- Schneier, Bruce. "Applied Cryptography"

## Author

Ethan Kidd - [GitHub Profile](https://github.com/kiddethan071)

## License

This project is available for educational purposes only.
