# Open Calls for Claude Code

Ask Open Calls to make a phone call to get information. Review the destination,
task, and maximum charge before approving the call. Follow its progress and
read the result in Claude Code or in your Open Calls account.

## Install

With Claude Code 2.1.292 or later, run:

```sh
claude plugin install open-calls --marketplace Holy-Coders/open-calls-plugin
```

In a Claude Code session (2.1.275 or later), you can instead run:

```text
/plugin install open-calls --marketplace Holy-Coders/open-calls-plugin
```

Review the plugin and installation scope. If it's not visible after installation,
reload plugins or restart Claude Code. Open `/mcp` and connect the Open Calls
server. Sign in to Open Calls in the browser and grant the requested access.
No API key or credential belongs in this repository.

## Try without placing a call

> Show me a fictional Open Calls demo. Do not dial a real number.

The demo does not create a phone call or use calling credit. A real call needs
your explicit approval and uses your Open Calls account. Review your charge cap
before confirming. See [pricing](https://opencalls.dev/pricing) and
[help](https://opencalls.dev/help).

## What this repo contains

This distribution includes the Claude Code manifest, a hosted connector
configuration, and its calling skill. Open Calls' production backend, customer
data, and infrastructure are not part of this repository. This is an independent
GitHub installation, not an Anthropic directory listing.

## License

MIT for the files in this repository. This license does not grant access to
Open Calls' hosted service or remove calling charges or approval requirements. It does not grant rights to Open Calls trademarks.
