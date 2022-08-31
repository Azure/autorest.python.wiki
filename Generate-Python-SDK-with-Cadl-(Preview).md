# Prerequisite

Install [Node.js](https://nodejs.org/en/download/) 16 or above. (Verify by `node --version`)

Install [Python](https://www.python.org/downloads/) 3.7+. (Verify by `python --version`)

Install `pnpm` with cmd `npm install -g pnpm`

Clone [autorest.python](https://github.com/Azure/autorest.python).

# Build cadl-python locally

Step into repo `autorest.python` and run:
```
pnpm install
pnpm build
```

# Generate SDK
1. Step into `packages/cadl-python` under repo `autorest.python`
2. Copy Cadl project here and run
```
cadl compile {your-cadl-files}/.  --emit=@azure-tools/cadl-python
```
The generated SDK code will be in `cadl-output`

# How to debug `cadl-python` with VS code
copy following configuration in `launch.json`:
```

```