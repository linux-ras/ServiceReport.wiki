servicereport has few FFDC configurations which require some action from the user to complete the repair. For example, if servicereport changes the memory configuration of Kdump or FADump then it expects the user should reboot the system in order to completely repair the Kdump configuration.

How does the user know servicereport needs some action from user?

Once the servicereport completes the repair phase and prints the validation report on the tooll adds a text next to the validation status of FFDC configutation check that describes the user action. Let's an example in the GIF below.

![](https://github.com/linux-ras/ServiceReport/blob/add-gifs/doc/gifs/user-action.gif)

__Note__: although the tool says the validation is Auto Fixed but the status of such validation will remain to FAIL until the user performs the listed action.
