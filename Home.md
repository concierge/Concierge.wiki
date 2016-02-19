# Welcome to the Kassy wiki!
(Karma + Sassy) * (Facebook + Slack + Skype + Hipchat) = Kassy

<i>It does way more than this now...</i>

Kassy is a modular, easily extensible general purpose chat bot. Small node.js modules can be written for it then placed in the modules directory. They will load on startup (or restart) and become part of what the chat bot provides. Current pre-installed modules are located [here](https://github.com/mrkno/Kassy/tree/master/modules), additional modules can be created or installed through the built in package manager. Existing modules include a variety of functionality from getting animated gifs to running arbitrary sandboxed JavaScript code, voting and giving karma.

## Basic Usage
First clone the repository and install required npm packages:
```
git clone https://github.com/mrkno/Kassy.git
cd Kassy
npm install
```
Then start one or more of the available integrations:<br/>
(eg. `node main.js facebook slack skype testing` after configuring to start them all)

### Integrations
Integrations are chat platforms that Kassy integrates into. The currently available preinstalled ones are:
- [Facebook Integration](./../../blob/master/doc/integrations/Facebook.md)
- [Slack Integration](./../../blob/master/doc/integrations/Slack.md)
- [Skype Integration](./../../blob/master/doc/integrations/Skype.md)
- [Testing Mode](./../../blob/master/doc/integrations/Testing.md)

### Documentation
- [Usage Example/Overview](https://github.com/mrkno/Kassy/issues/77#issuecomment-181676118)
- [Creating Modules](./../../blob/master/doc/ModuleCreation.md)
- [Ideas for Modules](https://github.com/mrkno/Kassy/wiki/Ideas-for-Modules)
- [Special Commands](./../../blob/master/doc/SpecialCommands.md)
- Integrations
	- [Creating Integrations](./../../blob/master/doc/IntegrationCreation.md)
	- Existing Integrations
		- [Facebook Integration](./../../blob/master/doc/integrations/Facebook.md)
		- [Slack Integration](./../../blob/master/doc/integrations/Slack.md)
		- [Skype Integration](./../../blob/master/doc/integrations/Skype.md)
		- [Testing Mode](./../../blob/master/doc/integrations/Testing.md)
- [Debugging and Logging](./../../blob/master/doc/DebuggingAndLogging.md)

## Disclaimer
HERE BE DRAGONS!
Written to see if it could be done, not written to be readable.<br><b>Enter at your own peril.</b>

## Contributions
Contributions welcome.

## Copyright and License
Licensed under the MIT license. Unless otherwise specified, code is Copyright (c) Matthew Knox 2015.