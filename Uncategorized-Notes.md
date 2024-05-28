## Colors

Color can be set using rgb with an alpha channel

`[Color r: 0.9 g: 0.75 b: 0.45 alpha: 0.5]`

You can select the color of the system window (for colorful windows setting) like this:

```smalltalk
windowColorToUse
	^ Color
		colorFrom: (Model useColorfulWindows
				ifTrue: [self userInterfaceTheme customWindowColor
						ifNil: [Color
								r: 0.9
								g: 0.75
								b: 0.45
								alpha: 0.5]]
				ifFalse: [self userInterfaceTheme uniformWindowColor
						ifNil: [Color veryVeryLightGray]])
```

## Morphic Widgets

There are multiple color pickers in the morphic framework.
`NewColorPickerMorph new openInWorld`

## Util

Some filout code from the workspace:
```smalltalk
fileOutOnAccept
	<preference: 'File-out workspace contents on accept' 
		categoryList: #('browsing' 'tools')
		description: 'If true, accepting contents in a workspace will append them to a file on disk. The file name is derived from the workspace''s current window title and can thus be changed. The default name is thus ''Workspace.text''.'
		type: #Boolean>
	^ FileOutOnAccept ifNil: [ true ]
```