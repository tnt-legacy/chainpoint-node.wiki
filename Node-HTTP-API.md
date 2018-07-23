## Node HTTP API Examples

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

### API Examples

The following `curl` samples have been 'prettified' with [jq](https://stedolan.github.io/jq/) for easier readbility.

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

You can request a Chainpoint Proof for a specific `hash_id_node` by passing it in as an argument in the path of the `GET` request (e.g. `GET /proofs/21e44280-8e2d-11e8-8690-0112cb9597ab`) or by passing in a `hashids` header composed of a `String` of comma separated `hash_id_node` values.

The HTTP response will contain an wrapper around the Chainpoint Proof(s) that are returned. It is important to note that this return value is not the Proof itself, it is a wrapper containing an `Array` of one or more `Objects`, each of which have a `proof` property which is the actual Chainpoint Proof.

Pro Tip: Proofs can be retrieved in the supported
[Chainpoint binary](https://github.com/chainpoint/chainpoint-binary) format by passing an appropriate `Accept` header with your request.

Binary

```
...
-H 'Accept: application/vnd.chainpoint.json+base64'
...
```

JSON

```
...
-H 'Accept: application/vnd.chainpoint.ld+json'
...
```

Example:

```
curl -s -X GET "http://35.230.179.171/proofs/e0dab610-f553-11e7-963e-01d98c837763" -H "accept: application/vnd.chainpoint.ld+json" | jq

[
  {
    "hash_id_node": "e0dab610-f553-11e7-963e-01d98c837763",
    "proof": {
      "@context": "https://w3id.org/chainpoint/v3",
      "type": "Chainpoint",
      "hash": "1957db7fe23e4be1740ddeb941ddda7ae0a6b782e536a9e00b5aa82db1e84547",
      "hash_id_node": "e0dab610-f553-11e7-963e-01d98c837763",
      "hash_submitted_node_at": "2018-01-09T15:43:46Z",
      "hash_id_core": "e13ea800-f553-11e7-8b26-01bc617b4481",
      "hash_submitted_core_at": "2018-01-09T15:43:46Z",
      "branches": [
        {
          "label": "cal_anchor_branch",
          "ops": [
            {
              "l": "node_id:e0dab610-f553-11e7-963e-01d98c837763"
            },
            {
              "op": "sha-256"
            },
            {
              "l": "core_id:e13ea800-f553-11e7-8b26-01bc617b4481"
            },
            {
              "op": "sha-256"
            },
            {
              "l": "nist:1515512580:8be3a9cff9f539f430aa7218b5ad257f0652fe9881191e71633fbf00f4660c6e11c66476effaba612cb9fdc1ec58f543bc59d207b93581201da089c5d3d153be"
            },
            {
              "op": "sha-256"
            },
            {
              "r": "3451658019f4228cdc901130fd82cb8528580ce8af0291314fd30beea503ede5"
            },
            {
              "op": "sha-256"
            },
            {
              "l": "986692:1515512636:1:https://c.chainpoint.org:cal:986692"
            },
            {
              "r": "d5b9a270d3304d2f9912b1424409e98cb63a788c5cba55067a4e51a84b6dd07e"
            },
            {
              "op": "sha-256"
            },
            {
              "anchors": [
                {
                  "type": "cal",
                  "anchor_id": "986692",
                  "uris": [
                    "https://c.chainpoint.org/calendar/986692/hash"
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

#### Verify a Proof

Pass in the proof output from the previous step.

Pro Tip: You can extract just the proof from that previous command using `jq`. There are more examples of how to use `jq` [here](https://stedolan.github.io/jq/tutorial/).

```
curl -s -X GET "http://35.230.179.171/proofs/e0dab610-f553-11e7-963e-01d98c837763" -H "accept: application/vnd.chainpoint.ld+json" | jq '.[0].proof'
```

Submit that proof as part of the `proofs` Array to verify it:

```
curl -s -X POST \
  http://35.230.179.171/verify \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/json' \
  -d '{"proofs": [
{
  "@context": "https://w3id.org/chainpoint/v3",
  "type": "Chainpoint",
  "hash": "1957db7fe23e4be1740ddeb941ddda7ae0a6b782e536a9e00b5aa82db1e84547",
  "hash_id_node": "e0dab610-f553-11e7-963e-01d98c837763",
  "hash_submitted_node_at": "2018-01-09T15:43:46Z",
  "hash_id_core": "e13ea800-f553-11e7-8b26-01bc617b4481",
  "hash_submitted_core_at": "2018-01-09T15:43:46Z",
  "branches": [
    {
      "label": "cal_anchor_branch",
      "ops": [
        {
          "l": "node_id:e0dab610-f553-11e7-963e-01d98c837763"
        },
        {
          "op": "sha-256"
        },
        {
          "l": "core_id:e13ea800-f553-11e7-8b26-01bc617b4481"
        },
        {
          "op": "sha-256"
        },
        {
          "l": "nist:1515512580:8be3a9cff9f539f430aa7218b5ad257f0652fe9881191e71633fbf00f4660c6e11c66476effaba612cb9fdc1ec58f543bc59d207b93581201da089c5d3d153be"
        },
        {
          "op": "sha-256"
        },
        {
          "r": "3451658019f4228cdc901130fd82cb8528580ce8af0291314fd30beea503ede5"
        },
        {
          "op": "sha-256"
        },
        {
          "l": "986692:1515512636:1:https://c.chainpoint.org:cal:986692"
        },
        {
          "r": "d5b9a270d3304d2f9912b1424409e98cb63a788c5cba55067a4e51a84b6dd07e"
        },
        {
          "op": "sha-256"
        },
        {
          "anchors": [
            {
              "type": "cal",
              "anchor_id": "986692",
              "uris": [
                "https://c.chainpoint.org/calendar/986692/hash"
              ]
            }
          ]
        }
      ]
    }
  ]
}
]}' | jq


[
  {
    "proof_index": 0,
    "hash": "1957db7fe23e4be1740ddeb941ddda7ae0a6b782e536a9e00b5aa82db1e84547",
    "hash_id_node": "e0dab610-f553-11e7-963e-01d98c837763",
    "hash_submitted_node_at": "2018-01-09T15:43:46Z",
    "hash_id_core": "e13ea800-f553-11e7-8b26-01bc617b4481",
    "hash_submitted_core_at": "2018-01-09T15:43:46Z",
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
