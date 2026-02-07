# Overview
- Forensic disk images cannot be opened like traditional files or drives
- must use forensic software to open and analyze or mount the file to view like a file system.
- Mounting is a process in which the operating system makes files and directories on a storage device available to access via the computer's file system.
- Unmounting is the opposite process of mounting where the operating system cuts off all access to files and directories on the mount point
- Mounting usually views the forensic image in read-only mode to guarantee its integrity
- However, many tools allow mounting with writing mode and allow you to make modifications to the image file. 
- These modifications may be saved to the original image or to a cache file to retain the image integrity.

# Why?
In some cases, it is preferable to mount a forensic image file to view and interact with its data using the file system. This will make it easier to:

- Run a third-party application, such as antiviruses.
- View files via their native applications. E.g. browse the files using Windows Explorer the same way the user did.
- Easily copy files from the mounted image to your machine.
- No need to analyze the unallocated space
- Run parsing scripts and searches from Windows or Linux.

# Self Reading
The data is stored in your computer in specific, structured file formats. This format is defined by the used file system.

To interpret the data properly, the computer should be able to recognize and read this format If the computer does not recognize the format, it will return errors. 

Also, forcing your computer to work with corrupted or unrecognized formats will cause it to write data incorrectly, possibly rendering unrecoverable all the files stored on the media.

Mounting ensures that your computer recognizes the media's format; if your computer cannot recognize that format, the device cannot be mounted. 

When media is successfully mounted, your computer incorporates the media's file system into your local file system, and creates a mount point, a locally available link through which you access an external device.