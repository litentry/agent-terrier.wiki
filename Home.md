Agent Terrier is a local development platform with on-chain authority, protected development signing, scoped storage and Docker-managed agents. These guides are authored from the public implementation. Start with the quickstart and consult the qualification record for the tested development configuration and remaining release gate.

## Start here

Follow the [complete local quickstart](https://github.com/litentry/agent-terrier/wiki/quickstart) for preparation, startup, owner registration, a CLI model reply and browser access. The focused guides below explain each component.

1. [Prepare contracts](https://github.com/litentry/agent-terrier/wiki/contract-development) and the [local chain](https://github.com/litentry/agent-terrier/wiki/local-chain).
2. Build and start [local services](https://github.com/litentry/agent-terrier/wiki/local-services), or use the [lightweight terminal manager](https://github.com/litentry/agent-terrier/wiki/local-manager).
3. Register and log in a [development owner](https://github.com/litentry/agent-terrier/wiki/local-owner).
4. Prepare the [agent image](https://github.com/litentry/agent-terrier/wiki/local-agent-image) and [local models](https://github.com/litentry/agent-terrier/wiki/local-models).
5. [Create, call and archive an agent](https://github.com/litentry/agent-terrier/wiki/local-agents) from the CLI.

Use fresh development identities only. The development software signer is not production custody or hardware protection. Dependencies, images and models must be downloaded before offline qualification; startup never silently selects a hosted service.

## Develop and verify

- [Qualification and limits](https://github.com/litentry/agent-terrier/wiki/qualification): exact source/image identities, measured results and unsupported capabilities.

- [Architecture and canonical owners](https://github.com/litentry/agent-terrier/blob/440a33e36165407775ab0fe527dc758f1aca7cd9/docs/arch.md)
- [Adapter contracts and compatibility](https://github.com/litentry/agent-terrier/wiki/adapter-contracts)
- [Generated CLI reference](https://github.com/litentry/agent-terrier/wiki/cli-reference)
- [Contributor guide](https://github.com/litentry/agent-terrier/blob/440a33e36165407775ab0fe527dc758f1aca7cd9/CONTRIBUTING.md)
- [Local storage and authorization checks](https://github.com/litentry/agent-terrier/wiki/local-storage)
- [Store, anchor and decode audit records](https://github.com/litentry/agent-terrier/wiki/local-audit)
- [Publish and read channel messages](https://github.com/litentry/agent-terrier/wiki/local-channels)
- [Plant and retrieve persistent knowledge](https://github.com/litentry/agent-terrier/wiki/local-knowledge)
- [Fast and extended test lanes](https://github.com/litentry/agent-terrier/wiki/test-lanes)
- [Docker isolation qualification](https://github.com/litentry/agent-terrier/wiki/docker-qualification)
- [Local website configuration](https://github.com/litentry/agent-terrier/wiki/local-website)
- [CLI approval of a local browser](https://github.com/litentry/agent-terrier/wiki/local-browser)
- [Development email outbox](https://github.com/litentry/agent-terrier/wiki/local-email)
- [Licenses and exceptions](https://github.com/litentry/agent-terrier/wiki/licensing)
- [Wiki source and publication](https://github.com/litentry/agent-terrier/wiki/wiki-publication)

The source of every page lives in `docs/wiki` in the public repository. Edit those files through a reviewed pull request. Published pages link to the exact source revision; the [qualification record](https://github.com/litentry/agent-terrier/wiki/qualification) separates completed localhost acceptance from unsupported capabilities and the remaining release gate.

---

[Canonical source](https://github.com/litentry/agent-terrier/blob/440a33e36165407775ab0fe527dc758f1aca7cd9/docs/wiki/Home.md) · revision `440a33e36165407775ab0fe527dc758f1aca7cd9`.
