# Welcome to the Concierge wiki!
(Karma + Sassy) * (Facebook + Slack + Skype + Hipchat + Telegram + Discord) = Concierge

<i>It does **way** more than this now...</i>

Concierge is a modular, easily extensible general purpose chat bot. Small node.js modules can be written for it then placed in the modules directory - some examples can be found [here](https://github.com/concierge/Concierge/wiki/KPM-Table). Current pre-installed modules are located [here](https://github.com/concierge/Concierge/tree/master/modules), additional modules can be created or installed through the built in package manager. Existing modules include a variety of functionality from getting animated gifs to running arbitrary sandboxed JavaScript code, voting and giving karma.

## Basic Usage
First clone the repository and install required npm packages:
```
git clone https://github.com/concierge/Concierge.git
cd Concierge
npm install
```
Then start one or more of the available integrations:<br/>
(eg. `node main.js facebook slack skype test` after configuring to start them all)

### Modules
- [Creating Modules](./../blob/master/doc/ModuleCreation.md)
- [KPM Modules List](https://github.com/concierge/Concierge/wiki/KPM-Table)

### All Documentation
- [Creating Modules](./../blob/master/doc/ModuleCreation.md)
- [KPM Modules Table](https://github.com/concierge/Concierge/wiki/KPM-Table)
- [Special Commands](./../blob/master/doc/SpecialCommands.md)
- [Usage Example/Overview](https://github.com/concierge/Concierge/issues/77#issuecomment-181676118)
- Integrations (Integrations are chat platforms that Concierge integrates into)
	- Existing Integrations. *Look here for documentation on how to set them up.*
		- [Facebook Integration](./../blob/master/doc/integrations/Facebook.md)
		- [Slack Integration](./../blob/master/doc/integrations/Slack.md)
		- [Skype Integration](./../blob/master/doc/integrations/Skype.md)
		- [Telegram Integration](./../blob/master/doc/integrations/Telegram.md)
		- [Messenger Bots](./../blob/master/doc/integrations/Messenger.md)
                - [Discord](./../blob/master/doc/integrations/Discord.md)
		- [Testing Mode](./../blob/master/doc/integrations/Testing.md)
	- [Creating Integrations](./../blob/master/doc/IntegrationCreation.md)
- [**CLI Arguments**, Debugging and Logging](./../blob/master/doc/DebuggingAndLogging.md)
- [Admin Controls](./../blob/master/doc/AdminControls.md)
- [Docker](./../blob/master/doc/Docker.md)
- [Contributing](./../blob/master/doc/Contributing.md)

### Testing
See [Running and writing tests](./../blob/master/doc/Testing.md)

## Disclaimer
HERE BE DRAGONS!
Written to see if it could be done, not written to be readable.<br><b>Enter at your own peril.</b>

## Contributions
Contributions welcome, see [Contributing](./../blob/master/doc/Contributing.md).

## Copyright and License
Licensed under the MIT license. Unless otherwise specified, code is Copyright (c) Matthew Knox 2016.