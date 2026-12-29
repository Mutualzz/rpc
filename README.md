<div align="center">

# Mutualzz is developed at [git.mutualzz.com](https://git.mutualzz.com/mutualzz/rpc)

**GitHub is a read-only mirror. Issues and pull requests opened on GitHub are not monitored.**

Sign in with your GitHub account. No new password needed.

</div>

# `Mutualzz RPC`

Node.js helper for Mutualzz desktop presence over local IPC.

Requires the **Mutualzz desktop app** to be running. This is Mutualzz-owned IPC — not Discord RPC.

## Install

```bash
npm install @mutualzz/rpc
```

```bash
pnpm add @mutualzz/rpc
```

From this monorepo:

```bash
pnpm --filter @mutualzz/rpc build
```

## Get an application ID

In the Mutualzz app, open **User Settings → Developers**, create an application, set its icon, and copy its ID. Use that ID as `clientId`. Your activity then shows the application's name and icon.

## Quick start

```ts
import { MutualzzRpc } from "@mutualzz/rpc";

const rpc = new MutualzzRpc({
  clientId: "your-app-id",
});

await rpc.connect();

await rpc.setActivity({
  name: "My Game",
  details: "Ranked",
  state: "In a Match",
  type: "playing",
  timestamps: { start: Date.now() },
});

process.on("SIGINT", () => {
  rpc.disconnect();
  process.exit(0);
});
```

Keep the process (and socket) alive while the activity should show. Disconnecting or exiting clears presence.

## API

### `new MutualzzRpc({ clientId, connectTimeoutMs?, path? })`

| Option             | Type     | Description                                                                                              |
| ------------------ | -------- | -------------------------------------------------------------------------------------------------------- |
| `clientId`         | `string` | Required. Your application ID from **User Settings → Developers**. Registered applications show their own name and icon |
| `connectTimeoutMs` | `number` | Default `5000`                                                                                           |
| `path`             | `string` | Optional. Connect to a specific pipe/socket instead of scanning `0`–`9`                                  |

### `connect(): Promise<string>`

Connects to the first available Mutualzz IPC endpoint and completes handshake. Resolves with the bound path.

### `setActivity(activity, opts?): Promise<RpcActivity | null>`

```ts
await rpc.setActivity({
  name: "My Game",
  details?: string,
  state?: string,
  type?: "playing" | "listening",
  applicationId?: string,
  url?: string,
  timestamps?: { start?: number; end?: number },
  assets?: {
    largeImageUrl?: string,
    largeText?: string,
    smallImageUrl?: string,
    smallText?: string,
  },
}, { pid?: number });
```

Links and image URLs have to start with `https://`.

Pass `null` (or call `clearActivity()`) to clear.

### `clearActivity(opts?)`

### `disconnect()`

Closes the socket. Presence clears on the Mutualzz client.

### Events

- `ready` — handshake finished
- `close` — socket closed
- `error` — socket error

## IPC endpoints

| Platform      | Paths                                        |
| ------------- | -------------------------------------------- |
| Windows       | `\\.\pipe\mutualzz-ipc-0` … `mutualzz-ipc-9` |
| Linux / macOS | `/tmp/mutualzz-ipc-0` … `mutualzz-ipc-9`     |

The helper tries slots `0`–`9` automatically.

## Protocol

See [PROTOCOL.md](https://git.mutualzz.com/mutualzz/rpc/src/branch/master/PROTOCOL.md) for the shared wire format used by all language wrappers.

## Other languages

| Package                                                      | Language                  |
| ------------------------------------------------------------ | ------------------------- |
| [`rpc`](https://git.mutualzz.com/mutualzz/rpc)               | Node.js (`@mutualzz/rpc`) |
| [`rpc-cpp`](https://git.mutualzz.com/mutualzz/rpc-cpp)       | C++                       |
| [`rpc-csharp`](https://git.mutualzz.com/mutualzz/rpc-csharp) | C# / .NET                 |

## Example CLI

```bash
node apps/app/scripts/rpc-test-client.mjs --name="My Game" --details="Ranked"
```

Ctrl+C disconnects and clears.
