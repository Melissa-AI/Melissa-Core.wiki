Melissa detects if you have a `profile.json` file present and runs a profile populator if you are using Melissa for the first time. The profile populator just asks for basic pieces of information that are crucial for the personalised running of the software. However, at a later stage, you can edit the `profile.json` file anytime to change your details and/or add the various API keys. Let us go through the various data entry fields of `profile.json` file:

```
"images_path": ".",
```

This is the path where you have kept the images that you wish to be uploaded to imgur via voice commands.

```    
"tts": "xxxx",
```

During the initial and consecutive runs, Melissa makes use of the in-built `say` TTS for OS X and the installed `espeak` TTS for speaking. You can set this to `ivona` for using a much advanced online TTS for a better experience. Instructions on configuring are given below.

```
"ivona": {
    "access_key": "xxxx", 
    "secret_key": "xxxx"
},
```

You can obtain the access and secret keys of Ivona from [here](https://www.ivona.com/us/account/speechcloud/credentials). 


