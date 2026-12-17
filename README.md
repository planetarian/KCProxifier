 ![KCProxifier icon](/src/assets/icons/KCProxifier_blue_128.png)
# KCProxifier

This is a helper extension for easy connection with [KCCacheProxy](https://github.com/Tibowl/KCCacheProxy).

## Modes

| Mode | KCCacheProxy port | CA certificate | Chrome | Firefox |
| --- | --- | --- | --- | --- |
| **HTTPS MITM (Recommended)** | MITM port (`httpsPort`, 8082 by default) | ✅ | ✅ | ✅ |
| **HTTP URL Path** | HTTP port (`port`, 8081 by default) | ❌ | ✅ | ❌ |
| **HTTP Header** | HTTP port (`port`, 8081 by default) | ❌ | ✅ | ❌ |

## Set up KCCacheProxy for HTTPS MITM

- Set `mode` in `config.json` to `http-https` (or `https`).
- With Docker, publish the MITM port too, for example `-p 8001:8080 -p 8002:8082`.

To check the MITM port, the issuer must be `CN=NodeMITMProxyCA`:

```sh
curl -k -v -x http://127.0.0.1:8002 https://w00g.kancolle-server.com/kcs2/version.json -o /dev/null 2>&1 | grep issuer
```

The MITM proxy signs the game server certificates with its own CA, so the browser must trust that CA. The CA file is `certificates/certs/ca.pem` in the KCCacheProxy data folder. With Docker: `docker cp kccp:/data/certificates/certs/ca.pem ./kccp-ca.pem`. Do not use the other `.pem` files there: they are server certificates.

> A trusted CA can sign a certificate for any website. Keep the KCCacheProxy data folder (`certificates/keys`) private.

## Chrome

### 1. Install

1. Open `chrome://extensions`, and turn on **Developer mode**.
2. Click **Load unpacked**, and select the `src` folder.

`npm run build` makes `build/kcproxifier-chrome.zip` to share: unzip it, and load that folder the same way.

### 2. Configure

Open the KCProxifier popup, and set:

- **Proxy host**: `127.0.0.1`
- **Proxy port**: the port for the mode (see [Modes](#modes))
- **Enable proxy**: on
- **Mode**: any of the three

Click **Save**. The icon becomes green.

### 3. Add the CA certificate (HTTPS MITM only)

1. Open `chrome://certificate-manager` → **Local certificates** → **Installed by you** → **Trusted certificates** → **Import**, and select `ca.pem`.
2. Reload the game.

On Windows, Chrome also trusts a CA in the Windows certificate store (**Trusted Root Certification Authorities**), so a CA that you installed there before also works.

## Firefox

KCProxifier runs on Firefox 142 or later. Only the HTTPS MITM mode works there; the popup disables the other two.

### 1. Install

Run `npm install` once, then `npm run build:firefox`. It makes `build/kcproxifier-firefox.xpi`.

- **Test:** open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on…**, and select `src/manifest.json` (or the `.xpi`). Firefox removes it when it closes.
- **Keep it:** the `.xpi` is not signed by Mozilla. Release Firefox refuses it with "This add-on could not be installed because it has not been verified". Use Firefox Developer Edition or Nightly, and do these steps once per profile:
  1. Open `about:config`, and accept the warning.
  2. Set `xpinstall.signatures.required` to `false`.
  3. Open `about:addons` → gear icon → **Install Add-on From File…** → the `.xpi`.

  The add-on stays after a restart. A newer `.xpi` installed the same way updates it in place.

### 2. Configure

Open the KCProxifier popup, and set:

- **Proxy host**: `127.0.0.1`
- **Proxy port**: the MITM port, for example `8002`
- **Enable proxy**: on
- **Mode**: **HTTPS MITM (Recommended)**

Click **Save**. The icon becomes green.

### 3. Add the CA certificate

Firefox has its own certificate store in each profile: a CA in the Windows store does not apply.

1. In the Firefox profile that you use for the game, open `about:preferences#privacy` → **Certificates** → **View Certificates…**.
2. On the **Authorities** tab (not **Your Certificates**), click **Import…**, and select `ca.pem`.
3. Select **Trust this CA to identify websites**, and click **OK**. **Node MITM Proxy CA** is now in the list.
4. Reload the game.

The KCCacheProxy log now shows decrypted requests, such as `GET: https://w17k.kancolle-server.com/kcs2/...`. If it shows `tlsv1 alert unknown ca`, the CA is in another profile or on the wrong tab.
