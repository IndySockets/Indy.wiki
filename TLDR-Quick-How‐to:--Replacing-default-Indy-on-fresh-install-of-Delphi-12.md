Installing Indy from source tends to be complicated to install due to a) preinstalled version of Indy, and b) an emphasis on backwards-compatibility with every version of Delphi (or Lazarus/Free Pascal) ever released.

This page has simplified step-by-step instructions for installing Indy from source on a fresh install of Delphi 12 (installed with the [Offline installer](https://docwiki.embarcadero.com/RADStudio/Athens/en/Offline_Installer) using the [RAD Studio, Delphi, C++ Builder 12.2 inline ISO (RADStudio_12_2_i_0329_C2CC.iso)](https://my.embarcadero.com/#downloadDetail/1842) image and [Indy source on GitHub](https://github.com/IndySockets/Indy) as of 12/20/2024) on Windows 10 x64.

The basic steps can probably be adapted for other versions of Delphi.

1. {exit out of Delphi}
1. {open Administrator Command prompt}
1. `cd \Prog` (or whatever your preferred folder is to hold the Indy source folder that will be created)
1. `git clone https://github.com/IndySockets/Indy`  (assumes that [git.exe](https://git-scm.com/downloads/win) is installed and is in the path)
1. `cd Indy/Lib`
1. `Clean_Athens.cmd`  (removes default install of Indy)
1. `Fullc_Athens.bat`  (rebuilds Indy.  May be optional, as the resulting `.bpl` files aren't easily used, but will programmatically build the source and report any errors)
1. Note output: `*.bpl` files saved in `C:\Users\Public\Documents\Embarcadero\Studio\23.0\Bpl` but get moved to `C:\Prog\Indy\C29\Win32\Release`

1. Launch Delphi
1. Note error / confirm dialog: `Can't load package c:\program files (x86)\embarcadero\studio\23.0\Bin\LivePreview290.bpl` (click No to prevent this error in the future)

1. File / Open `C:\Prog\Indy\Lib\Indy290.groupproj`
1. For each project (in order), right-click and `Build` (Or right-click the top level group Indy290 and `Build All`)
1. right-click `dclIndyCore290.bpl` and `Install`
1. right-click `dclIndyProtocols290.bpl` and `Install`

1. Exit Delphi
1. Save changes to `dclIndyCore290.dprog`?  click `Yes`
1. Save changes to `dclIndyCProtocols290.dprog`?  click `Yes`

1. Launch Delphi
1. Tools / Options
1. Language / Delphi / Library / Library Path, then click ...
1. In edit box enter: `C:\Prog\Indy\Lib\Core`, then click Add
1. In edit box enter: `C:\Prog\Indy\Lib\System`, then click Add
1. In edit box enter: `C:\Prog\Indy\Lib\Protocols`, then click Add
1. Click OK then Save

Now you should be ready to use Indy in a new or existing project. When you build your project, the new version of Indy will be linked in.