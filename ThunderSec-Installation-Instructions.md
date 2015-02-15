#ThunderSec Installation Instructions

##Installation from Mozilla Add-ons Page

We are working to make ThunderSec available from the Mozilla Add-ons for Thunderbird website; however, it is not currently available there. In the meantime, please use one of the following installation options to install the extension from GitHub.

##Installation Using a Zipfile from Github

1. Exit Thunderbird if it is running.

1. Locate your Thunderbird profile directory. If needed, refer to this document from Mozilla to locate your profile. 

    http://kb.mozillazine.org/Profile_folder_-_Thunderbird

1. Using your browser, download the following file, saving it into the "extensions" subdirectory within your Thunderbird profile. For some browsers, this will require pressing "Save As" instead of "Save" when prompted.

    https://github.com/itemir/thundersec/archive/master.zip

1. Open a command prompt, and change directory into the profile directory identified above, and then change into the "extensions" subdirectory. 

1. Unzip the thundersec-master.zip file.

1. Rename the newly created "thundersec-master" directory to "thundersec\@community".

1. Launch Thunderbird.

1. Some versions of Thunderbird may prompt you to "Allow this installation" when launching Thunderbird. If that happens, check the "Allow this installation" checkbox and click "Continue" then "Restart Thunderbird".

##Installation Using git from Github

1. Exit Thunderbird if it is running.

1. Locate your Thunderbird profile directory. If needed, refer to this document from Mozilla to locate your profile. 

    http://kb.mozillazine.org/Profile_folder_-_Thunderbird

1. Open a command prompt, and change directory into the profile directory identified above, and then change into the "extensions" subdirectory. 

1. Use git to clone the necessary files from GitHub into a subdirectory called "thundersec@community". This should use a command similar to:

    git clone https://github.com/itemir/thundersec.git thundersec@community

1. Launch Thunderbird.

1. Some versions of Thunderbird may prompt you to "Allow this installation" when launching Thunderbird. If that happens, check the "Allow this installation" checkbox and click "Continue" then "Restart Thunderbird".

Please ping [Ilker](https://twitter.com/ilkertemir) or [Tim](https://twitter.com/t1msammut) with any questions. 