This is how to get a Squello shortcut under 'Apps' in Squeak:
```smalltalk
TheWorldMenu registerOpenCommand: {'Squello' . {SPBConstructor . #open} . 'Open Squello window.'}.
```
When using the shortcut, be sure to paste the URL of the project itself (e.g. https://github.com/USER/REPO/projects/ID) and NOT the URL you would use to clone the repo into the popup dialog.