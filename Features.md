_**NOTE**: This list is still largely incomplete. Last updated on 2017-10-01 at 12:11 CET._

A list of available Unigram features divided into Mobile, Desktop and Xbox.

### Legend
✔️ - Fully implemented as intended.<br>
⚠️ - Partially implemented, somewhat broken or simply still not mature enough.<br>
❌ - Not implemented yet or currently unusable.<br>
⛔️ - Will not be implemented (see note).<br>
❔ - Not verified or tested.

### Table of Contents
* [Chat list](https://github.com/UnigramDev/Unigram/wiki/Features#chat-list)
* [Chat types](https://github.com/UnigramDev/Unigram/wiki/Features#chat-types)
* [Attachments](https://github.com/UnigramDev/Unigram/wiki/Features#attachments)
* [Audio and Video messages](https://github.com/UnigramDev/Unigram/wiki/Features#audio-and-video-messages)
* [Voice calls](https://github.com/UnigramDev/Unigram/wiki/Features#voice-calls)
* [Notifications](https://github.com/UnigramDev/Unigram/wiki/Features#notifications)
* [Windows 10 and UWP specific](https://github.com/UnigramDev/Unigram/wiki/Features#windows-10-and-uwp-specific)

## Chat list
The first thing we see when opening the app is the list of all our active chats. Not considering Contact list and search bar.

| Feature | Mobile | Desktop | Xbox | Note |
|:-------:|:-------:|:-------:|:-------:|:--------|
| Supported |✔️|✔️|✔️| |
| Pin to top |✔️|✔️|✔️|**With touch**: long press on a chat to open context menu.<br>**With mouse**: right click on a chat to open context menu.<br>**With controller**: Press the Menu-button on the controller to open the context menu.|
| Toggle<br>notifications |✔️|✔️|✔️| Only for single person chat.<br><br>**With touch**: long press on a chat to open context menu.<br>**With mouse**: right click on a chat to open context menu.|
| View profile |✔️|✔️|✔️|Only for single person chat.|
| Clear history |⚠️|⚠️|⚠️|History is always cleared locally but not always on other devices [#288](https://github.com/UnigramDev/Unigram/issues/288).<br><br>**With touch**: long press on a chat to open context menu.<br>**With mouse**: right click on a chat to open context menu.|
| Delete<br>conversation |✔️|✔️|✔️| Only for single person chat.<br><br>**With touch**: long press on a chat to open context menu.<br>**With mouse**: right click on a chat to open context menu.<br>**With controller**: Press the Menu-button on the controller to open the context menu.|
| <p>Show the full last message</p>(without opening the chat)|✔️|✔️|❌| Only works while hovering with the mouse over the chat, this is intended.<br><br>This is not possible with long touch press as it will conflict with the context menu.|

## Chat types
| Feature | Mobile | Desktop | Xbox | Note |
|:-------:|:-------:|:-------:|:-------:|:--------|
| Yourself |✔️|✔️|✔️||
| Single person |✔️|✔️|✔️||
| Group |✔️|✔️|✔️||
| Supergroup |✔️|✔️|✔️||
| Channel |✔️|✔️|✔️||
| Bot |✔️|✔️|✔️||
| Secret Chat |❌|❌|❌|[Why can't I use secret chats?](https://github.com/UnigramDev/Unigram/wiki/FAQ:-General#why-cant-i-create-secret-chats)|

## Attachments
Sending photos, videos and files.

| Feature | Mobile | Desktop | Xbox | Note |
|:-------:|:-------:|:-------:|:-------:|:--------|
| Supported |✔️|✔️|✔️||
| Pictures |✔️|✔️|✔️|**Xbox**: Requires the Photos- or OneDrive-app to be installed or an USB-stick with photos to be inserted.|
| Take a<br>picture |✔️|✔️|❌|**Desktop**: capturing device needed, like a webcam.|
| Quick select from<br>recent pictures|✔️|✔️|❌||
| Add caption to picture|✔️|✔️|✔️||
| Edit picture |❌|❌|❌||
| Videos |✔️|✔️|✔️|**Xbox**: Requires the Photos- or OneDrive-app to be installed or an USB-stick with photos to be inserted.|
| Location |✔️|✔️|✔️||
| Files |✔️|✔️|✔️|**Xbox**: Requires the Photos- or OneDrive-app to be installed or an USB-stick with photos to be inserted.|
|¯\\\_(ツ)\_/¯|✔️|✔️|✔️|¯\\\_(ツ)\_/¯|

## Audio and Video messages
Sending audio and video messages. Not considered playing capabilities of these media types in this table.

| Feature | Mobile | Desktop | Xbox | Note |
|:-------:|:-------:|:-------:|:-------:|:--------|
| Record audio<br>messages |✔️|✔️|❌|**Xbox**: The button is visible, but voice recording won't work|
| Slide to cancel<br>audio recording |✔️|✔️|⚠️|**Xbox**: To cancel a recording, start at the recording-button, slide the Left-thumbstick to the left while holding the A-button.|
| Record video<br>messages |✔️|✔️|❌||
| Slide to cancel<br>video recording |✔️|✔️|❌||

## Voice calls
All that is related to voice calls through Unigram.

| Feature | Mobile | Desktop | Xbox | Note |
|:-------:|:-------:|:-------:|:-------:|:--------|
| Make voice calls |✔️|✔️|⛔️|**Xbox**: [VoIP APIs not supported](https://docs.microsoft.com/en-us/uwp/extension-sdks/uwp-limitations-on-xbox). |
| Receive voice calls |⚠️|✔️|⛔️|**Xbox**: [VoIP APIs not supported](https://docs.microsoft.com/en-us/uwp/extension-sdks/uwp-limitations-on-xbox).<br>**Mobile**: App must be open in foreground.|
| 4 emoji<br>verification |✔️|✔️|⛔️|**Xbox**: [VoIP APIs not supported](https://docs.microsoft.com/en-us/uwp/extension-sdks/uwp-limitations-on-xbox). |
| End call |✔️|✔️|⛔️|**Xbox**: [VoIP APIs not supported](https://docs.microsoft.com/en-us/uwp/extension-sdks/uwp-limitations-on-xbox). |
| Calls list |✔️|✔️|⛔️|**Xbox**: [VoIP APIs not supported](https://docs.microsoft.com/en-us/uwp/extension-sdks/uwp-limitations-on-xbox). |
| Show call events<br>in chat |✔️|✔️|⛔️|**Xbox**: [VoIP APIs not supported](https://docs.microsoft.com/en-us/uwp/extension-sdks/uwp-limitations-on-xbox). |

## Notifications
| Feature | Mobile | Desktop | Xbox | Note |
|:-------:|:-------:|:-------:|:-------:|:--------|
| Supported |✔️|✔️|✔️||
| Quick reply |✔️|✔️|✔️||

## Windows 10 and UWP specific
Features unique to this platform.

| Feature | Mobile | Desktop | Xbox | Note |
|:-------:|:-------:|:-------:|:-------:|:--------|
| Continuum |✔️|➖|➖|Only applicable to Mobile.|
| System theme,<br>accent colour |✔️|✔️|✔️||
| Live Tile |✔️|✔️|➖|Not applicable to Xbox.|
| Text spellchecking |✔️|✔️|⚠️|**Xbox**: Spellchecking/auto words are integrated in the virtual keyboard, not in the textbox.|
| People app<br>integration |❌|❌|⛔️|Telegram contacts show up in People app but none of the functions work.<br><br>**Xbox**: There is no People-app for Xbox.|
| Share contracts |❌|❌|❌|**Desktop & Mobile**: Share Target contracts have been temporarily disabled.|