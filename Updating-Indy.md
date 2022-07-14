When installing an Embarcadero IDE (Delphi, C++Builder, RAD Studio), the Indy library is automatically installed for support of some internal functions. 
However, it won't be the latest version as this repository is constantly being upgraded. To upgrade to the latest code from GitHub, you first need to uninstall the default version of Indy. (The goal is to someday have this process automated but for now, these steps must be done manually.)

## Uninstalling the default Indy library

To fully uninstall the default Indy library, you will need to know a little about your IDE and where files are located. 

### IDE Installation Path

The file locations will vary a little depending on the version of the IDE you're using. For example, Delphi 7 was published before [Embarcadero acquired the CodeGear division of Borland](https://www.techrepublic.com/article/embarcadero-embarks-on-a-new-journey-with-codegear/), so the default installation path for Delphi was under `C:\Program Files (x86)\Borland`; the early XE series was in `C:\Program Files (x86)\Embarcadero\RAD Studio`, and now it's just `C:\Program Files (x86)\Embarcadero\Studio`. To verify the installation path, start the IDE, select the **Tools** > **Options** (or **Environment Options** for old versions) from the menu, and look at the list of **Environment Variables** and find one of the following variable names:

* "BDS" - for recent versions of Delphi, C++Builder, and RAD Studio
* "DELPHI" for Delphi
* "BCB" - for C++Builder

The value of this variable will be the installation path.

### Remove the Packages from the IDE

To start the uninstallation process, first remove the package from the IDE. This won't delete any files but simply unregisters them with the IDE. Select **Component** > **Install Packages** from the menu and locate the Indy packages--there should be at least two of them:

* Indy 10 Core Design Time
* Indy 10 Protocols Design Time

There might be a third one as well:

* IP Abstraction Indy Implementation Design Time

(Notice the filename for each is a `.BPL` in a "bin" subfolder of the installation path.)

Select each one and click the _Remove_ button.

### Delete the files

Since the default installed Indy files are mixed in with other Delphi library files, the ones that come with Delphi need to be removed (you might want to make a backup of your Delphi installation first). Depending on your version of Delphi and whether it supports multiple platforms, there may be several folders under the installation path with files that need to be removed (which will require Administrator rights in modern versions of Windows). The following is a list of the files under the installation path you need to look for and remove (WARNING: Be careful when using wildcards and deleting files; be careful to remove ONLY files related to Indy--double-check the ones that start with "Id*" to make sure they are not part of a different library. This is where a backup can come in really handy.):

#### Windows 32-bit

* bin\dclIndy*.bpl
* bin\dclIndy*.jdbg
* bin\Indy*.bpl
* bin\Indy*.jdbg
* lib\win32\debug\Id*.dcu
* lib\win32\debug\Id*.obj
* lib\win32\debug\Indy*.dcu
* lib\win32\debug\Indy*.dcp
* lib\win32\debug\Indy*.lib
* lib\win32\release\Id*.dcu
* lib\win32\release\Id*.obj
* lib\win32\release\Indy*.dcu
* lib\win32\release\Indy*.bpi
* lib\win32\release\Indy*.dcp
* lib\win32\release\Indy*.lib
* lib\win32\release\Id*.res

#### Windows 64-bit

* bin64\Indy*.bpl
* lib\win64\debug\Id*.dcu
* lib\win64\debug\Indy*.dcp
* lib\win64\release\Id*.dcu
* lib\win64\release\Indy*.dcu
* lib\win64\release\Indy*.dcp

#### Linux 64-bit

* binlinxu64\bplIndy*.so
* lib\linux64\debug\id*.dcu
* lib\linux64\debug\Id*.o
* lib\linux64\release\id*.dcu
* lib\linux64\release\Id*.o
* lib\linux64\release\Indy*.dcp
* lib\linux64\release\Indy*.o

#### MacOS 64-bit

* binosx64\bplIndy*.dylib
* lib\osx64\debug\Id*.dcu
* lib\osx64\debug\Id*.o
* lib\osx64\debug\Indy*.dcp
* lib\osx64\debug\Indy*.o
* lib\osx64\release\Id*.dcu
* lib\osx64\release\Id*.o
* lib\osx64\release\Indy*.dcp
* lib\osx64\release\Indy*.bpi
* lib\osx64\release\Indy*.o
* lib\osxarm64\debug\Id*.dcu
* lib\osxarm64\debug\Id*.o
* lib\osxarm64\debug\Indy*.dcp
* lib\osxarm64\debug\Indy*.o
* lib\osxarm64\release\Id*.dcu
* lib\osxarm64\release\Id*.o
* lib\osxarm64\release\Indy*.dcp
* lib\osxarm64\release\Indy*.bpi
* lib\osxarm64\release\Indy*.o


#### iOS 64-bit

