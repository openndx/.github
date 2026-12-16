# Open National Data Exchange (OpenNDX)

OpenNDX is an open-source data exchange platform by [Lanka Software Foundation](https://opensource.lk/). A data consumer sends one query, and OpenNDX checks the consumer's access, gets the data owner's consent where required, fetches the data from the organizations that hold it, and returns one merged answer.

## Key features

- **One query, many providers:** the Orchestration Engine splits a GraphQL query into one sub-query per provider, runs them in parallel and merges the results.
- **No copy of the data:** OpenNDX doesn't store the records it exchanges.
- **Field-level access control:** each field can require an access grant, the data owner's consent, both or neither.
- **Consent that data owners control:** owners approve, reject or revoke each request in the Consent Portal.
- **Managed from a CLI or an API:** members, schemas, applications and their access are registered with the `ondx` CLI or the management API.
- **Ready to deploy:** each release publishes container images, a Helm chart for Kubernetes and `ondx` binaries.

## Architecture

![A data consumer app sends one GraphQL query to the Orchestration Engine, which asks the Policy Decision Point for an access decision, then the Consent Engine for consent when required, and sends sub-queries to the data providers. Citizens decide in the Consent Portal, and operators manage OpenNDX with the ondx CLI and the Portal Backend. ThunderID (Embedded IdP) issues every token: the app gets its token with its client credentials, and the Portal Backend creates application clients in it.](https://raw.githubusercontent.com/openndx/openndx/main/docs/diagrams/overview.svg)

The Orchestration Engine takes the consumer's query, asks the Policy Decision Point whether the consumer may read each field, and asks the Consent Engine for the data owner's consent where a field needs it. It then queries the providers in parallel and merges their answers. Operators manage members, schemas, applications and their access through the Portal Backend, with the `ondx` CLI, and ThunderID issues every token. The [architecture page](https://github.com/openndx/openndx/blob/main/docs/ARCHITECTURE.md) has the full picture.

## Repositories

| Repository                                                      | What it holds                                                                                                                                                              |
| --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`openndx`](https://github.com/openndx/openndx)                 | The services, the `ondx` CLI, the Consent Portal, the Helm chart, and the documentation, also published at [openndx.github.io/openndx](https://openndx.github.io/openndx/) |
| [`demo-farajaland`](https://github.com/openndx/demo-farajaland) | A reference implementation of OpenNDX for Farajaland, a fictional country                                                                                                  |
| [`homebrew-tap`](https://github.com/openndx/homebrew-tap)       | The Homebrew tap for the `ondx` CLI                                                                                                                                        |
