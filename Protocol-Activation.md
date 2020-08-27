You can launch Glif through protocol activation. This can be done by any of the following ways:  
+ Windows Run Dialog
+ File Explorer Address Bar
+ Browser Address Bar
+ [`Windows.System.Launcher.LaunchUriAsync`](https://docs.microsoft.com/en-us/uwp/api/windows.system.launcher.launchuriasync)


#### 1. glif://
> Opens the Glif app


#### 2. glif://`path`
> Opens the specified **path** of the Glif app  
> Accepted `path` values:  
> `home`, `settings`, `system`, `fontsquirrel`


#### 3. glif://system/?name=`name`
> View the system font with the specified family name

#### 4. glif://fontsquirrel/?name=`name`
> View the Font Squirrel font with the specified family name. You must have the font imported first to be able to view the font.

#### 5. glif://devtool/?tool=`tool`
> Open the specified dev tool  
> Accepted `tool` values:  
> `TextBlocks`, `FontIcons`, `SymbolIcons`, `BitmapIcons`, `PathIcons`
