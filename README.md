# agentify-template-review-reply-drafter

**Review reply drafter.** The owner pastes a review, copies a reply, and the replies customers read get better.

| | |
| --- | --- |
| Framework | LangChain (descriptor `langchain`) |
| Channels | Website chat |
| Runs on | Amazon Bedrock AgentCore, in your own AWS account |
| Suggested model | Claude Haiku 4.5 on Amazon Bedrock (`us.anthropic.claude-haiku-4-5-20251001-v1:0`) |

Create it from https://agentify.fyi/templates/review-reply-drafter

## What you will be asked

When you create the project, Agentify asks for:

- Business name
- Owner name
- Contact

Agentify writes your answers into the agent's system prompt. The prompt is not
in this repository: `prompts/system.md` is a generic placeholder.

## Suggested model

Claude Haiku 4.5 on Amazon Bedrock on Amazon Bedrock (`us.anthropic.claude-haiku-4-5-20251001-v1:0`), through Agentify's reserved
`bedrock-default` binding. Pick another model in Agentify; the code does not change.

## Deploy with Agentify

1. Open https://agentify.fyi/templates/review-reply-drafter and sign in.
2. Click **Use this template** and answer the questions above. Agentify makes your
   own copy of this repository and creates the project with the prompt filled in.
3. Deploy. Later pushes to `main` deploy again.

## No keys or secrets

This repository holds no keys, tokens, account ids or secrets, and no `.env`
file. Add credentials in Agentify; they stay in its secret store and reach the
agent as environment variables. The `no-secrets` workflow runs gitleaks on
every push and pull request and fails if anything looks like a key.

## How the agent works

A LangChain agent scaffolded by Agentify. A prompt template feeds a chat model,
an executor runs up to 10 tool-calling steps, and the answer comes
back. Each invocation is independent.

### Layout

- `app/chain.py`: the entry point the container runs.
- `Dockerfile`: the container definition AgentCore runs (Python 3.12, LangChain 1.1.0).
- `agentify.yaml`: the Agent_Manifest: prompts, Model_Binding, secret references.

### Prompts

Two are required, because the composition needs both halves:

- `system`: standing instructions, applied to every request.
- `human.template`: the per-request message. Must contain `{{input}}`, which is
  where the caller’s prompt lands.
- `tool.selection`: optional extra system guidance on when to use a tool.

### Models

The image installs the Bedrock, Anthropic, and OpenAI integrations; the
Model_Binding in `agentify.yaml` picks which one runs, so switching providers
needs no code change.

### Session memory

None. This scaffold keeps no conversation across invocations, so the generated
execution role carries no memory permission at all. Pass whatever history you
want considered in the request itself.

### Secrets

This repository holds no credential values. Each secret is a Secret_Store
reference by name in `agentify.yaml`; the runtime resolves it and exposes the
value as an environment variable. `TAVILY_API_KEY` is the one this scaffold
reads, and the search tool is registered only when a secret is bound to it.

### Building and deploying

Agentify builds the container image for this agent from its own container
definition, so this repository has no Dockerfile. A Dockerfile added here is
replaced at build time. Push to the tracked branch to deploy.