* lib\iosDevice64\debug\Id*.dcu
* lib\iosDevice64\debug\Id*.o
* lib\iosDevice64\debug\Indy*.dcp
* lib\iosDevice64\debug\Indy*.o
* lib\iosDevice64\release\Id*.dcu
* lib\iosDevice64\release\Id*.o
* lib\iosDevice64\release\Indy*.dcp
* lib\iosDevice64\release\Indy*.o

#### Android 32-bit

* \lib\android\debug\Id*.dcu
* \lib\android\debug\Id*.o
* \lib\android\debug\Indy*.dcp
* \lib\android\debug\Indy*.o
* \lib\android\release\Id*.dcu
* \lib\android\release\Id*.o
* \lib\android\release\Indy*.dcp
* \lib\android\release\Indy*.o

#### Android 64-bit

* \lib\android64\debug\Id*.dcu
* \lib\android64\debug\Id*.o
* \lib\android64\debug\Indy*.dcp
* \lib\android64\debug\Indy*.o
* \lib\android64\release\Id*.dcu
* \lib\android64\release\Id*.o
* \lib\android64\release\Indy*.dcp
* \lib\android64\release\Indy*.o

You may note that the source for Indy that comes with Delphi is still there; you can rename it, remove it, or just leave it there--it won't cause any problems. However, you should make sure those source folders are not listed in Delphi's Search path--you don't want to inadvertently pull up the wrong version of the Indy source once you have a newer version installed elsewhere.

## Get the latest Indy source

With the old Indy library files safely removed, get the latest code from GitHub. The easiest way is to `git clone` the library to a new folder; that way you can easily keep the library updated later as bug fixes and enhancements are made.

## Build and Install

Here, the instructions will vary depending on whether you have C++Builder, Free Pascal, or Delphi.

### C++Builder

There are batch files with the name, `Fullc_<version>.bat` in the `lib` folder for building and installing the packages in various versions of C++Builder. Choose the one corresponding to your version and run it. NOTE: It is recommended to read the comments in the batch file before you begin.

### Free Pascal

Installing Indy for Free Pascal is best handled by Lazarus' [Online Package Manager](https://wiki.freepascal.org/Online_Package_Manager), or OPM. Indy has been included in the OPM since Lazarus 1.8 and can thus be installed with a single click instead of manually downloading and compiling yourself. However, if you need to, the instructions for doing so are listed at [wiki.freepascal.org](https://wiki.freepascal.org/Indy_with_Lazarus).

### Delphi

