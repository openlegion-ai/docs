# OpenLegion documentation

This repository powers the public Mintlify documentation for two products. OpenLegion App is the workspace where a person gives agents work. OpenLegion Platform is the hosted engine developers integrate into their own products. [Documentation site](https://docs.openlegion.ai)

| Content | Location |
| --- | --- |
| Product chooser and help for readers of the v1 manual | [Home](index.mdx) · [Previous system](previous-system.mdx) |
| Task-oriented guides for people using the App | [App quickstart](app/quickstart.mdx) · [All App pages](app/) |
| Platform onboarding and integration guides | [Platform quickstart](platform/quickstart.mdx) · [All Platform pages](platform/) |
| Navigation, product sign-in links and redirects from the v1 site | [Mintlify configuration](docs.json) |

## Updating product information

The App guides were checked against deployed release 5 (`openlegion-ai/app@25280ad`), including its sign-in flow, agent template, plan table, chat and settings. Verify availability against the deployed App as well as the implementation. The default branch, a feature branch and the deployed release can differ. The App sign-in link uses the deployment alias verified for invited users.

The Platform guides were checked against release 25 (`openlegion-ai/platform@8253d9614`) and the public developer docs. The engine publishes the detailed API, tool, CLI, error and template references. Link to those pages so a change to the API reaches readers from both sites. [Platform reference index](https://platform.openlegion.ai/docs)

The v1 manual is preserved at commit `0de25f5`. A retired URL should redirect to a current page that serves the same need, or to the version guide for features specific to the original runtime. [Archived documentation](https://github.com/openlegion-ai/docs/tree/0de25f57ec69b43a91cd2a23312abc42071c575e)

## Local preview

Run Mintlify from the repository root.

```sh
npx mint@latest dev
```

Open the local address printed by the CLI. Before publishing, validate the configuration and MDX, check internal links and follow an old bookmark from each former navigation group.

```sh
npx mint@latest validate
npx mint@latest broken-links
```

## License

PolyForm Perimeter License 1.0.1
