Information that we end up doing or modifying to improve or optimize, don't forget, these are functions that everyone can do, it's not the best.

***

# Crypt Library
### All the encryption that Anotherlass can provide, being:

*   HASH
    *   [Sha/Md5](https://app.archbee.io/public/ibdg7erZcpVd41XkYTkOX/1sNpcZL4MrK0NbRkBRac3)

    *   [Blake](https://app.archbee.io/public/ibdg7erZcpVd41XkYTkOX/oVgMEzFMnBm-x8cPM96Oz)

    *   [Shake/HMAC](https://app.archbee.io/public/ibdg7erZcpVd41XkYTkOX/nop8n-E7sYiPH1SkVS-KU)

*   [AES](#AES)

*   [HEX](#HEX)

*   [Base64](#base64)

### BLAKE

> string Hash.BLAKE2(string Input)

Returns the given `string` with hash using the BLAKE2 algorithm.

### Example

```lua
local txt='Hello, World!'
print('BLAKE2: '..Hash.BLAKE2(txt))
```

```none
BLAKE2: 7dfdb888af71eae0e6a6b751e8e3413d767ef4fa52a7993daa9ef097f7aa3d949199c113caa37c94f80cf3b22f7d9d6e4f5def4ff927830cffe4857c34be3d89
```



### BLAKE2b

> string Hash.BLAKE2b(string Input, string key, string salt, number Bytes)

Returns the given `string` with hash using the BLAKE2b algorithm.

### BLAKE2s

> string Hash.BLAKE2s(string Input, string key, string salt, number Bytes)

Returns the given `string` with hash using the BLAKE2s algorithm.

### BLAKE2bp

> string Hash.BLAKE2bp(string Input, string key, string salt, number Bytes)

Returns the given `string` with hash using the BLAKE2bp algorithm.

### BLAKE2sp

> string Hash.BLAKE2sp(string Input, string key, string salt, number Bytes)

Returns the given `string` with hash using the BLAKE2sp algorithm.

### Example

```lua
local txt='Hello, World!'
print('BLAKE2b: '..Hash.BLAKE2b(txt))
print('BLAKE2s: '..Hash.BLAKE2s(txt,'your key'))
print('BLAKE2bp: '..Hash.BLAKE2bp(txt,nil,'salt'))
print('BLAKE2sp: '..Hash.BLAKE2sp(txt,'your key','salt',32))
```

```none
BLAKE2b: 511bc81dde11180838c562c82bb35f3223f46061ebde4a955c27b3f489cf1e03
BLAKE2s: fd9aff85e5ad4bc85465553087a15ee8e3292bf9ef0064cba717b523c0d1a44c
BLAKE2bp: 716b25ef5febc84a97c012e5e03ee9796dc450aa0323eeaf82c0cafcdc715c2a
BLAKE2sp: e34628ee2c527b4f0cdf62160f4bb0ee0b9ceef5562c021c0d52c3518c2b31a7
```

### BLAKE2xb

> string Hash.BLAKE2xb(number Bytes, string Input, string key, string salt)

Returns the given `string` with hash using the BLAKE2xb algorithm.

### BLAKE2xs

> string Hash.BLAKE2xs(number Bytes, string Input, string key, string salt)

Returns the given `string` with hash using the BLAKE2xb algorithm.

### Example

```lua
local txt='Hello, World!'
print('BLAKE2xp: '..Hash.BLAKE2xb(32,txt))
print('BLAKE2xs: '..Hash.BLAKE2xs(32,txt,'your key'))
```

```none
BLAKE2xp: 8ea0f7e57cd9e94d606da193635cd9a30f789a831ba6a4299fdd6c8ccccb7cd8
BLAKE2xs: 59ae5a394674630d2e79f1a98f47d4ce7aab76593bf267df5c9b45689929d5db
```

### BLAKE2b\_160

> string Hash.BLAKE2b_160(string Input, string key, string salt)

Returns the given `string` with hash using the BLAKE2b-160 algorithm.

### BLAKE2b\_256

> string Hash.BLAKE2b_256(string Input, string key, string salt)

Returns the given `string` with hash using the BLAKE2b-160 algorithm.

### BLAKE2b\_384

> string Hash.BLAKE2b_384(string Input, string key, string salt)

Returns the given `string` with hash using the BLAKE2b-384 algorithm.

### BLAKE2b\_512

> string Hash.BLAKE2b_512(string Input)

Returns the given `string` with hash using the BLAKE2b-512 algorithm.

### Example

```lua
local txt='Hello, World!'
print('BLAKE2b_160: '..Hash.BLAKE2b_160(txt))
print('BLAKE2b_256: '..Hash.BLAKE2b_256(txt,'your key'))
print('BLAKE2b_384: '..Hash.BLAKE2b_384(txt,'your key','salt'))
print('BLAKE2b_512: '..Hash.BLAKE2b_512(txt))
```

```none
BLAKE2b_160: 522f974c6500eb7923c28e3b129b52a79405f0fa
BLAKE2b_256: 8800eade8385c0e5d57989a70044a1ba3b1cb8ab8494a9781d573415e9f9ed0c
BLAKE2b_384: 87b08f891ce8be2f70f5d8cde76d1a16291725a7671b697fb3e4d4bf706393c73738eb2b7ad2c2d25c9b9fe0ce143e1b
BLAKE2b_512: 7dfdb888af71eae0e6a6b751e8e3413d767ef4fa52a7993daa9ef097f7aa3d949199c113caa37c94f80cf3b22f7d9d6e4f5def4ff927830cffe4857c34be3d89
```

### BLAKE2s\_128

> string Hash.BLAKE2s_128(string Input, string key, string salt)

Returns the given `string` with hash using the BLAKE2s-128 algorithm.

### BLAKE2s\_160

> string Hash.BLAKE2s_160(string Input, string key, string salt)

Returns the given `string` with hash using the BLAKE2s-160 algorithm.

### BLAKE2s\_224

> string Hash.BLAKE2s_224(string Input, string key, string salt)

Returns the given `string` with hash using the BLAKE2s-224 algorithm.

### BLAKE2s\_256

> string Hash.BLAKE2s_256(string Input)

Returns the given `string` with hash using the BLAKE2s-256 algorithm.

### Example

```lua
local txt='Hello, World!'
print('BLAKE2s_128: '..Hash.BLAKE2b_160(txt))
print('BLAKE2s_160: '..Hash.BLAKE2b_256(txt,'your key'))
print('BLAKE2s_224: '..Hash.BLAKE2b_384(txt,'your key','salt'))
print('BLAKE2s_256: '..Hash.BLAKE2b_512(txt))
```

```none
BLAKE2s_128: cb5f50cca5f56f28b7d885c345ff65de
BLAKE2s_160: 2e62d181fb02ca59cb3f6c99cfb7724084a05bc6
BLAKE2s_224: 7c6be85fe4ca3254c72d2c2f5f19bb87ad74598045d582c687653688
BLAKE2s_256: ec9db904d636ef61f1421b2ba47112a4fa6b8964fd4a0a514834455c21df7812
```

### BLAKE3

> string Hash.BLAKE3(string Input, string Key, number Bytes)

Returns the given `string` with hash using the BLAKE3 algorithm.

### BLAKE3\_derive

> string Hash.BLAKE3_kdf(string Input, string Key, number Bytes)

Returns the given `string` with hash using the BLAKE3-derive algorithm.

### Example

```lua
local txt='Hello, World!'
print('BLAKE3: '..Hash.BLAKE3(txt,nil,64))
print('BLAKE3_kdf: '..Hash.BLAKE3_kdf(txt,'your key'))
```

```none
BLAKE3: 288a86a79f20a3d6dccdca7713beaed178798296bdfa7913fa2a62d9727bf8f8d7f01a496647e626c0d07fa6a060cbe38bf116e3a05f489a9720924b875f1677
BLAKE3_kdf: 39db63021550aa3addb1dd8c9b5d904ab1c09e7f8f70fe5c571cc2ff5da58730
```

## AES (_Advanced Encryption Standard_)
### GeneratorKey

> string GeneratorKey(void)

Returns a 256 bit, Base64 encoded, encryption key. You can use this key for the encryption process.

### Encrypt

> string AES.Encrypt(string Input, string Key)

Returns the `secret` "message" encrypted via AES, EBC-based encryption.

### Decrypt

> string AES.Decrypt(string Input, string Key)

Returns the encrypted `secret` in a decrypted form. Follows the same rules as encrypt (see above).

### Example

```lua
local text='Hello, World!'
local key='your key'or AES.GeneratorKey()
local encrypt=AES.Encrypt(text,key)
local decrypt=AES.Decrypt(encrypt,key)

print('Orignal: '..text)
print('Encrypt: '..encrypt)
print('Decrypt: '..decrypt)
```

```none
Orignal: Hello, World!
Encrypt: b6e1ed91b12e119d1c0be5f82d7fdf59
Decrypt: Hello, World!
```

## Base64
### Encode

> string Base64.Encode(string Input)

Returns a Base64 encoded `string`

### Decode

> string Base64.Decode(string Input)

Returns a Base64 decoded `string`

### Example

```lua
local txt='Hello, World!';
local encode=Base64.Encode(txt);
local decode=Base64.Decode(encode);

print('Text Original: '..txt);
print('Base64 Encode: '..encode);
print('Base64 Decode: '..decode);
```
Output:
```none
Text Original: Hello, World!
Base64 Encode: SGVsbG8sIFdvcmxkIQ==
Base64 Decode: Hello, World!
```

***