# NEXORA AI phone access

## Reuse the existing phone link

The upstream application already includes a phone web app and an Android client. The PC hosts the service; the phone connects to it. NEXORA should extend this system rather than create a second remote-control server.

### Operating requirements

- The PC must be powered on, connected to the internet, and running the NEXORA desktop service.
- Install and sign in to Tailscale on both the PC and phone using the same private account.
- Pair from the PC's own Settings > Phone screen. Keep the pairing key private.
- Open the pairing link/QR code on the phone and save the phone web app to the home screen if desired.
- The phone connection should remain private to the owner's tailnet; do not expose the desktop API directly to the public internet.

### Existing access boundaries to preserve

- The phone pairing key is generated and stored on the PC, not committed to Git.
- The key is sent with requests and is not embedded in source code.
- Pairing and unpairing are performed locally on the PC.
- The phone should reach only the documented phone/chat/speech routes, not the entire desktop API.
- Unpairing must revoke phone access.
- Do not send mail, calendar, messaging, or other integration secrets to the phone unless a separate, explicit design review approves it.

### NEXORA additions

- Present the product name as NEXORA AI in the phone experience.
- Show NEXUS status, specialist task progress, and owner approval requests in the mobile interface.
- Keep sensitive approvals explicit; mobile access must not silently approve protected actions.
- Keep voice activation user-initiated. No always-listening microphone behavior is part of this adaptation.

### Important limitation

The phone is a remote interface, not a replacement for the PC's local compute. When the PC is off or the NEXORA service is stopped, PC-hosted models, files, tools, and history cannot be reached through the link.
