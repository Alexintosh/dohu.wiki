# iOs

**1) Drag your ttf font into xcode projectnama folder**

![](http://i.imgur.com/SDjzAB8.png)

**2) Open your Info.plist in xcode (Right click --> Open As --> Source Code )**
**3) Add right after the tag `<dict>`**

```
<key>UIAppFonts</key>
<array>
	<string>YOUR_FONT_NAME.ttf</string>		
</array>
```

**4) Rebuild your app (react-native run-ios)**

**5) Use the font in the styles with: **
`fontFamily: "YOUR_FONT_NAME"`

# Android
TODO