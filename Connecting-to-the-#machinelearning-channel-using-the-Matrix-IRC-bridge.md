Since Mozilla IRCCloud is dying, here's how to replace it with Riot.IM:

1. Change your nickname on IRCCloud to something else
1. Create an account/validate it/etc at https://riot.im/app/
1. Once into the main chat UI, start a conversation with the following account (not room): @mozilla-irc:matrix.org
1. Change your nickname using `!nick nickname`
1. Start a conversation with the following account (not room): @mozilla_NickServ:matrix.org
1. Authenticate with NickServ (by sending a message with `identify p4ssw0rd`)
1. Go back to the conversation with @mozilla-irc:matrix.org
1. Store your NickServ password so that it'll re-auth you when the bridge restarts/reconnects: `!storepass p4ssw0rd`
1. Join any Mozilla IRC room by constructing this special name: #mozilla_#channel:matrix.org
1. For the #machinelearning channel: [#mozilla_#machinelearning:matrix.org](https://riot.im/app/#/room/#mozilla_#machinelearning:matrix.org) (or click the link)
1. Finally you can disconnect IRCCloud.