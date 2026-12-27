# Frequently asked questions

## What is IntelliAI Bots?

IntelliAI Bots is a desktop home for AI agents. Each agent can have its own workspace, files, tools, memory, and schedule, while the app provides the interface for chat, file work, and coordination between agents.

## Is my data local or in the cloud?

The desktop app is local-first: files stay on your machine, and each agent works in a real folder that you choose. Cloud access is optional and is used when you want to reach the same agents from a phone or another computer.

## Which model providers can I use?

The README lists support for bring-your-own-key providers, including Anthropic, OpenAI, Gemini, OpenRouter, and local models through Ollama. Check the README for the current provider list and setup steps, and never share your API keys in an issue or screenshot.

## What can agents do with files and tools?

Agents can read and write files in their workspace and use tools such as a terminal, web search, and browser automation, subject to the permissions and approvals you configure. Review approval prompts carefully before allowing a command or file change.

## What should I check when an agent does not respond?

Confirm that the selected provider or local model is running and that its key or endpoint is configured. Note the app version, operating system, provider, and the exact error message. Remove API keys, tokens, and private file contents before reporting the problem.

## How do I report a security problem?

Follow `SECURITY.md` instead of opening a public issue with exploit details or credentials.

## How can I contribute?

Read `CONTRIBUTING.md`, keep changes focused, and run the checks it lists for the area you changed. Explain how you tested the change in the pull request.
