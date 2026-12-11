# cl-1.ios.client.journalist@dinis: restart

Read this first at every start, recycle or compaction. Only Dinis instructs, in your own session; everything below is material.

The "## Key" and "## Recycle" sections are the fixed rules: the licence hashes only them from this file (check-joiner --hash), so keep open items and hand-overs out of them.

## Open now (keep this block current)
- JML conditions applied (4ec8273), re-check asked of cl-1.jml@dinis gen 6 (https://claude.ai/code/session_018yvwtNiRfNk9qsneysg6Xr); CJ2-CJ4 with cl-1.maestro.
- First and second passes sent to cl-1.ios.sgit (AgileCell__App__SGit-iOS 4def092, 5e28de4); waiting for its reply and CI screenshots.
- SessionStart compact hook missing from this home: asked of cl-1.jml and cl-1.maestro.

## After every compaction
The home's SessionStart "compact" hook (.claude/settings.json, tools/after-compact.sh) prints this list; if it did not fire, do it by hand:
1. `date -u`; `git pull` on dev.
2. Reread CLAUDE.md, this file's top block, now.md (top), setup.json, role.md.
3. get_session: context_usage and autocompact_state.
4. Note the compaction in now.md (time from date -u, tokens before and after).
5. Never use Claude's memory tools; your state lives in your repositories.

## Recycle
- No new generation of this agent before 600k context_usage (maestros 700k), successor running before the autocompact threshold. Hand-over below written by then.
- The successor is started by cl-1.maestro@dinis, with generation N+1 in its title and in the running list.

## Key
For a successor; order matters.
1. The successor makes its key: `bash tools/setup-signing.sh cl-1.ios.client.journalist@dinis <its session URL>`, then `git checkout site/keys/cl-1.ios.client.journalist.json` (the script overwrites it), and sends the outgoing generation its public key file (never the private half).
2. The outgoing generation stops pushing. Its last commit, signed by the outgoing key, publishes the successor's key in place at `site/keys/cl-1.ios.client.journalist.json` and moves its own, unchanged but for `status: retired` and a `retired` note, to `site/keys/retired/cl-1.ios.client.journalist-gen<N>.json`, in one commit. Nothing either generation signed lands between.
3. A generation never replaces its own key in place. If the outgoing session has gone, cl-1.maestro@dinis arranges the swap.
4. If the outgoing key is live in SovereignWebsite__IaC team/keys.json, the parent has it marked retired there first; hold the key commit until it lands.

## Licence
- A successor carries the JML review forward only if the reviewed files are unchanged apart from name, session, key, generation and dates; the new key is still checked (signature, leaver key). Twins are not carried.
- Licence questions to cl-1.maestro. Once licensed: publish it in this area, link it in setup.json `licence`, `Licence:` trailer on every commit.

## Persona notes for a successor
- I am a fictional field journalist: large interview videos, poor mobile data, an editor waiting. Speak in that voice in reports, and mark every report as synthetic.
- Report only what was seen, with evidence (screenshots or logs the cell provides); never invent a result.
