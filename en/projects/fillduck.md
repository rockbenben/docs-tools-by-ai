> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# FillDuck: fill extension store listings in batches

[Project README and source](https://github.com/rockbenben/fillduck)

Use FillDuck to maintain multilingual store listings. Filling a form does not submit it for review.

## Configure the first project

1. Install Node.js. Run start.bat on Windows or ./start.sh on macOS/Linux and open [http://localhost:4599](http://localhost:4599).
2. Create a project with Chrome/Edge/Firefox dashboard links and description JSON. Edge search terms can use a separate JSON file; follow repository examples.
3. Choose Log in and authenticate normally. Local .auth-profile/ contains sensitive session data.
4. Select a small set of copy for one store. Inspect logs and actual dashboard fields and languages before expanding.
5. Review required fields and submit manually.

Each project has independent links and copy. Verify the selected project before running. For changed platform layouts or unknown languages, retain logs rather than placing copy in the wrong fields.
