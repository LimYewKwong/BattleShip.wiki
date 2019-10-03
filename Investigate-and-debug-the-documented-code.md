# Investigate and debug the documented code
## GameState.cs
* 'using system.data' in line 6 is wrong so just remove the 'using system.data'

## GameResources.cs
* 'using system.data' in line 6 is wrong so just remove the 'using system.data'
* '_Fonts(font)' in line 76 cannot be used like a method, change to '_Fonts[font]'
* '_Images(image)' in line 87 cannot be used like a method, change to '_Images[image]'
* '_Sounds(sound)' in line 98 cannot be used like a method, change to '_Sounds[sound]'
* '_Music(music)' in line 109 cannot be used like a method, change to '_Music[music]'
* The identifier of obj in the foreach loop in line 264, 272, 280, 288 have error, change to 'Font obj', 'Bitmap obj', 'SoundEffect obj', 'Music obj'

## GameLogic.cs
### Below is to solve the 'does not exist' error
* The 'using SwinGameSDK' is not declared so it caused line 8 and 13 have error, insert 'using SwinGameSDK' to solve the line 8 and 13 errors
* The 'LoadResources()' in line 11 change to 'GameResources.LoadResources()'
* 'SwinGame.PlayMusic(GameMusic(Background))' in line 13 change to 'SwinGame.PlayMusic(GameResources.GameMusic("Background"))'
* 'HandleUserInput()' in line 17 change to 'GameController.HandleUserInput()'
* 'DrawScreen()' in line 18 change to 'GameController.DrawScreen()'
* 'CurrentState' in line 19 change to 'GameController.CurrentState'
* 'FreeResources()' in line 24 change to 'GameResources.FreeResources()'