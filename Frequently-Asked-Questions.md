# Frequently Asked Questions

## Installation/Setup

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

## TNT and Credits

### Can I check the credit balance on my Node?

Yes, visit one of our Core clusters at the address:

* https://a.chainpoint.org/nodes/[YOUR_ETH_ADDRESS]
* https://b.chainpoint.org/nodes/[YOUR_ETH_ADDRESS]
* https://c.chainpoint.org/nodes/[YOUR_ETH_ADDRESS]

This will display information about your Node including its public address, how many credits it has, and some of its recent audit results. This will let you determine if your Node is considered healthy. The results are in JSON format, so if you are viewing this in a browser you might want to use something like the [json-viewer](https://github.com/tulios/json-viewer) Chrome extension to make it more readable.

You'll want each of the audit tests to be passing (`true`) for at least the last two hours to be eligible for rewards.