# Find an account ID and encode it for Remote Play

A PSN Online ID (username), decimal account ID, Base64 account ID and console pairing code are different values. This Node.js example searches for an exact username match and encodes its decimal account ID as eight little-endian bytes, the Base64 format used by Chiaki-compatible Remote Play clients.

First obtain an `authorization` object using [Authenticating Manually](/authentication/authenticating-manually). Keep your authentication in your local environment. Never ask visitors to submit their passwords or NPSSO cookies to a lookup form, or print authentication tokens in logs.

## Exact lookup and conversion

The code uses Node.js built-ins and `psn-api`; no conversion package is required.

```js
import { Buffer } from "node:buffer";
import { makeUniversalSearch } from "psn-api";

function encodeAccountId(accountId) {
  // A Number may already have lost precision before this function receives it.
  if (typeof accountId !== "string" || !/^\d+$/.test(accountId)) {
    throw new TypeError("Expected a decimal account ID string.");
  }
  const value = BigInt(accountId);
  if (value > 0xffffffffffffffffn) {
    throw new RangeError("Account ID exceeds the unsigned 64-bit range.");
  }
  const bytes = Buffer.alloc(8);
  bytes.writeBigUInt64LE(value);
  return bytes.toString("base64");
}

async function lookupAccountId(authorization, onlineId) {
  if (typeof onlineId !== "string" || !/^[A-Za-z0-9_-]{3,16}$/.test(onlineId)) {
    throw new TypeError("Expected a PSN Online ID.");
  }
  const response = await makeUniversalSearch(
    authorization,
    onlineId,
    "SocialAllAccounts"
  );
  const match = response.domainResponses
    .filter((domain) => domain.domain === "SocialAllAccounts")
    .flatMap((domain) => domain.results)
    .find((result) =>
      result.socialMetadata?.onlineId?.toLowerCase() === onlineId.toLowerCase()
    );
  if (!match) throw new Error("No exact account match in these search results.");
  const { accountId, onlineId: resolvedOnlineId } = match.socialMetadata;
  return {
    onlineId: resolvedOnlineId,
    accountId,
    base64AccountId: encodeAccountId(accountId)
  };
}
```

After defining these functions, call `await lookupAccountId(authorization, onlineId)` with an authorized session and the username you want to find. Do not assume the first search result belongs to the requested username. A missing exact match is not proof that an account does not exist; results can be incomplete or unavailable.

:::note
Universal search can omit the account used for authentication, as documented in [Universal Search](/api-docs/universal-search). The `"me"` alias used by other API endpoints is not a numeric account ID and cannot be converted for pairing. Use your Remote Play client's supported sign-in/registration flow if you cannot retrieve the numeric ID.
:::

## Check the format offline

These are synthetic format checks, not accounts to pair:

```js
encodeAccountId("1"); // "AQAAAAAAAAA="
encodeAccountId("18446744073709551615"); // "//////////8="
```

Preserve the trailing `=`. Keep decimal IDs as strings because IDs can exceed JavaScript's safe integer range. `Buffer.from(accountId).toString("base64")` encodes the decimal text, not the required eight-byte integer.

Use the ID of the account signed in on the console. The temporary device-linking code shown by the console goes in a separate pairing-code field. An encoded account ID does not replace that code or resolve network discovery problems. Follow the specific client's current registration documentation; this example does not establish hardware compatibility.
