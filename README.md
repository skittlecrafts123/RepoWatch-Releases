# RepoWatch for Windows

Watch films together with friends, in sync, each at your own PC. This page has the finished program for Windows and nothing else.

**You need an invitation.** RepoWatch works with a private server that one of your friends runs. Without an invitation from them, the program cannot do anything.

## Get it

1. Open [the newest release](https://github.com/skittlecrafts123/RepoWatch-Releases/releases/latest).
2. Load the file that ends in **`-setup.exe`** and start it. It installs RepoWatch for your Windows account only and needs no administrator rights.
3. Open the invitation that your friend sent you.

If you would rather not install anything, take the file that ends in `-portable.zip`, unpack it, and start `RepoWatch.exe` in the folder `RepoWatch`. Keep that folder in a place where you may write, for example in your documents.

It needs Windows 10 (1809 or newer) or Windows 11, 64 bit.

### Windows says "Windows protected your PC"

That is expected. RepoWatch has no bought certificate, so Windows does not know who made it. If you got here through somebody you trust, choose *More info* and then *Run anyway*. If you want to be sure that the file is the one from this page, compare its checksum with the one in `SHA256SUMS.txt` of the same release:

```powershell
Get-FileHash .\RepoWatch-1.0.0-win-x64-setup.exe
```

## Updates

RepoWatch looks for new versions here by itself, and installs them when you close it or have not used it for a while. It never does that during a watch party or an upload. Under *Settings → Updates* you can look yourself, see what is new, go back to the version before, or switch it off.

Every update is signed. RepoWatch installs nothing that was not signed with the key of its makers, even if somebody else should ever get control of this page. This signature is a separate thing from the certificate that Windows asks for.

To look for updates, RepoWatch asks this page for one small file. It sends no name, no account and nothing about you or your films. GitHub sees your internet address, as with every page that you open.

## More

- [What changed](RELEASE-NOTES.md)
- [Copyright, and what you may do with it](COPYRIGHT.md)
- [Work of other people in RepoWatch](THIRD-PARTY-NOTICES.md)

The source of RepoWatch is private. If something does not work, ask the friend who invited you.
