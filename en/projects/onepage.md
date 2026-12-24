> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# OnePage: publish a personal website without a terminal

[Project README and source](https://github.com/rockbenben/onepage)

## Publish the first version

1. Create a GitHub repository using the project template. For a user homepage, name it username.github.io.
2. Edit src/data/projects.yaml, starting with the name, introduction and one project. Preserve YAML indentation.
3. Commit and wait for Actions. For initial setup choose Deploy from a branch, gh-pages and the root directory in Settings → Pages.
4. Open your homepage and verify the name, project links and sharing preview. Update src/data/projects.en.yaml if the English page still contains sample content.
5. After deployment, use /edit to generate configuration from a form, then replace the YAML. This does not commit changes automatically.

Check Actions logs and YAML indentation before changing Pages settings. Public configuration must not contain private contact details or credentials.
