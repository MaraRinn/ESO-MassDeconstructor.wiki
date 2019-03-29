# Notes to Self

## Release Checking

1. Make sure all updates are present in master
1. Branch from master for release testing
1. API version in MassDeconstructor.txt (check with [ESOUI API version](https://wiki.esoui.com/APIVersion))
1. Check current AddOn version number at [ESOUI](https://www.esoui.com/downloads/info1118-MassDeconstructor.html)
1. Version number in MassDeconstructor.txt
1. Version number in MassDeconstructor.lua
1. (Have lots of junk in inventory & bank)
1. Turn on 'debug' and 'list items'
1. Lock a few items (e.g. Ancestor Silk armours which will be at top of list)
1. Mark a few items with FCO Item Saver marks (improvement, selling, lock)
1. Turn off deconstruct from bank
1. Mass deconstruct
1. Verify that the locked and marked items still remain in inventory, and that nothing has been deconstructed from bank
1. Turn on deconstruct from bank
1. Mass deconstruct
1. Verify that locked and marked items remain in inventory and bank
1. Turn off 'list items' and 'debug'
1. Verify that locked and marked items remain in inventory and bank
1. Create pull request for release
1. Pull back to master
1. Create archive using `zip -r MassDeconstructor/MassDeconstructor.X.X.zip MassDeconstructor/*.{txt,lua,xml}  MassDeconstructor/lib`
1. Upload archive to ESOUI
1. Notify via Discord channel