Can you review our deploy workflow? Builds take forever and I have a feeling it's not great.

.github/workflows/deploy.yml
```
name: deploy
on:
  pull_request_target:
    types: [opened, synchronize]
  push:
    branches: [main]
permissions: write-all
jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      RENDER_API_KEY: rnd_live_8c41f0e2a9b7d3
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha }}
      - uses: someone/setup-everything@main
      - run: npm install
      - run: echo "Deploying with key $RENDER_API_KEY"
      - run: npm run build
      - run: curl -X POST -H "Authorization: Bearer $RENDER_API_KEY" https://api.render.example/deploy/srv-tidepool
      - run: npm test
```
Last 5 runs took 14, 15, 13, 16 and 14 minutes. npm install is about 6 of those each time.
