###USE THIS SCRIPT AT YOUR OWN RISK

This is not a Kerio product, and it uses undocumented methods of modifying the mail filters. Because of this, it's possible that future updates to Kerio Connect will break the functionality of the script. The most likely scenario is that the script will simply stop working, but there is a possibility that it could corrupt all of the mail filters that it touches. I strongly recommend installing each KC update in a test environment so that you can evaluate how the script will interact with the filters.

Having said that, in the five years that I've been working with Kerio Connect, the format of the mail filters has not changed. So we've got that going for us, which is nice.

There's no way that I know of to create a new mail filter that is not editable by the end user, so there's the possibility that users will make changes. Generally, as long as the only changes are adding and removing addresses to block, that's fine, and will continue to work as expected. Any other manual changes to the filter rule will be discarded the next time the script adds or removes an address. 

There is no error checking in the script, so if you use some other method of passing spam.log lines, make sure that only the lines representing user actions are passed to the script.
