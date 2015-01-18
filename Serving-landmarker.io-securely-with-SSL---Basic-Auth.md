This document describes a basic setup for using landmarker.io to securely serve assets and annotations from a remote server. **I am in no way saying this solution is the best way to be secure online**, nor do I provide any guarantee that there isn't some fault in the method that would lead to a security leak. Use at your own risk, but for a small group of annotators it provides basic access restriction with a username and password and ensures that the data being served is transmitted with SSL encryption over the web.

**The following requires at least landmarkerio-server v0.2.1**.

1. Create a text file containing the username and password you would like to use to restrict access to your server. For now landmarkerio only supports a single username and password - there is no concept of user accounts in any way. The top line of the textfile is the username, the second is the password, like this:

**`auth.txt`**
```
jabooth
XdfcNq3IDu8rZ6JZ
```
*Please use a strong long randomly generated password!*

2. Prepare the landmarkerio cache in the usual way with `lmiocache` - as an example

```
> lmiocache mesh -r ./some/meshes ./lmiocache
```
To build a cache at `./lmiocache`

3. Use the `--basicauth` or `-b` flag on the `lmioserve` to tell the server where to find your text file.

```
> lmioserve mesh ./lmiocache ./landmarks -t ./templates -b ./auth.txt
```
You should see `enabling basic auth` in the output.

Your server is now configured to use HTTP basic authentication. Note that this is in general a very weak form of security, as the username and password itself is sent with every single request in plaintext. Therefore, **it is imperative that we only use basic auth over SSL (`https://`)**. SSL encrypts *everything* between the client and the server - including the username and password. SSL security is strong, so as long as we only ever conduct our work over HTTPS, basic authentication provides us a reasonable level of security (as long as the password is strong and random!).

4. Use ngrok to tunnel localhost with https. ngrok is a very useful utility that lets you tunnel your localhost (where the server is running) to a publicly accessible URL. Especially handily - ngrok adds SSL support to all tunnels. ngrok can therefore both tunnel our locally running landmarkerio-server to the internet and provide SSL encryption.

a. Download [ngrok](https://ngrok.com/download)
b. Run ngrok, forcing https only
```
./ngrok -proto=https 5000
```
This should give you something like this:
```
ngrok
                                                                                                                   
Tunnel Status                 online                                                                               
Version                       1.7/1.7                                                                              
Forwarding                    https://34ae8537.ngrok.com -> 127.0.0.1:5000                                         
Web Interface                 127.0.0.1:4040                                                                       
# Conn                        0                                                                                    
Avg Conn Time                 0.00ms   
```
You can now provide your annotators the Forwarding url (`https://34ae8537.ngrok.com` in this case) as part of a landmarkerio url:

```
http://www.landmarker.io/#server=https://34ae8537.ngrok.com
```
(You can also set the collection, template and asset number the annotator should see with the 'c', 't', and 'i' keys, e.g.:
```
http://www.landmarker.io/#server=https://34ae8537.ngrok.com&t=myTemplate&c=someCollection&i=3
```
The annotator will be asked for the username and password - if they are correctly provided then assets and landmarks will be securely fetched/pushed over SSL.