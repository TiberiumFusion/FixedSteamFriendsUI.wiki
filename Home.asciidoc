= Introduction

*FixedSteamFriendsUI* is a project which makes Steam friends & chat work again after Valve broke it.

== The problem
Do you use a version of the Steam client released May 2023 or earlier? +
Do you use the June or July 2023 client with the `-vgui` switch? +
Do you use the August 2023 client with `steam://restartinuimode/vgui`? +

If you answered yes to any of those, then you probably see this when you launch Steam:

image::https://github.com/TiberiumFusion/FixedSteamFriendsUI/assets/6332277/68b1b217-224e-4aa2-8110-01485a1c5124[FriendsUI displaying the "FRIENDS NETWORK UNREACHABLE" error]


This is Valve's handiwork. On September 21, 2023, Valve broke modern Steam friends/chat worldwide by updating it with exceedingly amateur untested code that causes a fatal error.

The error can be fixed in about 30 seconds by any Valve employee with at least 1 functioning finger and keyboard, or in about 5 seconds by a normal human being. Evidently, however, this is a very difficult and high bar to clear, since following Sept 21 2023 Valve has expended precisely zero effort to correct their error.

== The workaround
*FixedSteamFriendsUI* provides a patch for your Steam client which works around the issue. Once installed, you will be able to chat with your friends again like normal.

For more details about the problem and how the patch deals with it, continue reading from here.

*Otherwise, you can skip directly to the _<<HeaderHowToInstall>>_ section.*



= Background

=== How does the Steam client implement friends & chat?
When you launch a vgui-capable Steam client in vgui mode and open your friends list, you are looking at something called *FriendsUI*. It is the first component of the Steam client to embed a web page instead of doing its job normally. FriendsUI came with the August 2018 Steam client update, where it replaced the original vgui-based friends/chat with the modern Discord-clone version of Steam friends/chat.

FriendsUI is nothing more than a massive chunk of https://en.wikipedia.org/wiki/Progressive_web_app[PWA] glue between the Steam client and `\https://steam-chat.com/chat/clientui`.
When you start Steam, FriendsUI points itself at `steam-chat.com` and presents the web page at that location. All of the code & assets for modern Steam friends/chat are stored remotely on Valve's servers and served via `steam-chat.com`. There is no core friends/chat code in the Steam client's program files. Every time you launch Steam, it downloads and runs the remote webpage scripts from Valve's servers.

Valve regularly updates the remote javascript at `steam-chat.com` on a weekly basis. They can and do abuse this power to break modern Steam friends/chat in FriendsUI whenever they want, without needing to compel users to install a Steam client update.

=== What happened to it?
On September 21st, 2023, Valve updated `steam-chat.com` with broken, untested code, causing a hilariously amateur fatal error that aborts all scripts on the page. As a result, FriendsUI in the Steam client never handshakes with `steam-chat.com`, and it displays the "FRIENDS NETWORK UNREACHABLE" error instead.

=== How can we avoid Valve's fatal error?
There are several avenues for working around the problem. The most straightforward approach, of which this project follows, is to address the problem at the point of intersection between FriendsUI and the remote PWA code it runs. This project applies a minor modification to the Steam client's program files which direct FriendsUI to present something other than `steam-chat.com`. The new target webpage is a modified snapshot of `steam-chat.com` that is stored locally and does *not* include Valve's broken amateur code. As a result, FriendsUI is communicating with a functioning PWA instead of a broken one, and friends & chat are restored to working again.

= How to Install [[HeaderHowToInstall]]

Test