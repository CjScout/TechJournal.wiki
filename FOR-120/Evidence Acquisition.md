- The ultimate goal of a digital forensics investigation is to preserve, identify, acquire and document digital evidence to be used in the court of law.
- Acquisition is the single most important step. You get **one chance**, because looking through files or booting up the computer will destroy the evidence.

## Types of Evidence
- Things to consider procedurally:
	- Order of volatility
	- Imaging methods
	- Forensic image files formats
	- Capabilities of imaging tools
	- Keep continuity in mind. 
	- Write-blockers
	- Image validation.
	- Last but most important documentation, aka CoC.
- Of the types below, the first two can only be captured while the machine being investigated is running.
- ![[Pasted image 20260124021526.png]]
- During an investigation, the original evidence cannot be analyzed directly. A copy must be used to avoid contamination.

## Copy vs Image vs Clone
- A copy provides the actual data of a file without any extra information, such as the file’s metadata.
- Because of the importance of metadata and other information on the drive, digital forensic investigators capture an image of the drive.
- Imaging an evidence drive allows capturing the entire drive bit-by-bit, including actual files, data in slack space, swap files, and unallocated space (which may contain deleted files).
- If a drive failed, you can replace it with its clone, not its image
- Images can be compressed and fragmented

## Tips for Acquisition
- Create two images from the evidence drive, hence, in case one got corrupted, the second one can be used for further analysis.
- Use two different tools for image acquisition.

## Chain of Custody
- Photos can be attached to the CoC to show the evidence state at the collection time. This is very important in case of acquiring a powered-on machine, which has running applications on its screen.

## Validating Data Acquisition
- Acquisition validation is used to ensure that the forensic image is identical to the source.
- Validation of digital evidence involves using a hashing algorithm to generate a hash value (aka fingerprint), which is a unique binary or hexadecimal number.
- Identical files will always have the same fingerprint even if their names differ.
- Integrity check guarantees that the data has not been corrupted or altered during the acquisition process. 
- data integrity should be verified using verification algorithms, such as:
	- Message Digest 5 (MD5) hash
	- Secure Hash Algorithm 1 (SHA-1)
	- SHA-2

## Physical vs Logical Acquisition
- The physical image is the entire hard drive; it copies all zeroes and ones on the drive.
	- Hence, a physical image of a 1TB drive will generate an image file of size 1 TB. 
	- This is the most common in digital forensic and it is important in case you suspect that the evidence has been deleted or modified.
- The logical image is a part of the hard drive, a certain volume(s) of the drive. 
	- For example, if a hard drive contains two partitions, D and E, the logical image would be data from E: drive or D: drive. 
	- This is very useful in case you are interested only in the information contained in the drive. 
	- In some cases, you know what files you need for the investigation. 

## Live vs Static Acquisition
- If the target machine is powered on and running, the acquisition is called live acquisition
	- Live acquisition helps to collect important information, such as memory contents, unencrypted data, passwords, and open network connections. 
	- It will be difficult to avoid contamination, since the tools and commands you will use will change the time and date of file access, use DLLs or shared libraries, trigger malware, or even reboot the device. 
- The static acquisition is when the target machine is powered off. 
	- In such cases, you could remove the hard drive and connect it to a hardware write-blocker or boot it into a live forensic OS. 
	- Write-blockers prevent the modification of the hard drive since the device allows read-only from the evidence drive. 
	- Examples of static data are emails, images, word documents, web activity, spreadsheet, slack space, swap files, unallocated drive space, and deleted files. 

## Local vs Remote Acquisition
- Local acquisition is when you have physical access to the investigated system
- While in remote acquisition, you will need network tools to create connections for evidence acquisition.