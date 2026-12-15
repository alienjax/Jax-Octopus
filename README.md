# Jax Octopus

Assign actions to buttons, gestures and events on your iPhone. It's the idea behind Activator, rebuilt from scratch for rootless jailbreaks.

Pick a trigger, choose where it counts (anywhere, the Home Screen, in apps, the Lock Screen, the App Switcher, or only in the apps you pick), and give it one or more actions to run.

Current version: **0.50.0**

## Install

1. In Sileo or Zebra, add the repo **https://alienjax.github.io/repo/**, or download the .deb from **https://github.com/alienjax/Jax-Octopus/releases/**
2. Install **Jax Octopus**, then respring.
3. Open **Settings › Jax Octopus**.

Changes in Settings take effect right away, without a respring.

Requirements:
- An iPhone with a rootless jailbreak (Dopamine) on iOS 15 or 16
- PreferenceLoader, which Sileo installs for you if it's missing

It's been tested on an iPhone SE (3rd generation) running iOS 16.3.1.

Jax Octopus was called Jax Configurator up to 0.6.0. Installing it removes Jax Configurator, and your settings, registration and extensions carry over.

## Places

- **Anywhere** is the fallback: it covers every place that has nothing of its own for that trigger.
- **At Home Screen**, **In Apps** and **At Lock Screen**
- **In App Switcher:** actions that run only while the App Switcher is on screen. One-finger swipes left and right there replace going through the apps. With One Finger Up assigned there, swiping a card up runs its actions and the card slides back instead of closing the app.
- **Specific Apps:** a section for each app you add with **Add App…**
  - **When Launched:** actions that run by themselves as the app comes to the screen
  - **When Exited:** actions that run by themselves as you leave the app for the Home Screen or another app. For example, turn Rotation Lock on When Launched and off When Exited.
  - **Add Trigger for (the app):** triggers that work only while that app is open, instead of In Apps' or Anywhere's
  - **Remove App** takes the app out with everything it had

## Triggers

| Group | Triggers |
| --- | --- |
| Combined Triggers | two or more of the triggers below within 1.5 seconds |
| Home Button | press, double press, triple press¹, hold |
| Touch ID | touch, double touch, touch and hold: a finger resting on the Home button without pressing it |
| Face ID | face recognized, face not recognized, at the Lock Screen (iPhones with Face ID) |
| Side Button | press, double press, triple press, hold |
| Volume Buttons | up or down: press, double press, hold; up and down together |
| Status Bar | tap, double tap, hold, swipe left, swipe right; tap, double tap or hold on the left or right side |
| Home Screen | double tap empty space, pinch in, pinch out |
| App Icons | swipe up or down on any app's icon, or on one app's icon |
| Finger Swipes | two, three or four fingers left or right; three or four fingers up or down; one finger in the App Switcher |
| Screen Edges | swipe in from the left or right edge, top or bottom half |
| Motion | shake, placed face down, picked up |
| Lock & Screen | device locked, device unlocked, screen on, screen off |
| Power & Audio | charger connected or disconnected, headphones connected or disconnected, Ring/Silent switch |
| Wi-Fi | joined or left any network, or one you pick |
| Bluetooth | any device, or one you pick, connected or disconnected |
| CarPlay | connected, disconnected |
| Battery | drops to, or charges to, a level you pick |
| Scheduled | a time of day on the days you pick, even while the phone is locked |
| Notifications | any notification, or one from an app you pick, as it arrives |
| Focus | any Focus turned on, Focus turned off, or one Focus you pick turned on or off |
| When Launched, When Exited | each app in Specific Apps |

¹ iOS only listens for a triple press of the Home button while an Accessibility Shortcut is set.

When a trigger has actions where you are, they replace what iOS would normally do: the App Switcher, Siri, the power-off slider, changing the volume or scrolling to the top. With nothing assigned, everything works as usual. On iPhones with a Home button, pressing it together with the side button always takes iOS's screenshot.

