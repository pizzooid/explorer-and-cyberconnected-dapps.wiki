[Recommended Following List API Doc on CyberConnect](https://docs.cyberconnect.me/recommended-following-list)

## Example Query #1

cURL

```bash
curl 'https://api.cybertino.io/connect/' -H 'Accept-Encoding: gzip, deflate, br' -H 'Content-Type: application/json' -H 'Accept: application/json' -H 'Connection: keep-alive' -H 'DNT: 1' -H 'Origin: https://api.cybertino.io' --data-binary '{"query":"query {\n  recommendations(address: \"0x8ddD03b89116ba89E28Ef703fe037fF77451e38E\") {\n    data {\n      list {\n        address\n        recommendationReason\n      }\n    }\n  }\n}"}' --compressed
```

Axios

```javascript
async function getRequest() {
  let headers = {
    "curl https": "://api.cybertino.io/connect/' Accept-Encodinggzip, deflate, br' -H 'Content-Type: application/json' -H 'Accept: application/json' -H 'Connection: keep-alive' -H 'DNT: 1' -H 'Origin: https://api.cybertino.io' --data-binary '{\"query\":\"query {n  recommendations(address: \"0x8ddD03b89116ba89E28Ef703fe037fF77451e38E\") {n    data {n      list {n        addressn        recommendationReasonn      }n    }n  }n}\"}' --compressed"
}

    const response = await axios({
        url: "https://api.cybertino.io/connect/",
        method: "GET",
        headers: headers
   })
}
```

```
query {
  recommendations(address: "0x8ddD03b89116ba89E28Ef703fe037fF77451e38E") {
    data {
      list {
        address
        recommendationReason
      }
    }
  }
}
```

## Example Query Output #1

```json
{
  "data": {
    "recommendations": {
      "data": {
        "list": [
          {
            "address": "0x33e536e1b620f21a6dc02e00a0f6ef7df778a547",
            "recommendationReason": "wearehiring.eth also followed them"
          },
          {
            "address": "0xf0d6999725115e3ead3d927eb3329d63afaec09b",
            "recommendationReason": "wearehiring.eth also followed them"
          },
          {
            "address": "0x78405afb7a6e124bcd52aa07e1e31c7f1812521d",
            "recommendationReason": "wearehiring.eth also followed them"
          },
          {
            "address": "0x1b2ef9d5db72ea1103fc24eedd2226477409383a",
            "recommendationReason": "wearehiring.eth also followed them"
          },
          {
            "address": "0x07268d7b3e591d2ed547840aeba16d4b70e77777",
            "recommendationReason": "bobchien.eth also followed them"
          },
          {
            "address": "0x3c8fe0930d5a67a5b58d8991f3dd5c5c97333951",
            "recommendationReason": "1pay.eth also followed them"
          },
          {
            "address": "0x84c6ed12b6fec50b4d4c89d379afb8cfef5b4e73",
            "recommendationReason": "wearehiring.eth also followed them"
          },
          {
            "address": "0x3c1d6deb260a173059e030fa29d053545e7bc821",
            "recommendationReason": "weny1z.eth also followed them"
          },
          {
            "address": "0x4124cf34f56fa151e05c91ace550ada0dd5aabd7",
            "recommendationReason": "wearehiring.eth also followed them"
          },
          {
            "address": "0xaa2f1afc79855bc11686a1a50013c1cedfeb52a9",
            "recommendationReason": "wearehiring.eth also followed them"
          },
          {
            "address": "0x4fafa767c9cb71394875c139d43aee7799748908",
            "recommendationReason": "wearehiring.eth also followed them"
          },
          {
            "address": "0xa282e1e4b96f88b1e545da856790b872617edd24",
            "recommendationReason": "spadequeen7.eth also followed them"
          },
          {
            "address": "0x983110309620d911731ac0932219af06091b6744",
            "recommendationReason": "yoyojin.eth also followed them"
          },
          {
            "address": "0xe3557fc6889388d0090abf1be96c83f12aae84f1",
            "recommendationReason": "wearehiring.eth also followed them"
          },
          {
            "address": "0xa9b36da931a19a7619b6bd5835a3765dccd7c298",
            "recommendationReason": "pisofa.eth also followed them"
          },
          {
            "address": "0xb0a72226ef8fe435cafbfcbef1624d3c49754045",
            "recommendationReason": "yoyojin.eth also followed them"
          },
          {
            "address": "0xa9336f96192140af9a62da3a28b778ee37a785ec",
            "recommendationReason": "yoyojin.eth also followed them"
          },
          {
            "address": "0xa94fc67b225e17e7db0633145ec9f8c11a80ac72",
            "recommendationReason": "yoyojin.eth also followed them"
          },
          {
            "address": "0xabbe6a8be097922f931157a6a4e5495cbf664f64",
            "recommendationReason": "yoyojin.eth also followed them"
          },
          {
            "address": "0xb1482f7b40aaee59800ec6fefd5d0ebdb343edf2",
            "recommendationReason": "yoyojin.eth also followed them"
          }
        ]
      }
    }
  }
}
```