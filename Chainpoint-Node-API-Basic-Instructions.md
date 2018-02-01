This document explains how to communicate directly with a Chainpoint Node to create and verify Chainpoint proofs using only simple HTTP API calls.

These simple HTTP API calls allow you to interact with Chainpoint using any programming language or script that supports simple HTTP calls. For more complex scenarios we recommend using a client library such as our [chainpoint-client-js](https://github.com/chainpoint/chainpoint-client-js) for Node.js

## Chainpoint Node service discovery
The first step is to acquire the IP addresses of some Nodes on the network. The following URLs will provide a list of five public Chainpoint Nodes. The list of nodes is updated periodically.

```
https://a.chainpoint.org/nodes/random
https://b.chainpoint.org/nodes/random
https://c.chainpoint.org/nodes/random
```

Use any of resulting IP addresses to make your Node API requests. We recommend submitting your hashes to multiple Nodes. This ensures you’re able to retrieve a proof if one of the nodes goes offline.


## Node HTTP API endpoints

Each Chainpoint Node has a REST API offering all the functions necessary to create and verify Chainpoint proofs. The three most useful endpoints are:


- Submit Hashes - submit one or more hashes, and receive hash ids in response.
- Get Proofs - retrieve one or more proofs, based on the provided hash ids.
- Verify Proofs - submit a proof to a Node for verification, and receive the verification result. 

## Chainpoint Node API Documentation

You’ll find the full Chainpoint Node REST API documentation at SwaggerHub: 
https://app.swaggerhub.com/apis/chainpoint/node/1.0.0

SwaggerHub provides sample request and response data. You can also test the API calls in the browser, and generate basic API wrappers for over 30 development environments.


## Basic Tutorial to Create a Chainpoint Proof

Creating a Chainpoint proof is a multistep process that can take up two hours to complete. This tutorial walks you through the basic steps.

### Step 1 - Create a Hash

Create a SHA-256 hash of the content you’d like to anchor to the Chainpoint and Bitcoin blockchains.

### Step 2 - Submit a Hash

Submit your hash to a Node’s `POST /hashes` endpoint. The API’s JSON response will include a `hash_id_node` property, which is the unique identifier for your Chainpoint Proof.

### Step 3 - Retrieve a partial Chainpoint Proof

Wait ~15 seconds for your hash to be anchored to the Chainpoint Calendar. Retrieve the proof for that hash using the Node’s `GET /proofs/:hash_id` endpoint. You must request the proof from the same Node that you submitted the hash to. You will now have a partial Chainpoint proof. This proof points to the Chainpoint Calendar blockchain. 

### Step 4 - Retrieve a full Chainpoint Proof

It can take up to two hours to publish a Bitcoin transaction and wait for that transaction to confirm sufficiently. Chainpoint waits for 6 confirmations of a Bitcoin transaction to ensure its permanence on the Bitcoin blockchain. After two hours, once again, retrieve the proof using the Node’s `GET /proofs/:hash_id` endpoint. You will receive an updated version of your proof containing new information anchoring your hash to the Bitcoin blockchain in addition to the Calendar anchor.

### Step 5 - Verify a Chainpoint Proof

At any time, you may submit your proof to a Node’s `POST /verify` endpoint.  Any Node on the network will be able to perform a verification of your proof. The API response will let you know if the proof is valid or not. The verify function will verify both the partial and full Chainpoint proofs.