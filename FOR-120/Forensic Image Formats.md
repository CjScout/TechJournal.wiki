## Main Format Types
### Raw Images (dd)
#### Overview
- Raw bit by bit copy
- Will create the same size, even if disk is mostly empty
- No additional metadata about the image itself (name, size, timestamps, and other info in the images inode)

#### Missing Features
- Cryptographic hashing
- improved error handling
- logging
- performance enhancements (compression)
- verification checking
- progress monitoring
### EnCase Expert Witness Format (EWF/E01)
- Proprietary format
- supports features like metadata, compression, encryption, hashing, and split files
- Forensic file formats are sometimes called evidence containers
### FTK Smart Access Data
- Proprietary format from AccessData
- Supports many features, such as metadata, compression, encryption, hashing, and split files

### Advanced Forensic Format (AFF)
- Included all expect features of a forensic format, and additional encryption
- Open source implementation and extensible file format for storing disk images and associated metadata