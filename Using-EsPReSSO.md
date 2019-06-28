# General Instructions
## HTTP History

In the HTTP History, under the Proxy Tab, SSO messages are automatically highlighted yellow when meeting the necessary conditions for the given protocol, as defined in the [protocols](../wiki/protocols) page.  All supported protocols found in the protocols page will can be seen in the HTTP History.  The type of SSO message is shown on the far right, under the _Comment_ column.  

In this example, a SAML request and response is shown in the HTTP history.
![HTTP History](../wiki/images/http_history.png)
## The Certificates Tab

X.509 certificates from SAML messages can be easily viewed by using the _Certificates Tab_.  Certificates are determined by looking for the x509 keyword within the SAML message.  This tab will only be shown when a x509 element is found within the SAML message.
![Certificates Tab](../wiki/images/saml_cert_viewer.png)

# SAML-Based DTD-Attacker

We have created the DTD-Attacker, which is a very powerful tool using SAML-based attacks to test the vulnerability of the XML parser for DTD enabled servers.  This can be done manually, or automated using the Burp's Intruder function.  Both examples are briefly described below.

![SAML Editor](../wiki/images/SAML-Editor.png)
Under the Proxy Tab, you will find a SAML tab for all messages which have been identified to be an SSO message using SAML.  In the picture above, the given tabs show the SAML Request in a few forms.  By clicking on the different tabs, you can either view the response/request in its raw form, view the certificate (if one is found), or utilize the Attacker function.  

Using these tabs, testers can modify attack vectors and messages for testing needs.

## Manual Testing Using EsPReSSO's DTD-Attacker


The Attacker under the SAML tab allows for the testing of XML parser vulnerabilities using predefined DTD attack vectors.  These vectors have been created with the help of the [DTD-Cheatsheet by the Chair for Network and Data Security](https://web-in-security.blogspot.com/2016/03/xxe-cheat-sheet.html).  With the help of the DTD-Attacker, testers can additionally modify these vectors to test for additional weaknesses in the XML parser.
Below is an example of the DTD-Attacker in EsPReSSO along with a small explanation of some features.

![DTD-Attacker](../wiki/images/DTD-GUI.png)

1. Choose your DTD attack vector from the drop-down menu.
2. The DTD vector is shown in the boxes below.  
   * On the left hand side is the vector which will be sent to the target server.  This vector can be modified before sending to allow the tester more flexibility.  
   * For some DTD vectors, it is essential for the vectors to resolve external entities on a "helper server".  For this, the tester provides the URL of the server where DTD file is stored and copies the data on the right hand side a that .dtd file on the "helper server" with the name matching the one provided.
3. Adjust the parameters as desired for your given attack.  Boxes which are greyed-out are not required for the attack selected.
   * The _Attack Listener_ is an external server, which listens for a connection from the server being tested upon sending the attack vector.  For those with Burp Suite Professional, a URL from the Collaborator tool can be inserted here.
   * The _Helper URL_ is the URL of a "helper server" where the vector on the right-hand-side is copied into a .dtd file on the "helper server".
   * The _Target File_ is used by some attack vectors to attempt accessing local files on the tested server.
   * _Recursive Entities_ and _Entity References_ are used by DOS attack vectors.  After selecting the number of references and recursive entities, the tester must click _Adjust_ for them to be updated in the windows below.
4. Select the encoding of the DTD.  Changing the encoding can allow the tester exploit encoding vulnerabilities of the XML parser.
5. Click _Modify_ for the changes to be made to the SAML message.  After doing so, the tester can view the SAML message or the encoded SAML message by selecting the above tabs _Source Code_ and _SAMLRequest_.

### **SAML Signature Faking and Signature Exclusion Attacks**
SAML Signature Faking and Signature Exclusion attacks can easily be tested using EsPReSSO's DTD-Attacker. When the <ds.signature> element is found inside the SAML message, the option to select a signature will be given inside the attacker after selecting either the _Signature Faking_ or _Signature Exclusion_ attacks.  ![Attacker-popup2](../wiki/images/sig_exc_fak.png)

The two functions can be summarized as follows:
* The implemented **Signature Exclusion** attack deletes the selected signature from the SAML message and re-encodes it as defined in the [protocols](../protocols#saml) page.  Additionally, the tester can delete all signatures from the message by clicking the _Delete all_ button inside the Attacker.

* The **Signature Faking** attack will attempt to replace the certificate by replacing the signing certificate with a certificate with newly created keys, and re-signing the SAML message with the new certificate.  Additionally, by clicking _Fake all_, the tester can delete the entire certificate chain and replace it with a self-signed certificate.



## Automated Testing Using Burp's Intruder
We have also incorporated our DTD attacks as an Intruder Extension to automate some of the DTD attacks (e.g., XXE attacks).  We provide this option to quickly scan servers for possible weaknesses, yet still allowing for more complicated attacks to be completed using manual testing, as described above.  _Please Note_: We do **not** intend automated testing to be a substitute for manual testing but rather a way to automate some of the simpler tests.


A brief explanation is given on how to start the automated tool.
1. The tester sends any SAML message to the Intruder by right clicking on message, and selecting _Send to Intruder_.
2. Take care that only the SAMLRequest is highlighted as a parameter; for example, `SAMLRequest=§1§`.
![Intruder-Extension](../wiki/images/intruder-extension.PNG)
3. Under _Payloads_, select from the drop-down menu of _Payload type_ the option _Extension-generated_.  This will allow you to select "DTD Payloads" from the _Payload Options_ section below.
4. Select _Start attack_.
![Attacker-popup](../wiki/images/attacker-popup.PNG)
5. A popup will be shown for the configuration of the automated test.  
   * The tester can select the protocols to be tested, the test-vector encoding, and insert the listener URLs for testing. 
   * _Note:_ The user **must** set all encoding themselves!!!  We assume the tester to have reasonable background knowledge for testing, and therefore give the tester the flexibility to set encoding themselves depending on whether GET or POST will be used.  For more information regarding the SAML protocol and its encoding, see the the [protocols](../protocols#saml) page.
   * If the tester wishes to assign a listener URL _per_ test vector, select the checkbox _Multiple Input_ and copy the total required number of URLs into the listener box.  When using [Burp's Collaborator](https://portswigger.net/burp/documentation/collaborator), copy the required number of collaborator URLs into the box shown.  
      * _Note_: These can be entered one per line, or separated by spaces.
      * If the number of listener URLs does not meet the minimum number of attack vectors being sent, a message will be shown below stating the minimum number of listener URLs needed.
   * When using your own listener server, we allow you to either set up each URL using a subdomain method, or as a path domain.
      * Example of a Path Domain: `http://example.com/1 http://example.com/2 http://example.com/3`
      * Example of a Subdomain: `http://1.example.com http://2.example.com http://3.example.com` 

6. Click _OK_.
![Attacker-popup2](../wiki/images/attacker-popup2.PNG)



