Agent Terrier is a local development platform with on-chain authority, protected development signing, scoped storage and Docker-managed agents. These guides are authored from the public implementation. The complete standalone release remains under development; each guide distinguishes qualified behavior from remaining acceptance work.

## Start here

1. [Prepare contracts](https://github.com/litentry/agent-terrier/wiki/contract-development) and the [local chain](https://github.com/litentry/agent-terrier/wiki/local-chain).
2. Build and start [local services](https://github.com/litentry/agent-terrier/wiki/local-services), or use the [lightweight terminal manager](https://github.com/litentry/agent-terrier/wiki/local-manager).
3. Register and log in a [development owner](https://github.com/litentry/agent-terrier/wiki/local-owner).
4. Prepare the [agent image](https://github.com/litentry/agent-terrier/wiki/local-agent-image) and [local models](https://github.com/litentry/agent-terrier/wiki/local-models).
5. [Create, call and archive an agent](https://github.com/litentry/agent-terrier/wiki/local-agents) from the CLI.

Use fresh development identities only. The development software signer is not production custody or hardware protection. Dependencies, images and models must be downloaded before offline qualification; startup never silently selects a hosted service.

## Develop and verify

- [Architecture and canonical owners](https://github.com/litentry/agent-terrier/blob/8d2d0bcc4b73c8a17c7dc0b147be33bf032a4f3c/docs/arch.md)
- [Adapter contracts and compatibility](https://github.com/litentry/agent-terrier/wiki/adapter-contracts)
- [Generated CLI reference](https://github.com/litentry/agent-terrier/wiki/cli-reference)
- [Contributor guide](https://github.com/litentry/agent-terrier/blob/8d2d0bcc4b73c8a17c7dc0b147be33bf032a4f3c/CONTRIBUTING.md)
- [Local storage and authorization checks](https://github.com/litentry/agent-terrier/wiki/local-storage)
- [Publish and read channel messages](https://github.com/litentry/agent-terrier/wiki/local-channels)
- [Fast and extended test lanes](https://github.com/litentry/agent-terrier/wiki/test-lanes)
- [Docker isolation qualification](https://github.com/litentry/agent-terrier/wiki/docker-qualification)
- [Local website configuration](https://github.com/litentry/agent-terrier/wiki/local-website)
- [Development email outbox](https://github.com/litentry/agent-terrier/wiki/local-email)
- [Licenses and exceptions](https://github.com/litentry/agent-terrier/wiki/licensing)
- [Wiki source and publication](https://github.com/litentry/agent-terrier/wiki/wiki-publication)

The source of every page lives in `docs/wiki` in the public repository. Edit those files through a reviewed pull request. Published pages link to the exact source revision; browser enrollment, full application tool/channel workflows, auxiliary browser services, destructive reset and independent clean-install acceptance remain open in [the release epic](https://github.com/litentry/agent-terrier/issues/1).

---

[Canonical source](https://github.com/litentry/agent-terrier/blob/8d2d0bcc4b73c8a17c7dc0b147be33bf032a4f3c/docs/wiki/Home.md) · revision `8d2d0bcc4b73c8a17c7dc0b147be33bf032a4f3c`.
