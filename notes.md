notes for me [13:38:23]  <joepferguson>	TableFlipPlugin disabled for now so Phergie won't crash on characters that plugin doesn't recognize.
[13:39:42]  <elazar>	^ elstamey: Just give joepferguson a shout when you think you've got it fixed and we can re-enable it.
[13:39:58]  <elazar>	Whenever you can, no rush. :)
[13:40:38]  <elstamey>	OK!  I wish I had remembered last night when I had all that free free time :P
[13:59:29]  <elazar>	Eh, it happens.
[14:00:56]  <elstamey>	found this also: https://github.com/tightenco/symposium/blob/master/doc/api.md#conferences
[14:00:57]  <Phergie>	[http://gsc.io/u/42] symposium/api.md at master · tightenco/symposium · GitHub
[14:03:18]  <elazar>	elstamey: I'm thinking the plugin could have an adapter interface and take one or an array of multiple adapter implementations via configuration, so it would the potential to aggregate data from multiple sources.
[14:04:13]  <elstamey>	that sounds reasonable
[14:11:36]  <elstamey>	i'm not sure how to implement that within phergie, but I look forward to learning it
[14:14:17]  <PSchwisow>	elstamey: an example of the pattern: https://github.com/PSchwisow/phergie-irc-plugin-react-url-shorten
[14:14:19]  <Phergie>	[http://gsc.io/u/43] PSchwisow/phergie-irc-plugin-react-url-shorten · GitHub
[14:14:40]  <elstamey>	thank you!
[14:15:36]  <elstamey>	:)  You all are so helpful!
[14:15:53]  <PSchwisow>	The way you do configuration on the adapters is similar to what I found on some of the other plugins for formatters and the like
[14:16:35]  <PSchwisow>	come to think of it, the formatter pattern and the adapter pattern are actually fairly similar
[14:16:55]  <elstamey>	:)
[14:24:51] 	chrismeller (~chrismell@habari/cabal/chrismeller) left IRC. (Ping timeout: 255 seconds)
[15:06:01] 	gelignite (~gelignite@mue-88-130-117-144.dsl.tropolys.de) joined the channel.
[15:42:01]  <elazar>	elstamey: People typically want to know the conference the CfP is for, a URL to submit talks to, the closing date/time of the CfP, and sometimes the opening date, though that's more rare.
[15:42:34]  <elstamey>	OK.  That seems reasonable
[15:42:36]  <elazar>	So, I'd tend to suggest having a value object class that includes the first three attributes, and then have your adapters deal with arrays or some other type of collection containing instances of that value object class.

<elazar>	And https://github.com/phergie/phergie-irc-plugin-react-command for parsing commands.
[15:45:30]  <Phergie>	[http://gsc.io/u/50] phergie/phergie-irc-plugin-react-command · GitHub
[15:46:27]  <elazar>	Something like:
[15:46:31]  <elazar>	!cfp to get the conference with the closest ending CfP date
[15:46:38]  <elazar>	!cfp [search] to get data for a specific conference for which the name contains the search phrase
[15:46:57]  <elazar>	And maybe !cfp all that returns a PM to the requesting user with a list of all active CfPs. (Don't want to spam a channel with that.)
[15:47:30]  <elazar>	Or possibly !cfp # where # is an integer to get the next # conferences relative to ending CfP date with a reasonable (maybe configurable) cap.
[15:47:51]  <elazar>	Also possibly !cfp random to get a completely random CfP.
[15:49:45]  <elazar>	^ joepferguson: Idea: a phergie-irc-plugin repo where plugin ideas can be tracked, discussed, and specced out like so.
[15:50:10]  <joepferguson>	hrm
[15:50:12]  <elazar>	Basically to better manage https://github.com/phergie/phergie.org/blob/master/source/plugins.md#ideas-for-new-plugins
[15:50:12]  <joepferguson>	yeah.
[15:50:12]  <Phergie>	[http://gsc.io/u/31] phergie.org/plugins.md at master · phergie/phergie.org · GitHub
[15:50:39]  <elazar>	Would allow veteran contributors to better mentor new contributors I think.
[15:51:21]  <elazar>	Could possibly also house a guide to the ecosystem (e.g. commonly used plugins, patterns, etc.).