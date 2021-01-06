# Welcome to the Notepack documentation.

Notepack is perfect workspace for your notes. Idea behind this application is to create desktop, fast as possible, open source, using open standards, without vendor lock in, privacy oriented note taking app.


## File type supported

Idea behind Notepack is to support any file which would be treated as a note. Currently files are supported:

Name | Extension | Mode
-----|-----|-----
Plain text| .txt .log .csv .ini .xml .json .yaml | Read and write
Markdown | .md | Read and write
PDF | .pdf | Read only
Images | .jpeg .jpg .png .bmp | Read only

## Privacy
Privacy is important, this is one of the reasons why Notepack was created. You should be able to use application anonymously. All files as stored in selected backend and only there. If you save file locally then only you have access to those files. If you choose to storage files using WebDav only you and server administrator have access to them.

#### Application:
- **sometimes check** if newer version was published - this is only internet request  from application
- **is open source**, you can build exactly the same version from source, it's quite easy but some programming skills are required 
- **doesn't** use cookies
- **doesn't** use digital footpring
- **doesn't** use unique identifiers
- **doesn't** show ads


### Dependencies
Notepack is created using Java and JavaFX as gui library. As long it's possible everything is created in native java avoiding extrenal dependencies but sometimes some libraries are necessary. All dependencies are open sources and could be used in project like Notepack

#### Used libraries:
- `org.json` - to store local configuration in JSON
- `com.vladsch.flexmark` - to render Markdown files
- `net.lingala.zip4j` - to save files as zip with password protected


### Summary

If this explanation it's not enough, you can always ask me using contact form on [notepackapp.com](https://notepackapp.com)

## Encryption

Notepack support encryption on some levels:
- encryption in connection to WebDAV server could be encrypted using standard SSL mechanizm on server
- any notebook in Notepack have option to store files as zip archive protected with password



## No vendor lock in

Notepack doesn't use any proprietary file format to store data. All files are stored as is without packing them into database. Any time you can stop using Notepack and your notes are ready to open in other programs. If you use `Filesystem` as backend then all files are stored locally in directory structure. You can use this directory to synchronize it (syncthing,rsync etc), easy backup (copy files, rsync).



## Synchronization

Notepack doesn't have any synchronization mechanizm. Everything is based on plain files so if you need access to your notes from other devices you can use WebDAV as backend or save files locally and use [syncthing.net](https://syncthing.net)


## Build from sources

If you don't want to use build binaries you can build Notepack from source by yourself. 

#### Tools:
- `git`
- `java14`
- `gradle`


Whole process was tested using ubuntu 18.10 with openjdk-14 installed:

1. Download sources

```git clone git@github.com:Ogefest/Notepack.git```

2. Change directory

```cd Notepack```

3. Build binary

```gradle jpackage -PinstallerType=deb```

4. Binary ready in `build` directory


### Other platforms
If you want to build binary for other platform you can check Github workflows there are some examples used to build other binaries
[https://github.com/Ogefest/Notepack/blob/master/.github/workflows/gradle.yml](https://github.com/Ogefest/Notepack/blob/master/.github/workflows/gradle.yml)


