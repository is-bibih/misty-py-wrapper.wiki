# Asset

Get, set and delete Misty's audio, video and image files. The corresponding documentation for the API can be found at https://docs.mistyrobotics.com/misty-ii/rest-api/api-reference/#asset

## Implemented functions

* [Get audio list](##Get-audio-list)
* [Save audio](##Save-audio)
* [Delete audio](##Delete-audio)

## Get audio list

```
Robot.get_audio_list(self)
```

Get list of Misty's saved audio files.

## Save audio

```
Robot.save_audio(self, file_name: str, data: str = None, 
                 file: object = None, immediately_apply: bool = False, 
                 overwrite_existing: bool = False)
```

Save either audio data string or audio file to Misty.

Parameters
* file_name (str): The name Misty should use to save the file
* data (str, default None): Base 64 audio data passed as a string (either data or file must be passed, not both)
* file (file-like object, default None): Audio file; valid types are .wav, .mp3, .wma and .aac (either data or file must be passed, not both)
* immediately_apply (bool, default False): Indicates whether Misty should play the file immediately after saving it
* overwrite_existing (bool, default False): Indicates whether the file should overwrite any existing files with the same name

## Delete audio

```
Robot.delete_audio(self, file_name: str)
```

Delete previously uploaded audio file with file name `file_name`.