A Chainpoint Node exposes a public HTTP API that can:

* accept new hashes
* retrieve proofs with a hash ID
* verify proofs
* provide configuration and audit info
* provide verified calendar info

### API Documentation

The Node HTTP API has been documented using Swagger.
[https://app.swaggerhub.com/apis/chainpoint/node/1.0.0](https://app.swaggerhub.com/apis/chainpoint/node/1.0.0)

You can also use SwaggerHub to execute sample requests, and it will show you the `curl` commands needed to test out the API yourself.

Additionally, there are a number of [RunKit](https://runkit.com/tierion) examples, some of which demonstrate the use of the [Chainpoint JavaScript client](https://github.com/chainpoint/chainpoint-client-js). If you are using that JS client it is less necessary to understand all of the details on this page as it handles all of this for you.

### API Examples

The output of the `curl` samples provided here have been 'pretty printed' with the excellent [jq](https://stedolan.github.io/jq/) tool for easier readability. You can strip off the `| jq` portion of most of the example commands if you don't wish to install or use it.

#### Discovering a Node

Before interacting with a Node in the Chainpoint Network, it is necessary to discover a currently healthy set of Nodes. The Chainpoint Network provides a service discovery mechanism to identify both available `Core` endpoints, and from each Core can be discovered a list of healthy Nodes.

Step 1 : Discover available Core domains via DNS `TXT` records. At the moment this returns:

```shell
dig -t TXT _core.addr.chainpoint.org +short

"a.chainpoint.org"
"b.chainpoint.org"
"c.chainpoint.org"
```

Step 2 : Use one of the Core domains to discover available Nodes that are considered healthy using the Core `GET /nodes/random` endpoint. This will return an `Array` of `JSON` `Objects`, each of which will have a `public_uri` property representing a URI that can be used as the Base for all of the Node API requests documented below.

Example using `a.chainpoint.org`:

```shell
curl -s -X GET https://a.chainpoint.org/nodes/random | jq

[
  {
    "public_uri": "http://x.x.x.x"
  },
  {
    "public_uri": "http://y.y.y.y"
  }
]
```

#### Submitting Hash(es)

Submit a single hash, or an Array of hashes at once using the `POST /hashes` API passing in a JSON body. The `hashes` property must be represented as an Array of  Hexadecimal strings. You must submit at least `1`, and no more than `1,000`, hashes at a time. The HTTP response will include some useful meta information, and most importantly, a `hash_id_node` value which is a `Version 1 UUID` that can be used to retrieve a proof later.

```shell
curl -s -X POST http://35.230.179.171/hashes -H 'Accept: application/json' -H 'Content-Type: application/json' -d '{"hashes": ["1957db7fe23e4be1740ddeb941ddda7ae0a6b782e536a9e00b5aa82db1e84547"]}' | jq

{
  "meta": {
    "submitted_at": "2018-07-23T04:01:52Z",
    "processing_hints": {
      "cal": "2018-07-23T04:02:07Z",
      "btc": "2018-07-23T06:00:00Z"
    }
  },
  "hashes": [
    {
      "hash_id_node": "21e44280-8e2d-11e8-8690-0112cb9597ab",
      "hash": "1957db7fe23e4be1740ddeb941ddda7ae0a6b782e536a9e00b5aa82db1e84547"
    }
  ]
}
```

#### Retrieving Proof(s)

You can retrieve `1`, or as many as `1,000`, proofs in a single request to the `GET /proofs` or `GET /proofs/:hash_id_node` API endpoints. The `hash_id_node` value is the one provided in response to submitting a hash.

You can request a Chainpoint Proof for a specific `hash_id_node` by passing it in as an argument in the path of the `GET` request.

```
curl -s -X GET http://35.230.179.171/proofs/21e44280-8e2d-11e8-8690-0112cb9597ab
```

Alternatively, you can send a `hashids` request header composed of a `String` of comma separated `hash_id_node` values.

```
curl -s -X GET http://35.230.179.171/proofs -H 'hashids: 21e44280-8e2d-11e8-8690-0112cb9597ab,33f81c40-8e31-11e8-8690-0147b5e52019'
```

When you make a request for a Chainpoint Proof it can be returned in one of two possible formats. A `JSON-LD` `Object`, or a `String` of `Base64` encoded binary data. These forms are described in more detail in the [Chainpoint binary](https://github.com/chainpoint/chainpoint-binary) repository. You can choose which format the Node API will return by passing an appropriate `Accept` header with your request. The default, as it is smaller to send over the wire, is `Base64` encoded binary.

Default (`Base64`)

```
curl -s -X GET http://35.230.179.171/proofs/21e44280-8e2d-11e8-8690-0112cb9597ab | jq
[
  {
    "hash_id_node": "21e44280-8e2d-11e8-8690-0112cb9597ab",
    "proof": "eJyNU0tuE0EQ5QgcgiWOq/rfs4rEFVixsaq6qvFIwbY8w28Z2LAkRwgJSkBskBBL7mGJw9B2PkCiCFaj6e736r1XVe/O98tyMeqr8cd8HFdDN52+tL3sLddPp2VO/WK17Bfj9IU9HV+v9POj66PTOQ3zzT5mH4VjVWPVsWJ0IKKcHYoIRVKgwDEZ9TZQVgD2RMkIoybnXfyypZn1MlssRTcPDKpzJsEkqZEJtkeTFDJMANEUzj5H4u87yPCcn/XjqBfIGY3fDGCaQJwY+xhcB9h58+SavizXO/oavfd/0rMxrtF7QFuSDanepN8i76I/5zUtylyHozcfD4j14Guhg9n2aLmeXdydLFfDz3v3D48PNg93Snvp/sfl4Yfl6myY08T4sAPvdOzA//ZwE/x+0Q9jh94ai8kBdLHWIGBy9cb5UrUKRlMq+2JMrCa4GL0TMcU1BmtVMwaVxi6piDprIvjisVrMDKHVRBYrkEADYZNBLteoZfvNjCWwDbFoMgFdoFTLTYH7bLkNiVrNtplBaxtQE9Vago/F15jFJirqQLn9RyyCKbnkOCJzlluEzSVyZikugjYj2aL3qc2iVCUomUgckXXgY4g+iYNtlJyhdUCB821C1hZDrcYaUvRM1oOoD4Y4ZsdFqIXLzV0iUQO2CQu5aSRn2iKEWz1pd4AhuKu2eAwddldLWPZ+b992Gbs2WN0l4vB4vdm3QbkFrzlVyyLZVbAgAIk9cFSK2PJrQbY2UetBixY5xtJCUAvVu7/knF2M7HD0drfmJ63Yp8sp7uXssuzp83U/HG327pI4bShdCK2nl4DpdpN+AbZKagM=",
    "anchors_complete": [
      "cal"
    ]
  }
]
```

Explicit (`Base64`)

```
curl -s -X GET http://35.230.179.171/proofs/21e44280-8e2d-11e8-8690-0112cb9597ab -H 'Accept: application/vnd.chainpoint.json+base64' | jq
[
  {
    "hash_id_node": "21e44280-8e2d-11e8-8690-0112cb9597ab",
    "proof": "eJyNU0tuE0EQ5QgcgiWOq/rfs4rEFVixsaq6qvFIwbY8w28Z2LAkRwgJSkBskBBL7mGJw9B2PkCiCFaj6e736r1XVe/O98tyMeqr8cd8HFdDN52+tL3sLddPp2VO/WK17Bfj9IU9HV+v9POj66PTOQ3zzT5mH4VjVWPVsWJ0IKKcHYoIRVKgwDEZ9TZQVgD2RMkIoybnXfyypZn1MlssRTcPDKpzJsEkqZEJtkeTFDJMANEUzj5H4u87yPCcn/XjqBfIGY3fDGCaQJwY+xhcB9h58+SavizXO/oavfd/0rMxrtF7QFuSDanepN8i76I/5zUtylyHozcfD4j14Guhg9n2aLmeXdydLFfDz3v3D48PNg93Snvp/sfl4Yfl6myY08T4sAPvdOzA//ZwE/x+0Q9jh94ai8kBdLHWIGBy9cb5UrUKRlMq+2JMrCa4GL0TMcU1BmtVMwaVxi6piDprIvjisVrMDKHVRBYrkEADYZNBLteoZfvNjCWwDbFoMgFdoFTLTYH7bLkNiVrNtplBaxtQE9Vago/F15jFJirqQLn9RyyCKbnkOCJzlluEzSVyZikugjYj2aL3qc2iVCUomUgckXXgY4g+iYNtlJyhdUCB821C1hZDrcYaUvRM1oOoD4Y4ZsdFqIXLzV0iUQO2CQu5aSRn2iKEWz1pd4AhuKu2eAwddldLWPZ+b992Gbs2WN0l4vB4vdm3QbkFrzlVyyLZVbAgAIk9cFSK2PJrQbY2UetBixY5xtJCUAvVu7/knF2M7HD0drfmJ63Yp8sp7uXssuzp83U/HG327pI4bShdCK2nl4DpdpN+AbZKagM=",
    "anchors_complete": [
      "cal"
    ]
  }
]
```

Explicit (`JSON-LD`)

```
curl -s -X GET http://35.230.179.171/proofs/21e44280-8e2d-11e8-8690-0112cb9597ab -H 'Accept: application/vnd.chainpoint.ld+json' | jq
[
  {
    "hash_id_node": "21e44280-8e2d-11e8-8690-0112cb9597ab",
    "proof": {
      "@context": "https://w3id.org/chainpoint/v3",
      "type": "Chainpoint",
      "hash": "1957db7fe23e4be1740ddeb941ddda7ae0a6b782e536a9e00b5aa82db1e84547",
      "hash_id_node": "21e44280-8e2d-11e8-8690-0112cb9597ab",
      "hash_submitted_node_at": "2018-07-23T04:01:52Z",
      "hash_id_core": "21f75550-8e2d-11e8-b224-015013c8368f",
      "hash_submitted_core_at": "2018-07-23T04:01:52Z",
      "branches": [
        {
          "label": "cal_anchor_branch",
          "ops": [
            {
              "l": "node_id:21e44280-8e2d-11e8-8690-0112cb9597ab"
            },
            {
              "op": "sha-256"
            },
            {
              "l": "core_id:21f75550-8e2d-11e8-b224-015013c8368f"
            },
            {
              "op": "sha-256"
            },
            {
              "l": "nist:1532318400:7ff6d029f5245cfefd172cfb5c227f2647754dd2c425633ee916ed3c8d8cde432705c51f319b068361bd3d080e6a1013a49f7ec3a499b1c6b367ce826146a8fc"
            },
            {
              "op": "sha-256"
            },
            {
              "l": "b3b82ee3e93224133499e8affc657c5f79d38ace40eb7c571cd188484b71bb9d"
            },
            {
              "op": "sha-256"
            },
            {
              "l": "4001b9bdc470ed2c9315586b7dfea0c9aad4aa340576758d4011e8b902cbe0b9"
            },
            {
              "op": "sha-256"
            },
            {
              "l": "4beee9ff232ae15ba350de562ab794bcda231b6a88ade203b7169188a42da76f"
            },
            {
              "op": "sha-256"
            },
            {
              "l": "1801664:1532318516:1:https://c.chainpoint.org:cal:1801664"
            },
            {
              "r": "36eb683e98f3bdd94f030d008b50b7ea719e84135c5a99bee31b77c155e30f54"
            },
            {
              "op": "sha-256"
            },
            {
              "anchors": [
                {
                  "type": "cal",
                  "anchor_id": "1801664",
                  "uris": [
                    "https://c.chainpoint.org/calendar/1801664/hash"
                  ]
                }
              ]
            }
          ]
        }
      ]
    },
    "anchors_complete": [
      "cal"
    ]
  }
]
```

The HTTP response will contain a JSON wrapper around the Chainpoint Proof(s) that are returned. It is important to note that this return value is **not the Proof**, it is a wrapper containing an `Array` of one or more `Objects`, each of which have a `proof` property which is the actual Chainpoint Proof. This return format not only allows us to return multiple proofs at once, it also allows you to determine (without parsing the proof) which anchors each proof contains (e.g. `cal` or `cal, btc`). You **must** extract the Proof itself from this return structure before you pass it to the `POST /verify` step documented below.

```
[
  {
    "hash_id_node": "21e44280-8e2d-11e8-8690-0112cb9597ab",
    "proof": "THE_PROOF_WILL_BE_FOUND_HERE",
    "anchors_complete": [
      "cal"
    ]
  }
]
```

Pro Tip: If testing with `curl` you can extract just the proof from the return structure using `| jq '.[0].proof'`. There are more examples of how to use `jq` [here](https://stedolan.github.io/jq/tutorial/).

```
curl -s -X GET http://35.230.179.171/proofs/21e44280-8e2d-11e8-8690-0112cb9597ab | jq '.[0].proof'
"eJyNU0tuE0EQ5QgcgiWOq/rfs4rEFVixsaq6qvFIwbY8w28Z2LAkRwgJSkBskBBL7mGJw9B2PkCiCFaj6e736r1XVe/O98tyMeqr8cd8HFdDN52+tL3sLddPp2VO/WK17Bfj9IU9HV+v9POj66PTOQ3zzT5mH4VjVWPVsWJ0IKKcHYoIRVKgwDEZ9TZQVgD2RMkIoybnXfyypZn1MlssRTcPDKpzJsEkqZEJtkeTFDJMANEUzj5H4u87yPCcn/XjqBfIGY3fDGCaQJwY+xhcB9h58+SavizXO/oavfd/0rMxrtF7QFuSDanepN8i76I/5zUtylyHozcfD4j14Guhg9n2aLmeXdydLFfDz3v3D48PNg93Snvp/sfl4Yfl6myY08T4sAPvdOzA//ZwE/x+0Q9jh94ai8kBdLHWIGBy9cb5UrUKRlMq+2JMrCa4GL0TMcU1BmtVMwaVxi6piDprIvjisVrMDKHVRBYrkEADYZNBLteoZfvNjCWwDbFoMgFdoFTLTYH7bLkNiVrNtplBaxtQE9Vago/F15jFJirqQLn9RyyCKbnkOCJzlluEzSVyZikugjYj2aL3qc2iVCUomUgckXXgY4g+iYNtlJyhdUCB821C1hZDrcYaUvRM1oOoD4Y4ZsdFqIXLzV0iUQO2CQu5aSRn2iKEWz1pd4AhuKu2eAwddldLWPZ+b992Gbs2WN0l4vB4vdm3QbkFrzlVyyLZVbAgAIk9cFSK2PJrQbY2UetBixY5xtJCUAvVu7/knF2M7HD0drfmJ63Yp8sp7uXssuzp83U/HG327pI4bShdCK2nl4DpdpN+AbZKagM="
```

#### Verify Proof(s)

Each Chainpoint Node contains a full copy of the Chainpoint Calendar. This lightweight blockchain can be used to verify a proof created by any other Node. You can verify a proof by passing it to the Node's `POST /verify` endpoint, or if desired by performing [your own validation](https://github.com/chainpoint/chainpoint-node/wiki/Chainpoint-:-Verify-a-Proof-Directly-Using-Bitcoin) against a copy of the Bitcoin blockchain.

To verify using a Node, pass in the proof output from the previous step to the `POST /verify` endpoint. This endpoint expects a `JSON` `POST` body containing a `JSON` `Object` with a `proofs` property which is an `Array` of Chainpoint proofs in either `Base64 encoded binary, or `JSON-LD`.

Submit that proof as part of the `proofs` Array to verify it:

```curl
curl -s -X POST \
http://35.230.179.171/verify \
-H 'Content-Type: application/json' \
-d '{"proofs": ["BASE64_PROOF_STRING_GOES_HERE"]}' | jq
```

Base64 Example:

```
curl -s -X POST \
http://35.230.179.171/verify \
-H 'Content-Type: application/json' \
-d '{"proofs": ["eJyNU0tuE0EQ5QgcgiWOq/rfs4rEFVixsaq6qvFIwbY8w28Z2LAkRwgJSkBskBBL7mGJw9B2PkCiCFaj6e736r1XVe/O98tyMeqr8cd8HFdDN52+tL3sLddPp2VO/WK17Bfj9IU9HV+v9POj66PTOQ3zzT5mH4VjVWPVsWJ0IKKcHYoIRVKgwDEZ9TZQVgD2RMkIoybnXfyypZn1MlssRTcPDKpzJsEkqZEJtkeTFDJMANEUzj5H4u87yPCcn/XjqBfIGY3fDGCaQJwY+xhcB9h58+SavizXO/oavfd/0rMxrtF7QFuSDanepN8i76I/5zUtylyHozcfD4j14Guhg9n2aLmeXdydLFfDz3v3D48PNg93Snvp/sfl4Yfl6myY08T4sAPvdOzA//ZwE/x+0Q9jh94ai8kBdLHWIGBy9cb5UrUKRlMq+2JMrCa4GL0TMcU1BmtVMwaVxi6piDprIvjisVrMDKHVRBYrkEADYZNBLteoZfvNjCWwDbFoMgFdoFTLTYH7bLkNiVrNtplBaxtQE9Vago/F15jFJirqQLn9RyyCKbnkOCJzlluEzSVyZikugjYj2aL3qc2iVCUomUgckXXgY4g+iYNtlJyhdUCB821C1hZDrcYaUvRM1oOoD4Y4ZsdFqIXLzV0iUQO2CQu5aSRn2iKEWz1pd4AhuKu2eAwddldLWPZ+b992Gbs2WN0l4vB4vdm3QbkFrzlVyyLZVbAgAIk9cFSK2PJrQbY2UetBixY5xtJCUAvVu7/knF2M7HD0drfmJ63Yp8sp7uXssuzp83U/HG327pI4bShdCK2nl4DpdpN+AbZKagM="]}' | jq
```

The response from a `POST /verify` request will contain metadata about the verification status of each Chainpoint Proof provided including the anchors present in each proof and whether or not the Proof is considered valid when compared to the Node's Calendar data.

Verify Response Example:

```
[
  {
    "proof_index": 0,
    "hash": "1957db7fe23e4be1740ddeb941ddda7ae0a6b782e536a9e00b5aa82db1e84547",
    "hash_id_node": "21e44280-8e2d-11e8-8690-0112cb9597ab",
    "hash_submitted_node_at": "2018-07-23T04:01:52Z",
    "hash_id_core": "21f75550-8e2d-11e8-b224-015013c8368f",
    "hash_submitted_core_at": "2018-07-23T04:01:52Z",
    "anchors": [
      {
        "branch": "cal_anchor_branch",
        "type": "cal",
        "valid": true
      }
    ],
    "status": "verified"
  }
]
```