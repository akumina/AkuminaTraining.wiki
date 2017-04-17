Troubleshooting InterChange begins with localizing the issue encountered to either a setup issue, or a runtime issue.

# Setup Issues

InterChange setup issues are problems that arise before InterChange is fully installed, or prior to beign able to use InterChange connected to SharePoint. An example would be if the setup procedure had been followed, yet there was an error when first connecting to InterChange. An error would be displayed, and would fall into 2 categories, HandShaking or Permissions.

# Permissions
InterChange stores its log information into the /logs/ directory by default, and when there is a problem will attempt write there. If The log is unable to write, then a permissions error will be thrown, similar to “Unable to acess the path [path to interchange log file]”. If this occurs, you must loosen the permissions on the /logs/ directory, to allow the site user (usually the app pool user, but it varies) to write to that directory.
You should also check the permissions on dss.config as well, as that is the configuration file that the system writes to.

# Handshaking
InterChange handshaking issues will be written into the log, and will result in error messages on the explorer interface