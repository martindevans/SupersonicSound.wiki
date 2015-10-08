# How to upgrade SSS to use a new version of FMOD

## Download new FMOD Installer
* Download and run the latest Windows installer (For example  [this](http://www.fmod.org/download/fmodstudio/api/Win/fmodstudioapi10700win-installer.exe), _requires login_).
* Copy `fmod.cs`, `fmod_dsp.cs` and `fmod_errors.cs` from `C:\Program Files (x86)\FMOD SoundSystem\FMOD Studio API Windows\api\lowlevel\inc` to `<project root>\SupersonicSound\Wrapper\Fmod`
* Copy `fmod_studio.cs` from `C:\Program Files (x86)\FMOD SoundSystem\FMOD Studio API Windows\api\studio\inc` to `<project root>\SupersonicSound\Wrapper\Fmod`

## Update SSS project
* Rebuild and fix/update any changes in the API, use FMOD's [release notes](http://www.fmod.org/files/studio_api_revision.txt) in the process
* Ask FMOD support for clarity on changes if necessary, they have been very helpful so far. It is possible they have mistakes in the wrapper itself, it's not their primary API. They have accepted our suggestions in the past.

## Fix new/changed enums
* Run through the sample applications and examine the exceptions thrown on mismatched enums (see documentation on EquivalentEnumAttribute [here](https://github.com/martindevans/SupersonicSound/wiki/Development-Notes:-EquivalentEnumAttribute))
* Fix the enums by adding/updating/deleting the SSS enums to match the FMOD wrapper, copy/paste the summary description as well

## Update Repository
* Create issue in GitHub and submit Pull Request
