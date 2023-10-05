## On Steam's friends & chat

### How does the Steam client implement friends & chat?
When you launch a vgui-capable Steam client in so-called vgui mode (misleading name) and open your friends list, you are looking at something called **FriendsUI**. It is the first component of the Steam client to embed a web page instead of doing its job normally. FriendsUI came with the August 2018 Steam client update, where it replaced the original vgui-based friends/chat with the modern Discord-clone version of Steam friends/chat.

FriendsUI is nothing more than a massive chunk of [PWA](https://en.wikipedia.org/wiki/Progressive_web_app) glue between the Steam client and `https://steam-chat.com/chat/clientui`.
When you start Steam, FriendsUI points itself at `steam-chat.com` and presents the web page at that location. All of the code & assets for modern Steam friends/chat are stored remotely on Valve's servers and served via `steam-chat.com`. There is no core friends/chat code in the Steam client's program files. Every time you launch Steam, it downloads and runs the remote web page scripts from Valve's servers.

### What happened to it?
Valve regularly updates the remote javascript at `steam-chat.com` on a weekly basis with untested code. Valve additionally redacts prior functional versions of the remote javascript on a regularly basis. They can and do abuse this power to break modern Steam friends/chat in FriendsUI whenever they want, without needing to compel users to install a Steam client update.

On September 21st, 2023, Valve updated `steam-chat.com` with broken, untested code, causing a hilariously amateur fatal error that aborts all scripts on the page. As a result, FriendsUI in the Steam client never handshakes with `steam-chat.com`, and it displays the "FRIENDS NETWORK UNREACHABLE" error instead.

### How can we avoid Valve's fatal error?
There are several avenues for working around the problem. The most straightforward approach, of which this project follows, is to address the problem at the point of intersection between FriendsUI and the remote PWA code it runs. This project applies a minor modification to the Steam client's program files which directs FriendsUI to present something other than `steam-chat.com`. The new target webpage is a modified snapshot of `steam-chat.com` that is stored locally and does *not* include Valve's broken amateur code. As a result, FriendsUI is now communicating with a functioning PWA instead of a broken one, and friends & chat are restored to working order again.
