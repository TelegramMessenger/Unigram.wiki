# Voice commands supportwd by Unigram #

## List of voice commands ##

* Send message [two: send and text]
* mute/unmute

## General considerations ##

Each integration is activated using a command prefix. For unigram
the command prefix `Unigram` is used.

**Currently only en-US will be considered, but almost everything can be localized in terms of prefix and commands**

## Description of voice commands en-US ##

The required command prefix is left out

### Send message ###

Name of command: text

Example: message bill I'm late

listen for: message [to] {contact} {msgText}



Name of command: message

Example: text bill I'm late

listen for: text [to] {contact} {msgText}


This commands will send a message to a contact. msgText is `Dictation` or `Short Message` 

### Mute ###

Name of command: mute

Example: mute group chat

listen for: mute {groupChat}


This command will turn off notifications for a chat

### Unmute ###

Name of command: unmute

Example: unmute group chat

listen for: unmute {groupChat}


This command will turn on notifications for a chat