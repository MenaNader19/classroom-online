# ClassStream — 1-to-Many Live Teaching Sessions

Upgraded from PeerChat (1-to-1) to a full classroom broadcast system.

## How It Works

- **Teacher** starts a session → gets a shareable invite link
- **Students** open the link → instantly join the live stream
- Teacher's camera & mic broadcast to **all students simultaneously**
- Students can **raise their hand** (teacher sees notification in sidebar)
- Teacher sees a **live student list** with hand-raise indicators

## Files

| File | Purpose |
|---|---|
| `index.html` | Entry page — Teacher creates session, Student joins |
| `teacher.html` | Teacher broadcast room (1 sender → many receivers) |
| `student.html` | Student viewer (receives teacher stream, raise hand) |
| `agora-rtm-sdk-1.5.1.js` | Agora RTM signaling SDK |

## Running Locally

You **must** serve over a local HTTP server (camera requires it):

```bash
# Python
python3 -m http.server 8080

# Node
npx serve .
```

Then open: `http://localhost:8080`

## Architecture Change (1-to-1 → 1-to-Many)

The original PeerChat used a single `peerConnection`. ClassStream creates one `RTCPeerConnection` per student:

- Teacher maintains a `peers` map: `{ memberId → { pc, name, handRaised } }`
- When each student joins, teacher creates a new offer just for them
- All students receive the same local media stream tracks
- Students are receive-only (no mic/camera sent back to teacher)

## Agora App ID

The project uses an existing Agora App ID. If you need your own:
1. Create account at https://console.agora.io
2. Create a project
3. Replace `APP_ID` in `teacher.html` and `student.html`
