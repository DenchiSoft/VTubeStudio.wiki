**Twitch Hotkey Triggers** make it easy to directly trigger VTube Studio hotkeys using Twitch redeems, chat commands or events such as new followers, giftsubs and more.

For more info on VTube Studio Twitch functionality in general, check out the [[Twitch Interaction]] page.

If you want to use Twitch Hotkey Triggers, make sure VTube Studio is **connected to Twitch and fully logged in**. Also, make sure the feature is turned on.

_Note:_ This feature will also let you record Twitch all Twitch chat and events such as subs, follows, etc., in the VTube Studio logs. This is turned off by default. If your chat is very fast, you should definitely not turn this on because it can impact performance.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/twitch_hotkey_trigger_ex_feature.png]]

## Setting up Twitch Triggers for your Hotkeys

To set up a Twitch Hotkey Trigger, click the Twitch icon next to the hotkey name. Hotkeys that have no active Twitch Triggers will have this icon grayed out.

Keep in mind that a hotkey that has active Twitch triggers can still be triggered normally via its keyboard key combination.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/twitch_hotkey_trigger_ex_1.png]]

On the Twitch Trigger config page for this hotkey, you can set it to active/inactive and set up the individual triggers. You can set up multiple triggers for one hotkey, so one hotkey could be activated by both bits and gift subs for example.

The **"Test"** button on the top right lets you trigger the hotkey as if it was triggered by the configured Twitch event. This will actually activate the hotkey and trigger its cooldown (if you have configured one). The one exception to this are **"Load VTS Model"** hotkeys since those are blocked while this configuration window is open.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/twitch_hotkey_trigger_ex_2.png]]

## Supported Twitch Triggers

The following Twitch Triggers are currently supported:

* **Gift subs** 
  * Gift subs within the configured range will trigger the hotkey.
* **Twitch Bits** 
  * Used bits within the configured range will trigger the hotkey.
* **Twitch Redeems** 
  * Any user using the configured channel point redeem will trigger the hotkey.
* **Chat Commands**  a restrict
  * Any of the commands in the list (space-separated) will trigger the hotkey.
  * You can restrict these chat commands to certain users, such as only you, VIPs, subscribers, mods, etc., or any combination of them.
* **Subscriptions** 
  * A user subscribing to you will trigger the hotkey.
* **Follows**
  * A user following you will trigger the hotkey.
  * You can configure whether or not repeated following/unfollowing by one user will trigger the hotkey repeatedly.
* **Raids** 
  * Raids (of any size) will trigger the hotkey.
* **Shoutouts** 
  * Any user getting a shoutout on your channel will trigger the hotkey.
* **Ad break start** 
  * An ad break starting on your channel will trigger the hotkey.

## Hotkey Cooldown

Generally, if Twitch Triggers are triggered multiple times, they will act like if you triggered the hotkey manually multiple times. So for example, an "Expression Hotkey" can be toggled on/off.

However, in many cases, it may make sense to just allow the hotkey to be toggled ON and then automatically toggle it OFF after a fixed cooldown time. For example, you could have a redeem that toggles an [Item Scene](https://github.com/DenchiSoft/VTubeStudio/wiki/Item-Scenes-and-Item-Hotkeys) that puts a hat on your model. Then, after five minutes, the hat is automatically removed.

You can do that by setting a "Cooldown". While the cooldown is going on, the hotkey can't be triggered via its Twitch Triggers. If you want the hotkey to be automatically reset after the cooldown, turn on the "Reset after cooldown" toggle.

If you toggle the hotkey manually during the cooldown, the cooldown and auto-reset are cancelled immediately. Modifying the hotkey configuration or changing the model will also cancel ongoing cooldowns.

When you have the Twitch Trigger config open and a cooldown is active, it will be shown at the bottom of the config. You can also cancel it there by clicking the cancel (**X**) icon.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/twitch_hotkey_trigger_ex_3.png]]

When the hotkey you set up Twitch Triggers for is a "Load VTS Model" hotkey, 

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/twitch_hotkey_trigger_ex_4.png]]

## Auto-reset


