Localization is very cursed to make, but its works!
To make text ready for localization its need to contain "{loc}" or "{localization}". At thispoint he will find in localization table element named same way as we named our obect. Like:

`game.screen[1] = {name='testtext',type='text',x=1,y=1,text'{loc}',visible = true,color = 0xFFFFFF}
game.localization['testtext'] = 'Test'`

Lets change our text in Text and Button on "{loc}"

![{loc} at elements](https://i.ibb.co/mhCM23v/image.png)

Localization file:

![Localization file](https://i.ibb.co/L6Lc61y/image.png)

After we export project we can see how it works:

![{loc} elemenets at export](https://i.ibb.co/BBWjNwJ/image.png)

Game will load localization by it self, you can change localization on the way.