[Following and Followers List Doc](https://docs.cyberconnect.me/following-and-followers-list)

## Example GraphQL Query #1

cURL

```bash
curl 'https://api.cybertino.io/connect/' -H 'Accept-Encoding: gzip, deflate, br' -H 'Content-Type: application/json' -H 'Accept: application/json' -H 'Connection: keep-alive' -H 'DNT: 1' -H 'Origin: https://api.cybertino.io' --data-binary '{"query":"query {\n  identity(address: \"0x0c493e5fb71428ba99edcb1bbccd925fdd1f48e0\") {\n    ens\n    address\n    followingCount\n    followerCount\n    followers {\n      list {\n        address\n      }\n    }\n    followings {\n      list{\n        address\n      }\n    }\n  }\n}"}' --compressed
```

Axios

```javascript
async function getRequest() {
  let headers = {
    "curl https": "://api.cybertino.io/connect/' Accept-Encodinggzip, deflate, br' -H 'Content-Type: application/json' -H 'Accept: application/json' -H 'Connection: keep-alive' -H 'DNT: 1' -H 'Origin: https://api.cybertino.io' --data-binary '{\"query\":\"query {n  identity(address: \"0x0c493e5fb71428ba99edcb1bbccd925fdd1f48e0\") {n    ensn    addressn    followingCountn    followerCountn    followers {n      list {n        addressn      }n    }n    followings {n      list{n        addressn      }n    }n  }n}\"}' --compressed"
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
  identity(address: "0x0c493e5fb71428ba99edcb1bbccd925fdd1f48e0") {
    ens
    address
    followingCount
    followerCount
    followers {
      list {
        address
      }
    }
    followings {
      list{
        address
      }
    }
  }
}
```

## Example Query Output #1

```json
{
  "data": {
    "identity": {
      "ens": "",
      "address": "0x0c493e5fb71428ba99edcb1bbccd925fdd1f48e0",
      "followingCount": 92,
      "followerCount": 47,
      "followers": {
        "list": [
          {
            "address": "0x0017f7adf1b404298efa3015ca0b56961fea4c34"
          },
          {
            "address": "0x058c802a37b0cece77277a2776b56909e3cd3838"
          },
          {
            "address": "0x05cbc3e7ede3785e322f17fe5a26da622e2b7c1c"
          },
          {
            "address": "0x0644161438ce1e23f050573d0e45a86b98910425"
          },
          {
            "address": "0x09e95552456b177d9ee103ec96fcb37344a7cb3d"
          },
          {
            "address": "0x0cc4cfacfbfda1ff5ea003e5a59d17b4c55a5050"
          },
          {
            "address": "0x0d8c1eb0f4800b16b229453f1904aa96913f94d2"
          },
          {
            "address": "0x1090529cbf3c1e774e185e817a8be27b0118d1a6"
          },
          {
            "address": "0x11a7dcf5beb6c04e6ae72c74870c6ca3f0d1afd9"
          },
          {
            "address": "0x156dd612e9dfb0b448b6a164e14b36634ba86dcb"
          },
          {
            "address": "0x15a0dd1792de80f88573ab3f4b1a2e996f917ba0"
          },
          {
            "address": "0x19ab096040f13cfa6a18ab2e0ca786bdfe8eacd0"
          },
          {
            "address": "0x1dd779850b584e10e8f95b03a2a86b90b312d75d"
          },
          {
            "address": "0x1edcd6be0b63316a75f79cb970401746958dcf11"
          },
          {
            "address": "0x23c1c430cded2aabd91c086b6db5e5ea52315170"
          },
          {
            "address": "0x2f1aa4fa1c42883f43e91726e16115b3a4bf69b3"
          },
          {
            "address": "0x372af91d4254d298606561cc29dd689851916ab0"
          },
          {
            "address": "0x3a453318fbece65efc62fc3a8c6ade2a97b65f8c"
          },
          {
            "address": "0x3e7f4c9f08c5cf5a58e58c41201342ca43550c0b"
          },
          {
            "address": "0x604b79eb602ed52c814d90f353c8f10057731302"
          }
        ]
      },
      "followings": {
        "list": [
          {
            "address": "0x0029566ff9fea60fb57c8f27bf631384fef2bccf"
          },
          {
            "address": "0x02547a0c138e6b740511a4aa9028aa686526a638"
          },
          {
            "address": "0x02a5c980029cb470ac89df2e2de1cf453aee6558"
          },
          {
            "address": "0x04631ba864538191a90aeabb2c060832f2b8e959"
          },
          {
            "address": "0x058c802a37b0cece77277a2776b56909e3cd3838"
          },
          {
            "address": "0x0644161438ce1e23f050573d0e45a86b98910425"
          },
          {
            "address": "0x09e95552456b177d9ee103ec96fcb37344a7cb3d"
          },
          {
            "address": "0x0cc4cfacfbfda1ff5ea003e5a59d17b4c55a5050"
          },
          {
            "address": "0x0e40e1e01351861c90d8f28ba4d8b1c11fb61898"
          },
          {
            "address": "0x1090529cbf3c1e774e185e817a8be27b0118d1a6"
          },
          {
            "address": "0x11a7dcf5beb6c04e6ae72c74870c6ca3f0d1afd9"
          },
          {
            "address": "0x14408e4706f68ab5af95d3dd81ce926145050e5b"
          },
          {
            "address": "0x148d59faf10b52063071eddf4aaf63a395f2d41c"
          },
          {
            "address": "0x1edcd6be0b63316a75f79cb970401746958dcf11"
          },
          {
            "address": "0x22f6167a22c1765e2e9d124b61d6d723053a7ff1"
          },
          {
            "address": "0x255c90b54f316d06503cdafe4265d381cf29e6b4"
          },
          {
            "address": "0x2e7b05c3de55ab1533c7d951727965355a7d0685"
          },
          {
            "address": "0x2f1aa4fa1c42883f43e91726e16115b3a4bf69b3"
          },
          {
            "address": "0x305f3af8d6fed19d0f63c0be739f65097cb3faa6"
          },
          {
            "address": "0x3407f74b94f6c4c1580ce2d42fe778372478be0f"
          }
        ]
      }
    }
  }
}
```

## Example Query Search #2

Taking an address from the 2nd item in the Followers list at the above record

```bash
curl 'https://api.cybertino.io/connect/' -H 'Accept-Encoding: gzip, deflate, br' -H 'Content-Type: application/json' -H 'Accept: application/json' -H 'Connection: keep-alive' -H 'DNT: 1' -H 'Origin: https://api.cybertino.io' --data-binary '{"query":"query {\n  identity(address: \"0x058c802a37b0cece77277a2776b56909e3cd3838\") {\n    ens\n    address\n    followingCount\n    followerCount\n    followers {\n      list {\n        address\n      }\n    }\n    followings {\n      list{\n        address\n      }\n    }\n  }\n}"}' --compressed
```

Axios

```javascript
async function getRequest() {
  let headers = {
    "curl https": "://api.cybertino.io/connect/' Accept-Encodinggzip, deflate, br' -H 'Content-Type: application/json' -H 'Accept: application/json' -H 'Connection: keep-alive' -H 'DNT: 1' -H 'Origin: https://api.cybertino.io' --data-binary '{\"query\":\"query {n  identity(address: \"0x058c802a37b0cece77277a2776b56909e3cd3838\") {n    ensn    addressn    followingCountn    followerCountn    followers {n      list {n        addressn      }n    }n    followings {n      list{n        addressn      }n    }n  }n}\"}' --compressed"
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
  identity(address: "0x058c802a37b0cece77277a2776b56909e3cd3838") {
    ens
    address
    followingCount
    followerCount
    followers {
      list {
        address
      }
    }
    followings {
      list{
        address
      }
    }
  }
}
```

## Example Output Query #2

```json
{
  "data": {
    "identity": {
      "ens": "",
      "address": "0x058c802a37b0cece77277a2776b56909e3cd3838",
      "followingCount": 27,
      "followerCount": 37,
      "followers": {
        "list": [
          {
            "address": "0x03edd76c30398a47b61857138d1197cad32db02f"
          },
          {
            "address": "0x04ee42c2914576d3479627b1d21365c20a63d8bc"
          },
          {
            "address": "0x0c493e5fb71428ba99edcb1bbccd925fdd1f48e0"
          },
          {
            "address": "0x1090529cbf3c1e774e185e817a8be27b0118d1a6"
          },
          {
            "address": "0x1220a188e8800d087b265ff186ccac887e54c990"
          },
          {
            "address": "0x1c94f91f20cca4fb0a59db3b27f05a59009ade8c"
          },
          {
            "address": "0x22f6167a22c1765e2e9d124b61d6d723053a7ff1"
          },
          {
            "address": "0x3519efb7c2dec986d818d0f78a99512f9e3c294b"
          },
          {
            "address": "0x372af91d4254d298606561cc29dd689851916ab0"
          },
          {
            "address": "0x3c8af873ccf3379491750835130d1d81beecc9c3"
          },
          {
            "address": "0x40393bfa904dd3bafdf909650d079be1da820728"
          },
          {
            "address": "0x492218586846adf4a75c0000fde183b265ce8a30"
          },
          {
            "address": "0x4bc42289b5002f4bd9c1bae81c0bd85a4a95e52a"
          },
          {
            "address": "0x513209152789bea7a85ace510a50375dff876648"
          },
          {
            "address": "0x513b1376348437becfe6c5849de207e265886132"
          },
          {
            "address": "0x66cc56b384d3036b41cec9878fd66c5fae5dc70b"
          },
          {
            "address": "0x6b2054150e98e3fd459f046dbd29cdec37c984d6"
          },
          {
            "address": "0x779169bb1774f138625fb334003cfce76bf434a8"
          },
          {
            "address": "0x819fec659e1c225ce330b02e01f1e4c629e92a7a"
          },
          {
            "address": "0x84822f4d6f5e50c760059d6ae1f7979f511e2350"
          }
        ]
      },
      "followings": {
        "list": [
          {
            "address": "0x0029566ff9fea60fb57c8f27bf631384fef2bccf"
          },
          {
            "address": "0x03edd76c30398a47b61857138d1197cad32db02f"
          },
          {
            "address": "0x04ee42c2914576d3479627b1d21365c20a63d8bc"
          },
          {
            "address": "0x0aa5973f2614dccfbe53c8273da22502d7e4fbd5"
          },
          {
            "address": "0x0c493e5fb71428ba99edcb1bbccd925fdd1f48e0"
          },
          {
            "address": "0x0c78df329571a4f08d4e9a9d627f6e099721978d"
          },
          {
            "address": "0x1e87390264968b82c180df2f295192465a40afcd"
          },
          {
            "address": "0x22f6167a22c1765e2e9d124b61d6d723053a7ff1"
          },
          {
            "address": "0x22fb9b33df65dea5399071b7bdfc81fcbf900ca3"
          },
          {
            "address": "0x2e0b8f42a7cf08534c90ea62bd0180cf236b6b6b"
          },
          {
            "address": "0x350225b9f4406d8d11483b081fed13e04ed2865c"
          },
          {
            "address": "0x3519efb7c2dec986d818d0f78a99512f9e3c294b"
          },
          {
            "address": "0x3ae7783b7fa466e2c9197e60c05c84d6683cbc53"
          },
          {
            "address": "0x3c8af873ccf3379491750835130d1d81beecc9c3"
          },
          {
            "address": "0x40393bfa904dd3bafdf909650d079be1da820728"
          },
          {
            "address": "0x4cb40bb36fe85a24dcb36fc1deeb997b3534f2a1"
          },
          {
            "address": "0x513209152789bea7a85ace510a50375dff876648"
          },
          {
            "address": "0x6802925515f16cb6ffa3c8524e9b9b6f10e5f50f"
          },
          {
            "address": "0x6cc78b968d25c4f9cf82d835418a33f69b5fce6b"
          },
          {
            "address": "0x84822f4d6f5e50c760059d6ae1f7979f511e2350"
          }
        ]
      }
    }
  }
}
```
