A brief overview of the circumstances that required the development of this patch.

***

# On Steam's friends & chat

### How is modern Steam friends/chat implemented?
When you launch a vgui-capable Steam client in so-called vgui mode (misleading name) and open your friends list, you are looking at something called **FriendsUI**. It is the first component of the Steam client to embed a web page instead of doing its job normally. FriendsUI came with the August 2018 Steam client update, where it replaced the original vgui-based friends/chat with the modern Discord-clone version of Steam friends/chat.

FriendsUI is nothing more than a massive chunk of [PWA](https://en.wikipedia.org/wiki/Progressive_web_app) glue between the Steam client and `steam-chat.com`.
When you start Steam, FriendsUI points itself at `https://steam-chat.com/chat/clientui` and presents the web page at that location. All of the code & assets for modern Steam friends/chat are stored remotely on Valve's servers and served via `steam-chat.com`. There is no core friends/chat code in the Steam client's program files. Every time you launch Steam, it downloads and runs the remote web page scripts from Valve's servers.

### What happened to it?
Valve regularly updates the remote javascript at `steam-chat.com` on a weekly basis with no quality control. Valve additionally redacts prior functional versions of the remote javascript on a regularly basis. They can and do abuse this power to break modern Steam friends/chat in FriendsUI whenever they want, without installing a Steam client update and without making any changes to the Steam client's program files.

On September 21st, 2023, Valve updated `steam-chat.com` with broken, untested code, causing an exceedingly amateur fatal error that aborts all scripts on the page. As a result, FriendsUI in the Steam client never handshakes with `steam-chat.com`, and it displays the "FRIENDS NETWORK UNREACHABLE" error instead.

### How can we avoid Valve's fatal error?
There are several avenues for working around the problem. The most straightforward approach, of which this project follows, is to address the problem at the point of intersection between FriendsUI and the remote PWA code it runs.

Refer to [About the Patch](https://github.com/TiberiumFusion/FixedSteamFriendsUI/wiki/About-the-Patch) for more information.

# Steam client discrepancies
This problem is only applicable to vgui-capable Steam clients.

### What about non-vgui-capable Steam clients?
Steam clients that implement the entire library in ~~pure CEF~~ pure shit are not affected by Valve's Sept 21 2023 fuckup. This is due to a combination of the following factors.

1. FriendsUI is not used in the pure shit Steam clients. These clients present `steam-chat.com` through a different PWA mechanism.
2. The different PWA mechanism injects a different interface into the page scripts versus what FriendsUI injects.
3. Javascript is a weak language and fails to bugcheck invalid access attempts to undefined members.
4. Javascript is a weak language and considers `null` equivalent to `false`.

Valve relies on abusing all of the preceding to make their broken code functionally equivalent to a nop, but only under the PWA environment provided by the pure shit Steam clients. The PWA environment provided by FriendsUI is less inherently flawed, and Valve's idiot code appropriately causes a fatal error under those conditions.