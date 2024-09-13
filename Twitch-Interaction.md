
## What is this?
You can connect your Twitch account to VTube Studio and trigger various things to happen in the app based on what happens in your Twitch channel.

This is mostly focused on fun, self-contained functionality you can play around with, but also makes it possible to trigger hotkeys (model change, expression, etc.) directly based on Twitch triggers, such as chat commands, redeems or subscriptions.

If you're looking for more complex Twitch integrations, please check out some of the the [VTube Studio plugins people have made for Twitch-integration](https://github.com/DenchiSoft/VTubeStudio/wiki/Plugins).

If you want to trigger hotkeys via Twitch events (subs, follows, point redeems, chat commands, etc.) check out the page "[[Twitch Hotkey Triggers]]".

## How to use this?

On the first settings tab, scroll all the way down and click "Connect Account". This will open a browser and ask you to authorize VTube Studio. If that does not work, check if you have any anti-virus/firewall software running that might be blocking VTube Studio.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/twitch_connect_screen.png]]

After you've authorized VTube Studio, your account should show up in the app with your profile picture. You can now connect/disconnect using the "Log in and activate" toggle. The authorization is valid for ~60 days and you will have to redo this step once it expires (VTube Studio will warn you a few days before that happens).

You can also revoke authorization from VTube Studio in your [Twitch account settings](https://www.twitch.tv/settings/connections) at any time.

## What can I do with this?

The following things are currently supported:

1. **[Twitch Hotkey Triggers](https://github.com/DenchiSoft/VTubeStudio/wiki/Twitch-Hotkey-Triggers):** Trigger your VTube Studio hotkeys using triggers such as chat commands, redeems or subscriptions. For example, you could have a redeem that loads a different model for 5 minutes and then automatically switches back. For details about this and how to set it up, check [this page](https://github.com/DenchiSoft/VTubeStudio/wiki/Twitch-Hotkey-Triggers).
2. **Emote Dropper:** Drop emotes posted in your Twitch chat onto your model (see below). This also supports **7TV**, **BTTV** and **FFZ** emotes.
3. **Twitch Chat Scroll:** Let your Twitch chat fly across the screen, behind or in front of your model (see below).

To configure any of these, make sure you're fully connected and logged into Twitch. Then, click the "Config" button and select the functionality you want to configure.

You can also turn Twitch features on/off easily with the press of a button using hotkeys of type **"Twitch feature on/off"**.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/twitch_emote_drop_ex_1.png]]

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/twitch_chat_scroll_ex_1.png]]

