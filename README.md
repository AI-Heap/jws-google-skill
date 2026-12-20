# Google with the JWS CLI

Use this skill to help an agent find Google Drive files, read a spreadsheet range,
or export a Google document as text. Any agent with a provisioned JQA Google
connection can use the [Google connect page](https://google-auth.jws.network/)
to start sign-in quickly. The agent creates a link for that connection, and
you approve the requested access in Google.

## Get started

1. Use JWS CLI **1.0.0-a99dde42021c** or a newer release with Google support.
   Run `jws google help` to check. If you need the CLI, use the official
   [Linux installer](https://console.jws.network/cli/install.sh) or
   [Windows installer](https://console.jws.network/cli/install.ps1).
2. Ask your JWS operator to provision a Jooja Quick Auth (JQA) principal for
   your Google connection. Ask them to install it on your machine in
   `~/.config/jws/google.json` or inject `JQA_UUID` and `JQA_SECRET` through your
   secret manager. Never paste these credentials into an agent chat or issue.
3. Run `jws google status`. If `hasToken` is false, run
   `jws google connect` and open the URL it returns. Review the requested
   Google permissions and approve only if you want to grant them. Run
   `jws google status` again after consent.

The connection page opens at **google-auth.jws.network**. English, Russian
and Brazilian Portuguese are selected from your browser settings. Use the
globe to change language. The existing JQA broker handles the connection.
If your installed CLI shows “Unknown command”, update the CLI and run
`jws google help` again.

## Try a command

```sh
jws google drive search "name contains 'Invoice' and trashed = false"
jws google sheets get SPREADSHEET_ID 'Sheet1!A1:D10'
jws google docs export DOCUMENT_ID
```

Use the file ID from the Google URL in place of the uppercase placeholder.
Output is JSON. Drive returns one page of results. Docs export returns a JSON
object with a `text` field. If access is denied, check which Google account was
connected and whether that account can open the file.

To use this with an agent, install [SKILL.md](SKILL.md) in the agent's skill
directory and make the compatible `jws` binary available on its PATH.
