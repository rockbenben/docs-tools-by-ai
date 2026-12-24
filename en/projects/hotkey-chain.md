> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Hotkey Chain: from one action to a workflow

[Project README and source](https://github.com/rockbenben/hotkey-chain)

[Install the extension](https://chromewebstore.google.com/detail/hotkey-chain/kcinhmiihahdgckoonemglanjpggdldb).

## Build your first chain

1. Open Options and choose a simple template, such as copying page information, or create a chain.
2. Arrange actions in execution order and run manually. Verify active page, selection and output.
3. Bind Ctrl+Shift+H to the default chain or choose another shortcut. If an upgrade breaks it, check chrome://extensions/shortcuts and bind Run default action chain, not Activate extension.
4. Enable scheduled or URL triggers only after testing. Start with a specific URL.

## Variables and branches

Reference earlier output through `{output}` or `{prev.output}`. Conditions can stop or route to a fallback; success chaining, failure fallback and passOutput enable multi-step workflows. Add confirmation to sensitive actions and test narrowly. Browser permissions correspond to available actions; AI requests follow provider usage and privacy terms.
