## DNS
### Notes
- Extra . at the end of a website domain
	- www.google.com**.**
### Architecture/DNS Process
1. User goes to www.google.com
2. Web browser checks if it knows www.google.com 's IP address.
3. If not, it asks the operating system.
4. If the operating system doesn't know, it asks a **Resolving Name Server**
	1. Usually automatically defined but might be set manually
5. If the resolving name server doesn't know, it asks the **Root domain server**.
	1. All resolving name servers should know the root name server
6. If the **Root domain server** doesn't know, it tells the **Resolving Name Server** to ask the **TLD name server** (provided by the Root domain server)
7. If the TLD name server doesn't know, the resolving name server asks the authoritative name server (provided by the TLD server)
	1. The TLD Domain Server keeps records of all domain's authoritative domain servers. (ie the .com TLD server knows **All** .com websites       authoritative name servers)
8. The answer from the authoritative name server is then cached by the resolving name server, and passed along to the client operating system.

### Types of DNS Records
- A  - Address Record used to resolve a name to an IPv4 address (the most common record)
- CNAME - Canonical Name Record used to alias one name to another
- AAAA - Address Record used to resolve a name to an IPv6 address 
- PTR - Pointer Record used to resolve IPv4 address to a name (inverse query)
- MX - Mail Exchange used to identify the email servers for a domain 
- SRV - Service locator used to locate services such as SIP servers, Conference Servers or other services