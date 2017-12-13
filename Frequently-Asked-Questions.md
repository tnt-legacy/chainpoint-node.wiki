# Frequently Asked Questions

## Node Registration

### How much TNT balance is required to register a Node?

Currently, you need a minimum balance of 5000 TNT assigned to the Ethereum address you are trying to register your Node with.

### What are the current TNT rewards?

A single node will receive 1,000 TNT every thirty minutes. The Node that will receive this reward is chosen randomly once every thirty minutes from the list of eligible Nodes. Nodes that are eligible for rewards must have passed all audit checks for the last two hours. Only one Node is chosen for each thirty minute reward period.

### How is the new registration handling my old Auth (HMAC) keys?

Nodes now have a new registration table. All previous HMAC Auth keys are no longer valid and can be discarded. You will be issued a new Auth key on successful registration. You are encouraged to back this key up with `make auth-keys`.

### I see a message in the logs like: "INFO : App : Performing daily Auto-restart... error Command failed with exit code 1."

The current implementation of the Node application firewall requires a restart of the Node.js server process to pick up changes to the IP block list. This will happen once per day at a random time for each Node. This is to be considered normal operating behavior and doesn't need to be reported. Docker will automatically restart the process within a few seconds.

### When I try to register my Node I see an Error “Maximum number of Node registrations has been reached” (status code 403)?

The number of nodes that can register has been temporary limited. We will periodically increase the maximum registered Nodes. Please try again later.

### When I try to register my Node I see an Error “Node version `1.2.0` or greater required” (status code 426)?

To register, you must run the latest supported version of the Node software. Please upgrade and try again.

### When I try to register my Node I see an Error “TNT address `ETH_ADDRESS` does not have the minimum balance of `5000` TNT for Node operation” (status code 403)?

The Ethereum address associated with your Node does not have the minimum required TNT balance. Please assign TNT to this address before trying again.

### When I try to register my Node I see an Error “the Ethereum address provided is already registered” (status code 409)?

Registration requires each Node to have a unique Ethereum address. Please create a new address, send the proper minimum balance of TNT to the address, and try again.

### When I try to register my Node I see an Error “the public URI provided is already registered” (status code 409)?

Registration requires each Node to provide a unique IPv4 address. Please ensure that the public URI in your `.env` file is unique to your Node, and try again.

### When I try to register my Node, I see errors with status code 429, what does this mean?

The 429 status code indicates that your have exceeded the permissible rate limits for our API. This will clear according to the rate limit rules automatically over time for your IP address.

## Installation/Setup

### How much RAM does my Node server need?

Nodes should have at least 1GB of RAM available. Servers with less than 1GB of RAM will likely need at least a swap file configured, but may not perform as well. See other answers related to RAM on this page.

### Can I run more than one Node on a single server using a single IP address?

We do not recommend, encourage or provide support for this configuration. We do not allow Nodes to register that do not have a unique public IP address specified in their configuration. We do not allow Nodes to register with DNS names (which may mask the use of a single server to host multiple Nodes).

Running more than one Node on a single server is not aligned with our mission to provide an efficient infrastructure for anchoring hashes of data to public blockchains at scale.

### How do I edit the `.env` file?

One of the simplest tools for editing files is called `nano`. Check out the following links for some potentially helpful information.

