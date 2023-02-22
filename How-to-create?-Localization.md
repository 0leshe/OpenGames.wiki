Localization is very cursedto make, but its works!
To make text ready for localization its need to contain "{loc}" or "{localization}". At thispoint he will find in localization table element named same way as we named our obect. Like:
game.screen[1] = {name='testtext',type='text',x=1,y=1,text'{loc}',visible = true,color = 0xFFFFFF}
game.localization['testtext'} = 'Test'
Game will load localization by it self, you can change localization on the way.