**Combined Triggers:** with Touch ID in a combination, a resting finger works like a modifier key: the combination runs each time the other trigger happens while your finger is on the sensor. A touch just before works too.

**Notifications:** each notification trigger can run only for notifications that contain certain words (**Only If It Contains**, plus **And Also Contains** for a second word that must be there too), **Hide the Notification** (with no actions, it hides the matching notifications everywhere), and run **At Most Once Every** 10 seconds, minute, 5 minutes or hour.

## Only When (conditions)

A trigger's actions can run only when all of its conditions are true. Each one can be reversed, like Not on Wi-Fi.

- **Wi-Fi:** on any network, or on one network
- **Bluetooth:** any device connected, or one device
- **Power & Audio:** headphones connected, charger connected, Silent Mode on
- **Battery:** below or above a level
- **Time:** between two times, on the days you pick
- **Apps:** a certain app in front
- **Focus:** any Focus on, or during one Focus you pick

When they aren't all true, Anywhere's actions run, or iOS does its usual thing.

## Actions

- **System:** Go Home, Lock Device, Unlock, App Switcher, Control Center, Notification Center, Spotlight, Siri, Reachability, Take Screenshot, Set Clipboard…, Respring, Safe Mode, Reboot, Do Nothing
- **Toggles:** each as **Toggle**, **On** or **Off**: Flashlight, Wi-Fi, Bluetooth, Airplane Mode, Rotation Lock, Do Not Disturb, Low Power Mode, Dark Mode, Cellular Data, Location Services, Personal Hotspot, Silent Mode, VPN
- **Display:** Reduce White Point, Night Shift, True Tone, Grayscale, Auto-Brightness
- **Media:** Play/Pause, Next Track, Previous Track, Volume Up, Volume Down, Set Volume to…
- **Screen:** Brightness Up, Brightness Down, Set Brightness to…
- **Scrolling:** Scroll to Top and Scroll to Bottom, in the app you're using
- **Apps:** Open App…, Previous App, Back Through Recent Apps, Forward Through Recent Apps, Close Current App, Quit All Apps (leaves the app playing audio open, and the apps you pick)
- **Menus:** Show Menu… puts one of your menus on screen to pick an action from (full version)
- **Profiles:** Switch to Profile…, Next Profile
- **Timing:** Wait… holds back the actions after it, from a tenth of a second to an hour
- **Custom:** Open URL…, Run Shortcut…, Run Command… (`/bin/sh` as mobile), Post Darwin Notification…
- Actions that other tweaks add (see [For tweak developers](#for-tweak-developers))

At the Lock Screen, actions that open something (apps, URLs, shortcuts, Spotlight) ask for Touch ID or your passcode first.

## Settings

Everything is in **Settings › Jax Octopus**.

- **Search** finds triggers and actions. An action shows where it's assigned, and **Add to a Trigger…** assigns it.
- **Assign Actions:** pick a place, then a trigger, then its actions. They run in the order shown: hold one and drag it to move it, swipe left to remove it. **Run Now** runs them straight away, so you can try them without doing the gesture.
- To remove a trigger's actions without opening it, swipe left on it in the list. Touch and hold it to remove just one of them.
- **All Assignments** shows everything that's assigned, place by place, on one page.
- **Menus:** lists of actions you build, shown on screen by Show Menu… to pick one from.
- **Profiles:** sets of assignments to switch between. A profile keeps only what it does differently from Default.
- **Turn Off Octopus in Apps:** Jax Octopus leaves everything alone while one of these apps is open.
- **Status Bar Center** sets how wide the middle of the status bar is, between its left and right sides.
- **Diagnostics** shows a note at the top of the screen for every trigger Jax Octopus sees and what it ran.
- **Compatibility Check** lists which triggers and actions work on your iOS version. Pull down to check again.
- **Export Settings** and **Import Settings**, from Files or from Filza
- **Crash guard:** if SpringBoard crashes twice within 30 seconds of starting, Jax Octopus turns itself off and tells you.
- **About** links to the releases here, and **Report a Problem** opens the issues.

## Free and full version

The free version runs one assignment: one trigger, in one place, with one action. A registration code unlocks everything.

To unlock it, go to **Settings › Jax Octopus › Unlock Full Version** and enter your email address and code. You can also buy a code from there. Each code only works with the email address it was made for. Some codes are made to stop working at a set time: Registration shows until when, and when it's over Jax Octopus goes back to the free version by itself.

## octopusctl

A command-line tool for NewTerm or SSH, as mobile or root:

```
octopusctl events                              list the triggers
octopusctl actions                             list the actions
octopusctl list                                show what's assigned
octopusctl recent                              the apps Back and Forward Through Recent Apps go through
octopusctl send home.double app                do what a trigger would (in a place)
octopusctl run flashlight                      run an action now
octopusctl run app:com.apple.camera
octopusctl assign volup.hold lockscreen nexttrack
octopusctl assign combo:volup.press+touchid.touch anywhere flashlight
octopusctl assign notification:com.apple.MobileSMS anywhere flashlight wait:2 flashlight
octopusctl apps com.apple.mobilesafari          Specific Apps' apps
octopusctl assign app.opened:com.apple.mobilesafari app:com.apple.mobilesafari on:rotationlock
octopusctl assign app.closed:com.apple.mobilesafari app:com.apple.mobilesafari off:rotationlock
octopusctl when volup.hold anywhere wifi.network:Home !headphones
octopusctl conditions                          list the conditions
octopusctl clear volup.hold                    remove a trigger's actions everywhere
octopusctl profiles                            list the profiles
octopusctl profile Work                        use a profile (default: Default)
octopusctl menus                               list the menus
octopusctl focus                               list the Focus modes
octopusctl check                               which triggers and actions work on this iOS version
octopusctl register <email> <code>             unlock the full version
octopusctl unregister                          back to the free version
```

## For tweak developers

Your tweak can add its own triggers and actions to Jax Octopus with a plist in `/var/jb/Library/JaxOctopus/Extensions/`. Make the plist readable by everyone (`chmod 644`). There's nothing to link against, because everything goes through Darwin notifications.

- **Actions:** when one runs, Jax Octopus posts its notification. Your tweak listens for it with `notify_register_dispatch`.
- **Triggers** (`events`): your tweak posts the notification (`notify_post`) when the thing happens, and Jax Octopus runs whatever is assigned to it.
- `note` is optional, a line shown under the title. `modes` is optional too: it limits where a trigger can be assigned, using `anywhere`, `homescreen`, `app`, `lockscreen` and `appswitcher`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>group</key>
	<string>My Tweak</string>
	<key>actions</key>
	<array>
		<dict>
			<key>id</key>
			<string>com.example.mytweak.toggle</string>
			<key>title</key>
			<string>Toggle My Tweak</string>
			<key>notification</key>
			<string>com.example.mytweak/toggle</string>
		</dict>
	</array>
	<key>events</key>
	<array>
		<dict>
			<key>id</key>
			<string>com.example.mytweak.three-finger-tap</string>
			<key>title</key>
			<string>Three-Finger Tap</string>
			<key>notification</key>
			<string>com.example.mytweak/three-finger-tap</string>
			<key>modes</key>
			<array>
				<string>anywhere</string>
				<string>app</string>
			</array>
		</dict>
	</array>
</dict>
</plist>
```

## Feedback

Found a bug or want a feature? Open an [issue](https://github.com/alienjax/Jax-Octopus/issues).

## Credits

Inspired by Activator by Ryan Petrich. None of its code is used.

Octopus icon by Hendrik Hermawan, from [Noun Project](https://thenounproject.com/browse/icons/term/octopus/).