* [Linux Commands for Beginners: 05 - Nano](https://www.youtube.com/watch?v=45KO4KO2DTo)
* [The Beginner’s Guide to Nano, the Linux Command-Line Text Editor](https://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/)

### How do I use SSH?

SSH is an essential tool when logging into remote servers. These days its hard to do it without SSH. The following guide from Digital Ocean is pretty helpful in getting started. Using SSH is a deep topic, but don't be afraid you can learn the essentials for logging in to a server securely in a little while.

* [SSH Essentials: Working with SSH Servers, Clients, and Keys](https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys)

### How do I make sure my system time is accurate?

Linux servers use a system service known as the Network Time Protocol (NTP) for synchronizing themselves to extremely accurate time sources. It is quite easy to setup a server so that it will stay within milliseconds of the International Atomic Clocks.

For Chainpoint Nodes we recommend using the public NTP time servers provided by Google. This will ensure that your servers are as close to Tierion Core server time as possible. Your Node will be continuously audited to ensure that it is within tolerances. Please take a moment to setup NTP to ensure you stay eligible for rewards over time.

* [Google Public NTP](https://developers.google.com/time/)
* [How to Configure NTP for Use in the NTP Pool Project on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-configure-ntp-for-use-in-the-ntp-pool-project-on-ubuntu-16-04)

### How do I upgrade a Node?

Node's are periodically updated. The process of upgrading a Node is relatively simple.

```
# cd into your Node directory
cd ~/chainpoint-node

# stop your Node if running
make down

# pull the update to the repository
git pull

# start your Node again
make up

# check the logs to see that everything is running ok
# and type 'control - c' when done watching logs
make logs
```

You can do it with a single-line command as well if you prefer.

```
cd ~/chainpoint-node && make down && git pull && make up && make logs
```

Versions of the Node software higher than `1.1.7` also have a `make upgrade` task that performs the same command.

## TNT Rewards, Balances and Credits

### Is it possible to receive a TNT reward if my Node has not received any hashes?

Yes.

### I sent too much TNT which were converted to credits. I changed my mind, can I have them back?

Sorry, no undo's in Blockchain.

### Can I check the credit balance on my Node?

Please upgrade to the latest Node release. You will now see reflected in the logs your current credit balance. It will be displayed after every HTTP call to the Core API that submits a hash. The log entry will look like:

```
chainpoint-node_1  | 2017-09-17T21:54:08.511567316Z Hash submitted to Core: hash_id_core: bb4fa780-9bf2-11e7-8050-018a1e20efd3 remaining credits: 200
```

### Can I check the health of my Node in the audit system?

Update: Node health checks are temporarily unavailable.

Yes, but this HTTP endpoint to access this information may be rate-limited to prevent abuse.

Visit one of the following, replacing `ETH_ADDRESS` with the Ethereum address your Node is registered with (starting with `0x`):

```
https://a.chainpoint.org/nodes/ETH_ADDRESS
https://b.chainpoint.org/nodes/ETH_ADDRESS
https://c.chainpoint.org/nodes/ETH_ADDRESS
```

### Has my Node been selected to receive a TNT reward?

Check the Etherscan.io page for `Token Transfers` for your Node's address. If you have received any TNT rewards you will see an `IN` transfer of `Tierion Network Token`.

`https://etherscan.io/address/0xYOUR_ETHEREUM_ADDRESS_HERE#tokentxns`

## Operating and Monitoring a Node

### I am seeing `WARNING : Orphan container` messages in the logs.

We utilize two `docker-compose.yaml` files, one for the main application, and one that is only used if `ntpd` is not running on your system. In such a case we'll start an `ntpd` daemon in a docker container for you. When shutting down the main Node application Docker Compose will complain about this `orphan container` (which is not managed by the primary config). This warning can be safely ignored (the Docker team is working on a fix for this).

### I am seeing `Range Error, Array Buffer allocation failed...` messages in the logs. What gives?

This may be memory related.

You might want to increase the RAM on your server and/or add a Swap file. See [https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04)

### I am seeing `Killed` or `Error 137` in my Node logs.

This likely means that your Node has been killed by the Linux OOM (Out Of Memory) reaper. See [https://bobcares.com/blog/error-137-docker/](https://bobcares.com/blog/error-137-docker/)

You might want to increase the RAM on your server and/or add a Swap file. See [https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04)

### Has my Node received any hashes?

You can scan your logs for an entry that shows `aggregation` events. Aggregation is what happens when one or more hashes come in, and new Merkle tree is built.

`[sudo] sudo docker-compose logs -t | grep -i 'Building aggregation tree'`

### How can I find and backup my private Node Authentication Key?

Documentation on the import/export of authentication keys can be found in the [README](https://github.com/chainpoint/chainpoint-node#node-authentication-keys).

This authentication key is also put in the logs for your Node when it starts. The best way to find it is to run the following command in your `chainpoint-node` directory.

`[sudo] docker-compose logs -t | grep -i 'private auth key'`

The need to add the `sudo` command at the beginning is dependent on how your system `docker-compose` is setup. Try it without it first, and add it if you see permission errors.

Once you see the entry, copy the entire line, or just the hexadecimal secret, somewhere safe.

### How can I re-import my private Node Authentication Key if I've moved to a new machine or wiped my data?

Documentation on the import/export of authentication keys can be found in the [README](https://github.com/chainpoint/chainpoint-node#node-authentication-keys).

### How can I escape from viewing `make logs`?

Press the `control` + `c` keys at the same time.

### I see an error like `ERROR: Couldn't connect to Docker daemon at http+docker://localunixsocket`. Help?

If you see an error such as:

```
ERROR: Couldn't connect to Docker daemon at http+docker://localunixsocket - is it running?

If it's at a non-standard location, specify the URL with the DOCKER_HOST environment variable
```

This likely means that you tried to run a Docker command but your local user doesn't have permissions to control Docker or `docker-compose`. Try adding `sudo` at the front of your command.