To install Indy in Delphi, select the project group in the `lib` folder corresponding to your version of Delphi. The project groups are named after the [Delphi Package Version](https://docwiki.embarcadero.com/RADStudio/Alexandria/en/Compiler_Versions). For example, Delphi 10.2 Tokyo's Package Version is 250 so you would load the `Indy250.groupproj` project group; for Delphi XE, you'd load `Indy150.groupproj`.

#### Before you begin

There are some important notes concerning older versions of Delphi:

* The **SuperCore** package is very outdated and not currently usable. Don't even try to compile or install it.
* There was no Delphi/C++Builder **v13**, so do not use the **Indy...130** packages.  For D/CB/RAD 2009, use the **Indy...120** packages. For D/CB/RAD 2010, use the **Indy...140** packages.
* In **D/CB/RAD 2009-XE**, Embarcadero's DataSnap framework is compiled against the Indy 10 packages that ship with the IDE. Installing a new version of Indy will render DataSnap unusable, as it will not be able to load the Indy packages anymore, and DataSnap cannot be recompiled by end users.  If you need to use DataSnap, then you will need to maintain the original Indy 10 packages for use in DataSnap projects.  You can use a separate installation of Indy 10 for non-DataSnap projects.  This was addressed by Embarcadero in D/CB/RAD XE2 so Indy 10 upgrades and DataSnap can co-exist.
* **In D/CB/RAD XE2** up to, and including, Update 3, an erroneous dependency on Indy has been identified in Embarcadero's `dclnet160.bpl` package.  Installing a new version of Indy will cause this package to fail to load correctly in the IDE, preventing all contained components (such as THTTPRIO, TXMLDocument, TWeb*Dispatcher, T*Producer, TTcp*, TUdp*), as well as Wizards and Property Editors for them, from appearing at design-time.  The run-time components can still be instantiated dynamically in your run-time code, though!  Embarcadero is aware of the problem, and has already fixed the problem for XE3.  ~Removing the dependency causes an interface change in `dclnet.dcp`, and Embarcadero does not normally release interface changes in product Updates, however the change is internal to Embarcadero's code only and should not effect end users, so Embarcadero is hopeful that the fix can be included in a near-future XE2 Update.~
* In **D/CB/RAD XE2** Update 4, the `DCLIPINDYIMPL160.BPL` package has a link to Indy's `IdHeaderCoderUTF` unit, which does not exist in Indy anymore and was replaced with the `IdHeaderCoderIndy` unit.  Installing a newer version of Indy will cause a linker error in this package.  According to Embarcadero, this package is the only design-time package that should require rebuilding after upgrading Indy with any kind of interface changes or unit list changes.  The source for this package is provided in XE2, users can find it under `$(BDS)\source\indy\implementation`.

    **Update**: interface changes have been made to Indy since XE2's release, so Embarcadero's `IndyPeerImpl.pas` unit will no longer compile as-is.  Have a look at the following archive of the discussion on the Embarcadero forums for some of the issues you may run into and how to work around them: http://www.codenewsfast.com/cnf/thread/0/permalink.thr-ng1921q9564, in particular this reply: http://www.codenewsfast.com/cnf/article/1430996872/permalink.art-ng1921q9582.

* In **D/CB/RAD XE3**, Embarcadero changed the signature of the `TIdUDPServer.OnUDPRead` event in the bundled copy of Indy 10.  This was done in an attempt to address a slew of related Quality Central bug reports (#88816, #89298, #89662, #92067, #93672, #94969, #97943, #99863, #103088, #104825), to allow the Delphi compiler to generate RTTI that allows the IDE to produce an event handler that is compatible with both Delphi and C++Builder without errors, and without requiring additional RTL/compiler changes (which are actually needed to solve the root cause of the original errors).  Specifically, the `AData` parameter of the `OnUDPRead` event was changed from a Dynamic Array to an Open Array.  Consequently, the parameter signature is now different, which means that pre-existing user code that uses the `OnUDPRead` event in earlier D/CB/RAD versions will no longer work correctly without being updated accordingly.  This change was NOT approved by the Indy development team, and Embarcadero did NOT apply their change to other areas of Indy that are affected by the same issue, such as the `TIdTelnet.OnDataAvailable` and `IdIPMCastClient.OnIPMCastRead` events.  To maintain a single codebase, these changes have been merged into subsequent SVN releases of Indy 10.
* In **D/CB/RAD XE3+**, Embarcadero's Metropolis UI LiveTile framework is compiled against the Indy 10 packages that ship with the IDE.  Installing a new version of Indy will render LiveTiles unusable, as it will not be able to load the Indy packages anymore, and LiveTiles cannot be recompiled by end users.  If you need to use LiveTiles then you will need to maintain the original Indy 10 packages for use in LiveTile projects.  You can use a separate installation of Indy 10 for non-LiveTile projects.  This has not been addressed by Embarcadero yet so Indy 10 upgrades and LiveTiles can co-exist.

    There have been some reports that when compiling Indy for XE3, the compiler may complain about missing OTARES files.  This is caused by a `{$R *.otares}` statement in the DPK files.  The files that are checked in to SVN do not contain this statement, but apparently the compiler may decide to insert it on its own.  If this happens, just remove the statement and recompile again.  Indy does not use OTARES files.  They are generated by the IDE when it encounters unknown resources while upgrading a project from an older IDE version.

#### Build the Projects

If you're ready to proceed, look at the projects in the project group you loaded. You'll notice five projects:

* `IndySystem` - runtime library in `Lib\System`
* `IndyCore` - runtime library in `Lib\Core`
* `IndyProtocols` - runtime library in `Lib\Protocols`
* `dclIndyCore` - design-time library in `Lib\Core`
* `dclIndyProtocols` - design-time library in `Lib\Protocols`

Compile the projects in the order listed. 

If you encounter the linker error, _RLINK32: Error opening File <packagename>.drf_, try this work around:

1. Delete all .DCP and .BPL files for the package
2. Open the package file in the IDE, go into its Project Options, and make sure it's set for "Explicit Rebuild"
3. Rebuild the package.
4. Repeat these steps for each dependent package

#### Note for Cross-Platform compiling

The current Indy 10 package projects are set for Windows compilations.  The **IndySystem** and **IndyProtocols** packages do have a few platform-specific units in them, which are conditionally compiled via `IFDEF` statements in the DPK files.  This is fine for command-line compilations, but the IDE usually doesn't handle `IFDEF`s in DPK files very well, and this can also cause an associated DPROJ file to be out of sync with its DPK file. So this may lead to issues if you want to compile Indy 10 via the IDE for non-Windows platforms (in Delphi versions that support this). You might need to edit the IndySystem project to remove the `IFDEF`s and replace the `IdStackWindows`, `IdWinsock2`, and `IdWship6` units with the `IdStackVCLPosix` and `IdVCLPosixSupplemental` units instead, and then edit the IndyProtocols project to remove the `IFDEF`s and the `IdAuthenticationSSPI` and `IdSSPI` units.  Perhaps in a future release, we will try to automate/cleanup this better.

#### Library Paths

In your Indy directory, you should now see some compiled DCU files. Open the IDE and select **Tools** > **Options** (or **Environment options** for old versions) from the menu and add the three Indy folders to your _Library path_: 

* `Lib\Core`
* `Lib\System`
* `Lib\Protocols`

#### Install the Components

Now install the two design-time packages, `dclIndyCore` and `dclIndyProtocols`, into the IDE.

You should get a message listing all the components that have been registered and added to Delphi IDE.

_Congratulations!  You've got the latest Indy libraries!_