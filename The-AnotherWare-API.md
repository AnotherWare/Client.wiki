Information that we end up doing or modifying to improve or optimize, don't forget, these are functions that everyone can do, it's not the best.

***

# Crypt Library
### All the encryption that Anotherlass can provide, being:

*   HASH
    *   [Sha/Md5](https://app.archbee.io/public/ibdg7erZcpVd41XkYTkOX/1sNpcZL4MrK0NbRkBRac3)

    *   [Blake](https://app.archbee.io/public/ibdg7erZcpVd41XkYTkOX/oVgMEzFMnBm-x8cPM96Oz)

    *   [Shake/HMAC](https://app.archbee.io/public/ibdg7erZcpVd41XkYTkOX/nop8n-E7sYiPH1SkVS-KU)

*   [AES](https://app.archbee.io/public/ibdg7erZcpVd41XkYTkOX/7YoqDVSW83RKUGZ_Qx_Sz)

*   [HEX](https://app.archbee.io/public/ibdg7erZcpVd41XkYTkOX/6wdor5FPEs_A6c-4OwlFc)

*   [Base64](https://app.archbee.io/public/ibdg7erZcpVd41XkYTkOX/JWFI-8CFrFropuDQEgPHz)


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