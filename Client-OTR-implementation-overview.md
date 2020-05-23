Note: This current list is not constantly maintained and will not be.

This page tries to give a rough overview of the OTR implementation and version for different clients.
It's meant to help debugging of OTR problems. Hopefully it shows soon OTRv4 implementations as well.
See also the [otr.im client list](https://otr.im/clients.html), [otr.cypherpunks.ca client list](https://otr.cypherpunks.ca/software.php) or the [wikipedia otr client list](https://en.wikipedia.org/wiki/Off-the-Record_Messaging#Client_support) for available clients.

# XMPP Clients with OTR support

| Client | Plugin | OTR implementation | Etc | 
| ------ | ------ | ---------------- | ----- |
| [Adium](https://adium.im) | native | ??? | Doesn't support SMP |
| [Chatsecure](https://github.com/guardianproject/chatsecureandroid) (IOS) | native | otr4j |  |
| [Bitlbee](https://www.bitlbee.org) | [bitlbee-otr](https://wiki.bitlbee.org/bitlbee-otr) | libotr | |
| [Conversations Legacy](https://f-droid.org/en/packages/eu.siacs.conversations.legacy/) (Android, based on Converstations 1.23.x branch) | native | otr4j | |
| [CoyIM](https://coy.im/) | native | otr3-go | |
| [Irssi](https://irssi.org/) | [Irssi-otr Plugin](https://github.com/cryptodotis/irssi-otr) | libotr | [Merged into core, will be available next release after 1.1.1](https://github.com/irssi/irssi/issues/196) |
| [Jackline](https://github.com/hannesm/jackline) | native | ocaml-otr | |
| [Jitsi](https://jitsi.org/) | native ? | otr4j | |
| [Pidgin](https://www.pidgin.im/) | [Pidgin OTR plugin](https://bugs.otr.im/plugins/pidgin-otr) | libotr |
| [Pix-Art Messenger](https://jabber.pix-art.de/) (Android, fork of Converstations) | native | otr4j | |
| [Poezio](https://poez.io/en/) console client |  native | potr | [OTR status in poezio](https://lab.louiz.org/poezio/poezio/issues/3399) |
| [Profanity](http://www.profanity.im/otr.html) | native | libotr | | 
| [Psi](https://psi-im.org/) | [otrplugin](https://github.com/psi-im/plugins/tree/master/generic/otrplugin) | libotr | |
| [Psi+](https://psi-plus.com/) | [otrplugin](https://github.com/psi-plus/psi-plus-snapshots/tree/master/src/plugins/generic/otrplugin) | libotr | |
| [Spark](https://www.igniterealtime.org/projects/spark/) | [native](https://issues.igniterealtime.org/browse/SPARK-884)| otr4j | [OTR plugin is currently very dated and should be updated. Jitsi currently has the otr4j library at ver 0.22, while spark uses 0.09.](https://issues.igniterealtime.org/browse/SPARK-1725) |
| [Weechat](https://weechat.org/) | [weechat-otr](https://github.com/mmb/weechat-otr) | potr | |
| [Xabber](https://www.xabber.com/) (Android) | native | otr4j | |
| [Zom for Android](https://github.com/zom/zom-android) | native | otr4j | [UX-focused Fork of Chatsecure](https://chatsecure.org/blog/chatsecure-conversations-zom/) |

# XMPP clients without OTR support

| Client | Plugin | OTR implementation | Etc | 
| ------ | ------ | ---------------- | ----- |
| [Conversations](https://github.com/siacs/Conversations) | native | otr4j | Conversations 2.0 dropped OTR support |
| [Gajim ](https://gajim.org/) | [gotr plugin](https://dev.gajim.org/gajim/gajim-plugins/wikis/OffTheRecordPlugin) | potr | [Gajim 1.0 dropped OTR support](https://dev.gajim.org/gajim/gajim-plugins/wikis/OffTheRecordPlugin#warning) | 
| [Yaxim](https://github.com/pfleidi/yaxim) Android client | | | [Never supported OTR](https://github.com/pfleidi/yaxim/issues/82) | 


# OTR libraries

| Library | Language | OTR Versions | Etc |
| --------| -------- | ------------ | --- |
| [libotr](https://otr.cypherpunks.ca/index.php#downloads) | C | libotr>=v3.2.x: OTRv2, libotr>3.2.x: OTRv3 | [Github mirror](https://github.com/off-the-record/libotr) |
| [otr3-go](https://github.com/coyim/otr3) | Golang | up to OTRv3 | "Implements feature parity with libotr 4.1.0." |
| [otr4j](https://github.com/otr4j/otr4j) | Java | up to OTRv3 | |
| [pure python otr (potr)](https://github.com/python-otr/pure-python-otr) | Python | OTRv2 | [potr CHANGELOG](https://github.com/python-otr/pure-python-otr/blob/master/CHANGELOG#L11) talks about `work towards supporting OTRv3. no instance tag support yet`. [Issue for implementing OTRv3 instance tags shows no progress since 5 years](https://github.com/python-otr/pure-python-otr/issues/28). [Post from POTR maintainer doesn't give not much hope about the state of POTR](https://lists.cypherpunks.ca/pipermail/otr-dev/2018-March/002522.html) |
| [ocaml-otr](https://github.com/hannesm/ocaml-otr) | OCaml | up to OTRv3 | |
| [Off-the Record Messaging Protocol in JavaScript](https://github.com/arlolra/otr) | Javascript | up to OTRv3 | This library hasn't been properly vetted by security researchers. |


