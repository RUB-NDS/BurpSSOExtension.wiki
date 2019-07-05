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


# **SAML Signature Faking and Signature Exclusion Attacks**
SAML Signature Faking and Signature Exclusion attacks can easily be tested using EsPReSSO's DTD-Attacker. When the <ds.signature> element is found inside the SAML message, the option to select a signature will be given inside the attacker after selecting either the _Signature Faking_ or _Signature Exclusion_ attacks.  ![Attacker-popup2](../wiki/images/sig_exc_fak.png)

The two functions can be summarized as follows:
* The implemented **Signature Exclusion** attack deletes the selected signature from the SAML message and re-encodes it as defined in the [protocols](../protocols#saml) page.  Additionally, the tester can delete all signatures from the message by clicking the _Delete all_ button inside the Attacker.

* The **Signature Faking** attack will attempt to replace the certificate by replacing the signing certificate with a certificate with newly created keys, and re-signing the SAML message with the new certificate.  Additionally, by clicking _Fake all_, the tester can delete the entire certificate chain and replace it with a self-signed certificate.


# SAML XSW Attacker
As of version 3.3, EsPReSSO comes with a refactored XML-Signature-Wrapping Attacker which can be used for manual and automated testing of SAML endpoints.

## Manual Testing Using the XSW Attacker
After a signed SAML message has been intercepted using the Burp Proxy and shown in EsPReSSO, you can open the XSW-Attacker by navigating to the *SAML* tab and then the *Attacker* tab.  Select *Signature Wrapping* from the drop down menu, as shown in the screenshot below

![](images/choose_xsw.png)

To simplify its use, the XSW-Attacker performs the attack in a two step process of *initialization* and *execution*, as reflected by its two tabs *Init Attack* and *Execute Attack*. The interface of the XSW-Attacker is depicted below.

![XSW-Attacker overview](images/init.png)

 The *Init Attack* tab displays the current SAML message. To execute a signature wrapping attack, a payload needs to be configured in a way that values of the originally signed message are replaced with values of the attacker's choice. To do this, enter the value of a text-node you wish to replace in the *Current value* text-field. Insert the replacement value in the text-field labeled *New value* and click the *Add* button. Multiple values can be provided; however, all of which must be child nodes of the signed element. Valid substitution pairs and the corresponding XPath selectors are displayed in the *Modifications Table*. To delete an entry from the table, select the entry and press `Del`, or use the right-click menu.

Next, click the *Generate vectors* button - this will prepare the payloads accordingly and brings the *Execute Attack* tab to the front of the screen. 

![](images/execute.png)

At the top of the *Execute Attack* tab, select one of the pre-generated payloads. The structure of the selected vector is explained in a shorthand syntax in the text area below the selector.

The text-area labeled *Attack vector* is editable and can be used to manually fine-tune the chosen payload if necessary. The button *Pretty print* opens up a syntax-highlighted overview of the current vector.

To submit the manipulated SAML response, use Burp's *Forward* button (or *Go*, while in the Repeater).

## Automated Testing with Burp Intruder
Burp's Intruder tool allows the sending of automated requests with varying payloads to a test target and analyzes the responses. EsPReSSO now includes a Payload Generator called *XSW Payloads* to facilitate when testing the XML processing endpoints for XSW vulnerabilities. The following paragraphs explain how to use the automated XSW attacker with a SAML response.

First, open an intercepted request in Burp's Intruder (e.g., by pressing `Ctrl+i`). For the attack type, select *Sniper*. Open the Intruder's *Positions* tab, clear all payload positions but the value of the XML message (the `SAMLResponse` parameter, in our example). *Note: the XSW-Attacker can only handle XML messages that contain exactly one XML Signature.*
Next, switch to the Payloads tab and for the Payload Type, select *Extension-generated*. From the newly added *Select generator* drop-down menu, choose *XSW Payloads*, as depicted in the screenshot below.

![](images/intruder_selection.png)

While still in the Payloads tab, disable the URL-encoding checkbox in the *Payload Encoding* section, since EsPReSSO deals with the encoding automatically and should suffice for most cases.

Click the *Start Attack* button and a new window will pop up. This window is shown below and is similar to the XSW Attacker's *Init Attack* tab.

![](images/intruder_config.png)

Configure the payload as explained in the section above. In addition, a schema analyzer can be selected and checkboxes at the bottom of the window allow the tester to choose a specific encoding. However, for most cases the detected presets should be correct.

Click the *Start Attack* button and the Intruder will start sending each of the pre-generated vectors to the configured endpoint. Note that this may result in a **huge** number of outgoing requests. To make it easier to recognize the successful Signature Wrapping attacks, it is recommended to use the Intruder's *Grep-Match* functionality. As an example, consider adding the replacement values from the Modifications Table as a *Grep-Match* rule in the Intruder's *Options* tab. By doing so, a successful attack vector will be marked with a checkmark in the results table, if the response includes any of the configure grep rules.

# SAML XML-Encryption Attacker

Once a SAML response which contains an `EncryptedAssertion` has been intercepted, open the SAML tab, select the `Attacks` pane, and choose `Encryption` from the dropdown menu. This works in Burp's Proxy, as well as in the Repeater tool, and is depicted below.


![Selecting the encryption attacker](images/choosing_encryption_attacker.png)


As XML Encryption makes use of hybrid encryption, the symmetric session key is encrypted using the recipient's public key. Since the key is public, anybody can use it to encrypt a selected symmetric key and submit a valid encryption of arbitrary messages to the recipient. This is incredibly helpful because it allows us to produce ciphertexts that decrypt the chosen plaintexts. To accomplish this, one can purposefully send invalidly padded messages, or messages containing invalid XML, as a method to trigger and analyze the different reactions of the decryption endpoint (i.e, turning the endpoint into a *decryption oracle*). To facilitate these investigations, the new Encryption Attacker makes this process dead simple.


![The revised encryption attack tab](images/encryptionattack.png)


The screenshot above shows the essential interface of the new encryption tab:

At the top, the certificate used to encrypt the symmetric session key can be pasted into the text field. This field will be pre-filled automatically if the intercepted SAML message includes a certificate in the `KeyInfo` child element of the `EncryptedData` element. The *Update Certificate* checkboxes above the text area can be used to include the certificate in the manipulated SAML message.


In the *Symmetric Key* text field, the hexadecimal value of the symmetric session key can be set. Choose the asymmetric algorithm from the dropdown menu and click *Encrypt key* -- this will update the corresponding `KeyInfo` elements of the intercepted SAML message. 


The payload in the text area labeled *XML data* can now be entered. Any update in the XML data field will also be reflected in the hexadecimal representation of the payload (found on right of the XML data field). Note that this is automatically padded to the blocklength required by the symmetric algorithm selected below. However, the payload and the padding can be manually adjusted in the hex editor field.


Eventually, click the *Encrypt content* button to generate the encrypted payload. This will apply the changes to the intercepted SAML message, and the manipulated message using Burp's *Forward* or *Go* button can now be forwarded, as usual.

Please refer [to our blogpost](https://web-in-security.blogspot.com/2019/06/probing-for-xml-encryption-weaknesses_15.html) for more detailed examples of how to test for Bleichenbacher oracles and vulnerable implementations of the CBC mode decryption in SAML endpoints.





















